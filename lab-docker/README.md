# lab-docker (servicios señuelo SIEM)

    docker compose up -d                  # núcleo: nginx (80) + redis (6379), sin necesidad de .env
    docker compose --profile extra up -d  # opcional: + DVWA, Juice Shop, MariaDB
    docker compose ps
    docker compose down                   # detener

Publicar solo en la IP del Red Hat usando tu siem.env:

    source /root/siem/siem.env
    BIND_IP=$RHEL_IP docker compose up -d

Solo para red de laboratorio. No reutilices las contraseñas del SIEM aquí.
