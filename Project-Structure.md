## 🚀 Deployment Architecture

### Google Cloud Platform (GCP) Virtual Machine

FlightDelay runs on a GCP VM with the following setup:

**VM Configuration:**
- **Location:** Google Cloud Compute Engine
- **Operating System:** Linux (Ubuntu recommended)
- **Memory:** Minimum 16GB RAM for Spark driver and executors
- **Storage:** Sufficient space for dataset, models, and Parquet outputs

**Required Services:**
1. **Apache Kafka** – Message broker for streaming data
   - Service management: `sudo systemctl status/start/stop kafka`
   - Must be running before starting producer
2. **Apache Spark** – Distributed data processing engine
   - Initialized via findspark in Python
3. **Jupyter Lab** – Interactive notebook environment
   - For running Step1, Step2, Step3 notebooks
4. **Flask Server** – Web application server
   - Serves predictions dashboard on port 5000

**Deployment Steps:**
1. SSH into GCP VM
2. Create project directory (e.g., "Project")
3. Upload files: Step1-3 notebooks, app.py, kafka_producer.py, flight_data.csv
4. Verify Kafka is active: `sudo systemctl status kafka`
5. Run Step2 notebook in Jupyter Lab (trains and saves models)
6. Start Kafka producer in terminal: `python3 kafka_producer.py`
7. Run Step3 notebook (starts Spark streaming)
8. Start Flask app in separate terminal: `python3 app.py`
9. Access dashboard: `http://<VM_IP>:5000`

**Process Management:**
- Kafka producer runs continuously (background terminal)
- Spark streaming runs continuously (Jupyter notebook)
- Flask app runs continuously (background terminal)
- All three must be active simultaneously for real-time predictions

---

## 📁 Project Structure

### File Organization

```
FlightDelay/
├── Dataset Application/           # Static visualization web app
│   ├── index.html                # Main HTML interface
│   ├── script.js                 # Interactive button logic
│   ├── styles.css                # Styling and layout
│   └── Visualizations/           # Pre-generated PNG images (00.png - 910.png)
├── Docs/                         # Documentation (optional)
├── Step1_Data_Visualization.ipynb # EDA and feature analysis
├── Step2_Batch_Processing.ipynb   # Model training and evaluation
├── Step3_Streaming_Prediction.ipynb # Real-time inference pipeline
├── app.py                        # Flask web server for predictions
├── kafka_producer.py             # Kafka data publisher
├── flight_data.csv               # Input dataset (not in repo)
├── .gitignore                    # Git exclusions
├── LICENSE                       # MIT License
└── README.md                     # Setup instructions
```

**Generated Artifacts (Not in Git):**
- `flight_delay_gbt_pipeline_model/` – Saved preprocessing pipeline
- `flight_delay_gbt_model/` – Saved GBT classifier model
- `streaming_predictions_output/` – Parquet files with predictions
- `streaming_predictions_checkpoint/` – Spark checkpoints
- `mongodb_checkpoint/` – MongoDB streaming checkpoints (if used)

---