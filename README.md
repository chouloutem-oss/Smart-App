# Pediatric Health Record Viewer

A parent-facing demonstration using fictional SMART Health IT R4 records. This is a patient standalone launch. The sandbox simulates patient access. It does not authenticate a guardian or check a parent-child relationship.

## Run the demonstration

1. From the repository root, run `python -m http.server 8000 --bind 127.0.0.1` with Python 3. Open http://127.0.0.1:8000/ in a fresh tab. After deployment from the existing Pages source, use https://chouloutem-oss.github.io/Smart-App/ instead.
2. On **Choose a child**, imagine that registration and linking have already happened. Neither is implemented. Select a fictional child and remember the code on the button. Click **Approve** on the SMART sandbox screen.
3. On **Confirm child identity**, check the name and birth date. Use only fictional digits. Try a wrong code first. The lists should stay hidden. Type the four digits from the child list, including leading zeros, and select **View record**.
4. Compare the lists with the table below. **Choose another child** clears the tab's session storage for this site and returns to selection. Selecting a child starts fresh SMART authorization. **Sign out** also clears the local session. Neither action revokes a token or ends an external login.
5. For testing only, expand **Optional sandbox testing** for **Browse patients** or **General patient login**. The external Patient Login list can include adults and is controlled by SMART. Other patients have no fictional code and use visual confirmation only.

## Read-only sandbox checks

Checked 2026-12-26 using Patient demographics and searches at https://r4.smarthealthit.org/ for Immunization and AllergyIntolerance with patient set to the listed ID and _count=100.

| Patient | Birth date | Age | FHIR ID | Immunizations | Allergies | Demo digits |
| --- | --- | ---: | --- | ---: | ---: | --- |
| Sherron Kutch | 2011-03-01 | 15 | 9184e31a-a2b3-4b8d-9032-d5377cabaa08 | 35 | 5 | 0001 |
| Ossie Rodriguez | 2014-12-07 | 12 | 523ce6ff-60bd-4d69-a8b4-9770f0e8e9f7 | 33 | 8 | 0002 |
| Moises Rohan | 2019-03-16 | 7 | 7a1d7980-05d3-48ab-a3eb-48ac40a5db6d | 24 | 5 | 0003 |

All three had vaccine codes, dates and statuses, and allergy codes and clinical statuses. None of the 18 allergy records included reaction details. Data can change. An empty search does not establish an absence of allergies. An explicit statement of no known allergies appears as documented. Vaccination history does not establish coverage.

## How it works

- The site root and plain `launch.html` open the child list at `launch/launch.html`. The list starts simulated patient authorization directly. The optional `launch.html?mode=general` starts sandbox patient login. Both flows use fhirclient 3.0.1, public client my_web_app, launch/patient, openid, fhirUser and patient read scopes for Patient, Immunization and AllergyIntolerance. Both return to root `index.html`.
- The viewer reads the authorized Patient, then requests clinical records only after confirmation. It uses client.patient.id, checks the returned patient references and displays up to 100 entries per section with a warning if more exist. It expects relative Patient/id references as returned by this sandbox.
- The public fictional codes simulate the last four SSN digits for education only. Never enter a real SSN or any part of one. The viewer compares the input locally against the authorized child's code and clears the field after each attempt. It does not log, save or send the entry. This is a display step, not authentication. Real proxy access requires verified guardianship and authorization by the record system for the selected child.
