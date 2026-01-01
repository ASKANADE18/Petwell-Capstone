# PetWell (HealthGraph) User Guide

Welcome to **PetWell**, the companion app for HealthGraph that lets you keep every pet’s medical records, lab reports, and trends in one place. This guide walks you through each task from signing in to interpreting charts so that anyone—no technical background required—can confidently use the system.

---

## 1. What You Can Do
- Store each pet’s profile with photo, breed, weight, sex, and birth date.
- Upload PDF lab reports (up to 10 MB) that are automatically summarized by AI.
- View interactive trend charts for every lab test and read the detailed values.
- Revisit previous uploads from the **Files** tab or export data to CSV from the web dashboard.
- Keep notes and warnings that the AI extracts directly inside each visit.

---

## 2. Before You Begin
1. **Account access** – Use the email and password provided by your clinic, or create one yourself with the **Register** option.
2. **Devices** – The project ships with:
   - A responsive **web dashboard** (open the link your administrator shares, often `frontend/index.html` if you run it locally).
   - A React Native **mobile app** (via Expo Go or a compiled build).
3. **Files you can upload** – Only PDF lab reports smaller than 10 MB. If your lab sends images, ask them to export the results as PDF first.
4. **Network** – Make sure the phone or browser is on the same network as the running backend (default `http://<server-ip>:8000`).

---

## 3. Signing Up and Logging In
### Mobile App
1. Launch the app – the welcome splash automatically redirects to **Login**.
2. Tap **New user? Register** if you do not have an account yet, then provide name, email, and a password (minimum 6 characters).
3. After registering, return to the login form, enter the same credentials, and tap **Login**.
4. The app remembers your session and renews tokens automatically; if you log out or uninstall, simply log back in.

### Web Dashboard
1. Open the provided HealthGraph link in a desktop or tablet browser.
2. Click **Sign In** and enter your account details. (If single sign-on is enabled by your organization, use that method instead.)

---

## 4. Getting Around the Mobile App
- **Bottom tabs**
  - `Home` – Personalized dashboard with pet cards and quick health summaries.
  - `All Files` – A searchable list of every converted JSON file per pet.
  - `Upload` – Direct access to the PDF upload screen without opening a pet card.
  - `Logout` – Ends your session (the next release will display a confirmation instead of the placeholder text).
- **Home dashboard** (`mobile/src/screens/dashboard.js`)
  - Tap any pet card to view its profile.
  - Swipe horizontally to reveal every pet.
  - The mini chart preview comes from recent lab data; tap **See details** for the full chart.
- **Header actions**
  - **Edit Profile** – update your personal info.
  - **+ New Pet** – add another pet without leaving the dashboard.

---

## 5. Managing Pet Profiles
### Add a Pet
1. On Home, tap **+** or **Add Pet**.
2. Fill in at least the *Pet’s Name*. Optional fields include date of birth, breed, sex, weight, and a profile photo.
3. Tap **Add**. The new pet instantly appears on the dashboard.

### View or Edit a Pet
1. Tap the pet card to open **Pet Profile** (`mobile/src/screens/PetProfile.js`).
2. Use **Edit** to update details, or the back arrow to return home.
3. Buttons under the profile allow you to:
   - **Upload Files** – send a lab report for this pet (pre-fills the pet ID).
   - **View Lab Results** – jump straight to the charts for this pet.

---

## 6. Uploading Lab Reports
### From the Pet Profile
1. Tap **Upload Files**.
2. Choose **Choose File** and pick the PDF lab report. (On Android, grant file access; on iOS use the Files picker.)
3. Wait for the upload indicator to finish. The backend validates that the document is a PDF and under 10 MB (`backend/main.py`).
4. When processing succeeds you’ll see “File uploaded successfully!” and jump to the results.

### From the Upload Tab
1. Switch to the bottom `Upload` tab.
2. Select the pet you want (if prompted) and follow the same file selection steps.

### Tips
- Name your files clearly (e.g., `Luna_WellnessPanel_Mar-2025.pdf`); that name becomes the JSON filename stored under `uploads/`.
- Stay on the screen until the spinner disappears. Leaving the app early can pause processing.
- If a file is rejected, check the limit, confirm it’s a PDF, and that the backend is reachable (same Wi-Fi as the server or VPN).

---

## 7. Reviewing Results
### Trend Chart (mobile `Graph` screen)
1. From a pet card tap **See Details** or **View Lab Results**.
2. You’ll see a multi-line Plotly chart where every lab test is tracked over time (`mobile/src/screens/graph.js`).
3. Pinch to zoom or rotate the phone for a wider view. Each line’s name appears in the legend; hide or show one by tapping it.

### Detailed Table (mobile `LabResultsScreen`)
1. After uploading, a structured table lists every visit and all measurements (test, value, unit, reference range).
2. Use it to read the exact value if points overlap in the chart.

### Files Tab
1. Tap `All Files` to view every JSON file saved for your pets.
2. Search by file name to find past uploads quickly. Sizes help you confirm whether a file is complete.

### Web Dashboard Visualizations
1. Use the **Select file** button to choose a PDF, then click **Visualize Data**.
2. When the chart appears:
   - Use **Select All / Select None** to quickly show or hide all traces.
   - Toggle individual tests via their checkboxes in the metric selector.
   - Hover over a point to see the visit date, measured value, and unit.
3. Scroll below the chart to review the interactive table (sortable, filterable, paginated).
4. Click **Export CSV** to download everything that’s currently displayed.

---

## 8. Interpreting the Charts and Notes
- **Visit Date** – Pulled directly out of the PDF. If a date is missing, the system labels it `unknown`.
- **Values and Units** – Displayed exactly as they appear in the report; some tests may be strings (e.g., “positive”).
- **Reference Range** – Helps you see whether a value falls outside the typical range.
- **Notes** – The AI looks for doctor comments or warnings and stores them with each visit. Review them before making any decision.
- **Multiple Pets** – Always verify the pet name shown at the top before interpreting a chart.

---

## 9. Troubleshooting & FAQ
| Issue | What to Try |
| --- | --- |
| **Login failed** | Double-check the email/password, ensure you have internet, and that your account is activated. |
| **Upload stuck or fails** | File might be larger than 10 MB, not a PDF, or the backend is offline. Retry when you have a stable connection. |
| **Chart is empty** | The AI could not extract data; open the visit table to confirm. If the PDF is mostly images, make sure the text is readable or request a digital copy from the lab. |
| **Pet list is blank** | Pull to refresh on the dashboard. If the problem persists, log out and log back in to refresh your tokens. |
| **Wrong IP/Server** | The mobile app uses the address defined in `mobile/src/api.js`. Update it or ask your admin for the correct backend address. |
| **Need API details** | Browse to `http://<server-ip>:8000/docs` for auto-generated FastAPI documentation. |

---

## 10. Need More Help?
- Contact your clinic or project administrator if you need your account reset or the backend restarted.
- If you are self-hosting, consult `README.md` for installation steps and `doc/docker-compose.yml` for container deployment.
- Developers can dive into the FastAPI docs or the Expo project for advanced customization; everyday users can stay inside this guide and the app.

Enjoy tracking your pet’s health with PetWell! 🐶🐾
