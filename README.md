# 📝 Notes App - Full-Stack Notes Application

A modern, feature-rich notes application built with Firebase Authentication, Supabase backend, and file attachments support. Deploy to Render with premium subscription features.

![Notes App](https://img.shields.io/badge/Node.js-18+-green) ![Firebase](https://img.shields.io/badge/Firebase-Authentication-orange) ![Supabase](https://img.shields.io/badge/Supabase-Database-green) ![Render](https://img.shields.io/badge/Render-Deployment-blue)

## ✨ Features

- 🔐 **Google Sign-In Authentication** via Firebase
- 📝 **Rich Text Notes** with real-time saving
- 🔍 **Full-Text Search** across all notes
- 📎 **File Attachments** (images, videos, PDFs, documents)
- 💾 **Cloud Storage** with Supabase
- ⭐ **Premium Subscriptions** via DodoPayments
- 📊 **Google Analytics** integration
- 📱 **Responsive Design** for all devices
- 🚀 **One-Click Deployment** to Render

## 🏗️ Architecture

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js with Express.js
- **Authentication**: Firebase Auth (Google Sign-In)
- **Database**: Supabase (PostgreSQL)
- **File Storage**: Supabase Storage
- **Payments**: DodoPayments API
- **Analytics**: Google Analytics 4
- **Deployment**: Render.com

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ installed
- Firebase account
- Supabase account
- GitHub account
- Render account (for deployment)

## 📋 Complete Deployment Guide

### Phase 1: Firebase Setup

#### 1.1 Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **"Add project"** → Enter project name: `my-notes-app`
3. Disable Google Analytics for now
4. Click **"Create project"**

#### 1.2 Enable Google Authentication
1. Go to **Authentication** → **Get started**
2. Click **"Sign-in method"** → **"Google"**
3. Toggle **"Enable"** → Enter support email
4. Click **"Save"**

#### 1.3 Get Firebase Credentials
1. Click the **Web icon** (`</>`) in project overview
2. Register app: `notes-web-app`
3. **COPY AND SAVE** these credentials:
   ```
   apiKey: "AIza..."
   authDomain: "xxx.firebaseapp.com"
   projectId: "xxx"
   storageBucket: "xxx.appspot.com"
   messagingSenderId: "123..."
   appId: "1:123..."
   ```

### Phase 2: Supabase Setup

#### 2.1 Create Supabase Project
1. Go to [Supabase](https://supabase.com/)
2. Click **"Start your project"**
3. Create organization (if needed)
4. Fill in:
   - **Name**: `notes-app-db`
   - **Database Password**: Create strong password and **SAVE IT**
   - **Region**: Choose closest to your users
5. Click **"Create new project"** (takes 1-2 minutes)

#### 2.2 Get Supabase Credentials
1. Go to **Settings** → **API**
2. **COPY AND SAVE**:
   - **Project URL**: `https://xxxxx.supabase.co`
   - **anon public key**: `eyJhbGc...` (long key)
   - **service_role key**: `eyJhbGc...` (keep this SECRET)

#### 2.3 Create Database Tables
Go to **SQL Editor** → **New query** → Run these scripts:

**Script 1 - Notes Table:**
```sql
-- Create notes table
CREATE TABLE IF NOT EXISTS notes (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id TEXT NOT NULL,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create indexes
CREATE INDEX IF NOT EXISTS idx_notes_created_at ON notes(created_at DESC);
CREATE INDEX IF NOT EXISTS idx_notes_updated_at ON notes(updated_at DESC);
CREATE INDEX IF NOT EXISTS idx_notes_user_id ON notes(user_id);

-- Enable RLS
ALTER TABLE notes ENABLE ROW LEVEL SECURITY;

-- Create policy
CREATE POLICY "Allow all operations for Firebase auth" ON notes
    FOR ALL USING (true) WITH CHECK (true);

-- Create update trigger function
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

-- Create trigger
CREATE TRIGGER update_notes_updated_at 
    BEFORE UPDATE ON notes 
    FOR EACH ROW 
    EXECUTE FUNCTION update_updated_at_column();
```

**Script 2 - User Subscriptions Table:**
```sql
CREATE TABLE IF NOT EXISTS user_subscriptions (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id TEXT NOT NULL UNIQUE,
    user_email TEXT NOT NULL,
    is_premium BOOLEAN DEFAULT FALSE,
    subscription_id TEXT,
    payment_id TEXT,
    subscription_status TEXT DEFAULT 'inactive',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_user_subscriptions_user_id ON user_subscriptions(user_id);
CREATE INDEX IF NOT EXISTS idx_user_subscriptions_user_email ON user_subscriptions(user_email);

ALTER TABLE user_subscriptions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Allow all operations for Firebase auth" ON user_subscriptions
    FOR ALL USING (true) WITH CHECK (true);

CREATE TRIGGER update_user_subscriptions_updated_at 
    BEFORE UPDATE ON user_subscriptions 
    FOR EACH ROW 
    EXECUTE FUNCTION update_updated_at_column();
```

**Script 3 - File Attachments Table:**
```sql
CREATE TABLE IF NOT EXISTS file_attachments (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    note_id UUID NOT NULL REFERENCES notes(id) ON DELETE CASCADE,
    user_id TEXT NOT NULL,
    file_name TEXT NOT NULL,
    file_size BIGINT NOT NULL,
    file_type TEXT NOT NULL,
    storage_path TEXT NOT NULL,
    storage_bucket TEXT NOT NULL DEFAULT 'note-attachments',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_file_attachments_note_id ON file_attachments(note_id);
CREATE INDEX IF NOT EXISTS idx_file_attachments_user_id ON file_attachments(user_id);
CREATE INDEX IF NOT EXISTS idx_file_attachments_created_at ON file_attachments(created_at DESC);

ALTER TABLE file_attachments ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can manage their own file attachments" ON file_attachments
    FOR ALL USING (true) WITH CHECK (true);

CREATE OR REPLACE FUNCTION update_file_attachments_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_file_attachments_updated_at 
    BEFORE UPDATE ON file_attachments 
    FOR EACH ROW 
    EXECUTE FUNCTION update_file_attachments_updated_at_column();
```

#### 2.4 Create Storage Bucket
1. Go to **Storage** → **Create a new bucket**
2. **Bucket name**: `note-attachments`
3. **Public bucket**: Toggle OFF (keep private)
4. **File size limit**: `52428800` (50MB)
5. Click **"Create bucket"**

#### 2.5 Configure Storage Policies
1. Click on `note-attachments` bucket → **Policies** tab
2. Create these policies:

**Policy 1 - Allow Upload:**
```sql
CREATE POLICY "Allow authenticated uploads"
ON storage.objects FOR INSERT
TO public
WITH CHECK (bucket_id = 'note-attachments');
```

**Policy 2 - Allow Read:**
```sql
CREATE POLICY "Allow authenticated reads"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'note-attachments');
```

**Policy 3 - Allow Delete:**
```sql
CREATE POLICY "Allow authenticated deletes"
ON storage.objects FOR DELETE
TO public
USING (bucket_id = 'note-attachments');
```

### Phase 3: Local Development Setup

#### 3.1 Clone Repository
```bash
git clone https://github.com/Harryphied/notessapp.git
cd notessapp
```

#### 3.2 Install Dependencies
```bash
npm install
```

#### 3.3 Create Environment File
Create `.env` file in project root:
```env
# Supabase Configuration
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_ANON_KEY=eyJhbGc...your-anon-key...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...your-service-role-key...

# Firebase Configuration
FIREBASE_API_KEY=AIza...your-api-key...
FIREBASE_AUTH_DOMAIN=xxx.firebaseapp.com
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_STORAGE_BUCKET=xxx.appspot.com
FIREBASE_MESSAGING_SENDER_ID=123456789
FIREBASE_APP_ID=1:123456789:web:abc123

# Google Analytics (Optional)
GA_MEASUREMENT_ID=

# DodoPayments (Optional - for premium features)
DODO_PAYMENTS_API_KEY=
PRODUCT_ID=
DODO_WEBHOOK_SECRET=

# Server Port
PORT=3000
```

#### 3.4 Run Locally
```bash
npm start
```
Visit: `http://localhost:3000`

### Phase 4: Deploy to Render

#### 4.1 Create Render Account
1. Go to [Render](https://render.com/)
2. Sign up with **GitHub** (recommended)
3. Authorize Render to access your repositories

#### 4.2 Create Web Service
1. Click **"New +"** → **"Web Service"**
2. Connect your GitHub repository: `Harryphied/notessapp`
3. Configure settings:

| Setting | Value |
|---------|-------|
| **Name** | `my-notes-app` |
| **Region** | Choose closest to your users |
| **Branch** | `main` |
| **Root Directory** | Leave empty |
| **Runtime** | `Node` |
| **Build Command** | `npm install` |
| **Start Command** | `npm start` |
| **Instance Type** | **Free** (or paid for better performance) |

#### 4.3 Add Environment Variables
Add these in Render dashboard → **Environment**:

```
SUPABASE_URL = https://xxxxx.supabase.co
SUPABASE_ANON_KEY = eyJhbGc...your-anon-key...
SUPABASE_SERVICE_ROLE_KEY = eyJhbGc...your-service-role-key...
FIREBASE_API_KEY = AIza...your-api-key...
FIREBASE_AUTH_DOMAIN = xxx.firebaseapp.com
FIREBASE_PROJECT_ID = your-project-id
FIREBASE_STORAGE_BUCKET = xxx.appspot.com
FIREBASE_MESSAGING_SENDER_ID = 123456789
FIREBASE_APP_ID = 1:123456789:web:abc123
PORT = 10000
```

**⚠️ IMPORTANT**: Make sure the environment variable names are EXACTLY as shown above. The error "SUPABASE_URL and SUPABASE_KEY must be set" usually means you have the wrong variable name. It should be `SUPABASE_ANON_KEY`, not `SUPABASE_KEY`.

#### 4.4 Deploy
1. Click **"Create Web Service"**
2. Wait for deployment (2-5 minutes)
3. Your app will be live at: `https://my-notes-app.onrender.com`

### Phase 5: Configure Firebase for Production

#### 5.1 Add Authorized Domain
1. Go to **Firebase Console** → **Authentication** → **Settings**
2. Click **"Add domain"**
3. Add your Render URL: `my-notes-app.onrender.com` (without https://)
4. Click **"Add"**

### Phase 6: Optional - Google Analytics

#### 6.1 Create GA4 Property
1. Go to [Google Analytics](https://analytics.google.com/)
2. Create new property
3. Get **Measurement ID** (format: `G-XXXXXXXXXX`)

#### 6.2 Add to Render
Add environment variable in Render:
```
GA_MEASUREMENT_ID = G-XXXXXXXXXX
```

### Phase 7: Optional - Premium Payments

#### 7.1 Setup DodoPayments
1. Go to [DodoPayments](https://dodopayments.com/)
2. Create account and project
3. Get API keys and create product

#### 7.2 Add to Render
Add these environment variables:
```
DODO_PAYMENTS_API_KEY = your-api-key
PRODUCT_ID = your-product-id
DODO_WEBHOOK_SECRET = your-webhook-secret
```

## 🧪 Testing Your Application

1. Open your Render URL: `https://my-notes-app.onrender.com`
2. Click **"Sign in with Google"**
3. Authorize the application
4. Create a test note
5. Try uploading a file attachment
6. Test the search functionality
7. Verify everything works correctly

## 🔧 Troubleshooting

### Common Issues

**"SUPABASE_URL and SUPABASE_KEY must be set" error:**
- **MOST COMMON FIX**: Check that your environment variable is named `SUPABASE_ANON_KEY` (not `SUPABASE_KEY`)
- Verify all Supabase environment variables are set in Render:
  - `SUPABASE_URL` = your Supabase project URL
  - `SUPABASE_ANON_KEY` = your Supabase anon public key
  - `SUPABASE_SERVICE_ROLE_KEY` = your Supabase service role key
- Make sure there are no extra spaces or quotes around the values
- Redeploy the service after adding/changing environment variables

**"Firebase not initialized" error:**
- Check all Firebase environment variables are set in Render
- Verify Firebase project configuration
- Redeploy the service

**Notes not saving:**
- Check Supabase tables are created correctly
- Verify RLS policies allow all operations
- Check Render logs for database errors

**File uploads failing:**
- Verify `note-attachments` bucket exists in Supabase
- Check storage policies are configured
- Ensure `SUPABASE_SERVICE_ROLE_KEY` is set

**Authentication issues:**
- Verify Firebase authorized domains include your Render URL
- Check Firebase project settings
- Ensure all Firebase environment variables are correct

### Viewing Logs
- Go to Render dashboard → Your service → **Logs** tab
- Check for error messages and debug information

## 📁 Project Structure

```
notessapp/
├── index.html              # Main HTML file
├── script.js              # Frontend JavaScript
├── styles.css             # CSS styles
├── server.js              # Express.js server
├── package.json           # Node.js dependencies
├── supabase-config.js     # Supabase configuration
├── ga-config.js          # Google Analytics config
├── database-schema.sql    # Database setup scripts
├── user-subscription-schema.sql
├── add-file-attachments.sql
├── fix-rls-policy.sql
├── fix-storage-rls-policies.sql
├── migration-add-user-id.sql
├── setup-storage-bucket.md
├── GOOGLE_ANALYTICS_SETUP.md
└── README.md              # This file
```

## 🚀 Features Overview

### Authentication
- Google Sign-In via Firebase
- Secure user sessions
- Automatic token refresh

### Notes Management
- Create, edit, delete notes
- Real-time auto-save
- Rich text editing
- Full-text search

### File Attachments
- Upload images, videos, PDFs, documents
- Preview media files
- Download attachments
- 50MB file size limit

### Premium Features
- Subscription management
- Payment processing
- Premium user indicators

### Analytics
- User behavior tracking
- Custom event tracking
- Page view analytics

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues:

1. Check the troubleshooting section above
2. Review Render logs for error messages
3. Verify all environment variables are set correctly
4. Ensure all database tables and policies are created
5. Check Firebase and Supabase configurations

## 🎉 Success!

Once deployed, your Notes App will be available at your Render URL with:
- ✅ Google Authentication
- ✅ Cloud database storage
- ✅ File attachment support
- ✅ Premium subscription features
- ✅ Analytics tracking
- ✅ Responsive design

Enjoy your new Notes App! 🚀

---

**Made with ❤️ using Firebase, Supabase, and Render**
