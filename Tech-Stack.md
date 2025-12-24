## 🔧 Technology Stack

### Complete List of Technologies, Languages, and Frameworks

**Programming Languages:**
- Python 3.8+ (primary language, 99.3% of repository)
- JavaScript (ES6+)
- HTML5
- CSS3

**Big Data & Streaming:**
- Apache Kafka 2.13
- Apache Spark 3.5.1 (PySpark)
- Spark SQL
- Spark Structured Streaming
- spark-sql-kafka connector (org.apache.spark:spark-sql-kafka-0-10_2.13:3.5.1)

**Machine Learning:**
- PySpark MLlib
  - GBTClassifier (Gradient Boosted Trees)
  - RandomForestClassifier
  - LogisticRegression
  - StringIndexer, OneHotEncoder
  - VectorAssembler
  - StandardScaler, MinMaxScaler
  - PipelineModel
- BinaryClassificationEvaluator
- MulticlassClassificationEvaluator
- MulticlassMetrics

**Data Processing & Analysis:**
- Pandas (DataFrames, CSV reading, Parquet processing)
- NumPy (numerical operations, arrays)
- findspark (Spark initialization)

**Data Visualization:**
- Matplotlib (pyplot)
- Seaborn (statistical visualizations, heatmaps)

**Web Framework:**
- Flask (Python web server)
- Jinja2 (HTML templating)

**Python Libraries:**
- kafka-python (Kafka producer client)
- argparse (CLI argument parsing)

**Data Formats:**
- CSV (input dataset)
- JSON (Kafka message format)
- Parquet (streaming output storage)

**Database (Attempted):**
- MongoDB with mongo-spark-connector_2.13:10.2.1
- Ultimately replaced with Parquet for production

**Development Tools:**
- Jupyter Notebook/Lab (interactive development)
- VS Code (code editor)
- Live Server extension by Ritwick Dey (local HTML hosting)

**Cloud Platform:**
- Google Cloud Platform (GCP)
- Compute Engine (VM instances)

**Version Control:**
- Git
- GitHub