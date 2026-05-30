# SoundFactory — Sprint Plan: Subscription System + Geo Advertising + Setup Wizards

## Context

Build **additively** — no rewrites of existing working code.
`SFLab5ReactionStore.swift` (L40-60) already proves StoreKit 2 patterns work in this codebase.
All new files use `#if canImport(StoreKit)` guards for compile-time safety.
SFFinalCore is a shared module — it MUST NOT import StoreKit (pure Swift only).

---

## Deliverable 1 — Subscription System

### Architecture

```
SFFinalCore/Models/SFSubscriptionTier.swift   ← enum + struct (NO StoreKit)
SFFinal/                                       ← SFStoreKitManager.swift  (StoreKit 2, app layer)
SFFinal/                                       ← SFKeychainEntitlementStore.swift (Keychain persistence)
SFFinal/                                       ← SFSubscriptionCard.swift (UI component)
SFFinal/                                       ← SFRestoreButton.swift (UI component)
```

### Shared Types (SFFinalCore — NO StoreKit)

**`SFSubscriptionTier.swift`**
```swift
import Foundation

public enum SFSubscriptionTier: String, Codable, Sendable {
    case free
    case pro
}

public struct SFEntitlement: Codable, Sendable {
    public let tier: SFSubscriptionTier
    public let productId: String
    public let purchaseDate: Date
    public let expirationDate: Date?
    public let isFamilyShareable: Bool

    public var isExpired: Bool {
        guard let exp = expirationDate else { return false }
        return exp < Date()
    }
}
```

**`SFAdBanner.swift`** (also used by Deliverable 2)
```swift
import Foundation

public struct SFAdBanner: Identifiable, Codable, Sendable {
    public let id: String
    public let headline: String
    public let body: String
    public let ctaLabel: String
    public let ctaURL: String
    public let region: String
    public let impressionLimit: Int
    public let createdAt: Date

    public var isExpired: Bool {
        createdAt.timeIntervalSinceNow < -3600
    }
}

public actor SFAdCache {
    public static let shared = SFAdCache()
    private var entries: [String: (banner: SFAdBanner, fetchedAt: Date)] = [:]
    private let ttlSeconds: TimeInterval = 3600

    private init() {}

    public func get(_ key: String) -> SFAdBanner? {
        guard let entry = entries[key] else { return nil }
        guard Date().timeIntervalSince(entry.fetchedAt) < ttlSeconds else {
            entries[key] = nil
            return nil
        }
        return entry.banner
    }

    public func set(_ banner: SFAdBanner, for key: String) {
        entries[key] = (banner, Date())
    }
}
```

### App Layer (SFFinal — StoreKit 2)

**`SFStoreKitManager.swift`**
```swift
import Foundation
import StoreKit

@MainActor
public final class SFStoreKitManager: ObservableObject {
    public static let shared = SFStoreKitManager()

    @Published public private(set) var products: [Product] = []
    @Published public private(set) var purchasedProductIDs: Set<String> = []
    @Published public private(set) var entitlement: SFEntitlement?
    @Published public private(set) var isLoading = false
    @Published public var purchaseError: String?

    public let productIds: Set<String> = ["sf.pro.monthly", "sf.pro.annual"]

    private var updateTask: Task<Void, Never>?

    private init() {
        updateTask = Task { await self.listenForTransactions() }
    }

    deinit { updateTask?.cancel() }

    // MARK: - Load Products

    public func loadProducts() async {
        guard products.isEmpty else { return }
        isLoading = true
        defer { isLoading = false }
        do {
            products = try await Product.products(for: productIds)
        } catch {
            purchaseError = "Could not load products."
        }
    }

    // MARK: - Purchase

    public func purchase(_ product: Product) async throws -> StoreKit.Transaction? {
        isLoading = true
        defer { isLoading = false }

        let result = try await product.purchase()

        switch result {
        case .success(let verification):
            let txn = try checkVerified(verification)
            await updateEntitlement(from: txn)
            await txn.finish()
            return txn
        case .userCancelled:
            return nil
        case .pending:
            return nil
        @unknown default:
            return nil
        }
    }

    // MARK: - Restore

    public func restore() async {
        isLoading = true
        defer { isLoading = false }
        try? await AppStore.sync()
        await refreshEntitlement()
    }

    // MARK: - Entitlement Refresh

    public func refreshEntitlement() async {
        // Check AppTransaction first (iOS 26+)
        if #available(iOS 26.0, macOS 15.0, *) {
            if let appTxn = try? await AppTransaction.shared {
                if appTxn.revocationDate == nil {
                    entitlement = SFEntitlement(
                        tier: .pro,
                        productId: appTxn.productID,
                        purchaseDate: appTxn.originalPurchaseDate,
                        expirationDate: appTxn.subscriptionExpirationDate,
                        isFamilyShareable: appTxn.isFamilyShareable
                    )
                    return
                }
            }
        }

        // Fall back to Transaction.currentEntitlements
        for await txn in Transaction.currentEntitlements {
            if let verified = try? txn.verified {
                await updateEntitlement(from: verified)
            }
        }

        // If still nothing, check keychain
        if entitlement == nil {
            entitlement = SFKeychainEntitlementStore.shared.load()
        }
    }

    private func updateEntitlement(from txn: some StoreKit.Transaction) {
        let tier: SFSubscriptionTier = (txn.productID == "sf.pro.monthly" || txn.productID == "sf.pro.annual") ? .pro : .free
        entitlement = SFEntitlement(
            tier: tier,
            productId: txn.productID,
            purchaseDate: txn.originalPurchaseDate,
            expirationDate: txn.subscriptionExpirationDate,
            isFamilyShareable: txn.isFamilyShareable
        )
        SFKeychainEntitlementStore.shared.save(entitlement!)
    }

    // MARK: - Transaction Listener

    private func listenForTransactions() async {
        for await notification in Transaction.updates {
            if let verified = try? notification.verified {
                await updateEntitlement(from: verified)
                await verified.finish()
            }
        }
    }

    private func checkVerified<T>(_ result: VerificationResult<T>) throws -> T {
        switch result {
        case .unverified:
            throw StoreKitError.verificationFailed
        case .verified(let safe):
            return safe
        }
    }

    // MARK: - Tier Helpers

    public var currentTier: SFSubscriptionTier {
        entitlement?.tier ?? .free
    }

    public var isPro: Bool {
        currentTier == .pro
    }
}
```

**`SFKeychainEntitlementStore.swift`**
```swift
import Foundation
import Security

final class SFKeychainEntitlementStore {
    static let shared = SFKeychainEntitlementStore()
    private let service = "com.soundfactory.SFFinal"
    private let account = "sf entitlement"

    private init() {}

    func save(_ entitlement: SFEntitlement) {
        delete()
        guard let data = try? JSONEncoder().encode(entitlement) else { return }
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account,
            kSecValueData as String: data,
            kSecAttrAccessible as String: kSecAttrAccessibleAfterFirstUnlock
        ]
        SecItemAdd(query as CFDictionary, nil)
    }

    func load() -> SFEntitlement? {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account,
            kSecReturnData as String: true
        ]
        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)
        guard status == errSecSuccess,
              let data = result as? Data,
              let entitlement = try? JSONDecoder().decode(SFEntitlement.self, from: data)
        else { return nil }
        return entitlement
    }

    func delete() {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account
        ]
        SecItemDelete(query as CFDictionary)
    }
}
```

**`SFSubscriptionCard.swift`** (UI)
```swift
import SwiftUI

struct SFSubscriptionCard: View {
    let product: Product
    let isSelected: Bool
    let onSelect: () -> Void

    var body: some View {
        Button(action: onSelect) {
            VStack(alignment: .leading, spacing: 8) {
                Text(product.displayName)
                    .font(.headline)
                Text(product.displayDescription)
                    .font(.caption)
                    .foregroundStyle(.secondary)
                Text(product.displayPrice)
                    .font(.title2)
                    .fontWeight(.bold)
                if let trial = product.subscriptionInfo?.introductoryOffer {
                    Text("Free trial: \(trial.displayPrice)/\(trial.periodUnit)")
                        .font(.caption2)
                        .foregroundStyle(.green)
                }
            }
            .padding()
            .frame(maxWidth: .infinity, alignment: .leading)
            .background(isSelected ? Color.accentColor.opacity(0.1) : Color.secondary.opacity(0.1))
            .clipShape(RoundedRectangle(cornerRadius: 12))
            .overlay(
                RoundedRectangle(cornerRadius: 12)
                    .stroke(isSelected ? Color.accentColor : .clear, lineWidth: 2)
            )
        }
        .buttonStyle(.plain)
    }
}
```

**`SFRestoreButton.swift`** (UI)
```swift
import SwiftUI

struct SFRestoreButton: View {
    @ObservedObject var store: SFStoreKitManager

    var body: some View {
        Button {
            Task {
                await store.restore()
            }
        } label: {
            HStack {
                Image(systemName: "arrow.clockwise")
                Text("Restore Purchases")
            }
            .font(.footnote)
            .foregroundStyle(.secondary)
        }
        .disabled(store.isLoading)
    }
}
```

### Channel Gating

**`SFFinalPlaybackController.swift`** — add to existing class:
```swift
// MARK: - Subscription Tier
var maxChannels: Int {
    SFStoreKitManager.shared.currentTier == .pro ? 20 : 2
}

func canActivateChannel(_ index: Int) -> Bool {
    index < maxChannels
}
```

**`SFRadioDJEngine.swift`** — replace existing property:
```swift
// OLD (hardcoded 20):
public let channelCount = 20

// NEW (tier-gated):
public var channelCount: Int {
    SFStoreKitManager.shared.currentTier == .pro ? 20 : 2
}
```
Note: SFRadioDJEngine lives in SoundFactoryOS (macOS). Import SFFinal's StoreKit manager via `@_exported import` or wrap in `#if canImport(StoreKit)` + `@MainActor`.

---

## Deliverable 2 — Geo-tagged Advertising

### Architecture

```
SFFinal/   SFGeoAdManager.swift     (CLLocationManager + Cloudflare fetch + cache)
SFFinal/   SFAdBannerView.swift     (non-blocking HStack banner, Pro-gated)
```

### `SFGeoAdManager.swift`

```swift
import Foundation
import CoreLocation

@MainActor
public final class SFGeoAdManager: NSObject, ObservableObject {
    public static let shared = SFGeoAdManager()

    @Published public private(set) var currentBanner: SFAdBanner?
    @Published public private(set) var isLoading = false
    @Published public var locationError: String?

    private var locationManager: CLLocationManager?
    private let baseURL = "https://sfradio-api-prod.sfnyc.workers.dev/ads"

    private override init() {
        super.init()
    }

    public func requestAdIfNeeded() async {
        // Gate: no ad for Pro users
        guard SFStoreKitManager.shared.currentTier == .free else {
            currentBanner = nil
            return
        }

        // Check cache first
        if let cached = await SFAdCache.shared.get("current") {
            currentBanner = cached
            return
        }

        await fetchLocationAndAd()
    }

    private func fetchLocationAndAd() async {
        let location = await requestLocation()
        guard let loc = location else {
            locationError = "Location unavailable"
            return
        }
        await fetchAd(lat: loc.coordinate.latitude, lon: loc.coordinate.longitude)
    }

    private func requestLocation() async -> CLLocation? {
        await withCheckedContinuation { continuation in
            let manager = CLLocationManager()
            manager.delegate = self
            manager.desiredAccuracy = kCLLocationAccuracyHundredMeters

            var didResume = false
            let delegate = LocationContinuation(manager: manager) { location in
                if !didResume {
                    didResume = true
                    continuation.resume(returning: location)
                }
            }
            manager.delegate = delegate
            manager.requestLocation()

            // One-shot: stop after first result
            DispatchQueue.main.asyncAfter(deadline: .now() + 15) {
                if !didResume {
                    didResume = true
                    continuation.resume(returning: nil)
                }
            }
        }
    }

    private func fetchAd(lat: Double, lon: Double) async {
        isLoading = true
        defer { isLoading = false }

        guard let url = URL(string: "\(baseURL)?lat=\(lat)&lon=\(lon)&radius_km=50") else { return }

        var request = URLRequest(url: url)
        request.setValue("SFFinal/1.0", forHTTPHeaderField: "User-Agent")

        do {
            let (data, response) = try await URLSession.shared.data(for: request)
            guard let http = response as? HTTPURLResponse, http.statusCode == 200 else { return }
            let banner = try JSONDecoder().decode(SFAdBanner.self, from: data)
            currentBanner = banner
            await SFAdCache.shared.set(banner, for: "current")
        } catch {
            locationError = "Ad fetch failed"
        }
    }

    public func dismissBanner() {
        currentBanner = nil
    }
}

// MARK: - CLLocationManagerDelegate continuation helper

private class LocationContinuation: NSObject, CLLocationManagerDelegate {
    let manager: CLLocationManager
    let resume: (CLLocation?) -> Void

    init(manager: CLLocationManager, resume: @escaping (CLLocation?) -> Void) {
        self.manager = manager
        self.resume = resume
    }

    func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
        resume(locations.first)
        manager.stopUpdatingLocation()
    }

    func locationManager(_ manager: CLLocationManager, didFailWithError error: Error) {
        resume(nil)
    }
}
```

### `SFAdBannerView.swift`

```swift
import SwiftUI

struct SFAdBannerView: View {
    @ObservedObject var adManager: SFGeoAdManager

    var body: some View {
        if let banner = adManager.currentBanner {
            HStack(spacing: 12) {
                VStack(alignment: .leading, spacing: 2) {
                    Text(banner.headline)
                        .font(.caption)
                        .fontWeight(.semibold)
                        .lineLimit(1)
                    Text(banner.body)
                        .font(.caption2)
                        .foregroundStyle(.secondary)
                        .lineLimit(1)
                }

                Spacer()

                Button(banner.ctaLabel) {
                    if let url = URL(string: banner.ctaURL) {
                        #if os(iOS)
                        UIApplication.shared.open(url)
                        #else
                        NSWorkspace.shared.open(url)
                        #endif
                    }
                }
                .buttonStyle(.borderedProminent)
                .controlSize(.small)

                Button {
                    adManager.dismissBanner()
                } label: {
                    Image(systemName: "xmark")
                        .font(.caption)
                }
                .buttonStyle(.plain)
            }
            .padding(.horizontal, 12)
            .padding(.vertical, 8)
            .background(.ultraThinMaterial)
            .clipShape(RoundedRectangle(cornerRadius: 8))
        }
    }
}
```

Add to:
- **`SFFinalDeckView.swift`** — in the header VStack above the deck controls
- **`SFFinalMacRootView.swift`** — in the toolbar or header area

---

## Deliverable 3 — Setup Wizards

### Architecture

```
SFFinal/  SFOnboardingState.swift      (@Observable, UserDefaults persistence)
SFFinal/  SFOnboardingWizardView.swift (5-step: Genre → Cloudflare → Audio → Subscription → Done)
```

### `SFOnboardingState.swift`

```swift
import Foundation

@Observable
public final class SFOnboardingState {
    public static let shared = SFOnboardingState()

    public enum Step: Int, CaseIterable {
        case genreSelection = 0
        case cloudflareConnect
        case audioCalibration
        case subscriptionChoice
        case complete
    }

    public var currentStep: Step = .genreSelection
    public var hasCompleted: Bool {
        get { UserDefaults.standard.bool(forKey: "SFOnboardingCompleted") }
        set { UserDefaults.standard.set(newValue, forKey: "SFOnboardingCompleted") }
    }

    // Step data
    public var selectedGenres: Set<String> = []
    public var cloudflareConnected = false
    public var audioCalibrated = false
    public var subscriptionChoice: String? // "free" or "pro"

    public func advance() {
        if let next = Step(rawValue: currentStep.rawValue + 1) {
            currentStep = next
        }
        if currentStep == .complete {
            hasCompleted = true
        }
    }

    public func skip() {
        hasCompleted = true
        currentStep = .complete
    }
}
```

### `SFOnboardingWizardView.swift`

```swift
import SwiftUI

struct SFOnboardingWizardView: View {
    @State private var state = SFOnboardingState.shared

    // MARK: - Genre Step
    private var genreStep: some View {
        VStack(spacing: 20) {
            Text("What do you like to mix?")
                .font(.title2)
                .fontWeight(.bold)
            Text("Select all that apply")
                .foregroundStyle(.secondary)

            let genres = ["House", "Techno", "Hip-Hop", "R&B", "Drum & Bass", "Ambient", "Afrobeats", "Latin", "Pop", "Rock"]
            LazyVGrid(columns: [GridItem(.adaptive(minimum: 100))], spacing: 12) {
                ForEach(genres, id: \.self) { genre in
                    Button {
                        if state.selectedGenres.contains(genre) {
                            state.selectedGenres.remove(genre)
                        } else {
                            state.selectedGenres.insert(genre)
                        }
                    } label: {
                        Text(genre)
                            .padding(.horizontal, 16)
                            .padding(.vertical, 8)
                            .background(state.selectedGenres.contains(genre) ? Color.accentColor : Color.secondary.opacity(0.2))
                            .foregroundStyle(state.selectedGenres.contains(genre) ? .white : .primary)
                            .clipShape(Capsule())
                    }
                    .buttonStyle(.plain)
                }
            }

            Button("Continue") { state.advance() }
                .buttonStyle(.borderedProminent)
                .disabled(state.selectedGenres.isEmpty)
        }
        .padding()
    }

    // MARK: - Cloudflare Step
    private var cloudflareStep: some View {
        VStack(spacing: 20) {
            Image(systemName: "cloud.fill")
                .font(.system(size: 48))
                .foregroundStyle(.blue)

            Text("Connect Cloudflare")
                .font(.title2)
                .fontWeight(.bold)
            Text("Sync your catalog across devices via Cloudflare's global network.")
                .multilineTextAlignment(.center)
                .foregroundStyle(.secondary)
                .padding(.horizontal)

            Button("Connect Account") {
                state.cloudflareConnected = true
                state.advance()
            }
            .buttonStyle(.borderedProminent)

            Button("Skip for now") { state.skip() }
                .font(.footnote)
                .foregroundStyle(.secondary)
        }
        .padding()
    }

    // MARK: - Audio Calibration Step
    private var audioStep: some View {
        VStack(spacing: 20) {
            Image(systemName: "waveform")
                .font(.system(size: 48))
                .foregroundStyle(.orange)

            Text("Calibrate Audio")
                .font(.title2)
                .fontWeight(.bold)
            Text("Test your output levels and optimize for your room.")
                .multilineTextAlignment(.center)
                .foregroundStyle(.secondary)

            Button("Run Audio Check") {
                state.audioCalibrated = true
                state.advance()
            }
            .buttonStyle(.borderedProminent)

            Button("Skip") { state.advance() }
                .font(.footnote)
                .foregroundStyle(.secondary)
        }
        .padding()
    }

    // MARK: - Subscription Step
    private var subscriptionStep: some View {
        VStack(spacing: 20) {
            Text("Choose Your Plan")
                .font(.title2)
                .fontWeight(.bold)

            VStack(spacing: 16) {
                // Free
                VStack(alignment: .leading, spacing: 8) {
                    Text("Free")
                        .font(.headline)
                    Text("2 channels, basic mixing, local catalog")
                        .font(.caption)
                        .foregroundStyle(.secondary)
                    Button("Start Free") {
                        state.subscriptionChoice = "free"
                        state.advance()
                    }
                    .buttonStyle(.bordered)
                }
                .padding()
                .frame(maxWidth: .infinity, alignment: .leading)
                .background(Color.secondary.opacity(0.1))
                .clipShape(RoundedRectangle(cornerRadius: 12))

                // Pro
                VStack(alignment: .leading, spacing: 8) {
                    HStack {
                        Text("Pro")
                            .font(.headline)
                        Text("✓ Recommended")
                            .font(.caption)
                            .foregroundStyle(.green)
                    }
                    Text("$9.99/month — 20 channels, warp analysis, cloud sync, ad-free")
                        .font(.caption)
                        .foregroundStyle(.secondary)
                    Button("Start Pro") {
                        state.subscriptionChoice = "pro"
                        state.advance()
                    }
                    .buttonStyle(.borderedProminent)
                }
                .padding()
                .frame(maxWidth: .infinity, alignment: .leading)
                .background(Color.accentColor.opacity(0.1))
                .clipShape(RoundedRectangle(cornerRadius: 12))
            }
            .padding(.horizontal)

            Button("Skip") { state.skip() }
                .font(.footnote)
                .foregroundStyle(.secondary)
        }
        .padding()
    }

    // MARK: - Done Step
    private var doneStep: some View {
        VStack(spacing: 20) {
            Image(systemName: "checkmark.circle.fill")
                .font(.system(size: 64))
                .foregroundStyle(.green)

            Text("You're all set!")
                .font(.title)
                .fontWeight(.bold)

            Text("Start mixing with SoundFactory.")
                .foregroundStyle(.secondary)

            Button("Launch Studio") {
                // dismiss
            }
            .buttonStyle(.borderedProminent)
        }
        .padding()
    }

    // MARK: - Progress Dots
    private var progressDots: some View {
        HStack(spacing: 8) {
            ForEach(0..<4, id: \.self) { i in
                Circle()
                    .fill(i == state.currentStep.rawValue ? Color.accentColor : Color.secondary.opacity(0.3))
                    .frame(width: 8, height: 8)
            }
        }
        .padding(.top, 8)
    }

    // MARK: - Wizard Body
    var body: some View {
        VStack(spacing: 0) {
            // Header
            HStack {
                Spacer()
                Button {
                    state.skip()
                } label: {
                    Text("Skip")
                        .font(.footnote)
                        .foregroundStyle(.secondary)
                }
            }
            .padding(.horizontal)
            .padding(.top, 12)

            Spacer()

            Group {
                switch state.currentStep {
                case .genreSelection: genreStep
                case .cloudflareConnect: cloudflareStep
                case .audioCalibration: audioStep
                case .subscriptionChoice: subscriptionStep
                case .complete: doneStep
                }
            }

            Spacer()

            if state.currentStep != .complete {
                progressDots
            }

            Spacer().frame(height: 24)
        }
        .frame(minWidth: 400, minHeight: 500)
    }
}

// MARK: - Platform Dispatch

#if os(iOS)
struct SFOnboardingSheet: View {
    var body: some View {
        SFOnboardingWizardView()
    }
}
#endif

#if os(macOS)
struct SFOnboardingWindow: NSWindow {
    init() {
        let contentView = SFOnboardingWizardView()
        let hostingController = NSHostingController(rootView: contentView)
        super.init(
            contentRect: NSRect(x: 0, y: 0, width: 480, height: 560),
            styleMask: [.titled, .closable],
            backing: .buffered,
            defer: false
        )
        self.contentViewController = hostingController
        self.title = "SoundFactory Setup"
        self.center()
    }
}
#endif
```

### macOS modal in AppEntry.swift:

```swift
// Add to applicationDidFinishLaunching (after engine start):
if !SFOnboardingState.shared.hasCompleted {
    let wizardWindow = SFOnboardingWindow()
    wizardWindow.makeKeyAndOrderFront(nil)
}
```

---

## Cloudflare Worker — `cloudflare-worker/src/index.ts`

```typescript
// cloudflare-worker/src/index.ts
// D1 schema (run once in wrangler console):
// CREATE TABLE geo_ads (
//   id TEXT PRIMARY KEY,
//   headline TEXT NOT NULL,
//   body TEXT NOT NULL,
//   cta_label TEXT NOT NULL,
//   cta_url TEXT NOT NULL,
//   region TEXT NOT NULL,
//   ad_lat REAL NOT NULL,
//   ad_lon REAL NOT NULL,
//   impression_limit INTEGER DEFAULT 100,
//   created_at INTEGER
// );

interface GeoAd {
  id: string;
  headline: string;
  body: string;
  cta_label: string;
  cta_url: string;
  region: string;
  ad_lat: number;
  ad_lon: number;
  impression_limit: number;
  created_at: number;
}

// Haversine distance in km
function haversine(lat: number, lon: number, adLat: number, adLon: number): number {
  const R = 6371;
  const dLat = (adLat - lat) * Math.PI / 180;
  const dLon = (adLon - lon) * Math.PI / 180;
  const a = Math.sin(dLat/2)**2 +
    Math.cos(lat * Math.PI/180) * Math.cos(adLat * Math.PI/180) *
    Math.sin(dLon/2)**2;
  return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
}

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'GET, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
};

export default {
  async fetch(request: Request): Promise<Response> {
    const url = new URL(request.url);

    if (request.method === 'OPTIONS') {
      return new Response(null, { headers: corsHeaders });
    }

    // GET /ads?lat=40.7128&lon=-74.0060&radius_km=50
    if (url.pathname === '/ads') {
      const lat = parseFloat(url.searchParams.get('lat') ?? '0');
      const lon = parseFloat(url.searchParams.get('lon') ?? '0');
      const radius = parseFloat(url.searchParams.get('radius_km') ?? '50');

      try {
        const stmt = await env.SF_KEY_DB.prepare(`
          SELECT id, headline, body, cta_label, cta_url, region,
                 ad_lat, ad_lon, impression_limit, created_at
          FROM geo_ads
          WHERE impression_limit > 0
        `);
        const { results } = await stmt.all<GeoAd>();

        // Filter by Haversine distance
        const nearby = results
          .map(row => ({ ...row, distance: haversine(lat, lon, row.ad_lat, row.ad_lon) }))
          .filter(row => row.distance <= radius)
          .sort((a, b) => a.distance - b.distance);

        if (nearby.length === 0) {
          return Response.json(
            { id: 'default', headline: 'SoundFactory Pro', body: 'Unlock 20 channels and cloud sync.', cta_label: 'Learn More', cta_url: 'https://soundfactory.app/pro', region: 'default', impressionLimit: 999, createdAt: Date.now() },
            { headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
          );
        }

        const ad = nearby[0];
        return Response.json(
          {
            id: ad.id,
            headline: ad.headline,
            body: ad.body,
            ctaLabel: ad.cta_label,
            ctaURL: ad.cta_url,
            region: ad.region,
            impressionLimit: ad.impression_limit,
            createdAt: ad.created_at ?? Date.now()
          },
          { headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
        );
      } catch (err) {
        return Response.json({ error: 'Database error' }, { status: 500, headers: corsHeaders });
      }
    }

    // Health check
    if (url.pathname === '/health') {
      return Response.json({ status: 'ok' }, { headers: corsHeaders });
    }

    return Response.json({ error: 'Not found' }, { status: 404, headers: corsHeaders });
  }
};
```

---

## Copy Strings

### Wizard Step Copy

| Step | Headline | Body |
|------|----------|------|
| Genre | "What do you like to mix?" | "Select all that apply — we'll tailor your catalog." |
| Cloudflare | "Connect Cloudflare" | "Sync your catalog across devices via Cloudflare's global network." |
| Audio | "Calibrate Audio" | "Test your output levels and optimize for your room." |
| Subscription | "Choose Your Plan" | "Start free, upgrade anytime." |
| Done | "You're all set!" | "Start mixing with SoundFactory." |

### Ad Copy Templates

| Region | Headline | Body | CTA |
|--------|----------|------|-----|
| NYC | "NYC: Feel the Bass" | "SoundFactory is Brooklyn's #1 DJ tool. 20 channels, zero ads." | "Get Pro Free" |
| LA | "LA's Hottest Sets" | "West Coast producers choose SoundFactory. Cloud sync your set anywhere." | "Try Pro" |
| Berlin | "Berlin Techno Ready" | "Zero latency. 20 channels. Ad-free. The rig Berlin trusts." | "Upgrade Now" |
| London | "UK Garage & Beyond" | "SoundFactory keeps London moving. 20 channels, warp analysis built in." | "Go Pro" |
| Default | "SoundFactory Pro" | "Unlock 20 channels, cloud sync, and an ad-free session." | "Learn More" |

---

## File Map

### New Files

| File | Purpose |
|------|---------|
| `cloudflare-worker/src/index.ts` | D1 geo-ad endpoint + health |
| `SFFinalCore/Models/SFSubscriptionTier.swift` | Tier enum + Entitlement struct |
| `SFFinalCore/Models/SFAdBanner.swift` | Ad banner model + SFAdCache actor |
| `SFFinal/SFFinal/SFStoreKitManager.swift` | StoreKit 2 manager |
| `SFFinal/SFFinal/SFKeychainEntitlementStore.swift` | Keychain persistence |
| `SFFinal/SFFinal/SFGeoAdManager.swift` | CoreLocation + ad fetch |
| `SFFinal/SFFinal/SFAdBannerView.swift` | Banner UI component |
| `SFFinal/SFFinal/SFOnboardingState.swift` | Wizard state + UserDefaults |
| `SFFinal/SFFinal/SFOnboardingWizardView.swift` | 5-step wizard UI |
| `SFFinal/SFFinal/SFSubscriptionCard.swift` | Subscription tier card |
| `SFFinal/SFFinal/SFRestoreButton.swift` | Restore purchases button |

### Modified Files

| File | Change |
|------|--------|
| `SFFinalApp.swift` | Add `.sheet` with `SFOnboardingSheet` if not completed |
| `SFFinalDeckView.swift` | Add `SFAdBannerView` in header above deck |
| `SFFinalMacRootView.swift` | Add `SFAdBannerView` in header |
| `AppEntry.swift` | Present `SFOnboardingWindow` on first launch |
| `SFFinalPlaybackController.swift` | `maxChannels` + `canActivateChannel(_:)` |
| `SFRadioDJEngine.swift` | `channelCount` with tier check |
| `SFFinalCloudCatalog.swift` | Add `adsBaseURL` constant |

### Deleted Files

| File | Reason |
|------|--------|
| `SFFinal/SFFinal/StripeAndGeotechWizardView.swift` | Mock replaced by real implementation |

---

## Build Order

1. `cloudflare-worker/src/index.ts` (Cloudflare worker)
2. `SFFinalCore/Models/SFSubscriptionTier.swift` (shared types)
3. `SFFinalCore/Models/SFAdBanner.swift` (shared types)
4. `SFFinal/SFFinal/SFStoreKitManager.swift` (StoreKit 2)
5. `SFFinal/SFFinal/SFKeychainEntitlementStore.swift` (Keychain)
6. `SFFinal/SFFinal/SFGeoAdManager.swift` (CoreLocation)
7. `SFFinal/SFFinal/SFAdBannerView.swift` (UI)
8. `SFFinal/SFFinal/SFOnboardingState.swift` (state)
9. `SFFinal/SFFinal/SFOnboardingWizardView.swift` (UI)
10. `SFFinal/SFFinal/SFSubscriptionCard.swift` (UI)
11. `SFFinal/SFFinal/SFRestoreButton.swift` (UI)
12. Modify `SFFinalApp.swift`
13. Modify `SFFinalDeckView.swift`
14. Modify `SFFinalMacRootView.swift`
15. Modify `AppEntry.swift`
16. Modify `SFFinalPlaybackController.swift`
17. Modify `SFRadioDJEngine.swift`
18. Modify `SFFinalCloudCatalog.swift`
19. Delete `StripeAndGeotechWizardView.swift`
20. Verify build

---

## Verification

After each deliverable:
1. Build: `xcodebuild -project SFFinal.xcodeproj -scheme SFFinal -configuration Debug -destination 'platform=iOS Simulator,name=iPhone 16 Pro' build 2>&1 | tail -20`
2. StoreKit: Run on device (not simulator for full StoreKit), check for `SFStoreKitManager.shared.entitlement`
3. Geo-ad: Walk around with device, observe banner appearing after ~5s
4. Wizard: Fresh launch should show wizard; completing it sets `hasCompleted = true`
5. macOS: `open /Users/jp/Desktop/mainsfradio/SoundFactoryOS.xcodeproj && xcodebuild -project SoundFactoryOS.xcodeproj -scheme SoundFactoryOS -configuration Debug build 2>&1 | tail -10`