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