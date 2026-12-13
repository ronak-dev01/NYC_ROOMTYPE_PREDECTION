# 🏙️ NYC Airbnb Room Type Predictor

A machine learning web application that predicts the **room type** of a New York City Airbnb listing (*Entire home/apt*, *Private room* or *Shared room*) from listing details such as location, price, reviews and availability.

The trained scikit-learn pipeline is served through a **FastAPI** REST API and consumed by a clean **HTML/CSS/JavaScript** frontend.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6.1-F7931E)
![Deployed on Render](https://img.shields.io/badge/Deployed%20on-Render-46E3B7)

---

## 📸 Dashboard Preview

<!-- Add your screenshot below.
     1. Create a folder named "assets" in the repo and upload your image (e.g. dashboard.png)
     2. Keep the line below, or change the file name to match your image -->

<div align="center">
  <img src="assets/dashboard.png" alt="NYC Airbnb Room Type Predictor Dashboard" width="900">
</div>


## 🔗 Live Demo

| Component | Link |
|-----------|------|
| Frontend | https://nyc-roomtype-predection-1.onrender.com |
| API | https://nyc-airbnb-room-type-predictor.onrender.com |
| API Docs (Swagger) | https://nyc-airbnb-room-type-predictor.onrender.com/docs |

> ⏳ The API is hosted on Render's free tier, so the first request after a period of inactivity may take 30–60 seconds while the server wakes up.

---

## ✨ Features

- Predicts one of three room types: **Entire home/apt**, **Private room**, **Shared room**
- Returns **class probabilities** along with the prediction
- Input validation with **Pydantic** (valid coordinate ranges, positive price, night and availability limits)
- **CORS enabled**, so the API can be used from any frontend
- Responsive web interface with **example listings** for quick testing
- Auto-generated interactive API docs at `/docs`

---

## 🧰 Tech Stack

| Layer | Technologies |
|-------|--------------|
| Machine Learning | Python, Pandas, scikit-learn, joblib |
| Backend | FastAPI, Uvicorn, Pydantic |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Render (Web Service + Static Site) |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```
NYC_ROOMTYPE_PREDECTION/
├── main.py               # FastAPI application and /predict endpoint
├── Model_Pipeline.pkl    # Trained scikit-learn pipeline
├── requirements.txt      # Python dependencies
├── index.html            # Frontend page
├── style.css             # Frontend styling
├── script.js             # Frontend logic (calls the API)
├── assets/               # Screenshots used in this README
└── README.md
```

---

## 📥 Input Features

| Feature | Type | Description |
|---------|------|-------------|
| `latitude` | float | Latitude of the listing (-90 to 90) |
| `longitude` | float | Longitude of the listing (-180 to 180) |
| `price` | float | Price per night (must be greater than 0) |
| `minimum_nights` | int | Minimum nights required (1 to 365) |
| `number_of_reviews` | int | Total number of reviews |
| `reviews_per_month` | float | Average reviews per month |
| `calculated_host_listings_count` | int | Number of listings by the host |
| `availability_365` | int | Days available in a year (0 to 365) |
| `neighbourhood_group` | string | Borough (e.g. Manhattan, Brooklyn) |
| `neighbourhood` | string | Neighbourhood name |

---

## 🚀 Getting Started

### Prerequisites
- Python **3.12** (recommended)
- Git

### 1. Clone the repository
```bash
git clone https://github.com/ronak-dev01/NYC_ROOMTYPE_PREDECTION.git
cd NYC_ROOMTYPE_PREDECTION
```

### 2. Create a virtual environment and install dependencies
```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run the API
```bash
uvicorn main:app --reload
```
The API runs at `http://127.0.0.1:8000` and the docs at `http://127.0.0.1:8000/docs`.

### 4. Run the frontend
In `script.js`, point the API address to your local server:
```js
const API_BASE_URL = "http://127.0.0.1:8000";
```
Then open `index.html` in your browser.

---

## 📡 API Reference

### `POST /predict`

**Request body**
```json
{
  "latitude": 40.7484,
  "longitude": -73.9857,
  "price": 120,
  "minimum_nights": 2,
  "number_of_reviews": 84,
  "reviews_per_month": 2.3,
  "calculated_host_listings_count": 1,
  "availability_365": 210,
  "neighbourhood_group": "Manhattan",
  "neighbourhood": "Midtown"
}
```

**Response**
```json
{
  "Predicted_room_type": "Entire home/apt",
  "Probability": [0.82, 0.17, 0.01]
}
```
The probabilities follow the model's class order (alphabetical): Entire home/apt, Private room, Shared room.

**cURL example**
```bash
curl -X POST "https://nyc-airbnb-room-type-predictor.onrender.com/predict" \
  -H "Content-Type: application/json" \
  -d '{"latitude":40.7484,"longitude":-73.9857,"price":120,"minimum_nights":2,"number_of_reviews":84,"reviews_per_month":2.3,"calculated_host_listings_count":1,"availability_365":210,"neighbourhood_group":"Manhattan","neighbourhood":"Midtown"}'
```

---

## ☁️ Deployment on Render

**Backend (Web Service)**
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
- Environment variable: `PYTHON_VERSION = 3.12.8`

**Frontend (Static Site)**
- Build command: *(leave empty)*
- Publish directory: `.`

> ⚠️ The pinned libraries do not yet support Python 3.14, so make sure the Python version is set to 3.12 on Render.

---

## 🔮 Future Improvements

- Add model performance metrics and feature importance charts
- Support batch predictions from a CSV upload
- Add a map view to pick a location instead of typing coordinates
- Containerize the app with Docker

---

## 👤 Author

**Ronak**
BCA (Computer Science), GGSIPU, Delhi

- GitHub: [@ronak-dev01](https://github.com/ronak-dev01)

---

⭐ If you found this project useful, consider giving it a star!
