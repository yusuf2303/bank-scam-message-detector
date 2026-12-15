# bank-scam-message-detector
ML system that detects scam and phishing messages impersonating banks

## Getting started

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/01_explore.ipynb
```

## Data

### SMS Spam Collection v.1 (`data/raw/SMSSpamCollection`)

- **What it is:** 5,574 English SMS messages labelled `ham` (legitimate, 4,827) or `spam` (747). Tab separated, no header: `label<TAB>message`.
- **Official source:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/228/sms+spam+collection
- **Where this copy came from:** the UCI host was not reachable from the environment that set up this repo, so the file was taken from a widely used mirror of the original file: https://raw.githubusercontent.com/justmarkham/pycon-2016-tutorial/master/data/sms.tsv (renamed to `SMSSpamCollection`). It matches the UCI description exactly: 5,574 lines, 4,827 ham, 747 spam, 477,907 bytes.
- **SHA-256:** `7d039a24a6083ed9ef0f806ebad56bbb976e3aeb8de05669173bfdc4996c239d`. To double-check, download the zip from UCI, unzip it and compare `SMSSpamCollection` against this hash.
- **License:** UCI lists this dataset under Creative Commons Attribution 4.0 (CC BY 4.0). Cite: Almeida, T.A., Gómez Hidalgo, J.M., Yamakami, A. *Contributions to the Study of SMS Spam Filtering: New Collection and Results.* DocEng 2011.
- **Rule:** files in `data/raw/` are kept exactly as downloaded. Cleaning happens in the notebooks.
