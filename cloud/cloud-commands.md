docker build -t madhu58/vanadium-backend ./backend
docker push madhu58/vanadium-backend
docker pull madhu58/vanadium-backend
docker logs vanadium-backend
docker cp vanadium-backend:/app/server.js .
