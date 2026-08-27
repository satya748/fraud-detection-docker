# How to Run — Fraud Detection Project with Docker
**Author: Suresh D R | AI Product Developer & Technology Mentor**
*MLOps Syllabus — Deploy and Retrain ML Models on AWS*

---

## What You Will Do

```
Step 1  → Unzip and open project in VS Code
Step 2  → Open Git Bash terminal inside VS Code
Step 3  → Create virtual environment
Step 4  → Install all libraries
Step 5  → Generate sample transaction data
Step 6  → Train the fraud detection model
Step 7  → Run predictions from terminal
Step 8  → Run all tests
Step 9  → Run Streamlit app WITHOUT Docker
Step 10 → Install Docker Desktop
Step 11 → Build Docker image
Step 12 → Run Streamlit app INSIDE Docker
Step 13 → Push code to GitHub
Step 14 → Push Docker image to ECR
Step 15 → Run app from ECR image
```

---

## STEP 1 — Unzip and Open in VS Code

1. Download `fraud-detection-complete.zip`
2. Right click the zip → **Extract All** → choose Desktop → **Extract**
3. Open VS Code
4. Click **File** → **Open Folder**
5. Go to Desktop → click `fraud-detection-complete` → click **Select Folder**

VS Code opens — you see all files in the left sidebar:

```
fraud-detection-complete/
├── src/
├── tests/
├── models/
├── data/
├── Dockerfile
├── .dockerignore
├── .gitignore
├── requirements.txt
├── README.md
└── HOW_TO_RUN.md
```

---

## STEP 2 — Open Git Bash Terminal Inside VS Code

1. In VS Code → click **Terminal** in the top menu
2. Click **New Terminal**
3. Terminal panel opens at the bottom

**Change to Git Bash (Windows only):**
1. Click the **dropdown arrow (▾)** next to the `+` in the terminal panel
2. Click **Select Default Profile**
3. Click **Git Bash**
4. Click **Terminal** → **New Terminal** again

**You will see:**
```
Suresh D R@DESKTOP MINGW64 ~/Desktop/fraud-detection-complete
$
```

**Confirm you are in the right folder:**
```bash
pwd
```

**You will see:**
```
/c/Users/Suresh D R/Desktop/fraud-detection-complete
```

> ⚠️ If you see `PS C:\Users\...>` — that is PowerShell. Switch to Git Bash using the steps above.

---

## STEP 3 — Create Virtual Environment

```bash
python -m venv venv
```

**You will see:** Nothing — that is fine. A `venv/` folder appears in the sidebar.

**Activate it:**

```bash
# Windows Git Bash
source venv/Scripts/activate
```

**You will see `(venv)` appear:**
```
(venv)
Suresh D R@DESKTOP MINGW64 ~/Desktop/fraud-detection-complete
$
```

> ⚠️ You must see `(venv)` before every command. If it disappears — run activate again.

---

## STEP 4 — Install All Libraries

```bash
pip install -r requirements.txt
```

**You will see libraries installing one by one:**
```
Collecting pandas==2.0.3
Collecting numpy==1.24.3
Collecting scikit-learn==1.3.0
Collecting streamlit==1.28.0
...
Successfully installed pandas-2.0.3 numpy-1.24.3 scikit-learn-1.3.0 streamlit-1.28.0 ...
```

**Verify:**
```bash
pip show scikit-learn
pip show streamlit
```

**You will see version info for both. ✅**

---

## STEP 5 — Generate Sample Transaction Data

```bash
cd src
python generate_data.py
```

**You will see:**
```
Generating sample transaction data...
Created 1000 transactions
Fraud cases: 100 (10.0%)
Saved to: ../data/transactions.csv
```

**Verify data was created:**
```bash
cd ..
ls data/
```

**You will see:**
```
transactions.csv
```

---

## STEP 6 — Train the Fraud Detection Model

```bash
cd src
python train.py
```

**You will see:**
```
=============================================
  Fraud Detection Model Training
=============================================
Data loaded: 1000 rows, 9 columns
Fraud cases: 100 (10.0%)
Features: ['amount', 'hour', 'day_of_week', 'merchant_type', ...]

Train: 800 rows | Test: 200 rows

Training Random Forest...

=============================================
  Model Results
=============================================
  Accuracy  : 0.92
  Precision : 0.88
  Recall    : 0.80
  F1 Score  : 0.84
  ROC-AUC   : 0.95
=============================================

Model saved to: ../models/fraud_model.pkl
```

**Verify model was saved:**
```bash
cd ..
ls models/
```

**You will see:**
```
fraud_model.pkl
```

Model is trained and saved. ✅

---

## STEP 7 — Run Predictions from Terminal

```bash
cd src
python predict.py
```

**You will see:**
```
=====================================================
  Testing Predictions
=====================================================

Transaction 1: Rs.450 | grocery | Hour:14
  Prediction : LEGITIMATE
  Confidence : 96.0%
  Risk Level : LOW

Transaction 2: Rs.45,000 | electronics | Hour:3
  Prediction : FRAUD
  Confidence : 88.0%
  Risk Level : HIGH

Transaction 3: Rs.1,200 | restaurant | Hour:19
  Prediction : LEGITIMATE
  Confidence : 94.0%
  Risk Level : LOW

Transaction 4: Rs.1,20,000 | jewellery | Hour:1
  Prediction : FRAUD
  Confidence : 91.0%
  Risk Level : HIGH
```

Go back to root:
```bash
cd ..
```

---

## STEP 8 — Run All Tests

```bash
pytest tests/test_model.py -v
```

**You will see:**
```
tests/test_model.py::test_model_file_exists        PASSED
tests/test_model.py::test_model_loads              PASSED
tests/test_model.py::test_prediction_keys          PASSED
tests/test_model.py::test_prediction_is_binary     PASSED
tests/test_model.py::test_confidence_range         PASSED
tests/test_model.py::test_risk_level_valid         PASSED
tests/test_model.py::test_legitimate_prediction    PASSED
tests/test_model.py::test_fraud_prediction         PASSED

8 passed in 1.23s ✅
```

All 8 tests pass. ✅

---

## STEP 9 — Run Streamlit App WITHOUT Docker

```bash
streamlit run src/app.py
```

**You will see:**
```
  You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://192.168.x.x:8501
```

Browser opens automatically → Streamlit fraud detection app.

**Test these in the app:**

| Amount | Hour | Merchant | Expected |
|--------|------|----------|----------|
| 500 | 14 | Grocery | ✅ LEGITIMATE |
| 95000 | 3 | Electronics | 🚨 FRAUD |
| 1200 | 13 | Restaurant | ✅ LEGITIMATE |
| 120000 | 1 | Jewellery | 🚨 FRAUD |

**Stop the app:** Press `Ctrl + C` in terminal.

---

## STEP 10 — Install Docker Desktop

> Skip if Docker is already installed. Check with `docker --version`

**On Windows:**
1. Open browser → go to `https://www.docker.com/products/docker-desktop`
2. Click **Download for Windows**
3. Run the installer → click **Next** on every screen → **Finish**
4. Restart your laptop
5. Docker Desktop opens — whale icon appears in system tray

**Verify Docker is installed:**
```bash
docker --version
```

**You will see:**
```
Docker version 24.0.5, build ced0996
```

```bash
docker run hello-world
```

**You will see:**
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

Docker is ready. ✅

---

## STEP 11 — Build Docker Image

> ⚠️ **IMPORTANT — Docker Desktop must be running BEFORE this step.**
>
> Check your Windows **system tray** (bottom right corner near the clock).
> You must see the **whale icon** there.
>
> **If you do NOT see the whale icon:**
> 1. Press **Windows key**
> 2. Search **Docker Desktop**
> 3. Click to open it
> 4. Wait until you see **"Docker Desktop is running"** at the bottom of the app
> 5. Then come back and continue
>
> **If Docker Desktop is NOT running — you will get this error:**
> ```
> error during connect: This error may indicate that the docker daemon is not running.
> ```

Make sure you are in the **project root** folder (not inside src/):

```bash
pwd
```

**You will see:**
```
/c/Users/Suresh D R/Desktop/fraud-detection-complete
```

Now build the image:

```bash
docker build -t fraud-detection-app:v1.0 .
```

**You will see Docker building step by step:**
```
[+] Building 65.3s (8/8) FINISHED
 => [1/5] FROM docker.io/library/python:3.10-slim
 => [2/5] WORKDIR /app
 => [3/5] COPY requirements.txt .
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => [5/5] COPY . .
 => exporting to image
 => naming to fraud-detection-app:v1.0
```

Wait 2–3 minutes for first build (downloads Python + libraries).

**Verify the image was created:**
```bash
docker images
```

**You will see:**
```
REPOSITORY             TAG     IMAGE ID       CREATED         SIZE
fraud-detection-app    v1.0    abc123def456   1 minute ago    892MB
```

Your Docker image is ready on your laptop. ✅

---

## STEP 12 — Run Streamlit App INSIDE Docker

```bash
docker run -p 8501:8501 fraud-detection-app:v1.0
```

**You will see:**
```
  You can now view your Streamlit app in your browser.

  Network URL: http://0.0.0.0:8501
```

Open browser → go to:
```
http://localhost:8501
```

**Same Streamlit app opens — but now everything runs INSIDE Docker!**

- Your laptop just shows the browser
- Python, Streamlit, the model, predictions — all running inside the container

Test the same predictions — exact same results. ✅

**Stop the container:** Press `Ctrl + C`

**Run in background (optional):**
```bash
docker run -d -p 8501:8501 --name fraud-app fraud-detection-app:v1.0

# See it running
docker ps

# See logs
docker logs fraud-app

# Stop it
docker stop fraud-app

# Remove it
docker rm fraud-app
```

---

## STEP 13 — Push Code to GitHub

### Create repo on GitHub
1. Go to `https://github.com`
2. Click **+** → **New repository**
3. Name: `fraud-detection`
4. Set to **Public** → click **Create repository**
5. Copy the URL: `https://github.com/your-username/fraud-detection.git`

### Push from terminal

```bash
git init
git add .
```

**Check what is staged:**
```bash
git status
```

**You will see your code files — but NOT data/ or models/ — .gitignore is working ✅**

```bash
git commit -m "Initial commit — fraud detection with Docker"
git branch -M main
git remote add origin https://github.com/your-username/fraud-detection.git
git push -u origin main
```

When asked for password → use your **Personal Access Token** (not GitHub password).

Go to GitHub → refresh → all files visible. `data/` and `models/` are NOT there ✅

---

## STEP 14 — Push Docker Image to ECR

### 14a — Install AWS CLI
```bash
aws --version
```

If not installed → go to `https://aws.amazon.com/cli/` → download → install.

### 14b — Configure AWS

```bash
aws configure
```

Enter:
```
AWS Access Key ID: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key: your-secret-key
Default region name: ap-south-1
Default output format: json
```

Verify:
```bash
aws sts get-caller-identity
```

**You will see your account ID.**

### 14c — Create ECR Repository

```bash
aws ecr create-repository \
    --repository-name fraud-detection \
    --region ap-south-1
```

**You will see:**
```json
{
    "repository": {
        "repositoryUri": "123456789012.dkr.ecr.ap-south-1.amazonaws.com/fraud-detection"
    }
}
```

**Copy the `repositoryUri`.**

### 14d — Login to ECR

```bash
aws ecr get-login-password --region ap-south-1 | \
docker login --username AWS --password-stdin \
123456789012.dkr.ecr.ap-south-1.amazonaws.com
```

**You will see:**
```
Login Succeeded ✅
```

### 14e — Tag and Push

```bash
# Tag your image with ECR URL
docker tag fraud-detection-app:v1.0 \
123456789012.dkr.ecr.ap-south-1.amazonaws.com/fraud-detection:v1.0

docker tag fraud-detection-app:v1.0 \
123456789012.dkr.ecr.ap-south-1.amazonaws.com/fraud-detection:latest

# Push both tags
docker push 123456789012.dkr.ecr.ap-south-1.amazonaws.com/fraud-detection:v1.0
docker push 123456789012.dkr.ecr.ap-south-1.amazonaws.com/fraud-detection:latest
```

**You will see:**
```
v1.0: digest: sha256:abc123... size: 892MB
Pushed ✅
```

---

## STEP 15 — Run App from ECR Image

```bash
# Pull from ECR
docker pull 123456789012.dkr.ecr.ap-south-1.amazonaws.com/fraud-detection:latest

# Run it
docker run -p 8501:8501 \
123456789012.dkr.ecr.ap-south-1.amazonaws.com/fraud-detection:latest
```

Open browser → `http://localhost:8501`

**Same Streamlit app — now running from ECR image!** ✅

Anyone with AWS access can pull this image and run it on any server.

---

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `touch not recognized` | Using CMD not Git Bash | Switch to Git Bash |
| `(venv)` not showing | Not activated | `source venv/Scripts/activate` |
| `Model not found` | pkl missing | Run `python src/train.py` first |
| `Cannot connect to Docker daemon` | Docker Desktop not running | Open Docker Desktop → wait for whale icon in system tray |
| `port 8501 already in use` | Another app on same port | `docker run -p 8502:8501 ...` |
| `src refspec main does not match` | No commit yet | `git add . && git commit -m "msg"` first |
| `Authentication failed` (GitHub) | Wrong password | Use Personal Access Token |
| `denied: not authorized` (ECR) | ECR login expired | Run `aws ecr get-login-password...` again |
| `ModuleNotFoundError: predict` | Wrong folder | Make sure `src/app.py` exists |

---

## All Commands — Quick Reference

```bash
# ── Setup ──────────────────────────────────────────
python -m venv venv
source venv/Scripts/activate      # Windows
source venv/bin/activate           # Mac/Linux
pip install -r requirements.txt

# ── Run ML pipeline ────────────────────────────────
cd src
python generate_data.py
python train.py
python predict.py
cd ..
pytest tests/test_model.py -v
streamlit run src/app.py

# ── Docker ─────────────────────────────────────────
docker build -t fraud-detection-app:v1.0 .
docker run -p 8501:8501 fraud-detection-app:v1.0
docker run -d -p 8501:8501 --name fraud-app fraud-detection-app:v1.0
docker ps
docker logs fraud-app
docker stop fraud-app
docker rm fraud-app
docker images
docker rmi fraud-detection-app:v1.0

# ── Git ────────────────────────────────────────────
git init
git add .
git status
git commit -m "message"
git branch -M main
git remote add origin <url>
git push -u origin main
git push

# ── ECR ────────────────────────────────────────────
aws ecr create-repository --repository-name fraud-detection --region ap-south-1
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin <ECR_URL>
docker tag fraud-detection-app:v1.0 <ECR_URL>/fraud-detection:v1.0
docker push <ECR_URL>/fraud-detection:v1.0
docker pull <ECR_URL>/fraud-detection:latest
docker run -p 8501:8501 <ECR_URL>/fraud-detection:latest
```

---

*MLOps Syllabus — Deploy and Retrain ML Models on AWS*
*Author: Suresh D R | AI Product Developer & Technology Mentor*
