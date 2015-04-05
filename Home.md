Pasos con Odoo

1. Iniciamos la maquina virtual de odoo y nos conectamos a ella media ssh atraves de la consola.
2. Una vez conectado, nos cambiamos a usuario odoo y alli realizamos el siguiente comando: su – odoo 
Conectados como odoo lanzamo el siguiente comando
./odoo.py scaffold Academy my-modules
Con esto creamos el arbol de directorios crea la carpeta my-modules y inserta dentro el directorio Academy.
3. Lanzamos el siguiente comando:
./odoo.py --addons-path addons,my-modules
Lo que hacemos con esto es indicar que cargue tanto addons como my-modules.
4. Abrimos un navegador y nos vamos a la siguiente direccion:
http://192.168.56.101:8069/web/database/manager
5. Un vez dicha direccion creamos una base de datos de nombre prueba 00 marcamos la casilla para que genere datos y le damos un password(castelao).
6. En cuanto la base de datos es creada, nos redirecciona a una pagina de odoo donde podemos elegir direferentes plugins para instalar. En el lado derecho de la pagina buscamos donde pone usuarios y pinchamos alli. Seleccionamos al usuario administrator y una vez en el pulsamos el boton editar. Le damos un password al adminstrator.
7. Instalamos algun modulo para hacer pruebas, por ejemplo instalamos el modulo de libreta de direcciones.
8. Abrimos netbeans con unproyecto tipo php. En este proyecto debemos de crear una conexión via FSTP con nuestra maquina virtual Odoo. Una vez establecida la conexión tendremos el arbol de directiorios en nuestro proyecto.
Localizaremos la carpeta addons y dentro de ella academy. Dentro de academy tendremos una carpeta de nombre security,  una serie de archivos python y archivos xml.
9. Debido a un problema con la maquina virtual algunos de los archivos no se copiaron y debimos completarlos manualmente, por eso es necesario realizar un uploaded del proyecto.
10. Reiniciamos odoo y nos vamos a la pagina donde estabamos antes y la actualizamos. Una vez actualizada buscaremos el modulo Academy y lo instalaremos.
11. Volvemos a nuestro proyecto de netbeans y creamos un archivo python de nombre __init__.py y importamos controllers.
12. Ahora abrimos el archivo controllers y pegamos el siguiente codigo:
from openerp import http

class Academy(http.Controller):
    @http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        return "Hello, world"
13. Reiniciamos Odoo y abrimos un navegador e insertamos la siguiente direccion:
http://192.168.56.101:8069/academy/academy
Con esto nos mostraria hello, world.

TEMPLATES

Seguimos en nuestro proyecto de netbeans ahora:
1. Abrimos el archivo openerp y arriba de todo donde pone name, vemos si tiene puesto Academy, en caso contrario le damos dicho nombre.
2. Abrimos nuevamente controllers.py comentamos el codigo anterior y insertamos este otro:
@http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        return http.request.render('academy.index', {
            'teachers': ["Diana Padilla", "Jody Caroll", "Lester Vaughn"],
        })
3. Abrimos el archivo templates.xml y insertamos este codigo:
        <template id="index">
            <title>Academy</title>
            <t t-foreach="teachers" t-as="teacher">
              <p><t t-esc="teacher"/></p>
            </t>
        </template>
4. Reiniciamos odoo y el modulo( algunas veces no es necesario) y recargamos la pagina, ahora en vez de salirnos el mensaje de hello, world, deberia salirnos los tres nombres de profesores.
5. Regresamos a nuestro archivo __init__.py e importamos models.
6. Abrimos el archivo models.py y agregamos el siguiente codigo:
from openerp import models, fields, api

class Teachers(models.Model):
    _name = 'academy.teachers'

    name = fields.Char()
7. Abrimos el openerp y buscamos si hay alguna referencia a data, bien este o no, lo sustituimos por el siguiente codigo:
    'data': [
        'security/ir.model.access.csv',
        'templates.xml',
    ],
8. Abrimos la carpeta security y nos vamos al archivo ir.model.access.csv e insertamos:
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_academy_teachers,access_academy_teachers,model_academy_teachers,,1,0,0,0
9. Abrimos demo.xml y insertamos el siguiente codigo:
<record id="padilla" model="academy.teachers">
            <field name="name">Diana Padilla</field>
        </record>
        <record id="carroll" model="academy.teachers">
            <field name="name">Jody Carroll</field>
        </record>
        <record id="vaughn" model="academy.teachers">
            <field name="name">Lester Vaughn</field>
        </record>


10. Regresamos al archivo controllers.py comentamos el codigo anteriormente pegado y insertamos el siguiente:
 @http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        Teachers = http.request.env['academy.teachers']
        return http.request.render('academy.index', {
            'teachers': Teachers.search([])
        })
11. Ahora volvemos a templates.xml y comentamos tambien el codigo anterior y agregamos el siguiente:
<template id="index">
            <title>Academy</title>
            <t t-foreach="teachers" t-as="teacher">
                <p><t t-esc="teacher.id"/> <t t-esc="teacher.name"/></p>
            </t>
        </template>
12. Reiniciamos odoo y si es necesario el modulo, y deberia mostrarnos los nombres con un orden numerico.
13. Lo unico que debemos hacer si queremos insertar mas profesores es hacerlo en el punto 9 siguiendo el esquema de los anteriores.




Visualizando el contenido de nuestra base de datos

Para visualizar si nuestra base de datos tiene insertado correctamente los datos anteriores( nombres profresores) nos dirijimos en un navegador a la siguiente direccion:
https://192.168.56.101/
Ahora:
1. Nos conectamos con usuario postgres y password castelao.
2. Una vez conectados podemos ver las distintas bases que tenemos, la base que nos interesa es prueba00, pichamos en ella y en su interior tendra public, pinchamos en ella y la primera que sale es academy_teachers. Esa es la que nos interesa, le damos a examinar y podemos comprobar que en su interior tenemos almacenados los nombres de nuestros profesores.




Creacion de un tema

Para la creacion del tema,debemos primero de todo ejecutar el siguiente comando en nuestra consola:
odoo.py scaffold -t theme "Dummy Theme" addons
Una vez lanzamos el comando tenemos creado nuestro arbol de directorios, pero igual que en el anterior caso por alguna razon la maquina virtual no crea del todo bien todos los archivos, asi que necesitaremos crear a mano nosotros mismos los datos que nos faltan.



1. Crearemos un archivo de nombre pages.xml dentro de la carpeta views, dicho archivo debe de contener el siguiente codigo:
<template id="website.hello" name="Homepage" page="True">
    <t t-call="website.layout">
        <div id="wrap" class="oe_structure oe_empty">
        </div>
    </t>
</template>
Debemos tener en cuenta que en este caso el codigo esta mal, mas que mal esta incompleto. El template debe ir encerrado dentro de openerp y a su vez dentro de data.
2. Abrimos el archivo openerp y debemos comentar las lineas de options.xml y pages.xml.
3. Para poder ver que lo que estamos realizando funciona, vamos a insertar un poco de codigo para visualizar un par de lineas en el pages.xml debajo del codigo insertado anterior mente, el codigo es el siguiente:
<template id="website.hello" name="Homepage" page="True">
    <t t-call="website.layout">
        <div id="wrap" class="oe_structure oe_empty">
            <section>
                <div class="container">
                    <div class="row">
                        <h1>This is Your Content</h1>
                        <p>Isn't amazing to edit everything inline?</p>
                        <hr/>
                    </div>
                </div>
            </section>
        </div>
    </t>
</template>
4. Para agregar un nuevo elemento a nuestro menu tan solo debemos de poner el siguiente codigo en pages.xml:
<record id="hello_menu" model="website.menu">
    <field name="name">Hello</field>
    <field name="url">/page/hello</field>
    <field name="parent_id" ref="website.main_menu"/>
    <field name="sequence" type="int">20</field>
</record>
5. Acontinuacion en la carpeta static crearemos una nueva carpet de nombre style y dentro creamos un archivo llamado custom.less. Hay que decir que en netbeans puede generar este tipo de archivos, pero para trabajar con el se deben instalar multitud de gemas de linux, lo que hace que sea muy pesado acabar su instalacion, en windows no sabemos si ocurre lo mismo. El less es un recurso muy usado desde hace anhos ya que la compilacion de documentos css se realiza mas rapidamente, solo debemos de declarar las variables en less, y el solo al compilar traduce lo escrito a un css, esto hace que la actualizacion de css sea tremendamente rapida.
Como hemos comentado el less no funciona correctamente, por lo tanto generamos manualmente un archivo custom.css e insertamos el codigo css obtenido previamente al traducir desde una pagina web nuestro contenido less.
El siguiente codigo deberia de estar en el archivo custom.css:



h1 {
    color: #215487;
}
span {
    border: 2px solid black;
    background-color: #eee;
}
6. Abrimos nuevamente el archivo pages.xml y copiamos a continuacion el siguiente codigo:
<template id="dummy_theme_asset" name="website assete for Dummy theme" inherit_id="website.theme">
    <xpath expr="." position="inside">
        <link rel="stylesheet" href="/dummy_theme/static/style/custom.css"/>
    </xpath>
</template>
7. Reiniciamos odoo y refrescamos la pagina, y ahora deberiamos ver los cambios realizados en el fondo  y en las letras.
8. Si usamos el inpeccionar elemento y buscamos wrapwrap en el codigo podremos ver el css insertado y realizar modificaciones en el viendo los cambios, estos cambios no son permanentes, en cuanto refresques la pagina esta se volvera a ver como al principio.
9. Agregamos una nueva seccion en pages.xml:

            <div class="col-md-6 bg-blue">
                <h2>BLUE it!</h2>
            </div>
            <div class="col-md-6 bg-green">
                <h2>GREEN THAT!</h2>
            </div>
10. Copiamos en nuestro less el siguiente codigo:
@brand-primary: #1abc9c;
@color-blue: #3498db;
@color-green: #2ecc71;

.bg-blue { background: @color-blue; }
.bg-green { background: @color-green; }

.h2 { color: white; }
11. Con esto lo que conseguimos es que el espacio que ocupan nuestras etiquetas tengan el color de fondo de sus respectivos nombres.
12. Ahora empezaremos a crear nuestro snippets. El snippet estara situado donde las inserciones de titulos, cuando le das a editar e insertar un nuevo bloque, deberiamos verlo alli.
13. Abrimos nuevamente el openerp y agregamos debajo de views/pages.xml:
views/snippets.xml
14. Abrimos el archivo snippets e insertamos el siguiente codigo:
<template id="snippets" inherit_id="website.snippets" name="Clean Theme snippets">
  <xpath expr="//div[@id='snippet_structure']" position="inside">
  </xpath>
</template>
No debemos olvidarnos de insertar este codigo entre <openerp> y <data>
  
  
  
15. Abrimos un nuevo div y en el insertamos el siguiente codigo:
   <div>
        <div class="oe_snippet_thumbnail">
            <img class="oe_snippet_thumbnail_img" src="/theme_Dummy/static/img/blocks/block_title.png"/>
            <span class="oe_snippet_thumbnail_title">SNIP IT!</span>
        </div>
    </div>
16. En estos momentos ya podrias ver tu snippet funcionando, pero tu imagen aun no seria visible. Asi pues ahora agregaremos una nueva seccion y en su interior insertaremos lo siguiente:
                    <section class="oe_snippet_body fw_categories">
                        <div class="container">
                            <div class="row">
                                <div class="col-md-12 text-center mt32 mb32">
                                    <h2>Este es una Tap Tap con Pum Pum</h2>
                                    <h3 class="text-muted "> Petalo todo</h3>
                                    <p> Moda ibiza locomia, sexy piheiro locomia</p>
                                </div>
                            </div>
                        </div>
                    </section>
17. Dentro de la carpeta static crearemos la carpeta img, en ella insertaremos la imagen que queremos usar con nuestro snippet, para ello agregaremos el siguiente codigo en el snippet dentro del div de la row:
 <div class="dummy-boy"></div>
18. Debemos definir un ancho y un alto para que nuestra imagen sea visible. Con esto ya podriamos ver nuestro titulo y nuestra imagen



Creacion de modulo nuevo

1. Nos situamos en la ruta:
/usr/lib/python2.7/dist-packages/openerp 
2. Una vez situado en dicha ruta usamos el scaffold de la siguiente manera:
odoo.py scaffold "openacademy" addons
3. Comprobamos que esta entrando en la carpeta addons y haciendo un dir, una vez lo comprobamos nos vamos a netbeans y descargamos el contenido nuevo.
4. Creamos el __openerp__.py e insertamos el siguiente codigo:
# -*- coding: utf-8 -*-
{
    'name': "Open Academy",

    'summary': """Manage trainings""",

    'description': """
        Open Academy module for managing trainings:
            - training courses
            - training sessions
            - attendees registration
    """,

    'author': "Your Company",
    'website': "http://www.yourcompany.com",

    # Categories can be used to filter modules in modules listing
    # Check https://github.com/odoo/odoo/blob/master/openerp/addons/base/module/module_data.xml
    # for the full list
    'category': 'Test',
    'version': '0.1',

    # any module necessary for this one to work correctly
    'depends': ['base'],

    # always loaded
    'data': [
        # 'security/ir.model.access.csv',
        'templates.xml',
    ],
    # only loaded in demonstration mode
    'demo': [
        'demo.xml',
    ],
}
5. Una vez hecho esto creamos el archivo __init__.py:
# -*- coding: utf-8 -*-
from . import controllers
from . import models
6. Ahora creamos el archivo controller.py e insertamos el siguiente codigo:
# -*- coding: utf-8 -*-
from openerp import http

# class Openacademy(http.Controller):
#     @http.route('/openacademy/openacademy/', auth='public')
#     def index(self, **kw):
#         return "Hello, world"

#     @http.route('/openacademy/openacademy/objects/', auth='public')
#     def list(self, **kw):
#         return http.request.render('openacademy.listing', {
#             'root': '/openacademy/openacademy',
#             'objects': http.request.env['openacademy.openacademy'].search([]),
#         })

#     @http.route('/openacademy/openacademy/objects/<model("openacademy.openacademy"):obj>/', auth='public')
#     def object(self, obj, **kw):
#         return http.request.render('openacademy.object', {
#             'object': obj
#         })
7. En demo.xml lo dejamos tal cual lo tenemos. Y ahora creamos el models.py e insertamos el codigo pertinente:
#! /usr/bin/python

# To change this license header, choose License Headers in Project Properties.
# To change this template file, choose Tools | Templates
# and open the template in the editor.

__author__ = "findag"
__date__ = "$26-mar-2015 19:06:56$"

if __name__ == "__main__":
    print "Hello World";
8. Creamos el archivo models.py e insertamos el codigo siguiente:
# -*- coding: utf-8 -*-

from openerp import models, fields, api

# class openacademy(models.Model):
#     _name = 'openacademy.openacademy'

#     name = fields.Char()
9. Comprobamos el codigo que tenemos en el archivo ir.model.access.csv es el mismo que debemos poner.
10. Agregamos el codigo a nuestro archivo templates.xml.
11. Debemos cambiar la conexión en netbeans a root, despues reiniciamos odoo y abrimos nuestra pagina.
12. Actualizamos la lista de modulos y agregamos el nuevo modulo openacademy
13. Si queremos probar a visualizar si nos muestra la pagina, debemos descomentar el codigo que tenemos en controllers.py:
class Openacademy(http.Controller):
    @http.route('/openacademy/openacademy/', auth='public')
    def index(self, **kw):
        return "Hello, world"
14. Ademas debemos tener el archivo __init__.pyc, ya que sin el la pagina no se mostrara y tendremos un error 404.
15. Ahora tenemos que insertar distintas modificaciones en el archivo models.py, lo iremos haciendo por pasos:
Primer paso:
from openerp import models
class MinimalModel(models.Model):
    _name = 'test.model'
Segundo paso acordarse de importar fields:
class LessMinimalModel(models.Model):
    _name = 'test.model2'

    name = fields.Char(required=True)




Tercer paso:
from openerp import models, fields, api

class Course(models.Model):
    _name = 'openacademy.course'

    name = fields.Char(string="Title", required=True)
    description = fields.Text()
16. Abrimos el archivo demo.xml e insertamos el siguiente codigo:
<openerp>
    <data>
        <record model="openacademy.course" id="course0">
            <field name="name">Course 0</field>
            <field name="description">Course 0's description

            </field>
        </record>
        <record model="openacademy.course" id="course1">
            <field name="name">Course 1</field>
            <!-- no description for this one -->
        </record>
        <record model="openacademy.course" id="course2">
            <field name="name">Course 2</field>
            <field name="description">Course 2's description</field>
        </record>
    </data>
</openerp>

17. Agregamos al fichero __openerp__.py la siguiente lines despues de templates.xml:
'views/openacademy.xml',
18. Ahora creamos una carpeta de nombre views y dentro un archivo xml llamado openacademy.xml e insertamos el siguiente codigo:
<?xml version="1.0" encoding="UTF-8"?>
<openerp>
    <data>
        <!-- window action -->
        <!--
            The following tag is an action definition for a "window action",
            that is an action opening a view or a set of views
        -->
        <record model="ir.actions.act_window" id="course_list_action">
            <field name="name">Courses</field>
            <field name="res_model">openacademy.course</field>
            <field name="view_type">form</field>
            <field name="view_mode">tree,form</field>
            <field name="help" type="html">
                <p class="oe_view_nocontent_create">Create the first course
                </p>
            </field>
        </record>

        <!-- top level menu: no parent -->
        <menuitem id="main_openacademy_menu" name="Open Academy"/>
        <!-- A first level in the left side menu is needed
             before using action= attribute -->
        <menuitem id="openacademy_menu" name="Open Academy"
                  parent="main_openacademy_menu"/>
        <!-- the following menuitem should appear *after*
             its parent openacademy_menu and *after* its
             action course_list_action -->
        <menuitem id="courses_menu" name="Courses" parent="openacademy_menu"
                  action="course_list_action"/>
        <!-- Full id location:
             action="openacademy.course_list_action"
             It is not required when it is the same module -->
    </data>
</openerp>
19. Una vez realizado esto deberiamos ver en nuestro backend nuestro Open Academy y si pinchamos dentro veremos dentro 3 curses distintos.


Utilizando Basic Views

Ahora seguiremos nuestro tutorial agregando una serie de codigo.
1. Abrimos el openacademy.xml y agregamos el siguiente codigo debajo de nuestro anterior record:
<record model="ir.ui.view" id="course_form_view">
            <field name="name">course.form</field>
            <field name="model">openacademy.course</field>
            <field name="arch" type="xml">
                <form string="Course Form">
                    <sheet>
                        <group>
                            <field name="name"/>
                            <field name="description"/>
                        </group>
                    </sheet>
                </form>
            </field>
        </record>
2. Necesitamos hacer una modificacion en el codigo recien ingresado, donde tenemos creado el grupo lo cambiamos para que nos quede de la siguiente manera:
<group>
                            <field name="name"/>
                        </group>
                        <notebook>
                            <page string="Description">
                                <field name="description"/>
                            </page>
                            <page string="About">
                                This is an example of notebooks
                            </page>
                        </notebook>
  
3. Insertamos un nuevo record con el siguiente codigo:
 <record model="ir.ui.view" id="course_search_view">
            <field name="name">course.search</field>
            <field name="model">openacademy.course</field>
            <field name="arch" type="xml">
                <search>
                    <field name="name"/>
                    <field name="description"/>
                </search>
            </field>
        </record>
4. Agregamos en el archivo models.py la siguiente clase:
class Session(models.Model):
    _name = 'openacademy.session'

    name = fields.Char(required=True)
    start_date = fields.Date()
    duration = fields.Float(digits=(6, 2), help="Duration in days")
    seats = fields.Integer(string="Number of seats")
5. Y en el archivo openacademy.xml debemos agregar lo siguiente:
<record model="ir.ui.view" id="session_form_view">
            <field name="name">session.form</field>
            <field name="model">openacademy.session</field>
            <field name="arch" type="xml">
                <form string="Session Form">
                    <sheet>
                        <group>
                            <field name="name"/>
                            <field name="start_date"/>
                            <field name="duration"/>
                            <field name="seats"/>
                        </group>
                    </sheet>
                </form>
            </field>
        </record>

        <record model="ir.actions.act_window" id="session_list_action">
            <field name="name">Sessions</field>
            <field name="res_model">openacademy.session</field>
            <field name="view_type">form</field>
            <field name="view_mode">tree,form</field>
        </record>

        <menuitem id="session_menu" name="Sessions"
                  parent="openacademy_menu"
                  action="session_list_action"/>
6. Regresamos de nuevo a nuestro models.py y agregamos la siguiente clase y completamos la clase anterior:



    name = fields.Char(string="Title", required=True)
    description = fields.Text()

    responsible_id = fields.Many2one('res.users',
        ondelete='set null', string="Responsible", index=True)
class Session(models.Model):
    _name = 'openacademy.session'
start_date = fields.Date()
    duration = fields.Float(digits=(6, 2), help="Duration in days")
    seats = fields.Integer(string="Number of seats")

    instructor_id = fields.Many2one('res.partner', string="Instructor")
    course_id = fields.Many2one('openacademy.course',
        ondelete='cascade', string="Course", required=True)
7. Ahora debemos agregar nuevamente un poco mas de codigo en nuestro openacademy.xml, tenemos que tener en cuenta que el codigo esta incompleto:

                        <group>
                            <field name="name"/>
                            <field name="responsible_id"/>
                        </group>
                        <notebook>
                            <page string="Description"/>
</record>

        <!-- override the automatically generated list view for courses -->
        <record model="ir.ui.view" id="course_tree_view">
            <field name="name">course.tree</field>
            <field name="model">openacademy.course</field>
            <field name="arch" type="xml">
                <tree string="Course Tree">
                    <field name="name"/>
                    <field name="responsible_id"/>
                </tree>
            </field>
        </record>
<record>
</field>
 <form string="Session Form">
                    <sheet>
                        <group>
                            <group string="General">
                                <field name="course_id"/>
                                <field name="name"/>
                                <field name="instructor_id"/>
                            </group>
                            <group string="Schedule">
                                <field name="start_date"/>
                                <field name="duration"/>
                                <field name="seats"/>
                            </group>
                        </group>
                    </sheet>
                </form>
            </field>
        </record>
<!-- session tree/list view -->
        <record model="ir.ui.view" id="session_tree_view">
            <field name="name">session.tree</field>
            <field name="model">openacademy.session</field>
            <field name="arch" type="xml">
                <tree string="Session Tree">
                    <field name="name"/>
                    <field name="course_id"/>
                </tree>
            </field>
        </record>