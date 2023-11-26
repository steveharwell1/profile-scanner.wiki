# Knowledge Base


## Database Design
The Database is implemented in SQLite for its portability and for being packaged along with Python.
The following is the current schema used for our database.

### Profile
- ProfileKey (PK)
- LinkedInId TEXT
- StartDate TEXT
- EndDate TEXT
- LinkedInId TEXT
- IsAlum INTEGER
- FullName TEXT
- Location TEXT
- Connections TEXT

### Observation
- ObservationKey (PK)
- ProfileKey (FK)
- ObservationDate TEXT
- Action TEXT



