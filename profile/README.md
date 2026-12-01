<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="MedNova: Parkinson's symptoms, tracked through the whole day. A smartwatch, a patient app and a portal for the care team, with the portal's symptom timeline and the app's medicines screen">
</picture>

<p align="center">
  <a href="#the-care-portal"><b>Care portal</b></a> ·
  <a href="#the-patient-app"><b>Patient app</b></a> ·
  <a href="#how-it-works"><b>How it works</b></a> ·
  <a href="#demo"><b>Demo</b></a> ·
  <a href="#repositories"><b>Repositories</b></a>
</p>

Parkinson's changes hour by hour. A dose wears off before the next one, dyskinesia peaks after it, tremor comes and goes. A clinic visit sees one of those hours.

**MedNova** watches the rest. The patient wears a smartwatch and answers a one-tap check-in now and then. A model reads every 10 seconds of wrist movement and estimates OFF time, dyskinesia, tremor and sleep. The care team sees the whole day in a portal, with each patient's doses beside it, and can adjust care between visits.

| For patients | For care teams | Under the hood |
|---|---|---|
| A watch that records on its own, all day | Each patient's day on one timeline, from the whole day down to single 10-second windows | A model trained on wrist data from people with Parkinson's at home |
| Dose reminders, a check-in each hour, messages | Flags for who needs review: more OFF time, missed doses, a watch not worn | Scoring at each patient's pace, or every minute in Live mode |
| Appointments and call-backs with the care team | Visits, notes and the motor exam beside the watch's numbers | Drift checks every night, and retraining when the model falls behind |

## The care portal

The patient list puts who needs review first. Each patient opens on an overview to read before the visit: OFF time, dyskinesia, dose adherence and wear time against their first week, their medicines now, and the last visit's plan.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/shot-overview-dark.png">
  <img src="assets/shot-overview-light.png" alt="The care portal: the patient list with who is due today and who needs review, and Maria Alvarez's overview with daily OFF time up 1.3 hours since her first week">
</picture>

The **symptom timeline** shows the day the watch saw: tremor with the range of the model's estimates, dyskinesia likelihood, each dose and each check-in. Scroll or pinch to zoom from the whole day down to the model's single 10-second windows.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/shot-timeline-dark.png">
  <img src="assets/shot-timeline-light.png" alt="The symptom timeline zoomed in on an afternoon: tremor rising before each dose and falling after it, with dyskinesia likelihood below">
</picture>

## The patient app

**CareLoop** asks little of the patient. The watch records by itself; the app reminds them of each dose, asks how their movement was in the last hour, and keeps them in touch with their care team.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/phones-dark.png">
  <img src="assets/phones-light.png" alt="Four screens of the CareLoop app: the hourly movement check-in, the day's doses as a ring, the daily check-in questions, and appointments with the care team">
</picture>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.png">
  <img src="assets/flow-light.png" alt="The product: the watch records movement, the patient app sends it, the Backend stores it and schedules scoring, the inference engine scores every 10-second window, and the care portal shows the day. The model's lifecycle: data pipeline, training, release, monitoring, retraining, and back to training">
</picture>

Everything runs on Google Cloud, set up with Terraform and released through GitHub Actions. A new model reaches patients only after it passes its gates, and the last one is a click away if it doesn't hold up.

## Demo

<a href="#demo">
  <img src="assets/video.png" alt="Product demo video, coming soon">
</a>

## Repositories

| Repository | What it is | Built with |
|---|---|---|
| [**Careportal**](https://github.com/MLOps-Northeastern-University/Careportal) | The web portal for neurologists, nurses and clinic admins | React, TypeScript, ECharts, Firebase Hosting |
| [**AndroidApp**](https://github.com/MLOps-Northeastern-University/AndroidApp) | CareLoop, the patient app, and its Wear OS watch app | Java, Wear OS |
| [**Backend**](https://github.com/MLOps-Northeastern-University/Backend) | The API: patients, watch data, scoring, messages, visits | Python, FastAPI, PostgreSQL, Cloud Run |
| [**MLModel**](https://github.com/MLOps-Northeastern-University/MLModel) | The data and model pipelines, and the inference engine | Python, PyTorch, Airflow, DVC, MLflow, Terraform |

## Team

Ayush Varma · Dhruv Puri · Sam Selvaraj · Shaikh Basim Mushtaque Ahmed · Tejaswini Sarikonda

<sub>MedNova is a course project for MLOps at Northeastern University. The model is trained on the public <a href="https://osf.io/5xvwn/">COPS dataset</a>; every patient in these screenshots is synthetic. It is not a medical device.</sub>
