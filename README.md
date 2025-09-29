# ASN Creative Agency WhatsApp Marketing Script

This Python project allows you to send **personalized WhatsApp messages** to a list of contacts automatically using **WhatsApp Web**. 
It is designed for outreach and marketing campaigns for ASN Creative Agency, helping to connect with potential clients efficiently.

---

## ⚡ Features
- Send customized WhatsApp messages to multiple contacts from an Excel or CSV file.
- Personalize messages with contact names.
- Automatically opens WhatsApp Web and sends messages.
- Delay between messages to avoid WhatsApp restrictions.
- Error handling for failed messages.

---

## 📂 Project Structure
asn-whatsapp-marketing/
│
├── contacts.xlsx # Excel file with contact names & phone numbers
├── whatsapp_marketing.py # Main Python script
├── README.md # Project documentation
└── requirements.txt # Python dependencies


---

## 🛠️ Requirements
- Python 3.7+
- Packages:
  - `pandas`
  - `pywhatkit`
  - `time` (standard library)
  
Install dependencies via pip:

```bash
pip install pandas pywhatkit
📝 Usage
Prepare an Excel file (contacts.xlsx) with two columns:

name → Contact’s name

phone → Phone number (10 digits, without country code)

Update your message in the script (whatsapp_marketing.py) with your template. Example:

python
Copy code
message_template = """Hello {name} 👋

Thank you for showing interest in ASN Creative Agency! 🚀
We’d love to know more about your requirements...
"""
Run the Python script:

bash
Copy code
python whatsapp_marketing.py
WhatsApp Web will open and send messages automatically. The script waits between messages to prevent account restrictions.

⚠️ Important Notes
Do not send messages to random numbers — only message people who have opted in to receive communication. Sending bulk unsolicited messages may result in WhatsApp account bans.

Start with a small number of messages per day (20–30) and gradually increase to avoid restrictions.

For large-scale campaigns, consider using the official WhatsApp Business API.

💡 Recommended Improvements
Add a check for invalid phone numbers to reduce failed attempts.

Use CSV input for easier integration with other tools.

Add logging to track which messages were successfully sent.

Integrate with Twilio WhatsApp API for safer automation.

📌 License
This project is for educational and marketing purposes. Use responsibly and comply with WhatsApp policies.

📞 Contact
ASN Creative Agency
Email: info@asncreativeagency.com
Website: www.asncreativeagency.com


---
