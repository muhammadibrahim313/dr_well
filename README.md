# Dr. Well

An AI health dashboard in Streamlit. Built for the Pak Angels Generative AI Hackathon, where it came **1st at ULEFUSA and 2nd overall**.

**[Open the live app](https://dr-well.streamlit.app/)**

## What is inside

- **Dashboard:** activity and vital signs as charts
- **Nutrition:** ask an AI about food, recipes and calories
- **Medications, appointments, consultations and health records:** a page for each
- **Reports:** make a PDF

The numbers in the dashboard are made-up sample data. This is a demo, not medical advice. For a health problem, please see a doctor.

## Run it

```bash
pip install -r requirements.txt
echo "GROQ_API_KEY=your-key" > .env
streamlit run app.py
```

Built with Streamlit, Plotly and Groq.

## Team

The original repo is [devtayyabsajjad/dr_well](https://github.com/devtayyabsajjad/dr_well).
