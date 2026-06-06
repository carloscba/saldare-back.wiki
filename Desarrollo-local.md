Para desarrollo local con servicios remotos:
## 1. Conectar a Cloud SQL remoto vía Auth Proxy
(descarga el proxy si no lo tienes)

curl -o cloud-sql-proxy https://storage.googleapis.com/cloud-sql-connectors/cloud-sql-proxy/v2.15.2/cloud-sql-proxy.linux.amd64

chmod +x cloud-sql-proxy

##    Ejecutarlo (deja esta terminal abierta)
./cloud-sql-proxy project-f23ad73d-c262-435c-acc:us-central1:saldare-db

## 2. Exportar variables de entorno
export DATABASE_URL="postgresql://saldare-user:<PASSWORD>@localhost:5432/saldare"

export DOCUMENT_AI_PROJECT_ID="project-f23ad73d-c262-435c-acc"

export DOCUMENT_AI_PROCESSOR_ID="<PROCESSOR_ID>"

export DOCUMENT_AI_PROCESSOR_LOCATION="us"

export FIREBASE_PROJECT_ID="project-f23ad73d-c262-435c-acc"

export GOOGLE_CLOUD_PROJECT="project-f23ad73d-c262-435c-acc"

export GOOGLE_APPLICATION_CREDENTIALS=""  # usa ADC con gcloud auth

export AUTH_BYPASS_TOKEN="dev-token-123"  # opcional, saltea Firebase en local

## 3. Autenticarse con gcloud (ADC para DocAI + Firebase)
gcloud auth application-default login

## 4. Ejecutar el backend
cd saldare-back && npm run start:dev
Resumen del flujo:
- DB: Cloud SQL Auth Proxy redirige localhost:5432 → instancia remota
- Document AI: ADC de gcloud autentica las llamadas al processor remoto
- Firebase Auth: ADC también funciona para admin.auth().verifyIdToken()
- AUTH_BYPASS_TOKEN: Para saltarte Firebase en desarrollo local, define la variable y pasa ese token en los requests