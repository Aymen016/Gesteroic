# Architecture

Gesteroic is a server-rendered Flask app for learning Pakistan Sign Language. Students take courses made of video lectures and quizzes, teachers create content, and admins manage users.

```mermaid
flowchart LR
    B[Browser<br/>Jinja templates, static assets] -->|HTTP, session cookie| F[Flask app<br/>main.py]
    F --> M[(MongoDB<br/>users, teachers, students, admins,<br/>courses, lectures, assessments,<br/>progress, enrollments)]
    F --> U[static/uploads<br/>profile pictures]
    F --> C[certificates/<br/>generated PNGs]
    F -.->|embeds| Y[YouTube<br/>lecture videos]
    P[PIC.png template] --> F
```

## Components

| Part | Where | Notes |
|---|---|---|
| Web app | `main.py` | About 30 routes: signup and login for three roles (student, teacher, admin), courses, lectures, quizzes, progress, certificates. |
| Templates | `templates/` | One template per page, rendered with Jinja. |
| Data | MongoDB | One database `gesteroic` with a collection per entity. `MONGO_URI` and `SECRET_KEY` come from the environment. |
| Lecture video | YouTube | Lectures store a YouTube URL. The app extracts the video ID and embeds it. Videos are not stored in MongoDB. |
| Certificates | `view_certificate` route | Draws the student's name on a template image with Pillow and saves a PNG. |
| Local run | `docker-compose.yml` | The web app plus a MongoDB container. |

## Known gaps

- Sessions are Flask cookie sessions. There is no CSRF protection and no role-based route guard beyond checking the session in each view. A shared decorator would be the first fix.
- Uploaded profile pictures and generated certificates are written to local disk, so they do not survive a redeploy without a volume (compose provides one).
- There are no automated tests. CI only compiles the code and builds the Docker image.
- There is no live deployment yet.

See `docs/adr/` for why the main choices were made.
