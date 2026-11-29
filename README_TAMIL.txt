JHC HOSTEL MONITORING – VERSION 6 FIREBASE TEST BUILD
====================================================

இந்தப் பதிப்பு Firebase Authentication + Cloud Firestore உடன் இணைக்கப்பட்டுள்ளது.
இது தனிப்பட்ட சோதனைக்கானது; பாடசாலையின் production deployment அல்ல.

1. Firebase project
   Project ID: jhc-hostel-monitoring-test
   Web App config ஏற்கனவே index.html-இல் சேர்க்கப்பட்டுள்ளது.

2. Firestore Security Rules
   Firebase Console > Firestore Database > Rules திறந்து, இந்தக் கோப்பிலுள்ள
   firestore.rules உள்ளடக்கத்தை முழுமையாக paste செய்து Publish செய்யவும்.
   Rules வெளியிடப்படாவிட்டால் தரவுகள் பாதுகாப்பாக மறுக்கப்படும்.

3. Authentication users உருவாக்குதல்
   Firebase Console > Authentication > Users > Add user.
   முதலில் Principal Admin-க்கான email/password account உருவாக்கவும்.
   அடுத்து Hostel Admin-க்கான account உருவாக்கவும்.
   ஒவ்வொரு account-இன் UID-ஐ நகலெடுக்கவும்.

4. ஒவ்வொரு நிர்வாகிக்கும் Firestore profile
   Firestore Data > Start collection (அல்லது collection உருவாக்கு): users
   Document ID = அந்த Firebase Authentication UID (முக்கியம்).
   Fields (ஒவ்வொரு field-ஐயும் சரியான type-இல் சேர்க்கவும்):
     role: string = principal_admin  (அதிபர் கணக்கு)
     displayName: string = Principal
     active: boolean = true
   இரண்டாவது UID-க்கு தனி document: role = hostel_admin,
   displayName = Hostel Superintendent, active = true.
   இந்த ஆரம்ப profiles-ஐ project owner Firebase Console வழியாக உருவாக்க வேண்டும்.

5. App இயக்குதல்
   index.html-ஐ நேரடியாக file:// மூலம் திறக்க வேண்டாம். HTTPS hosting அல்லது
   localhost development server வழியாக இயக்கவும். Firebase SDK இணைய இணைப்பைத் தேவைப்படுத்தும்.
   Hosting தேர்வு செய்யும்போது Firebase Hosting அல்லது அங்கீகரிக்கப்பட்ட HTTPS host பயன்படுத்தலாம்.

6. சோதனை
   இரண்டு admin கணக்குகளிலும் login செய்து ஒரு மாதிரி மாணவர் பதிவைச் சேர்க்கவும்.
   வேறு browser/device-இல் இரண்டாவது admin login செய்து அதே பதிவு தெரிகிறதா பார்க்கவும்.
   Delete மற்றும் audit log-ஐயும் சோதிக்கவும்.

முக்கிய பாதுகாப்பு குறிப்புகள்
---------------------------
- Firebase Web apiKey என்பது client configuration; அது password/private key அல்ல.
  இருப்பினும் Google Cloud API key-ஐ HTTP referrer + API restrictions மூலம் கட்டுப்படுத்தவும்.
- இந்தப் பதிப்பில் இரு admin roles மட்டுமே முழு அணுகல் பெறுகின்றன. Staff role access rules இன்னும் வழங்கப்படவில்லை.
- Audit log இப்போதைக்கு create-only; rules publish செய்த பின் auditLogs collection உருவாகும்.
- App-இல் medical, discipline மற்றும் guardian தகவல்கள் உள்ளன. பள்ளி அனுமதி, privacy review,
  backup/restore test, retention policy, strong passwords, MFA மற்றும் audit review முடியும் வரை
  உண்மையான மாணவர் தரவுகளைப் பயன்படுத்த வேண்டாம்.
- Cloud Firestore-க்கு எழுதும் பதிவுகள் ஒவ்வொன்றாகச் சேமிக்கப்படுகின்றன; இந்த prototype-இல்
  முழுமையான real-time listeners அல்லது offline queue/merge இல்லை. இரு சாதனங்களிலும்
  புதிய பதிவுகளைப் பார்க்க page refresh செய்ய வேண்டியிருக்கலாம்.
- V5 localStorage தரவு தானாக cloud-க்கு migrate ஆகாது. இந்த V6-இல் வெற்று cloud collection-களிலிருந்து தொடங்குகிறது.
- Firebase config மட்டும் போதாது: Authentication users + users/{UID} profile + Rules ஆகியவை அவசியம்.


கூடுதல் கோப்புகள்: manifest.webmanifest மற்றும் service-worker.js ஆகியவை PWA app shell-க்கானவை. Service worker app shell-ஐ மட்டும் cache செய்கிறது; Firestore தரவுகளுக்கு offline sync/queue வழங்காது.

Hosting: Firebase Hosting deploy பொதுவாக Firebase CLI (Node.js உடன் கணினி) மூலம் செய்யப்படுகிறது. மொபைல் Firebase Console மட்டும் கொண்டு இந்த ZIP-ஐ நேரடியாக deploy செய்ய முடியாது.
