# First Flask API

A small Flask API with endpoints for retrieving and creating user data.

## Requirements

- Python 3
- Flask

## Setup

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install Flask:

```powershell
pip install flask
```

## Run the API

```powershell
python main.py
```

The API starts in debug mode at `http://127.0.0.1:5000`.

## Endpoints

### Get a user

```text
GET /get-user/<user_id>
```

Example:

```powershell
curl "http://127.0.0.1:5000/get-user/123"
```

Optional query parameter:

```text
extra=some-value
```

Example:

```powershell
curl "http://127.0.0.1:5000/get-user/123?extra=administrator"
```

### Create a user

```text
POST /create-user
```

Send a JSON request body:

```powershell
curl -X POST "http://127.0.0.1:5000/create-user" `
  -H "Content-Type: application/json" `
  -d '{"name":"Jane Doe","email":"jane.doe@example.com"}'
```

The endpoint returns the submitted JSON with status code `201 Created`.
