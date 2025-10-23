# DeepSeek Local Chat (CMD Version)

This project allows you to run *DeepSeek-V3.2-Exp* locally on your machine without using any API.  
It provides a simple *Command-Line Interface (CLI)* to chat with either a *Simple Medical Assistant* or an *Advanced Research Assistant*.

---

## Features

- Chat with DeepSeek locally via CMD  
- Choose between *Simple* or *Advanced* medical assistant  
- Runs entirely offline (after downloading the model)  
- Keeps chat history in memory per session  
- Easy to customize or extend  

---

## Requirements

Before running, make sure you have Python *3.9+* installed.

Install the required packages:
```bash
pip install -r requirements.txt
```
## Download the model

You can download DeepSeek-V3.2-Exp from https://huggingface.co/deepseek-ai/DeepSeek-V3.2-Exp

Use Git LFS to clone it:
```bash
git lfs install
git clone https://huggingface.co/deepseek-ai/DeepSeek-V3.2-Exp 
```

If you already have the model locally, update the path inside the code:

```bash
MODEL_NAME = "path/to/DeepSeek-V3.2-Exp"
```

## How to run
Run the program locally:
```bash
python app.py
```

## Project structure:
```bash
DeepSeek_Local_Chat/
│
├── main.py              # Main CLI script
├── requirements.txt     # Dependencies
└── README.md            # This file
```