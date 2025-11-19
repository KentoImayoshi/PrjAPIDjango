# PrjAPIDjango

API REST em Django 3 + Django REST Framework, desenvolvida a partir do curso
“API com Django 3: Aprofundando em testes e documentação” da Alura.

Projeto focado em testes automatizados e documentação da API (Swagger / OpenAPI) usando uma API temática de catálogo de vídeos (Aluraflix).

## 🧰 Stack

- Python 3.x

- Django 3.x

- Django REST Framework

---

Biblioteca para documentação da API (Swagger / OpenAPI)

Framework de testes do Django (e possivelmente pytest/pytest-django)

SQLite (padrão do Django) ou outro banco configurado no settings.py

---

## 🚀 Começando
### 1) Pré-requisitos

- Python 3.x instalado

- pip funcionando no terminal

- (Opcional) virtualenv ou uso do python -m venv

### 2) Clone o projeto

git clone https://github.com/KentoImayoshi/PrjAPIDjango.git
cd PrjAPIDjango

### 3) Crie e ative o ambiente virtual

# Linux / macOS

python -m venv .venv
source .venv/bin/activate


# Windows (PowerShell)

python -m venv .venv
.\.venv\Scripts\Activate.ps1

### 4) Instale as dependências

pip install -r requirements.txt

### 5) Aplique as migrações

Na raiz do projeto (onde está o manage.py):

python manage.py migrate

### 6) (Opcional) Crie um superusuário
python manage.py createsuperuser

Você poderá acessar o Django Admin depois em:

http://localhost:8000/admin/

## ▶️ Rodando o servidor

Ainda na raiz do projeto:

python manage.py runserver

Por padrão, a aplicação sobe em:

http://localhost:8000/

Se estiver usando outro host/porta, ajuste o comando, por exemplo:

python manage.py runserver 0.0.0.0:8000

## 📄 Documentação da API

Durante o curso, a API é configurada para expor documentação automática (Swagger / OpenAPI).

Depois de subir o servidor, teste alguns dos caminhos mais comuns (podem variar conforme o código do curso):

http://localhost:8000/swagger/

http://localhost:8000/api/docs/

http://localhost:8000/redoc/

Caso nenhuma dessas URLs funcione, consulte o arquivo:

setup/urls.py

para localizar a rota de documentação configurada.

Na interface de documentação você consegue:

Ver todos os endpoints disponíveis

Conferir os schemas de request/response

Testar chamadas direto pelo navegador

## 🧪 Testes

O objetivo do curso é aprofundar em testes, então o projeto inclui uma boa base de testes automatizados (models, serializers, views, autenticação etc.).

Para rodar os testes com o framework padrão do Django:

python manage.py test

Se você configurar o projeto para usar pytest, basta:

pytest

(Verifique se pytest e pytest-django estão listados em requirements.txt.)

## 🌐 Endpoints (exemplo geral)

Os nomes exatos dos endpoints dependem do código final do curso, mas, de forma geral, a API segue o padrão REST do Django REST Framework, por exemplo:

Listagem de recursos

Detalhe por ID

Criação, atualização e remoção

Exemplo de padrão (ilustrativo):

GET /programas/ – lista programas/vídeos

GET /programas/{id}/ – traz um programa específico

POST /programas/ – cria novo programa

PUT /programas/{id}/ – atualiza

DELETE /programas/{id}/ – remove

✅ Para ver a lista real e atualizada de rotas, sempre prefira a documentação da API (Swagger / OpenAPI) em vez de confiar apenas neste README.

## 🧩 Estrutura do projeto (resumo)

```text
├── aluraflix/
│   ├── models.py        # Modelos da aplicação (ex.: Programa/Vídeo)
│   ├── serializers.py   # Serializers DRF
│   ├── views.py         # Views / ViewSets da API
│   ├── urls.py          # Rotas da app aluraflix
│   ├── tests.py         # Testes (ou pasta tests/)
│   └── ...
├── setup/
│   ├── settings.py      # Configurações Django
│   ├── urls.py          # Rotas globais do projeto
│   ├── wsgi.py
│   └── asgi.py
├── manage.py            # CLI do Django
├── requirements.txt     # Dependências do projeto
└── .gitignore
```

A organização exata pode variar levemente conforme os passos do curso, mas a ideia geral é essa:
um projeto Django em setup/ e uma app de domínio chamada aluraflix/.

## 🛠 Troubleshooting

Alguns problemas comuns:

Erro de migração / tabela não encontrada

Rode python manage.py migrate novamente.

Se necessário, apague o banco local (ex.: db.sqlite3) e recrie as migrações.

Porta 8000 já em uso

Use outra porta:

python manage.py runserver 8001


Erro de importação de pacote

Confira se o ambiente virtual está ativado.

Rode pip install -r requirements.txt novamente.

## 👨‍🏫 Créditos

Projeto desenvolvido a partir do curso:

API com Django 3: Aprofundando em testes e documentação
Plataforma: Alura

Site: https://www.alura.com.br

Repositório mantido por Kento Imayoshi para estudo, prática de testes e documentação de APIs com Django REST Framework.
