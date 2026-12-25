# MAF Prosthetics Provider Network Directory

## 1. Overview

The Malcolms Anatomy Foundation (MAF) Prosthetics Provider Network
Directory is the public-facing directory of prosthetics, orthotics,
rehabilitation and assistive technology providers across Africa and
relevant partner regions.

The directory helps individuals, families, healthcare professionals
and organisations identify providers and explore available services.

MAF operates as an access-coordination platform. Inclusion in this
directory does not mean that MAF directly provides, funds or guarantees
a provider's services.

## 2. Role within the MAF Access Navigator

This directory is the public publication layer of MAF's wider provider
discovery and management system.

The agreed operating model is:

1. Provider discovery through MAF Access Navigator.
2. AI-assisted information extraction from relevant sources.
3. Classification and validation against MAF's approved taxonomy.
4. Operational management through SharePoint Lists, intended to serve
   as the central database and source of truth.
5. Human review, verification and approval by authorised MAF personnel.
6. Controlled publication of approved public records to this repository.
7. Retrieval of the published JSON data by the MAF website.

AI-assisted discovery does not constitute provider verification or
approval. No AI-generated record may be published automatically.

**Implementation status:** This describes the agreed target architecture.
It does not imply that SharePoint integration, automated approval or
automated publishing has already been implemented.

## 3. Repository Structure

```text
Prosthetics_Provider_Network_MAF/
|
|-- providers.json
|-- service-taxonomy.json
|-- README.md
```

### providers.json

The public dataset containing provider records approved for publication.

### service-taxonomy.json

The controlled list of approved provider types and services.

### README.md

Documentation of the directory's purpose, data structure, governance
and publishing workflow.

## 4. Provider Record Structure

Each public provider record follows this structure:

| Field | Description |
|---|---|
| `provider_id` | Unique MAF provider identifier |
| `provider_name` | Official provider or organisation name |
| `country` | Country where the provider operates |
| `region` | State, province, region or equivalent |
| `provider_type` | Approved provider category |
| `services_offered` | Array of approved service names |
| `contact_person` | Publicly appropriate contact person, if available |
| `phone_number` | Provider contact number, if available |
| `email` | Provider contact email, if available |
| `website` | Official provider website, if available |
| `physical_address` | Provider's physical address, if available |
| `social_media` | Relevant official social media links, if available |
| `verification_status` | Public verification status |
| `verification_sources` | Sources supporting verification |
| `last_verified` | Date of the most recent human verification |

Unavailable optional information should be represented as `null`.
Information must never be invented or guessed.

### Provider identifiers

Each published provider must have a unique identifier following this
pattern:

`MAF-PRV-000001`

Identifiers are assigned through a controlled publishing process.
AI extraction must not invent provider identifiers.

### Verification status

The public dataset uses the lowercase status:

`verified`

A provider may only receive this status after the required human
verification and approval process.

Internal discovery and review statuses are managed separately in MAF's
operational records. A newly discovered or pending-review provider
must never be represented as publicly verified.

### Verification dates

`last_verified` uses the ISO date format:

`YYYY-MM-DD`

It records the date of the most recent completed human verification,
not the date on which an AI system discovered the provider.

## 5. Provider Taxonomy and Services

The directory uses a controlled taxonomy to maintain consistent
provider classification.

### Approved provider types

1. Prosthetics and Orthotics Clinic
2. Rehabilitation Centre
3. Hospital
4. Prosthetics Manufacturer
5. Orthotics Manufacturer
6. Assistive Technology Provider
7. Prosthetic Components Supplier
8. Disability Support Organisation
9. Government Facility
10. Academic and Research Institution

### Approved services

1. Lower Limb Prosthetics
2. Upper Limb Prosthetics
3. Custom Prosthetic Fabrication
4. Prosthetic Fitting
5. Prosthetic Repairs
6. Prosthetic Components Supply
7. Orthotics
8. Rehabilitation Therapy
9. Physiotherapy
10. Occupational Therapy
11. Mobility Training
12. Wheelchair Services
13. Assistive Devices
14. Clinical Assessment
15. Home-Based Rehabilitation
16. Community Outreach
17. Disability Inclusion Programs
18. Research and Training

Only values in `service-taxonomy.json` may be used in `providers.json`.
New categories or services require review and approval by the authorised
MAF team before the taxonomy is changed.

## 6. Website Integration

The MAF website uses the public JSON files hosted in this repository.

The website is intended to:

- Retrieve `providers.json` to display approved provider records.
- Retrieve `service-taxonomy.json` to populate directory filters.
- Display provider information in an accessible format.
- Support filtering by country, provider type and services.
- Support text search across relevant provider information.

The website is a presentation layer. It does not independently verify
providers or approve records.

Changes to the public JSON files become available to the website when
the website retrieves the updated repository data.

## 7. Data Management and Publishing Workflow

The intended workflow for adding or updating a provider is:

1. Discover or receive information about a potential provider.
2. Create or update its operational record in the MAF management system.
3. Record evidence and source information.
4. Check provider identity, location, services and contact information.
5. Resolve duplicate records and possible existing-provider matches.
6. Complete human verification and approval.
7. Assign or retain the provider's unique MAF identifier.
8. Prepare the approved public record in the required JSON structure.
9. Validate the public dataset and commit the approved change to GitHub.
10. Confirm that the website displays the updated information correctly.

Operational records should be retained in SharePoint even when a provider
is not approved for public publication. Historical records and review
decisions should not be discarded merely because a record is removed
from the public directory.

This repository must not contain unreviewed AI discoveries, confidential
beneficiary information or internal case-management notes.

## 8. Data Governance

The following rules apply:

- No duplicate provider records should be published.
- Provider names should use official organisational spelling.
- Country and region names should be consistent.
- `services_offered` must always be a JSON array.
- Service names must match the approved taxonomy exactly.
- Missing information must not be fabricated.
- Verification must be supported by appropriate evidence.
- AI may assist discovery and data preparation but cannot independently
  verify or approve providers.
- Only authorised personnel may approve public changes.
- Public records must not contain confidential or unnecessary personal
  data.
- Taxonomy changes must be reviewed before publication.
- GitHub commits should have clear, meaningful messages.

## 9. Responsibilities

### Technology & Digital Systems Department

- Maintains discovery and data-management technology.
- Maintains the JSON publication structure.
- Implements data validation and publishing controls.
- Maintains website data integration in coordination with the website team.
- Ensures technical changes follow approved data-governance rules.

### Prosthetic Provider Network Team

- Identifies potential providers.
- Sources and reviews provider information.
- Supports verification and provider follow-up.
- Reviews service classifications and provider details.
- Recommends records for approval and publication.

### Authorised MAF reviewers and leadership

- Oversee verification and publication decisions.
- Resolve escalated data-quality or governance issues.
- Approve changes to the controlled taxonomy where required.

## 10. Future Development

The wider MAF Access Navigator and directory may progressively support:

- SharePoint-based provider record management.
- Structured human-review and approval workflows.
- Automated data-quality and duplicate checks.
- Controlled publication of approved records to GitHub.
- Provider reverification and update reminders.
- Country and regional coverage monitoring.
- Provider profile pages and expanded website search.
- Accessible and multilingual directory experiences.
- Reporting on provider coverage and directory development.

These are development objectives, not claims that all features
are currently available.

## 11. Ownership

**Managed by:** Malcolms Anatomy Foundation (MAF)

**Department:** Technology & Digital Systems Department

**Website:** https://malcolmsanatomy.com.ng

**MAF's mission for this directory:** Improving access to assistive
technology across Africa.
