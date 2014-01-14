# Ambiente de desenvolvimento

sudo su
pacman -S python2 
pacman -S python-virtualenv
pacman -S postgresql
su - postgres -c "initdb --locale pt_BR.UTF-8 -D '/var/lib/postgres/data'"

systemctl enable postgresql
systemctl start postgresql
