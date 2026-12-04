# Visual-Task-Factory
Visual Task Factory



''Task


agrivision_bench/
├── agrivision/
│   ├── __init__.py
│   ├── __main__.py
│   ├── generator.py
│   ├── questions.py
│   ├── scoring.py
│   ├── model.py
│   └── pipeline.py
├── requirements.txt
└── README.md

3. What the pipeline implements
1. Synthetic image generation
   
   Generates randomized agricultural plots with crop rows, irrigation emitters, wet soil and anomalies.
2. Automated question generation
   
   Creates questions covering counting, localization, measurement, anomaly detection and spatial reasoning.
3. Independent ground-truth generation
   
   Derives reference answers from the original scene geometry and annotations, independently of evaluated AI models.
4. Frontier model evaluation
   
   Includes an OpenAI multimodal model adapter, with an extensible interface for other providers.
5. Automated scoring
   
   Computes exact-match accuracy, numerical measurement error and capability-wise performance.

   Run the project

   # Install dependencies
pip install -r requirements.txt

# Generate 100 synthetic images
python -m agrivision generate --out data --n 100 --seed 42

# Validate images and ground truth
python -m agrivision validate --data data

# Inspect generated questions
python -m agrivision inspect --data data

# Evaluate a multimodal model
export OPENAI_API_KEY="YOUR_API_KEY"

python -m agrivision evaluate \
  --data data \
  --model gpt-4.1-mini \
  --out results.jsonl

<img width="469" height="469" alt="image" src="https://github.com/user-attachments/assets/ae28f347-4d6d-41ab-bf92-fffc55cf88a7" />

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/36dd5875-9272-40cb-8856-b62d1bc64bfc" />

<img width="1024" height="683" alt="image" src="https://github.com/user-attachments/assets/2d143e35-7810-4a00-9e3d-cbb2914ff381" />




  I executed the generation and validation pipeline successfully on 3 sample scenes, producing 23 visual-understanding tasks.
5. Expected research outcomes
The benchmark can produce a comparative evaluation across:

Capability	                         Evaluation metric
Object counting	                     Accuracy
Spatial reasoning	                   Accuracy
Anomaly detection	                   Precision / recall
Localization	                       Row identification accuracy
Visual measurement	                 Absolute percentage error

Important research distinction: The current implementation provides controlled synthetic imagery and geometry-derived reference labels. It is a benchmark prototype, not yet a validated real-world agricultural dataset. Real-world validation should follow using independently annotated farm images.

My recommendation is to position this as AgriVision-Bench: A Synthetic Benchmark for Evaluating Visual Reasoning and Spatial Intelligence in Frontier Multimodal Models.

This gives the project a clear research contribution: measuring whether AI models can understand visual evidence well enough to support consequential decisions in precision agriculture.



