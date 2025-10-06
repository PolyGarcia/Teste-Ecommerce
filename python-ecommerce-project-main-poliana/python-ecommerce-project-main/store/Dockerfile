# Use uma imagem oficial do Python baseada no Debian 10 "buster" como imagem base.
FROM python:3.8.1-slim-buster

# Adiciona um usuário que será usado dentro do container.
RUN useradd wagtail

# Porta usada por este container para servir HTTP.
EXPOSE 8000

# Define variáveis de ambiente.
# 1. Força o Python a não usar buffer nos streams stdout e stderr.
# 2. Define a variável PORT usada pelo Gunicorn. Ela deve coincidir com o comando "EXPOSE".
ENV PYTHONUNBUFFERED=1 \
    PORT=8000

# Instala pacotes do sistema necessários para o Wagtail e Django.
RUN apt-get update --yes --quiet && apt-get install --yes --quiet --no-install-recommends \
    build-essential \
    libpq-dev \
    libmariadbclient-dev \
    libjpeg62-turbo-dev \
    zlib1g-dev \
    libwebp-dev \
 && rm -rf /var/lib/apt/lists/*

# Instala o servidor de aplicações (Gunicorn).
RUN pip install "gunicorn==20.0.4"

# Instala as dependências do projeto.
COPY requirements.txt /
RUN pip install -r /requirements.txt

# Usa a pasta /app como diretório onde o código-fonte será armazenado.
WORKDIR /app

# Define esse diretório como pertencente ao usuário "wagtail". Este projeto Wagtail
# usa SQLite, então a pasta precisa pertencer ao usuário que vai escrever no arquivo do banco.
RUN chown wagtail:wagtail /app

# Copia o código-fonte do projeto para dentro do container.
COPY --chown=wagtail:wagtail . .

# Define o usuário "wagtail" para rodar os comandos de build abaixo e também o servidor.
USER wagtail

# Coleta os arquivos estáticos.
RUN python manage.py collectstatic --noinput --clear

# Comando que será executado quando o "docker run" for chamado. Ele faz o seguinte:
#   1. Executa as migrações do banco de dados.
#   2. Inicia o servidor de aplicações.
# AVISO:
#   Migrar o banco de dados ao mesmo tempo em que o servidor é iniciado NÃO É A MELHOR PRÁTICA.
#   O ideal é fazer a migração manualmente ou utilizando as fases de release da plataforma de hospedagem.
#   Este método é usado apenas para permitir iniciar a instância do Wagtail com um simples "docker run".
CMD set -xe; python manage.py migrate --noinput; gunicorn store.wsgi:application
