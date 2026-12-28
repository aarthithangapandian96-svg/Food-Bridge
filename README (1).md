# FoodBridge | Food Donation & Waste Management

**Arthi Thangapandian** · TCS iON Industry Project · [GitHub repository](https://github.com/aarthithangapandian96-svg/Food-Bridge) · [README on GitHub](https://github.com/aarthithangapandian96-svg/Food-Bridge/blob/main/README.md)

FoodBridge helps restaurants, hostels and households share surplus food with local organisations. A donor lists what is available, a receiver requests it, and a volunteer coordinates pickup and delivery. Everyone can follow the same request until the receiver confirms it arrived. No money changes hands.

[Watch the demo](demo/FoodBridge_Demo.mp4) · [Read the report](documentation/Final_Project_Report.pdf) · [Download the slides](presentation/FoodBridge.pptx) · [View test results](reports/Completion_Report.md)

![FoodBridge home page with sample donation figures](screenshots/Home.png)

## Follow one donation

In the [recorded walkthrough](demo/Walkthrough_Script.md), a kitchen offers **24 servings of garden pea pulao**. The example shows how FoodBridge prevents two receivers from reserving the same food and how a delivery becomes a confirmed donation.

| Role | What to try |
| --- | --- |
| Donor | Use **Add Food** to enter quantity, servings, location, expiry, storage instructions and allergens. Review the request under **Incoming Requests**. |
| Receiver | Find the listing in **Browse Food**, open its details and select **Request Food**. This reserves the listing while the donor decides. |
| Coordinator | After approval, choose **Available Pickups** and schedule collection before expiry. In **My Assignments**, mark the trip on the way, collected and delivered. Other verified coordinators can join before pickup. |
| Receiver | Open **Track Pickup** to confirm receipt, then leave optional feedback in **Request History**. |
| Administrator | Verify coordinators, review issues and export a CSV from **Analytics & Reports**. |

If the donor rejects a request, an unexpired listing becomes available again. Public listings hide the precise pickup address. The dashboard counts servings only after the receiver confirms delivery.

| Finding available food | Reviewing donation activity |
| --- | --- |
| ![Receiver browsing available food](screenshots/Browse_Food.png) | ![Administrator dashboard with sample data](screenshots/Admin_Dashboard.png) |

## Run locally

Install **Node.js 24** with npm. Git is optional if you download the source as a ZIP. SQLite runs inside Node.js, so there is no separate database server to configure.

**Windows shortcut** — Extract the project and double-click `Start_FoodBridge.cmd` in the folder containing `package.json`. Keep the terminal open and visit [localhost:3000](http://localhost:3000).

**Terminal setup** — If you already extracted the project, open that folder in a terminal and skip the first two commands.

```sh
git clone https://github.com/aarthithangapandian96-svg/Food-Bridge.git
cd Food-Bridge
npm ci
npm run db:init
npm run db:seed
npm start
```

Open [http://localhost:3000](http://localhost:3000) and select **Login**. Press Ctrl+C to stop the server. On later visits, run `npm start`. If PowerShell blocks `npm.ps1`, use `npm.cmd` in place of `npm`.

### Local demo accounts

All four accounts use the password `Bridge@2026`. These credentials are for local demonstration only. Log out between roles or use separate browser profiles. Refresh the page after another user changes a request.

| Role | Email |
| --- | --- |
| Donor | `donor@foodbridge.example` |
| Receiver | `receiver@foodbridge.example` |
| Coordinator | `coordinator@foodbridge.example` |
| Administrator | `admin@foodbridge.example` |

The initial dataset includes 36 listings, 20 requests and 12 confirmed deliveries. All figures and accounts are fictional. Times are shown in India Standard Time. If sample food expires, add a fresh listing with a future expiry. Repeating the seed command preserves existing records.

## Technology

| Layer | Tools |
| --- | --- |
| Interface | HTML5, CSS3, JavaScript, Bootstrap 5, Lucide and Chart.js |
| Server | Node.js 24, Express 5 and REST APIs |
| Data and access | SQLite, bcrypt password hashing, server-side sessions and role checks |
| Testing | Jest, Supertest, Playwright with Chromium, Postman and Newman |

See the [system design](documentation/Design_Document.pdf), [database schema](database/schema.sql) and [API reference](documentation/API_Documentation.md) for implementation details.

## Testing

The recorded Linux run passed **53 Jest tests** across the unit and integration suites. Newman ran 21 API requests with 36 passing assertions. The Chromium run covered all four roles, mobile layouts, image uploads, feedback and CSV downloads.

[Unit and integration results](reports/Jest_results.json) · [API results](reports/Newman_results.json) · [Browser checks](reports/Browser_results.txt) · [Test cases and defect log](reports/Test_Cases_and_Defect_Log.xlsx)

Run the automated tests from the project folder. The last two commands install Chromium and run the browser checks.

```sh
npm test
npx playwright-core install chromium
npm run test:ui
```

To test the API, import the [collection](postman/FoodBridge.postman_collection.json) and [environment](postman/FoodBridge.postman_environment.json) into Postman. Select **FoodBridge Local**, enable cookies and run the collection in order against a running local demo. A complete run adds one test donation.

## Project resources

- [User manual](documentation/User_Manual.pdf) and [screenshots](screenshots/)
- [Software requirements](documentation/Software_Requirements.pdf) and [data dictionary](documentation/Data_Dictionary.md)
- [Government initiatives in India](documentation/Government_Initiatives.pdf) and [proposed pilot](documentation/Pilot_and_Rollout.pdf)
- [Deployment, backup and recovery](documentation/Deployment_Guide.md)

This student project demonstrates donation tracking with sample data. The figures do not measure real-world waste reduction. FoodBridge records the expiry and handling information supplied by donors and cannot certify food safety. Keep local databases, private uploads and environment secrets out of version control.

AI tools assisted with development, testing, documentation and illustrative photography. The screenshots and captioned video show the local application running with fictional records.
