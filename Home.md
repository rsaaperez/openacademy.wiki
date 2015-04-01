#Crear módulo en Odoo:

Usaremos la herramienta de generación de un modulo básico (SCAFFOLD):
Con la línea de comandos situado en la carpeta source de Odoo ejecutamos el siguiente comando:

    ..\runtime\python\python-oe.exe odoo.py scaffold openacademy addons

Esto crea una carpeta llamada openacademy dentro de la carpeta addons que contiene todos los módulos de Odoo.

Dentro de la carpeta openacademy se generaron los archivos básicos de un módulo:
openacademy/\__openerp__.py (Manifiesto)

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

openacademy/\__init__.py (define los import necesarios)

    # -*- coding: utf-8 -*-
    from . import controllers
    from . import models

openacademy/controllers.py (manejador de datos)

    # -*- coding: utf-8 -*-
    from openerp import http

openacademy/demo.xml (carga de datos de ejemplo)

    <openerp>
        <data>
        <!--  -->
        </data>
    </openerp>


openacademy/models.py (define el modelo de los datos)

    # -*- coding: utf-8 -*-
    from openerp import models, fields, api

openacademy/security/ir.model.access.csv (define seguridad)

    id,name,model_id/id,group_id/id,perm_read,perm_write,perm_create,perm_unlink
    access_openacademy_openacademy,openacademy.openacademy,model_openacademy_openacademy,,1,0,0,0

openacademy/templates.xml (define como mostrar los datos)

    <openerp>
        <data>
        <!--  -->
        </data>
    </openerp>


A continuación empezamos a editar los archivos:

openacademy/models.py (definimos el modelo)

    from openerp import models, fields, api
    class Course(models.Model):
        _name = 'openacademy.course'
        name = fields.Char(string="Title", required=True)
        description = fields.Text()

openacademy/demo.xml (añadimos registros con datos de ejemplo)

    <openerp>
        <data>
            <record model="openacademy.course" id="course0">
                <field name="name">Course 0</field>
                <field name="description">Course 0's description
    
    Can have multiple lines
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

Creamos una carpeta views en la raíz del módulo y creamos también el archivo openacademy.xml y lo añadimos en la sección de data.

openacademy/\__openerp__.py

    ...    
    'data': [
            # 'security/ir.model.access.csv',
            'templates.xml',
            'views/openacademy.xml',
        ],
        # only loaded in demonstration mode
        'demo': [
    ...

El contenido de openacademy.xml es el siguiente:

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

Esto debería mostrar una vez instalado en el menú general de Odoo una nueva sección llamada Open Academy, esta contendrá por ahora una acción llamada Courses.

#Vistas Basicas:
A continuación modificaremos openacademy.xml para cambiar la forma en que se muestran los datos.

openacademy/views/openacademy.xml (añadimos un formulario que muestra el nombre y descripción de cada curso)

    <?xml version="1.0" encoding="UTF-8"?>
    <openerp>
        <data>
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
    
            <!-- window action -->
            <!--
                The following tag is an action definition for a "window action",
    ...

Modificamos y añadimos lo siguiente para que en el formulario se muestra una sección que separe en pestañas la descripción y un apartado Acerca de.

    ...
                        <sheet>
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
                        </sheet>
                    </form>
                </field>
    ...

Por ultimo añadimos la opción para buscar los cusros por nombre o descripción

    ...
                 </field>
            </record>
    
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
    
            <!-- window action -->
            <!--
                The following tag is an action definition for a "window action",
    ...

#Relaciones entre Modelos:
Vamos a crear un modelo Sessions que contendrá un curso con un tiempo asignado, para ello creamos la clase Session a models.xml

openacademy/models.py

    ...
        name = fields.Char(string="Title", required=True)
        description = fields.Text()
    
    class Session(models.Model):
        _name = 'openacademy.session'
    
        name = fields.Char(required=True)
        start_date = fields.Date()
        duration = fields.Float(digits=(6, 2), help="Duration in days")
        seats = fields.Integer(string="Number of seats")

Ahora añadimos el acceso a Session:

openacademy/views/openacademy.xml

    ...
            <!-- Full id location:
                 action="openacademy.course_list_action"
                 It is not required when it is the same module -->
    
            <!-- session form view -->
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
        </data>
    </openerp>

Finalmente establecemos las relaciones entre modelos, para ello debemos modifiar el models.xml

###RELACION VARIOS A UNO

openacademy/models.py

    ...
        name = fields.Char(string="Title", required=True)
        description = fields.Text()
    
        responsible_id = fields.Many2one('res.users',
            ondelete='set null', string="Responsible", index=True)
    
    class Session(models.Model):
        _name = 'openacademy.session'
    
        name = fields.Char(required=True)
        start_date = fields.Date()
        duration = fields.Float(digits=(6, 2), help="Duration in days")
        seats = fields.Integer(string="Number of seats")
    
        instructor_id = fields.Many2one('res.partner', string="Instructor")
        course_id = fields.Many2one('openacademy.course',
            ondelete='cascade', string="Course", required=True)

openacademy/views/openacademy.xml

    ...
                        <sheet>
                            <group>
                                <field name="name"/>
                                <field name="responsible_id"/>
                            </group>
                            <notebook>
                                <page string="Description">
    ...
                </field>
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
    
            <!-- window action -->
            <!--
                The following tag is an action definition for a "window action",
    ...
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
    
            <record model="ir.actions.act_window" id="session_list_action">
                <field name="name">Sessions</field>
                <field name="res_model">openacademy.session</field>
    ...

##RELACION UNO A VARIOS

openacademy/models.py

    ...
        responsible_id = fields.Many2one('res.users',
            ondelete='set null', string="Responsible", index=True)
        session_ids = fields.One2many(
            'openacademy.session', 'course_id', string="Sessions")
    
    class Session(models.Model):
    ...

openacademy/views/openacademy.xml

    ...
                                <page string="Description">
                                    <field name="description"/>
                                </page>
                                <page string="Sessions">
                                    <field name="session_ids">
                                        <tree string="Registered sessions">
                                            <field name="name"/>
                                            <field name="instructor_id"/>
                                        </tree>
                                    </field>
                                </page>
                            </notebook>
                        </sheet>
    ...

##RELACION VARIOS A VARIOS:

openacademy/models.py

    ...
        instructor_id = fields.Many2one('res.partner', string="Instructor")
        course_id = fields.Many2one('openacademy.course',
            ondelete='cascade', string="Course", required=True)
        attendee_ids = fields.Many2many('res.partner', string="Attendees")
    ...

openacademy/views/openacademy.xml

    ...
                                    <field name="seats"/>
                                </group>
                            </group>
                            <label for="attendee_ids"/>
                            <field name="attendee_ids"/>
                        </sheet>
                    </form>
                </field>
    ...

Hasta aquí habremos construido las relaciones para:
-   Un curso tiene un usuario Responsable (res.users)
-   Una Session tiene un Instructor (res.partners)
-   Una sesión tiene un curso (openacademy.course)


#Herencia:
Usaremos la herencia para modificar el modelo Partner ya existente en el nucleo de odoo
Crearemos un partner.py y partner.xml

openacademy/\__init__.py

    # -*- coding: utf-8 -*-
    from . import controllers
    from . import models
    from . import partner

openacademy/\__openerp__.py

    ...
            # 'security/ir.model.access.csv',
            'templates.xml',
            'views/openacademy.xml',
            'views/partner.xml',
        ],
        # only loaded in demonstration mode
        'demo': [
    ...

openacademy/partner.py

    # -*- coding: utf-8 -*-
    from openerp import fields, models
    
    class Partner(models.Model):
        _inherit = 'res.partner'
    
        # Add a new column to the res.partner model, by default partners are not
        # instructors
        instructor = fields.Boolean("Instructor", default=False)
    
        session_ids = fields.Many2many('openacademy.session',
            string="Attended Sessions", readonly=True)

openacademy/views/partner.xml

    <?xml version="1.0" encoding="UTF-8"?>
     <openerp>
        <data>
            <!-- Add instructor field to existing view -->
            <record model="ir.ui.view" id="partner_instructor_form_view">
                <field name="name">partner.instructor</field>
                <field name="model">res.partner</field>
                <field name="inherit_id" ref="base.view_partner_form"/>
                <field name="arch" type="xml">
                    <notebook position="inside">
                        <page string="Sessions">
                            <group>
                                <field name="instructor"/>
                                <field name="session_ids"/>
                            </group>
                        </page>
                    </notebook>
                </field>
            </record>
    
            <record model="ir.actions.act_window" id="contact_list_action">
                <field name="name">Contacts</field>
                <field name="res_model">res.partner</field>
                <field name="view_mode">tree,form</field>
            </record>
            <menuitem id="configuration_menu" name="Configuration"
                      parent="main_openacademy_menu"/>
            <menuitem id="contact_menu" name="Contacts"
                      parent="configuration_menu"
                      action="contact_list_action"/>
        </data>
    </openerp>

openacademy/models.py

    ...
        seats = fields.Integer(string="Number of seats")
    
        instructor_id = fields.Many2one('res.partner', string="Instructor",
            domain=['|', ('instructor', '=', True),
                         ('category_id.name', 'ilike', "Teacher")])
        course_id = fields.Many2one('openacademy.course',
            ondelete='cascade', string="Course", required=True)
        attendee_ids = fields.Many2many('res.partner', string="Attendees")
    ...

openacademy/views/partner.xml

    ...
            <menuitem id="contact_menu" name="Contacts"
                      parent="configuration_menu"
                      action="contact_list_action"/>
    
            <record model="ir.actions.act_window" id="contact_cat_list_action">
                <field name="name">Contact Tags</field>
                <field name="res_model">res.partner.category</field>
                <field name="view_mode">tree,form</field>
            </record>
            <menuitem id="contact_cat_menu" name="Contact Tags"
                      parent="configuration_menu"
                      action="contact_cat_list_action"/>
    
            <record model="res.partner.category" id="teacher1">
                <field name="name">Teacher / Level 1</field>
            </record>
            <record model="res.partner.category" id="teacher2">
                <field name="name">Teacher / Level 2</field>
            </record>
        </data>
    </openerp>

Una vez hechos los cambios habremos heredado la el modelo Partner para modicarlo para que tenga un atributo mas que indique si es un instructor además modificamos el modulo para que la session solo sea accesible si ese partner es su instructor.

#Campos computados y valores por defecto:

Puede ser común que muchos campos que se muestran no se recojan directamente de la base de datos si no que estos sean calculados o que puedan tener valores por defecto.

###ESTABLECEMOS LOS CAMPOS COMPUTADOS

openacademy/models.py

    ...
        course_id = fields.Many2one('openacademy.course',
            ondelete='cascade', string="Course", required=True)
        attendee_ids = fields.Many2many('res.partner', string="Attendees")
    
        taken_seats = fields.Float(string="Taken seats", compute='_taken_seats')
    
        @api.one
        @api.depends('seats', 'attendee_ids')
        def _taken_seats(self):
            if not self.seats:
                self.taken_seats = 0.0
            else:
                self.taken_seats = 100.0 * len(self.attendee_ids) / self.seats

openacademy/views/openacademy.xml

    ...
                                    <field name="start_date"/>
                                    <field name="duration"/>
                                    <field name="seats"/>
                                    <field name="taken_seats" widget="progressbar"/>
                                </group>
                            </group>
                            <label for="attendee_ids"/>
    ...
                    <tree string="Session Tree">
                        <field name="name"/>
                        <field name="course_id"/>
                        <field name="taken_seats" widget="progressbar"/>
                    </tree>
                </field>
            </record>
    ...

###ESTABLECEMOS LOS CAMPOS CON VALORES POR DEFECTO

openacademy/models.py

    ...
        _name = 'openacademy.session'
    
        name = fields.Char(required=True)
        start_date = fields.Date(default=fields.Date.today)
        duration = fields.Float(digits=(6, 2), help="Duration in days")
        seats = fields.Integer(string="Number of seats")
        active = fields.Boolean(default=True)
    
        instructor_id = fields.Many2one('res.partner', string="Instructor",
            domain=['|', ('instructor', '=', True),
    ...

openacademy/views/openacademy.xml

    ...
                                    <field name="course_id"/>
                                    <field name="name"/>
                                    <field name="instructor_id"/>
                                    <field name="active"/>
                                </group>
                                <group string="Schedule">
                                    <field name="start_date"/>
    ...


#onChange:

Este mecanismo nos permite lanzar rutinas personalizadas que se lanzan cuando se detecta un cambio en los valores.

openacademy/models.py 

    ...
                self.taken_seats = 0.0
            else:
                self.taken_seats = 100.0 * len(self.attendee_ids) / self.seats
    
        @api.onchange('seats', 'attendee_ids')
        def _verify_valid_seats(self):
            if self.seats < 0:
                return {
                    'warning': {
                        'title': "Incorrect 'seats' value",
                        'message': "The number of available seats may not be negative",
                    },
                }
            if self.seats < len(self.attendee_ids):
                return {
                    'warning': {
                        'title': "Too many attendees",
                        'message': "Increase seats or remove excess attendees",
                    },
                }

#Restricciones de modelo:
Esto nos permite restringir y responder ante incongruencias como por ejemplo que un instructor sea alumno de un curso que él mismo imparte.

openacademy/models.py

    # -*- coding: utf-8 -*-
    
    from openerp import models, fields, api, exceptions
    
    class Course(models.Model):
        _name = 'openacademy.course'
    
    ...
    
                    'message': "Increase seats or remove excess attendees",
                },
            }
    
    @api.one
    @api.constrains('instructor_id', 'attendee_ids')
    def _check_instructor_not_in_attendees(self):
        if self.instructor_id and self.instructor_id in self.attendee_ids:
            raise exceptions.ValidationError("A session's instructor can't be an attendee")

openacademy/models.py

    ... 
       session_ids = fields.One2many(
            'openacademy.session', 'course_id', string="Sessions")
    
        _sql_constraints = [
            ('name_description_check',
             'CHECK(name != description)',
             "The title of the course should not be the description"),
    
            ('name_unique',
             'UNIQUE(name)',
             "The course title must be unique"),
        ]
    
    
    class Session(models.Model):
        _name = 'openacademy.session'
    ...

openacademy/models.py

    ...
        session_ids = fields.One2many(
            'openacademy.session', 'course_id', string="Sessions")
    
        @api.one
        def copy(self, default=None):
            default = dict(default or {})
    
            copied_count = self.search_count(
                [('name', '=like', u"Copy of {}%".format(self.name))])
            if not copied_count:
                new_name = u"Copy of {}".format(self.name)
            else:
                new_name = u"Copy of {} ({})".format(self.name, copied_count)
    
            default['name'] = new_name
            return super(Course, self).copy(default)
    
        _sql_constraints = [
            ('name_description_check',
             'CHECK(name != description)',
    ...

#Vistas avanzadas:

###COLOREAR LISTAS
openacademy/views/openacademy.xml

    ...
                <field name="name">session.tree</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                    <tree string="Session Tree" colors="#0000ff:duration&lt;5;red:duration&gt;15">
                        <field name="name"/>
                        <field name="course_id"/>
                        <field name="duration" invisible="1"/>
                        <field name="taken_seats" widget="progressbar"/>
                    </tree>
                </field>
    ...

###CALENDARIOS
openacademy/models.py

    # -*- coding: utf-8 -*-
    
    from datetime import timedelta
    from openerp import models, fields, api, exceptions
    
    class Course(models.Model):
    ...
        attendee_ids = fields.Many2many('res.partner', string="Attendees")
    
        taken_seats = fields.Float(string="Taken seats", compute='_taken_seats')
        end_date = fields.Date(string="End Date", store=True,
            compute='_get_end_date', inverse='_set_end_date')
    
        @api.one
        @api.depends('seats', 'attendee_ids')
    ...
                }
    
        @api.one
        @api.depends('start_date', 'duration')
        def _get_end_date(self):
            if not (self.start_date and self.duration):
                self.end_date = self.start_date
                return
    
            # Add duration to start_date, but: Monday + 5 days = Saturday, so
            # subtract one second to get on Friday instead
            start = fields.Datetime.from_string(self.start_date)
            duration = timedelta(days=self.duration, seconds=-1)
            self.end_date = start + duration
    
        @api.one
        def _set_end_date(self):
            if not (self.start_date and self.end_date):
                return
    
            # Compute the difference between dates, but: Friday - Monday = 4 days,
            # so add one day to get 5 days instead
            start_date = fields.Datetime.from_string(self.start_date)
            end_date = fields.Datetime.from_string(self.end_date)
            self.duration = (end_date - start_date).days + 1
    
        @api.one
        @api.constrains('instructor_id', 'attendee_ids')
        def _check_instructor_not_in_attendees(self):
            if self.instructor_id and self.instructor_id in self.attendee_ids:  
    ...

openacademy/views/openacademy.xml

    ...
                </field>
            </record>
    
            <!-- calendar view -->
            <record model="ir.ui.view" id="session_calendar_view">
                <field name="name">session.calendar</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                    <calendar string="Session Calendar" date_start="start_date"
                              date_stop="end_date"
                              color="instructor_id">
                        <field name="name"/>
                    </calendar>
                </field>
            </record>
    
            <record model="ir.actions.act_window" id="session_list_action">
                <field name="name">Sessions</field>
                <field name="res_model">openacademy.session</field>
                <field name="view_type">form</field>
                <field name="view_mode">tree,form,calendar</field>
            </record>
    
            <menuitem id="session_menu" name="Sessions"
    ...

###BUSQUEDAS
openacademy/views/openacademy.xml

    ...
                    <search>
                        <field name="name"/>
                        <field name="description"/>
                        <filter name="my_courses" string="My Courses"
                                domain="[('responsible_id', '=', uid)]"/>
                        <group string="Group By">
                            <filter name="by_responsible" string="Responsible"
                                    context="{'group_by': 'responsible_id'}"/>
                        </group>
                    </search>
                </field>
            </record>
    ...
                <field name="res_model">openacademy.course</field>
                <field name="view_type">form</field>
                <field name="view_mode">tree,form</field>
                <field name="context" eval="{'search_default_my_courses': 1}"/>
                <field name="help" type="html">
                    <p class="oe_view_nocontent_create">Create the first course
                    </p>
    ...

###GANT
openacademy/models.py

    ...
        end_date = fields.Date(string="End Date", store=True,
            compute='_get_end_date', inverse='_set_end_date')
    
        hours = fields.Float(string="Duration in hours",
                             compute='_get_hours', inverse='_set_hours')
    
        @api.one
        @api.depends('seats', 'attendee_ids')
        def _taken_seats(self):
    ...
            self.duration = (end_date - start_date).days + 1
    
        @api.one
        @api.depends('duration')
        def _get_hours(self):
            self.hours = self.duration * 24
    
        @api.one
        def _set_hours(self):
            self.duration = self.hours / 24
    
        @api.one
        @api.constrains('instructor_id', 'attendee_ids')
        def _check_instructor_not_in_attendees(self):
            if self.instructor_id and self.instructor_id in self.attendee_ids:
    ...

openacademy/views/openacademy.xml

    ...
                </field>
            </record>
    
            <record model="ir.ui.view" id="session_gantt_view">
                <field name="name">session.gantt</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                    <gantt string="Session Gantt" color="course_id"
                           date_start="start_date" date_delay="hours">
                        <level object="res.partner" link="instructor_id">
                            <field name="name"/>
                        </level>
                    </gantt>
                </field>
            </record>
    
            <record model="ir.actions.act_window" id="session_list_action">
                <field name="name">Sessions</field>
                <field name="res_model">openacademy.session</field>
                <field name="view_type">form</field>
                <field name="view_mode">tree,form,calendar,gantt</field>
            </record>
    
            <menuitem id="session_menu" name="Sessions"
    ...

###GRAFICAS
openacademy/models.py

    ...
        hours = fields.Float(string="Duration in hours",
                             compute='_get_hours', inverse='_set_hours')
    
        attendees_count = fields.Integer(
            string="Attendees count", compute='_get_attendees_count', store=True)
    
        @api.one
        @api.depends('seats', 'attendee_ids')
        def _taken_seats(self):
    ...
            self.duration = self.hours / 24
    
        @api.one
        @api.depends('attendee_ids')
        def _get_attendees_count(self):
            self.attendees_count = len(self.attendee_ids)
    
        @api.one
        @api.constrains('instructor_id', 'attendee_ids')
        def _check_instructor_not_in_attendees(self):
            if self.instructor_id and self.instructor_id in self.attendee_ids:
    ...

openacademy/views/openacademy.xml

    ...
                </field>
            </record>
    
            <record model="ir.ui.view" id="openacademy_session_graph_view">
                <field name="name">openacademy.session.graph</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                    <graph string="Participations by Courses">
                        <field name="course_id"/>
                        <field name="attendees_count" type="measure"/>
                    </graph>
                </field>
            </record>
    
            <record model="ir.actions.act_window" id="session_list_action">
                <field name="name">Sessions</field>
                <field name="res_model">openacademy.session</field>
                <field name="view_type">form</field>
                <field name="view_mode">tree,form,calendar,gantt,graph</field>
            </record>
    
            <menuitem id="session_menu" name="Sessions"
    ...

###KANBAN
openacademy/models.py

    ...
        duration = fields.Float(digits=(6, 2), help="Duration in days")
        seats = fields.Integer(string="Number of seats")
        active = fields.Boolean(default=True)
        color = fields.Integer()
    
        instructor_id = fields.Many2one('res.partner', string="Instructor",
            domain=['|', ('instructor', '=', True),
    ...

openacademy/views/openacademy.xml

    ...
                </field>
            </record>
    
            <record model="ir.ui.view" id="view_openacad_session_kanban">
                <field name="name">openacad.session.kanban</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                    <kanban default_group_by="course_id">
                        <field name="color"/>
                        <templates>
                            <t t-name="kanban-box">
                                <div
                                        t-attf-class="oe_kanban_color_{{kanban_getcolor(record.color.raw_value)}}
                                                      oe_kanban_global_click_edit oe_semantic_html_override
                                                      oe_kanban_card {{record.group_fancy==1 ? 'oe_kanban_card_fancy' : ''}}">
                                    <div class="oe_dropdown_kanban">
                                        <!-- dropdown menu -->
                                        <div class="oe_dropdown_toggle">
                                            <span class="oe_e">#</span>
                                            <ul class="oe_dropdown_menu">
                                                <li>
                                                    <a type="delete">Delete</a>
                                                </li>
                                                <li>
                                                    <ul class="oe_kanban_colorpicker"
                                                        data-field="color"/>
                                                </li>
                                            </ul>
                                        </div>
                                        <div class="oe_clear"></div>
                                    </div>
                                    <div t-attf-class="oe_kanban_content">
                                        <!-- title -->
                                        Session name:
                                        <field name="name"/>
                                        <br/>
                                        Start date:
                                        <field name="start_date"/>
                                        <br/>
                                        duration:
                                        <field name="duration"/>
                                    </div>
                                </div>
                            </t>
                        </templates>
                    </kanban>
                </field>
            </record>
    
            <record model="ir.actions.act_window" id="session_list_action">
                <field name="name">Sessions</field>
                <field name="res_model">openacademy.session</field>
                <field name="view_type">form</field>
                <field name="view_mode">tree,form,calendar,gantt,graph,kanban</field>
            </record>
    
            <menuitem id="session_menu" name="Sessions"
    ...

#Workflows:
Son modelos que indican el estado de un proceso. De esta manera lo usaremos para indicar si una sesión ya ha terminano o sigue en progreso.

openacademy/models.py

    ...
        attendees_count = fields.Integer(
            string="Attendees count", compute='_get_attendees_count', store=True)
    
        state = fields.Selection([
             ('draft', "Draft"),
             ('confirmed', "Confirmed"),
             ('done', "Done"),
        ], default='draft')
    
        @api.one
        def action_draft(self):
            self.state = 'draft'
    
        @api.one
        def action_confirm(self):
            self.state = 'confirmed'
    
        @api.one
        def action_done(self):
            self.state = 'done'
    
        @api.one
        @api.depends('seats', 'attendee_ids')
        def _taken_seats(self):
    ...

openacademy/views/openacademy.xml

    ...
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                    <form string="Session Form">
                        <header>
                            <button name="action_draft" type="object"
                                    string="Reset to draft"
                                    states="confirmed,done"/>
                            <button name="action_confirm" type="object"
                                    string="Confirm" states="draft"
                                    class="oe_highlight"/>
                            <button name="action_done" type="object"
                                    string="Mark as done" states="confirmed"
                                    class="oe_highlight"/>
                            <field name="state" widget="statusbar"/>
                        </header>
    
                        <sheet>
                            <group>
                                <group string="General">
    ...

openacademy/\__openerp__.py

    ...
            'templates.xml',
            'views/openacademy.xml',
            'views/partner.xml',
            'views/session_workflow.xml',
        ],
        # only loaded in demonstration mode
        'demo': [
    ...

openacademy/models.py

    ...
             ('draft', "Draft"),
             ('confirmed', "Confirmed"),
             ('done', "Done"),
        ])
    
        @api.one
        def action_draft(self):
    ...

openacademy/views/openacademy.xml

    ...
                <field name="arch" type="xml">
                    <form string="Session Form">
                        <header>
                            <button name="draft" type="workflow"
                                    string="Reset to draft"
                                    states="confirmed,done"/>
                            <button name="confirm" type="workflow"
                                    string="Confirm" states="draft"
                                    class="oe_highlight"/>
                            <button name="done" type="workflow"
                                    string="Mark as done" states="confirmed"
                                    class="oe_highlight"/>
                            <field name="state" widget="statusbar"/>
    ...

openacademy/views/session_workflow.xml

    <openerp>
        <data>
            <record model="workflow" id="wkf_session">
                <field name="name">OpenAcademy sessions workflow</field>
                <field name="osv">openacademy.session</field>
                <field name="on_create">True</field>
            </record>
    
            <record model="workflow.activity" id="draft">
                <field name="name">Draft</field>
                <field name="wkf_id" ref="wkf_session"/>
                <field name="flow_start" eval="True"/>
                <field name="kind">function</field>
                <field name="action">action_draft()</field>
            </record>
            <record model="workflow.activity" id="confirmed">
                <field name="name">Confirmed</field>
                <field name="wkf_id" ref="wkf_session"/>
                <field name="kind">function</field>
                <field name="action">action_confirm()</field>
            </record>
            <record model="workflow.activity" id="done">
                <field name="name">Done</field>
                <field name="wkf_id" ref="wkf_session"/>
                <field name="kind">function</field>
                <field name="action">action_done()</field>
            </record>
    
            <record model="workflow.transition" id="session_draft_to_confirmed">
                <field name="act_from" ref="draft"/>
                <field name="act_to" ref="confirmed"/>
                <field name="signal">confirm</field>
            </record>
            <record model="workflow.transition" id="session_confirmed_to_draft">
                <field name="act_from" ref="confirmed"/>
                <field name="act_to" ref="draft"/>
                <field name="signal">draft</field>
            </record>
            <record model="workflow.transition" id="session_done_to_draft">
                <field name="act_from" ref="done"/>
                <field name="act_to" ref="draft"/>
                <field name="signal">draft</field>
            </record>
            <record model="workflow.transition" id="session_confirmed_to_done">
                <field name="act_from" ref="confirmed"/>
                <field name="act_to" ref="done"/>
                <field name="signal">done</field>
            </record>
        </data>
    </openerp>

openacademy/views/session_workflow.xml

    ...
                <field name="act_to" ref="done"/>
                <field name="signal">done</field>
            </record>
    
            <record model="workflow.transition" id="session_auto_confirm_half_filled">
                <field name="act_from" ref="draft"/>
                <field name="act_to" ref="confirmed"/>
                <field name="condition">taken_seats &gt; 50</field>
            </record>
        </data>
    </openerp>

openacademy/views/session_workflow.xml

    ...
                <field name="on_create">True</field>
            </record>
    
            <record model="ir.actions.server" id="set_session_to_draft">
                <field name="name">Set session to Draft</field>
                <field name="model_id" ref="model_openacademy_session"/>
                <field name="code">
    recs = self.browse(cr, uid, context['active_ids'], context=context)
    recs.action_draft()
                </field>
            </record>
            <record model="workflow.activity" id="draft">
                <field name="name">Draft</field>
                <field name="wkf_id" ref="wkf_session"/>
                <field name="flow_start" eval="True"/>
                <field name="kind">dummy</field>
                <field name="action"></field>
                <field name="action_id" ref="set_session_to_draft"/>
            </record>
    
            <record model="ir.actions.server" id="set_session_to_confirmed">
                <field name="name">Set session to Confirmed</field>
                <field name="model_id" ref="model_openacademy_session"/>
                <field name="code">
    recs = self.browse(cr, uid, context['active_ids'], context=context)
    recs.action_confirm()
                </field>
            </record>
            <record model="workflow.activity" id="confirmed">
                <field name="name">Confirmed</field>
                <field name="wkf_id" ref="wkf_session"/>
                <field name="kind">dummy</field>
                <field name="action"></field>
                <field name="action_id" ref="set_session_to_confirmed"/>
            </record>
    
            <record model="ir.actions.server" id="set_session_to_done">
                <field name="name">Set session to Done</field>
                <field name="model_id" ref="model_openacademy_session"/>
                <field name="code">
    recs = self.browse(cr, uid, context['active_ids'], context=context)
    recs.action_done()
                </field>
            </record>
            <record model="workflow.activity" id="done">
                <field name="name">Done</field>
                <field name="wkf_id" ref="wkf_session"/>
                <field name="kind">dummy</field>
                <field name="action"></field>
                <field name="action_id" ref="set_session_to_done"/>
            </record>
    
            <record model="workflow.transition" id="session_draft_to_confirmed">

#Seguridad:
Tenemos a disposición un sistema de control de acceso que nos permite controlar que usuarios pueden usar este modulo.

openacademy/\__openerp__.py

    ...
        # always loaded
        'data': [
            'security/security.xml',
            'security/ir.model.access.csv',
            'templates.xml',
            'views/openacademy.xml',
            'views/partner.xml',
    ...

openacademy/security/ir.model.access.csv

    id,name,model_id/id,group_id/id,perm_read,perm_write,perm_create,perm_unlink
    course_manager,course manager,model_openacademy_course,group_manager,1,1,1,1
    session_manager,session manager,model_openacademy_session,group_manager,1,1,1,1
    course_read_all,course all,model_openacademy_course,,1,0,0,0
    session_read_all,session all,model_openacademy_session,,1,0,0,0

openacademy/security/security.xml

    <openerp>
        <data>
            <record id="group_manager" model="res.groups">
                <field name="name">OpenAcademy / Manager</field>
            </record>
        </data>
    </openerp>

openacademy/security/security.xml

    ...
            <record id="group_manager" model="res.groups">
                <field name="name">OpenAcademy / Manager</field>
            </record>
        
            <record id="only_responsible_can_modify" model="ir.rule">
                <field name="name">Only Responsible can modify Course</field>
                <field name="model_id" ref="model_openacademy_course"/>
                <field name="groups" eval="[(4, ref('openacademy.group_manager'))]"/>
                <field name="perm_read" eval="0"/>
                <field name="perm_write" eval="1"/>
                <field name="perm_create" eval="0"/>
                <field name="perm_unlink" eval="1"/>
                <field name="domain_force">
                    ['|', ('responsible_id','=',False),
                          ('responsible_id','=',user.id)]
                </field>
            </record>
        </data>
    </openerp>

#Wizards:
Nos permiten crear diálogos interactivos para trabajar con los formularios

openacademy/\__init__.py

    from . import controllers
    from . import models
    from . import partner
    from . import wizard

openacademy/wizard.py

    # -*- coding: utf-8 -*-
    
    from openerp import models, fields, api
    
    class Wizard(models.TransientModel):
        _name = 'openacademy.wizard'
    
        session_id = fields.Many2one('openacademy.session',
            string="Session", required=True)
        attendee_ids = fields.Many2many('res.partner', string="Attendees")

openacademy/wizard.py

    class Wizard(models.TransientModel):
        _name = 'openacademy.wizard'
    
        def _default_session(self):
            return self.env['openacademy.session'].browse(self._context.get('active_id'))
    
        session_id = fields.Many2one('openacademy.session',
            string="Session", required=True, default=_default_session)
        attendee_ids = fields.Many2many('res.partner', string="Attendees")

openacademy/views/openacademy.xml

    ...
            <menuitem id="session_menu" name="Sessions"
                      parent="openacademy_menu"
                      action="session_list_action"/>
    
            <record model="ir.ui.view" id="wizard_form_view">
                <field name="name">wizard.form</field>
                <field name="model">openacademy.wizard</field>
                <field name="arch" type="xml">
                    <form string="Add Attendees">
                        <group>
                            <field name="session_id"/>
                            <field name="attendee_ids"/>
                        </group>
                    </form>
                </field>
            </record>
    
            <act_window id="launch_session_wizard"
                        name="Add Attendees"
                        src_model="openacademy.session"
                        res_model="openacademy.wizard"
                        view_mode="form"
                        target="new"
                        key2="client_action_multi"/>
        </data>
    </openerp>

openacademy/views/openacademy.xml

    ...
                            <field name="session_id"/>
                            <field name="attendee_ids"/>
                        </group>
                        <footer>
                            <button name="subscribe" type="object"
                                    string="Subscribe" class="oe_highlight"/>
                            or
                            <button special="cancel" string="Cancel"/>
                        </footer>
                    </form>
                </field>
            </record>
    ...

openacademy/wizard.py

    ...
        session_id = fields.Many2one('openacademy.session',
            string="Session", required=True, default=_default_session)
        attendee_ids = fields.Many2many('res.partner', string="Attendees")
    
        @api.multi
        def subscribe(self):
            self.session_id.attendee_ids |= self.attendee_ids
            return {}

openacademy/views/openacademy.xml

    ...
                <field name="arch" type="xml">
                    <form string="Add Attendees">
                        <group>
                            <field name="session_ids"/>
                            <field name="attendee_ids"/>
                        </group>
                        <footer>
    ...

openacademy/wizard.py

    class Wizard(models.TransientModel):
        _name = 'openacademy.wizard'
    
        def _default_sessions(self):
            return self.env['openacademy.session'].browse(self._context.get('active_ids'))
    
        session_ids = fields.Many2many('openacademy.session',
            string="Sessions", required=True, default=_default_sessions)
        attendee_ids = fields.Many2many('res.partner', string="Attendees")
    
        @api.multi
        def subscribe(self):
            for session in self.session_ids:
                session.attendee_ids |= self.attendee_ids
            return {}

#Reportes:
Odoo 8.0 tiene un nuevo motor para generar informes.

openacademy/\__openerp__.py

    ...
            'views/openacademy.xml',
            'views/partner.xml',
            'views/session_workflow.xml',
            'reports.xml',
        ],
        # only loaded in demonstration mode
        'demo': [
    ...

openacademy/reports.xml

    <openerp>
    <data>
        <report
            id="report_session"
            model="openacademy.session"
            string="Session Report"
            name="openacademy.report_session_view"
            file="openacademy.report_session"
            report_type="qweb-pdf" />
    
        <template id="report_session_view">
            <t t-call="report.html_container">
                <t t-foreach="docs" t-as="doc">
                    <t t-call="report.external_layout">
                        <div class="page">
                            <h2 t-field="doc.name"/>
                            <p>From <span t-field="doc.start_date"/> to <span t-field="doc.end_date"/></p>
                            <h3>Attendees:</h3>
                            <ul>
                                <t t-foreach="doc.attendee_ids" t-as="attendee">
                                    <li><span t-field="attendee.name"/></li>
                                </t>
                            </ul>
                        </div>
                    </t>
                </t>
            </t>
        </template>
    </data>
    </openerp>

openacademy/\__openerp__.py

    ...
        'version': '0.1',
    
        # any module necessary for this one to work correctly
        'depends': ['base', 'board'],
    
        # always loaded
        'data': [
            'views/openacademy.xml',
            'views/partner.xml',
            'views/session_workflow.xml',
            'views/session_board.xml',
            'reports.xml',
        ],
        # only loaded in demonstration mode

openacademy/views/session_board.xml

    <?xml version="1.0"?>
    <openerp>
        <data>
            <record model="ir.actions.act_window" id="act_session_graph">
                <field name="name">Attendees by course</field>
                <field name="res_model">openacademy.session</field>
                <field name="view_type">form</field>
                <field name="view_mode">graph</field>
                <field name="view_id"
                       ref="openacademy.openacademy_session_graph_view"/>
            </record>
            <record model="ir.actions.act_window" id="act_session_calendar">
                <field name="name">Sessions</field>
                <field name="res_model">openacademy.session</field>
                <field name="view_type">form</field>
                <field name="view_mode">calendar</field>
                <field name="view_id" ref="openacademy.session_calendar_view"/>
            </record>
            <record model="ir.actions.act_window" id="act_course_list">
                <field name="name">Courses</field>
                <field name="res_model">openacademy.course</field>
                <field name="view_type">form</field>
                <field name="view_mode">tree,form</field>
            </record>
            <record model="ir.ui.view" id="board_session_form">
                <field name="name">Session Dashboard Form</field>
                <field name="model">board.board</field>
                <field name="type">form</field>
                <field name="arch" type="xml">
                    <form string="Session Dashboard">
                        <board style="2-1">
                            <column>
                                <action
                                    string="Attendees by course"
                                    name="%(act_session_graph)d"
                                    height="150"
                                    width="510"/>
                                <action
                                    string="Sessions"
                                    name="%(act_session_calendar)d"/>
                            </column>
                            <column>
                                <action
                                    string="Courses"
                                    name="%(act_course_list)d"/>
                            </column>
                        </board>
                    </form>
                </field>
            </record>
            <record model="ir.actions.act_window" id="open_board_session">
              <field name="name">Session Dashboard</field>
              <field name="res_model">board.board</field>
              <field name="view_type">form</field>
              <field name="view_mode">form</field>
              <field name="usage">menu</field>
              <field name="view_id" ref="board_session_form"/>
            </record>
    
            <menuitem
                name="Session Dashboard" parent="base.menu_reporting_dashboard"
                action="open_board_session"
                sequence="1"
                id="menu_board_session" icon="terp-graph"/>
        </data>
    </openerp>

#Resultado final:
El modulo ahora consta de los siguientes archivos:

openacademy/\__init__.py

    # -*- coding: utf-8 -*-
    
    import controllers
    import models
    import partner
    import wizard

openacademy/controllers.py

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

openacademy/\__openerp__.py

    # -*- coding: utf-8 -*-
    
    {
        'name': "Open Academy",
    
        'summary': """
            Manage trainings""",
    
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
        'depends': ['base','board'],
    
        # always loaded
        'data': [
            'demo.xml',
            'security/security.xml',
            'security/ir.model.access.csv',
            'templates.xml',
            'views/openacademy.xml',
            'views/partner.xml',
            'views/session_workflow.xml',
            'views/session_board.xml',
            'reports.xml',
        ],
        # only loaded in demonstration mode
        'demo': [
            'demo.xml',
        ],
    }

openacademy/demo.xml

    <openerp>
      <data>
        <record model="openacademy.course" id="course0">
            <field name="name">Course 0</field>
            <field name="description">Course 0's description
    
    Can have multiple lines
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

openacademy/models.py

    # -*- coding: utf-8 -*-
    from datetime import timedelta
    from openerp import models, fields, api, exceptions
    
    class Course(models.Model):
        _name = 'openacademy.course'
    
        name = fields.Char(string="Title", required=True)
        description = fields.Text()
    
        responsible_id = fields.Many2one('res.users', ondelete='set null', string="Responsible", index=True)
        session_ids = fields.One2many('openacademy.session', 'course_id', string="Sessions")
    
        @api.one
        def copy(self, default=None):
            default = dict(default or {})
    
            copied_count = self.search_count(
                [('name', '=like', u"Copy of {}%".format(self.name))])
            if not copied_count:
                new_name = u"Copy of {}".format(self.name)
            else:
                new_name = u"Copy of {} ({})".format(self.name, copied_count)
    
            default['name'] = new_name
            return super(Course, self).copy(default)
    
        _sql_constraints = [
            ('name_description_check',
             'CHECK(name != description)',
             "The title of the course should not be the description"),
    
            ('name_unique',
             'UNIQUE(name)',
             "The course title must be unique"),
        ]
    
    class Session(models.Model):
        _name = 'openacademy.session'
    
        name = fields.Char(required=True)
        start_date = fields.Date(default=fields.Date.today)
        duration = fields.Float(digits=(6, 2), help="Duration in days")
        seats = fields.Integer(string="Number of seats")
        active = fields.Boolean(default=True)
        color = fields.Integer()
    
        instructor_id = fields.Many2one('res.partner', string="Instructor", domain=['|', ('instructor', '=', True), ('category_id.name', 'ilike', "Teacher")])
        course_id = fields.Many2one('openacademy.course', ondelete='cascade', string="Course", required=True)
        attendee_ids = fields.Many2many('res.partner', string="Attendees")
    
        taken_seats = fields.Float(string="Taken seats", compute='_taken_seats')
        end_date = fields.Date(string="End Date", store=True, compute='_get_end_date', inverse='_set_end_date')
        hours = fields.Float(string="Duration in hours", compute='_get_hours', inverse='_set_hours')
    
        attendees_count = fields.Integer(string="Attendees count", compute='_get_attendees_count', store=True)
    
        state = fields.Selection([
             ('draft', "Draft"),
             ('confirmed', "Confirmed"),
             ('done', "Done"),
        ])
        @api.one
        def action_draft(self):
            self.state = 'draft'
        @api.one
        def action_confirm(self):
            self.state = 'confirmed'
    
        @api.one
        def action_done(self):
            self.state = 'done'
    
        @api.one
        @api.depends('seats', 'attendee_ids')
        def _taken_seats(self):
            if not self.seats:
                self.taken_seats = 0.0
            else:
                self.taken_seats = 100.0 * len(self.attendee_ids) / self.seats
    
        @api.onchange('seats', 'attendee_ids')
        def _verify_valid_seats(self):
            if self.seats < 0:
                return {
                    'warning': {
                        'title': "Incorrect 'seats' value",
                        'message': "The number of available seats may not be negative",
                    },
                }
            if self.seats < len(self.attendee_ids):
                return {
                    'warning': {
                        'title': "Too many attendees",
                        'message': "Increase seats or remove excess attendees",
                    },
                }
    
        @api.one
        @api.depends('start_date', 'duration')
        def _get_end_date(self):
            if not (self.start_date and self.duration):
                self.end_date = self.start_date
                return
    
            # Add duration to start_date, but: Monday + 5 days = Saturday, so
            # subtract one second to get on Friday instead
            start = fields.Datetime.from_string(self.start_date)
            duration = timedelta(days=self.duration, seconds=-1)
            self.end_date = start + duration
    
        @api.one
        def _set_end_date(self):
            if not (self.start_date and self.end_date):
                return
            # Compute the difference between dates, but: Friday - Monday = 4 days,
            # so add one day to get 5 days instead
            start_date = fields.Datetime.from_string(self.start_date)
            end_date = fields.Datetime.from_string(self.end_date)
            self.duration = (end_date - start_date).days + 1
    
        @api.one
        @api.depends('duration')
        def _get_hours(self):
            self.hours = self.duration * 24
    
        @api.one
        def _set_hours(self):
            self.duration = self.hours / 24
    
        @api.one
        @api.depends('attendee_ids')
        def _get_attendees_count(self):
            self.attendees_count = len(self.attendee_ids)
    
        @api.one
        @api.constrains('instructor_id', 'attendee_ids')
        def _check_instructor_not_in_attendees(self):
            if self.instructor_id and self.instructor_id in self.attendee_ids:
                raise exceptions.ValidationError("A session's instructor can't be an attendee")

openacademy/partner.py

    # -*- coding: utf-8 -*-
    from openerp import fields, models
    
    class Partner(models.Model):
        _inherit = 'res.partner'
    
        # Add a new column to the res.partner model, by default partners are not
        # instructors
        instructor = fields.Boolean("Instructor", default=False)
    
        session_ids = fields.Many2many('openacademy.session', string="Attended Sessions", readonly=True)

openacademy/templates.xml

    <openerp>
        <data>
            <!-- <template id="listing"> -->
            <!--   <ul> -->
            <!--     <li t-foreach="objects" t-as="object"> -->
            <!--       <a t-attf-href="#{ root }/objects/#{ object.id }"> -->
            <!--         <t t-esc="object.display_name"/> -->
            <!--       </a> -->
            <!--     </li> -->
            <!--   </ul> -->
            <!-- </template> -->
            <!-- <template id="object"> -->
            <!--   <h1><t t-esc="object.display_name"/></h1> -->
            <!--   <dl> -->
            <!--     <t t-foreach="object._fields" t-as="field"> -->
            <!--       <dt><t t-esc="field"/></dt> -->
            <!--       <dd><t t-esc="object[field]"/></dd> -->
            <!--     </t> -->
            <!--   </dl> -->
            <!-- </template> -->
        </data>
    </openerp>

openacademy/wizard.xml

    # -*- coding: utf-8 -*-
    
    from openerp import models, fields, api
    
    class Wizard(models.TransientModel):
        _name = 'openacademy.wizard'
    
        def _default_sessions(self):
            return self.env['openacademy.session'].browse(self._context.get('active_ids'))
    
        session_ids = fields.Many2many('openacademy.session',
            string="Sessions", required=True, default=_default_sessions)
        attendee_ids = fields.Many2many('res.partner', string="Attendees")
    
        @api.multi
        def subscribe(self):
            for session in self.session_ids:
                session.attendee_ids |= self.attendee_ids
            return {}

openacademy/views/openacademy.xml 

    <?xml version="1.0" encoding="UTF-8"?>
    <openerp>
      <data>
        <record model="ir.ui.view" id="course_form_view">
          <field name="name">course.form</field>
          <field name="model">openacademy.course</field>
          <field name="arch" type="xml">
            <form string="Course Form">
              <sheet>
                <group>
                  <field name="name"/>
                  <field name="responsible_id"/>
                </group>
                <notebook>
                  <page string="Description">
                    <field name="description"/>
                  </page>
                  <page string="Sessions">
                    <field name="session_ids">
                      <tree string="Registered sessions">
                        <field name="name"/>
                        <field name="instructor_id"/>
                        <field name="active"/>
                      </tree>
                    </field>
                  </page>
                  <page string="About">
                    This is an example of notebooks
                  </page>
                </notebook>
              </sheet>
            </form>
          </field>
        </record>
        <record model="ir.ui.view" id="course_search_view">
          <field name="name">course.search</field>
          <field name="model">openacademy.course</field>
          <field name="arch" type="xml">
            <search>
              <field name="name"/>
              <field name="description"/>
              <filter name="my_courses" string="My Courses"
                domain="[('responsible_id', '=', uid)]"/>
                <group string="Group By">
                  <filter name="by_responsible" string="Responsible"
                    context="{'group_by': 'responsible_id'}"/>
                  </group>
                </search>
              </field>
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
            <field name="context" eval="{'search_default_my_courses': 1}"/>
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
    
              <!-- session form view -->
              <record model="ir.ui.view" id="session_form_view">
                <field name="name">session.form</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                  <form string="Session Form">
                    <header>
                      <button name="draft" type="workflow"
                              string="Reset to draft"
                              states="confirmed,done"/>
                      <button name="confirm" type="workflow"
                              string="Confirm" states="draft"
                              class="oe_highlight"/>
                      <button name="done" type="workflow"
                                string="Mark as done" states="confirmed"
                                class="oe_highlight"/>
                        <field name="state" widget="statusbar"/>
                    </header>
                    <sheet>
                      <group string="General">
                        <field name="course_id"/>
                        <field name="name"/>
                        <field name="instructor_id"/>
                      </group>
                      <group string="Schedule">
                        <field name="start_date"/>
                        <field name="duration"/>
                        <field name="seats"/>
                        <field name="taken_seats" widget="progressbar"/>
                      </group>
                      <label for="attendee_ids"/>
                      <field name="attendee_ids"/>
                    </sheet>
                  </form>
                </field>
              </record>
    
              <!-- session tree/list view -->
              <record model="ir.ui.view" id="session_tree_view">
                <field name="name">session.tree</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                  <tree string="Session Tree" colors="#0000ff:duration&lt;5;red:duration&gt;15">
                    <field name="name"/>
                    <field name="course_id"/>
                    <field name="duration" invisible="1"/>
                    <field name="taken_seats" widget="progressbar"/>
                  </tree>
                </field>
              </record>
    
              <!-- calendar view -->
              <record model="ir.ui.view" id="session_calendar_view">
                <field name="name">session.calendar</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                  <calendar string="Session Calendar" date_start="start_date"
                    date_stop="end_date"
                    color="instructor_id">
                    <field name="name"/>
                  </calendar>
                </field>
              </record>
    
              <record model="ir.ui.view" id="session_gantt_view">
                <field name="name">session.gantt</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                  <gantt string="Session Gantt" color="course_id"
                    date_start="start_date" date_delay="hours">
                    <level object="res.partner" link="instructor_id">
                      <field name="name"/>
                    </level>
                  </gantt>
                </field>
              </record>
    
              <record model="ir.ui.view" id="openacademy_session_graph_view">
                <field name="name">openacademy.session.graph</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                  <graph string="Participations by Courses">
                    <field name="course_id"/>
                    <field name="attendees_count" type="measure"/>
                  </graph>
                </field>
              </record>
    
              <record model="ir.ui.view" id="view_openacad_session_kanban">
                <field name="name">openacad.session.kanban</field>
                <field name="model">openacademy.session</field>
                <field name="arch" type="xml">
                  <kanban default_group_by="course_id">
                    <field name="color"/>
                    <templates>
                      <t t-name="kanban-box">
                        <div
                          t-attf-class="oe_kanban_color_{{kanban_getcolor(record.color.raw_value)}}
                          oe_kanban_global_click_edit oe_semantic_html_override
                          oe_kanban_card {{record.group_fancy==1 ? 'oe_kanban_card_fancy' : ''}}">
                          <div class="oe_dropdown_kanban">
                            <!-- dropdown menu -->
                            <div class="oe_dropdown_toggle">
                              <span class="oe_e">#</span>
                              <ul class="oe_dropdown_menu">
                                <li>
                                  <a type="delete">Delete</a>
                                </li>
                                <li>
                                  <ul class="oe_kanban_colorpicker"
                                    data-field="color"/>
                                  </li>
                                </ul>
                              </div>
                              <div class="oe_clear"></div>
                            </div>
                            <div t-attf-class="oe_kanban_content">
                              <!-- title -->
                              Session name:
                              <field name="name"/>
                              <br/>
                              Start date:
                              <field name="start_date"/>
                              <br/>
                              duration:
                              <field name="duration"/>
                            </div>
                          </div>
                        </t>
                      </templates>
                    </kanban>
                  </field>
                </record>
    
                <record model="ir.actions.act_window" id="session_list_action">
                  <field name="name">Sessions</field>
                  <field name="res_model">openacademy.session</field>
                  <field name="view_type">form</field>
                  <field name="view_mode">tree,form,calendar,gantt,graph,kanban</field>
                </record>
    
    
                <menuitem id="session_menu" name="Sessions"
                  parent="openacademy_menu"
                  action="session_list_action"/>
    
                  <record model="ir.ui.view" id="wizard_form_view">
        <field name="name">wizard.form</field>
        <field name="model">openacademy.wizard</field>
        <field name="arch" type="xml">
            <form string="Add Attendees">
                <group>
                    <field name="session_ids"/>
                    <field name="attendee_ids"/>
                </group>
                <footer>
                    <button name="subscribe" type="object"
                            string="Subscribe" class="oe_highlight"/>
                    or
                    <button special="cancel" string="Cancel"/>
                </footer>
            </form>
        </field>
    </record>
    
    <act_window id="launch_session_wizard"
                name="Add Attendees"
                src_model="openacademy.session"
                res_model="openacademy.wizard"
                view_mode="form"
                target="new"
                key2="client_action_multi"/>
    
        </data>
    </openerp>

openacademy/views/partner.xml

    <?xml version="1.0" encoding="UTF-8"?>
    <openerp>
      <data>
        <!-- Add instructor field to existing view -->
        <record model="ir.ui.view" id="partner_instructor_form_view">
          <field name="name">partner.instructor</field>
          <field name="model">res.partner</field>
          <field name="inherit_id" ref="base.view_partner_form"/>
          <field name="arch" type="xml">
            <notebook position="inside">
              <page string="Sessions">
                <group>
                  <field name="instructor"/>
                  <field name="session_ids"/>
                </group>
              </page>
            </notebook>
          </field>
        </record>
    
        <record model="ir.actions.act_window" id="contact_list_action">
          <field name="name">Contacts</field>
          <field name="res_model">res.partner</field>
          <field name="view_mode">tree,form</field>
        </record>
        <menuitem id="configuration_menu" name="Configuration"
          parent="main_openacademy_menu"/>
          <menuitem id="contact_menu" name="Contacts"
            parent="configuration_menu"
            action="contact_list_action"/>
            <record model="ir.actions.act_window" id="contact_cat_list_action">
              <field name="name">Contact Tags</field>
              <field name="res_model">res.partner.category</field>
              <field name="view_mode">tree,form</field>
            </record>
            <menuitem id="contact_cat_menu" name="Contact Tags"
              parent="configuration_menu"
              action="contact_cat_list_action"/>
    
              <record model="res.partner.category" id="teacher1">
                <field name="name">Teacher / Level 1</field>
              </record>
              <record model="res.partner.category" id="teacher2">
                <field name="name">Teacher / Level 2</field>
              </record>
            </data>
          </openerp>

openacademy/views/session_board.xml

    <?xml version="1.0"?>
    <openerp>
        <data>
            <record model="ir.actions.act_window" id="act_session_graph">
                <field name="name">Attendees by course</field>
                <field name="res_model">openacademy.session</field>
                <field name="view_type">form</field>
                <field name="view_mode">graph</field>
                <field name="view_id"
                       ref="openacademy.openacademy_session_graph_view"/>
            </record>
            <record model="ir.actions.act_window" id="act_session_calendar">
                <field name="name">Sessions</field>
                <field name="res_model">openacademy.session</field>
                <field name="view_type">form</field>
                <field name="view_mode">calendar</field>
                <field name="view_id" ref="openacademy.session_calendar_view"/>
            </record>
            <record model="ir.actions.act_window" id="act_course_list">
                <field name="name">Courses</field>
                <field name="res_model">openacademy.course</field>
                <field name="view_type">form</field>
                <field name="view_mode">tree,form</field>
            </record>
            <record model="ir.ui.view" id="board_session_form">
                <field name="name">Session Dashboard Form</field>
                <field name="model">board.board</field>
                <field name="type">form</field>
                <field name="arch" type="xml">
                    <form string="Session Dashboard">
                        <board style="2-1">
                            <column>
                                <action
                                    string="Attendees by course"
                                    name="%(act_session_graph)d"
                                    height="150"
                                    width="510"/>
                                <action
                                    string="Sessions"
                                    name="%(act_session_calendar)d"/>
                            </column>
                            <column>
                                <action
                                    string="Courses"
                                    name="%(act_course_list)d"/>
                            </column>
                        </board>
                    </form>
                </field>
            </record>
            <record model="ir.actions.act_window" id="open_board_session">
              <field name="name">Session Dashboard</field>
              <field name="res_model">board.board</field>
              <field name="view_type">form</field>
              <field name="view_mode">form</field>
              <field name="usage">menu</field>
              <field name="view_id" ref="board_session_form"/>
            </record>
    
            <menuitem
                name="Session Dashboard" parent="base.menu_reporting_dashboard"
                action="open_board_session"
                sequence="1"
                id="menu_board_session" icon="terp-graph"/>
        </data>
    </openerp>

openacademy/views/session_workflow.xml

    <openerp>
        <data>
            <record model="workflow" id="wkf_session">
                <field name="name">OpenAcademy sessions workflow</field>
                <field name="osv">openacademy.session</field>
                <field name="on_create">True</field>
            </record>
            <record model="ir.actions.server" id="set_session_to_draft">
                <field name="name">Set session to Draft</field>
                <field name="model_id" ref="model_openacademy_session"/>
                <field name="code">
    recs = self.browse(cr, uid, context['active_ids'], context=context)
    recs.action_draft()
                </field>
            </record>
            <record model="workflow.activity" id="draft">
                <field name="name">Draft</field>
                <field name="wkf_id" ref="wkf_session"/>
                <field name="flow_start" eval="True"/>
                <field name="kind">dummy</field>
                <field name="action"></field>
                <field name="action_id" ref="set_session_to_draft"/>
            </record>
    
            <record model="ir.actions.server" id="set_session_to_confirmed">
                <field name="name">Set session to Confirmed</field>
                <field name="model_id" ref="model_openacademy_session"/>
                <field name="code">
    recs = self.browse(cr, uid, context['active_ids'], context=context)
    recs.action_confirm()
                </field>
            </record>
            <record model="workflow.activity" id="confirmed">
                <field name="name">Confirmed</field>
                <field name="wkf_id" ref="wkf_session"/>
                <field name="kind">dummy</field>
                <field name="action"></field>
                <field name="action_id" ref="set_session_to_confirmed"/>
            </record>
    
            <record model="ir.actions.server" id="set_session_to_done">
                <field name="name">Set session to Done</field>
                <field name="model_id" ref="model_openacademy_session"/>
                <field name="code">
    recs = self.browse(cr, uid, context['active_ids'], context=context)
    recs.action_done()
                </field>
            </record>
            <record model="workflow.activity" id="done">
                <field name="name">Done</field>
                <field name="wkf_id" ref="wkf_session"/>
                <field name="kind">dummy</field>
                <field name="action"></field>
                <field name="action_id" ref="set_session_to_done"/>
            </record>
    
            <record model="workflow.transition" id="session_draft_to_confirmed">
                <field name="act_from" ref="draft"/>
                <field name="act_to" ref="confirmed"/>
                <field name="signal">confirm</field>
            </record>
            <record model="workflow.transition" id="session_confirmed_to_draft">
                <field name="act_from" ref="confirmed"/>
                <field name="act_to" ref="draft"/>
                <field name="signal">draft</field>
            </record>
            <record model="workflow.transition" id="session_done_to_draft">
                <field name="act_from" ref="done"/>
                <field name="act_to" ref="draft"/>
                <field name="signal">draft</field>
            </record>
            <record model="workflow.transition" id="session_confirmed_to_done">
                <field name="act_from" ref="confirmed"/>
                <field name="act_to" ref="done"/>
                <field name="signal">done</field>
            </record>
            <record model="workflow.transition" id="session_auto_confirm_half_filled">
                <field name="act_from" ref="draft"/>
                <field name="act_to" ref="confirmed"/>
                <field name="condition">taken_seats &gt; 50</field>
            </record>
        </data>
    </openerp>

openacademy/security/ir.model.access.csv

    id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
    course_manager,course manager,model_openacademy_course,group_manager,1,1,1,1
    session_manager,session manager,model_openacademy_session,group_manager,1,1,1,1
    course_read_all,course all,model_openacademy_course,,1,0,0,0
    session_read_all,session all,model_openacademy_session,,1,0,0,0

openacademy/security/security.xml

    <openerp>
        <data>
            <record id="group_manager" model="res.groups">
                <field name="name">OpenAcademy / Manager</field>
            </record>
    
                <record id="only_responsible_can_modify" model="ir.rule">
                    <field name="name">Only Responsible can modify Course</field>
                    <field name="model_id" ref="model_openacademy_course"/>
                    <field name="groups" eval="[(4, ref('openacademy.group_manager'))]"/>
                    <field name="perm_read" eval="0"/>
                    <field name="perm_write" eval="1"/>
                    <field name="perm_create" eval="0"/>
                    <field name="perm_unlink" eval="1"/>
                    <field name="domain_force">
                        ['|', ('responsible_id','=',False),
                              ('responsible_id','=',user.id)]
                    </field>
                </record>
        </data>
    </openerp>