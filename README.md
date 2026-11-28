# 🏎️ IoT Telemetry Ingestion & AI Anomaly Detection

End-to-end pipeline that simulates, ingests, stores and analyses high-frequency telemetry from a racing vehicle (or any IoT device).

A Python simulator streams sensor readings to a Java REST API, the readings are stored in PostgreSQL, and a machine-learning module flags faulty behaviour without relying on hardcoded thresholds.

## 🏗️ Architecture

```mermaid
flowchart LR
    A["simulador_iot.py<br/>Python simulator"] -- "HTTP POST every 500 ms" --> B["Spring Boot REST API<br/>Java 21"]
    B -- "JPA / Hibernate" --> C[("PostgreSQL<br/>dados_telemetria")]
    C -- "SQLAlchemy" --> D["analisador_ia.py<br/>Isolation Forest"]
```

| Layer | Component | What it does |
|---|---|---|
| Generation | `simulador_iot.py` | Generates speed, longitudinal/lateral acceleration and temperature every 500 ms, and injects a mechanical fault between t = 40 s and t = 45 s. |
| Ingestion | `sistema-telemetria/` (Spring Boot) | Receives readings over REST, sets the timestamp when it is missing and persists them. |
| Persistence | PostgreSQL | Stores each reading as a row in the `dados_telemetria` table (append-only event log). |
| Analysis | `analisador_ia.py` | Loads the stored readings and uses Isolation Forest to flag anomalous rows. |

## 🛠️ Tech Stack

**Backend (Java)**
- Java 21, Spring Boot 4 (Spring Web MVC)
- Spring Data JPA + Hibernate: the repository interface generates parameterised SQL, so no queries are built by hand
- Constructor-based dependency injection
- Lombok to remove getter/setter boilerplate

**Simulation & AI (Python)**
- scikit-learn (Isolation Forest)
- pandas
- SQLAlchemy + psycopg2
- requests

## 📡 REST API

Base URL: `http://localhost:8080`

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/telemetria` | Stores a new reading. `timestamp` is optional; the server sets it if missing. |
| `GET` | `/api/telemetria` | Returns every stored reading. |

Example request body:

```json
{
  "velocidade": 195.4,
  "aceleracaoX": 0.8,
  "aceleracaoY": -1.6,
  "temperatura": 92.3
}
```

Fields: `velocidade` = speed (km/h), `aceleracaoX` = longitudinal G-force, `aceleracaoY` = lateral G-force, `temperatura` = temperature (°C).

## 🧠 Why Isolation Forest?

Fixed thresholds (e.g. `if temperature > 100`) don't work well here, because whether a reading is abnormal depends on the context: speed, braking, cornering forces. Real fault data is also scarce, so a supervised model would have very little to learn from.

Isolation Forest is unsupervised. It learns what normal readings look like and isolates the points that are easy to separate from the rest, because they need very few random splits in a tree. In this project the simulated fault (temperature climbing fast while the car brakes hard and loses speed) breaks the usual relationship between the four features, so those rows stand out.

`IsolationForest.predict()` returns `1` for normal rows and `-1` for anomalies. The `contamination` parameter is set to `0.05`, which tells the model to expect about 5% of the rows to be anomalous.

## 🚀 Getting Started

### Prerequisites
- Java 21+
- PostgreSQL running on `localhost:5432` with an empty database called `iot_telemetria_db`
- Python 3.10+

### 1. Start the backend

Set your PostgreSQL username and password in `sistema-telemetria/src/main/resources/application.properties` (defaults: `postgres` / `admin`), then:

```bash
cd sistema-telemetria
./mvnw spring-boot:run
```

Hibernate creates the `dados_telemetria` table on the first run (`ddl-auto=update`). The API listens on port 8080.

### 2. Install the Python dependencies

From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run the simulator

```bash
python simulador_iot.py
```

Leave it running for at least a minute so the fault window (40–45 s) is recorded, then stop it with `Ctrl+C`.

### 4. Run the anomaly detection

If your database password is not `admin`, update `DATABASE_URL` in `analisador_ia.py` first.

```bash
python analisador_ia.py
```

The script prints how many anomalies it found and the last five flagged readings.

## 📁 Project Structure

```
.
├── simulador_iot.py          # IoT data simulator (Python)
├── analisador_ia.py          # Anomaly detection with Isolation Forest (Python)
├── requirements.txt          # Python dependencies
└── sistema-telemetria/       # Spring Boot REST API (Java)
    └── src/main/java/com/example/sistema_telemetria/
        ├── SistemaTelemetriaApplication.java
        ├── TelemetriaController.java
        ├── TelemetriaRepository.java
        └── DadosTelemetria.java
```

## 🔭 Next Steps
- Unit and integration tests for the API
- Move the database credentials to environment variables
- Docker Compose to start PostgreSQL and the API with a single command
- Run the anomaly detection on each new reading instead of in batch
