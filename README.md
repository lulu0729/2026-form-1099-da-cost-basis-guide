# 2026 IRS Form 1099-DA Missing Cost Basis & Form 8949 Box G–L Reference Guide

[![Live Calculator](https://img.shields.io/badge/Free_Calculator-1099DACalc-059669?style=for-the-badge)](https://1099dacalc.edgesites.workers.dev/)
[![IRS Tax Year](https://img.shields.io/badge/IRS_Tax_Year-2026_(Filing_2027)-0b1324?style=for-the-badge)](https://1099dacalc.edgesites.workers.dev/form-8949-box-g-h-i-j-k-l-guide)

Open-source developer & taxpayer quick-reference for **2026 IRS Form 1099-DA**, **Form 8949 Digital Asset Checkboxes (Boxes G–L)**, **Rev. Proc. 2024-28 wallet-by-wallet cost basis accounting**, and **IRS Notice CP2000 audit defense** when Coinbase, Kraken, Robinhood, Gemini, or PayPal leave **Box 1g Cost Basis blank**.

> **Interactive Browser Calculator (100% Client-Side, Zero Wallet API / Login):**  
> https://1099dacalc.edgesites.workers.dev/

---

## 1. Official 2026 Form 8949 Digital Asset Checkbox Matrix (Boxes G–L)

Starting with Form 1099-DA, digital assets **no longer** use traditional stock checkboxes (Boxes C & F). Every taxable crypto sale or swap maps to one of six dedicated Form 8949 boxes:

| Holding Period | 1099-DA Received · Basis Reported (`Box 2 ✓`) | 1099-DA Received · Basis Blank (`Box 2 Blank / Box 9 ✓`) | NO Form 1099-DA (DEX / DeFi / P2P / Foreign) |
| :--- | :---: | :---: | :---: |
| **Part I: Short-Term (≤ 1 year)** | **Box G** | **Box H** | **Box I** |
| **Part II: Long-Term (> 1 year)** | **Box J** | **Box K** | **Box L** |

- **When to use Box H / Box K:** Every coin purchased **before Jan 1, 2026** OR **transferred in** from Ledger, Trezor, MetaMask, Phantom, or another exchange is a **Noncovered Security (Box 9 checked, Box 1g blank)**. Never alter **Box 1f Gross Proceeds** in Column (d)—enter your substantiated purchase price + buy fees in Column (e)!
- **When to use Adjustment Code `B`:** ONLY when **Box 2 IS checked** (covered security) AND the broker reported an erroneous non-zero basis in Box 1g. Keep broker Box 1g verbatim in Column (e), put `B` in Column (f), and enter `brokerBasis - trueBasis` (negative reduces gain!) in Column (g).

---

## 2. Official 2026 Form 1099-DA Box Map (Boxes 1a–1g, 2, 8 & 9)

| Box | Official IRS Field | Form 8949 Column | Action Required |
| :--- | :--- | :--- | :--- |
| **1a / 1b** | DTIF Digital Asset Code & Name | Col (a) Description | Format as `1.0000 BTC (Bitcoin)` |
| **1c** | Number of Units | Col (a) Description | Exact unit quantity sold |
| **1d** | Date Acquired | Col (b) Date Acquired | Blank for noncovered — supply historical purchase date |
| **1e** | Date Sold or Disposed | Col (c) Date Sold | Match Box 1e verbatim |
| **1f** | **Gross Proceeds (USD)** | **Col (d) Proceeds** | **NEVER alter** — IRS AUR matches Box 1f to the penny |
| **1g** | Cost or Other Basis | Col (e) Cost Basis | Blank on Box 9 noncovered lots — supply your true basis |
| **2** | Basis Reported to IRS | Routes G/J vs. H/K | Checked → Box G/J · Unchecked → **Box H / Box K** |
| **8** | Customer-Provided Acquisition Info | Audit Flag | Broker relied on manually entered customer info |
| **9** | **Noncovered Security** | **Routes H / K** | Confirms taxpayer bears cost-basis substantiation duty |

---

## 3. Worked Forensic Case Study: Preventing a $17,280 Phantom Tax Bill

Suppose a Single California filer ($145,000 taxable wages) bought **1.00 BTC** on Kraken in March 2024 for **$58,000 + $290 fee = $58,290**, stored it on a Ledger hardware wallet, and sold it on Coinbase in Oct 2026 for **$82,000** gross proceeds:

| Metric | Unreconciled (`$0` Blank Box 1g) | Reconciled **Form 8949 Box K** | Difference |
| :--- | :---: | :---: | :---: |
| Form 1099-DA Box 1f Proceeds | `$82,000` | `$82,000` (exact match) | `$0` mismatch |
| Cost Basis (Col e) | `$0` | `$58,290` | `+$58,290` recovered |
| Taxable Capital Gain | `$82,000` | **`$23,710`** | `-$58,290` phantom gain |
| 3.8% NIIT Cliff ($200k Single) | Triggered ($227k AGI) | **Avoided ($168.7k AGI)** | `-3.8%` NIIT saved! |
| **Combined Fed + NIIT + CA Tax** | **`$23,042`** | **`$5,762`** | **`-$17,280` SAVED** |

Test your exact numbers live (zero login): https://1099dacalc.edgesites.workers.dev/

---

## 4. Exchange-Specific 2026 Form 1099-DA Guides & Calculators

- **Coinbase & Legacy Coinbase Pro Missing Basis:** https://1099dacalc.edgesites.workers.dev/coinbase-1099-da-missing-cost-basis
- **Kraken & Staking Lots 1099-DA Guide:** https://1099dacalc.edgesites.workers.dev/kraken-1099-da-cost-basis-guide
- **Robinhood Crypto Transfers & Missing Basis:** https://1099dacalc.edgesites.workers.dev/robinhood-1099-da-missing-basis
- **Ledger & Trezor Hardware Wallet Transfer Chain:** https://1099dacalc.edgesites.workers.dev/ledger-trezor-transfer-1099-da-cost-basis
- **Rev. Proc. 2024-28 Wallet-by-Wallet FIFO / HIFO Rules:** https://1099dacalc.edgesites.workers.dev/rev-proc-2024-28-wallet-by-wallet-calculator
- **IRS Notice CP2000 30-Day Defense Protocol:** https://1099dacalc.edgesites.workers.dev/irs-cp2000-1099-da-missing-basis-defense
- **TurboTax vs. FreeTaxUSA ($0 Fed) Override Guides:** https://1099dacalc.edgesites.workers.dev/freetaxusa-1099-da-form-8949-guide
- **4-Tab Excel FIFO/HIFO Reconciler, Box H/K CSVs & CP2000 Letter Kit ($9.90):** https://1099dacalc.edgesites.workers.dev/1099-da-reconciliation-kit

---

*Educational open-source reference maintained by [1099DACalc](https://1099dacalc.edgesites.workers.dev/). Not formal legal or CPA tax advice.*
