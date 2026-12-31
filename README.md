<p>
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./profile-still.svg">
    <img src="./profile-signal.svg" width="100%" alt="Samarth Choudhar — Generative AI and Python backend engineering">
  </picture>
</p>

I'm Samarth, Founder & CTO at [Bharti Nexus Technologies](https://www.bhartinexus.in) in Pune, India. I build AI applications and the Python services behind them, from document search for support teams to speech isolation in videos.

[LinkedIn](https://www.linkedin.com/in/samarth-choudhar-516b692b3/) · [Email](mailto:samarthchoudhar56@gmail.com) · [All repositories](https://github.com/samarth3394?tab=repositories)

## Selected projects

### [Smart Company Assistant](https://github.com/samarth3394/Smart-Company-Assistant)

I built a support assistant that answers policy questions, looks up sample orders and turns conversations into structured tickets. LangGraph routes each request, and the RAG pipeline uses FAISS to find relevant passages for Gemini.

[Request routing](https://github.com/samarth3394/Smart-Company-Assistant/blob/main/src/graph.py) · [Document indexing](https://github.com/samarth3394/Smart-Company-Assistant/blob/main/src/ingest.py)

### [Neural Network Architecture Studio](https://github.com/samarth3394/Neural-Network-Architecture-Studio-NNAS-)

Draw a network in the editor and the backend checks tensor shapes layer by layer before compiling the graph into a PyTorch model.

[Graph compiler](https://github.com/samarth3394/Neural-Network-Architecture-Studio-NNAS-/blob/main/backend/app/ml/compiler.py) · [Model tests](https://github.com/samarth3394/Neural-Network-Architecture-Studio-NNAS-/blob/main/backend/tests/test_ml_core.py)

### [Voice Cleaner](https://github.com/samarth3394/Video-Background-Noice-Remover-Agent)

This Flask app isolates speech in videos with Demucs and replaces the audio track with FFmpeg. Celery workers process uploads in the background using a Redis queue.

[Audio pipeline](https://github.com/samarth3394/Video-Background-Noice-Remover-Agent/blob/main/remove_bg_noise.py) · [Background jobs](https://github.com/samarth3394/Video-Background-Noice-Remover-Agent/blob/main/tasks.py)
