# Ambiente de desenvolvimento


## Obtendo o timtec

    mkdir -p ~/devel
    cd devel
    git clone git clone git@github.com:hacklabr/timtec.git


## Dependências do SO

    sudo pacman -S python2 
    sudo pacman -S python-virtualenvwrapper
    sudo pacman -S postgresql

    sudo systemctl enable postgresql
    sudo systemctl start postgresql

    sudo su - postgres -c "initdb --locale pt_BR.UTF-8 -D '/var/lib/postgres/data'"
    sudo su - postgres -c "createuser $USER"
    sudo su - postgres -c "createdb --owner=$USER timtec"


## Configuração do ambiente python

    mkvirtualenv -p /usr/bin/python2 timtec
    workon timtec
    
    