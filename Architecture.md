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
We've modeled the database schema of the TracEX project in the following class diagram.

![TracEX Database Schema](https://github.com/bptlab/TracEX/assets/116184086/be44d556-2b85-4420-861e-00c94475786e)

The main components of the database schema are:
- `Patient Journey`: It has a unique `name` and a field called `patient_journey` that stores the content of a patient journey in string representation. It has a foreign key relationship to a variable number of traces that allows for extracting multiple traces from one journey and comparing them.
- `Trace`: Is a collection of `Event` objects. It has a foreign key relationship to a variable number of events and to exactly one patient journey and one cohort. The side effect of referencing one trace with one cohort is that one trace resembles one pipeline execution, as the cohort information get extracted during the execution.
- `Event`: Is one row in the resulting trace. It has attributes such as `activity`, `event_type`, `start`, `end` and `duration` time information and a `location` where the event occurred. These attributes get extracted from the patient journey by the respective modules.
- `Cohort`: Stores information about one patient from one pipeline execution. It has the attributes `age`, `sex`, `origin`, `condition` and `preexisting_condition`.
- `Prompt`: Stores prompts in the database which are used for the different execution steps of the pipeline inside the modules. This allows the user to change the prompts without looking into the source code.

The database can be accessed through the Django admin view.
