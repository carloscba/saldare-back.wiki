# 1. Construir la imagen
docker build -t saldare-backend:local saldare-back/

# 2. Ejecutar con un PostgreSQL local (vía docker) y variables de prueba
docker run -d --name saldare-test-db -e POSTGRES_USER=saldare-user \
  -e POSTGRES_PASSWORD=testpass -e POSTGRES_DB=saldare postgres:15-alpine

# 3. Iniciar el backend conectado a la DB local
docker run --rm -it -p 8080:8080 \
  --link saldare-test-db \
  -e DATABASE_URL="postgresql://saldare-user:testpass@saldare-test-db:5432/saldare" \
  -e DOCUMENT_AI_PROJECT_ID=test \
  -e DOCUMENT_AI_PROCESSOR_ID=test \
  -e DOCUMENT_AI_PROCESSOR_LOCATION=us \
  -e FIREBASE_PROJECT_ID=test \
  -e GOOGLE_CLOUD_PROJECT=test \
  -e NODE_ENV=production \
  saldare-backend:local

# 4. Probar health check (en otra terminal)
curl http://localhost:8080/health
Si quieres evitar el PostgreSQL local, podemos probar si al menos arranca sin DB — aunque fallará prisma migrate deploy, podemos overridir el CMD y saltarlo:
docker run --rm -it -p 8080:8080 \
  -e DATABASE_URL="postgresql://user:pass@localhost:5432/db" \
  -e DOCUMENT_AI_PROJECT_ID=test \
  -e DOCUMENT_AI_PROCESSOR_ID=test \
  -e FIREBASE_PROJECT_ID=test \
  saldare-backend:local sh -c "node dist/src/main"
Pero para una prueba completa, lo mejor es el approach con postgres:15-alpine.