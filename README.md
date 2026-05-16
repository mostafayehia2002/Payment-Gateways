<div align="center">

# 💳 Payment Gateways Project

One-line: A Laravel app that demonstrates a clean, interface-driven payment flow with callback handling and success/failure views.

![Laravel](https://img.shields.io/badge/Laravel-10.x-red?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.x-777bb4?style=for-the-badge&logo=php&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/TailwindCSS-3.x-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Pest](https://img.shields.io/badge/Testing-Pest-FF5C00?style=for-the-badge&logo=pestphp&logoColor=white)

</div>

## ⚡ Quick Links

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Installation](#-installation)
- [Quick Start Guide](#-quick-start-guide)
- [API Documentation](#-api-documentation)
- [Project Structure](#-project-structure)
- [Authentication](#-authentication)
- [Testing--deployment](#-testing--deployment)
- [Support--license](#-support--license)

## ✨ Features

**Core Flow**
- Payment request processing via a gateway interface
- Callback handling with automatic success/failure redirect
- Success and failure views for user feedback

**Architecture**
- `PaymentGatewayInterface` for gateway abstraction
- Base payment service to standardize HTTP requests
- Provider-ready pattern for multiple gateways

## 🧱 Tech Stack

- Backend: Laravel, PHP
- Frontend: Blade, Vite, Tailwind CSS
- Testing: Pest/PHPUnit

## 🛠️ Installation

```bash
git clone <repository-url>
cd <project-folder>
composer install
copy .env.example .env
php artisan key:generate
```

Update `.env` with your database credentials and ensure:

```env
SESSION_DRIVER=file
CACHE_STORE=file
```

## 🚀 Quick Start Guide

```bash
php artisan migrate
php artisan serve
```

Open the app at `http://127.0.0.1:8000` and use the payment flow endpoints below.

## 📡 API Documentation

| Method | Endpoint | Description | Auth |
| --- | --- | --- | --- |
| POST | `/api/payment/process` | Start a payment flow and forward to gateway | No |
| GET, POST | `/api/payment/callback` | Gateway callback handler | No |
| GET | `/api/user` | Current user details | Sanctum |

Example request:

```bash
curl -X POST http://127.0.0.1:8000/api/payment/process \
  -H "Content-Type: application/json" \
  -d '{"amount": 100, "currency": "USD"}'
```

## 🧭 Project Structure

```text
app/
  Http/Controllers/PaymentController.php
  Interfaces/PaymentGatewayInterface.php
  Services/BasePaymentService.php
  Providers/PaymentServiceProvider.php
routes/
  web.php
  api.php
resources/views/
  payment-success.blade.php
  payment-failed.blade.php
```

## 🔐 Authentication

- Sanctum is enabled for the `/api/user` endpoint.
- Payment endpoints are public by default; you can protect them with middleware if needed.

## ✅ Testing & 🚢 Deployment

```bash
php artisan test
```

Deployment outline:

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

## 🤝 Support & 📄 License

- Support: Maintained by Mostafa Yehia.
- License: Not specified in this repository.

---

Mostafa Yehia
