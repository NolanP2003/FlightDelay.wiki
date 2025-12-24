## 🛠️ Setup & Usage

### Quick Start Guide

**Prerequisites:**
- GCP VM with 16GB+ RAM
- Python 3.8+
- Apache Kafka installed and configured
- Apache Spark 3.5.1
- Jupyter Lab
- Required Python packages: pyspark, pandas, numpy, matplotlib, seaborn, kafka-python, flask, findspark

**Installation Steps:**

1. **Clone Repository:**
```bash
git clone https://github.com/NolanP2003/FlightDelay.git
cd FlightDelay
```

2. **Prepare Dataset:**
- Place `flight_data.csv` in project root directory

3. **Verify Kafka:**
```bash
sudo systemctl status kafka
# Should show "active (running)"
```

4. **Train Models (One-Time Setup):**
- Open Jupyter Lab
- Run `Step2_Batch_Processing.ipynb` completely
- This saves models to: `./flight_delay_gbt_pipeline_model/` and `./flight_delay_gbt_model/`

5. **Start Kafka Producer:**
```bash
python3 kafka_producer.py --csv flight_data.csv --speed 100
# Keep this terminal running
```

6. **Start Spark Streaming:**
- In Jupyter Lab, open `Step3_Streaming_Prediction.ipynb`
- Run all cells to start consuming and predicting
- Keep notebook running

7. **Start Flask Dashboard:**
```bash
python3 app.py
# Access at http://<VM_IP>:5000
```

8. **View Dataset Visualizations (Local Machine):**
- Open `Dataset Application/index.html` in VS Code
- Right-click → "Open with Live Server"
- Navigate to: `http://127.0.0.1:5500/Dataset%20Application/index.html`

**Troubleshooting:**
- If Kafka connection fails, verify `localhost:9092` is accessible
- If Spark fails to load models, ensure Step2 completed successfully
- If Flask shows no data, verify Parquet files exist in `./streaming_predictions_output/`
- For live server issues, ensure Live Server extension is installed in VS Code
