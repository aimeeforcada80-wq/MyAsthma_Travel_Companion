# SMART Patient App

A patient-facing SMART on FHIR app for GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox. The app shows the patient's identity and their most recent height, blood pressure, HDL and LDL results.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows the patient's identity and recent results. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the patient's details, then a **Recent results** section.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/) with the scope `launch/patient openid fhirUser patient/Patient.read patient/Observation.read`. `index.html` reads the Patient, then searches Observation for the signed-in patient by LOINC code: height `8302-2`, blood pressure panel `85354-9` (systolic `8480-6`, diastolic `8462-4`), HDL `2085-9` and LDL `13457-7`. It shows the most recent result for each. The app only reads; it never creates or updates resources.

After a scope change, sign out and sign in again. The old session does not carry the new permission. [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
