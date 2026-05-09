# Generative Deep Leaning Notebook

Personal notebooks documenting exploration into generative deep learning.

---

## Topics Covered

- Deep Learning — MLPs, CNNs, training fundamentals
- Variational Autoencoders (VAEs)
- Generative Adversarial Networks (GANs)
- Autoregressive Models
- Normalizing Flows
- Energy-Based Models
- Diffusion Models
- Transformers
- Music Generation
- World Models
- Multimodal Models

---

## Getting Started

This repo uses Docker so you don't have to wrestle with Python versions or dependencies.

### Prerequisites

- [Docker Desktop](https://docs.docker.com/get-docker/) installed and running
- A [Kaggle account](https://www.kaggle.com) and API token (needed for some datasets)

### Setup

1. Clone the repo:
```bash
git clone https://github.com/yourusername/generative-ml-notebook.git
cd generative-ml-notebook
```

2. Copy `sample.env` to `.env` and fill in your Kaggle credentials:
```bash
cp sample.env .env
```

3. Build the Docker image:
```bash
docker compose build
```

4. Start the container:
```bash
docker compose up
```

5. Open JupyterLab in your browser:
```
http://localhost:8888
```

## Notes
 
- Docker setup adapted from [davidADSP/Generative_Deep_Learning_2nd_Edition](https://github.com/davidADSP/Generative_Deep_Learning_2nd_Edition)
- Notebooks are my own implementations and annotations