# aitourism
# TRAIV.ai: Travel Itinerary Planner

A Flask web application prototype that creates day-wise travel plans from a destination, travel dates, budget and interests.

## 1. Problem
Planning a trip means collecting places to visit and places to eat, then arranging them into a daily schedule. This takes time.

## 2. Solution
The user fills in one form and receives a timed plan for each day, covering sightseeing, meals and activities.

## 3. Features
- Day-wise itinerary with time slots
- Built-in data for Hampi, Tirupati, Bengaluru, Hyderabad, Chennai, Delhi, Agra and Jaipur
- Choice of budget level, interests and transport
- Chat assistant with rule-based replies on locations, seasons and budgets

## 4. How it works
1. The user submits the planner form.
2. Flask calculates the number of days and maps the budget level to an amount.
3. The itinerary module picks landmarks and restaurants for the city and adds activities based on interests.
4. The results page displays the plan for each day.

## 5. Technology
| Area | Tools |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript, Jinja templates |
| Data | City lists stored in Python |

## 6. Project structure
```
TourTec/
├── app.py                  # routes and form handling
├── services/ai_services.py # itinerary generation
├── templates/              # web pages
├── static/css/             # styles
└── requirements.txt
```

## 7. Run it locally
From the repository folder:
```bash
cd TourTec
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000

https://github.com/user-attachments/assets/c4ed2fab-1509-4565-8373-01245bb703a8

<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/525add9f-86c0-4d69-815d-f4b70f097d9c" />


## 9. Current limitations
- Places are selected at random and can repeat within a day.
- Weather shown is randomly generated sample data, not a forecast.
- Budget, transport and trip pace do not yet change which places are chosen.
- Cities outside the list get generic placeholder entries.
- No AI model is used yet.

## 10. Future work
- AI-based recommendations and ranking
- Live weather data
- Route and budget optimisation
- Saving previous trips
