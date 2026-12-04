FROM python
RUN apt-get update && apt-get install -y git
WORKDIR /app
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git
# Rimuovo la cartella del frontend
RUN rm -rf /app/SomeBankingApp/frontend
WORKDIR /app/SomeBankingApp/backend
RUN pip install -r requirements.txt
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--root-path", "/api"]