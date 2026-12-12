# 🏠 Real Estate Chat Bot

A web-based real estate application built with **Python and Flask**. It provides a chatbot-style interface for estimating property prices and displaying properties from a housing dataset that fall within a user's budget. The application also includes user login and registration pages, a dashboard, saved reports, and PDF report export.

## ✨ Features

- **User registration and login** – basic account registration and login flow.
- **Dashboard** – displays the signed-in user's dashboard and saved reports.
- **Property chatbot** – accepts a budget and property-related input through a chat interface.
- **Price estimation** – uses a trained Random Forest Regression model to estimate a property price from housing-dataset averages.
- **Budget-based property matching** – displays up to five dataset records whose listed price is within the submitted budget.
- **Property trends page** – provides a page for property-trend information.
- **Saved reports** – stores and displays report records using SQLite.
- **Report details and PDF export** – opens a saved report and exports it as a PDF.

> **Note:** The current `/chat` implementation reads `square_feet` and `budget`, but the prediction is made using the mean values of the model input columns. The `square_feet` value is not currently used in the prediction. Property matches are filtered by price from the local dataset; they are not live property listings.

## 🧰 Technology Stack

### Main Flask application
- **Python** – application logic and machine-learning workflow.
- **Flask** – web framework and routing.
- **Pandas / NumPy** – dataset handling and numerical operations.
- **Scikit-learn** – `RandomForestRegressor` and train/test split.
- **SQLite** – saved-report storage.
- **ReportLab** – PDF report generation.
- **HTML, CSS and JavaScript** – web pages and browser-side interactions.

### React/Vite components
The repository also contains a small React 18 / Vite frontend under `src/components/`, with Tailwind CSS listed in the frontend development dependencies. These files are separate from the Flask template-based pages in the current application.

## 📁 Project Structure

```text
Real-Estate-Chat-Bot/
│
├── src/
│   └── components/
│       ├── pages/
│       │   └── dashboard.jsx
│       ├── AccountSettings.jsx
│       ├── App.js
│       ├── PropertyTrends.jsx
│       └── comingsoongraph.jsx
│
├── templates/
│   ├── account_settings.html
│   ├── create_report.html
│   ├── dashboard.html
│   ├── home.html
│   ├── index.html
│   ├── login.html
│   ├── property_trends.html
│   ├── register.html
│   ├── saved_reports.html
│   └── view_report.html
│
├── app.py
├── housing.csv
├── housing_dataset.csv
├── reports.db
├── package.json
├── package-lock.json
├── .gitignore
├── Property.png
├── Chatbot (1).png
├── dashboard.png
├── login page.png
├── Account details.png
├── Reports (1).png
├── January Market Analysis.pdf
└── README.md
```

## ⚙️ Setup and Installation

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Real-Estate-Chat-Bot
```

Replace `<YOUR_GITHUB_REPOSITORY_URL>` with the URL of your GitHub repository.

### 2. Create and activate a virtual environment

**Windows (Command Prompt):**

```cmd
python -m venv venv
venv\Scripts\activate
```

** macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Python dependencies

```bash
pip install Flask pandas numpy scikit-learn reportlab
```

### 4. Configure the housing dataset path

The current `app.py` contains a machine-specific absolute path for `housing.csv`. This path will not work on another computer. In `app.py`, replace:

```python
data = pd.read_csv(r"C:\Users\DELL\OneDrive\Desktop\house_bot_project\housing.csv")
```

with a path relative to the project directory:

```python
import os

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
data = pd.read_csv(os.path.join(BASE_DIR, "housing.csv"))
```

Keep `housing.csv` in the project root, alongside `app.py`.

### 5. Run the Flask application

```bash
python app.py
```

Open the local address printed by Flask in your browser (normally `http://127.0.0.1:5000/`).

## 🖥️ Running the React/Vite frontend (optional)

The repository includes a separate Vite frontend configuration. To install its dependencies and start its development server:

```bash
npm install
npm run dev
```

This starts the Vite development server. It is separate from the Flask application; the current Flask routes render pages from the `templates/` directory.

## 🧠 Machine Learning Workflow

The Flask application:

1. Loads `housing.csv` with Pandas.
2. Selects these input columns:
   - `Avg. Area Income`
   - `Avg. Area House Age`
   - `Avg. Area Number of Rooms`
   - `Avg. Area Number of Bedrooms`
   - `Area Population`
3. Uses `Price` as the target column.
4. Splits the data into training and test sets.
5. Trains a `RandomForestRegressor` with 100 estimators.
6. Uses the trained model to produce a price estimate in the chatbot response.

The current implementation predicts using the mean of the selected dataset features. It does not yet use the submitted square-footage value as a model input.

## 🗃️ Database

The application uses SQLite through `reports.db`. The `reports` table is initialized by the `init_db()` function and stores:

- `id`
- `name`
- `date`
- `type`
- `description`

Ensure the database file is writable by the application. If the database is not present, confirm that the database initialization function is called when starting the application.

## 🖼️ Application Screenshots

The repository includes the following UI images. GitHub displays them when the filenames are kept in the project root.

### Dashboard
![Dashboard](dashboard.png)

### Property view
![Property](Property.png)

### Chatbot
![Chatbot](Chatbot%20%281%29.png)

### Login page
![Login page](login%20page.png)

### Account details
![Account details](Account%20details.png)

### Saved reports
![Saved reports](Reports%20%281%29.png)

## 🔐 Important Notes

- The current user store is an in-memory Python dictionary. Registered users are lost when the Flask process restarts; this is not production-ready authentication.
- The current code stores submitted passwords directly in that in-memory dictionary. Use secure password hashing and persistent user storage before deploying.
- Replace the hard-coded Flask secret key with an environment variable before deployment.
- Run Flask in debug mode only during local development.
- Do not commit private credentials, production databases, or sensitive user data to a public repository.

## 🚀 Future Improvements

- Store user accounts persistently and implement secure authentication.
- Use the user's actual property inputs in the price-prediction model.
- Add model evaluation metrics such as MAE, RMSE and R².
- Improve property filtering with location, area and other relevant criteria.
- Connect to a verified, regularly updated property data source for live listings.
- Integrate the React frontend with the Flask backend if a single combined frontend is desired.
- Add automated tests and a `requirements.txt` file.

## 👨‍💻 Author

**Nihar S.**

---

If you find this project useful, feel free to ⭐ the repository.
