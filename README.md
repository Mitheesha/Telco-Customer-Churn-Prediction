<div align="center">
  <h1>Telco Customer Churn Prediction</h1>
  <p><strong>CM2604 - Machine Learning | BSc (Hons) Artificial Intelligence and Data Science</strong></p>
  <p>
    <strong>Author:</strong> Mitheesha Gamage &nbsp;|&nbsp; 
    <strong>IIT ID:</strong> 20240687 &nbsp;|&nbsp; 
    <strong>RGU ID:</strong> 2522820
  </p>
</div>

<hr />

<h2>1. Project Overview</h2>
<p>
  Customer churn is a critical challenge in the telecommunications industry, where retaining existing subscribers is significantly 
  more cost-effective than acquiring new ones. This project develops and evaluates an end-to-end machine learning pipeline using 
  the IBM Telco Customer Churn dataset (7,043 customers, 21 attributes) to predict customer attrition and support proactive retention strategies.
</p>
<p>
  Three classification models—<strong>K-Nearest Neighbours (KNN)</strong>, <strong>Logistic Regression</strong>, and 
  <strong>Random Forest</strong>—are compared under default and <code>GridSearchCV</code>-tuned hyperparameter settings using 
  6-fold stratified cross-validation and an untouched 20% holdout test set.
</p>

<h2>2. Repository Structure</h2>
<pre><code>├── EDA/
│   ├── 0_Initial_Data_Assesment.ipynb
│   ├── 1_Target_variable_analysis.ipynb
│   ├── 2_Feature_Overview.ipynb
│   ├── 3_Univariate_Analysis.ipynb
│   └── 4_Multivariate_Analysis.ipynb
├── Preprocessing/
│   ├── 0_Data_Cleaning.ipynb
│   ├── 1_Feature_Engineering.ipynb
│   └── 2_Class_Imbalance_Handling.ipynb
├── Model_Implementation/
│   ├── 0_Base_Model_Training.ipynb
│   ├── 1_Multi_Model_Training.ipynb
│   └── 2_Hyper_Parameter_Tuning.ipynb
├── requirements.txt
├── .env
├── .gitignore
└── README.md
</code></pre>

<h2>3. Data Availability &amp; Privacy</h2>
<blockquote>
  <strong>Note on Excluded Data Files:</strong> To protect customer privacy, adhere to data-minimisation principles, and maintain repository hygiene, raw and processed CSV files are deliberately excluded from version control via <code>.gitignore</code>.
</blockquote>
<p>To reproduce the pipeline locally:</p>
<ol>
  <li>Download the <strong>Telco Customer Churn</strong> dataset from <a href="https://www.kaggle.com/datasets/blastchar/telco-customer-churn">Kaggle</a>.</li>
  <li>Store the CSV file locally and point <code>RAW_DATASET_LOCATION</code> in your <code>.env</code> file to its path.</li>
  <li>Execute the notebooks sequentially starting from <code>EDA/</code> through <code>Preprocessing/</code> and <code>Model_Implementation/</code>.</li>
</ol>

<h2>4. Installation &amp; Environment Setup</h2>
<ol>
  <li>
    <strong>Clone the repository:</strong>
    <pre><code>git clone &lt;repository-url&gt;
cd &lt;repository-folder&gt;</code></pre>
  </li>
  <li>
    <strong>Configure the <code>.env</code> file:</strong> Create a <code>.env</code> file in the root directory containing the local paths required by the notebooks:
    <pre><code>RAW_DATASET_LOCATION=path/to/WA_Fn-UseC_-Telco-Customer-Churn.csv
DEPENDENCY_LOCATION=path/to/requirements.txt</code></pre>
  </li>
  <li>
    <strong>Install dependencies:</strong> Each notebook automatically checks <code>DEPENDENCY_LOCATION</code> and installs packages via <code>pip</code>, or you can install them manually:
    <pre><code>pip install -r requirements.txt</code></pre>
  </li>
</ol>

<h2>5. Methodology Summary</h2>
<ul>
  <li><strong>Data Cleaning:</strong> Removed non-predictive <code>customerID</code>, cast <code>TotalCharges</code> to numeric, and imputed 11 blank values (associated with <code>tenure == 0</code>) using the median.</li>
  <li><strong>Feature Engineering:</strong> Created <code>TenureGroup</code> (New, Established, Loyal), <code>ServiceCount</code>, and <code>AvgChargesPerService</code>, expanding the feature space to 30 encoded and standardised features.</li>
  <li><strong>Train/Test Split &amp; Imbalance Handling:</strong> Split 80/20 (5,634 train / 1,409 test, <code>random_state=42</code>). Applied <strong>SMOTE</strong> strictly to the training set (balancing it to 8,276 rows) while keeping the test set untouched.</li>
  <li><strong>Hyperparameter Tuning:</strong> Optimised each model using 6-fold stratified <code>GridSearchCV</code> scoring on <strong>F1-score</strong>.</li>
</ul>

<h2>6. Experimental Results (Untouched Test Set)</h2>

<h3>Setting 1: Default Hyperparameters</h3>
<table>
  <thead>
    <tr>
      <th>Model</th>
      <th>Accuracy</th>
      <th>Precision</th>
      <th>Recall</th>
      <th>F1-Score</th>
      <th>ROC-AUC</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>KNN</td>
      <td>0.7189</td>
      <td>0.4803</td>
      <td><strong>0.7534</strong></td>
      <td>0.5866</td>
      <td>0.7948</td>
    </tr>
    <tr>
      <td><strong>Logistic Regression</strong></td>
      <td><strong>0.7928</strong></td>
      <td><strong>0.5890</strong></td>
      <td>0.7185</td>
      <td><strong>0.6473</strong></td>
      <td><strong>0.8551</strong></td>
    </tr>
    <tr>
      <td>Random Forest</td>
      <td>0.7715</td>
      <td>0.5630</td>
      <td>0.6113</td>
      <td>0.5861</td>
      <td>0.8280</td>
    </tr>
  </tbody>
</table>

<h3>Setting 2: Tuned Hyperparameters (GridSearchCV)</h3>
<table>
  <thead>
    <tr>
      <th>Model</th>
      <th>Best Parameters</th>
      <th>Accuracy</th>
      <th>Precision</th>
      <th>Recall</th>
      <th>F1-Score</th>
      <th>ROC-AUC</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>KNN</td>
      <td><code>manhattan, k=3, uniform</code></td>
      <td>0.7324</td>
      <td>0.4961</td>
      <td>0.6836</td>
      <td>0.5750</td>
      <td>0.7626</td>
    </tr>
    <tr>
      <td><strong>Logistic Regression</strong></td>
      <td><code>C=10, max_iter=1000</code></td>
      <td><strong>0.7963</strong></td>
      <td><strong>0.5982</strong></td>
      <td><strong>0.7024</strong></td>
      <td><strong>0.6461</strong></td>
      <td><strong>0.8555</strong></td>
    </tr>
    <tr>
      <td>Random Forest</td>
      <td><code>gini, depth=20, 150 trees</code></td>
      <td>0.7771</td>
      <td>0.5701</td>
      <td>0.6434</td>
      <td>0.6045</td>
      <td>0.8340</td>
    </tr>
  </tbody>
</table>
<p>
  <strong>Key Conclusion:</strong> <strong>Logistic Regression</strong> is recommended as the production candidate due to its superior 
  F1-score (0.6461), ROC-AUC (0.8555), stability across tuning, low computational overhead, and coefficient-level interpretability.
</p>

<h2>7. Ethical AI &amp; Post-Deployment Strategy</h2>
<ul>
  <li><strong>Privacy &amp; Data Governance:</strong> Excluded <code>customerID</code> during preprocessing and omitted all data files from version control via <code>.gitignore</code>.</li>
  <li><strong>Fairness &amp; Positive Intervention:</strong> Audited demographic segments (e.g., <code>SeniorCitizen</code>, <code>gender</code>) and restricted model usage strictly to proactive retention offers rather than punitive pricing or degraded service.</li>
  <li><strong>Production Monitoring:</strong> Post-deployment framework includes Population Stability Index (PSI) and Kolmogorov-Smirnov (KS) drift checks, periodic retraining, A/B testing with rollback safeguards, and human-in-the-loop review.</li>
</ul>

<h2>8. References</h2>
<ol>
  <li>IBM (n.d.) <em>Telco Customer Churn dataset</em>. Kaggle. Available at: <a href="https://www.kaggle.com/datasets/blastchar/telco-customer-churn">https://www.kaggle.com/datasets/blastchar/telco-customer-churn</a> (Accessed: 10 December 2026).</li>
  <li>Pedregosa, F. et al. (2011) ‘Scikit-learn: Machine Learning in Python’, <em>Journal of Machine Learning Research</em>, 12, pp. 2825–2830.</li>
  <li>Chawla, N.V. et al. (2002) ‘SMOTE: Synthetic Minority Over-sampling Technique’, <em>Journal of Artificial Intelligence Research</em>, 16, pp. 321–357.</li>
  <li>Lemaître, G., Nogueira, F. and Aridas, C.K. (2017) ‘Imbalanced-learn: a Python toolbox to tackle the curse of imbalanced datasets in machine learning’, <em>Journal of Machine Learning Research</em>, 18(17), pp. 1–5.</li>
  <li>Breiman, L. (2001) ‘Random Forests’, <em>Machine Learning</em>, 45(1), pp. 5–32.</li>
  <li>Lo Piano, S. (2020) ‘Ethical principles in machine learning and artificial intelligence: cases from the field and possible ways forward’, <em>Humanities and Social Sciences Communications</em>, 7(1), article 9. Available at: <a href="https://doi.org/10.1057/s41599-020-0501-9">https://doi.org/10.1057/s41599-020-0501-9</a> (Accessed: 13 December 2026).</li>
</ol>
