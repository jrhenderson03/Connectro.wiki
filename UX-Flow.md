# UX Flow Explained

Details the navigation throughout Connectro, where screens are located and how the general User Experience will be while using the app

### Sign In

<img width="356" height="768" alt="Screenshot_10" src="https://github.com/user-attachments/assets/3d1fb6a5-150e-4c07-aeff-a2edea504af2" />

### Sign Up

<img width="351" height="759" alt="Screenshot_11" src="https://github.com/user-attachments/assets/b4941c37-6601-4286-84a4-96b0f2f68ac9" />

### NavBar

<img width="315" height="63" alt="Screenshot_12" src="https://github.com/user-attachments/assets/763e9729-f7ae-4a96-981c-f5514e6118cb" />

### Account Page

<img width="314" height="681" alt="Screenshot_15" src="https://github.com/user-attachments/assets/f6908d35-41f2-477d-be57-9a9b946e90bf" />

### Profile Creation Page

<img width="317" height="679" alt="Screenshot_13" src="https://github.com/user-attachments/assets/d2c6729f-6bab-409a-a199-0e357319ad20" />

### Business Info Page

<img width="314" height="681" alt="Screenshot_14" src="https://github.com/user-attachments/assets/61663e7f-38bc-4079-a172-1573d0026940" />

### Home Page

<img width="313" height="680" alt="Screenshot_17" src="https://github.com/user-attachments/assets/0edf785c-0c05-4592-a7b2-e99d22514aa3" />

### Document Upload and Viewing Page

<img width="314" height="677" alt="Screenshot_16" src="https://github.com/user-attachments/assets/6b7b7751-c938-4963-b839-479beb9b5baa" />

### Session Flow

- Load App -> Sign Up / Sign In
- Account -> Home -> Document Translation
- Upload Documents -> Select Languages
- Get return documents -> Home
- View old documents -> view other Businesses 
- Send translated Documents -> End

## Component Integration

### Front End

Authentication Flow:
- Load App -> Sign Up / Sign In
- Account creation / Access
- Profile and Document Management

Activity Tracking
- Languages being translated to and from
- Business activity and connections

Document Translating
- Document upload screen
- Old Document uploads viewing screen
- Language selection
- Document output

### Back End 

Data Flow Paths
- Firebase Authentication
- Firebase Storage

Document Saving
- Documents saved in Firebase
- User-dependent, only shows each user's documents

Document Translation
- Sends a n8n call to translate the given document(s)
- returns output through jsons and stores in Firebase