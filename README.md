<div align="center">

# ⚡ XP OPU — JWT API

**A lightweight Free Fire JWT API powered by Flask**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-API-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Status](https://img.shields.io/badge/Status-Active-22C55E?style=for-the-badge)](#)

**Built with precision. Powered by XP OPU.**

</div>

---

## ✦ Overview

XP OPU JWT API is a Flask-based API that provides token generation and Free Fire version information through simple HTTP endpoints. It supports both `GET` and `POST` requests for the main authentication route.

## 🚀 Features

- JWT/token generation endpoint
- GET and POST request support
- Current game-version information
- OB version increment and decrement endpoints
- JSON responses
- Simple deployment with Vercel or a Python environment

## 🧩 API Endpoints

| Method | Endpoint | Description |
|:--|:--|:--|
| `GET` | `/` | API information and available routes |
| `GET` | `/token` | Generate token and return account details |
| `GET` | `/xpopu` | Generate authentication response |
| `POST` | `/xpopu` | Generate authentication response using JSON or form data |
| `GET` | `/version` | Get the current Free Fire release version |
| `GET` | `/update+` | Increase the OB version by one |
| `GET` | `/update-` | Decrease the OB version by one |

### Request examples

**GET — `/token`**

```http
GET /token?uid=YOUR_UID&password=YOUR_PASSWORD
```

**GET — `/xpopu`**

```http
GET /xpopu?uid=YOUR_UID&password=YOUR_PASSWORD
```

**POST — `/xpopu`**

```json
{
  "uid": "YOUR_UID",
  "password": "YOUR_PASSWORD"
}
```

> Replace the example values with your own credentials. Keep credentials private and only use accounts you are authorized to access.

## ⚙️ Installation

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_DIRECTORY
pip install -r requirements.txt
python app.py
```

The API runs on port `8789` by default. If the `PORT` environment variable is set, the application uses that port instead.

## ☁️ Deployment

1. Upload the project files to a GitHub repository.
2. Import the repository into Vercel (or deploy it in a compatible Python hosting environment).
3. Configure the project for the Flask application in `app.py`.
4. Deploy and test the `/` endpoint.

## 📁 Project Structure

```text
.
├── app.py                  # Flask API application
├── MajoRLoGinrEs_pb2.py    # Protobuf response definitions
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

## 👨‍💻 Developer

<div align="center">

**XP OPU**

Full Stack Developer · Telegram Bot Developer · API Developer · Automation Engineer

</div>

---

## ✦ Credits & Community

<div align="center">

**Created and maintained by XP OPU**

[![Telegram — XP_OWNER99](https://img.shields.io/badge/TELEGRAM-XP__OWNER99-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/XP_OWNER99)

[![Telegram Community — FFBDTEAM](https://img.shields.io/badge/TELEGRAM_COMMUNITY-FFBDTEAM-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/FFBDTEAM)

**© XP OPU · All rights reserved.**

*Build. Automate. Innovate.*

</div>
