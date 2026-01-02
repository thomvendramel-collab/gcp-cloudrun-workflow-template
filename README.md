# GCP Cloud Run Workflow Template

Use esse workflow para fazer deploy automático de aplicações Docker no Google Cloud Run via GitHub Actions.

## O que esse workflow faz

1. **Build da imagem Docker** - Constrói a imagem da sua aplicação
2. **Push para Artifact Registry** - Envia a imagem para o Google Artifact Registry
3. **Deploy no Cloud Run** - Implanta a aplicação no Google Cloud Run

## Como usar

### 1. Copie o arquivo de workflow

Copie o arquivo `.github/workflows/deploy-cloudrun.yml` para o seu repositório.

### 2. Configure as variáveis

Edite o arquivo e altere as seguintes variáveis no bloco `env`:

```yaml
env:
  PROJECT_ID: ${{ secrets.GCP_PROJECT_ID }}
  REGION: us-central1                    # Região do Cloud Run
  SERVICE_NAME: your-service-name        # Nome do seu serviço
  REPOSITORY: your-artifact-registry     # Nome do seu Artifact Registry
```

### 3. Configure os secrets no GitHub

Vá em **Settings > Secrets and variables > Actions** no seu repositório e adicione:

| Secret | Descrição |
|--------|-----------|
| `GCP_PROJECT_ID` | ID do seu projeto no Google Cloud |
| `GCP_SA_KEY` | JSON da chave da Service Account |

### 4. Pré-requisitos no GCP

- Artifact Registry configurado
- Cloud Run API habilitada
- Service Account com as permissões:
  - `roles/run.admin`
  - `roles/storage.admin`
  - `roles/artifactregistry.writer`

## Estrutura

```
.github/
└── workflows/
    └── deploy-cloudrun.yml
```

## Licença

MIT - Sinta-se livre para usar e modificar.
