PowerPath — Outage-Smart Production Planning for SMEs
A frontend-only interactive prototype for PowerPath, a production-planning concept for small factories in Bangladesh that experience load-shedding. The product concept combines an hour-by-hour feeder outage-risk view, a production planner that avoids high-risk hours, and generator decision support for critical machine loads.
“We can’t stop load-shedding, but we can stop it from wasting your materials, diesel and deadlines.”

Project overview
PowerPath is intended for small and medium factories in Savar, Gazipur, Narayanganj and BSCIC industrial estates, especially plastics, food processing, knitting, printing and garment subcontractors that run batch jobs and have generator capacity.

The prototype demonstrates:
- A factory operations dashboard with production and outage-risk indicators.
- A 06:00–22:00 feeder timeline with sample outages at 10:00–12:00 and 17:00–18:00.
- Amber elevated-risk hours immediately before both outage windows; these hours remain part of the 13 sample power-available hours.
- Timeline labels positioned at the actual segment boundaries, not evenly spaced across unequal time periods.
- A clearly labelled Next expected outage: 10:00–12:00 morning cut card.
- A production queue with job ID, product, machine, power draw, scheduled window, deadline, status and action.
- Visible At risk badges for sample jobs that overlap the outage windows: cotton cutting (09:00–11:00), the critical dye batch (10:00–13:00), and plastic moulding (17:00–20:00).
- A responsive job table that turns into stacked job cards on small screens.
- An Optimize schedule interaction that moves the cotton cutting job to 12:00–14:00 and the three-hour plastic-moulding batch to 06:00–09:00, while keeping the critical dye batch flagged for manager review.
- A Reset schedule action.
- An Add Production Job form that inserts a new job into the demo queue.
- Job detail dialogs.
- Generator decision support with editable generator capacity, fuel-consumption and diesel-price assumptions.
- A visible বাংলা language option. It currently displays a notice that the Bangla-first interface is planned; the full translation is not implemented in this prototype.
- Reports covering production hours protected, diesel avoided, material waste avoided, pilot targets, market context, the proposed subscription model and SDG 9.4 alignment.
- Factory settings for the sample feeder and generator profile.
Important timeline arithmetic
The example shift is 06:00–22:00, which is 16 hours. The two sample outage windows total 3 hours (10:00–12:00 and 17:00–18:00), leaving 13 hours of sample power availability. Amber periods (09:00–10:00 and 16:00–17:00) indicate elevated risk before an outage; they are not counted as outages.
Tech stack
- HTML5
- CSS3, including responsive layouts
- Vanilla JavaScript for client-side interactions and in-memory demo state
- No framework, package installation, backend, database or external library is required
Run locally
1. Download and extract this project.
2. Open index.html in a modern web browser.
3. Use the left navigation and dashboard buttons to explore the prototype.
Prototype walkthrough
1. Start on Overview. The initial demo queue shows three jobs with At risk status badges.
2. The next expected outage card identifies the 10:00–12:00 morning cut, matching the first red outage block on the timeline.
3. Click Optimize schedule. The sample cotton cutting job moves to 12:00–14:00 and the three-hour plastic-moulding batch moves from 17:00–20:00 to 06:00–09:00.
4. The 32 kW dye batch remains at risk because dyeing is a process-sensitive, non-interruptible batch; the prototype leaves it for a manager to review against generator capacity.
5. Click Reset schedule to restore the original demo plan.
6. Use Add new job to enter a product, machine, power draw, duration, deadline and preferred start time. The job is inserted into the queue and checked against the sample outage windows.
7. Click View details on a job to inspect its requirements and status.
8. Open Power forecast and select an hour to see the sample risk explanation.
9. Open Generator advisor from Overview to compare the estimated cost of running a critical load during the sample 2-hour outage. The calculation uses editable assumptions in Settings.
10. Open Reports & impact for the business model, market segments and SDG 9.4 measures.
All buttons and forms are frontend demonstrations. Changes are held in the current browser session and are not saved to a real factory database.
Deploy to Vercel
This is a static HTML/CSS/JavaScript website and does not need a build step.
First deployment
1. Extract the ZIP file on your computer.
2. Create a GitHub repository, for example powerpath-outage-smart-production.
3. Upload index.html, README.md and vercel.json directly into the repository root. Confirm that index.html is at the top level, not inside an extra nested folder.
4. Open Vercel and choose Add New → Project.
5. Connect GitHub if prompted, then import the repository.
6. Use Other as the Framework Preset, leave Build Command and Install Command empty, and use . as the Output Directory if Vercel asks for these settings.
7. Click Deploy and open the generated public URL.
Update an existing Vercel deployment
If the current PowerPath Vercel project is already connected to the GitHub repository:
1. Open the GitHub repository connected to the existing Vercel project.
2. Open index.html, choose the pencil (Edit) option, and replace its entire contents with the updated index.html from this package. Alternatively, use Add file → Upload files to upload the replacement index.html and choose to overwrite the existing file when prompted.
3. Also replace README.md with this version. Keep vercel.json unless you intentionally want to change Vercel's configuration.
4. Commit the changes to the repository's configured production branch (usually main).
5. Vercel should automatically create a new deployment from that commit. Open the Vercel project → Deployments and wait until the newest production deployment shows Ready.
6. Refresh the existing *.vercel.app URL. If an old version remains visible, hard-refresh the page or open it in a private/incognito window.
Automatic redeployment depends on the Vercel project being connected to that GitHub repository and on the commit being pushed to the project's configured Production Branch. A push to a different branch normally creates a Preview deployment instead of updating the production URL.
Data, assumptions and limitations
- This is a frontend-only prototype with simulated feeder risk, outage times, factory jobs and operating assumptions. It does not connect to live PGCB data, utility notices, feeder sensors, phone loggers, SMS, billing or a production database.
- The planned product data sources described by the project team are PGCB hourly generation, demand and load-shedding records, zone-level shortage reports, and local outage logs recorded by phone-based loggers. These integrations are not implemented here.
- The sample risk timeline is illustrative, not an actual Savar–Gazipur feeder schedule. The schedule optimizer uses simple browser-side rules and sample job records; it is not a live forecasting or production-control service.
- Generator cost is calculated as fuel consumption (litres/hour) × duration × diesel price. The default fuel rate (3.2 L/hour), diesel price (৳110/L) and generator capacity (60 kW) are editable demonstration assumptions, not factory measurements or supplier quotes.
- The market figures shown on Reports (20–25% for Savar–Ashulia in November 2026, 5 of 11 working hours at Gopalganj BSCIC, and 50–60% knitwear capacity in April 2026) are reproduced from the project pitch material supplied by the team. They are not independently verified in this prototype and should be validated through source documents and interviews with factory managers.
- The 2–3 factory figure is a proposed first-pilot target, not a count of active customers. Forecast accuracy and monthly savings are marked “to measure” because a pilot baseline is required.
Business model and target customers
The proposed revenue model is a monthly subscription per factory or production line, with discounts for industry associations purchasing for their members. Potential partnerships include generator and fuel suppliers. Initial validation is planned through factory visits, industry associations and generator/fuel suppliers in Savar, Gazipur, Narayanganj and BSCIC estates.

Potential operating costs identified by the project team include hosting and development, SMS alerts, phone loggers and field sales. The concept is intended to scale from one industrial cluster to the next as feeder-level data coverage grows.
AI / API / library disclosures
This section is included for development transparency and the project submission requirements. It does not describe a product feature.
- AI-assisted development tools used: OpenAI ChatGPT assisted with prototype planning, HTML/CSS/JavaScript authoring, interface copy and this README.
- AI features in the product: None. There is no AI assistant, AI-generated content, model inference or AI API call in this prototype.
- External APIs and data feeds: None. No PGCB or utility data is fetched at runtime.
- Third-party libraries: None. The prototype uses native HTML, CSS and JavaScript.
SDG alignment
The concept aligns with UN SDG 9, Target 9.4, by aiming to improve resource-use efficiency and cleaner industrial processes. Intended pilot measures are production hours protected, diesel litres avoided, material waste avoided, and (where data permits) CO₂ emissions per unit of value added in relation to SDG indicator 9.4.1. A first pilot with 2–3 factories in one industrial cluster is proposed to establish baselines.
