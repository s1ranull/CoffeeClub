FROM python:3.12-slim

WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1
ENV PORT=8080
EXPOSE 8080
COPY app.py auth.py coffee.py schema.sql ./

CMD ["python", "-u", "app.py"]
