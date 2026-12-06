# 🚀 Fast API Scanner (Phone Number Bruteforcer)

A high-speed, multi-threaded Python script designed to brute-force specific phone number combinations via API endpoints. It features a live terminal dashboard, strict network retry logic, and intelligent fake-number filtering.

## ✨ Features
- **Multi-Threaded Scanning:** Scans thousands of combinations per minute using concurrent threads.
- **Live Terminal Dashboard:** Displays current group, remaining groups, and total scanned count.
- **Smart Filtering:** Automatically skips fake patterns (e.g., `1234`, `1111`, `0123`) to save time.
- **Network Safe:** Automatically waits and retries if the internet disconnects, ensuring zero numbers are missed.
- **Telegram Integration:** Optional bot support to send a message directly to your phone when an account matches.

## 🛠️ Prerequisites
- Python 3.8 or higher
- `requests` library

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/Fast-API-Scanner.git
