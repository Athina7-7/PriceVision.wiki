# PRICEVISION USER MANUAL
 
## 1. General Information
 
### Project Name
PriceVision
 
### Description
PriceVision is a web application developed to manage construction projects, generate resource and financial predictions, and calculate Earned Value Management (EVM) indicators.
 
The system follows a separated architecture using:
 
- **Frontend:** Angular 17
- **Backend:** .NET 10
- **Database:** SQLite
- **Machine Learning:** ML.NET
The platform allows users to:
 
- Register construction projects
- Predict materials and labor requirements
- Generate financial forecasts
- Calculate EVM indicators
- View project history and recent records
---
 
## 2. Development Team
 
| Member | Role |
|---|---|
| Athina Cappelletti | Scrum Master |
| Gabriel Atehortua Spoor | Developer |
| Anyela Jiménez Suárez | UX Designer |
| Jeronimo Restrepo Giraldo | Tester |
| Paulina Velazquez | Frontend Developer |
 
---
 
## 3. System Requirements
 
To run the application correctly, the following tools are required:
 
### Backend
- .NET SDK 10
### Frontend
- Node.js
- npm
- Angular CLI
---
 
## 4. Running the Application
 
### 4.1 Running the Backend
 
Open a terminal inside:
 
```
backend/PriceVision.Api
```
 
Run:
 
```bash
dotnet restore
```
 
Then:
 
```bash
dotnet run --launch-profile http
```
 
Expected URL:
 
```
http://localhost:5054
```
 
Health test:
 
```
http://localhost:5054/api/health
```
 
Expected result:
 
```json
{
  "status": "ok"
}
```
 
---
 
### 4.2 Running the Frontend
 
Open another terminal:
 
```
frontend/pricevision-ui
```
 
Install dependencies:
 
```bash
npm install
```
 
Run Angular:
 
```bash
npm start
```
 
or:
 
```bash
npx ng serve
```
 
Expected URL:
 
```
http://localhost:4200
```
 
---
 
## 5. Main Functionalities
 
### 5.1 Project Registration
 
The system allows users to register construction projects using:
 
- Project name
- Area in square meters
- Location
- Project type
- Estimated duration
- Base cost in COP
#### Validations
 
The application validates:
 
- Required fields
- Positive numeric values
- Logical project duration
- Cost consistency
#### Warnings
 
The backend may generate non-blocking warnings when unusual data is detected.
 
Examples:
 
- Extremely high cost
- Unrealistic duration
- Inconsistent area values
---
 
### 5.2 Resource Prediction
 
The application uses ML.NET models to estimate:
 
- Material quantity
- Labor hours
The prediction system:
 
- Uses synthetic datasets
- Allows partial or complete prediction
- Prevents duplicated predictions
- Stores historical prediction records
---
 
### 5.3 Financial Forecast
 
The system generates financial estimations using:
 
- Historical data
- Resource predictions
- Project characteristics
- Location trends
The results include:
 
- Estimated total cost
- Minimum and maximum range
- Confidence percentage
- Confidence classification
---
 
### 5.4 Earned Value Management (EVM)
 
The platform calculates:
 
- PV (Planned Value)
- EV (Earned Value)
- AC (Actual Cost)
- CPI (Cost Performance Index)
- SPI (Schedule Performance Index)
The EVM module:
 
- Requires existing predictions
- Prevents duplicate calculations
- Stores project history
---
 
### 5.5 History and Recent Records
 
The system displays:
 
- Recent projects
- Resource predictions
- Financial predictions
- EVM history
Each record includes:
 
- Project name
- Area
- Type
- Duration
- Base cost
- Location
---
 
## 6. Database Structure
 
The application uses SQLite persistence.
 
Main tables:
 
### Projects
Stores registered projects.
 
### Predictions
Stores material and labor predictions.
 
### FinancialPredictions
Stores financial forecast records.
 
### EVM_Records
Stores EVM calculations.
 
---
 
## 7. API Endpoints
 
### Health
 
```
GET /api/health
```
 
### Projects
 
```
GET  /api/projects
POST /api/projects
```
 
### Predictions
 
```
POST /api/projects/{projectId}/predict
GET  /api/predictions
```
 
### Financial Forecast
 
```
POST /api/projects/{projectId}/financial-predict
```
 
### EVM
 
```
POST /api/evm/calculate
```
 
---
 
## 8. Automated Tests
 
The project includes 22 integration tests.
 
The tests validate:
 
- Successful requests (Happy Path)
- Invalid data
- Error handling
- HTTP status codes
- API consistency
Run tests:
 
```bash
dotnet test backend/PriceVision.slnx
```
 
Expected result:
 
```
22 passed
0 failed
```
 
---
 
## 9. Public Cloud Deployment (Vercel + Render)
 
The application can be deployed on a public cloud by separating responsibilities:
 
- **Frontend (Angular):** Vercel (static hosting)
- **Backend (.NET API):** Render (web service)
### Deployment Criteria
 
| Criterion | Response |
|---|---|
| Is the application correctly deployed on a public cloud? | Yes, using Vercel for the frontend and Render for the backend, both publicly accessible. |
| In case of automatic deployment: Is the process maintainable and scalable? | Yes, if Vercel and Render are connected to the repository and deploy on each push/merge to the main branch. Frontend and backend scale independently, deployments are reproducible from code and configuration, and PR previews (Vercel) and controlled backend deploys are supported. |
| In case of manual deployment: Is the process secure and resilient to errors? | Yes, if minimal practices are followed: Manual Deploy in Render only from verified commits, environment variables managed on the platform (not in the repo), post-deploy verification with `GET /api/health`, and rollback using the platform's deployment history. |
| Is the application accessible from the internet? | Yes: the frontend is published on a `*.vercel.app` domain (or custom domain) and the backend on a public domain (e.g. `*.onrender.com`). |
| Is the deployment process documentation complete and clear? | Yes. This section includes steps to build and publish both frontend and backend, along with recommendations for connecting them in the cloud (CORS / public endpoint). |
 
---
 
### 9.1 Frontend Deployment (Vercel)
 
Build the Angular application for production:
 
```bash
ng build --configuration production
```
 
Connect the repository to Vercel and set the following configuration:
 
| Setting | Value |
|---|---|
| Framework Preset | Angular |
| Build Command | `ng build --configuration production` |
| Output Directory | `dist/pricevision-ui/browser` |
 
Vercel will automatically deploy on every push to the main branch and generate preview URLs for pull requests.
 
---
 
### 9.2 Backend Deployment (Render)
 
Connect the repository to Render and create a new **Web Service** with the following settings:
 
| Setting | Value |
|---|---|
| Build Command | `dotnet publish backend/PriceVision.Api -c Release -o ./publish` |
| Start Command | `dotnet publish/PriceVision.Api.dll` |
| Environment | .NET |
 
Set environment variables directly in the Render dashboard — **never store them in the repository**.
 
After deployment, verify the service is running:
 
```
GET https://<your-service>.onrender.com/api/health
```
 
Expected response:
 
```json
{
  "status": "ok"
}
```
 
---
 
### 9.3 Connecting Frontend to Backend (CORS)
 
Update the Angular environment configuration to point to the public backend URL:
 
```typescript
apiUrl: 'https://<your-service>.onrender.com'
```
 
On the backend, configure CORS to allow requests from the Vercel domain:
 
```csharp
builder.Services.AddCors(options => {
    options.AddPolicy("AllowVercel", policy => {
        policy.WithOrigins("https://<your-app>.vercel.app")
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});
```
 
---
 
### 9.4 Rollback and Recovery
 
Both platforms provide deployment history for quick rollback:
 
- **Vercel:** Access the Deployments tab and click **Redeploy** on any previous build.
- **Render:** Use the **Manual Deploy** option selecting a previous commit from the dashboard.
---
 
## 10. Visual Evidence
 
The manual includes screenshots demonstrating:
 
- Backend execution
- Frontend execution
- Project registration
- Prediction modules
- Financial forecast
- EVM calculations
- Automated test execution
These visual elements help users understand the workflow of the application.
 
---
 
## 11. Conclusions
 
PriceVision provides an integrated environment for construction project management using predictive technologies and financial analysis.
 
The system combines:
 
- Modern web technologies
- Machine learning
- Historical analysis
- REST APIs
- Automated testing
This allows users to manage projects more efficiently and obtain predictive insights for decision-making.
 