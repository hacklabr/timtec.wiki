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
Usamos a [herança de templates do django](https://docs.djangoproject.com/en/1.6/topics/templates/#template-inheritance) para evitar repetição no código

account
administration
core
flatpages
metron 	now working as a theme 	10 months ago
socialaccount 	fix socialsigup login conflict screen 	10 hours ago
_admin_header_inline.html 	fix positioning bug of course intro page on firefox 	3 months ago
_contact_form.html 	friendly email validaiton; remove all /> 	a month ago
_course-details-inline.html 	get attributes from CourseProfessor when it exist 	3 months ago
_course-header-inline.html 	create resume course redirect view and use it where it's needed, exce… 	2 onths ago
_course_authors_inline.html 	abstract course authos to inline template 	2 months ago
_course_professors_modal.html 	fix hide selected user 	2 months ago
_courses_aside.html 	rafactor courses list aside to inline 	a month ago
_create_class_modal.html 	properly handle the case when professor is course assitant, but don't… 	a onth ago
_forum_inline.html 	internationalization 	2 months ago
_highlight.html 	fix image header path 	3 months ago
_lesson_header.html 	load timtec_markdown in default _lesson_header 	5 months ago
_login_modal.html 	abstract login and signup headers modals as includes 	15 days ago
_modal_about.html 	modularize contact form and about page. 	7 months ago
_notes_inline.html 	fix notes success message layout 	6 months ago
_signup_modal.html 	abstract login and signup headers modals as includes 	15 days ago
accept-terms.html 	properly redirect after accept terms 	13 days ago
class_edit.html 	fix action bar in class edit page 	a month ago
classes.html 	properly handle the case when professor is course assitant, but don't… 	a month ago
course-material.html 	refactor course material to separate admin template 	9 days ago
course-notes.html 	Merge branch 'master' into new-timtec-theme 	4 months ago
course.html 	fixing course intro page layout 	5 days ago
courses.html 	fix student enrollment process 	28 days ago
empty.html 	now working as a theme 	10 months ago
footer.html 	unify footer template 	14 days ago
forum.html 	hide Ask a question button when in admin 	28 days ago
header.html 	refactor header for all themes 	3 days ago
home.html 	user just django to render home courses 	a month ago
lesson.html 	Annotations to My Annotations 	a month ago
message.html 	display message recipients 	6 months ago
messages.html 	fix new message button positioning on responsive 	3 months ago
notes.html 	fix my courses layout page on default theme 	3 months ago
profile-edit.html 	class for background on profile edit page 	3 months ago
profile.html 	fix profile and edit profile layout on timtec theme 	3 months ago
question-create.html 	fixing forum pages layout 	4 months ago
question.html 	i18n for question template, and some litle fixes 	16 days ago
user-courses.html




## Estrutura da Folha de estilos (less)

## O Tema padrão

## Criando um novo tema

## Configurando o tema