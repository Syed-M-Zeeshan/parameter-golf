---
description: Set up RunPod for Parameter Golf training
---

# RunPod Setup Workflow

## 1. Add SSH Key to RunPod
1. Go to https://console.runpod.io/
2. Sign up / log in
3. Click **Settings** (left sidebar) → **SSH Keys**
4. Paste your public key and save

## 2. Create a Pod
- Use the official template: https://console.runpod.io/deploy?template=y5cejece4j&ref=nl2r56th
- For testing: pick **1x H100 SXM** ($3.29/hr)
- For submission: pick **8x H100 SXM** (~$20/hr)
- Enable **SSH Terminal Access**
- Deploy

## 3. Get SSH Connection Info
- Once the pod is running, click **Connect** → **SSH over exposed TCP**
- You'll get something like: `ssh root@X.X.X.X -p XXXXX -i ~/.ssh/id_ed25519`

## 4. Connect and Set Up
// turbo
```bash
ssh root@<IP> -p <PORT> -i ~/.ssh/id_ed25519
```

On the remote machine:
```bash
cd /workspace
git clone https://github.com/openai/parameter-golf.git
cd parameter-golf
```

## 5. Download Dataset
```bash
python3 data/cached_challenge_fineweb.py --variant sp1024
```

## 6. Copy Gold Script to Remote
From your local machine (new terminal):
```bash
scp -P <PORT> -i ~/.ssh/id_ed25519 train_gpt_gold.py root@<IP>:/workspace/parameter-golf/
```

## 7. Run Smoke Test (1x GPU)
```bash
RUN_ID=gold_smoke \
DATA_PATH=./data/datasets/fineweb10B_sp1024 \
TOKENIZER_PATH=./data/tokenizers/fineweb_1024_bpe.model \
VOCAB_SIZE=1024 \
VAL_LOSS_EVERY=200 \
TRAIN_LOG_EVERY=50 \
torchrun --standalone --nproc_per_node=1 train_gpt_gold.py
```

## 8. Run Official Submission (8x GPU)
```bash
RUN_ID=gold_submission \
DATA_PATH=./data/datasets/fineweb10B_sp1024 \
TOKENIZER_PATH=./data/tokenizers/fineweb_1024_bpe.model \
VOCAB_SIZE=1024 \
VAL_LOSS_EVERY=200 \
TRAIN_LOG_EVERY=50 \
torchrun --standalone --nproc_per_node=8 train_gpt_gold.py
```
