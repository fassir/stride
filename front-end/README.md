# STRIDE Frontend - Interface para Análise de Ameaças

Este é o componente frontend da aplicação STRIDE Threat Model Analyzer, fornecendo uma interface amigável para upload de imagens de arquitetura, entrada de detalhes do sistema e visualização interativa de modelos de ameaças.

## Índice

- [Visão Geral](#visão-geral)
- [Tecnologias](#tecnologias)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Configuração e Execução](#configuração-e-execução)
- [Funcionalidades](#funcionalidades)
- [Integração com o Backend](#integração-com-o-backend)
- [Visualização com Cytoscape.js](#visualização-com-cytoscapejs)
- [Exportação e Impressão](#exportação-e-impressão)
- [Personalização](#personalização)
- [Solução de Problemas](#solução-de-problemas)

## Visão Geral

O frontend do STRIDE Threat Model Analyzer oferece uma interface web que permite aos usuários:

1. Preencher informações sobre o sistema a ser analisado
2. Fazer upload de imagens da arquitetura do sistema
3. Visualizar o modelo de ameaças STRIDE gerado em formato tabular
4. Explorar ameaças e suas relações em um grafo interativo
5. Imprimir ou exportar o modelo de ameaças

## Tecnologias

- **HTML5/CSS3**: Estruturação e estilização da interface
- **JavaScript (ES6+)**: Funcionalidades dinâmicas e interação com o backend
- **Cytoscape.js**: Biblioteca para visualização e análise de grafos
- **Fetch API**: Comunicação com o backend via requisições HTTP

## Estrutura do Projeto

```
front-end/
│
├── index.html        # Página principal da aplicação
├── style.css         # Estilos da interface
└── README.md         # Documentação
```

## Configuração e Execução

O frontend é composto de arquivos estáticos e pode ser executado diretamente no navegador ou através de um servidor web simples.

### Execução Direta

Simplesmente abra o arquivo `index.html` em um navegador moderno:

```bash
# No Windows
start index.html

# No macOS
open index.html

# No Linux
xdg-open index.html
```

### Utilizando um Servidor Local (Opcional)

Para evitar possíveis problemas com CORS, você pode servir os arquivos usando um servidor local:

```bash
# Usando o módulo http-server do Node.js
npx http-server .

# Usando o servidor embutido do Python
python -m http.server 8080
```

## Funcionalidades

### Formulário de Entrada

O formulário coleta as seguintes informações:

- **Tipo de Aplicação**: Web, mobile, desktop, IoT, etc.
- **Métodos de Autenticação**: OAuth, JWT, cookies, etc.
- **Exposição na Internet**: Se a aplicação é exposta externamente
- **Dados Sensíveis**: Tipos de dados sensíveis processados
- **Descrição da Aplicação**: Detalhes sobre o funcionamento do sistema
- **Imagem da Arquitetura**: Diagrama visual da arquitetura do sistema

### Visualização de Resultados

Os resultados são apresentados em dois formatos:

1. **Tabela de Ameaças**: Listagem detalhada com Tipo de Ameaça, Cenário e Impacto Potencial
2. **Grafo Interativo**: Visualização das ameaças e suas relações como um grafo navegável

### Funcionalidades Adicionais

- **Sugestões de Melhoria**: Recomendações para aprimorar a análise
- **Exportação do Grafo**: Captura do grafo para impressão ou salvamento

## Integração com o Backend

O frontend se comunica com o backend através de requisições HTTP:

```javascript
// Exemplo de envio do formulário para o backend
const formData = new FormData(form);
const response = await fetch('http://localhost:8001/analisar_ameacas/', {
  method: 'POST',
  body: formData
});
const result = await response.json();
```

> **Nota**: Por padrão, o frontend espera que o backend esteja rodando em `http://localhost:8001`. Caso o backend esteja em outro endereço, será necessário ajustar a URL nas requisições.

## Visualização com Cytoscape.js

O frontend utiliza Cytoscape.js para criar uma visualização interativa do modelo de ameaças:

- **Nós**: Representam tipos de ameaças e cenários específicos
- **Arestas**: Conectam tipos de ameaças aos cenários, com rótulos indicando impactos
- **Interatividade**: Arrastar nós, zoom, seleção, etc.

A visualização é gerada automaticamente a partir do modelo de ameaças retornado pelo backend:

```javascript
// Exemplo simplificado de criação do grafo
cy = cytoscape({
  container: document.getElementById('cy'),
  elements: [...nodes, ...edges],
  style: [
    { selector: 'node', style: { 'label': 'data(label)', 'background-color': '#E94D5F' } },
    { selector: 'edge', style: { 'label': 'data(label)', 'line-color': '#0077B5' } }
  ],
  layout: { name: 'cose' }
});
```

## Exportação e Impressão

O botão "Imprimir Grafo" permite capturar o estado atual da visualização:

1. Converte o grafo para uma imagem PNG
2. Abre uma nova janela do navegador com a imagem
3. Aciona a função de impressão do navegador

Isso possibilita:
- Salvar o grafo como PDF
- Imprimir em papel
- Capturar uma imagem para documentação

## Personalização

### Estilos Visuais

Os estilos da interface podem ser facilmente personalizados editando o arquivo `style.css`:

- Cores e temas
- Dimensões de elementos
- Fontes e tipografia
- Layout responsivo

### Visualização do Grafo

Os estilos do grafo Cytoscape podem ser ajustados no código JavaScript:

- Cores de nós e arestas
- Formatos e tamanhos
- Estilo de rótulos
- Algoritmos de layout

## Solução de Problemas

### Erro de Conexão com o Backend

- Verifique se o backend está rodando e acessível na URL configurada
- Confirme se não há problemas de CORS (Cross-Origin Resource Sharing)
- Verifique o console do navegador para mensagens de erro detalhadas

### Problemas com a Visualização do Grafo

- Certifique-se de que o modelo de ameaças contém dados válidos
- Verifique se a biblioteca Cytoscape.js está sendo carregada corretamente
- Tente layouts alternativos se o grafo estiver muito congestionado

### Navegadores Suportados

A aplicação funciona melhor em navegadores modernos:
- Google Chrome (recomendado)
- Mozilla Firefox
- Microsoft Edge
- Safari

Navegadores mais antigos podem não suportar todas as funcionalidades.
