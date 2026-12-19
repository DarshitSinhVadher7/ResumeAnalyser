# ResumeAnalyser API

ResumeAnalyser API is a Node.js/Express backend for resume upload, analysis, storage, user authentication, and resume statistics. It supports PDF and DOC/DOCX resume processing, Gemini-based analysis, Google Drive uploads, JWT authentication, MongoDB persistence, and Swagger API documentation.

## Features

- User signup, login, logout, Google login, profile management, and token verification
- Resume upload and analysis
- PDF and DOCX text extraction
- Gemini-powered resume analysis and job suggestions
- Resume file upload to Google Drive
- Resume records and statistics in MongoDB
- Interactive API documentation with Swagger

## Tech Stack

- Node.js 20+
- Express
- MongoDB and Mongoose
- JWT authentication
- Google Gemini
- Google Drive API
- Multer
- pdf-parse and Mammoth
- Swagger UI

## How It Works

1. A user signs up or logs in and receives a JWT.
2. The resume endpoint accepts a PDF or DOCX through `multipart/form-data`.
3. Resume text is extracted with `pdf-parse` or Mammoth.
4. The extracted text is sent to Gemini for analysis.
5. The resume file is uploaded to Google Drive.
6. The analysis and Drive file link are stored in MongoDB.
7. User and resume endpoints expose profile data and statistics.

## Project Structure

```text
ResumeAnalyser/
├── app.js                  # Express application entry point
├── package.json            # Scripts and dependencies
├── src/
│   ├── config/             # Database and Swagger configuration
│   ├── controllers/        # Route business logic
│   ├── middleware/         # Authentication middleware
│   ├── models/             # Mongoose models
│   ├── routes/             # Express route definitions
│   └── utils/              # Resume analysis and Google Drive helpers
└── README.md
```

## Prerequisites

- Node.js 20.18.0 or newer
- npm
- Access to MongoDB
- A Google Gemini API key
- A Google service account with access to Google Drive
- A Google Drive folder ID

## Installation

```bash
npm install
```

## Configuration

Create a `.env` file in the project root:

```env
PORT=7777
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_DRIVE_FOLDER_ID=your_google_drive_folder_id
```

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP port; defaults to `7777` |
| `GEMINI_API_KEY` | API key used by Gemini resume analysis |
| `GOOGLE_DRIVE_FOLDER_ID` | Destination Google Drive folder ID |

Place the Google service account JSON key in the project root as:

```text
service-account.json
```

The Google Drive integration loads this file directly and expects the service account to have access to the configured Drive folder.

MongoDB connection settings are currently configured in `src/config/database.js`. Update that file for the MongoDB deployment you want to use. Do not commit database credentials or service-account keys to source control.

## Running the Project

Development mode:

```bash
npm run dev
```

Direct Node.js mode:

```bash
node app.js
```

The API starts on `http://localhost:7777` by default.

> Note: the current `npm start` script points to `index.js`, which is not included in the repository. Use `npm run dev` or `node app.js` until the start script is updated to `nodemon app.js` or `node app.js`.

## API Documentation

Once the server is running, open:

```text
http://localhost:7777/api-docs
```

Health check:

```text
http://localhost:7777/ping
```

The ping endpoint should return:

```text
pong
```

## Main Routes

| Method | Route | Description |
| --- | --- | --- |
| POST | `/signup` | Register a user |
| POST | `/login` | Log in and receive a token |
| POST | `/googlelogin` | Google login/signup |
| GET | `/logout` | Log out |
| GET | `/user/profile` | Get the authenticated user's profile |
| PUT | `/user/update-profile` | Update the authenticated user's profile |
| GET | `/user/verify-token` | Verify a bearer token |
| POST | `/resume/analyse` | Upload and analyze a resume |
| GET | `/resume/stats` | Get resume statistics |
| GET | `/resume/all` | Get resume records |

Protected routes require a bearer token:

```text
Authorization: Bearer <token>
```

### Authentication Examples

Signup:

```bash
curl -X POST http://localhost:7777/signup \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "emailId": "john@example.com",
    "password": "your-password"
  }'
```

Login:

```bash
curl -X POST http://localhost:7777/login \
  -H "Content-Type: application/json" \
  -d '{
    "emailId": "john@example.com",
    "password": "your-password"
  }'
```

Profile:

```bash
curl http://localhost:7777/user/profile \
  -H "Authorization: Bearer <token>"
```

## Resume Upload

Send `resume/analyse` as `multipart/form-data` with a `resume` file field. An optional `jobDescription` field can be included.

Example:

```bash
curl -X POST http://localhost:7777/resume/analyse \
  -H "Authorization: Bearer <token>" \
  -F "resume=@/path/to/resume.pdf" \
  -F "jobDescription=Backend developer with Node.js experience"
```

## CORS

The API allows requests from:

- `http://localhost:5173`
- `https://resumify-client.vercel.app`

Additional origins can be added to the CORS allowlist in `app.js`.

## Troubleshooting

### `npm start` does not work

The current `start` script points to `index.js`, while this repository's entry point is `app.js`. Use `npm run dev` or `node app.js`, or update the script in `package.json`.

### Database connection fails

- Confirm MongoDB is reachable.
- Confirm the connection string in `src/config/database.js` is valid.
- Check network, IP allowlist, username, password, and database name settings.

### Google Drive upload fails

- Confirm `service-account.json` exists in the project root.
- Confirm `GOOGLE_DRIVE_FOLDER_ID` is set.
- Share the destination folder with the service account email.
- Confirm the Drive API is enabled and the service account has sufficient folder access.

### Gemini analysis fails

- Confirm `GEMINI_API_KEY` is set.
- Confirm the key is valid and enabled for the configured model.
- Confirm the service account/network environment can reach the API.

### Unsupported resume format

The resume analyzer accepts PDF and DOCX files. Uploads of other formats should be converted before analysis.

## Known Repository Considerations

- MongoDB and JWT settings should be environment-configurable rather than hardcoded.
- The Google Drive integration currently expects `service-account.json` in the project root.
- The repository does not currently include automated tests.
- `npm test` is a placeholder and currently exits with an error.
- The README documents the expected project setup; runtime success depends on valid MongoDB, Gemini, and Google Drive configuration.

## Security Notes

- Keep database credentials, JWT secrets, Gemini keys, and Google service account JSON outside source control.
- Rotate any credentials that have already been committed or shared.
- The current implementation includes environment/service-specific configuration in source files; review these settings before deploying publicly.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Open a pull request with a clear description.
