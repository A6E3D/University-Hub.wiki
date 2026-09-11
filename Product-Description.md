---
title: Product Description
---
## Section 1: Project Details

**Group Name:** [Your Group Name]

| Name | Email | NSID |
|------|-------|------|
| Mir Shabab Hasnat | pnh498@usask.ca | pnh498 |
| Borhan Uddin | hvr193@usask.ca | hvr193 |
| [Harris Massroor] | [bgl742@usask.ca] | [bgl742] |
| Muhammad Abeed Hassan | gva135@usask.ca | gva135 |


## Section 2: Description

**Product Description:** Trace is an AI-powered indoor lost-and-found system that helps
users locate misplaced items within a building. A user describes the lost item in text or
uploads a photo; the system searches recent footage from cameras placed throughout the
building (phones acting as cameras for the demo) using computer vision to detect matching
objects. The app then presents candidate sightings as photos, lets the user pick the correct
one, and generates walking directions to that location on a virtual indoor map.

**Need and Value:** Lost items in large buildings (labs, offices, campuses) are currently
recovered through manual, ad-hoc processes — checking with front desks, posting on bulletin
boards, or physically retracing steps. Trace automates detection and search using AI vision
models and vector similarity search, cutting recovery time and effort. Unlike generic
lost-and-found registries, Trace proactively identifies items directly from camera feeds
rather than relying on someone finding and reporting them.

**Stakeholders:** End users who lose items (students, staff, visitors) are the primary
stakeholders. Building administrators/facilities management have an interest in reduced
lost-and-found overhead and in privacy/compliance of camera footage. IT/security staff care
about data handling and system integration. Course instructors/evaluators are stakeholders
in an academic context. This stakeholder list and the specific needs, concerns, and requirements 
of each stakeholder group are preliminary and will be refined through discussions and interviews 
with real stakeholders during the requirements-gathering phase.These discussions will help us better 
understand user workflows, privacy concerns, accessibility needs, camera usage policies, and other 
practical requirements before finalizing the product scope and design.

**Technology Requirements:** The mobile frontend will be built with React Native, allowing
a single codebase for iOS and Android (phones also double as demo cameras). The backend will
be a FastAPI service handling requests, orchestrating the ML pipeline, and serving the API to
the frontend. Postgres will serve as the primary relational database for metadata (users,
items, locations), with Supabase providing authentication and simplifying Postgres hosting/
management. Indoor mapping and navigation will use the MappedIn API to render the virtual
building map and generate turn-by-turn directions to a matched item's location. The vision
pipeline will use OpenCV for motion-gated frame capture, SAM for object segmentation, and AI
embedding models (e.g. DINOv3/SigLIP 2) for image and text similarity search, backed by a
vector database (e.g. Qdrant) to match lost-item descriptions or photos against detected
objects.
