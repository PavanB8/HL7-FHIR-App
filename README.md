# My Health Summary

A patient-facing SMART on FHIR app that shows a patient their own health summary in plain language, helps them ask their care team to correct anything that looks wrong, and lets them share the summary securely with a link or QR code. It runs as static files on GitHub Pages against the SMART Health IT R4 sandbox, which holds **synthetic patients only**.

- **App:** https://pavanb8.github.io/HL7-FHIR-App/
- **Repository:** https://github.com/pavanb8/HL7-FHIR-App

> **Line references:** where a section points to code, it gives the file and line numbers (for example `index.html:190`). The line numbers match the submitted versions of `index.html` and `launch.html`.

---

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://pavanb8.github.io/HL7-FHIR-App/` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No launcher setup is needed: `launch.html` already contains the sandbox settings (`launch.html:41-50`). |
| Launch mode | **Patient standalone launch** (sandbox launch type `3`, `launch.html:42`) |
| Settings to enter | None. All configuration is public and already in `launch.html` (see Requirement 3). |

**Steps**

1. Open the first URL above. Select "Sign in" on the landing page. The page shows **Starting sign-in…** and sends the browser to the SMART Health IT sandbox.
2. On the sandbox **patient login** screen, choose a patient (or keep the one shown) and select **Login**. The sandbox accepts any password for its demo users.
3. On **Authorize App Launch**, review the permissions and select **Approve**.
4. The browser returns to `index.html`. **Success:** the page titled **My Health Summary** appears with a **Patient** card (name, sex, date of birth, age), followed by cards for **Health conditions**, **Allergies**, **Medications**, **Vaccines (immunizations)** and **Test results and measurements**, then **Something not right?**, **Share my summary securely** and **About this summary**.
5. **Try this to confirm the app works:** scroll to **Share my summary securely** and select **Create secure link**. After a few seconds a link and a QR code appear. Scan the QR code with a phone to open the shared summary.
6. **Try the main feature:** in **Something not right?**, open any section that contains items in it like Medications, tick any item, choose a reason under **What is wrong?**, then select **Create my request**. A **Request to correct my health record** card appears that you can copy or print.
7. **See the missing-data messages:** select **Sign out**, start again from step 1 and choose a different patient (try A. Muster). Some patients have no records in some sections, and those sections show messages like “No allergy records were found. This does not mean you have no allergies.”

If sign-in shows an error, close the tab and start again from step 1. The home page (`https://pavanb8.github.io/HL7-FHIR-App/`) offers **Sign in** and **Check that the app is working** (`health.html`, a hosting check).

---

## Requirement 1: Working app and clear purpose

**Who it is for:** patients who want to see a readable summary of their own record, check it for mistakes, and share it with a provider.

**Problem it addresses:** patients often cannot see what their record contains, and as such, do not have visibility into when something is wrong in their record. They end up having to re-tell or rewrite their history at each new provider, and discrepancies in health records can affect the quality of care provided.

**What the user can do**

- See their conditions, allergies, medications, vaccines, and test results in plain language.
- Tell clearly the difference between a section with records, a section with no records, and a section that could not be loaded.
- **Report a problem with their record** and create a correction request that they can copy or print and share with their care team (the main added feature).
- Create a secure link and QR code to share the summary (see Requirement 6).

**What was added or improved beyond the starter app**

| Starter app | This app |
| --- | --- |
| Plain lists of names, with “None recorded” for any empty list (`index.html` in the starter) | Cards with plain-language headings, readable details (status, dates, dose, results), and three distinct data states (found / none found / could not load) |
| A failed request was silently turned into an empty list | A failed request is recorded with a separate `loadFailed` flag. The patient sees a section-specific loading error rather than a message suggesting that no records exist (`index.html:252-258`, `280-288`, `718-768`). |
| Raw timestamps and codes, such as `2017-08-14T02:43:19+00:00` and `{score}` | Readable dates, numbers rounded to 2 decimals, and cleaned-up units (`index.html:1005-1057`) |
| No way to act on an error in the record | **Something not right?** feature: select items, give a reason, create a correction request to copy or print |
| Developer wording (SMART, IPS, sandbox) | Plain-language wording, an “About this summary” card, and a short explanation at the top |
| Basic styling | Skip link, landmarks, visible focus, large click targets, labelled form fields, announced errors, and a print layout for the request. The design targets WCAG 2.2 AA. |

**Main feature, “Something not right?”: where it is in the code**

| Part | Location |
| --- | --- |
| Card and button markup | `index.html:121-130` |
| Collapsed section lists with a checkbox per record (built from the summary already loaded) | `buildReportLists()`, `index.html:331-490` |
| Reason dropdown (`index.html:419-425`) and optional note (`index.html:440-447`), shown only after an item is ticked | `toggleReportFields()`, `index.html:493-503` |
| “Something is missing from this section” option | `index.html:450-486` |
| Selected counts and screen reader announcements | `updateReportSelection()`, `index.html:506-527` |
| Validation (nothing selected, no reason, no missing-text) | `validateReportRequest()`, `index.html:530-581` |
| Request text | `buildRequestText()`, `index.html:584-650` |
| Copy, and print | `index.html:653-682`; print-only styles at `index.html:66-76` |

The feature only **reads** data the app already loaded. It makes no network requests, stores nothing, and does not send the request anywhere. The patient copies or prints it and gives it to their care team.

*AI tools (Codex and Claude) were used to help plan and write the code, starting from the starter app.*

---

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/` (FHIR R4, synthetic data). Built in `launch.html:48-50`.

**How the app requests data.** After sign-in, the SMART library returns a `client` that already holds the access token and the patient chosen at sign-in. The app takes that patient's id (`client.patient.id`, `index.html:251`) and asks for the patient and five resource types (`loadSummary()`, `index.html:250-278`).

| Resource | Example request (all `GET`) | Requested at | What the app does with the response |
| --- | --- | --- | --- |
| Patient | `Patient/{id}` (via `client.patient.read()`) | `index.html:260` | Shows name, sex, date of birth and age in the **Patient** card (`index.html:294-317`). Name handling does not assume `name[0].given` exists (`formatName()`, `index.html:979-987`). |
| Condition | `Condition?patient={id}&_count=20` | `index.html:261`, `search()` at `280-289` | **Health conditions** list: name from `code`, and `clinicalStatus` and `onsetDateTime` / `recordedDate` as detail (`index.html:322`, `779-786`) |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=20` | `index.html:262` | **Allergies** list: name from `code`, plus `criticality` or the first `reaction` (`index.html:323`, `787-795`) |
| MedicationRequest | `MedicationRequest?patient={id}&_count=20` | `index.html:263` | **Medications** list: name from `medicationCodeableConcept` or `medicationReference.display`, plus `status`, `authoredOn` (shown as “Prescribed on”) and the first `dosageInstruction.text` (`index.html:324`, `939-944`, `796-803`) |
| Immunization | `Immunization?patient={id}&_count=20` | `index.html:264` | **Vaccines** list: name from `vaccineCode`, plus `occurrenceDateTime` (`index.html:325`, `804-807`) |
| Observation | `Observation?patient={id}&_count=20` | `index.html:265` | **Test results and measurements**: name from `code`, value from `valueQuantity`, `valueString` or `component`, and `effectiveDateTime` (`index.html:326`, `946-977`, `808-814`) |

**How the resources relate.** Every clinical resource points back to its patient (`Condition.subject`, `AllergyIntolerance.patient`, and so on), so the `?patient={id}` search returns only the signed-in patient's records. The id comes from the SMART patient context, not from a hardcoded value. The same Patient and the five lists are also packaged into an International Patient Summary for sharing (`ipsBundle()`, `index.html:877-911`; see Requirement 6).

**How the responses are processed.** `search()` unwraps `Bundle.entry[].resource` into a plain array (`index.html:283`). All six requests run in parallel with `Promise.all` (`index.html:259-266`). The results are stored in one `summary` object (`index.html:267-275`) that the display, the report feature, and the share feature all read from.

---

## Requirement 3: SMART workflow and settings

**Library:** [`fhirclient.js` 3.0.1](https://docs.smarthealthit.org/client-js/), loaded from jsDelivr (`index.html:7`, `launch.html:6`). It handles discovery, the authorization redirect, the token exchange and the authorized requests.

| Component | Setting in this app | Where in the code |
| --- | --- | --- |
| **Launch type** | **Standalone patient launch**, started when the user opens `launch.html`. The sandbox launch type is `3` (patient standalone) in the `launchOptions` list. The patient is chosen at the sandbox login screen, so launch context comes from `launch/patient` (see Scopes). | `launch.html:41-46` |
| **FHIR server base URL (`iss`)** | `https://launch.smarthealthit.org/v/r4/sim/{launchOptions encoded in base64url}/fhir`. `authorize()` uses this `iss` to discover the server's SMART configuration through its .well-known/smart-configuration endpoint, which provides the authorization and token endpoints and supported capabilities.. | `launch.html:48-50`, `62` |
| **Client ID** | `my_web_app`. It identifies this application to the authorization server. It is **public, not a secret**. The app is a public client with **no client secret**. An access token is different again: a temporary credential issued after sign-in. | `launch.html:56` |
| **Scopes** | See the scope table below. | `launch.html:58` |
| **Redirect URI** | `index.html`, which the library turns into `https://pavanb8.github.io/HL7-FHIR-App/index.html`. After sign-in and approval, the authorization server sends the browser here with the authorization code. A production server requires this URL to match the registered redirect exactly, so that codes are only delivered to the registered app. The sandbox does not require pre-registration. | `launch.html:61` |
| **Starting authorization** | `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })` | `launch.html:54-62` |
| **Completing authorization** | `FHIR.oauth2.ready()` | `index.html:190-195` |

**Scopes**

| Scope | What it allows and why it is needed |
| --- | --- |
| `launch/patient` | Asks the sandbox to have the user pick a patient during sign-in and to return that patient as launch context. Without it the app would not know which patient to read. |
| `openid` and `fhirUser` | Identity scopes: they return an ID token and the signed-in user's identity. |
| `patient/Patient.read` | Read the signed-in patient's Patient resource (name, sex, birth date). |
| `patient/Condition.read` | Read the patient's conditions. |
| `patient/AllergyIntolerance.read` | Read the patient's allergies. |
| `patient/MedicationRequest.read` | Read the patient's medications. |
| `patient/Immunization.read` | Read the patient's vaccines. |
| `patient/Observation.read` | Read the patient's test results and measurements. |

All data scopes are `patient/` scopes (limited to the one patient in context) and `.read` only, so the app cannot create or change anything. **Granted scopes may differ from requested ones:** the server can grant fewer. If a request is refused or fails, that section shows “We couldn't load this section” (`index.html:285-288`). If the Patient read fails, the page shows an error and asks the user to sign in again (`index.html:193-195`, `1075-1083`).

**Step by step**

1. The user opens `launch.html`. It builds `sandboxIss` and calls `FHIR.oauth2.authorize()` (`launch.html:54`).
2. The library reads the server's SMART configuration from `iss`, creates a random `state` value (and a PKCE code verifier and challenge when the server supports PKCE, which is the library's default), saves them in `sessionStorage`, and **redirects the browser** to the authorization endpoint.
3. The user signs in as a patient and approves the requested scopes at the sandbox.
4. The sandbox redirects the browser to `index.html?code=…&state=…`.
5. `index.html` calls `FHIR.oauth2.ready()` (`index.html:190`). The library validates the returned `state` and exchanges the **authorization code** at the token endpoint for an **access token**. When PKCE is supported by the server, the library also sends the corresponding PKCE code verifier. The authorization response provides the patient context used by the app.
6. `ready()` resolves with a `client`. The app reads `client.patient.id` and calls `client.patient.read()` and `client.request(...)` (`index.html:250-289`). Each request carries `Authorization: Bearer {access token}`. 
7. The responses fill the page (`showSummary()`, `index.html:291-328`).

---

## Requirement 4: Accurate and understandable information

**How information is presented.** The summary uses plain-language headings and labels, short detail lines under each name (status, dates, dose, results), and an “About this summary” card (`index.html:163-177`) explaining what the summary shows and what it does not. Dates are shown as “August 14, 2017” with no timezone shift (`formatDate()`, `index.html:1005-1023`). Test result numbers show at most 2 decimals (`index.html:1026-1039`), and unit codes like `{1.73_m2}` and `{score}` are cleaned up (`index.html:1042-1057`). Only the display is changed; the shared summary keeps the original values.

**What users see when data is missing or unavailable**

Each of the five sections is in exactly one of three states (`fillList()`, `index.html:718-768`):

| State | What the patient sees | Code |
| --- | --- | --- |
| **Records found** | The list of records, each with its name and details. | `index.html:748-762` |
| **Loaded, no records** | A short message that says nothing was found without claiming the patient has nothing. For example: “No allergy records were found. This does not mean you have no allergies.” Each section has its own wording (conditions, medications, vaccines, and test results follow the same pattern). | `index.html:735-747` |
| **Could not load** | “We couldn't load this section, so we can't tell what is in your record. Please sign in again. Do not assume there is nothing here.” plus a **Try again** button. | `index.html:721-734` |

- A failed request is recorded in a `loadFailed` flag for the affected section (`index.html:252-258`, `280-288`). Although the failed request returns an empty array internally, the separate flag allows the app to distinguish a loading failure from a successful request that returned no records. The patient therefore sees an appropriate error message rather than an incorrect "no records found" message (`index.html:718-768`).
- If any section failed to load, a warning appears above the share button explaining that the affected sections will appear without records in the shared summary. The generated document uses an empty-section reason of "No information available", so it does not preserve the distinction between a failed request and a successfully loaded section with no records (`index.html:153`, `318-321`, `918-925`).
- The **Something not right?** lists show the same three states (`index.html:356-367`). For sections that loaded successfully, including sections with no records, patients can select **Something is missing from this section** (`index.html:331-367`). Sections that could not load display an error instead and do not offer this checkbox.
- A record with no name shows “Name not recorded” (`index.html:389`, `752`, `943`, `948`). A test result with no value shows “Result: not recorded” (`index.html:394`, `809`). Optional details such as dates, status, and dose are **left out** when the record does not have them, instead of showing a guess. Missing patient details (such as date of birth) are likewise left out of the **Patient** card (`index.html:308`).
- If the whole summary cannot load, the page shows “We couldn't load your summary. Please sign in again.” with the technical detail underneath (`index.html:1075-1083`). Sign-in errors are shown the same way on the sign-in page (`launch.html:63-71`).

**Limitations shown to the user** (`About this summary`, `index.html:167-174`)

- Only up to 20 records of each type are loaded, and a note appears when a section reaches 20 (`index.html:763-767`).
- Visit notes, procedures and explanations of test results are not included.
- The summary is a snapshot from sign-in and does not update until the patient signs in again.
- The app only displays the record. It cannot change it or send requests for the patient.
- The summary is not medical advice.

**Other limitations to be aware of**

- The `Observation` request has no sort order (`index.html:281`), so the 20 test results shown are whatever the server returns first, not necessarily the most recent. Labs and vital signs appear together in one list.
- There are no reference ranges, and results are not labelled normal, high, or low.
- Status values (for example, “active”) are shown as the server records them, and allergies show either criticality or the first reaction, not both (`index.html:788-794`).

---

## Requirement 5: Responsible development

**Synthetic data.** The app connects only to the SMART Health IT sandbox (`launch.html:48`), whose patients are synthetic. The footer on every page says: “This app uses test patients from a test server. It does not contain real patient records.” (`index.html:184`). The app must not be used with real patient data.

**What the app can access.** The app is **read-only**. It requests only `patient/…read` scopes (`launch.html:58`), and the only FHIR calls are `GET`s (`index.html:260-265`, `281`). The only `POST` requests go to the public sharing server for the secure link (`index.html:833`, `840`).

**Secret protection**

- The repository contains **no passwords, tokens or client secrets**. The client ID `my_web_app` is public, and the app is a public client with no secret (`launch.html:55-56`).
- The access token and sign-in state are kept by `fhirclient.js` in the browser tab's `sessionStorage`. They are never written to the repository, to the page, or to the correction request. **Sign out** clears `sessionStorage` (`index.html:197-201`).
- Error messages show only the error text, never a token (`index.html:208`, `1080`).
- The secure link's decryption key is generated in the browser (`index.html:826-827`) and sits after the `#` in the link, which browsers do not send to servers (`index.html:855-856`). The link should be treated like a password. Anyone who has it can open the summary.
- The recording does not show token values or the browser's stored data.

**Limitations**

- Read-only: no creating, updating or deleting records, and corrections are not sent to anyone. The correction request is a draft the patient must pass on.
- Sandbox and synthetic data only.
- Up to 20 records per section (see Requirement 4).
- The secure link uses the public demonstration server `api.vaxx.link`. The app does not configure a passcode or an expiration time for generated links. Anyone with the link can access the shared summary (see Requirement 6).
- If a section fails to load, it appears empty in the shared summary, although the app warns the patient first (`index.html:153`, `318-321`).

---

## Requirement 6: “Kill the Clipboard” feature

**Applicable.** The app is for patients, and **Share my summary securely** creates a simplified IPS-style FHIR document, wraps it in a SMART Health Link, and displays it as a QR code and a copyable link.

**What it shares.** The signed-in patient's Patient resource plus the conditions, allergies, medications, vaccines and results the app loaded, packaged as one FHIR `Bundle` of type `document` with a `Composition` (LOINC `60591-5`, “Patient summary Document”) and five sections: Problems, Allergies and intolerances, Medications, Immunizations, and Results (`ipsBundle()`, `index.html:877-911`). The sandbox does not implement `Patient/$summary`, so the app builds the document itself in the browser (`index.html:248-249`). It is a simplified IPS-style document and has not been validated against the full IPS profiles.

**How it works**

1. The patient selects **Create secure link** (`index.html:154`, `203-212`).
2. The app builds the IPS and **encrypts it in the browser** with a random 256-bit key (`alg: dir`, `enc: A256GCM`) using the `jose` library (`index.html:824-830`).
3. It asks the public SHL demo server (`api.vaxx.link`) to create a link, then uploads only the **encrypted** file (`index.html:833-848`).
4. It builds the SMART Health Link payload `{ url, key, label }` and encodes it as `shlink:/…` (`index.html:850-855`). It appends it to the viewer address `https://viewer.tcpdev.org/shlink.html#…` (`index.html:856`).
5. The link is shown in a text box with a **Copy link** button (`index.html:858-860`, `221-246`), and a **QR code** is drawn with `qrcodejs` (`drawQr()`, `index.html:865-875`).

**What the recipient can open.** Scanning the QR code or opening the link loads the SHL viewer. The viewer retrieves the encrypted file from the server, decrypts it with the key in the link, and shows the summary. The decryption key is in the part of the link after `#`, which is not sent to a server.

**How it reduces repeated data entry.** Instead of rewriting their health information on each new clinic's intake form, a patient can share one QR code or link that allows the recipient to open and view their encrypted health summary. The recipient can review the structured information without requiring the patient to manually rewrite it. However, the application does not automatically transfer or import the information into the provider's EHR.

**What works now and what is planned**

| Works now | Planned improvements (not built) |
| --- | --- |
| Create, copy, and scan a secure link with a QR code; encrypted file; warning when sections failed to load; plain-language explanation of sharing in the **About this summary** card | A passcode and an expiry for the link; validating the document against the full IPS profiles; marking failed sections as “could not load” in the shared document instead of empty; adding a feature of medications notifications; adding a feature for visualization of test results |

---

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts patient standalone sign-in with `FHIR.oauth2.authorize()`. |
| `index.html` | Redirect target and the whole app: summary, “Something not right?” feature, and secure link. |
| `health.html` | Static hosting check (“Check that the app is working”). |
| `.nojekyll` | Serves files as they are on GitHub Pages. |
| `README.md` | This file. |

## Publishing your own copy

1. Fork this repository, keeping `.nojekyll`.
2. In **Settings → Pages**, choose **Deploy from a branch**, **main**, **/(root)**, and save.
3. After a minute or two, open `https://<owner>.github.io/<repo>/launch.html`.

References: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
