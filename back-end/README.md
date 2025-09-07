# STRIDE Backend - Análise de Ameaças com Azure OpenAI

Este é o componente backend da aplicação STRIDE Threat Model Analyzer, responsável por processar imagens de arquitetura de sistemas e gerar modelos de ameaças baseados na metodologia STRIDE utilizando Azure OpenAI.

## Índice

- [Visão Geral](#visão-geral)
- [Tecnologias](#tecnologias)
- [Configuração](#configuração)
- [API Endpoints](#api-endpoints)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Integração com Azure OpenAI](#integração-com-azure-openai)
- [Executando o Projeto](#executando-o-projeto)
- [Exemplo de Resposta](#exemplo-de-resposta)
- [Solução de Problemas](#solução-de-problemas)

## Visão Geral

O backend do STRIDE Threat Model Analyzer utiliza FastAPI para criar uma API RESTful que:

1. Recebe uploads de imagens de arquitetura de sistemas
2. Coleta informações sobre o sistema a ser analisado
3. Utiliza o Azure OpenAI para gerar modelos de ameaças STRIDE abrangentes
4. Retorna o modelo de ameaças em formato JSON para visualização no frontend

## Tecnologias

- **FastAPI**: Framework web de alta performance para APIs com Python
- **Azure OpenAI**: Serviço para geração de conteúdo usando modelos de linguagem avançados
- **Python 3.10+**: Linguagem de programação utilizada
- **Uvicorn**: Servidor ASGI para servir a aplicação FastAPI
- **python-dotenv**: Para gerenciamento de variáveis de ambiente

## Configuração

### Pré-requisitos

- Python 3.10 ou superior
- Conta Azure com serviço Azure OpenAI configurado
- Deployment do modelo GPT ativo no Azure OpenAI

### Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/stride-demo.git
   cd stride-demo/backend
   ```

2. Crie e ative um ambiente virtual:
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # Linux/Mac
   source .venv/bin/activate
   ```

3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure as variáveis de ambiente:
   - Crie um arquivo `.env` baseado no `.env.example`
   - Preencha com suas credenciais do Azure OpenAI

```env
AZURE_OPENAI_API_KEY=sua-chave-api
AZURE_OPENAI_ENDPOINT=https://seu-recurso.openai.azure.com/
AZURE_OPENAI_API_VERSION=2023-05-15
AZURE_OPENAI_DEPLOYMENT_NAME=nome-do-seu-deployment
```

## API Endpoints

### POST /analisar_ameacas/

Analisa um sistema e retorna um modelo de ameaças STRIDE.

**Parâmetros do Form:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| tipo_aplicacao | string | Tipo de aplicação (web, mobile, desktop, etc.) |
| autenticacao | string | Métodos de autenticação utilizados |
| acesso_internet | string | Se a aplicação é exposta na internet ("Sim" ou "Não") |
| dados_sensiveis | string | Tipos de dados sensíveis processados |
| descricao_aplicacao | string | Descrição detalhada da aplicação |
| imagem | file | Imagem da arquitetura do sistema (PNG, JPEG, etc.) |

**Resposta:**
- Formato: JSON
- Contém:
  - `threat_model`: Array com o modelo de ameaças (tipo, cenário, impacto)
  - `improvement_suggestions`: Sugestões para melhorar o modelo

## Estrutura do Projeto

```
backend/
│
├── main.py              # Código principal da API
├── requirements.txt     # Dependências do projeto
├── .env.example         # Exemplo de configuração de variáveis de ambiente
├── .env                 # Variáveis de ambiente (não versionado)
└── uploads/             # Diretório para armazenar imagens enviadas
```

## Integração com Azure OpenAI

O backend utiliza a biblioteca oficial `openai` para se comunicar com o Azure OpenAI. A integração:

1. Converte a imagem enviada para base64
2. Cria um prompt detalhado com as informações do sistema
3. Envia a imagem e o prompt para o serviço Azure OpenAI
4. Processa a resposta para retornar o modelo de ameaças em formato JSON

## Executando o Projeto

1. Certifique-se de que as variáveis de ambiente estão configuradas
2. Execute o servidor:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8001
```

3. A API estará disponível em `http://localhost:8001`
4. Para testar os endpoints, você pode usar o Swagger UI em `http://localhost:8001/docs`

## Exemplo de Resposta

```json
{
  "threat_model": [
    {
      "Threat Type": "Spoofing",
      "Scenario": "Um atacante pode se passar por um usuário legítimo obtendo credenciais vazadas",
      "Potential Impact": "Acesso não autorizado ao sistema e dados sensíveis"
    },
    {
      "Threat Type": "Tampering",
      "Scenario": "Modificação de dados durante a transmissão",
      "Potential Impact": "Comprometimento da integridade dos dados"
    }
  ],
  "improvement_suggestions": [
    "Forneça mais detalhes sobre o processo de autenticação",
    "Descreva os mecanismos de criptografia utilizados"
  ]
}
```

## Solução de Problemas

### Erro de Conexão com Azure OpenAI

- Verifique se as credenciais no arquivo `.env` estão corretas
- Confirme se o deployment especificado está ativo no Azure OpenAI
- Verifique se a versão da API está correta e é suportada

### Erro ao Processar Imagem

- Certifique-se de que a imagem enviada está em um formato suportado (PNG, JPEG, etc.)
- Verifique se o tamanho da imagem não excede os limites do Azure OpenAI

### Timeout na Resposta

- Modelos de linguagem grandes podem demorar para processar. Considere aumentar o timeout do cliente se necessário.
