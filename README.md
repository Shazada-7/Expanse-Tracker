# 📊 Flask-Sentinel: Dynamic Expense Tracker & Visualizer

A sophisticated, full-stack financial monitoring application built to transform raw spending data into actionable visual insights. Featuring a modern dark-mode UI, real-time data visualization, and seamless SQLite integration.

---

## 🎯 The Mission
Manual budget tracking is often tedious and prone to error. I developed this **Expense Tracker** to bridge the gap between **static data entry** and **dynamic visualization**. This project demonstrates my ability to handle the full lifecycle of a web application—from database schema design to frontend state management.

## 🛠️ Tech Stack & Architecture

### **Core Backend**
* **Flask (Python 3.11+):** Leveraged for robust routing and server-side logic.
* **SQLAlchemy ORM:** Used to abstract complex SQL queries into Pythonic interactions for the SQLite backend.
* **Jinja2:** Used for dynamic server-side rendering of templates and logic-based UI components.

### **Modern Frontend**
* **Tailwind CSS:** Utilized for a high-performance, responsive "Dark Mode" aesthetic.
* **Chart.js:** Integrated interactive **Pie and Bar charts** to visualize categorical spending and temporal trends.
* **JavaScript (ES6):** Orchestrates front-end interactivity and data parsing for the charts.

---

## 🚀 Key Features & Capabilities

* **Full CRUD Lifecycle:** Users can create, read, update, and delete expenses with instant database synchronization.
* **Smart Data Filtering:** Implemented a multi-parameter filter system (Date Range + Category) to drill down into specific financial data.
* **CSV Data Portability:** Built an export engine that allows users to download their filtered data as a `.csv` file for external audit.
* **Responsive Visualization:** A dual-chart system that automatically recalculates and animates based on user input.

---

## 🏗️ Project Structure

```bash
├── instance/               # SQLite Database storage
│   └── expenses.db         # Persistent relational data
├── templates/              # Jinja2 HTML Templates
│   ├── base.html           # Layout skeleton & Tailwind CDN
│   ├── index.html          # Main Dashboard & Chart logic
│   └── edit.html           # Transaction modification interface
├── app.py                  # Main Application logic & API routes
└── requirements.txt        # Project dependencies
```

## 💡 Engineering Challenges Overcome

Building a full-stack dashboard involves more than just writing code; it requires solving logic and integration hurdles. Here are the key technical challenges I solved:

### **1. Bridging the Python-JavaScript Data Gap**
**Challenge:** Flask (Python) handles the data, but Chart.js (JavaScript) renders the visuals. Passing data between these two environments while maintaining the correct format for dates and currency was a significant hurdle.
**Solution:** I implemented a data-serialization layer in the Flask routes. By converting SQLAlchemy query results into a structured JSON format, the frontend can dynamically parse the spending categories and time-series data without data corruption.



### **2. State Management & Real-Time UI Updates**
**Challenge:** Ensuring that when a user adds or deletes an expense, the charts reflect the change immediately without requiring a manual page refresh.
**Solution:** I utilized a combination of Jinja2 server-side rendering and JavaScript event listeners. This ensures the database stays synchronized with the visual UI, providing a seamless "Single Page" feel to the dashboard.

### **3. Complex Data Filtering Logic**
**Challenge:** Building a filter that could handle multiple optional parameters (Date Range + Category) simultaneously in a single SQL query.
**Solution:** I developed a dynamic query builder using **SQLAlchemy**. Instead of hard-coding queries, the application checks which filters are active and builds the `WHERE` clause programmatically, ensuring the dashboard is both flexible and performant.

---

## 🔧 Installation and Setup

Follow these steps to get your local development environment running:

### **Prerequisites**
* Python 3.8 or higher
* Pip (Python package manager)
  
### **1. Install Flask:**
```bash
pip install flask
```

### **2. Setup Virtual Environment:**
```bash
python -m venv venv
venv\Scripts\activate.bat
```

### **3. Install Dependencies:**
```bash
pip install -r requirements.txt
```

### **3. Launch the Application:**
```bash
python app.py
```

