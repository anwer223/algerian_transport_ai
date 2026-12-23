# Algiers transport recommendation

Hackathon project exploring multimodal route recommendations in Algiers. The Python application compares transport options using weighted criteria such as travel time, cost, comfort and environmental impact. It includes a FastAPI backend and a terminal client.

## Local setup

```sh
git clone https://github.com/anwer223/algerian_transport_ai_hackathon.git
cd algerian_transport_ai_hackathon
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn api.main:app --reload
```

On Windows, activate the environment with `.venv\Scripts\activate` instead. API documentation is available at `http://127.0.0.1:8000/docs` when the server is running.

In another terminal, with the environment activated, run `python terminal_client.py`.

This is a hackathon prototype; route estimates and external data availability should be checked before relying on its recommendations.
