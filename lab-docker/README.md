# lab-docker (servicios señuelo SIEM)

    cp .env.example .env && nano .env     # RHEL_IP, contraseñas
    docker compose up -d                  # núcleo: nginx (80) + redis (6379)
    docker compose --profile extra up -d  # opcional: + DVWA, Juice Shop, MariaDB
    docker compose ps
    docker compose down                   # detener

Solo para red de laboratorio. Ver la documentación completa para pruebas y solución de problemas.
