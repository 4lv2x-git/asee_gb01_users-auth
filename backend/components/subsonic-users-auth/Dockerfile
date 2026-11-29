FROM python:3.12-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

COPY pyproject.toml requirements.lock.txt ./
# Dependencias con versiones fijadas y verificadas por hash (docker:S8544)
# --only-binary :all: evita ejecutar scripts de setup de paquetes (docker:S8541)
RUN pip install --no-cache-dir --require-hashes --only-binary :all: -r requirements.lock.txt \
    && pip install --no-cache-dir --no-deps .

COPY app ./app
COPY main.py ./main.py
COPY scripts ./scripts

# Ejecutar la aplicacion con un usuario sin privilegios (docker:S6471)
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser
USER appuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
