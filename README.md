PrjAPIDjango – API com Django 3 (Aluraflix)

Projeto de estudos desenvolvido a partir do curso “API com Django 3: Aprofundando em testes e documentação” da Alura
.

O objetivo deste repositório é praticar Django REST Framework, testes automatizados e documentação da API (Swagger/OpenAPI), usando uma API temática de catálogo de vídeos (Aluraflix).

📚 Sobre o projeto

Este projeto implementa uma API REST que expõe recursos relacionados a um catálogo de conteúdos (programas/vídeos), com foco em:

Escrita de testes automatizados para:

Models

Serializers

Views / Endpoints

Autenticação e permissões

Uso de Django REST Framework para criação de APIs

Geração de documentação automática da API (Swagger / OpenAPI)

Boas práticas de organização de projeto em Django

A estrutura geral do projeto é:

manage.py – ponto de entrada do Django

setup/ – configurações do projeto Django

aluraflix/ – app principal da API (models, serializers, views, urls etc.)

requirements.txt – dependências do projeto

⚠️ Este repositório é voltado para fins didáticos e não deve ser utilizado diretamente em produção.

🛠 Tecnologias utilizadas

Python 3.x

Django 3.x

Django REST Framework

Ferramenta de documentação de API (Swagger / OpenAPI)

Framework de testes do Django e/ou bibliotecas auxiliares (ex.: pytest, pytest-django – conforme definido em requirements.txt)

🚀 Como rodar o projeto localmente
1. Clonar o repositório
git clone https://github.com/KentoImayoshi/PrjAPIDjango.git
cd PrjAPIDjango

2. Criar e ativar o ambiente virtual

Linux/macOS

python -m venv .venv
source .venv/bin/activate


Windows (PowerShell)

python -m venv .venv
.\.venv\Scripts\Activate.ps1

3. Instalar as dependências
pip install -r requirements.txt

4. Aplicar as migrações
python manage.py migrate

5. (Opcional) Criar um superusuário
python manage.py createsuperuser

6. Subir o servidor de desenvolvimento
python manage.py runserver


A API estará disponível em:

http://localhost:8000/

📄 Documentação da API

Durante o curso é configurada a documentação automática da API (Swagger / OpenAPI).

Depois de subir o servidor, procure por uma das URLs abaixo (dependendo de como foi configurado no código):

http://localhost:8000/swagger/

http://localhost:8000/api/docs/

http://localhost:8000/redoc/

Nessa interface você pode:

Navegar pelos endpoints disponíveis

Ver parâmetros, exemplos de requisição e resposta

Testar chamadas diretamente pelo navegador

🧪 Testes automatizados

O foco do curso é aprofundar em testes, então este projeto inclui uma bateria de testes para diferentes camadas da aplicação.

Para executar os testes:

Se estiver usando o framework de testes padrão do Django:

python manage.py test


Se o projeto estiver configurado com pytest (verifique em requirements.txt):

pytest

🧭 Possíveis endpoints (exemplos)

Os nomes exatos podem variar conforme o código do curso, mas, em geral, a API expõe recursos como:

Listagem e criação de programas/vídeos

Detalhe, atualização e remoção de um programa

Endpoints com autenticação / permissões

Consulte a documentação da API (Swagger/OpenAPI) para ver a lista completa de rotas e exemplos.

🔮 Próximos passos / ideias de melhoria

Algumas ideias para evoluir o projeto além do curso:

Adicionar novos recursos (ex.: categorias, playlists, comentários)

Configurar versionamento de API

Implementar paginação, ordenação e filtros mais avançados

Integrar com um banco de dados diferente (PostgreSQL, por exemplo)

Configurar CI para rodar testes automaticamente a cada push

👨‍🏫 Créditos

Este projeto foi desenvolvido como parte do curso:

API com Django 3: Aprofundando em testes e documentação
Instrutor(a): Alura

Site: https://www.alura.com.br

Repositório mantido por Kento Imayoshi para fins de estudo e portfólio.
