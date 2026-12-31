# APIs of this project

Base address: https://zealous-scorpion-137.convex.site

- `GET /api/office-run-1-bc7507/clinics` list (public)
- `GET /api/office-run-1-bc7507/doctors` list (public)
- `POST /api/office-run-1-bc7507/appointments` send, fields: patient*, phone*, email, doctor*, date*, time*
- `POST /api/office-run-1-bc7507/questions` send, fields: name*, email*, clinic, message*
- `POST /apimanage/office-run-1-bc7507` admin: list, add, edit, delete, status (needs the admin password)

The database and the code that serves these APIs are the office's API engine (Convex).
