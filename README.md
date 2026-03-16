# AuthenticEye
Can a model tell what the human eye can’t?AuthenticEye is a deep learning system that classifies images as AI-generated or real — with confidence scoring, architecture benchmarking, and a live web interface.
🧠 The Problem
AI-generated images have reached a level of realism that makes visual detection nearly impossible for humans. This has significant implications for:
	∙	Media integrity — fake images presented as news
	∙	Identity fraud — synthetic faces on forged documents
	∙	Content moderation — platforms flooded with AI-generated synthetic media
Adobe, Google, and Meta are all actively investing in detection systems. AuthenticEye is my approach to the same problem.

AuthenticEye/
│
├── model/
│   ├── train_efficientnet.py       # Transfer learning pipeline
│   ├── train_vit.py                # Vision Transformer pipeline
│   ├── evaluate.py                 # Benchmarking & metrics
│   └── saved_models/               # Trained weights
│
├── app/
│   ├── app.py                      # Flask web application
│   ├── templates/
│   │   └── index.html              # Upload & results UI
│   └── static/
│
├── data/
│   ├── real/                       # Real image samples
│   └── ai_generated/               # AI-generated image samples
│
├── notebooks/
│   └── EDA_and_Experiments.ipynb   # Exploratory analysis & ablations
│
├── requirements.txt
└── README.md


git clone https://github.com/ishika-wadhawan/AuthenticEye.git
cd AuthenticEye


🛠️ Tech Stack
	∙	Deep Learning: PyTorch, torchvision, HuggingFace Transformers
	∙	Models: EfficientNet (Transfer Learning), Vision Transformer (ViT-B/16)
	∙	Web App: Flask, HTML/CSS
	∙	Data Processing: NumPy, Pandas, OpenCV, PIL
	∙	Visualization: Matplotlib, seaborn
