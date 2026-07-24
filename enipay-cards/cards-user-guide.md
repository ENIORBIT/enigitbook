# Cards User Guide

End-to-end path from a new account to an active, funded card:

> **Register → Set up 2FA → Complete KYC → Apply for card → Deposit → Spend & track**

Steps 1–3 (registration, 2FA, KYC) are covered in the [ENIPAY App User Guide](../enipay-app/user-guide.md).

{% embed url="https://youtu.be/SvgxJl983ZA" %}

{% stepper %}
{% step %}
## Apply for a Virtual Card

**Prerequisites**

* KYC identity verification completed
* 10U available balance for the card issuance fee

**Steps**

1. Open the ENIPAY App home page, tap **Card** in the bottom bar, then tap **Apply for Card** on the card management page.
2. The application screen shows supported third-party apps, fee rates, settlement currency, and card scheme details — review each item, tap **Apply for Card**, then confirm the 10U issuance fee payment in the pop-up.
3. After payment, the screen shows **Card Under Review**. Review typically completes in **\~30 minutes** — no further action needed. Once approved, the card is activated and full details appear on the card management page.
{% endstep %}

{% step %}
## Apply for a Physical Card

Physical card applications are rolling out progressively. The detailed application flow and shipping timelines will be published here once available. For current tier coverage and KYC requirements, see the [Cards Intro](cards-intro/cards-rate.md) page.
{% endstep %}

{% step %}
## Fund Your Card Account

Two funding methods are supported (no fiat deposits): **on-chain stablecoin deposit** and **ENIPAY account-to-account transfer**.

### On-chain deposit

1. On the app home page, tap **Deposit** and select **On-chain Deposit**.
2. Choose the stablecoin (USDT / USDC) and confirm the **asset and network match exactly** — mismatches can cause unrecoverable loss.
3. Send funds from your wallet or exchange to the displayed deposit address; the balance arrives after network confirmation.

{% hint style="warning" %}
Asset and network mismatches can cause unrecoverable loss.
{% endhint %}

### Account-to-account transfer

Available only between accounts that have passed review.

* **To receive**: tap **Deposit → Receive from another ENIPAY account**, then save your payment QR code screenshot and share it.
* **To send**: on the home page tap **USDT → Withdraw → Transfer to ENIPAY user**, scan the recipient's QR code, enter the amount, verify the details, and confirm. Funds arrive in real time (subject to on-screen confirmation).

{% hint style="info" %}
Ensure sufficient available balance before transferring; verify the recipient has a registered, approved ENIPAY account.
{% endhint %}
{% endstep %}

{% step %}
## Check Transactions & Statements

Open the app → tap **Card** in the bottom bar → card management page → **Transaction Details**.

You can view cumulative spend, transaction count, and an itemized list of recent transactions.
{% endstep %}

{% step %}
## Support

Questions during onboarding? Contact **tech@enipay.me**.
{% endstep %}
{% endstepper %}
