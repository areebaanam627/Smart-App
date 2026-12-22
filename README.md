# Tandem — Patient & Caregiver SMART on FHIR App

**Live App:** <https://areebaanam627.github.io/Tandem/>  

Tandem is a static, zero-build SMART on FHIR R4 web application hosted on GitHub Pages (`index.html`, `launch.html`, `health.html`, `tandem-favicon.png`, `.nojekyll`).

---

## 1. Purpose & Key Improvements Beyond the Starter App

- **Who it is for:** Patients and their caregivers or Substitute Decision-Makers (SDMs).
- **Problem it addresses:** Health information is scattered across visits, medications, lab reports, and discharge notes. Caregivers often lack a clear, privacy-respecting way to review a patient's visit without full account sharing. This application was inspired by children of immigrant parents, who want to provide support during medical visits, but are not always aware of the full clinical picture.
- **What users can do:**
  - **Patients** sign in to view a unified record (identity, safety banner, single-visit view, appointments, prescribed/dispensed/patient-reported medications, key vitals & lipids, grouped lab reports, health summary, visit notes) and manage caregiver permissions under **Manage Caregiver Access** (granting opt-in category access, editing, or revoking anytime per Ontario **PHIPA s. 18 & s. 19**).
  - **Caregivers** sign in with their name; if the patient granted access, Tandem loads only the permitted categories (**PHIPA s. 30(2)** data minimization). If not yet granted, Tandem directs them to ask the patient—or, if legally authorized under **PHIPA s. 23**, confirm Substitute Decision-Maker authority and **PHIPA s. 26** duty.
  - **Accessibility & Sharing:** WCAG 2.0 Level AA compliant (Light, Higher Contrast, Dark Mode, Dark High-Contrast, `90%–160%` text size stepper, read-aloud summary, print, keyboard skip links) persisted across all pages, plus encrypted **SMART Health Link (SHL)** / QR sharing. This allows low-tech literacy individuals to navigate easily through the application.

---

## 2. FHIR R4 Sandbox & Data Retrieval

- **Sandbox:** SMART Health IT R4 (`https://launch.smarthealthit.org/v/r4/sim/.../fhir`)
- **Core Clinical Resources:** `Patient`, `Encounter` (`_include=Encounter:service-provider&_include=Encounter:participant&_include=Encounter:location`), `Appointment`, `MedicationRequest` (`_include=MedicationRequest:medication`), `MedicationDispense`, `MedicationStatement`, `Medication`, `Observation` (targeted LOINC `8302-2`, `85354-9`/`55284-4`, `8480-6`, `8462-4`, `2085-9`, `13457-7` + `category=laboratory`), `DiagnosticReport`, `Condition`, `AllergyIntolerance`, `Immunization`, `DocumentReference`.
- **Supporting Architecture Resources:** `RelatedPerson`, `Consent`, `Practitioner`, `PractitionerRole`, `Organization`, `Location`, `Provenance`, `AuditEvent`, `CapabilityStatement` (`metadata?_format=json`), and `Bundle` / `Composition` (for IPS & Visit Brief).
- **How resources connect:** `loadAllData()` reads `Patient` and `CapabilityStatement` first. `loadClinicalData()` gates clinical searches by active caregiver `Consent` categories, resolves missing references in `resolveMissingReferences()`, and supports single-visit filtering (`selectEncounter()` querying `MedicationRequest?encounter=...`, `Observation?encounter=...`, `DiagnosticReport?encounter=...`, `DocumentReference?encounter=...` with date-window fallback).

---

## 3. SMART on FHIR Workflow & Settings

| Setting | Implementation in Tandem |
| --- | --- |
| **Launch type** | **Standalone launch** (also supports EHR launch when `?iss=` is supplied). Starts from `index.html` → `launch.html` (or directly `launch.html`). |
| **FHIR server base URL (`iss`)** | Defaults to SMART Health IT R4 (`https://launch.smarthealthit.org/v/r4/sim/.../fhir`) or uses `?iss=` query param. `fhirclient@3.0.1` discovers `.well-known/smart-configuration` / `metadata` automatically. |
| **Client ID** | `"my_web_app"` (public client ID identifying the app to the sandbox; not a secret or access token). |
| **Scopes** | `launch/patient openid fhirUser` + `.read` scopes for all clinical/supporting resources above, plus `patient/RelatedPerson.write` and `patient/Consent.write` for recording/revoking PHIPA caregiver `Consent` directives. |
| **Redirect URI** | `"index.html"` (relative to `launch.html`, resolving to `https://areebaanam627.github.io/Smart-App/index.html`; must match the authorization server's allowed redirect URI). |
| **Starting authorization** | `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })` in `launch.html` (`startAuthorize()`). |
| **Completing authorization** | `FHIR.oauth2.ready()` in `index.html` exchanges the authorization `code` for an access token, sets `client.patient.id`, and passes the authorized client to `loadAllData(client)`. |

---

## 4. Accurate Presentation & Missing / Unavailable Data

- **Defensive formatting:** `formatName()` handles missing `given` arrays and falls back to `text` or `"Not recorded"`. Missing observation values display `"Not recorded"`.
- **Unavailable vs. Empty:** `appState.searchStatus` tracks `safeSearch()` and observation query outcomes. If `AllergyIntolerance` (or `Appointment`, `Condition`, `Immunization`, `MedicationRequest`, `Observation`) fails or is unsupported by the server, Tandem explicitly displays **"Allergy record unavailable"** / **"Do not assume the patient has no allergies"** rather than `"No allergies recorded"`.

---

## 5. Responsible Development

- **Synthetic data:** Uses only synthetic patient records from the public SMART Health IT R4 sandbox.
- **Secret protection:** Static public client (`clientId: "my_web_app"`) with no client secrets, API keys, or tokens committed in the repository. Caregiver display preferences (`localStorage`) contain no PHI; OAuth tokens stay in `sessionStorage` and are cleared on sign-out.
- **Limitations:** Client-side `Consent` enforcement and demo caregiver grant matching are educational simulations; production Canadian deployments require server-side consent enforcement and verified caregiver identity (IdP).

---

## 6. Requirement 6 — Kill the Clipboard (IPS, SMART Health Link (SHL) & QR Code)

- **What it shares:** Assembles a FHIR R4 `Bundle` (`type: "document"`) with a `Composition` containing either the patient's **Full Health Summary (IPS)** or a **Selected Single Visit** brief (obeying active caregiver `Consent` filters so restricted categories are excluded from shared bundles too).
- **How it works:** `createHealthLink()` encrypts the JSON Bundle in the browser as a JWE (`jose@4.15.5`, `dir` + `A256GCM`), uploads the encrypted payload to `https://api.vaxx.link/api/shl`, and generates a `shlink:/` URL + scannable QR code (`qrcodejs@1.0.0`) that opens in <https://viewer.tcpdev.org/>.
- **Why it helps:** Eliminates manual intake clipboards by letting patients or caregivers share verified medications, allergies, conditions, and lab results in one scan.
- **Planned improvements:** Passcode-protected SHLs (`flag: "P"`), configurable SHL expiration, and server-native `$summary` support when connected EHRs implement it.
