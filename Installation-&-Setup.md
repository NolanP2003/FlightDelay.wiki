# FlightDelay Local Development Setup

This guide will help you get FlightDelay (Real-Time Flight Delay Prediction System) running on your local machine or GCP VM.

---

## Prerequisites

Make sure you have the following installed:
- [Python 3.8+](https://www.python.org/downloads/) (Python 3.8 or higher required)
- [pip](https://pip.pypa.io/en/stable/installation/) (comes with Python)
- [Apache Kafka 2.13](https://kafka.apache.org/downloads) (message broker for streaming)
- [Apache Spark 3.5.1](https://spark.apache.org/downloads.html) (distributed processing engine)
- [Jupyter Lab](https://jupyter.org/install) (interactive notebook environment)

You will also need:
- **GCP Account** (for VM deployment) or local machine with 16GB+ RAM
- **Dataset**: `flight_data.csv` (historical flight records)
  * We used: https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023?select=flights_sample_3m.csv


Optional but recommended:
- A code editor such as [VS Code](https://code.visualstudio.com/)
- [MongoDB Compass](https://www.mongodb.com/products/compass) (if using MongoDB storage)
- [Live Server Extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) for VS Code (for visualization app)

---

## Step 1: Clone the Repository

Open your terminal and clone the project:
```bash
git clone https://github.com/NolanP2003/FlightDelay.git
```

Navigate into the project folder:
```bash
cd FlightDelay
```

---

## Step 2: Install Python Dependencies

### Option 1: Install with pip (Recommended)
Create a virtual environment (optional but recommended):
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

Install required packages:
```bash
pip install pyspark==3.5.1 pandas numpy matplotlib seaborn kafka-python flask findspark
```

### Option 2: Install from requirements.txt (if provided)
```bash
pip install -r requirements.txt
```

### Verify Installation
Check that PySpark is installed correctly:
```bash
python3 -c "import pyspark; print(pyspark.__version__)"
# Should output: 3.5.1
```

---

## Step 3: Set Up Apache Kafka

### Installation

**On Linux/Ubuntu:**
```bash
# Download Kafka
wget https://downloads.apache.org/kafka/3.5.1/kafka_2.13-3.5.1.tgz
tar -xzf kafka_2.13-3.5.1.tgz
cd kafka_2.13-3.5.1

# Start Zookeeper (Terminal 1)
bin/zookeeper-server-start.sh config/zookeeper.properties

# Start Kafka Server (Terminal 2)
bin/kafka-server-start.sh config/server.properties
```

**On macOS (with Homebrew):**
```bash
brew install kafka
brew services start zookeeper
brew services start kafka
```

### Verify Kafka is Running

Check Kafka status:
```bash
sudo systemctl status kafka  # If using systemd
# Or check if process is running:
ps aux | grep kafka
```

Expected output: `active (running)` or Kafka process visible

### Create Kafka Topic (Optional)

The producer auto-creates the topic, but you can create it manually:
```bash
kafka-topics.sh --create \
  --topic flight_data_stream \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1
```

---

## Step 4: Set Up Apache Spark

### Installation

**Option A: Download Pre-built Spark**
```bash
wget https://archive.apache.org/dist/spark/spark-3.5.1/spark-3.5.1-bin-hadoop3.tgz
tar -xzf spark-3.5.1-bin-hadoop3.tgz
sudo mv spark-3.5.1-bin-hadoop3 /opt/spark
```

**Option B: Use PySpark (Python Package)**
PySpark is already installed via pip in Step 2.

### Configure Environment Variables

Add Spark to your PATH (in `~/.bashrc` or `~/.zshrc`):
```bash
export SPARK_HOME=/opt/spark
export PATH=$SPARK_HOME/bin:$PATH
export PYSPARK_PYTHON=python3
```

Apply changes:
```bash
source ~/.bashrc  # or source ~/.zshrc
```

### Verify Spark Installation

```bash
spark-submit --version
# Should show Spark version 3.5.1
```

---

## Step 5: Prepare Dataset

### Obtain Dataset

1. Download or place your `flight_data.csv` file in the project root directory
2. The dataset should include columns:
   - FL_DATE, AIRLINE, AIRLINE_CODE, ORIGIN, DEST
   - CRS_DEP_TIME, CRS_ARR_TIME, CRS_ELAPSED_TIME
   - DEP_TIME, ARR_TIME, DEP_DELAY, ARR_DELAY
   - DISTANCE, CANCELLED, DIVERTED
   - Delay cause columns (DELAY_DUE_CARRIER, etc.)

### Verify Dataset Location

```bash
ls -lh flight_data.csv
# Should show file size (typically 100MB - 2GB)
```

**Important**: The CSV file is NOT included in the Git repository due to size. You must provide your own flight dataset.

---

## Step 6: Set Up Jupyter Lab

### Install Jupyter Lab

If not already installed:
```bash
pip install jupyterlab
```

### Start Jupyter Lab

From the project directory:
```bash
jupyter lab
# Server will start at http://localhost:8888
```

Your browser should automatically open Jupyter Lab. If not, copy the URL from the terminal.

### Verify Notebooks

In Jupyter Lab, you should see:
- `Step1_Data_Visualization.ipynb`
- `Step2_Batch_Processing.ipynb`
- `Step3_Streaming_Prediction.ipynb`

---

## Step 7: Configure Spark Memory Settings (Optional)

If you encounter memory issues, adjust Spark configurations in the notebooks:

**Edit these lines in each notebook:**
```python
spark = SparkSession.builder \
    .appName("FlightDelayPrediction") \
    .config("spark.driver.memory", "8g")      # Reduce from 16g if needed
    .config("spark.executor.memory", "8g")    # Reduce from 16g if needed
    .getOrCreate()
```

**For GCP VMs with limited RAM:**
- 8GB VM: Use `4g` for driver and executor
- 16GB VM: Use `8g` for driver and executor
- 32GB+ VM: Use `16g` (default)

---

## Step 8: Train Models (One-Time Setup)

This step must be completed before streaming predictions.

### Run Step 1: Data Visualization (Optional)

In Jupyter Lab:
1. Open `Step1_Data_Visualization.ipynb`
2. **Run All Cells** (Cell → Run All)
3. This generates visualizations and performs EDA
4. **Time required:** ~10-15 minutes (depending on dataset size)

### Run Step 2: Batch Processing (Required)

In Jupyter Lab:
1. Open `Step2_Batch_Processing.ipynb`
2. **Run All Cells** (Cell → Run All)
3. This will:
   - Load and clean the dataset
   - Engineer features
   - Train three models (GBT, Random Forest, Logistic Regression)
   - Evaluate models and generate confusion matrices
   - **Save trained models** to disk
4. **Time required:** ~20-30 minutes (depending on dataset size and hardware)

### Verify Models Were Saved

After Step 2 completes, check for these directories:
```bash
ls -lh flight_delay_gbt_pipeline_model/
ls -lh flight_delay_gbt_model/
```

Both directories should contain Spark model files (metadata, data folders).

**Important**: Do not skip Step 2. The streaming pipeline (Step 3) requires these saved models.

---

## Step 9: Start Real-Time Streaming Pipeline

Now you'll run three processes simultaneously: Kafka Producer, Spark Streaming, and Flask Dashboard.

### Terminal 1 - Start Kafka Producer

From the project directory:
```bash
python3 kafka_producer.py --csv flight_data.csv --speed 100
```

**Command-Line Options:**
- `--csv`: Path to CSV file (default: `flight_data.csv`)
- `--topic`: Kafka topic name (default: `flight_data_stream`)
- `--servers`: Kafka bootstrap servers (default: `localhost:9092`)
- `--speed`: Records per second (default: 100, use 0 for max speed)

**Expected Output:**
```
Starting to stream data from flight_data.csv to Kafka topic 'flight_data_stream'...
CSV Headers: ['FL_DATE', 'AIRLINE', 'AIRLINE_CODE', ...]
Sent 1000 records...
Sent 2000 records...
```

**Keep this terminal running.** The producer continuously sends flight data to Kafka.

### Terminal 2 (Jupyter Lab) - Start Spark Streaming

In Jupyter Lab:
1. Open `Step3_Streaming_Prediction.ipynb`
2. **Run All Cells** (Cell → Run All)
3. The notebook will:
   - Load saved preprocessing pipeline and GBT model
   - Connect to Kafka topic `flight_data_stream`
   - Process streaming data in real-time
   - Generate predictions for each flight
   - Save predictions to Parquet files
4. You'll see output like:
```
-------------------------------------------
Batch: 0
-------------------------------------------
+----------+------------+------+-----+------------+--------------------+-------------------------+
|FL_DATE   |AIRLINE_CODE|ORIGIN|DEST |CRS_DEP_TIME|Prediction_Label    |Probability_Severe_Delay |
+----------+------------+------+-----+------------+--------------------+-------------------------+
|2024-01-15|AA          |LAX   |JFK  |800         |Severe Delay Pred...|0.78                     |
|2024-01-15|UA          |ORD   |SFO  |1430        |No Severe Delay P...|0.12                     |
+----------+------------+------+-----+------------+--------------------+-------------------------+
```

**Keep this notebook running.** It continuously processes streaming data.

### Terminal 3 - Start Flask Dashboard

Open a new terminal and run:
```bash
cd FlightDelay
python3 app.py
```

**Expected Output:**
```
🚀 Flask app started!
 * Running on http://0.0.0.0:5000
 * Debug mode: on
```

### Access the Dashboard

**Local Machine:**
```
http://localhost:5000
```

**GCP VM:**
```
http://<YOUR_VM_EXTERNAL_IP>:5000
```

To find your GCP VM's external IP:
```bash
curl ifconfig.me
```

The dashboard auto-refreshes every 10 seconds and displays:
- Top 50 most recent flight predictions
- Flight details (date, airline, origin, destination, scheduled departure)
- Prediction label (Severe Delay Predicted vs No Severe Delay)
- Probability of severe delay (percentage)

---

## Step 10: View Dataset Visualizations (Local Machine)

The Dataset Application is a separate static web app for exploring pre-generated visualizations.

### Setup

1. **On your local machine** (not on GCP VM), open VS Code
2. Open the `FlightDelay` folder in VS Code
3. Ensure **Live Server extension** by Ritwick Dey is installed:
   - Extensions → Search "Live Server" → Install

### Launch Visualization App

1. In VS Code Explorer, navigate to: `Dataset Application/index.html`
2. Right-click `index.html` → Select **"Open with Live Server"**
3. Your browser will open to: `http://127.0.0.1:5500/Dataset%20Application/index.html`

### Using the Visualization Matrix

**7×5 Grid (Dataset Visualizations):**
- **Columns:** Select a category (Day of Week, Month, Hour, Origin Airport, Dest Airport, Airline, Cause of Delay)
- **Rows:** Select a metric (Average Arrival Delay, Number of Flights, Severe Delays, Proportion by Severity, Ratio of Flight Time/Delay)
- **Image Updates:** Click any row + column to see corresponding visualization

**3D Matrix (Model Evaluations):**
- **Dimension 1:** Confusion Matrix or Model Evaluation
- **Dimension 2:** Model Type (RFC, LR, GBT)
- **Dimension 3:** Class Balancing (Weighting or Resampling)
- **Result:** View confusion matrices and evaluation metrics for all model combinations

---

## Troubleshooting & Support

### Common Issues

| Issue | Solution |
|-------|----------|
| **Kafka not starting** | • Ensure Zookeeper is running first (`ps aux \| grep zookeeper`)<br>• Check port 9092 is not in use (`lsof -i :9092`)<br>• Verify Kafka configuration: `config/server.properties`<br>• Restart services: `brew services restart kafka` (macOS) or `sudo systemctl restart kafka` (Linux) |
| **Kafka producer connection refused** | • Verify Kafka is running: `sudo systemctl status kafka`<br>• Check `localhost:9092` is accessible: `telnet localhost 9092`<br>• Ensure Kafka topic exists: `kafka-topics.sh --list --bootstrap-server localhost:9092` |
| **Spark fails to load models** | • Verify Step2 completed successfully (check for model directories)<br>• Ensure model paths are correct: `./flight_delay_gbt_pipeline_model/` and `./flight_delay_gbt_model/`<br>• Check file permissions: `ls -lh flight_delay_gbt_*`<br>• Re-run Step2 if models are corrupted |
| **Out of memory errors** | • Reduce Spark memory: Change `.config("spark.driver.memory", "4g")` in notebooks<br>• Use data sampling: In Step2, use `train_df.sample(fraction=0.1)` for smaller dataset<br>• Increase VM RAM or use smaller dataset<br>• Close other applications consuming RAM |
| **Jupyter Lab won't start** | • Check if port 8888 is in use: `lsof -i :8888`<br>• Try different port: `jupyter lab --port 8889`<br>• Reinstall Jupyter Lab: `pip install --upgrade jupyterlab` |
| **Flask shows no predictions** | • Verify Parquet files exist: `ls -lh ./streaming_predictions_output/`<br>• Ensure Step3 is running and generating predictions<br>• Check Kafka producer is sending data (Terminal 1 should show "Sent X records...")<br>• Wait 30-60 seconds for first predictions to appear |
| **Live Server not working** | • Install Live Server extension in VS Code<br>• Right-click `index.html` → ensure "Open with Live Server" option appears<br>• Try opening directly: `file:///path/to/Dataset%20Application/index.html` |
| **Predictions not updating** | • Check Kafka producer is still running (Terminal 1)<br>• Verify Step3 notebook shows new batches being processed<br>• Refresh Flask dashboard manually (F5)<br>• Check for errors in Spark streaming logs |
| **Port conflicts** | • **Kafka (9092)**: Change `bootstrap-server` in producer and Step3<br>• **Flask (5000)**: Change `PORT` in `app.py`: `app.run(port=5001)`<br>• **Jupyter (8888)**: Use `--port` flag: `jupyter lab --port 8889` |
| **Dataset not found** | • Ensure `flight_data.csv` is in project root: `ls -lh flight_data.csv`<br>• Check file path in notebooks and producer<br>• Verify CSV format matches expected schema |
| **Python version issues** | • Check Python version: `python3 --version` (must be 3.8+)<br>• Use virtual environment to isolate dependencies<br>• Reinstall packages: `pip install --upgrade pyspark pandas numpy` |

### Debugging Checklist

If you encounter issues:

1. **Check All Services Are Running**
   - Zookeeper: `ps aux | grep zookeeper`
   - Kafka: `sudo systemctl status kafka`
   - Jupyter Lab: Open browser to `http://localhost:8888`
   - Flask: `curl http://localhost:5000`

2. **Verify File Structure**
   ```bash
   ls -lh
   # Should show: Step1-3 notebooks, app.py, kafka_producer.py, flight_data.csv
   ```

3. **Check Model Files Exist**
   ```bash
   ls flight_delay_gbt_pipeline_model/
   ls flight_delay_gbt_model/
   # Should show metadata and data directories
   ```

4. **Test Kafka Connection**
   ```bash
   kafka-topics.sh --list --bootstrap-server localhost:9092
   # Should show flight_data_stream topic
   ```

5. **Monitor Logs**
   - **Kafka Producer**: Check Terminal 1 for "Sent X records..."
   - **Spark Streaming**: Check Jupyter notebook output for batch processing
   - **Flask App**: Check Terminal 3 for HTTP requests
   - **Browser Console**: Check for JavaScript errors (F12 → Console)

6. **Check Parquet Output**
   ```bash
   ls -lh ./streaming_predictions_output/
   # Should show .parquet files accumulating over time
   ```

7. **Verify Python Environment**
   ```bash
   python3 -c "import pyspark, pandas, kafka, flask; print('All imports successful')"
   ```

8. **Resource Monitoring**
   ```bash
   # Check memory usage
   free -h
   
   # Check CPU usage
   top -o %CPU
   ```

---

## Available Commands

### Kafka Commands

```bash
# Check Kafka status
sudo systemctl status kafka
ps aux | grep kafka

# Start/Stop Kafka (systemd)
sudo systemctl start kafka
sudo systemctl stop kafka
sudo systemctl restart kafka

# Start/Stop Kafka (Homebrew on macOS)
brew services start kafka
brew services stop kafka

# List Kafka topics
kafka-topics.sh --list --bootstrap-server localhost:9092

# Describe topic
kafka-topics.sh --describe --topic flight_data_stream --bootstrap-server localhost:9092

# Delete topic
kafka-topics.sh --delete --topic flight_data_stream --bootstrap-server localhost:9092

# Consume messages (for debugging)
kafka-console-consumer.sh --topic flight_data_stream --from-beginning --bootstrap-server localhost:9092
```

### Producer Commands

```bash
# Standard speed (100 records/second)
python3 kafka_producer.py --csv flight_data.csv --speed 100

# Fast streaming (1000 records/second)
python3 kafka_producer.py --csv flight_data.csv --speed 1000

# Maximum speed (no delay)
python3 kafka_producer.py --csv flight_data.csv --speed 0

# Custom topic name
python3 kafka_producer.py --csv flight_data.csv --topic custom_topic

# Remote Kafka server
python3 kafka_producer.py --csv flight_data.csv --servers remote-host:9092
```

### Flask Commands

```bash
# Start Flask app
python3 app.py

# Custom port
python3 app.py --port 8000  # Requires code modification

# Production mode (disable debug)
# Edit app.py: app.run(host="0.0.0.0", port=5000, debug=False)
```

### Jupyter Commands

```bash
# Start Jupyter Lab
jupyter lab

# Start on specific port
jupyter lab --port 8889

# Start without browser
jupyter lab --no-browser

# List running servers
jupyter lab list

# Stop all servers
jupyter lab stop
```

### Python Environment Commands

```bash
# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

# Install all dependencies
pip install pyspark==3.5.1 pandas numpy matplotlib seaborn kafka-python flask findspark

# Show installed packages
pip list

# Save dependencies
pip freeze > requirements.txt

# Deactivate virtual environment
deactivate
```

---

## Data Management

### Monitor Streaming Output

**Check Parquet Files:**
```bash
ls -lh ./streaming_predictions_output/
# Shows size and timestamp of prediction files
```

**Count Total Predictions:**
```bash
ls ./streaming_predictions_output/*.parquet | wc -l
# Shows number of Parquet files generated
```

**Read Parquet File (Python):**
```python
import pandas as pd
df = pd.read_parquet('./streaming_predictions_output/')
print(f"Total predictions: {len(df)}")
print(df.head())
```

### Clean Up Streaming Data

**Remove All Predictions:**
```bash
rm -rf ./streaming_predictions_output/*
rm -rf ./streaming_predictions_checkpoint/*
```

**Remove MongoDB Data (if used):**
```bash
mongosh
use flightdb
db.flight_predictions.drop()
```

### Backup Models

**Save Trained Models:**
```bash
# Create backups directory
mkdir -p backups

# Backup models
cp -r flight_delay_gbt_pipeline_model/ backups/
cp -r flight_delay_gbt_model/ backups/

# Create timestamped backup
DATE=$(date +%Y%m%d_%H%M%S)
tar -czf backups/models_backup_$DATE.tar.gz flight_delay_gbt_pipeline_model/ flight_delay_gbt_model/
```

**Restore Models:**
```bash
# Extract from backup
tar -xzf backups/models_backup_20241223_120000.tar.gz
```

---

## Performance Optimization

### Speed Up Training (Step 2)

1. **Use Data Sampling:**
   ```python
   # In Step2 notebook, after loading data:
   df = df.sample(fraction=0.2, seed=42)  # Use 20% of data
   ```

2. **Reduce Model Complexity:**
   ```python
   # Fewer trees in Random Forest
   rf = RandomForestClassifier(numTrees=10, maxDepth=3)
   
   # Fewer iterations in GBT
   gbt = GBTClassifier(maxIter=20, maxDepth=3)
   ```

3. **Skip Visualizations:**
   - Comment out `plt.show()` calls to skip matplotlib rendering

### Speed Up Streaming (Step 3)

1. **Increase Producer Speed:**
   ```bash
   python3 kafka_producer.py --speed 1000  # 10x faster
   ```

2. **Batch Processing Configuration:**
   ```python
   # In Step3 notebook:
   .trigger(processingTime='10 seconds')  # Process every 10 seconds instead of continuous
   ```

3. **Reduce Output:**
   - Comment out console output sink to reduce I/O overhead

### Memory Optimization

1. **Reduce Spark Memory:**
   ```python
   .config("spark.driver.memory", "4g")
   .config("spark.executor.memory", "4g")
   ```

2. **Clear Spark Cache:**
   ```python
   spark.catalog.clearCache()
   ```

3. **Limit Output Files:**
   ```python
   # In Step3, add coalesce to reduce number of Parquet files
   output_df.coalesce(1).writeStream...
   ```

---

## Production Deployment Tips

### GCP VM Setup

**Recommended VM Configuration:**
- **Machine Type:** n1-standard-4 (4 vCPUs, 15GB RAM) or higher
- **OS:** Ubuntu 20.04 LTS or 22.04 LTS
- **Boot Disk:** 50GB SSD
- **Firewall:** Allow TCP port 5000 (Flask), 8888 (Jupyter), 9092 (Kafka)

**Firewall Rules:**
```bash
# Allow Flask dashboard access
gcloud compute firewall-rules create allow-flask \
  --allow tcp:5000 \
  --source-ranges 0.0.0.0/0 \
  --description "Allow Flask web app"

# Allow Jupyter Lab access (use with caution - add authentication!)
gcloud compute firewall-rules create allow-jupyter \
  --allow tcp:8888 \
  --source-ranges YOUR_IP/32 \
  --description "Allow Jupyter Lab"
```

### Run Services in Background

**Use tmux or screen:**
```bash
# Install tmux
sudo apt install tmux

# Create sessions
tmux new -s kafka_producer
python3 kafka_producer.py
# Detach: Ctrl+B, then D

tmux new -s flask_app
python3 app.py
# Detach: Ctrl+B, then D

# List sessions
tmux ls

# Reattach to session
tmux attach -t kafka_producer
```

**Use nohup:**
```bash
# Run producer in background
nohup python3 kafka_producer.py > producer.log 2>&1 &

# Run Flask app in background
nohup python3 app.py > flask.log 2>&1 &

# Check processes
ps aux | grep python

# Stop background process
kill <PID>
```

### Monitoring

**Check System Resources:**
```bash
# Memory usage
free -h

# CPU usage
htop  # or top

# Disk usage
df -h

# Disk I/O
iostat -x 1
```

**Monitor Logs:**
```bash
# Tail producer log
tail -f producer.log

# Tail Flask log
tail -f flask.log

# Monitor Spark executor logs
tail -f /tmp/spark-*.log
```

---

## Additional Resources

### Documentation
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
- [PySpark API Reference](https://spark.apache.org/docs/latest/api/python/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Flask Documentation](https://flask.palletsprojects.com/)

### Tutorials
- [Kafka Quickstart Guide](https://kafka.apache.org/quickstart)
- [Spark Structured Streaming Programming Guide](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html)
- [PySpark MLlib Guide](https://spark.apache.org/docs/latest/ml-guide.html)

### Support
- **GitHub Issues**: [FlightDelay Issues](https://github.com/NolanP2003/FlightDelay/issues)
- **Kafka Community**: [Kafka Users Mailing List](https://kafka.apache.org/contact)
- **Spark Community**: [Spark Users Mailing List](https://spark.apache.org/community.html)