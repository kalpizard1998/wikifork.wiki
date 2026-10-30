# Guía de implementación: Devise + Tailwind + Dashboard + Docs + Markdown

Vamos a combinar los dos tutoriales en un solo proyecto Rails 8, conservando lo útil de cada uno y adaptándolo a una aplicación de documentación.

## Índice

1. [Preparar Devise](#1-preparar-devise)
2. [Crear Dashboard y configurar root](#2-crear-dashboard-y-configurar-root)
3. [Crear el modelo User con Devise](#3-crear-el-modelo-user-con-devise)
4. [Instalar las vistas de Devise con Tailwind](#4-instalar-las-vistas-de-devise-con-tailwind)
5. [Crear el Navbar](#5-crear-el-navbar)
6. [Extender los parámetros permitidos de Devise](#6-extender-los-parámetros-permitidos-de-devise)
7. [Agregar username y user_number a User](#7-agregar-username-y-user_number-a-user)
8. [Modificar el formulario de registro](#8-modificar-el-formulario-de-registro)
9. [Mostrar username en el Navbar](#9-mostrar-username-en-el-navbar)
10. [Configurar user_number en User](#10-configurar-user_number-en-user)
11. [Probar la función desde Rails Console](#11-probar-la-función-desde-rails-console)
12. [Crear el scaffold Doc](#12-crear-el-scaffold-doc)
13. [Modificar la migración del propietario](#13-modificar-la-migración-del-propietario)
14. [Configurar las asociaciones de los modelos](#14-configurar-las-asociaciones-de-los-modelos)
15. [Migrar la base de datos](#15-migrar-la-base-de-datos)
16. [Configurar el controlador Docs](#16-configurar-el-controlador-docs)
17. [Preparar el espacio Markdown en el formulario](#17-preparar-el-espacio-markdown-en-el-formulario)
18. [Instalar CommonMarker](#18-instalar-commonmarker)
19. [Incorporar el renderer Markdown de Rails 8.1](#19-incorporar-el-renderer-markdown-de-rails-81)
20. [Agregar acceso a documentos en el Navbar](#20-agregar-acceso-a-documentos-en-el-navbar)
21. [Probar el proyecto completo](#21-probar-el-proyecto-completo)
22. [Estructura final del proyecto](#22-estructura-final-del-proyecto)
23. [Resumen de comandos de consola](#23-resumen-de-comandos-de-consola)

---

## Orden de construcción

1. **Configuración inicial de Devise**: instalación, rutas, mensajes y página principal.
2. **Dashboard**: controlador, vista y ruta raíz.
3. **User model**: registro, migraciones, `username` y `user_number`.
4. **Tailwind y navbar**: formularios, Home, nombre de usuario y Sign out.
5. **Documentación (Docs)**: scaffold, asociación con propietario y base de datos.
6. **CommonMarker**: campo Markdown, conversión a HTML y respuesta MIME Markdown de Rails 8.1.

## Decisiones importantes para adaptar los tutoriales

- Utilizaremos `root` para la página principal, no una ruta independiente para Dashboard.
- El modelo de autenticación será `User`.
- El modelo de documentación será `Doc`.
- Cada documento tendrá un `owner` relacionado con `User`.
- El contenido Markdown se almacenará en un campo `body` de tipo `text`.
- No crearemos servidores de Discord: aprovecharemos únicamente la asociación de propietario.
- Los documentos pertenecerán al usuario autenticado, no a cualquier usuario que se seleccione desde el formulario.

> Los ejemplos están pensados para ejecutarse desde la carpeta raíz de tu aplicación Rails.

---

## 1. Preparar Devise

Primero instala la gema.

**Consola, desde la raíz del proyecto:**

````bash
bundle add devise
````

Instala Devise:

````bash
rails generate devise:install
````

### Archivos que se crean

| Ruta | Función |
| :--- | :--- |
| `config/initializers/devise.rb` | Configuración general de Devise. |
| `config/locales/devise.en.yml` | Traducciones y mensajes de Devise. |

### Configurar el entorno de desarrollo

Abre `config/environments/development.rb` y, dentro de la configuración, agrega:

````ruby
config.action_mailer.default_url_options = {
  host: "localhost",
  port: 3000
}
````

Esto configura los enlaces que Devise puede necesitar para correos electrónicos, como la recuperación de contraseña.

### Crear mensajes de alerta

Crea el archivo `app/views/layouts/_alerts.html.erb` con este contenido:

````erb
<% if notice %>
  <p class="notice"><%= notice %></p>
<% end %>

<% if alert %>
  <p class="alert"><%= alert %></p>
<% end %>
````

Ahora abre `app/views/layouts/application.html.erb` y, dentro de `<body>`, coloca:

````erb
<%= render "layouts/alerts" %>
<%= yield %>
````

La aplicación mostrará los mensajes de Devise mediante este partial.

---

## 2. Crear Dashboard y configurar root

En lugar de crear una página independiente para Home y otra para Dashboard, utilizaremos Dashboard como página principal.

**Comando:**

````bash
rails g controller Dashboard show
````

### Archivos generados

````text
app/
├── controllers/
│   └── dashboard_controller.rb
└── views/
    └── dashboard/
        └── show.html.erb
````

### Configurar las rutas

Abre `config/routes.rb` y elimina la ruta automática que generó el controlador, si aparece:

````ruby
get "dashboard/show"
````

Y configura:

````ruby
Rails.application.routes.draw do
  devise_for :users

  root "dashboard#show"

  resources :docs
end
````

La ruta principal será:

| Dirección | Resultado |
| :--- | :--- |
| `http://localhost:3000/` | Dashboard |
| `http://localhost:3000/users/sign_in` | Iniciar sesión |
| `http://localhost:3000/users/sign_up` | Registrarse |
| `http://localhost:3000/users/edit` | Editar cuenta |

### Vista del Dashboard

Abre `app/views/dashboard/show.html.erb`. Puedes colocar inicialmente:

````erb
<div class="p-8">
  <h1 class="text-3xl font-bold">
    Dashboard
  </h1>

  <p>Bienvenido a tu espacio de documentación.</p>
</div>
````

### Proteger el Dashboard

Abre `app/controllers/dashboard_controller.rb` y agrega:

````ruby
before_action :authenticate_user!
````

Así solamente los usuarios autenticados podrán acceder al Dashboard.

> **Importante:** no pongas este `before_action` globalmente en `ApplicationController`, porque también bloquearías las páginas de registro e inicio de sesión.

---

## 3. Crear el modelo User con Devise

Ahora generamos el modelo de usuario.

````bash
rails g devise User
````

Este comando crea:

````text
app/models/user.rb
db/migrate/XXXXXXXXXXXXXX_devise_create_users.rb
config/initializers/devise.rb
````

También agrega las rutas de autenticación mediante `devise_for :users`, aunque nosotros ya las hemos incluido en `routes.rb`.

### Migrar la base de datos

````bash
rails db:migrate
````

Ahora inicia el servidor:

````bash
bin/dev
````

Si estás utilizando Tailwind, `bin/dev` ejecutará tanto Rails como el proceso de compilación CSS.

### Primera prueba

Abre `http://localhost:3000/users/sign_up`. Aquí podrás crear tu primer usuario.

También puedes visitar `http://localhost:3000/users/sign_in` para iniciar sesión.

---

## 4. Instalar las vistas de Devise con Tailwind

Para personalizar los formularios de registro, inicio de sesión y edición de cuenta, necesitamos generar las vistas.

````bash
rails generate devise:views
````

Esto crea una carpeta:

````text
app/views/devise/
├── confirmations/
├── mailer/
├── passwords/
├── registrations/
│   ├── edit.html.erb
│   └── new.html.erb
├── sessions/
│   └── new.html.erb
├── shared/
└── unlocks/
````

Estas son las vistas que podremos modificar.

### Instalar el plugin Forms de Tailwind CSS v4

Desde la raíz del proyecto:

````bash
npm install -D @tailwindcss/forms
````

Abre `app/assets/tailwind/application.css` y deja la configuración así:

````css
@import "tailwindcss";

@plugin "@tailwindcss/forms";
````

El plugin proporciona estilos base para inputs, selects, textareas y otros elementos de formularios.

Referencia: [@tailwindcss/forms en npm](https://www.npmjs.com/package/@tailwindcss/forms).

---

## 5. Crear el Navbar

Vamos a crear un partial para reutilizar la barra de navegación en todas las páginas.

Crea `app/views/layouts/_navbar.html.erb` con este contenido:

````erb
<nav class="w-full h-16 bg-gray-900 flex justify-center">
  <div class="w-full max-w-5xl flex items-center justify-between px-4">

    <%= link_to "Home", root_path,
        class: "text-white font-semibold" %>

    <% if current_user %>
      <div class="flex items-center gap-4">

        <span class="text-white">
          <%= current_user.username %>
        </span>

        <%= link_to "Sign out",
            destroy_user_session_path,
            data: { turbo_method: :delete },
            class: "bg-gray-700 text-white px-4 py-2 rounded-lg hover:bg-gray-600" %>

      </div>
    <% end %>

  </div>
</nav>
````

### ¿Por qué usamos `turbo_method: :delete`?

Devise espera una petición HTTP `DELETE` para cerrar la sesión.

Un enlace normal `link_to` genera una petición `GET`. Por eso necesitamos:

````erb
data: { turbo_method: :delete }
````

Turbo intercepta el enlace y realiza la petición `DELETE` que Devise necesita.

### ¿Dónde renderizamos el Navbar?

Abre `app/views/layouts/application.html.erb` y, dentro de `<body>`, coloca:

````erb
<%= render "layouts/navbar" %>

<%= render "layouts/alerts" %>

<%= yield %>
````

Ahora tendremos el Navbar en todas las páginas que utilicen el layout principal.

---

## 6. Extender los parámetros permitidos de Devise

Queremos que los usuarios puedan registrarse con un `username`, además del correo y la contraseña.

Primero debemos permitir ese parámetro en Devise.

Abre `app/controllers/application_controller.rb` y coloca:

````ruby
class ApplicationController < ActionController::Base

  before_action :configure_permitted_parameters,
                if: :devise_controller?

  protected

  def configure_permitted_parameters

    devise_parameter_sanitizer.permit(
      :sign_up,
      keys: [:username]
    )

    devise_parameter_sanitizer.permit(
      :account_update,
      keys: [:username]
    )

  end

end
````

### ¿Qué hace cada parámetro?

- `:sign_up`: permite guardar `username` durante el registro.
- `:account_update`: permite modificar `username` cuando el usuario edita su cuenta.
- `devise_controller?`: ejecuta esta configuración únicamente en controladores de Devise.
- `protected`: permite que los controladores que heredan de `ApplicationController` accedan al método.

Esta es la API de parámetros permitidos de Devise. Referencia: [Devise en GitHub](https://github.com/heartcombo/devise).

---

## 7. Agregar username y user_number a User

Ahora necesitamos dos columnas adicionales:

- `username`: nombre público del usuario.
- `user_number`: número identificador asociado al `username`.

Detén el servidor con `Ctrl + C`.

### Crear la migración

````bash
rails g migration AddUsernameToUsers username:string user_number:integer
````

Se creará un archivo dentro de `db/migrate/`. Ejemplo:

````text
db/migrate/XXXXXXXXXXXXXX_add_username_to_users.rb
````

El contenido generado será similar a:

````ruby
class AddUsernameToUsers < ActiveRecord::Migration[8.1]
  def change
    add_column :users, :username, :string
    add_column :users, :user_number, :integer
  end
end
````

No necesitas modificarlo para esta primera implementación.

### Migrar la base de datos

````bash
rails db:migrate
````

### Reiniciar el servidor

````bash
bin/dev
````

---

## 8. Modificar el formulario de registro

Abre `app/views/devise/registrations/new.html.erb`.

Busca el campo de email:

````erb
<div class="field">
  <%= f.label :email %>
  <%= f.email_field :email, autofocus: true, autocomplete: "email" %>
</div>
````

Justo debajo agrega:

````erb
<div class="field">
  <%= f.label :username %>

  <%= f.text_field :username,
      autocomplete: "username" %>
</div>
````

Ahora el formulario tendrá:

1. Email.
2. Username.
3. Password.
4. Password confirmation.

### Modificar el formulario de edición

Abre `app/views/devise/registrations/edit.html.erb`.

Busca el campo de email y agrega debajo:

````erb
<div class="field">
  <%= f.label :username %>

  <%= f.text_field :username,
      autocomplete: "username" %>
</div>
````

Ahora el usuario también podrá modificar su nombre público.

---

## 9. Mostrar username en el Navbar

Regresa a `app/views/layouts/_navbar.html.erb`.

El condicional que utilizamos:

````erb
<% if current_user %>
````

comprueba si existe un usuario autenticado.

Para mostrar el nombre:

````erb
<%= current_user.username %>
````

Para mostrar también el número identificador:

````erb
<%= current_user.username %>#<%= current_user.user_number %>
````

Este código debe estar dentro del condicional para evitar intentar mostrar información de un usuario que no ha iniciado sesión.

---

## 10. Configurar user_number en User

Ahora vamos a automatizar la asignación de números.

Abre `app/models/user.rb` (el modelo `User` de Active Record).

Agrega dentro de la clase:

````ruby
before_validation :set_user_number, if: -> { user_number.blank? }
````

Y agrega el método privado:

````ruby
private

def set_user_number
  other_users = User.where(
    "LOWER(username) = LOWER(?)",
    username
  )

  self.user_number = other_users.maximum(:user_number).to_i + 1
end
````

### ¿Qué hace este código?

1. Busca usuarios que tengan el mismo `username`.
2. Compara los nombres sin importar mayúsculas o minúsculas.
3. Busca el número más alto que tengan asignado.
4. Le suma uno.
5. Guarda ese número en `user_number`.

Ejemplo:

| Username | User number |
| :--- | :--- |
| Indigo | 1 |
| indigo | 2 |
| INDIGO | 3 |
| Kevin | 1 |
| kevin | 2 |

> **Nota:** esta es una implementación inicial. Si posteriormente necesitas garantizar unicidad incluso ante registros simultáneos, habrá que añadir restricciones e implementar una asignación transaccional.

---

## 11. Probar la función desde Rails Console

Inicia la consola:

````bash
rails console
````

Puedes consultar el último usuario:

````ruby
User.last
````

Consultar su `username`:

````ruby
User.last.username
````

Consultar su número:

````ruby
User.last.user_number
````

Probar la búsqueda ignorando mayúsculas:

````ruby
User.where("LOWER(username) = LOWER(?)", "INDIGO")
````

Recargar el código sin salir de la consola:

````ruby
reload!
````

Volver a consultar:

````ruby
User.last
````

Salir:

````ruby
exit
````

> **Importante:** si ya tenías usuarios creados antes de agregar `user_number`, puedes asignarles el número ejecutando:
>
> ```ruby
> User.where(user_number: nil).find_each do |user|
>   user.save!
> end
> ```
>
> Esto ejecutará el callback de asignación.

---

# Segunda parte: sistema de documentación

Aquí dejamos de seguir el tutorial de Discord y comenzamos nuestra propia implementación.

La estructura será:

| Elemento | Función |
| :--- | :--- |
| `User` | Usuario autenticado y propietario. Tiene `has_many :docs`. |
| `Doc` | Documento con nombre, contenido Markdown y `owner_id`. |
| `CommonMarker` | Convierte Markdown en HTML para mostrarlo en el navegador. |

---

## 12. Crear el scaffold Doc

En el tutorial de Discord se utilizaba:

````bash
rails g scaffold Server name owner:references
````

Nosotros lo adaptaremos a documentos.

**Comando correcto:**

````bash
rails g scaffold Doc name:string body:text owner:references
````

Observa los atributos:

| Atributo | Tipo | Función |
| :--- | :--- | :--- |
| `name` | `string` | Nombre del documento. |
| `body` | `text` | Contenido Markdown. |
| `owner` | `references` | Referencia al usuario propietario. |

> **Importante:** no utilices `owner_belongs_to`. La sintaxis correcta del generador es `owner:references`.

### Archivos y carpetas generados

````text
app/
├── controllers/
│   └── docs_controller.rb
│
├── models/
│   └── doc.rb
│
└── views/
    └── docs/
        ├── _form.html.erb
        ├── _doc.html.erb
        ├── edit.html.erb
        ├── index.html.erb
        ├── new.html.erb
        └── show.html.erb

db/
└── migrate/
    └── XXXXXXXXXXXXXX_create_docs.rb
````

También se agregará la ruta `resources :docs` en `config/routes.rb`. Si ya existe esa ruta, conserva solamente una declaración.

---

## 13. Modificar la migración del propietario

Abre la migración recién generada: `db/migrate/XXXXXXXXXXXXXX_create_docs.rb`.

Busca:

````ruby
t.references :owner, null: false, foreign_key: true
````

Reemplázalo por:

````ruby
t.references :owner,
  null: false,
  foreign_key: { to_table: :users }
````

### ¿Por qué?

Porque Rails interpreta inicialmente `owner` como una tabla llamada `owners`.

Nosotros queremos que `owner_id` haga referencia a la tabla `users`. La configuración `to_table: :users` establece esa relación correctamente.

La migración completa tendrá una estructura similar a esta:

````ruby
class CreateDocs < ActiveRecord::Migration[8.1]
  def change
    create_table :docs do |t|
      t.string :name
      t.text :body

      t.references :owner,
        null: false,
        foreign_key: { to_table: :users }

      t.timestamps
    end
  end
end
````

---

## 14. Configurar las asociaciones de los modelos

Ahora debemos modificar los dos modelos.

### Archivo `app/models/doc.rb`

Reemplaza la asociación generada:

````ruby
belongs_to :owner
````

Por:

````ruby
belongs_to :owner,
  class_name: "User",
  inverse_of: :docs
````

El modelo completo:

````ruby
class Doc < ApplicationRecord
  belongs_to :owner,
    class_name: "User",
    inverse_of: :docs
end
````

### Archivo `app/models/user.rb`

Dentro de la clase agrega:

````ruby
has_many :docs,
  foreign_key: :owner_id,
  inverse_of: :owner,
  dependent: :destroy
````

Ahora un usuario puede tener muchos documentos y cada documento pertenece a un usuario.

La opción `dependent: :destroy` elimina sus documentos cuando se elimina al propietario.

---

## 15. Migrar la base de datos

Una vez corregida la migración:

````bash
rails db:migrate
````

Puedes verificar las rutas:

````bash
rails routes -g docs
````

Y comprobar que se creó la tabla:

````bash
rails db
````

Dentro de PostgreSQL:

````text
\d docs
````

Deberías encontrar las columnas:

- `id`
- `name`
- `body`
- `owner_id`
- `created_at`
- `updated_at`

Sal de PostgreSQL:

````text
\q
````

---

## 16. Configurar el controlador Docs

Hay un cambio importante respecto al scaffold original.

No queremos que cualquier usuario pueda crear documentos asignándolos a otro propietario. Por eso utilizaremos `current_user.docs`.

Abre `app/controllers/docs_controller.rb`. Puedes sustituir su contenido por:

````ruby
class DocsController < ApplicationController
  before_action :authenticate_user!
  before_action :set_doc, only: %i[show edit update destroy]

  def index
    @docs = current_user.docs
  end

  def show
    respond_to do |format|
      format.html
      format.md { render markdown: @doc }
    end
  end

  def new
    @doc = current_user.docs.build
  end

  def edit
  end

  def create
    @doc = current_user.docs.build(doc_params)

    respond_to do |format|
      if @doc.save
        format.html do
          redirect_to @doc, notice: "Documento creado correctamente."
        end
      else
        format.html do
          render :new, status: :unprocessable_entity
        end
      end
    end
  end

  def update
    respond_to do |format|
      if @doc.update(doc_params)
        format.html do
          redirect_to @doc, notice: "Documento actualizado correctamente."
        end
      else
        format.html do
          render :edit, status: :unprocessable_entity
        end
      end
    end
  end

  def destroy
    @doc.destroy!

    redirect_to docs_path,
      notice: "Documento eliminado correctamente.",
      status: :see_other
  end

  private

  def set_doc
    @doc = current_user.docs.find(params[:id])
  end

  def doc_params
    params.require(:doc).permit(:name, :body)
  end
end
````

### Tres detalles importantes

1. `authenticate_user!` protege todas las acciones.
2. `current_user.docs.build` asigna automáticamente al usuario autenticado como propietario.
3. `current_user.docs.find` impide acceder a documentos pertenecientes a otros usuarios mediante su ID.

No permitimos `owner_id` en `doc_params`, porque no necesitamos que el formulario decida quién es el propietario.

---

## 17. Preparar el espacio Markdown en el formulario

El scaffold ya habrá generado un formulario reutilizable.

Abre `app/views/docs/_form.html.erb`. Busca el campo `name` y agrega el campo `body`.

Fragmento:

````erb
<div>
  <%= form.label :body, "Contenido Markdown" %>

  <%= form.text_area :body,
      rows: 20,
      placeholder: "# Mi documentación\n\nEscribe aquí tu contenido Markdown...",
      class: "w-full rounded-lg border-gray-300 p-4 font-mono" %>
</div>
````

El campo `body` es de tipo `text`, por lo que Rails permite almacenar contenido extenso.

La idea es que el usuario pueda escribir directamente contenido como este:

````markdown
# Mi documentación

Este es mi primer documento.

## Instalación

Para instalar Rails:

```bash
gem install rails
```

**Importante:** recuerda ejecutar las migraciones.

- Paso uno
- Paso dos
- Paso tres
````

No necesitas crear un editor Markdown especial todavía. Un `textarea` es suficiente para esta primera versión.

### Mostrar el contenido convertido a HTML

Ahora abre `app/views/docs/show.html.erb` y busca dónde se muestra el contenido:

````erb
<%= @doc.body %>
````

Reemplázalo por:

````erb
<div class="prose max-w-none">
  <%= sanitize(Commonmarker.to_html(@doc.body.to_s)) %>
</div>
````

Así el contenido Markdown se transforma en HTML antes de mostrarse.

La función `sanitize` aplica el filtrado de HTML permitido por Rails. Es preferible a marcar directamente el resultado como `html_safe`.

---

## 18. Instalar CommonMarker

Ahora instalaremos la gema que se encargará de convertir Markdown en HTML.

Abre `Gemfile` y agrega:

````ruby
gem "commonmarker"
````

Ejecuta:

````bash
bundle install
````

También puedes instalarla directamente con:

````bash
gem install commonmarker
````

Pero en una aplicación Rails es preferible declararla en el `Gemfile` y utilizar Bundler.

### ¿Qué ofrece CommonMarker?

CommonMarker es una implementación de CommonMark mediante el proyecto Rust Comrak.

Incluye funcionalidades de GitHub Flavored Markdown:

- Tablas.
- Tachado.
- Enlaces automáticos.
- Listas de tareas.
- Resaltado de sintaxis.

Por defecto, algunas de estas extensiones están habilitadas.

Documentación: [CommonMarker en GitHub](https://github.com/gjtorikian/commonmarker).

### Ejemplo de conversión

Ruby:

````ruby
markdown = "# Hola mundo"

Commonmarker.to_html(markdown)
````

Resultado HTML:

````html
<h1>Hola mundo</h1>
````

La diferencia es que ahora nuestro documento puede almacenarse como Markdown y presentarse como HTML.

---

## 19. Incorporar el renderer Markdown de Rails 8.1

Esta es la parte más importante del segundo tutorial.

Hay que comprender que tenemos dos funcionalidades diferentes:

| Herramienta | Función |
| :--- | :--- |
| CommonMarker | Convierte Markdown en HTML para visualizarlo en el navegador. |
| Rails 8.1 Markdown Renderer | Permite responder solicitudes HTTP utilizando el formato `text/markdown`. |

No son lo mismo y utilizaremos ambas.

### A. Agregar `to_markdown` al modelo Doc

Abre `app/models/doc.rb` y agrega el método:

````ruby
def to_markdown
  body
end
````

El modelo completo queda:

````ruby
class Doc < ApplicationRecord
  belongs_to :owner,
    class_name: "User",
    inverse_of: :docs

  def to_markdown
    body
  end
end
````

Este método le indica a Rails qué contenido debe devolver cuando se solicita el documento en formato Markdown.

### B. Configurar el controlador

Ya incorporamos esta parte en `DocsController#show`:

````ruby
def show
  respond_to do |format|
    format.html
    format.md { render markdown: @doc }
  end
end
````

¿Qué sucede?

- `format.html`: muestra la vista normal del documento.
- `format.md`: utiliza el renderer Markdown de Rails.
- `render markdown: @doc`: Rails llama al método `to_markdown` del modelo.

Esta funcionalidad está documentada en las novedades de Rails 8.1. Referencia: [Ruby on Rails Guides: Rails 8.1 Release Notes](https://guides.rubyonrails.org/8_1_release_notes.html).

### C. Probar la respuesta Markdown

Primero inicia el servidor:

````bash
bin/dev
````

Visita `http://localhost:3000/docs` y crea un documento.

Después abre el documento y agrega `.md` a su dirección. Por ejemplo:

````text
http://localhost:3000/docs/1.md
````

Ahora recibirás el contenido Markdown original, no el HTML convertido.

El encabezado de respuesta tendrá:

````text
Content-Type: text/markdown; charset=utf-8
````

Esto resulta especialmente útil cuando quieras proporcionar documentación a herramientas de inteligencia artificial que consumen Markdown como contexto.

---

## 20. Agregar acceso a documentos en el Navbar

Como ahora tenemos un sistema de documentación, agregaremos un enlace para acceder a los documentos del usuario.

Abre `app/views/layouts/_navbar.html.erb` y, dentro del condicional `if current_user`, agrega:

````erb
<%= link_to "Mis documentos", docs_path,
    class: "text-white hover:text-gray-300" %>
````

La estructura de navegación será:

| Elemento | Destino |
| :--- | :--- |
| Home | `root_path` |
| Mis documentos | `docs_path` |
| Username | `current_user.username` |
| Sign out | `destroy_user_session_path` |

---

## 21. Probar el proyecto completo

Inicia el servidor:

````bash
bin/dev
````

Realiza estas pruebas en el navegador:

- [ ] Visitar `/users/sign_up` y crear un usuario.
- [ ] Comprobar que se genera su `username` y `user_number`.
- [ ] Comprobar que aparece el `username` en el Navbar.
- [ ] Cerrar sesión mediante **Sign out**.
- [ ] Iniciar sesión nuevamente.
- [ ] Acceder al Dashboard mediante `root`.
- [ ] Entrar a **Mis documentos**.
- [ ] Crear un documento con nombre y contenido Markdown.
- [ ] Comprobar que el contenido se muestra convertido a HTML.
- [ ] Visitar `/docs/1.md` y comprobar la respuesta Markdown.
- [ ] Intentar acceder a un documento de otro usuario.

---

## 22. Estructura final del proyecto

Esta es la organización que tendremos después de implementar los dos tutoriales:

````text
app/
├── controllers/
│   ├── application_controller.rb
│   ├── dashboard_controller.rb
│   └── docs_controller.rb
│
├── models/
│   ├── user.rb
│   └── doc.rb
│
├── views/
│   ├── dashboard/
│   │   └── show.html.erb
│   │
│   ├── docs/
│   │   ├── _form.html.erb
│   │   ├── _doc.html.erb
│   │   ├── edit.html.erb
│   │   ├── index.html.erb
│   │   ├── new.html.erb
│   │   └── show.html.erb
│   │
│   ├── devise/
│   │   ├── registrations/
│   │   │   ├── edit.html.erb
│   │   │   └── new.html.erb
│   │   └── sessions/
│   │       └── new.html.erb
│   │
│   └── layouts/
│       ├── _alerts.html.erb
│       ├── _navbar.html.erb
│       └── application.html.erb
│
└── assets/
    └── tailwind/
        └── application.css

config/
├── initializers/
│   └── devise.rb
└── routes.rb

db/
└── migrate/
    ├── ..._devise_create_users.rb
    ├── ..._add_username_to_users.rb
    └── ..._create_docs.rb
````

---

## 23. Resumen de comandos de consola

Para tenerlos todos juntos:

````bash
# Devise
bundle add devise
rails generate devise:install

# Dashboard
rails g controller Dashboard show

# Modelo de usuario
rails g devise User

# Migrar usuarios
rails db:migrate

# Vistas de Devise
rails generate devise:views

# Plugin Tailwind Forms
npm install -D @tailwindcss/forms

# Migración username y user_number
rails g migration AddUsernameToUsers username:string user_number:integer

# Migrar
rails db:migrate

# Scaffold de documentación
rails g scaffold Doc name:string body:text owner:references

# Migrar documentos
rails db:migrate

# CommonMarker
bundle add commonmarker

# Iniciar aplicación
bin/dev
````

---

## Fin de esta etapa

Todavía no hemos implementado un editor Markdown avanzado, categorías, carpetas, búsqueda, permisos compartidos ni historial de versiones. Tampoco necesitamos crear servidores de Discord.

Esta primera etapa deja lista la autenticación, los propietarios, el Dashboard y la creación de documentos con Markdown.

> **Siguiente paso:** avanzaremos tutorial por tutorial. Cuando se comparta la siguiente transcripción o código, se continuará esta misma guía respetando las rutas, los archivos existentes y las decisiones ya tomadas, sin duplicar implementaciones.