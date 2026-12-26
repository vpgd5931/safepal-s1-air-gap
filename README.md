# safepal s1 Review: Price, Real Security, Drawbacks and Who Should Buy It

The **SafePal S1 costs $49.99 before VAT, import duties and shipping**. For that money, you get a compact hardware wallet that signs transactions through QR codes, keeps private keys offline and requires no Bluetooth, Wi-Fi, NFC or USB data connection.

It is a good buy if you want inexpensive cold storage, manage crypto mainly from your phone and are comfortable using SafePal’s own app. It is a weaker fit if you prioritize fully verifiable open-source firmware, multisig, broad third-party wallet compatibility or a large screen that makes smart-contract verification comfortable.

**My verdict:** at $49.99, the S1 is easy to recommend as a first hardware wallet or a backup device. Its strongest feature is the air-gapped QR workflow, not its touchscreen-like convenience or open-source credentials—there is no touchscreen, and the firmware is only partly open.

I may earn a commission if you buy through my links, at no extra cost to you. I have no incentive to hide the drawbacks: returning the wallet because it does not suit your workflow helps neither of us.

👉 [Check the current SafePal S1 price on the official store](https://www.safepal.com/store/s1?ref=mjg0mjj)

## Prices and models at a glance

These are one-time hardware purchases, not subscriptions. Prices below exclude VAT, customs duties and delivery. SafePal also sells accessories such as Cypher metal seed backups and leather cases.

| Model | Current price | Billing | Main differences | Purchase |
| --- | ---: | --- | --- | --- |
| **SafePal S1** | **$49.99** | One-time | Credit-card-sized body, 1.3-inch color screen, QR signing only, 400 mAh battery | [Buy the SafePal S1 from the official store](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| **SafePal S1 Pro** | **$89.99** | One-time | Same basic QR-based approach, but an aluminum-and-glass body, larger battery and revised camera placement | [Open the official store through my S1 link and select S1 Pro](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| **SafePal X1** | **$69.99** | One-time | Different connectivity model: transactions use Bluetooth 5.0, and the device has no camera for scanning QR codes | [Open the official store through my S1 link and compare X1](https://www.safepal.com/store/s1?ref=mjg0mjj) |

The links above open the S1 product page I have verified, where you can check the live S1 offer and navigate to SafePal’s other models. Confirm the model and final checkout total before paying.

### Current offers, shipping and warranty

SafePal’s official page currently displays **10% off with code XMAS2026**. Treat it as a checkout offer to test, not a guaranteed discount: enter it at checkout and only count it if the order total actually changes. Do not assume it can be combined with other promotions.

The official page also offers **free standard shipping when you buy at least two units** of S1, S1 Pro, X1 or Cypher. It excludes leather cases and express delivery. A single S1 therefore may not qualify for free shipping, and the cheapest headline price is not necessarily your delivered price.

Hardware products come with a **one-year warranty starting from activation**. Accessories are covered from the purchase date. SafePal advertises 24-hour customer support, but its own support notice says responses can take up to **48 hours**.

## What you get for $49.99

The standard S1 package includes:

- SafePal S1 hardware wallet
- USB charging cable
- Cleaning cloth
- Three mnemonic phrase cards
- User manual and app-download card
- Stickers

The wallet has a **1.3-inch IPS color screen**, a built-in camera for scanning QR codes and five physical direction/confirmation controls. Its 400 mAh rechargeable battery is rated for **up to 20 days with ten minutes of daily use**. Charging is over USB, but charging does not turn USB into a transaction-data connection.

The official product specifications list an operating range of **-20°C to 70°C**. The older user manual gives a narrower operating range of **0°C to 55°C** and recommends storage between **-20°C and 60°C**. The conservative choice is simple: do not leave it in a hot car, freezing vehicle or other extreme environment.

SafePal’s manual recommends a **5V/1A adapter** for charging and warns against improper charging. Use a suitable adapter and cable, keep the device away from liquids and fire, and do not open or attempt to repair it yourself.

## How the air gap works

A hardware wallet protects your keys; it does not store your coins inside the plastic case. Your crypto remains on its blockchain, controlled by the private keys and recovery phrase associated with the wallet.

With the S1, the routine is:

1. Create or review a transaction in the SafePal app on your phone.
2. The app displays the unsigned transaction as a QR code.
3. Point the S1’s camera at that code.
4. Check the transaction details on the S1’s own screen and approve with the device.
5. The S1 displays a signed QR code, which your phone scans and broadcasts.

Your private keys do not need to travel to the phone. A compromised phone can still present a deceptive transaction, so the S1’s own screen matters: **verify the recipient and amount there, not only on your phone**.

This is a genuine air gap. Do not confuse it with SafePal’s X1. The X1 uses Bluetooth, even though SafePal marketing has used “air-gapped” language around it. Bluetooth signing can still be reasonably secure, but it is a different trust and connectivity model.

## The security case for the S1—and the caveats

The S1 combines several sensible layers:

- Offline key storage inside a secure-element design
- QR-only transaction signing
- PIN protection with a changing keypad layout
- Device authentication during setup
- Firmware signature checks
- Multiple security sensors and an anti-tamper self-destruct mechanism intended to erase keys during a physical attack
- Optional passphrase protection for an additional wallet layer

The security-chip certification deserves careful wording. SafePal’s store material has advertised **EAL6+**, while help-center material has cited **EAL5+**. SafePal has not consistently published the chip model and corresponding certificate needed for buyers to verify that claim independently. Treat the secure element as a positive feature, but do not treat the highest certification label as a fully documented fact you can audit yourself.

### Firmware is only partly open source

SafePal’s marketing language about open code can sound as though the entire firmware can be inspected. That is not the practical reality.

Application-level S1 firmware has been published on GitHub under **GPL-3.0** since April 2025. But critical components—including the secure-element code and bootloader—are not public, and there is no complete reproducible build process that lets you rebuild the firmware and compare it with the binary SafePal ships.

Key-generation and signing code also are not available for full public inspection in the way transparency-focused buyers would want. You are trusting a mixture of published interface code, closed security components and SafePal’s operational record.

If publicly verifiable firmware is non-negotiable, look elsewhere rather than talking yourself into believing the S1 already offers it. BitBox is one option to research for a transparency-first approach, although its workflow and price position are different.

### The 2021 Kraken findings still belong in an honest review

In February 2021, Kraken Security Labs reported two physical-security concerns involving the original S1:

- A way to bypass tamper detection under its test conditions
- A firmware downgrade weakness that could expose a device to previously fixed bugs

Kraken did **not** demonstrate direct theft of customer funds through these findings. SafePal patched the downgrade issue in firmware **v1.0.24** and disputed aspects of the tamper-detection criticism.

These findings should neither be ignored nor exaggerated into “the current S1 can be hacked remotely.” They are also not proof about every later hardware and firmware revision. The larger unresolved issue is the absence of a comprehensive, independently published penetration test from 2024–2026 that would give buyers a current, end-to-end security assessment.

There is no well-established public record of SafePal S1 private keys being remotely extracted through a known flaw. That is reassuring, but “no known remote extraction” is not the same as “immune to attack.”

## What happened in the 2026 data breach

SafePal disclosed a store-order data incident on **August 16, 2026**. An authorization flaw in an order-tracking plug-in allowed customer order information to be viewed by other customers.

The initially reported group covered approximately **39,798 customers** who ordered between **March 2, 2025 and April 11, 2026**. Exposed information included names, email addresses, shipping addresses, phone numbers and order details.

SafePal later said on **November 28, 2026** that the same incident also exposed **37,542 order-related records** from orders placed between **September 6, 2022 and March 1, 2025**. Those records included names, email addresses, countries, order IDs, products and payment IDs, and SafePal said it could not notify those buyers individually.

SafePal says seed phrases, private keys and payment card data were not exposed, and it found no evidence that the incident itself compromised wallets or funds. That distinction matters: **leaked shipping records are serious, but they are not a breach of the hardware wallet’s private keys**.

They can still enable convincing scams. SafePal has warned about phishing and printed letters containing QR codes. Never scan a code from an unsolicited letter, email or “support” message and enter your recovery phrase. SafePal support does not need your seed phrase, and neither does this website, a shipping company or a wallet-recovery service.

This incident is a legitimate reason to weigh SafePal’s operational trustworthiness. It is not a reason to believe that an S1 bought today automatically puts your coins at risk.

## Everyday use: coins, NFTs and where friction appears

Through the SafePal app, the S1 covers Bitcoin, Ethereum, Solana, BNB Chain and a wide range of other networks. SafePal states support for **more than 200 blockchains**, while token counts advertised in different places vary considerably. It is better to check the specific coin, network and token contract in the app than to buy based on a large token-count claim.

The app can also handle NFTs, including ERC-721 and ERC-1155 assets on supported chains, and offers swaps, staking and connections to services in the wider SafePal ecosystem. Your S1 remains the device that approves transactions.

The limitation is the gateway. Nearly everything revolves around the **SafePal app on iOS or Android**. There is a browser extension and support for syncing with SafePal’s extension, but the desktop experience is less complete than the mobile app.

Buyers coming from MetaMask-heavy or Ledger Live workflows should pay particular attention to three limitations:

- **Third-party compatibility is narrower.** The S1 pairs only with the SafePal app for its normal signing workflow, rather than behaving like a universally supported desktop hardware wallet.
- **There is no multisig support in this workflow.**
- **There is no xpub export to third-party wallets**, according to detailed compatibility documentation.

If your priority is connecting a hardware signer to many browser DApps, running multisig or using a particular desktop wallet, the S1 can be the wrong $49.99 purchase even though its hardware security features look excellent.

The physical interface also takes patience. The 1.3-inch non-touch screen and directional buttons mean longer text and addresses are checked in segments. QR alignment can be fussy in poor lighting, and complex smart-contract interactions are much harder to inspect than a simple transfer.

The air gap protects key transport; it cannot make a transaction safe when you approve the wrong details on the device’s screen. For high-value contract interactions, use smaller test transactions where practical and understand what you are signing.

## Fees beyond the purchase price

The S1 itself has no subscription fee, and SafePal does not charge simply to hold or recover your wallet. Blockchain network fees still apply to transactions and go to the relevant network.

Optional app services can cost more:

- SafePal charges **0.2% on each in-app swap and bridge order**, in addition to network and provider fees.
- Trading Hyperliquid perpetuals through SafePal adds **0.05%** on top of Hyperliquid’s own fees.
- Buying and selling crypto through integrated providers involves those providers’ fees and spreads. SafePal’s terms also allow providers to pay it a commission.

You are not required to use swaps, bridges or fiat providers just because you own an S1. For a straightforward cold-storage purchase, the main costs remain the device, shipping, taxes and a secure backup method.

A hardware wallet does not need identity verification for basic self-custody setup. Integrated buy/sell services can have their own identity and compliance requirements.

## Competitors: when another wallet makes more sense

| Your priority | Better fit | Why |
| --- | --- | --- |
| Cheapest simple air-gapped device in this comparison | **SafePal S1** | $49.99, QR signing and a real secure-element-based design, with the software and openness compromises described above |
| Better S1 hardware and build materials | **SafePal S1 Pro** | Costs $40 more and adds the premium body and battery upgrades; the fundamental app and openness trade-offs do not disappear |
| Faster phone workflow without scanning codes | **SafePal X1** | Bluetooth signing is more convenient, but it is not QR air-gapped |
| Polished desktop experience and wider integrations | **Ledger Nano S Plus** | Around $59 in the comparison material; Ledger Live and third-party compatibility are stronger, while its connection model differs from the S1’s pure QR workflow |
| Larger screen and easier everyday interaction | Other touchscreen wallets | You pay more, but verification of addresses and transaction details becomes more comfortable |
| Multisig, xpub export or extensive MetaMask/DApp workflows | Another hardware ecosystem | These are S1 workflow limitations, not settings you can easily configure away |
| Maximum firmware transparency and public auditability | A transparency-first wallet such as BitBox | You give up the S1’s unusually low entry price in exchange for a more open approach |

Against the Ledger Nano S Plus, the S1’s argument is simple: **a true QR air gap at a lower price**. Ledger’s argument is also clear: a more mature desktop workflow, broad integrations and an easier portfolio-management experience.

If you only need to store Bitcoin, Ethereum or a handful of supported assets and rarely touch DApps, the S1’s weaker integrations may never bother you. If your crypto activity happens across browser wallets all day, paying less for a device you then avoid using is false economy.

## Buying from the official store matters

Third-party marketplace listings can be cheaper, but a hardware wallet is the worst place to gamble on an unknown chain of custody. SafePal’s official guidance is to buy from **safepal.com or SafePal’s official Amazon store**. Authorized resellers are preferable to an unfamiliar marketplace seller.

Check the packaging and seals before setup, complete the device’s authenticity check and do not use a device that arrives already initialized with someone else’s recovery phrase. A genuine wallet should let you create a new wallet or recover your own.

The modest savings on an unverified used or sealed marketplace unit are not worth uncertainty about tampering. Also avoid lookalike stores: manually reach SafePal through a trusted official destination rather than following a search ad or message from a stranger.

👉 [Buy the S1 directly from SafePal through my link](https://www.safepal.com/store/s1?ref=mjg0mjj)

## Returns: the rule that can cost you money

SafePal’s refund policy is much stricter than the term “15-day refund” suggests.

To qualify for a **full refund**, you must:

1. Start the return request within **15 days after delivery**.
2. Return the product **unused and sealed in its original package**.
3. Include all original materials in complete condition.

Even then, SafePal deducts the **original shipping charges and your return shipping fees**. Partial refunds can also deduct return-processing costs such as inspection, refurbishment and repackaging. Express-delivery orders have their own deductions, including shipping and customs-related return costs.

The practical consequence is important: **opening and activating the device can remove your eligibility for the standard full refund**, even though you need to open it to test it. Make the decision about your app, compatibility and firmware preferences before breaking the seal.

After the 15-day return window, defective products may qualify for repair or replacement under warranty terms, provided the fault is not excluded by the warranty limitations. Keep your order email, activation date, serial or label information and photographs of the packaging. Replies from support can take up to two days, so complete records help.

## Safe setup in about fifteen minutes

Do not rush the recovery phrase, because it is the part of this system that can actually recover your money after every device is lost.

1. **Download the SafePal app from the official app-store listing.** Avoid links supplied in unsolicited messages.
2. **Power on the S1 and complete device authentication** when prompted.
3. **Create a new wallet**, unless you are deliberately restoring an existing one.
4. **Write down the recovery phrase offline.** The S1 supports standard BIP39 recovery phrases of 12, 18 or 24 words. Keep the paper in a secure location, and consider a metal backup for fire and water resistance.
5. **Set a strong PIN.** Avoid sequences such as 123456. Do not use a PIN you use elsewhere.
6. **Bind the wallet to the app by QR code.** The app and device exchange QR codes; the private keys remain on the hardware wallet.
7. **Make a small test transaction.** Send a modest amount to an address you control, then test receiving back. Before moving a large balance, verify the receive address on the S1’s screen.
8. **Only after your phrase is safely backed up**, understand how recovery works. If you restore on another device, use the recovery phrase and any passphrase you set, create a new PIN and confirm that a known receive address matches before transferring funds.

Your recovery phrase works in other wallets that accept the same standard phrase and derivation settings. Some newer address formats, including Taproot, may require checking SafePal’s derivation-path guidance. A passphrase creates a separate wallet layer: losing either the phrase or the passphrase can make that wallet unrecoverable.

Never store the phrase in a cloud note, email draft or ordinary phone screenshot. Do not give it to SafePal support. If you stop using and dispose of the S1, use its wallet-reset function to wipe device data—but only after confirming your backup.

## Who should buy it, and who should skip it

**Buy the SafePal S1 if:**

- You want cold storage for around $50 before delivery and taxes.
- You value QR-only signing without Bluetooth or USB data.
- You manage assets from your phone and are happy inside SafePal’s app.
- Your portfolio mainly consists of coins and tokens on supported chains.
- You understand the firmware and security-chip transparency limitations and accept them.
- You need a spare wallet for travel or for separating long-term holdings from daily-use funds.

**Choose S1 Pro instead if:** you specifically want the aluminum-and-glass construction, larger battery and other physical upgrades and can justify the extra $40. The S1 Pro is not necessary for the core QR signing security model.

**Skip the S1 if:**

- You need multisig or xpub export.
- Your routine depends on MetaMask, broad third-party hardware-wallet support or a desktop-first workflow.
- You want complete, reproducible firmware that you can independently verify.
- You regularly verify complex smart contracts and need a larger screen.
- You are uncomfortable with SafePal’s published open-source scope or its 2026 customer-data incident.

For the right buyer, the S1 is still one of the strongest value propositions in hardware wallets: real offline QR signing, solid basic key protection and broad asset coverage for less than many competing entry models. Its compromises are concrete and manageable rather than mysterious. Buy it for the air gap and price, accept the app and openness trade-offs knowingly, and protect the recovery phrase better than you protect the plastic device.

👉 [See the live SafePal S1 price and order from the official store](https://www.safepal.com/store/s1?ref=mjg0mjj)
