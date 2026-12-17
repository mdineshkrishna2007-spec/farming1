# Mandi Mitra

A small-farmer mandi selling advisor MVP. The Flask app serves a responsive dashboard for comparing onion and tomato markets, estimated transport and spoilage costs, and sample price trends. The interface supports English, Marathi, Hindi, browser voice input where available, and a plain-text advisor fallback.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000). The `/health` endpoint returns a simple application status.

## Deploy to EC2

The `Deploy to EC2` GitHub Actions workflow deploys to the configured EC2 instance after the `CI` workflow succeeds for a push to `main`. Configure these repository settings under **Settings → Secrets and variables → Actions**:

- Secret `EC2_HOST`: the instance's public IP or DNS name.
- Secret `EC2_SSH_KEY`: the full SSH private key for the `ec2-user` account.
- Variable `EC2_KNOWN_HOSTS`: the verified OpenSSH `known_hosts` entry for `EC2_HOST`.

The workflow uses the pinned host key rather than accepting an unverified SSH host key. Keep the private key in GitHub Secrets only; never commit it to the repository.

## Demo data and estimates

The mandi prices, trends, distances, and cost assumptions in `templates/index.html` are illustrative sample values. They are **not live Agmarknet prices**. The app does not fetch government data, send SMS/WhatsApp alerts, or provide a live forecast. Confirm market prices and actual transport costs locally before making a sale.

The deterministic demo ranking estimates net proceeds as:

```text
(current sample price + estimated price trend while waiting
 - estimated shared transport per quintal
 - estimated spoilage per quintal) × quantity
```

Transport is estimated at ₹2.20 per quintal per kilometre, and spoilage at 0.6% of projected price per waiting day. Replace these assumptions with locally validated figures and connect an Agmarknet/data.gov.in feed before using this for real selling decisions.
