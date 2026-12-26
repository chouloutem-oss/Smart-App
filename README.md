# Pediatric Health Passport

Pediatric Health Passport is a read-only SMART on FHIR R4 demonstration for viewing a child's immunizations and allergies. It uses synthetic records from the SMART Health IT sandbox.

## Launch instructions

**Public application start URL** — [https://chouloutem-oss.github.io/Smart-App/](https://chouloutem-oss.github.io/Smart-App/). Start here for both parent workflows. The app opens Parent Login. The callback at `index.html` receives the SMART response after authorization.

**Supported environment** — SMART Health IT Launcher sandbox, FHIR R4, Patient Standalone mode. Use a current browser with JavaScript and session storage enabled. The application sets the public client settings in [Requirement 3](#requirement-3-smart-workflow-and-settings). No sandbox account, client secret, or manual launcher configuration is needed for these demos.

### Fictional demonstration values

| Parent scenario | Parent Login selection | Prefilled demo password |
| --- | --- | --- |
| First-time | Aarav HTMA-Demo | `PassportDemo!` |
| Returning | Bret Abdul Hayes | `PassportDemo!` |

| Child | Birth date | Fictional value to enter | FHIR patient ID | Immunizations | Allergies |
| --- | --- | --- | --- | ---: | ---: |
| Sherron Kutch | March 1, 2011 | `03/01/2011` and `000000001` in **Add a Child** | `9184e31a-a2b3-4b8d-9032-d5377cabaa08` | 35 | 5 |
| Ossie Rodriguez | December 7, 2014 | `0002` after SMART authorization | `523ce6ff-60bd-4d69-a8b4-9770f0e8e9f7` | 33 | 8 |
| Moises Rohan | March 16, 2019 | `0003` after SMART authorization | `7a1d7980-05d3-48ab-a3eb-48ac40a5db6d` | 24 | 5 |

The counts are a sandbox snapshot from December 26, 2026. Leading zeroes are significant. Use these fictional values only.

### First-time parent

1. Open the public start URL. Select **Aarav HTMA-Demo**, leave the prefilled demo password, and click **Log In**. Click **Simulate approval** at the simulated MFA step.
2. Click **Add a Child**. Enter **Sherron Kutch**, **03/01/2011**, and **000000001**. The field masks the first five digits. To test a failed match, try **000000002** before entering the correct value.
3. Click **Search**. Confirm the name, birth date, and masked identifier ending in `0001`. **Edit** returns to the form with the masked entry intact. Click **Confirm link and continue to SMART** to proceed.
4. On the SMART sandbox consent screen, click **Approve**. The app returns to its callback, checks the authorized patient, and displays Sherron's name and birth date plus the **Immunization History** and **Allergies** sections. The earlier nine-digit match means there is no second code prompt in this path. Click **Sign out** to reset the demo.

### Returning parent

1. Open the public start URL in a signed-out session. Select **Bret Abdul Hayes**, leave the prefilled demo password, and click **Log In**. Click **Simulate approval**.
2. Choose **Ossie Rodriguez** or **Moises Rohan**. The confirmation shows the child's name and birth date. **Edit** returns to the dashboard. Click **Confirm and continue to SMART**.
3. Click **Approve** at the SMART sandbox. Back in the app, enter **0002** for Ossie or **0003** for Moises in **Last four digits of SSN**, then click **View record**. An incorrect value such as `0001` keeps the immunization and allergy lists closed. The demographics may already be visible because the Patient read has completed.
4. Verify the child and lists against the table above. Click **Choose another child** to return to Bret's dashboard and start a fresh SMART authorization for the other child. Click **Sign out** when done.

To test denial, click **Deny** on the sandbox consent screen. The sandbox can stop at its own HTTP 401 response. If it redirects with an OAuth error, the app displays an error and opens no record. Reopen the starting URL to restart.

To run the branch locally, check out `pediatric-viewer`, run `python -m http.server 8000 --bind 127.0.0.1` from the repository root, and open [http://127.0.0.1:8000/](http://127.0.0.1:8000/). The callback resolves to `http://127.0.0.1:8000/index.html`.

## Requirement 1: Working app and clear purpose

The app gives a caregiver a single view of the selected child's documented vaccines and allergies. First-time and returning-parent scenarios demonstrate how the same patient-scoped authorization flow supports both journeys. The steps and expected results above make the demo reproducible from its public starting URL.

## Requirement 2: FHIR data retrieval and use

After SMART authorization, the app reads the authorized Patient with `client.patient.read()`. Once the relevant demo confirmation is complete, it uses the authorized patient ID in two FHIR R4 searches through `client.request()`.

| FHIR interaction | Data used in the app |
| --- | --- |
| `GET Patient/{id}` | Patient name and birth date to identify whose record is open |
| `GET Immunization?patient={id}&_count=100` | Vaccine code or text, occurrence date or text, and status |
| `GET AllergyIntolerance?patient={id}&_count=100` | Allergen or substance, documented reaction details, clinical status, and verification status when present |

The app checks that the Patient response matches the authorized ID. It also checks that search results are search-set bundles and that each entry has the expected resource type and a relative `Patient/{id}` reference matching the authorized patient. Searches show the first page and warn when the response indicates additional results. The parent workflows do not write FHIR resources.

## Requirement 3: SMART workflow and settings

| Setting | Implemented value |
| --- | --- |
| Launch type | Patient Standalone. The simulator launch-type value is `3`. The parent flow supplies the selected synthetic patient ID and sets the simulator's skip-login flag. The external SMART consent screen still handles approval or denial. |
| SMART launch issuer (`iss`) and authorization audience (`aud`) | `https://launch.smarthealthit.org/v/r4/sim/{launch-options}/fhir`. The path segment is URL-safe Base64 of the JSON simulator options and varies by patient. It is public configuration. The OAuth authorization and token endpoints are under the same simulator instance. |
| SMART discovery | The client loads `{iss}/.well-known/smart-configuration` and reads `authorization_endpoint`, `token_endpoint`, and the advertised PKCE support. In the tested sandbox, those endpoints end in `/auth/authorize` and `/auth/token`, respectively. |
| Public client | `my_web_app`, using `fhirclient@3.0.1` in the browser. The sandbox accepts this public client without a client secret. |
| Public redirect URI | `https://chouloutem-oss.github.io/Smart-App/index.html`. The nested launch page passes `../index.html`, which the library resolves against the current origin and path. The optional general launch at `launch.html?mode=general` passes `index.html`; that route uses the sandbox's own patient selection and is separate from the two parent demos. |
| OAuth flow | Authorization Code with PKCE `S256` observed in the sandbox. The browser sends `response_type=code`, an OAuth `state`, a PKCE challenge, the client ID, redirect URI, audience, and requested scope string. |

The following are the individual requested scopes and the granted scopes observed in successful parent demo launches. The granted column comes from the sandbox token response's `scope` field.

| Requested scope | Granted scope observed | Purpose |
| --- | --- | --- |
| `launch/patient` | `launch/patient` | Request patient launch context |
| `openid` | `openid` | Request OpenID Connect identity |
| `fhirUser` | `fhirUser` | Request the SMART user identity claim alongside `openid`; the app does not use it to verify a parent |
| `patient/Patient.read` | `patient/Patient.read` | Read the selected patient's demographics |
| `patient/AllergyIntolerance.read` | `patient/AllergyIntolerance.read` | Search the patient's allergy and intolerance records |
| `patient/Immunization.read` | `patient/Immunization.read` | Search the patient's immunization records |

1. The application simulates parent login, MFA, and child selection or matching in the browser. These steps prepare the selected synthetic patient ID. They do not issue tokens or establish a verified caregiver relationship.
2. On confirmation, [`launch/launch.html`](launch/launch.html) calls `FHIR.oauth2.authorize()` with the generated issuer and public settings. The library discovers the sandbox endpoints, saves launch state for the callback, and sends the browser to the authorization endpoint.
3. On approval, the sandbox redirects to [`index.html`](index.html) with an authorization code and state. The callback calls `FHIR.oauth2.ready()`, which uses the saved launch state and posts the code to the discovered token endpoint with `grant_type=authorization_code`, the matching redirect URI, client ID, and PKCE verifier.
4. This authorization-code exchange is how the browser obtains the access token. The library takes the sandbox's Bearer token and presents it in the `Authorization` header of FHIR requests. The app requests neither offline access nor a separate token exchange. The observed approvals returned no refresh token.
5. The token response supplies the patient context. The app reads it as `client.patient.id` and checks it against the expected patient saved at launch. The returning-parent four-digit check gates the display and retrieval of clinical lists after SMART authorization. It does not change the authorized patient or the granted scopes.

See the [HL7 SMART App Launch specification](https://hl7.org/fhir/smart-app-launch/app-launch.html) for the standard discovery, authorization-code, and access-token steps.

## Requirement 4: Accurate and understandable information

The app identifies the selected child and displays the sandbox's documented values. It renders dates in words using the recorded calendar components and does not apply a timezone conversion. Missing fields are shown as **Not recorded** where applicable. A failed search is shown as an error. An empty allergy search means no documentation was returned. It does not establish that the child has no known allergies. An explicitly documented no-known-allergies entry is displayed as returned. The immunization list is a record history and does not determine vaccination coverage or recommendations.

In the December 26 sandbox check, all three sample patients returned immunization codes, dates, and statuses, plus allergy codes and clinical statuses. None of the 18 returned allergy resources in the sample contained reaction details.

## Requirement 5: Responsible development

- **Synthetic data only.** The sandbox patients are synthetic. The parent personas, password, MFA action, child links, and identifier values are fictional demo inputs. The app performs local demo checks without sending entered identifiers or the demo password to the sandbox. These checks do not verify identity or guardianship. There is no persistent child linkage or production proxy-access workflow.
- **Public configuration and real tokens.** The client ID, issuer pattern, scopes, and callback are public. The static app has no client secret or genuine password to distribute. The SMART library handles the actual code and token exchange over HTTPS with the sandbox, manages the token in browser `sessionStorage`, and uses it for authorized FHIR requests. The application does not print or publish token values. Browser scripts on the same origin can access session storage, so this is not a secure vault or a production token architecture. Sign-out clears the app's browser session state. It does not revoke a token at the sandbox or end a server session.
- **Scope and limitations.** The application reads patient-scoped records and validates patient context before displaying them. It does not issue clinical advice or write records. Availability and content depend on the sandbox. The optional general patient login and patient browser are separate sandbox tools and may include adults.
- **Development assistance.** Codex assisted with implementation, documentation, and browser testing. The running app makes no AI inference calls and does not send clinical data to an AI model.

## Requirement 6: Not applicable

Marked not applicable for this submission outline. The official wording and applicability of Requirement 6 could not be independently verified.

## Credential verification and open items

- The official [HL7 Break the Code program page](https://info.hl7.org/break-the-code) links to the [Fall 2026 Credential Requirements](https://confluence.hl7.org/spaces/HBC2C/pages/513541787/Week+12-13+Fall+2026+Credential+Requirements). The rubric page returned a human-verification screen during this review. The six headings above follow the supplied submission outline. Full rubric compliance and any additional submission artifacts or conditions remain unverified.
- On December 26, 2026, the live GitHub Pages start page and nested launch page matched the reviewed `pediatric-viewer` files. Chrome tests at the public URL completed both parent flows and confirmed all three patient IDs, the grants in Requirement 3, and the record counts above. The checks also covered invalid fictional identifiers, masked entry, Edit, SMART approval, SMART denial, child switching, and sign-out. Denial stayed on the sandbox's HTTP 401 page in the public test.
- Before submission, confirm the full rubric and Requirement 6 applicability from the official page. Report the exact public start URL above so reviewers can start at Parent Login.
