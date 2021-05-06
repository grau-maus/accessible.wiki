# `API-Routes`
This web app uses the following API routes 

### (As an admin user)
### `/api/users`
- `GET/POST/PATCH/DELETE /api/users`
- `GET /api/users/<int:user_id>`

### (As a non-admin user)
### `/api/tasks`
- `GET/POST/PATCH/DELETE /api/tasks`
- `GET /api/tasks/<int:task_id>`
- `GET /api/tasks/all`

### (As a non-admin user)
### `/api/patients`
- `GET/POST/PATCH/DELETE /api/patients`
- `GET /api/patients/<int:patient_id>`

### (As a non-admin user)
### `/api/insurances`
- `GET/POST/PATCH/DELETE /api/insurances`
- `GET /api/insurances/<int:insurance_id>`

### (As a non-admin user)
### `/api/physicians`
- `GET/POST/PATCH/DELETE /api/physicians`
- `GET /api/physicians/<int:physician_id>`