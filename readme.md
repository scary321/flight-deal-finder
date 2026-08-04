✈️ Flight Deal Finder

A Python application that automatically searches for low-cost flights, compares them against your target prices stored in Google Sheets via Sheety, and sends notifications through Gmail and Twilio when a cheaper flight is found.

🚀 Features
Search for flights between airports using SerpApi
Store destination data in Google Sheets using Sheety
Automatically update the lowest recorded flight price
Send email notifications using Gmail SMTP
Send WhatsApp notifications using Twilio
Cache API requests to reduce unnecessary API calls
Manage secrets securely using environment variables
🛠️ Technologies Used
Python 3
Requests
Requests-Cache
Python Dotenv
Sheety API
SerpApi
Twilio API
Gmail SMTP
📂 Project Structure
flight-deal-finder/
│── main.py
│── data_manager.py
│── flight_search.py
│── flight_data.py
│── notification_manager.py
│── requirements.txt
│── .env.example
│── README.md
└── .gitignore
⚙️ Installation

1. Clone the repository
   git clone https://github.com/<your-username>/flight-deal-finder.git
   cd flight-deal-finder
2. Create a virtual environment
   python -m venv venv

Activate it:

Windows

venv\Scripts\activate

macOS/Linux

source venv/bin/activate 3. Install dependencies
pip install -r requirements.txt 4. Create a .env file

Copy .env.example and fill in your credentials.

Required environment variables include:

SHEETY_PRICES_ENDPOINT
SHEETY_USERS_ENDPOINT
SHEETY_BEARER_TOKEN
SERP_API_KEY
EMAIL_PROVIDER_SMTP_ADDRESS
MY_EMAIL
MY_EMAIL_PASSWORD
TWILIO_SID
TWILIO_AUTH_TOKEN
TWILIO_VIRTUAL_NUMBER
TWILIO_VERIFIED_NUMBER
TWILIO_WHATSAPP_NUMBER
▶️ Run the Project
python main.py
📋 Workflow
Read destination and customer data from Google Sheets.
Search for available flights using SerpApi.
Compare the current flight price with the stored lowest price.
Update the sheet if a cheaper flight is found.
Send email and WhatsApp notifications.
📌 Example Output
Getting direct flights for Paris...
Paris: GBP 112

Getting direct flights for Frankfurt...
Frankfurt: GBP 227

Check your email. Lower price flight found to Frankfurt!
🔒 Security

This project uses environment variables to keep API keys and credentials secure.

Do not commit your .env file to GitHub.

📄 License

This project is for learning and educational purposes.
