FROM python:3.12-slim
ENV DEBIAN_FRONTEND=noninteractive
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc \
    g++ \
    make \
    libstdc++6 \
    && rm -rf /var/lib/apt/lists/*

# dependencias
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
# codigo del proyecto copiado al contenedor
COPY . .

# corre por default el script, sirve para correr docker compose run --rm finnegans_job
CMD ["python", "finn_prophet.py"]