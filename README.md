# EaseHR

A product design project for an employee and manager HR workspace, with a web interface and REST API integration.

**Primary focus:** UI/UX and product design for everyday HR workflows. The technical implementation below describes the repository, not an assertion of individual engineering ownership.

**[Live application](https://ease-hr.vercel.app/)**

## Features

| Employee workspace | Manager workspace |
| --- | --- |
| Registration and sign-in | Manager onboarding |
| Leave requests and status tracking | Employee directory and leave review |
| Clock-in, clock-out and attendance history | Shift creation and assignment |
| Profile management | Team dashboard |

## Architecture

```mermaid
flowchart TD
 E[Employee workspace] --> A[Shared API client]
 M[Manager workspace] --> A
 A --> T[Bearer token and request handling]
 T --> B[External HR REST API]
```

The frontend uses HTML, CSS and JavaScript with Axios for HTTP requests. The shared API module groups authentication, employee, leave, attendance and shift operations. It attaches bearer tokens, handles API errors and clears session data on unauthorized responses.

## Implementation highlights

- Separate employee and manager interfaces.
- Centralized API request handling and session storage.
- Form validation for required fields, passwords and leave dates.
- Leave approval and rejection requests, attendance actions and shift assignment.

## Run locally

Serve the repository with a local HTTP server, for example:

```bash
python -m http.server 8000
```

Open http://localhost:8000 and select a role. The API base URL is configured in `assets/api.js`. Authentication and data operations require the external backend to be available.

## Scope and limitations

This repository contains the frontend and API integration, not the backend implementation. The API client was inspected, but live authentication, endpoint behavior and performance were not independently tested. Client-side role checks do not establish server-side authorization. Before production use, review browser token storage, request logging (which may expose credentials or tokens), and backend access controls.

## Further documentation

- [Quick start](QUICK_START.md)
- [API integration guide](API_INTEGRATION_GUIDE.md)
- [Implementation details](IMPLEMENTATION_DETAILS.md)
- [Implementation status](IMPLEMENTATION_STATUS.md)
- [Changelog](CHANGELOG.md)

