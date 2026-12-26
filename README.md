# Pediatric Health Passport

This static SMART on FHIR R4 demo uses fictional records only. Aarav HTMA-Demo and Bret Abdul Hayes are local personas. Neither is a verified guardian or a SMART identity.

## Run locally

Check out the pediatric-viewer branch. From the repository root run `python -m http.server 8000 --bind 127.0.0.1` with Python 3 and open http://127.0.0.1:8000/ in a new tab. The site root, `launch.html` and `launch/launch.html` all lead to the simulated sign-in. GitHub Pages serves the configured publishing branch and does not preview this branch automatically.

## Parent Login

Select a fictional parent from **Please Select**. The editable password field fills with `PassportDemo!` for either persona. Use only this fictional value. Click **Log In**, then **Simulate approval**. The form requires a nonempty password but never reads it for authentication. It clears the field locally. No password or MFA code is sent, logged or saved by the app. Never use real credentials.

## First-time parent

1. Select **Aarav HTMA-Demo** and complete the simulated login and MFA above.
2. Choose **Add a Child**. Enter **Sherron Kutch**, **03/01/2011** (MM/DD/YYYY) and **000000001**. Type all nine fictional digits. The field masks the first five immediately and keeps the mask when you select **Edit**. Never use real identifiers. Try **000000002** first to see the no-match message. This search compares all three fields locally against one fictional sample.
3. Click **Search**. Review the name, birth date and masked identifier. **Edit** returns to the filled form. Search again and click **Confirm link and continue to SMART**.
4. On the external SMART sandbox screen select **Approve**. The viewer checks the authorized patient and opens the record. The fictional link lasts only for this demonstration. **Sign out** and start over to repeat it.

## Returning parent

1. Select **Bret Abdul Hayes** and complete the simulated login and MFA above. Choose **Ossie Rodriguez** or **Moises Rohan** from the two preconfigured fictional links.
2. Review the child's name and birth date. **Edit** returns to the dashboard with the selection highlighted. Click a child again, then **Confirm and continue to SMART**.
3. Click **Approve** in the sandbox. Check the returned name and birth date. In **Last four digits of SSN**, try an incorrect code, then type **0002** for Ossie or **0003** for Moises and select **View record**. The clinical lists stay closed until the local check succeeds.
4. **Choose another child** clears the prior SMART session in the tab and resumes Bret's dashboard. Each child requires fresh authorization. **Sign out** clears the tab's session storage for the site. It does not revoke tokens or end an external login.

## Denial and limitations

- Try **Deny** instead of **Approve**. The sandbox may stop on its own HTTP 401 page. Reopen the app root to restart. If the sandbox redirects with an OAuth error, the viewer shows an error and no record.
- The simulated sign-in, MFA, linking and identifier checks provide no security. No relationships are verified or saved to a database or FHIR server. The fictional sample values are public in the source. The app does not log, save or transmit entered identifiers. Edit keeps form fields in the current page until continuing.
- The viewer uses tab session storage for the demo role, selected patient ID and switch navigation. The SMART client manages its own authorization state. The selected ID is only a consistency check on return. All clinical queries use the patient context from SMART.
- **Optional sandbox testing** is separate from the parent scenarios. General login and the patient browser can include adults. Patients outside the three samples have no demo code.

## Read-only sandbox checks

Checked December 26, 2026 using Patient demographics and searches at https://r4.smarthealthit.org/ for Immunization and AllergyIntolerance with patient set to the listed ID and _count=100.

| Patient | Birth date | Age | FHIR ID | Immunizations | Allergies | Demo digits |
| --- | --- | ---: | --- | ---: | ---: | --- |
| Sherron Kutch | March 1, 2011 | 15 | 9184e31a-a2b3-4b8d-9032-d5377cabaa08 | 35 | 5 | 0001 |
| Ossie Rodriguez | December 7, 2014 | 12 | 523ce6ff-60bd-4d69-a8b4-9770f0e8e9f7 | 33 | 8 | 0002 |
| Moises Rohan | March 16, 2019 | 7 | 7a1d7980-05d3-48ab-a3eb-48ac40a5db6d | 24 | 5 | 0003 |

All three had vaccine codes, dates and statuses, and allergy codes and clinical statuses. None of the 18 allergy records included reaction details. Data can change. An empty search does not establish an absence of allergies. An explicit statement of no known allergies appears as documented. Vaccination history does not establish coverage.

## How it works

- The site root and plain `launch.html` open simulated parent sign-in at `launch/launch.html`. After confirmation, FHIR.oauth2.authorize() starts sandbox authorization. FHIR.oauth2.ready() completes the callback. The optional `launch.html?mode=general` starts sandbox patient login. Both flows use fhirclient 3.0.1, public client my_web_app, launch/patient, openid, fhirUser and patient read scopes for Patient, Immunization and AllergyIntolerance. Both return to root `index.html`.
- The viewer reads the authorized Patient, then requests clinical records only after confirmation. It uses client.patient.id, checks the returned patient references and displays up to 100 entries per section with a warning if more exist. It expects relative Patient/id references as returned by this sandbox.
