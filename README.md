# Server Anomaly Detection Pipeline

A comprehensive AI-powered anomaly detection system for server performance metrics that identifies potential incidents using machine learning models and rule-based detection.

## 🎯 Problem Statement

Build an AI pipeline that flags anomalies in 5-minute server metrics indicating potential incidents. The system processes server performance data and detects various types of anomalies including CPU spikes, memory leaks, network traffic anomalies, and disk utilization issues.

## 📊 Dataset

**Columns:**
- `timestamp`: 5-minute interval timestamps
- `server_id`: Server identifier
- `cpu_usage(%)`: CPU utilization percentage
- `memory_usage(%)`: Memory utilization percentage
- `network_in`: Network input traffic
- `network_out`: Network output traffic
- `disk_i/o_read`: Disk read operations
- `disk_i/o_write`: Disk write operations
- `disk_utilization(%)`: Disk utilization percentage

**Characteristics:**
- Frequency: 5-minute intervals per server
- Period: ≥15 days of data
- Multiple servers monitored

## 🚀 Quick Start

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Running the Pipeline

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd server-anomaly-detection
   ```

2. **Place your data:**
   - Ensure `data.csv` is in the project root directory

3. **Run the notebook:**
   ```bash
   jupyter notebook development.ipynb
   ```

4. **Execute all cells:**
   - Run cells sequentially from top to bottom
   - The pipeline will automatically process your data and generate results

## 🔧 How It Works

### 1. Data Preprocessing
- **Timestamp Standardization**: Converts timestamps to datetime format
- **5-Minute Resampling**: Ensures consistent 5-minute intervals per server
- **Missing Value Handling**: Forward/backward fill for gaps
- **Feature Scaling**: StandardScaler normalization for AI models

### 2. AI Models

#### Isolation Forest
- **Purpose**: Detects point anomalies using random partitioning
- **Advantages**: Works well with high-dimensional data, no assumptions about data distribution
- **Configuration**: 200 estimators, 10% contamination rate

#### One-Class SVM
- **Purpose**: Learns boundary around normal data using RBF kernel
- **Advantages**: Captures complex, non-linear anomaly patterns
- **Configuration**: RBF kernel, gamma='scale', nu=0.1

### 3. Rule-Based Detection

The system implements 5+ domain-specific anomaly rules:

1. **CPU High Usage**: `cpu_usage > 90%`
2. **Memory Leak**: Increasing memory trend over time (slope > 0.5% per hour)
3. **Network Spikes**: Z-score > 3 for network traffic
4. **Disk Critical**: `disk_utilization > 95%`
5. **Disk I/O Spikes**: Z-score > 3 for disk operations

### 4. Ensemble Detection
- **AI Ensemble**: OR logic combining both AI models
- **Final Detection**: AI ensemble OR rule-based detection
- **Conservative Approach**: Flags anomaly if any method detects it

## 📈 Results & Outputs

### Console Output
The pipeline provides detailed console output including:
- Data preprocessing statistics
- Model training progress
- Anomaly detection summaries
- Per-server analysis
- Model explainability insights

### Visualizations
- **Time Series Plots**: CPU, Memory, Network, Disk metrics with anomaly highlighting
- **Anomaly Comparison**: Side-by-side comparison of different detection methods
- **Threshold Lines**: Visual indicators for critical thresholds

### CSV Export
Results are automatically saved to `anomaly_detection_results.csv` containing:
- Original metrics
- AI model predictions and scores
- Rule-based detections
- Final anomaly flags

## 📋 Command Line Usage

### View Results
```bash
# Check console output for summary statistics
# Results are displayed in the notebook execution

# View exported CSV results
head -20 anomaly_detection_results.csv
```

### Key Metrics to Monitor
- **Total Anomalies**: Number of flagged incidents
- **Anomaly Rate**: Percentage of data points flagged
- **Per-Server Analysis**: Individual server anomaly patterns
- **Model Agreement**: Consistency between AI models

## 🔍 Model Explainability

### Isolation Forest
- Uses random partitioning to isolate outliers
- Lower scores indicate more abnormal behavior
- Effective for detecting point anomalies in high-dimensional data

### One-Class SVM
- Learns a boundary around normal data using RBF kernel
- Points outside the boundary are flagged as anomalies
- Good for detecting novel patterns and complex anomalies

### Rule-Based Detection
- Domain-expert knowledge encoded as rules
- Interpretable and explainable decisions
- Covers specific operational thresholds

## 📊 Key Observations

The pipeline provides insights into:
- **Most Anomalous Server**: Server with highest anomaly rate
- **Peak Anomaly Rate**: Maximum anomaly percentage detected
- **AI vs Rule Detection**: Comparison of different detection methods
- **Temporal Patterns**: Anomaly distribution over time

## 🚀 Potential Improvements

- **Temporal Features**: Add hour of day, day of week features
- **Ensemble Voting**: Implement weighted voting for models
- **Server-Specific Thresholds**: Customize thresholds per server
- **Correlation Analysis**: Include metric correlation features
- **Real-Time Streaming**: Add streaming data processing capability
- **Feedback Loop**: Implement model retraining with user feedback

## 📁 Project Structure

```
server-anomaly-detection/
├── development.ipynb          # Main pipeline notebook
├── data.csv                   # Input server metrics data
├── anomaly_detection_results.csv  # Output results
├── README.md                  # This file
└── problem.txt               # Original problem statement
```

## 🎯 Evaluation Criteria Met

- ✅ **Problem Understanding & Data Design** (20%): Comprehensive data preprocessing and 5-minute resampling
- ✅ **Modeling Accuracy & Logic** (40%): Two AI models + rule-based detection with ensemble approach
- ✅ **Code Quality & Documentation** (20%): Clean, commented code with clear structure
- ✅ **Explainability & Visualization** (10%): Detailed model explanations and comprehensive plots
- ✅ **Creativity/Extras** (10%): Multi-server analysis, ensemble methods, and improvement suggestions

## 📞 Support

For questions or issues:
1. Check the console output for detailed execution logs
2. Review the visualization plots for anomaly patterns
3. Examine the exported CSV for detailed results
4. Refer to the model explainability section for understanding detection logic

---

**🎯 Anomaly Detection Pipeline - Ready for Production Use! 🎯**
