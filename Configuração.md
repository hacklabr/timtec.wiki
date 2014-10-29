# Dados iniciais
Para carregar os dados inicias, com o ambiente virtual ativado e no diretório raiz da aplicação, execute:

`./manage.py loaddata initial`

Em seguida, para definir a senha do administrador, execute:

`./manage.py changepassword admin`

Feito isso, você poderá acessar a [interface admin do django](https://docs.djangoproject.com/en/1.6/ref/contrib/admin/) pelo endereço <domínio>/django/admin

# Configuração

A configuração se dá basicamente usando as variáveis definidas no módulo [settings do django](https://docs.djangoproject.com/en/1.6/ref/settings/). No caso do TIM Tec, temos um arquivo settings_production.py que fica for do repositório, para que ele não seja sobrescrito quando a plataforma for atualizada. Isolamos neste módulo python as variáveis relevantes de configuração, pois o módulo settings define várias questões sobre o projeto django, como as apps django usadas.

Após realizar qualquer alteração neste arquivo settings_production.py, você deve executar o comando abaixo na raiz do repositório, com o ambiente virtual ativado, para que as mudanças tenham efeito:

`make update-production`

Se você for um usuário avançado, arquivo settings.py contendo a maioria das definições sobre a plataforma fica em timtec/settings.py a partir da raiz do repositório.

Segue abaixo a descrição de cada variável.

## Tema

Defini`` o tema do TIM Tec. Atualmente temos 3 temas:

* default: tema neutro, padrão do software
* timtec: tema usado em timtec.com.br
* ifsul: tema desenvolvido para o Instituto Federal de Educação, Ciência e Tecnologia

Basta colocar o valor de uma destas 3 strings acima na variável TIMTEC_THEME, ex:

`TIMTEC_THEME = 'default'`

## Autenticação

O django-allauth é usado para implementar a autenticação, e ele possui algumas variáveis de configuração. Ele é usado para configurar a autenticação usando o facebook.

Você pode verificar as variáveis suportadas em: https://readthedocs.org/projects/django-allauth/

Para configurar a autenticação via facebook, é preciso criar uma app no facebook, que possui documentação própria aqui: https://developers.facebook.com/docs/javascript

## Domínios permitidos

A Variável [ALLOWED_HOSTS](https://docs.djangoproject.com/en/1.6/ref/settings/#allowed-hosts) define para quais domínios a aplicação vai aceitar conexões (requets). Ex.:

`ALLOWED_HOSTS = [
    'localhost',
    'timtec.com.br',
    '.timtec.com.br',
]`

## Configurações de email

Definidas principalmente pela variável [EMAIL_BACKEND](https://docs.djangoproject.com/en/1.6/ref/settings/#email-backend). Verifique a documentação do django sobre envio de emails para maiores detalhes: https://docs.djangoproject.com/en/1.6/topics/email/#email-backends

Caso a configuração de email esteja incorreta, ocorrerá um erro durante a criação de usuário.