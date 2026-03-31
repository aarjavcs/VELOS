# VELOS: Vehicle Telemetry SQL Backend

VELOS is a comprehensive vehicle telemetry system designed for real-time monitoring and management of vehicle data. It includes a robust FastAPI backend, an interactive web-based dashboard, and a simulation engine for telematics testing.

## 🚀 Key Features

- **Real-time Telemetry Tracking**: Monitor speed, RPM, battery levels, engine temperature, fuel, tire pressure, and GPS coordinates.
- **Interactive Dashboard**: A modern web interface for managing vehicles and visualizing live data.
- **Advanced Analytics**: Detailed analytics and historical data visualization for fleet management.
- **Secure Authentication**: JWT-based authentication for user logins and secure data transmission.
- **Automated Vehicle Simulation**: A built-in simulator to test system scalability and data-handling capabilities.
- **Alert System**: Configurable alerts for critical vehicle states (e.g., overheating, low fuel).

## 🛠️ Technology Stack

### **Backend**
- **Framework**: [FastAPI](https://fastapi.tiangolo.com/)
- **ORM**: [SQLAlchemy](https://www.sqlalchemy.org/)
- **Authentication**: JWT (JSON Web Tokens)
- **Rate Limiting**: [SlowAPI](https://github.com/v8tix/slowapi)
- **Logging**: Python's native logging with detailed configuration.

### **Frontend**
- **Core**: HTML5, CSS3, JavaScript (Vanilla JS)
- **Styling**: Custom CSS with a dark-themed mission control aesthetic.
- **Integration**: REST API integration with the FastAPI backend.

### **Simulator**
- **Engine**: Python script using `requests` to simulate multiple vehicles concurrently.

## 📂 Project Structure

```text
VELOS/
├── .vscode/               # IDE Configuration
├── Velos/
│   ├── backend/           # FastAPI Application
│   │   ├── app/           # Core Logic, Models, and APIs
│   │   ├── requirements.txt
│   │   └── Procfile       # Deployment Configuration
│   ├── frontend/          # Web Dashboard
│   │   ├── index.html     # Landing Page
│   │   ├── dashboard.html # Main Control Interface
│   │   ├── js/            # UI Logic and API Calls
│   │   └── css/           # Styling Modules
│   ├── simulator/         # Telemetry Data Simulator
│   │   └── simulator.py
│   └── README.md          # Internal Documentation
└── README.md              # Main Project Documentation
```

## 🏁 Getting Started

### **1. Backend Setup**
1. Navigate to the backend directory:
   ```bash
   cd Velos/backend
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the application:
   ```bash
   uvicorn app.main:app --reload
   ```

### **2. Simulator Setup**
1. Navigate to the simulator directory:
   ```bash
   cd Velos/simulator
   ```
2. (Optional) Update the `EMAIL` and `PASSWORD` in `simulator.py`.
3. Run the simulation:
   ```bash
   python simulator.py
   ```

### **3. Frontend Setup**
- Serve the `Velos/frontend` directory using a local server (e.g., Live Server in VS Code) or open `index.html` in your browser.

## 📡 API Endpoints

- `GET /`: Health check and status.
- `POST /auth/login`: User authentication.
- `GET /vehicles`: Retrieve registered vehicles.
- `POST /telemetry`: Securely ingest telemetry data.

## 📝 License

This project is for demonstration and telemetry research purposes.
