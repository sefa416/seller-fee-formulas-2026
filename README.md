# seller-fee-formulas-2026

Clean JavaScript & Python formulas for 2026 marketplace, payment processor, and reverse-fee calculations (Stripe, PayPal, Wise, Etsy, Shopify, Amazon FBA).

## Live Interactive Calculators

- **Interactive 2026 Calculators:** https://allfeecalc.com/
- **26-Platform Master Fee Table:** https://allfeecalc.com/2026-seller-fee-comparison-table/
- **Reverse Fee Calculators:**
  - Stripe Reverse Fee Calculator: https://allfeecalc.com/stripe-reverse-fee-calculator/
  - PayPal Reverse Fee Calculator: https://allfeecalc.com/paypal-reverse-fee-calculator/

---

## Formulas Summary (2026)

| Platform | Rate | Fixed Fee | Reverse Fee Formula |
| --- | --- | --- | --- |
| **Stripe US** | 2.9% | $0.30 | `(target + 0.30) / (1 - 0.029)` |
| **PayPal Checkout** | 3.49% | $0.49 | `(target + 0.49) / (1 - 0.0349)` |
| **PayPal Goods & Services** | 2.99% | $0.00 | `target / (1 - 0.0299)` |
| **Etsy US** | 6.5% + 3% | $0.45 | `(target + 0.45) / (1 - 0.095)` |
| **Amazon FBA / FBM** | 15% referral | $0.00 | `target / (1 - 0.15)` |
| **Wise Mid-Market Transfer** | ~0.43% | $1.15 | `(target + 1.15) / (1 - 0.0043)` |

---

## JavaScript Functions

```javascript
const round2 = (n) => Math.round((n + Number.EPSILON) * 100) / 100;

// 1. Stripe US (2.9% + $0.30) & Reverse Fee
export function calcStripeUS(amount) {
  const fee = round2(amount * 0.029 + 0.30);
  return { gross: amount, fee, net: round2(amount - fee) };
}

export function reverseStripeUS(targetNet) {
  const gross = round2((targetNet + 0.30) / (1 - 0.029));
  const fee = round2(gross - targetNet);
  return { gross, fee, net: targetNet };
}

// 2. PayPal Checkout (3.49% + $0.49) & Goods & Services (2.99%)
export function calcPayPalCheckout(amount) {
  const fee = round2(amount * 0.0349 + 0.49);
  return { gross: amount, fee, net: round2(amount - fee) };
}

export function reversePayPalCheckout(targetNet) {
  const gross = round2((targetNet + 0.49) / (1 - 0.0349));
  const fee = round2(gross - targetNet);
  return { gross, fee, net: targetNet };
}

export function calcPayPalGoodsServices(amount) {
  const fee = round2(amount * 0.0299);
  return { gross: amount, fee, net: round2(amount - fee) };
}

// 3. Etsy US (6.5% transaction + 3% payment processing + $0.45 fixed)
export function calcEtsyUS(amount) {
  const fee = round2(amount * (0.065 + 0.03) + 0.45);
  return { gross: amount, fee, net: round2(amount - fee) };
}

export function reverseEtsyUS(targetNet) {
  const gross = round2((targetNet + 0.45) / (1 - (0.065 + 0.03)));
  const fee = round2(gross - targetNet);
  return { gross, fee, net: targetNet };
}

// 4. Amazon FBA/FBM (15% referral fee)
export function calcAmazonReferral(amount) {
  const fee = round2(amount * 0.15);
  return { gross: amount, fee, net: round2(amount - fee) };
}

// 5. Wise Mid-Market Transfer (~0.43% + $1.15)
export function calcWiseTransfer(amount) {
  const fee = round2(amount * 0.0043 + 1.15);
  return { sendAmount: amount, fee, recipientReceives: round2(amount - fee) };
}
```

---

## Python Functions

```python
# 1. Stripe US (2.9% + $0.30) & Reverse Fee
def calc_stripe_us(amount: float) -> dict:
    fee = round(amount * 0.029 + 0.30, 2)
    return {"gross": amount, "fee": fee, "net": round(amount - fee, 2)}


def reverse_stripe_us(target_net: float) -> dict:
    gross = round((target_net + 0.30) / (1 - 0.029), 2)
    fee = round(gross - target_net, 2)
    return {"gross": gross, "fee": fee, "net": target_net}


# 2. PayPal Checkout (3.49% + $0.49) & Goods & Services (2.99%)
def calc_paypal_checkout(amount: float) -> dict:
    fee = round(amount * 0.0349 + 0.49, 2)
    return {"gross": amount, "fee": fee, "net": round(amount - fee, 2)}


def reverse_paypal_checkout(target_net: float) -> dict:
    gross = round((target_net + 0.49) / (1 - 0.0349), 2)
    fee = round(gross - target_net, 2)
    return {"gross": gross, "fee": fee, "net": target_net}


def calc_paypal_goods_services(amount: float) -> dict:
    fee = round(amount * 0.0299, 2)
    return {"gross": amount, "fee": fee, "net": round(amount - fee, 2)}


# 3. Etsy US (6.5% transaction + 3% payment processing + $0.45 fixed)
def calc_etsy_us(amount: float) -> dict:
    fee = round(amount * (0.065 + 0.03) + 0.45, 2)
    return {"gross": amount, "fee": fee, "net": round(amount - fee, 2)}


def reverse_etsy_us(target_net: float) -> dict:
    gross = round((target_net + 0.45) / (1 - (0.065 + 0.03)), 2)
    fee = round(gross - target_net, 2)
    return {"gross": gross, "fee": fee, "net": target_net}


# 4. Amazon FBA/FBM (15% referral fee)
def calc_amazon_referral(amount: float) -> dict:
    fee = round(amount * 0.15, 2)
    return {"gross": amount, "fee": fee, "net": round(amount - fee, 2)}


# 5. Wise Mid-Market Transfer (~0.43% + $1.15)
def calc_wise_transfer(amount: float) -> dict:
    fee = round(amount * 0.0043 + 1.15, 2)
    return {"send_amount": amount, "fee": fee, "recipient_receives": round(amount - fee, 2)}
```
