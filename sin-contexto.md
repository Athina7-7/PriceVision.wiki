# Project Overview

<h2>Description of the problem and its software solution</h2>

<p>
In real estate projects, one of the biggest challenges is accurately estimating the
<strong>resources</strong> required and the <strong>prices</strong> that can be expected.
Teams often rely on manual calculations or incomplete information, increasing the
risk of budget deviations and poor planning.
</p>

<p>
<strong>PriceVision</strong> was created to address this challenge. It is a predictive
software module that supports decision-making in real estate project management.
Although it operates independently from the CRM, it complements it by providing
reliable projections that reduce uncertainty and improve planning.
</p>

<p>
The solution focuses on two key aspects: <strong>resources</strong> and
<strong>prices</strong>. Users provide project information such as area, location,
project type, duration, and base costs through simple forms. With this data,
PriceVision generates predictions presented through dashboards and reports,
including visual charts that make the information easy to understand and share.
</p>

---

<h2>People and roles in the project</h2>

<table>
<thead>
<tr>
<th>Name</th>
<th>Email</th>
<th>Role</th>
</tr>
</thead>
<tbody>
<tr>
<td>Athina Cappelletti</td>
<td>aacappellg@eafit.edu.co</td>
<td>Backend Developer</td>
</tr>
<tr>
<td>Gabriel Atehortua Spoor</td>
<td>gatehortus@eafit.edu.co</td>
<td>Frontend Developer</td>
</tr>
<tr>
<td>Anyela Jiménez Suárez</td>
<td>acjimenezs@eafit.edu.co</td>
<td>Requirements Analyst</td>
</tr>
<tr>
<td>Jerónimo Restrepo Giraldo</td>
<td>jrestrepg1@eafit.edu.co</td>
<td>Software Architect</td>
</tr>
<tr>
<td>Paulina Velázquez</td>
<td>pvelasquel@eafit.edu.co</td>
<td>Project Manager</td>
</tr>
</tbody>
</table>

---

<h2>Target audience and context</h2>

<h3>Target audience</h3>

<table>
<thead>
<tr>
<th>Role</th>
<th>Description</th>
<th>Interaction with the system</th>
</tr>
</thead>
<tbody>
<tr>
<td>Real Estate Project Managers</td>
<td>Responsible for planning and supervising construction projects.</td>
<td>Use the system to estimate resources and prices, validate budgets, and support strategic decisions.</td>
</tr>
<tr>
<td>Financial Analysts</td>
<td>Evaluate the economic viability of real estate projects.</td>
<td>Consult predictive cost and price projections to build financial scenarios and reports.</td>
</tr>
</tbody>
</table>

<h3>Software systems interacting with PriceVision</h3>

<table>
<thead>
<tr>
<th>System</th>
<th>Description</th>
<th>Interaction</th>
</tr>
</thead>
<tbody>
<tr>
<td>SICO 360 CRM</td>
<td>CRM specialized in construction and real estate projects.</td>
<td>Future integration to provide historical project data for predictive models.</td>
</tr>
<tr>
<td>Databases</td>
<td>Repositories of historical costs, prices, and project records.</td>
<td>Provide structured data to train and execute predictive models.</td>
</tr>
<tr>
<td>Visualization Tools</td>
<td>Dashboards and reporting systems.</td>
<td>Display predictive results in charts and tables for decision-makers.</td>
</tr>
</tbody>
</table>

---

<h2>System Context Diagram</h2>

<img
src="https://github.com/user-attachments/assets/fb8ef3ba-c1fe-4a78-a934-362d7ea18588"
alt="System Context Diagram"
width="500"
/>

---

<h2>Interaction Process Description</h2>

<h3>1. Real Estate Project Managers</h3>
<p><strong>Initial Action:</strong> Enter project data (area, location, type, duration, base costs).</p>
<p><strong>System Interaction:</strong> PriceVision processes the data using predictive models.</p>
<p><strong>Result:</strong> Dashboards showing estimates of materials, workforce, and costs.</p>

<h3>2. Financial Analysts</h3>
<p><strong>Initial Action:</strong> Consult cost parameters and historical data.</p>
<p><strong>System Interaction:</strong> Predictive models combined with Earned Value Management (EVM).</p>
<p><strong>Result:</strong> Financial reports with projections and deviation analysis.</p>

---

<h2>Glossary of Terms</h2>

<table>
<thead>
<tr>
<th>Term</th>
<th>Definition</th>
</tr>
</thead>
<tbody>
<tr>
<td>CRM</td>
<td>Software used to manage customer and project relationships.</td>
</tr>
<tr>
<td>SICO 360</td>
<td>CRM platform for the construction and real estate sector.</td>
</tr>
<tr>
<td>PriceVision</td>
<td>Predictive module for estimating resources and prices in real estate projects.</td>
</tr>
<tr>
<td>EVM</td>
<td>Project management methodology integrating scope, time, and cost.</td>
</tr>
<tr>
<td>MVP</td>
<td>Minimum Viable Product with essential features.</td>
</tr>
<tr>
<td>.NET</td>
<td>Microsoft framework for backend development.</td>
</tr>
<tr>
<td>C#</td>
<td>Object-oriented programming language used with .NET.</td>
</tr>
<tr>
<td>Angular 17</td>
<td>Frontend framework for dynamic web interfaces.</td>
</tr>
</tbody>
</table>

---

<h1>Determination of Generalities</h1>

<h2>Functional Requirements</h2>

<h3>1. Technique Used</h3>
<p>
A virtual meeting was held with the development leader of <strong>SICO Software 360</strong>,
followed by WhatsApp communication to validate technologies and expectations.
</p>

<h3>2. Participants</h3>

<table>
<thead>
<tr>
<th>Organization</th>
<th>Participants</th>
</tr>
</thead>
<tbody>
<tr>
<td>SICO Software 360</td>
<td>Juan David Hoyos (Development Leader)</td>
</tr>
<tr>
<td>Universidad EAFIT</td>
<td>Development Team</td>
</tr>
</tbody>
</table>

<h3>3. Date of Execution</h3>
<ul>
<li><strong>Initial meeting:</strong> January 30, 2026</li>
<li><strong>Follow-up communication:</strong> Subsequent days via WhatsApp</li>
</ul>

<h3>4. Evidence</h3>

<p><strong>Meeting minutes:</strong></p>
<img
src="https://github.com/user-attachments/assets/d84577da-b006-431d-92e6-0fec093e74d9"
alt="Meeting evidence"
width="400"
/>

<p><strong>WhatsApp conversations:</strong></p>
<p>Evidence of technology validation (.NET, C#, Angular 17).</p>

<h3>5. Main Functional Requirements Identified</h3>
<ul>
<li>Independent predictive module for real estate projects</li>
<li>Resource estimation model</li>
<li>Price and cost prediction model</li>
<li>Integration of Earned Value Management (EVM)</li>
<li>Project data entry through forms</li>
<li>Dashboards and reports with charts</li>
<li>.NET and C# backend, Angular 17 frontend</li>
</ul>

---

<h2>Competitive Analysis</h2>

<table>
<thead>
<tr>
<th>Application</th>
<th>Company</th>
<th>Cost</th>
<th>Differentiator</th>
</tr>
</thead>
<tbody>
<tr>
<td>HouseCanary</td>
<td>HouseCanary Inc.</td>
<td>$190–$1,990/year</td>
<td>Focuses on property valuation, not project-level resource prediction.</td>
</tr>
<tr>
<td>Autodesk Build</td>
<td>Autodesk Inc.</td>
<td>~$1,680/year</td>
<td>Project monitoring, not predictive analytics.</td>
</tr>
<tr>
<td>Smartsheet</td>
<td>Smartsheet Inc.</td>
<td>$9–$19/user/month</td>
<td>No AI-based predictive models.</td>
</tr>
</tbody>
</table>

---

<h1>Architectural Design</h1>

<h2>Scope of the MVP</h2>

<p>
The MVP of PriceVision focuses on providing reliable predictions for resources and
prices during the planning phase of real estate projects. Users will enter basic
project data, and the system will generate estimates using historical information.
</p>

<p>
Results will be displayed through dashboards and reports. The MVP will operate as
an independent module, with CRM integration and advanced simulations planned for
future iterations.
</p>
