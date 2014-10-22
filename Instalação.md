# Instalação

## Linux
Para usar o TIM Tec em produção sugerimos uma arquitetura usando o nginx como servidor web e o [uwsgi](https://uwsgi-docs.readthedocs.org/en/latest/) como proxy.

Na pasta scripts, há um shell scritp que executa exatamente os passos a seguir. Se tiver pressa, olhe os scripts bootstrap-ubuntu.sh e production-ubuntu.sh.

Sugerimos que o usuário usado para fazer a instalação não seja o root. Aqui, o usuário que está fazendo a instalação é o **timtec-production**. Assim, nos comandos abaixo, substitua o nome do usuário pelo que você estiver usando. Os scripts possuem uma variável para definir o usuário que executará o proxy (wsgi). Caso use um usuário diferente, olhe o arquivo Makefile e faça as alterações necessárias.

Dentro da home do usuário, primeiro vamos clonar o repositório

    git clone https://github.com/hacklabr/timtec.git

## Ubuntu 14.04
### Dependências
Primeiro, vamos instalar as dependências:

    sudo apt-get update
    sudo apt-get install -y libpq-dev libjpeg-dev libpng12-dev build-essential python-dev gettext python-virtualenv nodejs npm

Diferente de todas as outras distrubuições, o ubuntu usa o node como nodejs, então vamos criar o link simbólico abaixo para torná-lo compatível com nossos scripts:

    sudo ln -s /usr/bin/nodejs /usr/local/bin/node

### Banco de dados
Recomendamos o postgreSQL, mas o django suporta outros bancos de dados relacionais.

    sudo apt-get install -y postgresql
    sudo su - postgres -c "createuser -d timtec-production"
    createdb timtec-production

### Servidor web e de aplicação
    sudo apt-get install -y nginx uwsgi

Na pasta scripts/conf temos exemplo de arquivos de configuração. Copie os mesmos para seus locais e edite-os confore sua necessidade:

    sudo cp timtec/scripts/conf/timtec-production.ini /etc/uwsgi/apps-available/
    sudo ln -s /etc/uwsgi/apps-available/timtec-production.ini /etc/uwsgi/apps-enabled/timtec-production.ini

    sudo cp timtec/scripts/conf/nginx-timtec-production /etc/nginx/sites-available/timtec-production
    sudo ln -s /etc/nginx/sites-available/timtec-production /etc/nginx/sites-enabled/timtec-production
    sudo nginx -s reload

### Ambiente virtual python e dependências de javascript

Faça uma cópia do arquivos de configuração para fora do repositório. Neste arquivo devem ser cofigurados chaves privadas, senhas e outras informações sensíveis.

    cp -a timtec/timtec/settings_local_production.py settings_production.py

Em seguida, vamos criar o ambiente virtual python:

    virtualenv timtec-env
    source timtec-env/bin/activate

Agora vamos instalar as dependências:

    cd timtec
    make

Finalmente, vamos configurar o ambiente de produção

    make create-production


## Debian 7.7
### Dependências
Primeiro, vamos instalar as dependências. Como root:

    apt-get update
    apt-get install -y libpq-dev libjpeg-dev libpng12-dev build-essential python-dev gettext python-virtualenv


Em seguida, vamos instalar o nodejs e o npm (mais instruções aqui: https://github.com/joyent/node/wiki/installing-node.js-via-package-manager#debian-and-ubuntu-based-linux-distributions):

    apt-get curl
    curl -sL https://deb.nodesource.com/setup | bash -
    apt-get install nodejs

### Banco de dados
Recomendamos o postgreSQL, mas o django suporta outros bancos de dados relacionais. Troque o nome "timtec-production" para o mesmo nome do usuário que você estiver usando.

    # como root
    apt-get install -y postgresql
    su - postgres -c "createuser -d timtec-production"
    # Você deve estar como usuário que vai executar o timtec na produção
    su - timtec-production
    createdb timtec-production
    # Em seguida, volte a ser root:
    exit
