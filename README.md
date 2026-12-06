# 🚀 Fast API Scanner (Phone Number Bruteforcer)

A high-speed, multi-threaded Python script designed to brute-force specific phone number combinations via API endpoints. It features a live terminal dashboard, strict network retry logic, and intelligent fake-number filtering.

## ✨ Features
- **Multi-Threaded Scanning:** Scans thousands of combinations per minute using concurrent threads.
- **Live Terminal Dashboard:** Displays current group, remaining groups, and total scanned count.
- **Smart Filtering:** Automatically skips fake patterns (e.g., `1234`, `1111`, `0123`) to save time.
- **Network Safe:** Automatically waits and retries if the internet disconnects, ensuring zero numbers are missed.
- **Telegram Integration:** Optional bot support to send a message directly to your phone when an account matches.

## 🛠️ Requirements & Installation

To run this script on your PC or Mobile (Termux), you need Python and the `requests` library.

1. Clone the repository:
   ```bash
   git clone https://github.com/nirajuarangabad/Fast-API-Scanner.git
Install the required dependency (requests):

bash
pip install requests
🚀 Usage
Open your terminal (CMD/Termux).

Run the script:

bash
python edu_intern_bruteforce.py
Enter the target Registration Number (Password).

Enter the Last 4 digits of the target phone number.

Select the thread speed (1-4). Note: 50-100 is recommended for stable networks.

⚙️ Configuration
Open the script in a text editor to add your own Telegram Bot Credentials:

python
BOT_TOKEN = "YOUR_BOT_TOKEN_HERE" 
CHAT_ID = "YOUR_CHAT_ID_HERE"
⚠️ Disclaimer
This tool is created for educational and research purposes only. The developer is not responsible for any misuse or damage caused by this program.

