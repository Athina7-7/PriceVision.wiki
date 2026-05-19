## PriceVision — User Manual Summary

### Overview
PriceVision is a web application designed to manage construction projects using Machine Learning and financial analysis tools. The platform allows users to register projects, generate resource predictions, calculate financial forecasts, and analyze project performance through EVM indicators.

---

### Main Features

### 1. Project Registration
Users can register construction projects by entering:

- Project name
- Area in square meters
- Location
- Project type
- Estimated duration
- Base cost in COP

The system validates the information and stores it in a SQLite database.

---

### 2. Resource Prediction
The application uses ML.NET models to estimate:

- Required materials
- Labor hours

Predictions can be generated individually or together depending on project requirements.

---

### 3. Financial Forecast
The platform generates financial estimations based on:

- Historical project data
- Predicted resources
- Location trends

The system displays:

- Estimated total cost
- Minimum and maximum ranges
- Confidence percentage
- Confidence level

---

### 4. EVM Calculation
PriceVision calculates Earned Value Management indicators, including:

- PV (Planned Value)
- EV (Earned Value)
- AC (Actual Cost)
- CPI
- SPI

These indicators help evaluate project performance and schedule efficiency.

---

### 5. History and Recent Records
The application stores and displays:

- Registered projects
- Resource predictions
- Financial forecasts
- EVM records

Users can review historical and recent project activity.

---

### Technologies Used

## Backend
- .NET 10
- ML.NET
- SQLite

### Frontend
- Angular 17

---

### Application Workflow

1. Register a project  
2. Generate resource predictions  
3. Generate financial forecast  
4. Calculate EVM indicators  
5. Review history and recent records  

---

### Automated Testing
The project includes 22 automated integration tests that validate:

- API endpoints
- HTTP responses
- Error handling
- Main workflows

All tests pass successfully, ensuring system stability and reliability.

---

### Purpose of the Manual
This manual was created to help end users understand how to use the platform through clear explanations, examples, and visual guidance.