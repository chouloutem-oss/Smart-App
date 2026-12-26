# Pediatric Health Record Viewer

A parent-facing demonstration using fictional SMART Health IT R4 records. This is a patient standalone launch. The sandbox simulates patient access. It does not authenticate a guardian or check a parent-child relationship.

## Run the demonstration

1. From the repository root, run `python -m http.server 8000 --bind 127.0.0.1` with Python 3. Open http://127.0.0.1:8000/ in a fresh tab. After deployment from the existing Pages source, use https://chouloutem-oss.github.io/Smart-App/ instead.
2. Click **Choose a sample child**, select a named button and note its fictional demo digits. Click **Approve** on the SMART authorization screen.
3. Check the name and birth date returned by SMART. Try a different code first. The record should stay closed. Choose the matching digits and click **Confirm child and view record**.
4. Compare the two lists with the counts below. Click **Sign out** before choosing another patient. This clears this tab's session storage for the site. It does not revoke tokens or end an external identity provider session.
5. For the original standalone workflow, choose **Sign in through SMART** and use the sandbox patient login. **Browse patients** in the sample picker also supports other sandbox patients. The sandbox can include adults. Only the three shortcuts below have demo codes.

## Read-only sandbox checks

Checked 2026-12-26 using Patient demographics and searches at https://r4.smarthealthit.org/ for Immunization and AllergyIntolerance with patient set to the listed ID and _count=100.

| Patient | Birth date | Age | FHIR ID | Immunizations | Allergies | Demo digits |
| --- | --- | ---: | --- | ---: | ---: | --- |
| Sherron Kutch | 2011-03-01 | 15 | 9184e31a-a2b3-4b8d-9032-d5377cabaa08 | 35 | 5 | 0001 |
| Ossie Rodriguez | 2014-12-07 | 12 | 523ce6ff-60bd-4d69-a8b4-9770f0e8e9f7 | 33 | 8 | 0002 |
| Moises Rohan | 2019-03-16 | 7 | 7a1d7980-05d3-48ab-a3eb-48ac40a5db6d | 24 | 5 | 0003 |

All three had vaccine codes, dates and statuses, and allergy codes and clinical statuses. None of the 18 allergy records included reaction details. Data can change. An empty search does not establish an absence of allergies. An explicit statement of no known allergies appears as documented. Vaccination history does not establish coverage.

## How it works

- Root `launch.html` starts patient sign-in. `launch/launch.html` uses the sandbox's simulated patient selection and skips the patient login screen. Both use fhirclient 3.0.1, public client my_web_app, launch/patient, openid, fhirUser and patient read scopes for Patient, Immunization and AllergyIntolerance. Both return to root `index.html`.
- The viewer reads the authorized Patient, then requests clinical records only after confirmation. It uses client.patient.id, checks the returned patient references and displays up to 100 entries per section with a warning if more exist. It expects relative Patient/id references as returned by this sandbox.
- The digits are public fictional stand-ins for a future last-four demonstration. No SSN input, matching or storage is implemented. Name and date of birth are reviewed visually. None of these checks grants access. Real proxy access would require a verified guardian relationship and authorization by the record system for the selected child.
