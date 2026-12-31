<p>
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./profile-still.svg">
    <img src="./profile-signal.svg" width="100%" alt="Samarth Choudhar — Generative AI and Python backend engineering">
  </picture>
</p>

I'm Samarth, Founder & CTO at [Bharti Nexus Technologies](https://www.bhartinexus.in) in Pune, India. I build AI applications and the Python services behind them, from document search for support teams to speech isolation in videos.

[LinkedIn](https://www.linkedin.com/in/samarth-choudhar-516b692b3/) · [Email](mailto:samarthchoudhar56@gmail.com) · [All repositories](https://github.com/samarth3394?tab=repositories)

## Selected projects

### BREXAL

BREXAL helps developers catch errors before deployment and monitor uptime in production. Its source maps trace errors in minified JavaScript back to the original file and line.

[Python SDK](https://pypi.org/project/brexal/) · [Node.js SDK](https://www.npmjs.com/package/brexal-node)

### [Neural Network Architecture Studio](https://github.com/samarth3394/Neural-Network-Architecture-Studio-NNAS-)

Draw a network in the editor and the backend checks tensor shapes layer by layer before compiling the graph into a PyTorch model.

[Graph compiler](https://github.com/samarth3394/Neural-Network-Architecture-Studio-NNAS-/blob/main/backend/app/ml/compiler.py) · [Model tests](https://github.com/samarth3394/Neural-Network-Architecture-Studio-NNAS-/blob/main/backend/tests/test_ml_core.py)

### [CodeMap](https://github.com/samarth3394/CodeMap)

CodeMap helps developers explore the structure of a Python project. Its FastAPI backend parses uploaded source files without running them and counts modules, classes and functions.

[Source analysis](https://github.com/samarth3394/CodeMap/blob/main/backend/app/services/zip_service.py) · [Upload tests](https://github.com/samarth3394/CodeMap/blob/main/backend/tests/test_upload_security.py)

### [Smart Company Assistant](https://github.com/samarth3394/Smart-Company-Assistant)

I built a support assistant that answers policy questions, looks up sample orders and turns conversations into structured tickets. LangGraph routes each request, and the RAG pipeline uses FAISS to find relevant passages for Gemini.

[Request routing](https://github.com/samarth3394/Smart-Company-Assistant/blob/main/src/graph.py) · [Document indexing](https://github.com/samarth3394/Smart-Company-Assistant/blob/main/src/ingest.py)

### [FloodSense](https://github.com/samarth3394/-FloodSense)

This prototype uses a PyTorch GRU to estimate heavy rainfall risk at 36 locations across Maharashtra for the next 24, 48 and 72 hours. It uses rainfall thresholds as a proxy for flooding.

[GRU model](https://github.com/samarth3394/-FloodSense/blob/main/ml/models/gru_model.py) · [FastAPI service](https://github.com/samarth3394/-FloodSense/blob/main/backend/app/services/model_service.py)

### [Voice Cleaner](https://github.com/samarth3394/Video-Background-Noice-Remover-Agent)

This Flask app isolates speech in videos with Demucs and replaces the audio track with FFmpeg. Celery workers process uploads in the background using a Redis queue.

[Audio pipeline](https://github.com/samarth3394/Video-Background-Noice-Remover-Agent/blob/main/remove_bg_noise.py) · [Background jobs](https://github.com/samarth3394/Video-Background-Noice-Remover-Agent/blob/main/tasks.py)
