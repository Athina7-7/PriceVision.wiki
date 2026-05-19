## 1. Project Viability

### Analysis

The analysis conducted demonstrates that the project is technically, operationally, and economically viable within the scope defined for the MVP of PriceVision in collaboration with SICO 360. From a technical perspective, the system can be developed using accessible technologies and academic resources such as Azure for Students, GitHub Student Developer Pack, SQL Server Developer Edition, and modern web development frameworks. In addition, the proposed architecture is modular and scalable, which facilitates future integration with the SICO 360 ecosystem and allows predictive functionalities, EVM metrics, and reporting modules to evolve progressively.

Operationally, the project is feasible because the development team has clearly defined roles and responsibilities through Scrum practices and the RACI matrix. Risk management strategies were also established to address technical, organizational, and legal challenges during development and deployment. The planned usability testing with Project Managers and CFOs supports the validation of the interface and the usefulness of the predictions, reducing the risk of low adoption.

From an economic perspective, the project shows favorable feasibility conditions. Although the estimated market development cost is COP $17,970,000, the actual cash outflow during the academic stage is only COP $490,000 due to the use of free academic licenses and student contribution as workforce. Likewise, the operating budget indicates that the platform could sustain its monthly fixed costs with approximately 9 active clients, considering a contribution margin of COP $210,000 per client. This demonstrates that the proposed SaaS business model has the potential to become financially sustainable if the pilot validation is successful.

Additionally, the identified risks have mitigation strategies aligned with their probability and impact. High-priority risks such as data leakage, prediction quality, and user adoption are addressed through security mechanisms, model validation processes, and usability testing, which strengthens the overall viability of the project.

---

### Conclusion

Based on the performed analysis, the PriceVision project is considered viable for development and future commercialization. The project presents technical feasibility through the use of scalable technologies and modular architecture, operational feasibility through defined agile processes and risk management practices, and economic feasibility through a sustainable cost structure and a realistic break-even point.

The cost-benefit analysis supports the continuation of the project because the initial investment required during the academic stage is low, while the potential value generated for construction and real estate companies is significant. By reducing uncertainty in cost estimation and improving project planning through predictive analytics, PriceVision can provide measurable benefits to stakeholders such as Project Managers, CFOs, and construction companies.

Finally, the project aligns with the needs identified in the construction sector, where budget overruns and planning inefficiencies are common problems. Therefore, the proposed solution has strong potential for adoption and future growth, especially if the MVP validation with SICO 360 confirms the usefulness, usability, and reliability of the platform.



## Manual de usuario 

<!--StartFragment--><html><head></head><body><h1>PRICEVISION USER MANUAL</h1>
<h2>1. General Information</h2>
<h3>Project Name</h3>
<p>PriceVision</p>
<h3>Description</h3>
<p>PriceVision is a web application developed to manage construction projects, generate resource and financial predictions, and calculate Earned Value Management (EVM) indicators.</p>
<p>The system follows a separated architecture using:</p>
<ul><li><p>Frontend: Angular 17</p></li><li><p>Backend: .NET 10</p></li><li><p>Database: SQLite</p></li>
<li><p>Machine Learning: ML.NET</p></li></ul><p>The platform allows users to:</p><ul><li><p>Register construction projects</p></li><li><p>Predict materials and labor requirements</p></li><li><p>Generate financial forecasts</p></li><li><p>Calculate EVM indicators</p></li><li><p>View project history and recent records</p></li></ul><hr><h1>2. Development Team</h1>
Member | Role
-- | --
Athina Cappelletti | Scrum Master
Gabriel Atehortua Spoor | Developer
Anyela Jiménez Suárez | UX Designer
Jeronimo Restrepo Giraldo | Tester
Paulina Velazquez | Frontend Developer

<hr><h1>3. System Requirements</h1><p>To run the application correctly, the following tools are required:</p><h2>Backend</h2><ul><li><p>.NET SDK 10</p></li></ul><h2>Frontend</h2><ul><li><p>Node.js</p></li><li><p>npm</p></li><li><p>Angular CLI</p></li></ul><hr><h1>4. Running the Application</h1><h2>4.1 Running the Backend</h2><p>Open a terminal inside:</p><pre><code>backend/PriceVision.Api
</code></pre><p>Run:</p><pre><code>dotnet restore
</code></pre><p>Then:</p><pre><code>dotnet run --launch-profile http
</code></pre><p>Expected URL:</p><pre><code>http://localhost:5054
</code></pre><p>Health test:</p><pre><code>http://localhost:5054/api/health
</code></pre><p>Expected result:</p><pre><code class="language-json">{
  "status": "ok"
}
</code></pre><hr><h2>4.2 Running the Frontend</h2><p>Open another terminal:</p><pre><code>frontend/pricevision-ui
</code></pre><p>Install dependencies:</p><pre><code>npm install
</code></pre><p>Run Angular:</p><pre><code>npm start
</code></pre><p>or:</p><pre><code>npx ng serve
</code></pre><p>Expected URL:</p><pre><code>http://localhost:4200
</code></pre><hr><h1>5. Main Functionalities</h1><h2>5.1 Project Registration</h2><p>The system allows users to register construction projects using:</p><ul><li><p>Project name</p></li><li><p>Area in square meters</p></li><li><p>Location</p></li><li><p>Project type</p></li><li><p>Estimated duration</p></li><li><p>Base cost in COP</p></li></ul><h3>Validations</h3><p>The application validates:</p><ul><li><p>Required fields</p></li><li><p>Positive numeric values</p></li><li><p>Logical project duration</p></li><li><p>Cost consistency</p></li></ul><h3>Warnings</h3><p>The backend may generate non-blocking warnings when unusual data is detected.</p><p>Examples:</p><ul><li><p>Extremely high cost</p></li><li><p>Unrealistic duration</p></li><li><p>Inconsistent area values</p></li></ul><hr><h2>5.2 Resource Prediction</h2><p>The application uses ML.NET models to estimate:</p><ul><li><p>Material quantity</p></li><li><p>Labor hours</p></li></ul><p>The prediction system:</p><ul><li><p>Uses synthetic datasets</p></li><li><p>Allows partial or complete prediction</p></li><li><p>Prevents duplicated predictions</p></li><li><p>Stores historical prediction records</p></li></ul><hr><h2>5.3 Financial Forecast</h2><p>The system generates financial estimations using:</p><ul><li><p>Historical data</p></li><li><p>Resource predictions</p></li><li><p>Project characteristics</p></li><li><p>Location trends</p></li></ul><p>The results include:</p><ul><li><p>Estimated total cost</p></li><li><p>Minimum and maximum range</p></li><li><p>Confidence percentage</p></li><li><p>Confidence classification</p></li></ul><hr><h2>5.4 Earned Value Management (EVM)</h2><p>The platform calculates:</p><ul><li><p>PV (Planned Value)</p></li><li><p>EV (Earned Value)</p></li><li><p>AC (Actual Cost)</p></li><li><p>CPI (Cost Performance Index)</p></li><li><p>SPI (Schedule Performance Index)</p></li></ul><p>The EVM module:</p><ul><li><p>Requires existing predictions</p></li><li><p>Prevents duplicate calculations</p></li><li><p>Stores project history</p></li></ul><hr><h2>5.5 History and Recent Records</h2><p>The system displays:</p><ul><li><p>Recent projects</p></li><li><p>Resource predictions</p></li><li><p>Financial predictions</p></li><li><p>EVM history</p></li></ul><p>Each record includes:</p><ul><li><p>Project name</p></li><li><p>Area</p></li><li><p>Type</p></li><li><p>Duration</p></li><li><p>Base cost</p></li><li><p>Location</p></li></ul><hr><h1>6. Database Structure</h1><p>The application uses SQLite persistence.</p><p>Main tables:</p><h2>Projects</h2><p>Stores registered projects.</p><h2>Predictions</h2><p>Stores material and labor predictions.</p><h2>FinancialPredictions</h2><p>Stores financial forecast records.</p><h2>EVM_Records</h2><p>Stores EVM calculations.</p><hr><h1>7. API Endpoints</h1><h2>Health</h2><pre><code>GET /api/health
</code></pre><h2>Projects</h2><pre><code>GET /api/projects
POST /api/projects
</code></pre><h2>Predictions</h2><pre><code>POST /api/projects/{projectId}/predict
GET /api/predictions
</code></pre><h2>Financial Forecast</h2><pre><code>POST /api/projects/{projectId}/financial-predict
</code></pre><h2>EVM</h2><pre><code>POST /api/evm/calculate
</code></pre><hr><h1>8. Automated Tests</h1><p>The project includes 22 integration tests.</p><p>The tests validate:</p><ul><li><p>Successful requests (Happy Path)</p></li><li><p>Invalid data</p></li><li><p>Error handling</p></li><li><p>HTTP status codes</p></li><li><p>API consistency</p></li></ul><p>Run tests:</p><pre><code>dotnet test backend/PriceVision.slnx
</code></pre><p>Expected result:</p><pre><code>22 passed
0 failed
</code></pre><hr><h1>9. Visual Evidence</h1><p>The manual includes screenshots demonstrating:</p><ul><li><p>Backend execution</p></li><li><p>Frontend execution</p></li><li><p>Project registration</p></li><li><p>Prediction modules</p></li><li><p>Financial forecast</p></li><li><p>EVM calculations</p></li><li><p>Automated test execution</p></li></ul><p>These visual elements help users understand the workflow of the application.</p><hr><h1>10. Conclusions</h1><p>PriceVision provides an integrated environment for construction project management using predictive technologies and financial analysis.</p><p>The system combines:</p><ul><li><p>Modern web technologies</p></li><li><p>Machine learning</p></li><li><p>Historical analysis</p></li><li><p>REST APIs</p></li><li><p>Automated testing</p></li></ul><p>This allows users to manage projects more efficiently and obtain predictive insights for decision-making.</p>
</body>
</html>