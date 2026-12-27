# Pediatric Health Passport

Pediatric Health Passport is a read-only SMART on FHIR R4 demonstration for viewing a child's immunizations and allergies. It uses synthetic records from the SMART Health IT sandbox.

[Launch Pediatric Health Passport](https://chouloutem-oss.github.io/Smart-App/) · [View the source on `pediatric-viewer`](https://github.com/chouloutem-oss/Smart-App/tree/pediatric-viewer)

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

1. Open the public application link. Under **Parent Login**, locate the **Parent** dropdown labeled **Please Select** and select **Aarav HTMA-Demo — First-time parent**. Leave the automatically populated demonstration password and click **Log In**.
2. The **Simulated multifactor authentication (MFA)** screen will appear. Click **Simulate approval** to complete this step and access the parent dashboard.
3. Click **Add a Child** and enter the following fictional identifiers:
   - **Full name:** Sherron Kutch
   - **Date of Birth (MM/DD/YYYY):** 03/01/2011
   - **Social Security Number (Fictional Demo Only):** 000000001

   The application masks the first five digits of the fictional SSN.
4. Click **Search**. The **Confirm child identity** page will display the child's full name, date of birth, and masked fictional SSN. Review this information to ensure the correct child has been identified. If any information needs to be corrected, click **Edit** in the upper-right corner. Otherwise, click **Confirm link and continue to SMART**.
5. When the SMART sandbox authorization screen appears, click **Approve**. The application will retrieve and display the child's identification information, immunization history, and allergies. No additional SSN confirmation is required for the first-time parent because the full fictional identifier was entered earlier.
6. Review the displayed information for Sherron Kutch. The sandbox verification returned 35 immunization records and 5 allergy records.
7. Scroll to the top of the page and click **Sign out**, located above the child's identification section. This clears the application's local session and returns you to Parent Login, resetting the demonstration for the next workflow.

### Returning parent

1. From the **Parent Login** screen, locate the **Parent** dropdown labeled **Please Select** and select **Bret Abdul Hayes — Returning parent**. Leave the automatically populated demonstration password and click **Log In**.
2. The **Simulated multifactor authentication (MFA)** screen will appear. Click **Simulate approval** to complete this step and access the parent dashboard.
3. The returning parent's dashboard contains two previously linked fictional children:
   - **Ossie Rodriguez** — December 7, 2014
   - **Moises Rohan** — March 16, 2019

   Select either child to continue.
4. The **Confirm child identity** page will display the selected child's full name and date of birth. Review these details to ensure you selected the intended child. If you selected the wrong child, click **Edit** in the upper-right corner to return to the dashboard and make another selection. Otherwise, click **Confirm and continue to SMART**.
5. When the SMART sandbox authorization screen appears, click **Approve**.
6. After authorization, the application will display the child's identification information and request additional confirmation. In the **Last four digits of SSN** field, enter the corresponding fictional identifier:
   - **Ossie Rodriguez:** 0002
   - **Moises Rohan:** 0003

   Click **View record**.
7. Review the selected child's immunization history and allergies. The following record counts were verified in the sandbox on December 26, 2026:
   - **Ossie Rodriguez:** 33 immunization records and 8 allergy records.
   - **Moises Rohan:** 24 immunization records and 5 allergy records.
8. To demonstrate access to another previously linked child, click **Choose another child**, located below the child's identification information. This returns you to Bret's dashboard. Select the other child and repeat the confirmation, SMART authorization, and four-digit confirmation steps. This step is optional if you only wish to review one child.
9. When finished, scroll to the top of the page and click **Sign out**, located above the child's identification section. This clears the application's local session and returns you to Parent Login, resetting the demonstration.

### Optional checks

- **First-time parent.** Try `000000002` in **Add a Child** to see a failed match before retrying with the correct fictional identifier.
- **Returning parent.** After SMART approval, enter an incorrect value such as `0001` in **Last four digits of SSN** and click **View record**. The immunization and allergy lists stay closed. The demographics may already be visible because the Patient read has completed.

To test denial, click **Deny** on the sandbox consent screen. The sandbox can stop at its own HTTP 401 response. If it redirects with an OAuth error, the app displays an error and opens no record. Reopen the starting URL to restart.

To run the branch locally, check out `pediatric-viewer`, run `python -m http.server 8000 --bind 127.0.0.1` from the repository root, and open [http://127.0.0.1:8000/](http://127.0.0.1:8000/). The callback resolves to `http://127.0.0.1:8000/index.html`.

## Application Workflow — Sequence Diagram

Peach marks the simulated parent steps, blue marks SMART authorization, and ivory marks FHIR R4 retrieval and display.

```mermaid
sequenceDiagram
    actor Parent
    participant Launch as launch/launch.html
    participant Auth as SMART Authorization Server
    participant App as index.html
    participant FHIR as FHIR R4 Sandbox

    rect rgb(252, 228, 214)
        Parent->>Launch: Select demo parent and log in with fictional credentials
        Parent->>Launch: Complete simulated MFA
        alt First-time parent
            Parent->>Launch: Enter fictional name, birth date, and nine-digit identifier
            Launch->>Launch: Match local demo values associated with a FHIR patient ID
        else Returning parent
            Parent->>Launch: Select a child from the simulated linked-child dashboard
        end
        Launch-->>Parent: Show the selected child for review
        Parent->>Launch: Confirm selected child's identity for the demo
    end

    rect rgb(168, 197, 229)
        Launch->>FHIR: Discover SMART settings at issuer's well-known endpoint
        FHIR-->>Launch: Return authorization and token endpoints
        Launch->>Auth: Authorize with client ID, scopes, redirect URI, state, and S256 challenge
        Auth-->>Parent: Present Approve or Deny screen
        Parent->>Auth: Approve or deny sandbox access
    end

    alt Authorization approved
        rect rgb(168, 197, 229)
            Auth-->>App: Redirect browser to index.html with code and state
            App->>Auth: SMART client exchanges code and PKCE verifier
            Auth-->>App: Return Bearer access token and patient context
        end
        rect rgb(255, 248, 240)
            App->>FHIR: Authorized GET Patient by patient ID
            FHIR-->>App: Return Patient resource
            App->>App: Validate patient ID and display demographics
        end
        opt Returning parent only
            rect rgb(252, 228, 214)
                App-->>Parent: Request fictional last four SSN digits
                Parent->>App: Enter and submit the fictional digits
                App->>App: Validate against demo value for authorized child
                Note over Parent,App: Clinical retrieval waits until the demo value matches
            end
        end
        rect rgb(255, 248, 240)
            App->>FHIR: Authorized GET Immunization by patient ID
            App->>FHIR: Authorized GET AllergyIntolerance by patient ID
            FHIR-->>App: Return searchset Bundles
            App->>App: Validate resource types and patient references, then organize results
            App-->>Parent: Display Immunization History and Allergies
        end
    else Authorization denied
        Note over Auth,App: Sandbox may show HTTP 401 or redirect with an error. No record opens.
    end
```

## Requirement 1: Working app and clear purpose

Pediatric Health Passport is designed for parents and caregivers who need convenient access to their children's immunization and allergy records. A single view of documented vaccines and allergies can help a caregiver prepare for a visit outside the child's primary healthcare organization and rely less on memory.

Changes to the original SMART application include:

- Limited clinical retrieval to `Immunization` and `AllergyIntolerance`, with `Patient` demographics retained to identify the selected child.
- Removed SMART Health Links to simplify the current prototype.
- Created separate first-time and returning-parent workflows and added simulated MFA.
- Added fictional child identification and a review step before SMART authorization. The returning-parent flow also checks fictional last-four digits after authorization.
- Redesigned the interface with a warmer, softer palette and clearer steps for ease of use.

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

The app identifies the selected child and displays the sandbox's documented values. It renders dates in words using the recorded calendar components and does not apply a timezone conversion. Missing fields are shown as **Not recorded** where applicable. A failed search is shown as an error. An empty allergy search means no documentation was returned. It does not establish that the child has no known allergies. An explicitly documented no-known-allergies entry is displayed as returned. The immunization list is a record history and does not determine vaccination coverage or recommendations. The app displays the first page of results and warns when the response indicates more records. Patient and resource-reference checks from Requirement 2 protect against displaying records for a different child.

In the December 26 sandbox check, all three sample patients returned immunization codes, dates, and statuses, plus allergy codes and clinical statuses. None of the 18 returned allergy resources in the sample contained reaction details.

## Requirement 5: Responsible development

- **Synthetic data only.** The sandbox patients are synthetic. The parent personas, password, MFA action, child links, and identifier values are fictional demo inputs. The app performs local demo checks without sending entered identifiers or the demo password to the sandbox. These checks do not verify identity or guardianship. There is no persistent child linkage or production proxy-access workflow.
- **Public configuration and real tokens.** The client ID, issuer pattern, scopes, and callback are public. The demo password and identifiers are public fictional examples. Keep genuine passwords, client secrets, and live access tokens out of GitHub and the recorded demonstration. The static app has no client secret or genuine password to distribute. The SMART library handles the actual code and token exchange over HTTPS with the sandbox, manages the token in browser `sessionStorage`, and uses it for authorized FHIR requests. The application does not print or publish token values. Browser scripts on the same origin can access session storage, so this is not a secure vault or a production token architecture. Sign-out clears the app's browser session state. It does not revoke a token at the sandbox or end a server session.
- **Scope and limitations.** The application reads patient-scoped records and validates patient context before displaying them. It does not issue clinical advice or write records. Availability and content depend on the sandbox. The optional general patient login and patient browser are separate sandbox tools and may include adults.
- **Development assistance.** Codex assisted with implementation, documentation, and browser testing. The running app makes no AI inference calls and does not send clinical data to an AI model.

## Requirement 6: Kill the Clipboard — Optional

Secure health information sharing is outside the current prototype. A future version could retrieve records from multiple healthcare organizations and immunization registries such as Florida SHOTS and give parents a way to securely share their children's clinical information with treating providers.

That work would require interoperable data exchange with participating systems, security controls for retrieval and sharing, verified parent or guardian access, and authorization for each child's records and each disclosure.

## Verification

- On December 26, 2026, the live GitHub Pages start page and nested launch page matched the reviewed `pediatric-viewer` files. Chrome tests at the public URL completed both parent flows and confirmed all three patient IDs, the grants in Requirement 3, and the record counts above. The checks also covered invalid fictional identifiers, masked entry, Edit, SMART approval, SMART denial, child switching, and sign-out. Denial stayed on the sandbox's HTTP 401 page in the public test.
