Service URL: https://saldare-backend-rjpn53ptha-uc.a.run.app

  1. Create a test user in Firebase Console:
     → Authentication → Users → Add user

  2. Obtain a Firebase JWT:
     curl -X POST "https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=FIREBASE_API_KEY" \
       -H "Content-Type: application/json" \
       -d '{"email":"test@example.com","password":"TestPass123!","returnSecureToken":true}'

  3. Upload a test PDF:
     curl -X POST "https://saldare-backend-rjpn53ptha-uc.a.run.app/api/documents/upload" \
       -H "Authorization: Bearer <JWT_TOKEN>" \
       -F "file=@test-document.pdf"