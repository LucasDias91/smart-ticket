# Smart Ticket

MVP de classificação de chamados. O texto entra no front-end, a API aplica o modelo treinado e a tela mostra a fila sugerida.

## Conteúdo

- `notebook/smart-ticket-notebook.ipynb`: treino e avaliação no Colab
- `smart-ticket-api`: FastAPI, modelo embarcado e PyTest
- `smart-ticket-web`: Angular 19
- `video/`: vídeo de apresentação

Notebook no Colab: [smart-ticket-notebook.ipynb](https://colab.research.google.com/github/LucasDias91/smart-ticket/blob/main/notebook/smart-ticket-notebook.ipynb).

O pipeline SVM fica em `smart-ticket-api/app/ml/artifacts/smart_ticket_pipeline.joblib`.

## Subir em desenvolvimento

1. `smart-ticket-api/start.bat`
2. `smart-ticket-web/start.bat`

- Front: http://127.0.0.1:4200
- Swagger: http://127.0.0.1:8000/swagger

## Testes

Na pasta `smart-ticket-api`, com o ambiente virtual ativo:

```bash
python -m pytest -v
```

O teste de desempenho recarrega o modelo, avalia o holdout e falha se acurácia, F1 weighted ou F1 macro ficarem abaixo do limite.

## Software seguro

A base de treino já mascara trechos sensíveis com `xxxx` e datas com `xx/xx/xxxx`. O MVP mantém essa disciplina.

- O modelo usa só a descrição do chamado.
- O front-end não grava o texto em `localStorage` nem em outro armazenamento do navegador.
- A API valida o tamanho do texto e carrega apenas o `.joblib` gerado neste treino.
- A categoria sugerida deve ser revisada pelo atendente.
- Em uso real, nome, CPF, telefone, e-mail e número de conta devem ser anonimizados antes de treino, log ou armazenamento.
