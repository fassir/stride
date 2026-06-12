<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F9BD4,50:2E75B6,100:16265F&height=200&section=header&text=stride&fontSize=62&fontColor=FFFFFF&fontAlignY=38&desc=Aplicação%20Web%20Fullstack%20Moderna&descAlignY=58&descSize=20&animation=fadeIn" width="100%"/>

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/html)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/css)

[![Versão Python](https://img.shields.io/badge/python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)]()
[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=flat-square)]()
[![Arquitetura](https://img.shields.io/badge/arquitetura-fullstack-2E75B6?style=flat-square)]()
[![Licença](https://img.shields.io/badge/licença-MIT-blue?style=flat-square)]()

</div>

---

## 📖 Sobre o Projeto

**Stride** é uma aplicação web fullstack com arquitetura separada em camadas: um **back-end robusto** construído com **FastAPI (Python)** e um **front-end moderno** em **HTML/CSS puro**. O projeto demonstra boas práticas de desenvolvimento web, separação de responsabilidades e design de APIs RESTful de alta performance.

> ⚡ **FastAPI** entrega performance próxima a Node.js e Go, com tipagem nativa Python, validação automática via Pydantic e documentação OpenAPI gerada automaticamente.

---

## 🗂️ Estrutura do Projeto

```
stride/
├── 📁 back-end/
│   ├── 🐍 main.py              # Aplicação FastAPI principal
│   └── 📋 requirements.txt     # Dependências Python
│
├── 📁 front-end/
│   ├── 🌐 index.html           # Interface do usuário
│   └── 🎨 style.css            # Estilos e layout
│
├── 📁 assets/
│   ├── 🖼️ logo.webp             # Logotipo da aplicação
│   └── 🖼️ footer.png           # Imagem de rodapé
│
├── 📄 README.md                # Este arquivo
├── 📄 back-end/README.md       # Documentação do back-end
└── 📄 front-end/README.md      # Documentação do front-end
```

---

## 🔧 Back-end — FastAPI

<details>
<summary>🐍 <code>main.py</code> — Estrutura da API</summary>

```python
# back-end/main.py
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from typing import Optional
import uvicorn

app = FastAPI(
    title="Stride API",
    description="API RESTful para a aplicação Stride",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc"
)

# Configuração CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Modelos de dados
class Item(BaseModel):
    id: Optional[int] = None
    name: str
    description: Optional[str] = None
    active: bool = True

# Endpoints
@app.get("/", tags=["Health"])
async def root():
    return {"message": "Stride API está rodando!", "status": "ok"}

@app.get("/health", tags=["Health"])
async def health_check():
    return {"status": "healthy", "version": "1.0.0"}

@app.get("/items", tags=["Items"])
async def list_items():
    return {"items": [], "total": 0}

@app.post("/items", tags=["Items"], status_code=201)
async def create_item(item: Item):
    return {"message": "Item criado", "data": item}

if __name__ == "__main__":
    uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
```

</details>

<details>
<summary>📋 <code>requirements.txt</code> — Dependências</summary>

```
fastapi>=0.104.0
uvicorn[standard]>=0.24.0
pydantic>=2.4.0
python-multipart>=0.0.6
httpx>=0.25.0
python-dotenv>=1.0.0
```

</details>

---

## 🎨 Front-end — HTML/CSS

<details>
<summary>🌐 Estrutura do <code>index.html</code></summary>

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Stride</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- Header com logo -->
    <header class="header">
        <img src="../assets/logo.webp" alt="Stride Logo" class="logo">
        <nav class="nav">
            <a href="#home">Início</a>
            <a href="#features">Recursos</a>
            <a href="#contact">Contato</a>
        </nav>
    </header>

    <!-- Conteúdo principal -->
    <main class="main-content">
        <section id="home" class="hero">
            <h1>Bem-vindo ao Stride</h1>
            <p>Aplicação web moderna e eficiente</p>
        </section>
    </main>

    <!-- Footer com imagem -->
    <footer class="footer">
        <img src="../assets/footer.png" alt="Footer" class="footer-img">
    </footer>
</body>
</html>
```

</details>

---

## 🏛️ Arquitetura

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENTE (Browser)                    │
│  ┌──────────────────────────────────────────────────┐  │
│  │         front-end/index.html + style.css          │  │
│  │  • Renderização HTML semântica                    │  │
│  │  • Estilos responsivos CSS                        │  │
│  │  • Requisições AJAX para a API                    │  │
│  └──────────────────────┬───────────────────────────┘  │
└─────────────────────────┼───────────────────────────────┘
                          │  HTTP / REST (JSON)
                          ▼
┌─────────────────────────────────────────────────────────┐
│                  SERVIDOR (FastAPI)                      │
│  ┌──────────────────────────────────────────────────┐  │
│  │            back-end/main.py                       │  │
│  │  • Roteamento de endpoints                        │  │
│  │  • Validação Pydantic                             │  │
│  │  • Lógica de negócios                             │  │
│  │  • Documentação automática (/docs)                │  │
│  └──────────────────────────────────────────────────┘  │
│     Porta: 8000 | Uvicorn ASGI Server                   │
└─────────────────────────────────────────────────────────┘
```

---

## ⚡ Recursos da API

<div align="center">

| Método | Endpoint | Descrição | Status Code |
|--------|----------|-----------|-------------|
| `GET` | `/` | Health check básico | `200` |
| `GET` | `/health` | Status detalhado da API | `200` |
| `GET` | `/docs` | Documentação Swagger UI | `200` |
| `GET` | `/redoc` | Documentação ReDoc | `200` |
| `GET` | `/items` | Lista todos os itens | `200` |
| `POST` | `/items` | Cria um novo item | `201` |
| `GET` | `/items/{id}` | Busca item por ID | `200` / `404` |
| `PUT` | `/items/{id}` | Atualiza item | `200` |
| `DELETE` | `/items/{id}` | Remove item | `204` |

</div>

---

## 🎨 Design e Assets

<div align="center">

| Asset | Formato | Uso |
|-------|---------|-----|
| `logo.webp` | WebP (otimizado) | Header — identidade visual principal |
| `footer.png` | PNG | Rodapé — elemento decorativo/informativo |

</div>

> 💡 O formato **WebP** oferece até 30% menos tamanho que JPEG/PNG mantendo a mesma qualidade visual, melhorando o desempenho de carregamento da página.

---

## 🧰 Stack Tecnológico

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=python,fastapi,html,css,git&theme=dark)](https://skillicons.dev)

</div>

---

## 🚀 Instalação e Execução

### Pré-requisitos

```bash
# Verificar versão do Python (3.10+)
python --version

# Verificar pip
pip --version
```

### Back-end

```bash
# 1. Entre no diretório do back-end
cd back-end

# 2. Crie e ative o ambiente virtual
python -m venv venv
source venv/bin/activate      # Linux/macOS
.\venv\Scripts\activate       # Windows

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Inicie o servidor
uvicorn main:app --reload --port 8000
```

### Front-end

```bash
# Abra o front-end diretamente no navegador
# Opção 1: abrir index.html diretamente
open front-end/index.html

# Opção 2: usar servidor HTTP simples
cd front-end
python -m http.server 3000
# Acesse http://localhost:3000
```

### Acessar a API

| URL | Descrição |
|-----|-----------|
| `http://localhost:8000` | API principal |
| `http://localhost:8000/docs` | Swagger UI |
| `http://localhost:8000/redoc` | ReDoc |
| `http://localhost:3000` | Front-end |

---

## 📚 Referências

- [FastAPI Documentation](https://fastapi.tiangolo.com)
- [Pydantic V2](https://docs.pydantic.dev)
- [Uvicorn ASGI Server](https://www.uvicorn.org)
- [MDN Web Docs — HTML/CSS](https://developer.mozilla.org)

---

## 👤 Autor

<div align="center">

**Fabio Piassi**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/fabio-piassi)
[![GitHub](https://img.shields.io/badge/GitHub-171515?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fassir)

</div>

---

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:16265F,50:2E75B6,100:1F9BD4&height=120&section=footer" width="100%"/>
