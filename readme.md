# STRIDE Threat Model Analyzer

Este projeto é uma solução completa para análise de ameaças baseada na metodologia STRIDE, composta por um backend em FastAPI (Python) e um front-end em HTML/CSS/JS com visualização de ameaças usando Cytoscape.js.

## Índice

- [Visão Geral](#visão-geral)
- [Metodologia STRIDE](#metodologia-stride)
- [Arquitetura da Solução](#arquitetura-da-solução)
- [Componentes](#componentes)
  - [Backend](#backend)
  - [Frontend](#frontend)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e Configuração](#instalação-e-configuração)
- [Executando o Projeto](#executando-o-projeto)
- [Uso da Aplicação](#uso-da-aplicação)
- [Azure OpenAI Integration](#azure-openai-integration)
- [Documentações Específicas](#documentações-específicas)
- [Solução de Problemas](#solução-de-problemas)
- [Roadmap](#roadmap)
- [Contribuições](#contribuições)
- [Licença](#licença)

## Visão Geral

O STRIDE Threat Model Analyzer é uma ferramenta que permite aos desenvolvedores, arquitetos e profissionais de segurança analisar sistemas e aplicações para identificar potenciais ameaças de segurança. A ferramenta combina upload de imagens de arquitetura com descrições textuais para gerar automaticamente um modelo de ameaças abrangente.

A aplicação utiliza o poder do Azure OpenAI para analisar o sistema e gerar ameaças específicas para cada categoria do modelo STRIDE, apresentando-as tanto em formato tabular quanto em um grafo interativo.

## Metodologia STRIDE

STRIDE é um modelo de classificação de ameaças desenvolvido pela Microsoft, onde cada letra representa uma categoria de ameaça:

- **S**poofing (Falsificação de identidade)
- **T**ampering (Adulteração)
- **R**epudiation (Repúdio)
- **I**nformation Disclosure (Divulgação de informações)
- **D**enial of Service (Negação de serviço)
- **E**levation of Privilege (Elevação de privilégio)

Esta metodologia permite uma análise sistemática e abrangente de possíveis vulnerabilidades em sistemas.

## Arquitetura da Solução

A solução é composta por dois componentes principais que se comunicam via API REST:

```
┌────────────────┐         ┌─────────────────┐         ┌────────────────┐
│                │         │                 │         │                │
│    Frontend    │ ◄─────► │     Backend     │ ◄─────► │   Azure OpenAI  │
│  (HTML/JS/CSS) │   API   │    (FastAPI)    │  REST   │     Service    │
│                │         │                 │         │                │
└────────────────┘         └─────────────────┘         └────────────────┘
```

## Componentes

### Backend

O backend é construído com FastAPI (Python) e gerencia:

- Recebimento de imagens e informações do sistema
- Comunicação com Azure OpenAI
- Processamento do modelo de ameaças
- Exposição de API REST para o frontend

Para mais detalhes sobre o backend, consulte a [documentação específica do backend](./back-end/README.md).

### Frontend

O frontend é construído com HTML, CSS e JavaScript vanilla, oferecendo:

- Interface para entrada de dados do sistema
- Upload de imagens de arquitetura
- Visualização tabular do modelo de ameaças
- Visualização interativa em grafo usando Cytoscape.js
- Funcionalidade de impressão/exportação

Para mais detalhes sobre o frontend, consulte a [documentação específica do frontend](./front-end/README.md).

## Pré-requisitos

Para executar o projeto completo, você precisará de:

- Python 3.10 ou superior
- Conta Azure com serviço Azure OpenAI configurado
- Navegador web moderno (Chrome, Firefox, Edge, Safari)
- Conexão com internet (para acessar Azure OpenAI)

## Instalação e Configuração

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/stride-demo.git
   cd stride-demo
   ```

2. Configure o backend (detalhes completos na [documentação do backend](./back-end/README.md)):
   ```bash
   cd back-end
   python -m venv .venv
   .venv\Scripts\activate  # Windows
   source .venv/bin/activate  # Linux/Mac
   pip install -r requirements.txt
   # Configure o arquivo .env com suas credenciais do Azure OpenAI
   ```

3. O frontend não requer instalação especial, pois utiliza arquivos estáticos HTML, CSS e JavaScript.

## Executando o Projeto

1. Inicie o backend:
   ```bash
   cd back-end
   uvicorn main:app --reload --host 0.0.0.0 --port 8001
   ```

2. Acesse o frontend:
   - Abra o arquivo `front-end/index.html` diretamente no navegador
   - Ou sirva os arquivos usando um servidor web simples:
     ```bash
     cd front-end
     python -m http.server 8080
     # Acesse http://localhost:8080 no navegador
     ```

## Uso da Aplicação

1. No frontend, preencha o formulário com as informações do sistema:
   - Tipo de aplicação
   - Métodos de autenticação
   - Exposição na internet
   - Dados sensíveis processados
   - Descrição detalhada

2. Faça upload de uma imagem da arquitetura do sistema

3. Clique em "Analisar STRIDE" e aguarde o processamento

4. Explore os resultados:
   - Sugestões de melhoria
   - Tabela com o modelo STRIDE
   - Visualização interativa em grafo

5. Use o botão "Imprimir Grafo" para exportar a visualização

## Azure OpenAI Integration

Este projeto utiliza o Azure OpenAI para gerar o modelo de ameaças. A integração:

- Usa o endpoint e chave de API configurados no `.env`
- Envia a imagem e descrição do sistema para análise
- Processa a resposta para extrair o modelo STRIDE
- Formata os resultados para visualização

Para configurar o Azure OpenAI, consulte a [documentação oficial da Microsoft](https://learn.microsoft.com/en-us/azure/cognitive-services/openai/).

## Documentações Específicas

Para informações mais detalhadas sobre cada componente:

- [Documentação do Backend](./back-end/README.md)
- [Documentação do Frontend](./front-end/README.md)

## Solução de Problemas

### Problemas de Conexão

- Verifique se o backend está rodando no endereço e porta corretos
- Confirme se as credenciais do Azure OpenAI estão configuradas corretamente
- Verifique o console do navegador e os logs do servidor para mensagens de erro

### Qualidade da Análise

- Forneça descrições detalhadas e claras do sistema
- Use imagens de arquitetura de alta qualidade e legíveis
- Inclua informações sobre autenticação, dados e fluxos

Para mais problemas específicos, consulte as seções de solução de problemas nas documentações do [backend](./back-end/README.md#solução-de-problemas) e [frontend](./front-end/README.md#solução-de-problemas).

## Roadmap

Recursos planejados para futuras versões:

- Autenticação de usuários
- Histórico de análises anteriores
- Exportação do modelo para formatos adicionais (PDF, DOCX)
- Análise comparativa entre diferentes versões de um sistema
- Interface para edição manual do modelo gerado

## Contribuições

Contribuições são bem-vindas! Para contribuir:

1. Faça um fork do repositório
2. Crie um branch para sua feature (`git checkout -b feature/nova-funcionalidade`)
3. Faça commit das alterações (`git commit -m 'Adiciona nova funcionalidade'`)
4. Faça push para o branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

## Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo LICENSE para detalhes.
