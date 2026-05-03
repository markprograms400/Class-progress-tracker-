# Class-progress-tracker-
A command-line Python Application for managing classes and tracking lesson progress. This tool allows you to create classes, add lessons, update lesson status, with all data stored locally using JSON. 

**Features**
- Add and manage multiple classes
- Add lessons to specific classes
- Update lesson status
- View all classes and their lessons
- Persistent storage using a local data.json file

**How it works**
- Classes are stored as keys in a dictionary
- Each class contains a list of lessons
- Each lesson is stored as a dictionary with:
  - Lesson name
  - Status
  - Date/Week
  
