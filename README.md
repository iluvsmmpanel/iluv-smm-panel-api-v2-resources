# iLuv SMM Panel — REST API v2 & Growth Infrastructure Resources

Official developer documentation, interactive Google Colab utilities, and technical reference guides for **[iLuv SMM Panel](https://iluvsmmpanel.com/)** — a direct wholesale Indian SMM panel based in Faridabad, Haryana, offering 100% passwordless fulfillment, Start Count tracking, automated Partial refunds, and zero-fee INR UPI billing.

---

## Interactive Google Colab Notebooks

Run our Python pacing calculators and browse the complete service and documentation indexes directly in Google Colab:

* **[Service Directory & REST API v2 Reference (Google Colab)](https://colab.research.google.com/drive/1xPdeVv5E0G6o3D61TP7tDlHKfgATAFZO)** — Complete categorized directory of Instagram, YouTube, Telegram, Threads, Facebook, TikTok, Spotify, and 24 regional country hubs, paired with a runnable Python Drip-Feed interval calculator.
* **[Technical SEO, API & Social Growth Knowledge Base (Google Colab)](https://colab.research.google.com/drive/1QSajSc3nlyilQ5T1eDLAUM03_QTZIGaI)** — Categorized index of 100+ operational guides covering REST API v2 polling, UTR reconciliation, YouTube Live stay-time, Instagram Trial Reels, and Telegram supergroup seeding, paired with an Engagement Ratio estimator.

---

## Quick Start: REST API v2 Order Example (Python)

Use the standard POST endpoint (`https://iluvsmmpanel.com/api/v2`) to automate order placement and status syncing from your reseller dashboard or WhatsApp order bot:

```python
import requests

API_URL = "[https://iluvsmmpanel.com/api/v2](https://iluvsmmpanel.com/api/v2)"
API_KEY = "YOUR_API_KEY"

# 1. Place a passwordless public-URL order
order_payload = {
    "key": API_KEY,
    "action": "add",
    "service": 2727,  # Replace with live Service ID from /services
    "link": "[https://www.youtube.com/watch?v=EXAMPLE](https://www.youtube.com/watch?v=EXAMPLE)",
    "quantity": 500
}

response = requests.post(API_URL, data=order_payload, timeout=15)
print("Order Response:", response.json())

# 2. Check batched order statuses (recommended 1–5 min cron interval)
status_payload = {
    "key": API_KEY,
    "action": "status",
    "orders": "10001,10002,10003"
}

status_res = requests.post(API_URL, data=status_payload, timeout=15)
print("Status Response:", status_res.json())
