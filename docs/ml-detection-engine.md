# ML/AI Detection Engine Design

## Overview

The ML/AI Detection Engine is the intelligence core of the EDR/XDR platform, leveraging machine learning and artificial intelligence to detect sophisticated threats that evade traditional signature-based detection. This system analyzes behavioral patterns, identifies anomalies, and continuously learns from new threats.

---

## Goals

1. **High Detection Rate**: Detect >95% of threats including zero-days
2. **Low False Positives**: <1% false positive rate
3. **Real-Time Performance**: <100ms inference latency
4. **Continuous Learning**: Adapt to new threats automatically
5. **Explainability**: Provide reasoning for detections

---

## Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                  ML Detection Pipeline                         │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌──────────────────────────────────────────────────────┐     │
│  │         Data Ingestion                               │     │
│  │  - Event stream (Kafka)                              │     │
│  │  - Batch data (ClickHouse)                           │     │
│  │  - Labeled samples (training)                        │     │
│  └──────────────────────────────────────────────────────┘     │
│                         ↓                                      │
│  ┌──────────────────────────────────────────────────────┐     │
│  │      Feature Engineering                             │     │
│  │  - Event features                                    │     │
│  │  - Temporal features                                 │     │
│  │  - Graph features                                    │     │
│  │  - Behavioral features                               │     │
│  │  - Contextual features                               │     │
│  └──────────────────────────────────────────────────────┘     │
│                         ↓                                      │
│  ┌──────────────────────────────────────────────────────┐     │
│  │      Model Ensemble                                  │     │
│  │                                                      │     │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────┐  │     │
│  │  │  Supervised  │  │ Unsupervised │  │   Deep   │  │     │
│  │  │    Models    │  │    Models    │  │ Learning │  │     │
│  │  └──────────────┘  └──────────────┘  └──────────┘  │     │
│  │                                                      │     │
│  └──────────────────────────────────────────────────────┘     │
│                         ↓                                      │
│  ┌──────────────────────────────────────────────────────┐     │
│  │      Ensemble & Scoring                              │     │
│  │  - Weighted voting                                   │     │
│  │  - Confidence calibration                            │     │
│  │  - Threshold optimization                            │     │
│  └──────────────────────────────────────────────────────┘     │
│                         ↓                                      │
│  ┌──────────────────────────────────────────────────────┐     │
│  │      Post-Processing                                 │     │
│  │  - False positive suppression                        │     │
│  │  - Alert enrichment                                  │     │
│  │  - MITRE ATT&CK mapping                              │     │
│  │  - Explainability (SHAP, LIME)                       │     │
│  └──────────────────────────────────────────────────────┘     │
│                         ↓                                      │
│  ┌──────────────────────────────────────────────────────┐     │
│  │      Alert Generation                                │     │
│  └──────────────────────────────────────────────────────┘     │
│                                                                │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│                  Training Pipeline (Offline)                   │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  Data Collection → Feature Engineering → Model Training        │
│       ↓                                                        │
│  Validation → Evaluation → A/B Testing → Deployment           │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## Feature Engineering

### 1. Event-Level Features

**Process Features:**
```python
process_features = {
    # Static features
    'pe_entropy': float,           # Entropy of PE file
    'file_size': int,              # Executable size
    'section_count': int,          # Number of PE sections
    'import_count': int,           # Number of imports
    'export_count': int,           # Number of exports
    'has_digital_signature': bool,
    'is_signed': bool,
    'signer_trusted': bool,

    # Path features
    'path_length': int,
    'path_depth': int,
    'in_system32': bool,
    'in_temp': bool,
    'in_appdata': bool,

    # Behavioral features
    'child_process_count': int,
    'network_connection_count': int,
    'file_write_count': int,
    'registry_write_count': int,
    'process_lifetime_seconds': float,

    # Command line features
    'cmdline_length': int,
    'cmdline_base64_count': int,   # Suspicious encoding
    'cmdline_has_powershell': bool,
    'cmdline_has_download': bool,
    'cmdline_entropy': float,

    # Context features
    'user_is_admin': bool,
    'parent_process_name': str,
    'process_start_hour': int,     # Time-based
}
```

**Network Features:**
```python
network_features = {
    # Connection features
    'remote_ip_is_private': bool,
    'remote_ip_reputation_score': float,
    'remote_port': int,
    'remote_port_is_common': bool,  # 80, 443, etc.
    'protocol': str,

    # Volume features
    'bytes_sent': int,
    'bytes_received': int,
    'packets_sent': int,
    'packets_received': int,
    'connection_duration_seconds': float,

    # DNS features
    'dns_query_count': int,
    'dns_query_entropy': float,    # DGA detection
    'dns_tld': str,
    'domain_age_days': int,
    'domain_reputation_score': float,

    # TLS features
    'tls_version': str,
    'cert_is_self_signed': bool,
    'cert_days_until_expiry': int,
}
```

**File Features:**
```python
file_features = {
    # File metadata
    'file_extension': str,
    'file_size': int,
    'file_entropy': float,
    'is_executable': bool,
    'is_script': bool,

    # Hash-based
    'hash_in_whitelist': bool,
    'hash_in_blacklist': bool,
    'fuzzy_hash_similarity': float,

    # Content analysis
    'string_count': int,
    'suspicious_string_count': int,  # exec, shell, etc.
    'embedded_pe_count': int,
    'has_overlay': bool,

    # Behavior
    'file_write_frequency': float,
    'file_location_risk_score': float,
}
```

### 2. Temporal Features

**Time-Window Aggregations:**
```python
def extract_temporal_features(events, windows=[60, 300, 3600]):
    """
    Extract temporal features over different time windows
    windows: [1min, 5min, 1hour]
    """
    features = {}

    for window in windows:
        features[f'process_count_{window}s'] = count_events(events, 'process', window)
        features[f'network_count_{window}s'] = count_events(events, 'network', window)
        features[f'file_write_count_{window}s'] = count_events(events, 'file_write', window)

        # Ratios
        features[f'child_process_ratio_{window}s'] = (
            features[f'process_count_{window}s'] /
            max(1, features[f'process_count_{window}s'])
        )

        # Velocity (rate of change)
        features[f'process_velocity_{window}s'] = compute_velocity(events, 'process', window)

    return features
```

**Sequence Features:**
```python
def extract_sequence_features(event_sequence):
    """
    Extract features from event sequences
    e.g., powershell.exe → cmd.exe → net.exe (lateral movement)
    """
    features = {
        'sequence_length': len(event_sequence),
        'unique_processes': len(set([e.process_name for e in event_sequence])),
        'process_chain_entropy': calculate_entropy(event_sequence),

        # N-grams
        'bigram_features': extract_ngrams(event_sequence, n=2),
        'trigram_features': extract_ngrams(event_sequence, n=3),

        # Patterns
        'has_lateral_movement_pattern': detect_lateral_movement(event_sequence),
        'has_persistence_pattern': detect_persistence(event_sequence),
    }

    return features
```

### 3. Graph Features

**Process Tree Features:**
```python
def extract_graph_features(process_tree):
    """
    Extract features from process tree graph
    """
    G = build_graph(process_tree)

    features = {
        # Tree structure
        'tree_depth': get_max_depth(G),
        'tree_width': get_max_width(G),
        'node_count': G.number_of_nodes(),
        'edge_count': G.number_of_edges(),

        # Centrality metrics
        'betweenness_centrality': nx.betweenness_centrality(G),
        'degree_centrality': nx.degree_centrality(G),
        'pagerank': nx.pagerank(G),

        # Graph patterns
        'has_fork_bomb_pattern': detect_fork_bomb(G),
        'has_fan_out_pattern': detect_fan_out(G),  # One parent, many children

        # Anomaly scores
        'graph_anomaly_score': compute_graph_anomaly(G),
    }

    return features
```

### 4. Behavioral Profiling

**User Behavior Analytics (UBA):**
```python
def create_user_baseline(user_id, historical_events, days=30):
    """
    Create behavioral baseline for a user
    """
    baseline = {
        # Typical activity patterns
        'avg_processes_per_day': compute_avg(historical_events, 'process_count'),
        'common_process_names': get_top_k(historical_events, 'process_name', k=50),
        'common_working_hours': extract_working_hours(historical_events),
        'typical_network_destinations': get_top_k(historical_events, 'remote_ip', k=100),

        # File access patterns
        'typical_file_locations': get_common_paths(historical_events),
        'avg_file_writes_per_day': compute_avg(historical_events, 'file_write_count'),

        # Network patterns
        'avg_network_connections_per_day': compute_avg(historical_events, 'network_count'),
        'common_ports': get_top_k(historical_events, 'remote_port', k=20),
    }

    return baseline

def compute_behavioral_anomaly_score(current_event, user_baseline):
    """
    Compute anomaly score by comparing to baseline
    """
    score = 0.0

    # Process name anomaly
    if current_event.process_name not in user_baseline['common_process_names']:
        score += 0.3

    # Time anomaly
    if current_event.hour not in user_baseline['common_working_hours']:
        score += 0.2

    # Network destination anomaly
    if current_event.remote_ip not in user_baseline['typical_network_destinations']:
        score += 0.4

    # File location anomaly
    if current_event.file_path not in user_baseline['typical_file_locations']:
        score += 0.1

    return min(score, 1.0)
```

---

## Machine Learning Models

### 1. Malware Classification (Supervised)

**Model**: Random Forest / XGBoost

**Objective**: Classify executables as malware or benign

**Features**:
- PE file characteristics (entropy, imports, sections)
- File metadata (size, location, signature)
- Behavioral features (network, file, process activity)

**Training**:
```python
from sklearn.ensemble import RandomForestClassifier
from xgboost import XGBClassifier

# Model definition
model = XGBClassifier(
    n_estimators=500,
    max_depth=10,
    learning_rate=0.1,
    objective='binary:logistic',
    eval_metric='auc'
)

# Training
model.fit(
    X_train,
    y_train,
    eval_set=[(X_val, y_val)],
    early_stopping_rounds=50,
    verbose=True
)

# Evaluation
from sklearn.metrics import classification_report, roc_auc_score

y_pred = model.predict(X_test)
y_pred_proba = model.predict_proba(X_test)[:, 1]

print(classification_report(y_test, y_pred))
print(f"AUC-ROC: {roc_auc_score(y_test, y_pred_proba):.4f}")

# Feature importance
import shap
explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_test)
shap.summary_plot(shap_values, X_test)
```

**Deployment**:
- Export to ONNX for inference
- Deploy to endpoints (local detection)
- Deploy to backend (cloud detection)

### 2. Behavioral Anomaly Detection (Unsupervised)

**Model**: Isolation Forest / Autoencoder

**Objective**: Detect anomalous behavior without labeled data

**Isolation Forest**:
```python
from sklearn.ensemble import IsolationForest

model = IsolationForest(
    n_estimators=200,
    contamination=0.01,  # Expected outlier ratio
    max_samples='auto',
    random_state=42
)

# Train on normal behavior
model.fit(X_normal)

# Predict anomalies
anomaly_scores = model.score_samples(X_test)
is_anomaly = model.predict(X_test)  # -1 for outliers, 1 for inliers

# Threshold tuning
threshold = np.percentile(anomaly_scores, 1)  # Top 1% as anomalies
```

**Autoencoder (Deep Learning)**:
```python
import tensorflow as tf
from tensorflow import keras

# Model architecture
encoder = keras.Sequential([
    keras.layers.Dense(128, activation='relu', input_shape=(input_dim,)),
    keras.layers.Dense(64, activation='relu'),
    keras.layers.Dense(32, activation='relu'),
    keras.layers.Dense(16, activation='relu'),  # Bottleneck
])

decoder = keras.Sequential([
    keras.layers.Dense(32, activation='relu', input_shape=(16,)),
    keras.layers.Dense(64, activation='relu'),
    keras.layers.Dense(128, activation='relu'),
    keras.layers.Dense(input_dim, activation='sigmoid'),
])

autoencoder = keras.Model(
    inputs=encoder.input,
    outputs=decoder(encoder.output)
)

autoencoder.compile(
    optimizer='adam',
    loss='mse'
)

# Train on normal data only
autoencoder.fit(
    X_normal, X_normal,
    epochs=100,
    batch_size=256,
    validation_split=0.2
)

# Detect anomalies based on reconstruction error
X_reconstructed = autoencoder.predict(X_test)
reconstruction_error = np.mean(np.square(X_test - X_reconstructed), axis=1)

threshold = np.percentile(reconstruction_error, 99)
is_anomaly = reconstruction_error > threshold
```

### 3. Command Line Anomaly Detection (LSTM)

**Model**: LSTM (Long Short-Term Memory)

**Objective**: Detect malicious command lines

**Data Preparation**:
```python
from tensorflow.keras.preprocessing.text import Tokenizer
from tensorflow.keras.preprocessing.sequence import pad_sequences

# Tokenize command lines
tokenizer = Tokenizer(num_words=10000, char_level=False)
tokenizer.fit_on_texts(command_lines)

# Convert to sequences
sequences = tokenizer.texts_to_sequences(command_lines)
X = pad_sequences(sequences, maxlen=200)
```

**Model**:
```python
from tensorflow import keras

model = keras.Sequential([
    keras.layers.Embedding(input_dim=10000, output_dim=128, input_length=200),
    keras.layers.LSTM(128, return_sequences=True),
    keras.layers.Dropout(0.3),
    keras.layers.LSTM(64),
    keras.layers.Dropout(0.3),
    keras.layers.Dense(32, activation='relu'),
    keras.layers.Dense(1, activation='sigmoid')  # Binary classification
])

model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['accuracy', 'AUC']
)

model.fit(
    X_train, y_train,
    epochs=50,
    batch_size=128,
    validation_data=(X_val, y_val)
)
```

### 4. Lateral Movement Detection (Graph Neural Network)

**Model**: Graph Convolutional Network (GCN)

**Objective**: Detect lateral movement patterns in network graph

**Graph Construction**:
```python
import networkx as nx
import torch
from torch_geometric.data import Data

# Build graph from network connections
G = nx.DiGraph()

for conn in network_connections:
    G.add_edge(
        conn.source_host,
        conn.destination_host,
        weight=conn.connection_count,
        features=[conn.port, conn.protocol, conn.bytes_transferred]
    )

# Convert to PyTorch Geometric format
edge_index = torch.tensor(list(G.edges)).t().contiguous()
node_features = torch.tensor([extract_node_features(node) for node in G.nodes()])

data = Data(x=node_features, edge_index=edge_index)
```

**GCN Model**:
```python
import torch.nn.functional as F
from torch_geometric.nn import GCNConv

class LateralMovementGCN(torch.nn.Module):
    def __init__(self, num_features, hidden_dim=64):
        super(LateralMovementGCN, self).__init__()
        self.conv1 = GCNConv(num_features, hidden_dim)
        self.conv2 = GCNConv(hidden_dim, hidden_dim)
        self.conv3 = GCNConv(hidden_dim, 1)  # Binary classification per node

    def forward(self, data):
        x, edge_index = data.x, data.edge_index

        x = self.conv1(x, edge_index)
        x = F.relu(x)
        x = F.dropout(x, training=self.training)

        x = self.conv2(x, edge_index)
        x = F.relu(x)
        x = F.dropout(x, training=self.training)

        x = self.conv3(x, edge_index)
        return torch.sigmoid(x)

# Training
model = LateralMovementGCN(num_features=data.num_features)
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
criterion = torch.nn.BCELoss()

for epoch in range(200):
    model.train()
    optimizer.zero_grad()
    out = model(data)
    loss = criterion(out[train_mask], labels[train_mask])
    loss.backward()
    optimizer.step()
```

### 5. DGA (Domain Generation Algorithm) Detection

**Model**: CNN + LSTM Hybrid

**Objective**: Detect algorithmically generated domains

**Model**:
```python
from tensorflow import keras

model = keras.Sequential([
    # Character-level CNN
    keras.layers.Embedding(input_dim=128, output_dim=128, input_length=253),  # Max domain length
    keras.layers.Conv1D(128, 5, activation='relu'),
    keras.layers.MaxPooling1D(5),
    keras.layers.Conv1D(128, 5, activation='relu'),
    keras.layers.MaxPooling1D(5),

    # LSTM for sequence modeling
    keras.layers.LSTM(128, return_sequences=True),
    keras.layers.LSTM(64),

    # Classification
    keras.layers.Dense(32, activation='relu'),
    keras.layers.Dropout(0.5),
    keras.layers.Dense(1, activation='sigmoid')
])

model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['accuracy']
)
```

---

## Model Ensemble

### Weighted Voting

```python
class EnsembleDetector:
    def __init__(self, models, weights):
        self.models = models
        self.weights = weights

    def predict(self, features):
        """
        Ensemble prediction with weighted voting
        """
        predictions = []
        confidences = []

        for model, weight in zip(self.models, self.weights):
            pred_proba = model.predict_proba(features)
            predictions.append(pred_proba)
            confidences.append(weight)

        # Weighted average
        ensemble_score = np.average(predictions, axis=0, weights=confidences)

        return {
            'is_threat': ensemble_score > 0.5,
            'confidence': float(ensemble_score),
            'model_scores': {
                model.name: float(score)
                for model, score in zip(self.models, predictions)
            }
        }

# Example usage
ensemble = EnsembleDetector(
    models=[
        malware_classifier,      # Weight: 0.4
        anomaly_detector,        # Weight: 0.3
        behavioral_model,        # Weight: 0.2
        dga_detector,           # Weight: 0.1
    ],
    weights=[0.4, 0.3, 0.2, 0.1]
)

result = ensemble.predict(event_features)
```

### Confidence Calibration

```python
from sklearn.calibration import CalibratedClassifierCV

# Calibrate probabilities using Platt scaling or isotonic regression
calibrated_model = CalibratedClassifierCV(
    base_model,
    method='sigmoid',  # or 'isotonic'
    cv=5
)

calibrated_model.fit(X_train, y_train)

# Now probabilities are well-calibrated
y_pred_proba = calibrated_model.predict_proba(X_test)[:, 1]
```

---

## Explainability

### SHAP (SHapley Additive exPlanations)

```python
import shap

# Create explainer
explainer = shap.TreeExplainer(model)

# Compute SHAP values for a specific prediction
shap_values = explainer.shap_values(event_features)

# Visualize
shap.force_plot(
    explainer.expected_value,
    shap_values,
    event_features,
    feature_names=feature_names
)

# Feature importance
shap.summary_plot(shap_values, event_features, feature_names=feature_names)
```

**Alert Explanation**:
```json
{
  "alert_id": "alert-123",
  "is_threat": true,
  "confidence": 0.92,
  "model": "malware_classifier_v2",

  "explanation": {
    "top_contributing_features": [
      {
        "feature": "file_entropy",
        "value": 7.8,
        "contribution": 0.35,
        "interpretation": "High entropy suggests packing/encryption"
      },
      {
        "feature": "cmdline_has_powershell",
        "value": true,
        "contribution": 0.25,
        "interpretation": "PowerShell usage detected"
      },
      {
        "feature": "remote_ip_reputation_score",
        "value": 0.1,
        "contribution": 0.20,
        "interpretation": "Connection to low-reputation IP"
      }
    ],

    "similar_incidents": [
      {"incident_id": "inc-456", "similarity": 0.89, "confirmed_malware": true},
      {"incident_id": "inc-789", "similarity": 0.82, "confirmed_malware": true}
    ]
  }
}
```

---

## Training Pipeline

### Data Collection

```python
# Labeled data sources
data_sources = {
    'malware_samples': [
        'VirusTotal',
        'MalwareBazaar',
        'Internal detections (confirmed)',
        'Sandboxed executions'
    ],
    'benign_samples': [
        'Whitelisted applications',
        'User endpoints (normal behavior)',
        'Enterprise software inventory'
    ]
}

# Data labeling workflow
def label_sample(sample_id):
    # Automated labeling
    if sample_id in known_malware_hashes:
        return 'malware'
    elif sample_id in whitelisted_hashes:
        return 'benign'
    else:
        # Manual review by analysts
        return analyst_review(sample_id)
```

### Model Training Workflow

```python
# MLflow integration for experiment tracking
import mlflow

with mlflow.start_run():
    # Log parameters
    mlflow.log_param('model_type', 'xgboost')
    mlflow.log_param('n_estimators', 500)
    mlflow.log_param('max_depth', 10)

    # Train model
    model.fit(X_train, y_train)

    # Evaluate
    y_pred = model.predict(X_test)
    accuracy = accuracy_score(y_test, y_pred)
    precision = precision_score(y_test, y_pred)
    recall = recall_score(y_test, y_pred)
    f1 = f1_score(y_test, y_pred)

    # Log metrics
    mlflow.log_metric('accuracy', accuracy)
    mlflow.log_metric('precision', precision)
    mlflow.log_metric('recall', recall)
    mlflow.log_metric('f1_score', f1)

    # Log model
    mlflow.sklearn.log_model(model, 'model')

    # Export to ONNX
    from skl2onnx import convert_sklearn
    onnx_model = convert_sklearn(model, initial_types=[('input', FloatTensorType([None, n_features]))])
    mlflow.onnx.log_model(onnx_model, 'onnx_model')
```

### A/B Testing

```python
class ModelABTest:
    def __init__(self, model_a, model_b, traffic_split=0.5):
        self.model_a = model_a
        self.model_b = model_b
        self.traffic_split = traffic_split
        self.metrics_a = {'tp': 0, 'fp': 0, 'tn': 0, 'fn': 0}
        self.metrics_b = {'tp': 0, 'fp': 0, 'tn': 0, 'fn': 0}

    def predict(self, features):
        # Randomly route to model A or B
        if random.random() < self.traffic_split:
            prediction = self.model_a.predict(features)
            model_version = 'A'
        else:
            prediction = self.model_b.predict(features)
            model_version = 'B'

        # Log prediction for later analysis
        self.log_prediction(model_version, features, prediction)

        return prediction

    def evaluate(self):
        # Compare metrics
        precision_a = self.metrics_a['tp'] / (self.metrics_a['tp'] + self.metrics_a['fp'])
        recall_a = self.metrics_a['tp'] / (self.metrics_a['tp'] + self.metrics_a['fn'])

        precision_b = self.metrics_b['tp'] / (self.metrics_b['tp'] + self.metrics_b['fp'])
        recall_b = self.metrics_b['tp'] / (self.metrics_b['tp'] + self.metrics_b['fn'])

        # Statistical significance test
        from scipy.stats import chi2_contingency
        contingency_table = [[self.metrics_a['tp'], self.metrics_a['fp']],
                            [self.metrics_b['tp'], self.metrics_b['fp']]]
        _, p_value, _, _ = chi2_contingency(contingency_table)

        return {
            'model_a': {'precision': precision_a, 'recall': recall_a},
            'model_b': {'precision': precision_b, 'recall': recall_b},
            'p_value': p_value,
            'significant': p_value < 0.05
        }
```

---

## Continuous Learning

### Feedback Loop

```python
class ContinuousLearner:
    def __init__(self, base_model, retraining_interval='weekly'):
        self.model = base_model
        self.feedback_data = []
        self.retraining_interval = retraining_interval

    def collect_feedback(self, prediction_id, ground_truth):
        """
        Collect analyst feedback on predictions
        """
        self.feedback_data.append({
            'prediction_id': prediction_id,
            'features': get_features(prediction_id),
            'predicted_label': get_prediction(prediction_id),
            'ground_truth': ground_truth,
            'timestamp': datetime.now()
        })

    def retrain(self):
        """
        Retrain model with new feedback data
        """
        # Combine with existing training data
        X_new, y_new = prepare_feedback_data(self.feedback_data)
        X_combined = np.vstack([X_train, X_new])
        y_combined = np.concatenate([y_train, y_new])

        # Retrain
        self.model.fit(X_combined, y_combined)

        # Evaluate on hold-out set
        score = self.model.score(X_test, y_test)

        # Deploy if improved
        if score > current_model_score:
            deploy_model(self.model)

        # Clear feedback buffer
        self.feedback_data = []
```

### Active Learning

```python
from modAL.models import ActiveLearner
from modAL.uncertainty import uncertainty_sampling

# Initialize active learner
learner = ActiveLearner(
    estimator=RandomForestClassifier(),
    query_strategy=uncertainty_sampling,
    X_training=X_initial,
    y_training=y_initial
)

# Query for labels on uncertain samples
while len(unlabeled_pool) > 0:
    # Find most uncertain sample
    query_idx, query_instance = learner.query(unlabeled_pool)

    # Get label from analyst
    label = analyst_label(query_instance)

    # Teach the model
    learner.teach(query_instance, [label])

    # Remove from unlabeled pool
    unlabeled_pool = np.delete(unlabeled_pool, query_idx, axis=0)
```

---

## Model Deployment

### ONNX Runtime (Cross-Platform Inference)

```python
import onnxruntime as ort

# Load ONNX model
session = ort.InferenceSession('malware_classifier.onnx')

# Prepare input
input_name = session.get_inputs()[0].name
input_data = np.array([features], dtype=np.float32)

# Run inference
outputs = session.run(None, {input_name: input_data})

prediction = outputs[0][0]
confidence = outputs[1][0]
```

### TensorFlow Serving

```python
# Export SavedModel format
model.save('models/malware_classifier/1')

# Serve with TensorFlow Serving (Docker)
docker run -p 8501:8501 \
  --mount type=bind,source=/path/to/models,target=/models \
  -e MODEL_NAME=malware_classifier \
  -t tensorflow/serving

# Client request
import requests
import json

data = json.dumps({
    "signature_name": "serving_default",
    "instances": [features.tolist()]
})

response = requests.post(
    'http://localhost:8501/v1/models/malware_classifier:predict',
    data=data
)

prediction = response.json()['predictions'][0]
```

---

## Performance Optimization

### Model Quantization

```python
import tensorflow as tf

# Post-training quantization (reduces model size)
converter = tf.lite.TFLiteConverter.from_saved_model('models/malware_classifier/1')
converter.optimizations = [tf.lite.Optimize.DEFAULT]
tflite_model = converter.convert()

# Save quantized model
with open('malware_classifier_quantized.tflite', 'wb') as f:
    f.write(tflite_model)

# Inference with quantized model
interpreter = tf.lite.Interpreter(model_path='malware_classifier_quantized.tflite')
interpreter.allocate_tensors()

input_details = interpreter.get_input_details()
output_details = interpreter.get_output_details()

interpreter.set_tensor(input_details[0]['index'], features)
interpreter.invoke()

prediction = interpreter.get_tensor(output_details[0]['index'])
```

### Batch Inference

```python
# Process events in batches for efficiency
batch_size = 1000

for i in range(0, len(events), batch_size):
    batch = events[i:i+batch_size]
    features = extract_features(batch)
    predictions = model.predict(features)

    for event, pred in zip(batch, predictions):
        if pred > threshold:
            generate_alert(event, pred)
```

---

## Monitoring & Metrics

### Model Performance Metrics

```python
from prometheus_client import Counter, Histogram, Gauge

# Metrics
model_predictions_total = Counter('ml_predictions_total', 'Total predictions', ['model', 'result'])
model_inference_latency = Histogram('ml_inference_latency_seconds', 'Inference latency')
model_confidence_score = Histogram('ml_confidence_score', 'Confidence scores')
model_accuracy = Gauge('ml_model_accuracy', 'Current model accuracy', ['model'])

# Usage
@model_inference_latency.time()
def predict(features):
    result = model.predict(features)
    model_predictions_total.labels(model='malware_classifier', result='threat' if result > 0.5 else 'benign').inc()
    model_confidence_score.observe(result)
    return result
```

### Model Drift Detection

```python
from scipy.stats import ks_2samp

def detect_feature_drift(reference_data, current_data, threshold=0.05):
    """
    Detect data drift using Kolmogorov-Smirnov test
    """
    drifted_features = []

    for feature in reference_data.columns:
        statistic, p_value = ks_2samp(
            reference_data[feature],
            current_data[feature]
        )

        if p_value < threshold:
            drifted_features.append({
                'feature': feature,
                'p_value': p_value,
                'statistic': statistic
            })

    return drifted_features

# Alert if drift detected
drifted = detect_feature_drift(training_data, production_data)
if drifted:
    send_alert(f"Data drift detected in features: {[f['feature'] for f in drifted]}")
    trigger_model_retraining()
```

---

## Future Enhancements

1. **Federated Learning**: Train models across distributed endpoints without centralizing data
2. **Adversarial Robustness**: Defend against adversarial attacks on ML models
3. **Transfer Learning**: Leverage pre-trained models for faster adaptation
4. **Reinforcement Learning**: Autonomous threat hunting agents
5. **Graph Transformers**: Advanced graph-based detection for APTs
6. **Zero-Shot Learning**: Detect never-before-seen threat categories
