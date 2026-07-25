# Call Backup

## Project Overview

Call Backup is a production-ready Android application that automatically backs up a user's call recordings to a user-selected folder in their own Google Drive.

The application is designed to be reliable, battery-efficient, interruption-resistant, and easy to use.

The application never modifies or deletes local recordings. It acts only as a secure backup solution.

---

# Technology Stack

- Language: Kotlin
- UI: Jetpack Compose
- Material Design 3
- Architecture: Clean Architecture
- MVVM
- Repository Pattern
- Dependency Injection: Hilt
- Local Database: Room
- Preferences: DataStore
- Background Tasks: WorkManager
- Long Running Uploads: Foreground Service
- Authentication: Google Identity Services
- Cloud Storage: Google Drive REST API
- Networking: Retrofit + OkHttp
- Concurrency: Kotlin Coroutines + Flow
- Logging: Timber

Minimum SDK: 26

Target SDK: Latest Stable Android SDK

---

# Application Flow

## First Launch

1. Splash Screen
2. Welcome Screen
3. Google Sign-In
4. Google Drive Folder Selection
5. Recording Folder Selection (Storage Access Framework)
6. Save Permissions
7. Dashboard

Setup should occur only once unless changed by the user.

---

# Dashboard

Display:

- Google Account
- Google Drive Folder
- Recording Folder
- Uploaded Recordings
- Pending Uploads
- Failed Uploads
- Queue Count
- Current Upload
- Upload Progress
- Upload Speed
- Estimated Time Remaining
- Network Status
- Last Upload Time

Buttons:

- Start Upload
- Stop Upload
- Upload Now
- History
- Settings

---

# Upload Modes

Support all upload modes.

## Automatic Upload

Automatically detect new recordings and upload them.

## Scheduled Upload

Support intervals:

- 15 Minutes
- 30 Minutes
- 1 Hour
- 3 Hours
- 6 Hours
- 12 Hours
- 24 Hours

## Daily Upload

Allow the user to select a daily upload time.

---

# Recording Folder

The user selects a recording folder using Android Storage Access Framework.

Requirements:

- Persist URI permission
- Never hardcode file paths
- Support any user-selected folder
- Support recordings stored in custom locations

---

# Google Drive

The user signs into their own Google account.

The user selects an existing Google Drive folder.

All recordings must upload only into the selected folder.

Persist folder information.

If the folder becomes unavailable, prompt the user to select another folder.

---

# Background Upload

Uploads should continue while:

- Screen is locked
- UI is closed
- Device is in background

Use:

- Foreground Service
- Persistent Notification

Notification must include:

- Pause
- Resume
- Stop Upload

---

# Upload Queue

Use Room Database.

Each upload record must store:

- File Name
- File URI
- File Size
- MIME Type
- SHA-256 Hash
- Last Modified Time
- Upload Status
- Retry Count
- Google Drive File ID
- Upload Timestamp
- Error Message

---

# Upload Status

Support the following states.

- NEW
- QUEUED
- WAITING_NETWORK
- UPLOADING
- VERIFYING
- UPLOADED
- FAILED
- PAUSED
- CANCELLED
- SKIPPED_DUPLICATE

---

# Duplicate Prevention

Never upload duplicate recordings.

Algorithm:

1. Detect recording
2. Calculate SHA-256 hash
3. Check Room Database
4. If already uploaded → Skip
5. If pending or failed → Resume
6. Otherwise upload

Do not rely on filenames.

---

# Retry Policy

Retry failed uploads using exponential backoff.

Retry schedule:

- 30 Seconds
- 1 Minute
- 2 Minutes
- 5 Minutes
- 15 Minutes
- 30 Minutes
- 1 Hour
- 2 Hours

Automatically resume when internet becomes available.

---

# Internet Monitoring

Detect network connectivity.

When offline:

- Pause uploads

When online:

- Resume automatically

No user interaction should be required.

---

# App Closed

Closing the UI must NOT stop uploads.

Uploads continue using Foreground Service.

If Android terminates the process, WorkManager restores pending uploads.

---

# Device Reboot

After reboot:

- Restore upload queue
- Resume uploads automatically if Auto Upload is enabled

---

# Local File Safety

The application must NEVER:

- Delete recordings
- Rename recordings
- Move recordings
- Modify recordings
- Overwrite recordings

This application is backup only.

---

# Upload Progress

Display:

- Current File
- Total Files
- Uploaded Files
- Remaining Files
- Progress Percentage
- Upload Speed
- Estimated Remaining Time
- Current Status

---

# Upload History

Maintain searchable history.

Each history item should include:

- Filename
- Upload Date
- Upload Time
- File Size
- Google Drive File ID
- Upload Status
- Retry Count
- Error Message

---

# Notifications

Show notifications for:

- Upload Started
- Uploading
- Upload Paused
- Upload Resumed
- Upload Completed
- Upload Failed
- Retry Scheduled
- Queue Completed

Foreground notification must remain visible while uploads are active.

---

# Settings

Allow the user to configure:

- Google Account
- Google Drive Folder
- Recording Folder
- Daily Upload
- Scheduled Upload
- Automatic Upload
- Wi-Fi Only
- Allow Mobile Data
- Notifications
- Dark Mode
- Dynamic Colors

---

# Performance Goals

The application should:

- Support thousands of recordings
- Never block the UI thread
- Use Coroutines
- Use Kotlin Flow
- Minimize battery usage
- Minimize network usage
- Prevent duplicate uploads
- Recover automatically from interruptions

---

# Architecture

Use Clean Architecture.

Project Structure:

```
app/
core/
auth/
database/
drive/
repository/
upload/
observer/
worker/
receiver/
service/
notification/
network/
settings/
ui/
viewmodel/
utils/
```

---

# Code Standards

- Kotlin only
- Jetpack Compose only
- Material Design 3
- MVVM
- Repository Pattern
- Hilt Dependency Injection
- Room
- DataStore
- WorkManager
- Coroutines
- Flow
- Retrofit
- OkHttp
- Timber

All code should be production-ready.

Do not use placeholder implementations.

Do not use TODO comments.

Do not generate demo code.

Every class should compile successfully.

---

# Existing UI

The attached Stitch ZIP already contains the application's complete UI.

Requirements:

- Reuse all existing UI.
- Do not redesign screens.
- Do not replace layouts.
- Only integrate business logic.
- Maintain the existing visual design.
- Connect all UI to production-ready backend functionality.

---

# Final Goal

Deliver a complete Android Studio project that:

- Builds successfully.
- Integrates the Stitch UI.
- Implements all required features.
- Follows Clean Architecture.
- Is production-ready.
- Is suitable for release on the Google Play Store.