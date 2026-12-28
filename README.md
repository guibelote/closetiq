# 👕 Closetiq — combinação inteligente de roupas

Protótipo de uma API que monta combinações de roupas e pontua a compatibilidade entre as peças, considerando harmonia de cores e temperatura. A ideia é explorar como regras de estilo podem virar um motor de recomendação simples e explicável.

## Como funciona

O endpoint `POST /generate-look` recebe o contexto (como estilo desejado e temperatura) e retorna uma combinação de peças com uma pontuação de compatibilidade, calculada pelo motor de regras no backend.

## Estrutura

```
closetiq/
├── backend/
│   └── app/
│       ├── main.py               # aplicação FastAPI
│       ├── routes/look_routes.py # endpoint de geração de looks
│       └── services/             # combinação de peças e pontuação
├── frontend/
│   └── index.html                # interface para chamar a API
└── requirements.txt
```

## Como executar

Requer Python 3.10+.

```bash
pip install -r requirements.txt
cd backend
uvicorn app.main:app --reload
```

A documentação interativa da API fica em `http://127.0.0.1:8000/docs`. Para abrir a interface, sirva a pasta `frontend/` em outro terminal:

```bash
cd frontend
python -m http.server 5500
```

## Tecnologias

Python · FastAPI · Uvicorn · HTML/CSS/JavaScript

## Próximos passos

- Cadastro de peças pelo usuário, com persistência em banco de dados
- Pontuação por estilo e ocasião, além de cores e temperatura
- Recomendação com Machine Learning a partir do histórico de combinações aceitas
- Testes automatizados e configuração de CORS para a interface

---

Feito por [Guilherme Belote](https://github.com/guibelote) · [LinkedIn](https://www.linkedin.com/in/guilherme-belote/)
