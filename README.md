<div align="center">

<img src="static/img/logo.png" alt="FlashAI logo" width="120" />

# ⚡ FlashAI

### Turn any PDF into smart, study-ready flashcards — powered by AI.

Upload a document, and FlashAI reads it, understands it, and generates
multiple-choice flashcards you can study, edit, and organize by category.

<br />

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2-092E20?style=for-the-badge&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-DB-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Enabled-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## ✨ Features

- 📄 **PDF → Flashcards** — Upload a PDF and let AI extract the key ideas into study cards.
- 🤖 **AI generation** — Uses the [Bytez](https://bytez.com) SDK (`Qwen3-4B-Instruct`) to write multiple-choice questions, with a smart heuristic fallback when AI is unavailable.
- 🧠 **Study mode** — Flip through cards by category and test yourself with multiple-choice options.
- 🗂️ **Categories** — Group flashcards into your own collections.
- ✏️ **Full CRUD** — Create, edit, and delete both flashcards and categories.
- 🔐 **Accounts** — Secure sign-up / login via `django-allauth` (username, email, Google & GitHub ready).
- 📱 **Installable PWA** — Add FlashAI to your home screen and use it like a native app.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Django 5.2 (Python 3.13) |
| **Database** | SQLite |
| **Auth** | django-allauth |
| **AI** | Bytez SDK — `Qwen/Qwen3-4B-Instruct-2507` |
| **PDF parsing** | PyPDF2 |
| **Config** | python-decouple (`.env`) |
| **Frontend** | Django Templates + widget-tweaks |
| **App shell** | django-pwa |

---

## 🚀 Getting Started

> **Prerequisite:** Python 3.13 installed and on your PATH.

### 1. Enter the project folder
```powershell
cd "path\to\FLASHAI(LAST)\FlashAI"
```

### 2. Create & activate a virtual environment
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```
> If activation is blocked, run once: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`
>
> On macOS / Linux: `source venv/bin/activate`

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure your environment
Create a `.env` file in the project root (next to `manage.py`):
```env
SECRET_KEY=your-django-secret-key
BYTEZ_API_KEY=your-bytez-api-key
DEBUG=True
```
> No `BYTEZ_API_KEY`? FlashAI still works — it falls back to a built-in
> heuristic that builds flashcards without calling the AI.

### 5. Set up the database
```bash
python manage.py migrate
```

### 6. (Optional) Create an admin account
```bash
python manage.py createsuperuser
```

### 7. Run the server
```bash
python manage.py runserver
```

Open **http://127.0.0.1:8000/** 🎉

> Use `127.0.0.1` rather than `localhost` — `ALLOWED_HOSTS` is set to `127.0.0.1`.

---

## 🗺️ Routes

| Path | Name | Description |
|------|------|-------------|
| `/` | `home` | Dashboard with flashcard count & recent cards |
| `/upload-pdf/` | `upload_pdf` | Upload a PDF and auto-generate flashcards |
| `/create/` | `create_flashcard` | Manually create a flashcard |
| `/list/` | `flashcard_list` | View all your flashcards |
| `/<pk>/edit/` | `flashcard_update` | Edit a flashcard |
| `/<pk>/delete/` | `flashcard_delete` | Delete a flashcard |
| `/add-category/` | `create_category` | Create a category |
| `/delete-category/<pk>/` | `delete_category` | Delete a category |
| `/flashcards/study/` | `study_flashcards` | Study mode (by category) |
| `/api/flashcard_count/` | `api_flashcard_count` | JSON count endpoint |
| `/accounts/…` | — | Login / signup (allauth) |
| `/admin/` | — | Django admin |

---

## 📁 Project Structure

```
FlashAI/
├── manage.py
├── requirements.txt
├── .env                    # your secrets (not committed)
├── mysite/                 # project config
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py / asgi.py
├── FlashAI/                # main app
│   ├── models.py           # Category, Flashcard, PDFDocument
│   ├── views.py            # dashboard, upload, study, CRUD
│   ├── utils.py            # PDF extraction + AI generation
│   ├── forms.py
│   ├── urls.py
│   └── templates/
├── static/                 # css, js, images, PWA icons
├── pdfs/                   # uploaded PDFs
└── media/                  # user uploads
```

---

## 🧩 How It Works

```
 PDF upload  ──▶  PyPDF2 extracts text  ──▶  Bytez AI (Qwen3-4B)
                                                     │
                          fallback heuristic  ◀──────┘ (if AI unavailable)
                                                     │
                                                     ▼
                            Multiple-choice flashcards saved to your account
```

---

<div align="center">

Made with ⚡ and Django · FlashAI

</div>
