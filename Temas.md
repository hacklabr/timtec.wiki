# Temas

Os arquivos javascript e as folhas de estilo (CSS) são minificados e conpilados, respectivamente, usando o [django-pipeline](https://django-pipeline.readthedocs.org/en/latest/).

# Templates Django
O TIM Tec usa o framework web Django, e no _frontend_ a [linguagem de template Django (Django template language)](https://docs.djangoproject.com/en/1.6/topics/templates/), que é projetada para ser confortável para pessoas acostumadas a trabalhar com HTML. Ela é a camada de apresentação, constituída de variáveis, filtros e **tags**, isolada da camada lógica, escrita em python.

Está além desta documentação explicar o funcionamento da sintaxe da linguagem de template Django, amplamente documentada pelo próprio Django.

# Estrutura de Templates
Os templates do TIM Tec estão na pasta [themes](https://github.com/hacklabr/timtec/tree/master/themes) do repositório e cada pasta dentro dela é um tema.

O tema default é o tema base do timtec. Segue abaixo a lista de templates do diretório [themes/default/templates](https://github.com/hacklabr/timtec/tree/master/themes/default/templates), comentando cada um deles.

## base.html

Quase todos os templates (com exceção dos começado por "_") [extendem o template](https://docs.djangoproject.com/en/1.6/topics/templates/#template-inheritance) base.html. Nele é criado a estrutura básica do HTML, e nele são declaradas as tags `<head>` e `<body>`. Este template também define os principais [blocos](https://docs.djangoproject.com/en/1.6/topics/templates/#template-inheritance) e usa a [tag include](https://docs.djangoproject.com/en/1.6/ref/templates/builtins/#include) para inserir o cabeçalho (header.html) e o rodapé (footer.html), que serão vistos mais adiante.

## Herança de Templates
Usamos a [herança de templates do django](https://docs.djangoproject.com/en/1.6/topics/templates/#template-inheritance) para evitar repetição no código. Para isso, usamos a tag extends, e sobrescrevemos os blocos (definidos pela tag block) que desejamos. O template base.html tem dois blocos importantes: o content, onde vão os conteúdos da página, e o block js, usado para incluir arquivos javascritp específicos para cada página.

## header.html

## home.html

## forum.html





account
administration
core
flatpages
metron
socialaccount


_admin_header_inline.html
_contact_form.html
_course-details-inline.html
_course-header-inline.html
_course_authors_inline.html
_course_professors_modal.html
_courses_aside.html
_create_class_modal.html
_forum_inline.html
_highlight.html
_lesson_header.html
_login_modal.html
_modal_about.html
_notes_inline.html
_signup_modal.html
accept-terms.html
class_edit.html
classes.html
course-material.html
course-notes.html
course.html
courses.html
empty.html
footer.html
lesson.html
message.html
messages.html
notes.html
profile-edit.html
profile.html
question-create.html
question.html
user-courses.html


## Estrutura da Folha de estilos (less)

## O Tema padrão

## Criando um novo tema

## Configurando o tema