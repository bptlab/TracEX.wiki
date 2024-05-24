# Components Communication
We've modeled the communication of the TracEX project in the following FMC diagram.

![TracEX Architecture FMC](https://github.com/bptlab/TracEX/assets/116184086/5acfd2c6-94b9-4c16-ac4d-ea8d9f4437aa)

The main components in the communication are:
- User: Interacts with the system through a web browser.
- Django Frontend: Serves the user interface.
- Input: Collects user inputs as patient journeys and filters.
- Patient Journey Generator: Generates artificial patient journey data.
- Orchestrator: Central communication interface; coordinates requests and responses between modules and the front end.
- SQLite Database: Stores intermediate and final results, allowing for data retrieval and persistence.
- Modules: Perform specific tasks in the data processing pipeline, such as:
    - Preprocessor: Cleans and prepares data.
    - Activity Labeler: Identifies and labels activities.
    - Time Extractor: Extracts timestamps.
    - Event Type Classifier: Classifies event types.
    - Location Extractor: Extracts location data.
    - Metrics Analyzer: Analyzes metrics.
    - Cohort Tagger: Extracts patient information.
- OpenAI API: Provides an LLM interface for use in the modules.

# Modules
=> Klassendiagram Modules
=> Erklärung + Design enscheidung und welche Vorteile es bietet
## Current Modules
=> zu jedem unserer aktuelen Modules nen satz

## How to add new modules
=> kurz how to wie man das macht wo man was hinzufügen muss

# Database Scheme
=> Erklärung + Design enscheidung und welche Vorteile es bietet
