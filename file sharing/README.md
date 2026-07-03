# Cloud-Based Secure File Sharing System (SecurShare)

SecurShare is a production-ready, secure cloud-based file sharing platform. Users can upload files up to 50MB, optionally protect them with access control passwords, and receive secure, temporary sharing links. All shared files automatically expire and are purged from both AWS S3 storage and the database after 24 hours.

## Features

- **🛡️ Secure Encrypted Storage**: Direct memory streaming to AWS S3—no files written to backend local disk.
- **🔒 Password Protection**: Optional password protection for uploads (hashed with bcryptjs on the server).
- **⏱️ Auto-Purge Scheduler**: A background worker scans and deletes expired files from AWS S3 and MongoDB automatically every 10 minutes.
- **📊 Real-time Upload Tracker**: High-performance UI showing uploading percentage progress using Axios stream hooks.
- **⌛ Dynamic Expiry Countdown**: Displays ticking remaining time (hours/minutes/seconds) on file retrieval screens.
- **📈 Download Tracker**: Analytics dashboard showing current file download counts.
- **📂 Local Upload Registry**: Access historical shares from a dashboard stored in local storage.

---

## Directory Structure

```
file-sharing/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js          # MongoDB Mongoose connector
│   │   │   └── s3.js          # AWS S3 Client setup (SDK v3)
│   │   ├── controllers/
│   │   │   └── fileController.js # Upload, metadata retrieval, stream download logic
│   │   ├── cron/
│   │   │   └── cleanup.js     # Background expired file cleaner scheduler
│   │   ├── middlewares/
│   │   │   └── upload.js      # Multer memory storage & size limit config
│   │   ├── models/
│   │   │   └── File.js        # File metadata Mongoose Schema
│   │   ├── routes/
│   │   │   └── fileRoutes.js  # API Endpoint paths definitions
│   │   └── server.js          # Express application entrypoint
│   ├── .env.example           # Developer environment variables example
│   └── package.json           # Backend dependency configuration
│
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── DownloadPage.jsx # Secure download prompt with countdown
│   │   │   ├── FileUpload.jsx   # Drag & drop upload panel & history
│   │   │   └── Navbar.jsx       # Global header component
│   │   ├── App.css            # Custom CSS styling
│   │   ├── App.jsx            # Routing, alerts & portal settings
│   │   ├── index.css          # Baseline resets
│   │   └── main.jsx           # App bootstrap file
│   ├── index.html             # Web app header configurations
│   ├── package.json           # Frontend dependency config
│   └── vite.config.js         # Vite configuration settings
└── README.md                  # System setup & deployment manual
```

---

## Local Development Setup

### 1. Prerequisites
- **Node.js** (version 18 or above recommended)
- **MongoDB** (local installation or MongoDB Atlas cluster connection string)
- **AWS Account** with an S3 Bucket and active IAM credentials (`AWS_ACCESS_KEY_ID` & `AWS_SECRET_ACCESS_KEY`)

---

### 2. AWS S3 Bucket Configuration

To ensure secure uploading, private storage, and proper streaming functionality, set up your AWS S3 bucket with the following policies:

1. **Bucket Access**: Keep the bucket private (Block *all* public access). Our backend handles streaming, so clients do not access S3 directly.
2. **CORS Policy**: Add a CORS configuration to allow upload commands to reach the bucket:
   ```json
   [
       {
           "AllowedHeaders": [
               "*"
           ],
           "AllowedMethods": [
               "PUT",
               "POST",
               "GET",
               "DELETE"
           ],
           "AllowedOrigins": [
               "*"
           ],
           "ExposedHeaders": []
       }
   ]
   ```

---

### 3. Backend Setup

1. Open your terminal, change directory to the backend, and install packages:
   ```bash
   cd backend
   npm install
   ```
2. Copy the sample environment file:
   ```bash
   cp .env.example .env
   ```
3. Open `.env` and fill in your details:
   ```env
   PORT=5000
   NODE_ENV=development
   MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/securshare
   AWS_ACCESS_KEY_ID=your_access_key
   AWS_SECRET_ACCESS_KEY=your_secret_access_key
   AWS_REGION=us-east-1
   AWS_BUCKET_NAME=your_bucket_name
   FRONTEND_URL=http://localhost:5173
   ```
4. Start the backend development server (with automatic nodemon reload):
   ```bash
   npm run dev
   ```

---

### 4. Frontend Setup

1. Open a new terminal, navigate to the frontend folder, and install packages:
   ```bash
   cd frontend
   npm install
   ```
2. Create an environment configuration file:
   ```bash
   # Create file `.env` (or `.env.local` inside the frontend directory)
   VITE_API_URL=http://localhost:5000
   ```
3. Start the Vite React development server:
   ```bash
   npm run dev
   ```
4. Open your browser and navigate to the local link output by Vite (usually `http://localhost:5173`).

---

## API Documentation

### 1. Upload File
- **Endpoint**: `POST /api/files/upload`
- **Content-Type**: `multipart/form-data`
- **Request Body**:
  - `file`: Raw binary file to upload (Multer key).
  - `password`: *string (optional)*, key to secure the download.
- **Success Response (201 Created)**:
  ```json
  {
    "message": "File uploaded successfully",
    "file": {
      "uuid": "4f5e27a6-382c-47bc-ba91-032847d89ab1",
      "fileName": "project_report.pdf",
      "fileSize": 124560,
      "expiryDate": "2026-07-03T13:30:00.000Z",
      "isPasswordProtected": true
    }
  }
  ```

### 2. Get File Metadata
- **Endpoint**: `GET /api/files/:uuid`
- **Description**: Returns non-sensitive details needed to display retrieval pages (blocks S3 URL and password hashes).
- **Success Response (200 OK)**:
  ```json
  {
    "uuid": "4f5e27a6-382c-47bc-ba91-032847d89ab1",
    "fileName": "project_report.pdf",
    "fileSize": 124560,
    "mimeType": "application/pdf",
    "uploadDate": "2026-07-02T13:30:00.000Z",
    "expiryDate": "2026-07-03T13:30:00.000Z",
    "downloadCount": 4,
    "isPasswordProtected": true
  }
  ```
- **Error Responses**:
  - `404 Not Found`: Link is invalid.
  - `410 Gone`: Link has passed its 24-hour expiration window.

### 3. Secure File Download Stream
- **Endpoint**: `POST /api/files/download/:uuid`
- **Request Body**:
  - `password`: *string (required only if file is password-protected)*.
- **Description**: Streams the file binary directly. Sets `Content-Disposition` header to ensure the browser saves the file with its original filename.
- **Success Response (200 OK)**:
  - File binary stream payload.

---

## Production Deployment Guide

### Backend Deployment (AWS EC2 / Ubuntu Server)

1. **Launch instance**: Provision an AWS EC2 instance (Ubuntu 22.04 LTS recommended) and open security groups for ports `22` (SSH) and `80`/`443` (HTTP/HTTPS).
2. **Install Node.js & PM2**:
   ```bash
   sudo apt update
   sudo apt install -y nodejs npm
   sudo npm install -g pm2
   ```
3. **Cloning & Build**: Clone the repo, setup backend `.env` variables, and test:
   ```bash
   cd backend
   npm install --omit=dev
   ```
4. **Daemon Setup**: Run PM2 daemon to keep the server alive in background:
   ```bash
   pm2 start src/server.js --name securshare-api
   pm2 save
   pm2 startup
   ```
5. **Reverse Proxy (Nginx Setup)**: Install Nginx to map client traffic on port 80 to the Node app running on port 5000:
   ```bash
   sudo apt install -y nginx
   ```
   Modify `/etc/nginx/sites-available/default` using:
   ```nginx
   server {
       listen 80;
       server_name your_domain_or_ip;

       location / {
           proxy_pass http://localhost:5000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```
   Restart Nginx:
   ```bash
   sudo systemctl restart nginx
   ```

### Frontend Deployment (Netlify / Vercel)

Vite React is a Single Page Application (SPA). To prevent "404 page not found" errors when navigating directly to `/download/:uuid`, you must add rewrite configurations:

#### For Netlify:
Create a file named `_redirects` inside the `frontend/public/` directory (or the root output folder):
```text
/*    /index.html   200
```

#### For Vercel:
Create a `vercel.json` file in the `frontend/` root folder:
```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

#### Steps to deploy:
1. Connect your GitHub repository to Netlify or Vercel.
2. Select `frontend` as the base directory.
3. Configure Build Settings:
   - **Build Command**: `npm run build`
   - **Publish/Output Directory**: `dist`
4. Set Environment Variables:
   - `VITE_API_URL` = `https://your-backend-api-domain.com`
5. Click Deploy.

### MongoDB Atlas Setup
1. Create a free account on [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
2. Create a Shared Sandbox cluster (M0).
3. Under **Network Access**, add IP `0.0.0.0/log` to allow connections from your servers (e.g. EC2 and local).
4. Under **Database Access**, create a user account with read/write credentials.
5. Click **Connect** -> **Connect your application** to copy your Mongoose URI connection string and save it to the backend's `.env` configuration file.
