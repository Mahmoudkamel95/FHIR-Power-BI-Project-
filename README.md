# FHIR-Power-BI-Project-
🏥 From FHIR Data to a Real Healthcare Power BI Model

Designing a Clinical Analytics Dashboard the Right Way

FHIR is not just a data format — it’s a way healthcare systems think about data.
But the real challenge doesn’t start with FHIR itself…
It starts when you try to model it correctly inside Power BI.

This project focused on building a realistic healthcare Power BI model on top of clinical FHIR data — not flattening tables, not shortcuts, but a model that respects how medical data actually works.

🎯 The Real Challenge: Power BI Data Modeling

Once the data was extracted and prepared, the hardest part began:

1️⃣ Composite Keys Problem

In healthcare analytics, almost everything depends on:

Patient ID

Encounter ID

But Power BI:
❌ Does not support multi-column relationships
❌ Forces you to think differently about clinical joins

Solution:
I designed surrogate relationship keys (Patient–Encounter keys) to preserve visit-level accuracy without breaking the model.

2️⃣ Many-to-One & Many-to-Many Relationships

Real healthcare logic looks like this:

One patient → many encounters

One encounter → many diagnoses

One encounter → many labs, medications, procedures

Flattening this would destroy clinical meaning.

Solution:
✔ Built a hybrid star / snowflake model
✔ Used Encounters as the central fact table
✔ Connected Conditions, Observations, Medications, Procedures correctly
✔ Preserved granularity instead of forcing 1-to-1 relationships

3️⃣ Tables Without Encounter References

Some clinical resources (e.g. AllergyIntolerance) are:

Patient-level

Not tied to a specific visit

This creates duplication issues when analyzing visit-based metrics.

Solution:
✔ Modeled these tables at the patient dimension level
✔ Used them for longitudinal insights, not encounter KPIs
✔ Avoided false duplication in visit analytics

4️⃣ Observations ≠ Observations

In healthcare:

Vitals ≠ Labs
But both live inside the same FHIR resource.

Solution:
✔ Created classification logic to separate Vitals vs Labs
✔ Enabled meaningful clinical visuals
✔ Improved readability for non-technical healthcare users

📊 The Final Power BI Dashboard

The result is a multi-page clinical dashboard that includes:

Executive overview

Patient demographics

Encounter utilization

Labs & vitals analytics

Diagnoses & conditions

Medications & procedures

Immunizations & preventive care

Care plans & allergies

A complete Patient 360° view

This is not just reporting — it’s clinical decision-ready analytics.

🧠 Key Lesson

Power BI is powerful —
but in healthcare, data modeling matters more than visuals.

If the model is wrong:

KPIs lie

Trends mislead

Clinical trust is lost

This project was about doing it the hard but correct way.
