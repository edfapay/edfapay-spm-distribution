# EdfaPay Payment Gateway iOS SDK — Swift Package Manager distribution

[![Swift Package Manager](https://img.shields.io/badge/SPM-compatible-orange?logo=swift)](#1-installation)
[![iOS](https://img.shields.io/badge/iOS-14.0%2B-lightgrey?logo=apple)](#compatibility-matrix)
[![Swift](https://img.shields.io/badge/Swift-5.9%2B-orange?logo=swift)](#compatibility-matrix)
[![Xcode](https://img.shields.io/badge/Xcode-15%2B-blue?logo=xcode)](#compatibility-matrix)
[![License](https://img.shields.io/badge/License-Apache_2.0-lightgrey.svg)](https://www.apache.org/licenses/LICENSE-2.0)

This repository is the **Swift Package Manager distribution** for the EdfaPay Payment Gateway SDK on iOS. The framework itself is built upstream from a Kotlin Multiplatform codebase and shipped here as a prebuilt XCFramework — no source code lives here. Add it to your app via SPM, `import edfapay_pg_sdk`, and you get the full checkout, Apple Pay, transaction-lifecycle, and 3-D Secure 2 surface through a single entry point: `EdfaPgSdk.shared`.

> **Maintainer:** EdfaPay · **Status:** GA · **Support:** integration@edfapay.com

---

## Table of contents

1. [Highlights](#highlights)
2. [Compatibility matrix](#compatibility-matrix)
3. [Quickstart](#quickstart)
4. [Public API surface](#public-api-surface)
5. [Installation](#1-installation)
6. [Initialise once](#2-initialise-once)
7. [Bundled card checkout](#3-bundled-card-checkout)
   - [Results](#31-results) · [Closing the screen](#32-closing-the-screen) · [Cancel](#33-cancel) · [Optional settings](#34-optional-settings) · [Result URLs](#35-result-urls) · [Order id](#36-order-id) · [Pending payment](#37-pending-payment-after-the-app-was-closed)
8. [Apple Pay](#4-apple-pay)
9. [Direct sale (headless)](#5-direct-sale-headless)
10. [Post-sale operations](#6-post-sale-operations)
11. [Query transactions](#7-query-transactions)
12. [External payments (tabby / tamara / checkout / SADAD)](#8-external-payments-tabby--tamara--checkout--sadad)
13. [Environments](#9-environments)
14. [Security & compliance](#10-security--compliance)
15. [Error handling](#11-error-handling)
16. [Test cards & sandbox](#12-test-cards--sandbox)
17. [Versioning & releases](#13-versioning--releases)
18. [License & support](#14-license--support)

---

## Highlights

- **Prebuilt XCFramework.** Two slices — `ios-arm64` (device) and `ios-arm64-simulator` (Apple Silicon simulator). Nothing to compile locally.
- **Drop-in checkout UI.** A themeable card-input flow (three pre-built designs, English / Arabic) with built-in 3-D Secure 2 WebView handling. Presented as a full-screen `UIViewController`; you close it in `onDismiss`.
- **Headless mode.** Bypass the bundled UI when you already have a checkout — go straight to `EdfaPgSdk.shared.sale(...)` with your own card capture.
- **Apple Pay, natively.** Wired to `PKPaymentAuthorizationViewController` via `EdfaApplePaySheet`; you bring the merchant ID, the SDK drives the sheet and the decrypted-payload sale.
- **Full lifecycle.** Authorise, capture, refund, void, and recurring / MIT charges through one `async`-friendly Swift API.
- **External payment providers.** One unified call (`externalPayment`) routes to **tabby**, **tamara**, hosted **checkout** links, or **SADAD** — pick the provider via an enum, the SDK handles the body shape and path.
- **Ledger queries.** Paginated transaction search plus single-row helpers by UUID, merchant `orderId`, or RRN.
- **Security-first logging.** Curl-style request logs with API key, PAN (last-4 preserved), CVV, and recurring token redaction — opt-in via `enableLogs`.
- **Async / await.** Every transaction call is a Swift `async throws` method.

---

## Compatibility matrix

| Component | Minimum | Verified |
|---|---|---|
| iOS deployment target | **14.0** | 17.x |
| Swift | **5.9** | 5.10 |
| Xcode | **15.0** | 15.4+ |
| Swift tools (`Package.swift`) | **5.9** | — |
| Architectures | `ios-arm64` (device), `ios-arm64-simulator` (Apple Silicon simulator) | — |

> Intel Mac simulators (`ios-x64-simulator`) are not shipped by default. If you need that slice, contact EdfaPay support — it can be re-enabled at build time.

---

## Quickstart

**Goal:** add the package, initialise the SDK, and take your first SAR 1.00 sale in under five minutes.

### 1. Add the package

In Xcode: **File → Add Packages…**

```
https://github.com/edfapay/edfapay-spm-distribution.git
```

Pin to an exact version (recommended) — e.g. `Exact: 1.0.0-beta.4`. See [§1 Installation](#1-installation) for `Package.swift` and debug-variant pinning.

### 2. Initialise

```swift
import edfapay_pg_sdk

@main
struct iOSApp: App {
    init() {
        EdfaPgSdk.shared.enableLogs = true                  // optional
        EdfaPgSdk.shared.initialize(
            apiKey:  "YOUR_X_API_KEY",
            baseUrl: "https://app-api.edfapay.com"
        )
    }
    var body: some Scene { WindowGroup { ContentView() } }
}
```

### 3. Take a sale

```swift
Task {
    let result = try await EdfaPgSdk.shared.sale(request: saleRequest)
    // result is a JsonObject — read fields as needed
}
```

Full snippets in [§3 Bundled card checkout](#3-bundled-card-checkout) and [§5 Direct sale](#5-direct-sale-headless).

---

## Public API surface

The entire public API is reached through `EdfaPgSdk.shared` and the `CardPay` builder it hands you.

| Group | Entry point |
|---|---|
| Lifecycle | `EdfaPgSdk.shared.initialize(apiKey:baseUrl:)` · `EdfaPgSdk.shared.reinitialize(apiKey:baseUrl:)` · `EdfaPgSdk.shared.enableLogs` |
| Bundled card-pay UI | `EdfaPgSdk.shared.CardPay()` builder + `EdfaPayUi().create(onDismiss:)` · optional `setResultAnimation(enabled:)`, `setAutoClose(enabled:)` |
| Pending payment | `EdfaPgSdk.shared.checkPendingPayment(onSuccess:onFailure:onNone:)` — call once at app start (§3.7) |
| Direct sale | `EdfaPgSdk.shared.sale(request:)` |
| Apple Pay | `EdfaPgSdk.shared.applePay(request:)` + `EdfaApplePaySheet().present(…)` |
| Post-sale operations | `EdfaPgSdk.shared.void(transactionId:)` · `capture(transactionId:amount:)` · `refund(transactionId:amount:)` · `recurring(recurringRequest:)` |
| External payments | `EdfaPgSdk.shared.externalPayment(request:)` — tabby / tamara / hosted checkout / SADAD via `ExternalPaymentMethod` |
| Query | `EdfaPgSdk.shared.getTransactions(filter:)` · `getTransactionById(id:)` · `getTransactionByOrderId(orderId:)` · `getTransactionByRrn(rrn:)` |

All transaction calls are `async throws` — invoke from a Swift `Task { try await … }`.

### Public types

`TransactionFilter`, `PageDto`, `SaleRequest`, `ApplePayRequest`, `RecurringRequest`, `Order`, `EdfaPgSaleOrder`, `EdfaPgPayer`, `EdfaPgPayerOptions`, `EdfaPgCard`, `Extra`, `EdfaPayDesignType`, `EdfaPayLanguage`, `EdfaPgSdkIsNotInitializedException`, `ExternalPaymentMethod`, `ExternalPaymentRequest`, `ExternalPaymentAdditionalData`, `InvoiceDto`, `LineItemDto`, `CustomerDto`, `BillingAddressDto`, `CardDto`, `ApplePayCustomerDto`, `ApplePayCardDto`, `EdfaPayUi`, `EdfaApplePaySheet`.

---

## 1. Installation

The package exposes one product — `edfapay_pg_sdk` — backed by a `.binaryTarget` that points at the prebuilt XCFramework zip committed alongside `Package.swift` at each release tag.

### Two release variants per version

Every version is published as **two annotated tags**:

| Tag | Symbols | When to use |
|---|---|---|
| `<version>` (e.g. `1.0.0-beta.4`) | dSYMs stripped | Production builds. Smaller binary, no symbolication of crashes inside the SDK. |
| `debug-<version>` (e.g. `debug-1.0.0-beta.4`) | Full dSYMs | Active development / local debugging. Larger binary, symbolicates into SDK frames. |

Pick the variant per build configuration — most teams pin to the release tag and lean on Apple's crash reports + the gateway dashboard for production incidents.

### 1.1 Adding via Xcode UI

**File → Add Packages…** and enter:

```
https://github.com/edfapay/edfapay-spm-distribution.git
```

Choose **Exact Version** and enter the tag (e.g. `1.0.0-beta.4`). Add the **`edfapay_pg_sdk`** product to your app target.

### 1.2 Adding via `Package.swift`

```swift
// swift-tools-version:5.9
import PackageDescription

let package = Package(
    name: "YourApp",
    platforms: [.iOS(.v14)],
    dependencies: [
        .package(
            url: "https://github.com/edfapay/edfapay-spm-distribution.git",
            exact: "1.0.0-beta.4"           // or "debug-1.0.0-beta.4" for symbols
        )
    ],
    targets: [
        .target(
            name: "YourApp",
            dependencies: [
                .product(name: "edfapay_pg_sdk", package: "edfapay-spm-distribution")
            ]
        )
    ]
)
```

### 1.3 What gets linked

The package vends a `.binaryTarget` that resolves at fetch time. SPM extracts `edfapay_pg_sdk.xcframework.zip` into your DerivedData and links `edfapay_pg_sdk.framework` into your app. The Swift module name is **`edfapay_pg_sdk`** — that's what you `import`.

```swift
import edfapay_pg_sdk
```

> The CocoaPods pod (named `EdfaPayPgSdk`) and any prior manual XCFramework drop both expose the same `edfapay_pg_sdk` module — code written against one channel is source-compatible across all three.

---

## 2. Initialise once

Initialise from your app entry point (SwiftUI `App.init()`, or `application(_:didFinishLaunchingWithOptions:)` in UIKit). The SDK is process-wide and cannot be re-initialised with the same `initialize` call — use `reinitialize(...)` only if you genuinely need to rotate credentials at runtime (e.g. switching merchant accounts).

```swift
import edfapay_pg_sdk
import SwiftUI

@main
struct iOSApp: App {
    init() {
        #if DEBUG
        EdfaPgSdk.shared.enableLogs = true                  // redacted curl-style logs
        #endif
        EdfaPgSdk.shared.initialize(
            apiKey:  "YOUR_X_API_KEY",
            baseUrl: "https://app-api.edfapay.com"
        )
    }
    var body: some Scene { WindowGroup { ContentView() } }
}
```

Any later call without a successful `initialize` throws `EdfaPgSdkIsNotInitializedException`.

---

## 3. Bundled card checkout

`EdfaPayUi().create(onDismiss:)` returns a `UIViewController` with the whole checkout (card form, 3-D Secure,
result). Build a new `CardPay` for every checkout, right before `create` (the controller shows the `CardPay` built
last). **You close the controller in `onDismiss`.**

```swift
import edfapay_pg_sdk
import UIKit

final class CheckoutViewController: UIViewController {
    private var result: Any?          // the record or message from the result callback
    private var paid = false

    func startCheckout(order: EdfaPgSaleOrder, payer: EdfaPgPayer) {
        result = nil; paid = false

        let cardPay = EdfaPgSdk.shared.CardPay()
        _ = cardPay.setOrder(order: order)                 // order.id = your order id, see §3.6
        _ = cardPay.setPayer(payer: payer)
        _ = cardPay.setDesignType(designType: EdfaPayDesignType.one)   // .one | .two | .three
        _ = cardPay.setLanguage(language: EdfaPayLanguage.en)           // .en | .ar
        _ = cardPay.setAuth(auth: false)                                // true = pre-auth (capture later)
        _ = cardPay.onTransactionSuccess(callback: { [weak self] value in
            let record = value as? [String: Any]
            self?.paid = (record?["paymentStatus"] as? String) == "APPROVED"
            self?.result = value
        })
        _ = cardPay.onTransactionFailure(callback: { [weak self] value in
            self?.result = value              // declined record, or "Payment result unknown: …"
        })

        let checkout = EdfaPayUi().create(onDismiss: { [weak self] in
            guard let self else { return }
            self.dismiss(animated: true) { self.showOutcome() }   // you close the SDK screen
        })
        checkout.modalPresentationStyle = .fullScreen
        present(checkout, animated: true)
    }

    private func showOutcome() {
        if paid {
            // Paid. Send transactionId / your order id to your server; ship after it confirms.
        } else if result == nil {
            // Cancelled (✕ / swipe / back): not paid in this checkout.
        } else {
            // Declined, or not confirmed ("Payment result unknown"): check on your server before a new payment.
        }
    }
}
```

**SwiftUI**

```swift
import SwiftUI
import edfapay_pg_sdk

struct EdfaCheckoutView: UIViewControllerRepresentable {
    let order: EdfaPgSaleOrder
    let payer: EdfaPgPayer
    let onResult: (_ paid: Bool, _ value: Any?) -> Void
    let onDismiss: () -> Void

    func makeUIViewController(context: Context) -> UIViewController {
        let cardPay = EdfaPgSdk.shared.CardPay()           // new per checkout, built right before create
        _ = cardPay.setOrder(order: order)
        _ = cardPay.setPayer(payer: payer)
        _ = cardPay.onTransactionSuccess(callback: { value in
            onResult(((value as? [String: Any])?["paymentStatus"] as? String) == "APPROVED", value)
        })
        _ = cardPay.onTransactionFailure(callback: { value in onResult(false, value) })
        return EdfaPayUi().create(onDismiss: onDismiss)
    }
    func updateUIViewController(_ controller: UIViewController, context: Context) {}
}

// In your view:
//   .fullScreenCover(isPresented: $showCheckout) {
//       EdfaCheckoutView(order: order, payer: payer,
//                        onResult: { paid = $0; result = $1 },
//                        onDismiss: { showCheckout = false })     // you close the screen here
//           .ignoresSafeArea()
//   }
```

### 3.1 Results

One checkout gives **at most one** result callback, then `onDismiss` once. Callbacks arrive on the main thread.

| What happened | Callbacks | Means |
|---|---|---|
| Approved | `onTransactionSuccess(record)` → `onDismiss` | Paid (`paymentStatus == "APPROVED"`). Confirm on your server before you ship. |
| Declined (issuer, failed 3-D Secure) | `onTransactionFailure(record)` → `onDismiss` | Not paid. `paymentStatus` `DECLINED` (or `FAILED`, `REJECTED`, …), `reason` says why. |
| Result not confirmed | `onTransactionFailure(value)` → `onDismiss` | **Unknown, may still be paid.** The record with a `message` key, or a `String`, starting with `Payment result unknown` / `Payment status unknown`. Check on your server before charging again. |
| Rejected before 3-D Secure (bad data, order id refused, offline) | `onTransactionFailure(String)` → `onDismiss` | Not paid. |
| Cancelled (✕, swipe-down, closing the 3-DS page) | `onDismiss` only | Not paid in this checkout. |

The SDK never calls both callbacks, never calls one twice, and never returns to the card form or sends a second
sale after a result.

**The record** is a plain `[String: Any]` (`NSDictionary` of `String`, `NSNumber`, `NSNull`), so
`(value as? [String: Any])?["paymentStatus"] as? String` works (1.0.0-beta.3 passed Kotlin `JsonElement` values, so
`as? String` was always `nil`). Keys: `transactionId`, `orderId` (your order id), `amount` (number), `currency`,
`paymentStatus`, `transactionStatus`, `status` (`ACTIVE` / `PAID` / `FAILED` / `CANCELLED`, informational),
`reason` (decline reason), `rrn`, and `message` on a not-confirmed failure. Any value can be `NSNull`; new keys may be added.

**The status rule.** `paymentStatus` is the outcome: `APPROVED` = paid; `DECLINED` / `FAILED` / `REJECTED` /
`CANCELLED` / … = declined; `REDIRECT`, `PENDING` or no value = not settled. **Do not use `transactionStatus`**: it
is `SUCCESS` also for declined payments and for payments still in 3-D Secure. `paymentStatus` settles 0–1 s after
3-D Secure; the SDK waits for it and reports "Payment result unknown" if it does not settle.

**Confirm on your server** before you ship: the EdfaPay webhook for the order (its `status` `Approved` / `Declined`
is final), or a status lookup by order id from your server (one identifier per call; read `paymentStatus`).

### 3.2 Closing the screen

You close the SDK controller in `onDismiss` (UIKit `dismiss(animated:)`, SwiftUI: set the `isPresented` state to
`false`). `onDismiss` fires once: after the result (and the optional animation) or after a cancel. Until you close it
the SDK shows a final "Payment successful" / "Payment failed" / "Payment status could not be confirmed" screen.
Prefer `.fullScreen` / `.fullScreenCover`; with a page sheet a swipe-down is a cancel.

### 3.3 Cancel

The card sheet and the 3-D Secure page have a close (✕) button. Closing, or a swipe-down on a page sheet, gives no
result callback, only `onDismiss`: not paid in this checkout. If the customer closed 3-D Secure right after
submitting, check the order on your server before a new payment (with a new order id).

### 3.4 Optional settings

Both off by default.

```swift
_ = cardPay.setResultAnimation(enabled: true)   // short success / failure animation (~2 s) before onDismiss
_ = cardPay.setAutoClose(enabled: true)         // the SDK dismisses its controller right before onDismiss
```

`setAutoClose(enabled: true)` dismisses the controller only if you presented it directly with
`present(_:animated:)`; then do **not** also dismiss it in `onDismiss`. In SwiftUI (`.sheet` / `.fullScreenCover`) or
when embedded as a child, keep closing it yourself. (Pass `enabled:`; Kotlin default arguments are not exported to Swift.)

### 3.5 Result URLs

`setResultUrls(successUrl:failureUrl:)` values are **3-D Secure return markers**, not pages your customer sees.
Which one loaded is **not** the result (the success URL also loads after a failed 3-D Secure); the callback is.
You do not need to host anything there. Leave `setResultUrls` out to use the defaults
(`https://edfapay.com/process-completed`, `https://edfapay.com/process-failed`).

### 3.6 Order id

`EdfaPgSaleOrder.id` is **your** order id. From 1.0.0-beta.4 it is sent unchanged and returned as `orderId` in the
record (1.0.0-beta.3 and earlier replaced a non-UUID id with a random UUID). Use up to 50 characters of letters,
digits, `-` and `_`, and a new id for every payment. No id of your own? Leave `id` out, read `order.id` and save it
before paying.

### 3.7 Pending payment after the app was closed

If the app is closed or killed while a payment is open, the result callback never reaches your app, although the
customer may have been charged. Call this **once at app start, after `initialize`**; it returns that result. It never
sends a sale.

```swift
EdfaPgSdk.shared.checkPendingPayment(
    onSuccess: { record in /* paid: same record as onTransactionSuccess */ },
    onFailure: { value in  /* declined, or "Payment result unknown…": check on your server */ },
    onNone:    { /* nothing pending */ }
)
```

Exactly one of the three is called, on the main thread. A "Payment result unknown" failure keeps the record, so the
next call tries again. Records older than 24 hours are dropped.

### Bypass the bundled card-input form

Pass an `EdfaPgCard` and the SDK skips the design 1/2/3 input UI, jumping straight to the sale + 3-D Secure WebView. Useful for stored-credential flows where your app already collected the card.

```swift
let card = EdfaPgCard(
    number:      "5123450000000008",
    expireMonth: 1,
    expireYear:  2039,
    cvv:         "100"
)
_ = cardPay.setCard(card: card)
```

### Recurring / MIT enrolment

Enrol the first sale so subsequent merchant-initiated charges can use the returned token:

```swift
_ = cardPay.setRecurring(channelId: "channel-id", recurring: true)
```

### Theming the design

`EdfaPayDesignType` ships three pre-built layouts (`.one`, `.two`, `.three`) and `EdfaPayLanguage` toggles `.en` / `.ar`. Pick one per checkout — the layouts are independent designs, not skins of the same form.

---

## 4. Apple Pay

Apple Pay is presented via `EdfaApplePaySheet`, which wraps `PKPaymentAuthorizationViewController`. Your app must have the **Apple Pay** capability enabled in Xcode and a valid merchant identifier registered with Apple.

```swift
import edfapay_pg_sdk
import PassKit

EdfaApplePaySheet().present(
    fromViewController: rootVC,
    countryCode:        "SA",
    currencyCode:       "SAR",
    merchantName:       "Your Store",
    order:              order,
    payer:              payer,
    successUrl:         "https://edfapay.com/process-completed",
    failureUrl:         "https://edfapay.com/process-failed",
    onSuccess:   { finalUrl in /* … */ },
    onFailure:   { finalUrl in /* … */ },
    onCancelled: { /* … */ }
)
```

The merchant certificate is tied to your Apple Developer account, not passed in SDK calls. EdfaPay merchant-id ↔ Apple merchant-id mapping is configured per-merchant in the EdfaPay dashboard.

### Direct Apple Pay sale (headless)

If you already drive the `PKPayment` sheet yourself and just need to settle the decrypted payload, call `applePay(request:)` directly:

```swift
Task {
    let response = try await EdfaPgSdk.shared.applePay(request: applePayRequest)
}
```

---

## 5. Direct sale (headless)

Skip the bundled UI and post your own card data straight to the gateway. **You become PCI-relevant** when you do this — scope to SAQ-A-EP and never log raw PANs.

```swift
Task {
    let response = try await EdfaPgSdk.shared.sale(
        request: SaleRequest(
            orderId:       UUID().uuidString,
            amount:        1.00,
            currency:      "SAR",
            paymentMethod: "card",
            auth:          "N",
            recurringInit: "N",
            customer:      customerDto,
            billingAddress: billingAddressDto,
            invoice:       invoiceDto,
            successUrl:    "https://edfapay.com/process-completed",
            failureUrl:    "https://edfapay.com/process-failed",
            hash:          "<computed-hash>",
            card:          cardDto
        )
    )
    // response is a JsonObject — read fields as needed
}
```

The `hash` is computed by the SDK from your API key + payload-identifying fields — it's required by the gateway as a tamper check on every payment-affecting call.

---

## 6. Post-sale operations

```swift
Task {
    let voided    = try await EdfaPgSdk.shared.void(transactionId: txId)
    let refunded  = try await EdfaPgSdk.shared.refund(transactionId: txId, amount: 0.50)
    let captured  = try await EdfaPgSdk.shared.capture(transactionId: txId, amount: 1.00)
    let recurring = try await EdfaPgSdk.shared.recurring(recurringRequest: recurringBody)
}
```

**Semantics**

| Op | Pre-condition | What it does |
|---|---|---|
| `void` | Authorised, not yet captured/settled. | Cancels the auth. |
| `capture` | Pre-authorised (sale with `auth = "Y"`). | Settles up to the authorised amount. |
| `refund` | Captured / settled. | Returns funds, partial or full. |
| `recurring` | Initial sale enrolled with `recurringInit = "Y"`. | Charges using the stored `recurringToken`. |

---

## 7. Query transactions

```swift
Task {
    // Paginated query
    let page = try await EdfaPgSdk.shared.getTransactions(
        filter: TransactionFilter(
            pageNumber: 0,
            pageSize:   20,
            rrn:        nil,
            status:     "APPROVED",
            id:         nil,
            orderId:    nil
        )
    )

    // Single-row convenience helpers
    let byUuid  = try await EdfaPgSdk.shared.getTransactionById(id: "a1b2c3d4-…-ef01")
    let byOrder = try await EdfaPgSdk.shared.getTransactionByOrderId(orderId: "ORDER-1234")
    let byRrn   = try await EdfaPgSdk.shared.getTransactionByRrn(rrn: "123456789012")
}
```

All four return `nil` when the call fails or no row matches. The single-row helpers are equivalent to `getTransactions(filter: TransactionFilter(pageSize: 1, …)).content.first`.

These helpers search the transaction list, which can lag a few seconds behind a payment that just finished and is
rate-limited per API key: do not poll it. To confirm a card payment, use your server (§3.1). Read `paymentStatus`.

---

## 8. External payments (tabby / tamara / checkout / SADAD)

A single call — `EdfaPgSdk.shared.externalPayment(request:)` — covers four external providers. The provider is picked via `ExternalPaymentMethod`; the SDK derives the API path, `paymentType`, and the right body shape (flat for tabby / tamara / checkout, nested for SADAD).

```swift
Task {
    let request = ExternalPaymentRequest(
        orderId:       "ORDER-1234",
        paymentMethod: .tabby,                             // or .tamara, .checkout, .sadad
        amount:        5000,                               // minor units — SAR 50.00
        currency:      "SAR",
        phoneNumber:   "+966500000000",
        email:         "customer@example.com",
        additionalData: ExternalPaymentAdditionalData(storeId: "STORE-123")
    )
    let response = try await EdfaPgSdk.shared.externalPayment(request: request)
    // response is a JsonObject — read `checkoutDeeplink`, `checkoutId`, etc.
}
```

**SADAD** uses the nested shape — pass `customerDetails` (a `CustomerDto`); `address`, `invoice`, `issueDate`, and `expireDate` are all auto-defaulted when omitted. `expiryInMinutes` controls the bill lifetime (default: 10 080 minutes = 7 days).

```swift
Task {
    let request = ExternalPaymentRequest(
        orderId:       "ORDER-1234",
        paymentMethod: .sadad,
        amount:        5000,                               // minor units — SAR 50.00
        currency:      "SAR",
        customerDetails: CustomerDto(
            name:      "First Last",
            email:     "customer@example.com",
            phone:     "+966500000000",
            idNumber:  "",                                  // optional — pass empty when not collected
            idType:    "",
            taxNumber: ""
        ),
        // Optional — omit to let the SDK fill `address` with a SA / Riyadh default.
        address: BillingAddressDto(
            country: "SA",
            state:   "Riyadh",
            city:    "Riyadh",
            address: "King Fahd Rd",
            zip:     "12345"
        ),
        // Optional — omit to let the SDK send a single zero-priced placeholder line item.
        // Amounts in `InvoiceDto` are in major units (SAR), not minor.
        invoice: InvoiceDto(
            shippingCharges: 0.0,
            extraCharges:    0.0,
            extraDiscount:   0.0,
            total:           50.0,
            lineItems: [
                LineItemDto(
                    sku:            "SKU-001",
                    description:    "Subscription — June",
                    url:            "",
                    unitCost:       50.0,
                    quantity:       1,
                    netTotal:       50.0,
                    discountRate:   0.0,
                    discountAmount: 0.0,
                    taxRate:        0.0,
                    taxTotal:       0.0,
                    total:          50.0
                )
            ]
        ),
        expiryInMinutes: 60                                 // optional — bill expires 1 hour from now (default: 7 days)
    )
    let response = try await EdfaPgSdk.shared.externalPayment(request: request)
    let sadadNumber = response["sadadNumber"]
    let billNumber  = response["billNumber"]
}
```

> **Note on amounts.** The top-level `amount` is in **minor units** (`5000` for SAR 50). `InvoiceDto` / `LineItemDto` amounts are in **major units** (`50.0`). The gateway reconciles both sides.
>
> **Note on dates.** SADAD bill dates are sent in `yyyy-MM-dd` format. `expiryInMinutes` is rounded to the **end of the day** that "`now + expiryInMinutes`" falls in — so `expiryInMinutes = 30` typically expires at the end of today.

**Unified response shape:**

| Field | Tabby | Tamara | Checkout | SADAD |
|---|---|---|---|---|
| `paymentMethod` | `tabby` | `tamara` | `checkout` | `sadad` |
| `checkoutDeeplink` | ✅ (`checkoutUrl`) | ✅ | ✅ (`redirectUrl`) | — |
| `checkoutId` | ✅ (`sessionId`) | ✅ | — | — |
| `transactionId` | ✅ | ✅ | ✅ (`id`) | ✅ |
| `paymentGatewayTransactionId` | ✅ (`paymentId`) | ✅ | — | — |
| `sadadNumber` / `billNumber` | — | — | — | ✅ |
| `status` | ✅ | ✅ | ✅ | ✅ |

The SDK canonicalises per-provider aliases (tabby `sessionId` → `checkoutId`, tabby `paymentId` → `paymentGatewayTransactionId`, link checkout `redirectUrl` → `checkoutDeeplink`) so your host code reads the same keys regardless of provider.

### Checking final transaction status

> ⚠️ The `externalPayment` response only confirms that the **provider session was created** — the customer has not paid yet. Settlement happens after they redirect to the provider (tabby / tamara / hosted checkout) or pay the SADAD bill from their banking app, and the SDK is not in the loop for that step.

You are responsible for verifying the **final** status with one of the query helpers from [§7](#7-query-transactions) before fulfilling the order. Recommended pattern:

- **tabby / tamara / hosted checkout** — after the `SFSafariViewController` / `WKWebView` dismisses (success URL, failure URL, or user-cancelled), call `getTransactionByOrderId(orderId:)` or `getTransactionById(id:)` and read `paymentStatus` (not `transactionStatus`).
- **SADAD** — payment is asynchronous. Poll `getTransactionByOrderId(orderId:)` on a backoff (e.g. every 5–30 s while the app is in foreground), or rely on a server-side webhook and only re-query when your backend signals "ready". The bill is valid until `expireDate` (computed from `expiryInMinutes`; default 10 080 = 7 days).

```swift
Task {
    guard let tx = try await EdfaPgSdk.shared.getTransactionByOrderId(orderId: "ORDER-1234") else {
        return  // unknown — try again later
    }
    switch (tx["paymentStatus"] as? String)?.uppercased() {
    case "APPROVED":                                     fulfilOrder(tx)
    case "DECLINED", "FAILED", "REJECTED", "CANCELLED":  showFailure(tx)
    default:                                             break  // REDIRECT / PENDING / nil: re-query later
    }
}
```

**Never** treat the `externalPayment` response alone as proof of payment, and **never** retry `externalPayment` for the same `orderId` without first querying the gateway — duplicate sessions can result in duplicate charges once the customer pays.

---

## 9. Environments

| Environment | `baseUrl` | Purpose |
|---|---|---|
| Production | `https://app-api.edfapay.com` | Live cards, real settlement. |
| Staging / sandbox | Issued per-merchant by EdfaPay support. | Test cards, no settlement. |

Contact integration@edfapay.com to obtain staging credentials and your merchant configuration.

### Switching environments at runtime

```swift
EdfaPgSdk.shared.reinitialize(apiKey: newKey, baseUrl: newBaseUrl)
```

`reinitialize` is the sanctioned way to rotate credentials inside a running process. Use sparingly — typically only when your app supports user-selectable merchant accounts or a dev/sandbox toggle.

---

## 10. Security & compliance

### PCI DSS scope

The SDK is designed so that **your application stays out of PCI scope** when you use the bundled `CardPay` UI:

- Card data is captured inside the SDK's UI, sent via TLS direct to EdfaPay, and never persisted in your process.
- 3-D Secure 2 challenges are rendered in an in-SDK WebView; the issuer's domain is the only target of the challenge form.
- Logs **redact** the API key, PAN (last 4 preserved), CVV, and recurring tokens before they reach Console.

If you go headless (`EdfaPgSdk.shared.sale(...)` with your own card capture), **you become PCI-relevant**. Scope to SAQ-A-EP and never log raw PANs.

### Transport security

- TLS 1.2+ enforced by the underlying Darwin HTTP engine.
- The `X-API-KEY` header is attached to every request automatically — **never** put it in URLs, query strings, or logs.
- Every payment-affecting call is signed with an operation hash derived from your API key plus payload-identifying fields. The SDK handles this for you.

### Storage on device

- The SDK does not write card numbers, CVVs, or tokens to disk.
- Between sending a payment and delivering its result, the SDK keeps one small record in `UserDefaults` (order id, transaction id, amount, currency, time; never card data) so `checkPendingPayment` can recover the result.
- Your app is responsible for any persistence of `transactionId` / `recurringToken` (treat them as sensitive customer data — use Keychain).

### Strong customer authentication (SCA)

3-D Secure 2 is automatic when the issuer requires it. The SDK shows the bank page with a close (✕) button; the final result returns through `onTransactionSuccess` / `onTransactionFailure` (see §3.1), closing it is a cancel.

### Responsible disclosure

Found a security issue? Email **security@edfapay.com** — please do not file a public issue.

---

## 11. Error handling

All `EdfaPgSdk.shared.*` async functions return a JSON object (or `nil` for queries). The structure mirrors EdfaPay's gateway response:

```json
{
  "result":   "SUCCESS",
  "status":   "APPROVED",
  "orderId":  "ORDER-1234",
  "id":       "a1b2c3d4-…-ef01",
  "rrn":      "123456789012",
  "amount":   "1.00",
  "currency": "SAR",
  "errorCode":   null,
  "errorMessage": null
}
```

**Failure shape (built by the SDK when the gateway returns no `data`):**

```json
{ "errorCode": "500", "message": "<gateway message>" }
```

### Recommended host pattern

```swift
do {
    let result = try await EdfaPgSdk.shared.sale(request: request)
    switch result["result"] as? String {
    case "SUCCESS": onSuccess(result)
    default:        onFailure(result["errorMessage"] as? String)
    }
} catch let e as EdfaPgSdkIsNotInitializedException {
    bootstrapSdk()
} catch {
    logAndReport(error)
}
```

### Common errors

| Error | Cause | Remediation |
|---|---|---|
| `EdfaPgSdkIsNotInitializedException` | Calling any SDK API before `initialize` / after process death. | Re-call `EdfaPgSdk.shared.initialize(...)` from your app `init()`. |
| `IllegalStateException("already initialized")` | Calling `initialize` twice. | Use `reinitialize(...)` if you must rotate keys. |
| Serialization error | Backend returned a schema you did not expect (custom gateway flags). | Parse defensively — the response is a JSON object, not a fixed DTO. |
| Network / timeout | Network failure or backend timeout. | Retry idempotent queries; **never** retry `sale` without consulting `getTransactionByOrderId` first. |

### Idempotency guidance

`sale`, `applePay`, and `recurring` are **not idempotent** by default. Always pre-generate your `orderId`, and before retrying a timed-out sale call `EdfaPgSdk.shared.getTransactionByOrderId(orderId:)` to see if the gateway already booked the charge.

For the bundled card checkout the SDK checks the order's status after a sale timeout and never sends a second sale
in the same checkout. On "Payment result unknown" / "Payment status unknown", check the order on your server before
a new payment, and use a new order id for it.

---

## 12. Test cards & sandbox

Use only in the staging environment supplied by EdfaPay support.

| Card brand | Number | Expiry | CVV | Outcome |
|---|---|---|---|---|
| Mastercard (3-DS frictionless) | `5123 4500 0000 0008` | `01 / 39` | `100` | Approved |
| Visa (3-DS challenge) | `4111 1111 1111 1111` | `01 / 39` | `123` | Approved after challenge |
| Decline | `4000 0000 0000 0002` | `01 / 39` | `123` | Declined (`paymentStatus` `DECLINED`). 1.0.0-beta.3 reported it as a success. |

For Apple Pay sandbox flows, follow Apple's **[Sandbox Testing](https://developer.apple.com/apple-pay/sandbox-testing/)** guide and use the sandbox test cards Apple issues to your sandbox iCloud account. EdfaPay merchant-id mapping is configured per-merchant in the staging dashboard.

---

## 13. Versioning & releases

The SDK follows **Semantic Versioning** (`MAJOR.MINOR.PATCH[-prerelease]`).

| Bump | Triggers |
|---|---|
| `MAJOR` | Breaking changes to the `EdfaPgSdk` API or any public data model. |
| `MINOR` | New methods, new design types, new query helpers. Source-compatible. |
| `PATCH` | Bug fixes, dependency bumps, redaction-rule tightening. |

Every version ships as **two annotated tags** — `<version>` (release, dSYMs stripped) and `debug-<version>` (debug, full dSYMs). Pin to an exact tag in production; consumer `Package.resolved` files lock to a specific tag and tag rewrites would break reproducible builds.

### Upgrading to 1.0.0-beta.4

No method was removed or renamed; your app should build unchanged. Check these:

1. **Minimum iOS is now 14.0** (was 13.0). Set `platforms: [.iOS(.v14)]`.
2. **Callback values are plain Swift types.** `onTransactionSuccess` / `onTransactionFailure` give a `[String: Any]` or a `String`, not a Kotlin `JsonElement` (§3.1).
3. **Success means `paymentStatus == "APPROVED"`.** Declined payments, including a failed 3-D Secure, are reported as failures. Do not compare failure message text.
4. **One result per payment.** No result callback (only `onDismiss`) means not confirmed: check the order on your server.
5. **You still close the screen in `onDismiss`.** The card form does not come back after a result.
6. **Your order id is sent unchanged** and returned as `orderId` (§3.6).
7. **New, optional:** `setResultAnimation`, `setAutoClose`, `checkPendingPayment`, and a close (✕) button on the card sheet and the 3-D Secure page.

Read the [GitHub release notes](https://github.com/edfapay/edfapay-spm-distribution/releases) before upgrading across a `MAJOR` boundary.

---

## 14. License & support

Licensed under the **[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)** (also carried in `LICENSE.txt` at the root of this repository).

| Channel | Contact |
|---|---|
| Integration support | integration@edfapay.com |
| Security disclosures | security@edfapay.com |
| Merchant onboarding | sales@edfapay.com |
| Documentation portal | [guides.edfapay.com/docs/payment-gateway](https://guides.edfapay.com/docs/payment-gateway) |

Consult your EdfaPay merchant agreement for SLA, branding, settlement, and compliance terms.
