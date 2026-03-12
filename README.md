# Document Page Counter

A simple web application that allows users to upload PDF documents and automatically displays the page count.

## Features

✨ **Easy Upload**: Click or drag-and-drop to upload PDF files
📊 **Instant Page Count**: Get the page count instantly after upload
📱 **Responsive Design**: Works on desktop and mobile devices
⚡ **Fast Processing**: Quick file processing and response

## Tech Stack

- **Backend**: Node.js + Express.js
- **Frontend**: HTML5 + CSS3 + Vanilla JavaScript
- **PDF Processing**: pdf-parse

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Danish027/server-testing-demo.git
cd server-testing-demo
```

2. Install dependencies:
```bash
npm install
```

3. Create uploads directory:
```bash
mkdir uploads
```

## Usage

1. Start the server:
```bash
npm start
```

2. Open your browser and navigate to:
```
http://localhost:3000
```

3. Upload a PDF file and get the page count instantly!

## Development

For development with auto-reload:
```bash
npm run dev
```

## API Endpoints

### POST /api/upload

Upload a PDF file and get the page count.

**Request:**
- Method: POST
- Content-Type: multipart/form-data
- Body: Form data with file field containing the PDF

**Response:**
```json
{
  "fileName": "document.pdf",
  "pageCount": 42,
  "fileSize": 1048576
}
```

**Error Response:**
```json
{
  "error": "Error message"
}
```

## Error Handling

- Only PDF files are accepted
- Files are automatically deleted after processing
- Proper error messages for failed uploads

## License

MIT