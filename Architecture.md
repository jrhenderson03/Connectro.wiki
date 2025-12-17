# Architecture

## Architecture Diagram

<img width="1727" height="804" alt="Screenshot_18" src="https://github.com/user-attachments/assets/e9029d72-06e2-4fc9-b320-da8ec557afff" />

## Front End

Flutterflow:
- Local State management for Account creation 
- Page State management for uploading documents and signing up
- All user data stored in firebase/firestore

Authentication Screens:
- Sign Up/ Sign in screen
- Account Creation Screen
- Manage Account/Business Screen

Social Screens:
- Business Pages
- User Feedback
- Document Sending

## Back End

### Firebase Services:

Authentication:
- User registration and login 
- Session state management
- Profile data handling

Firestore Database:
- User data storage
- Old document storage
- Business data storage

Cloud Functions:
- Document Format Request
- Sending Document Information