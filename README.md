# My Asthma Travel Companion

A patient-facing SMART on FHIR application that retrieves synthetic health information from the SMART Health IT R4 Sandbox and presents it as an IPS-style emergency summary. The app supports travel preparedness with quick access to selected health information, country-specific emergency numbers, and sharing through an external SMART Health Link demonstration service and QR code.

## Application

| **Item** | **Value** |
|----|----|
| Repository | <https://github.com/aimeeforcada80-wq/MyAsthma_Travel_Companion> |
| Application URL | <https://aimeeforcada80-wq.github.io/MyAsthma_Travel_Companion/> |

## Files

| **File** | **Purpose** |
|----|----|
| launch.html | Searches for the demonstration patient and starts SMART authorization |
| index.html | Retrieves FHIR resources and displays the IPS-style summary |
| health.html | Deployment verification page |
| logo.svg | Application branding |
| README.md | Documentation and launch instructions |

## Launch Instructions

### Demo Patient

The application automatically searches for a synthetic patient using:

| **Parameter** | **Value** |
|----|----|
| Identifier System | https://aimeeforcada80-wq.github.io/MyAsthma_Travel_Companion |
| Identifier Value | ATC-001 |

No manual patient selection is required.

Before SMART authorization begins, the application searches the sandbox for the synthetic demonstration patient (ATC-001). This app-specific lookup retrieves the patient’s FHIR ID; it is separate from the authorized FHIR resource retrieval that follows authorization.

### Steps

1.  Open the App URL to view the landing page.

2.  Select **Sign in**.

3.  The application searches the SMART sandbox for the demonstration patient.

4.  The application generates a SMART launch configuration.

5.  SMART authorization begins.

6.  Approve the requested permissions.

7.  After authorization, the authorization server redirects the browser to index.html with the authorization response.

8.  index.html completes sign-in, retrieves the patient’s clinical information, and displays the summary.

9.  **Health check** opens health.html, a simple page that confirms the application is being served by the host. It does not perform SMART sign-in or retrieve patient data.

### Successful Launch

A successful launch displays:

- Patient identity

- Allergies and reactions

- Conditions

- Medications

- Immunizations

- Observations and clinical results

- Emergency services selector

- SMART Health Link creation

- QR-code sharing

## Requirement 1: Working App and Clear Purpose

### Intended User

People with asthma who want key health information readily available while traveling or when receiving urgent care away from their usual healthcare providers.

### Problem Addressed

Travelers may need to repeatedly explain their medical conditions, allergies, medications, and vaccination history. Important information may not be readily available during an emergency. The application addresses this problem by presenting an emergency-ready patient summary that can be viewed or shared when needed.

### User Capabilities

| **Capability** | **Description** |
|----|----|
| SMART Sign-in | Authenticate using SMART on FHIR |
| Patient Summary | View identity and demographic information |
| Conditions | View recorded conditions, clinical status, and severity when available |
| Allergies | View allergies, reactions, and criticality |
| Medications | View medications and dosage instructions if recorded |
| Immunizations | View vaccination history if recorded |
| Results | View observations and clinical results |
| Emergency Services | Access country-specific emergency numbers |
| SMART Health Link | Generate a secure sharing link |
| QR Sharing | Share the summary through a QR code |

### Enhancements Beyond the Starter App

<table>
<colgroup>
<col style="width: 15%" />
<col style="width: 44%" />
<col style="width: 39%" />
</colgroup>
<thead>
<tr>
<th><blockquote>
<p><strong>Area</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Starter App</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Asthma Travel Companion</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr>
<td>Patient selection</td>
<td>Opens a patient-browser popup and waits for the user to select a patient.</td>
<td>Searches for the designated demo patient by identifier and uses the matching FHIR ID in the sandbox launch configuration.</td>
</tr>
<tr>
<td>SMART launch</td>
<td>Already uses patient-standalone SMART authorization with fhirclient, client ID my_web_app, index.html as the redirect, and read scopes for the listed resources.</td>
<td>Retains the same SMART authorization flow and automates the patient lookup and launch configuration.</td>
</tr>
<tr>
<td>Emergency summary</td>
<td>Basic patient information in the starter interface; the starter launch requested read scopes for the listed clinical resources.</td>
<td>Consolidated, patient-facing IPS-style emergency summary built from Patient and five clinical-resource types.</td>
</tr>
<tr>
<td>Travel assistance</td>
<td>No country-specific emergency selector in the starter launch page.</td>
<td>Emergency-services selector for the United States, United Kingdom, and France.</td>
</tr>
<tr>
<td>User interface and branding</td>
<td>Plain patient-selection interface with basic controls.</td>
<td>Branded interface with a logo, teal color palette, responsive summary cards, and separate emergency and sharing sections.</td>
</tr>
</tbody>
</table>

## Requirement 2: FHIR Data Retrieval and Use

### FHIR server URLs

The app uses the SMART Health IT R4 Sandbox with two related URLs:

- **Patient lookup before authorization:** https://launch.smarthealthit.org/v/r4/fhir

- **Authenticated FHIR service:** https://launch.smarthealthit.org/v/r4/sim/{config}/fhir

The **{config}** value is generated by launch.html from the sandbox launchOptions, including the demo patient’s FHIR ID. The app does not call Patient/\$summary; it retrieves the resources individually.

### Resources Retrieved

<table>
<colgroup>
<col style="width: 17%" />
<col style="width: 40%" />
<col style="width: 42%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Resource</strong></th>
<th style="text-align: center;"><strong>Request after authorization</strong></th>
<th style="text-align: center;"><strong>How the app uses it</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Patient</td>
<td><p>client.patient.read() —</p>
<p>reads the Patient in the SMART patient context</p></td>
<td>Displays identity and demographic details</td>
</tr>
<tr>
<td>Condition</td>
<td>Condition?patient={id}&amp;_count=20</td>
<td>Displays condition name, clinical status, and severity when recorded</td>
</tr>
<tr>
<td>AllergyIntolerance</td>
<td>AllergyIntolerance?patient={id}&amp;_count=20</td>
<td>Displays allergy, recorded reactions, and criticality when available</td>
</tr>
<tr>
<td>MedicationRequest</td>
<td>MedicationRequest?patient={id}&amp;_count=20</td>
<td>Displays medication name and dosage instructions when recorded</td>
</tr>
<tr>
<td>Immunization</td>
<td>Immunization?patient={id}&amp;_count=20</td>
<td>Displays vaccine information</td>
</tr>
<tr>
<td>Observation</td>
<td>Observation?patient={id}&amp;_count=20</td>
<td>Displays observation names and recorded values</td>
</tr>
</tbody>
</table>

All FHIR reads listed below use GET requests through the authenticated SMART client. The identifier lookup in launch.html also uses GET, before authorization.

### How Resources Are Retrieved

Before authorization, launch.html searches for the synthetic demo patient by identifier:

<img src="readme_assets/media/image1.png" alt="SMART workflow code or diagram illustration 1" />

After authorization, index.html gets the patient ID from the SMART client and loads the Patient and clinical resources:

<img src="readme_assets/media/image2.png" alt="SMART workflow code or diagram illustration 2" />

Each clinical-resource search uses the patient ID and requests up to 20 results:

<img src="readme_assets/media/image3.png" alt="SMART workflow code or diagram illustration 3" />

### How Resources Relate and Are Used

The app gets the patient ID from client.patient.id and includes it in each clinical-resource search. The patient search parameter returns resources associated with that patient; the associated reference field vary by resource type.

The SMART sandbox does not implement Patient/\$summary. Instead, it retrieves each resource individually and assembles an IPS-style summary for display in the browser.

**loadSummary()** groups the retrieved resources, and **showSummary()** displays them in the app. When the user creates a health link, ipsBundle() builds a FHIR document Bundle containing a Composition and the selected resources.

**Retrieval limits:** Each clinical-resource search requests up to 20 results, and the code does not follow additional pages. Search errors are treated as empty results, so the interface displays “No Information available” for either an empty result or a failed search.

**Emergency services:** The app displays an emergency number based on the selected country. On a supported mobile device, tapping **Call emergency services** opens the phone dialer with that number ready. The user reviews the number and places the call.

## Requirement 3: SMART Workflow and Settings

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 52%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr>
<th><strong>Component</strong></th>
<th><blockquote>
<p><strong>Code</strong></p>
</blockquote></th>
<th style="text-align: left;"><blockquote>
<p><strong>In this app</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr>
<td>SMART JavaScript library</td>
<td><img src="readme_assets/media/image4.png" style="width:3.38352in;height:0.21211in" /></td>
<td><strong>fhirclient.js v3.0.1.</strong> It manages SMART authorization, the token exchange and authenticated FHIR requests</td>
</tr>
<tr>
<td>Launch type</td>
<td><blockquote>
<p><img src="readme_assets/media/image5.png" alt="SMART workflow code or diagram illustration 5" /><img src="readme_assets/media/image6.png" alt="SMART workflow code or diagram illustration 6" /></p>
</blockquote></td>
<td><strong>Patient-standalone launch</strong>: identified in the launch.html as (launchOptions = 3).<br />
<strong>Before</strong> authorization, it searches for the demo patient using identifier system <a href="https://aimeeforcada80-wq.github.io/MyAsthma_Travel_Companion">https://aimeeforcada80-wq.github.io/MyAsthma_Travel_Companion</a> and identifier value ATC-001, requires exactly one match and includes that Patient’s FHIR ID in the sandbox launch configuration. This avoids a manual patient picker; the user still completes sandbox sign-in and authorization. The app requests patient context with launch/patient.</td>
</tr>
<tr>
<td>FHIR server base URL (iss)</td>
<td><blockquote>
<p><img src="readme_assets/media/image7.png" alt="SMART workflow code or diagram illustration 7" /></p>
</blockquote></td>
<td><p>sandboxIss, as <a href="https://launch.smarthealthit.org/v/r4/sim/%7bconfig%7d/fhir">https://launch.smarthealthit.org/v/r4/sim/{config}/fhir</a>. Here, {config} encodes launch options, including the demo patient’s FHIR ID.</p>
<p>FHIR.oauth2.authorize() uses the sandbox FHIR base URL to discover the authorization and token endpoints through {iss}/.well-known/smart-configuration</p></td>
</tr>
<tr>
<td>Client ID</td>
<td><blockquote>
<p><img src="readme_assets/media/image8.png" style="width:1.67752in;height:0.16154in" /></p>
</blockquote></td>
<td>“my_web_app”. This identifies the app to the authorization server. No client secret is passes in this browser code.</td>
</tr>
<tr>
<td>Requested scopes</td>
<td><blockquote>
<p><img src="readme_assets/media/image9.png" style="width:3.38958in;height:0.18889in" /><img src="readme_assets/media/image10.png" style="width:0.90769in;height:0.21612in" /><img src="readme_assets/media/image11.png" style="width:2.44615in;height:0.21245in" /><img src="readme_assets/media/image12.png" style="width:3.38958in;height:0.23403in" /></p>
</blockquote></td>
<td><p>launch/patient returns patient context for the standalone launch. openid returns an ID token and fhirUser returns the signed-in user as a FHIR resource. The resources below request read access for the patient in the launch context. They correspond to the Patient and clinical information sections the app retrieves.</p>
<p>patient/Patient.read<br />
patient/AllergyIntolerance.read<br />
patient/Condition.read<br />
patient/MedicationRequest.read<br />
patient/Immunization.read<br />
patient/Observation.read.</p></td>
</tr>
<tr>
<td>Redirect URI</td>
<td><blockquote>
<p><img src="readme_assets/media/image13.png" style="width:1.92517in;height:0.20835in" /></p>
</blockquote></td>
<td>index.html, expected to resolve to <a href="https://aimeeforcada80-wq.github.io/MyAsthma_Travel_Companion/index.html">https://aimeeforcada80-wq.github.io/MyAsthma_Travel_Companion/index.html</a>. After authorization, the authorization server redirects the browser there with the authorization response. This URI must match one registered for the client.</td>
</tr>
<tr>
<td>Starting authorization</td>
<td><blockquote>
<p><img src="readme_assets/media/image14.png" alt="SMART workflow code or diagram illustration 14" /></p>
</blockquote></td>
<td>After finding the demo patient, launch.html calls FHIR.oauth2.authorize() with the app’s client ID “my_web_app”, scopes, redirect page index.html, and sandbox URL. fhirclient handles discovery, generates state, uses PKCE when supported, stores temporary authorization state in browser session storage, and redirects to the authorization endpoint.</td>
</tr>
<tr>
<td>Completing authorization</td>
<td><blockquote>
<p><img src="readme_assets/media/image15.png" alt="SMART workflow code or diagram illustration 15" /></p>
</blockquote></td>
<td>index.html calls FHIR.oauth2.ready(). The SMART client processes the authorization response and exchanges the code for an access token. It returns an authorized client with patient context, which the app uses for FHIR requests.</td>
</tr>
<tr>
<td>Read the Patient Resources</td>
<td><blockquote>
<p><img src="readme_assets/media/image16.png" alt="SMART workflow code or diagram illustration 16" /></p>
</blockquote></td>
<td>Gets the patient ID from the client context, reads the Patient, and searches for each clinical resource. The client library attaches the access token to its authorized FHIR requests.</td>
</tr>
</tbody>
</table>

### SMART Workflow Sequence

Flow: launch.html → search for the demo patient and build the sandbox URL → sandbox sign-in and authorization → redirect to index.html?code=…&state=… → FHIR.oauth2.ready() exchanges the code for an access token → authorized FHIR reads → summary display and optional sharing QR code. See the diagram below.

<img src="readme_assets/media/image17.png" alt="SMART workflow code or diagram illustration 17" />

## Requirement 4: Accurate and Understandable Information

The application formats selected values from the retrieved FHIR resources for display while preserving their recorded meaning.

When a clinical-resource search returns no results or fails, the interface displays “No Information available.”

For individual fields that are missing, the app uses wording such as “Severity not recorded” or “Reaction not recorded.” Missing information does not establish that a condition, allergy, medication, immunization, or observation does not exist.

The summary prioritizes information useful during travel and emergency situations.

## Requirement 5: Responsible Development

### Synthetic Data

The application uses only synthetic patient data from the SMART Health IT Sandbox.

### Secret Protection

| **Protected Item** | **Approach** |
|----|----|
| Passwords | Not stored |
| Client Secrets | Not used |
| Access Tokens | Managed by fhirclient in browser session storage |
| Browser configuration | Client ID and redirect URI are public; no client secret is included in the browser code |

### Limitations

- Read-only application.

- Depends on available sandbox data.

- Emergency phone support currently includes the United States, United Kingdom, and France.

- SMART Health Link sharing depends on an external demonstration service.

- Not intended to provide medical advice or diagnosis.

- The current application focuses on asthma-related travel emergency preparedness. However, its SMART on FHIR, IPS, and SMART Health Link framework could be expanded to support additional diagnoses and chronic conditions requiring emergency-ready summaries and information sharing.

## Requirement 6: Kill the Clipboard Feature

### Information Shared

When the user creates a health link, the application combines the Patient, Condition, AllergyIntolerance, MedicationRequest, Immunization, and Observation resources into an IPS-style FHIR document Bundle.

### How It Works

| **Step** | **Description** |
|----|----|
| 1 | Retrieve the patient and clinical resources through the authorized SMART client |
| 2 | Create a Composition with sections for the summary content |
| 3 | Build a FHIR document Bundle containing the Composition and selected resources |
| 4 | Encrypt the Bundle |
| 5 | Upload the encrypted file to the external demonstration service |
| 6 | Construct the SMART Health Link from the service URL and decryption key |
| 7 | Generate a QR code from the link |

Scanning the QR code opens the SMART Health Link viewer, which displays the IPS-style summary. The QR code points to the viewer link; it does not contain the summary itself.

### How It Reduces Repeated Information Collection

Instead of repeatedly explaining conditions, allergies, medications, immunizations, and results, patients can share a QR code or SMART Health Link generated from the summary assembled from their FHIR record.

### Current Functionality

- SMART authorization

- FHIR resource retrieval

- IPS-style summary generation

- FHIR Composition creation

- SMART Health Link generation

- QR-code sharing

- Emergency services support

## Planned Improvements

- Additional countries and emergency numbers.

- Multilingual emergency summaries.

- Expanded travel-preparedness features.

- Support for additional diagnoses and chronic conditions.

## References

- [HL7 FHIR R4 specification](https://hl7.org/fhir/R4/) — FHIR R4 resources, REST API, search, and document Bundles.
- [SMART App Launch Implementation Guide](https://hl7.org/fhir/smart-app-launch/) — Standalone launch, authorization, scopes, patient context, redirect URIs, and PKCE.
- [SMART JavaScript client documentation](https://docs.smarthealthit.org/client-js/) — `FHIR.oauth2.authorize()`, `FHIR.oauth2.ready()`, and authorized FHIR client usage.
- [fhirclient 3.0.1 on jsDelivr](https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js) — Version of the JavaScript library loaded by the app.
- [HL7 FHIR International Patient Summary Implementation Guide](https://hl7.org/fhir/uv/ips/) — IPS profiles and guidance for FHIR-based patient summaries.
- [SMART Health Cards and Links Implementation Guide](https://hl7.org/fhir/uv/smart-health-cards-and-links/) — SMART Health Link specification.
- [SMART Health IT App Launcher](https://launch.smarthealthit.org/) — Sandbox used to launch and test the application.
- [Application repository](https://github.com/aimeeforcada80-wq/MyAsthma_Travel_Companion) — Source code for the Asthma Travel Companion.
