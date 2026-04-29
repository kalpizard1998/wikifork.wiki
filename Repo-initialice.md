# Guía completa — Rails new hasta primer push en GitHub

Desde cero hasta tener el proyecto en GitHub en la rama `development`.

---

## Paso 1 — Crear el proyecto Rails

```bash
rails new wikifork --database=postgresql --css=tailwind
```

Entra al directorio:

```bash
cd wikifork
```






> Rails inicializa git automáticamente al crear el proyecto.

---

## Paso 2 — Crear el repositorio en GitHub

1. Ve a [[github.com/new](https://github.com/new)](https://github.com/new)
2. En **Repository name** escribe: `wikifork`
3. Elige **Public** o **Private**
4. **No marques ninguna de estas opciones:**
   - ❌ Add a README file
   - ❌ Add .gitignore
   - ❌ Choose a license

5. Click en **Create repository**

> El repo debe quedar vacío para evitar conflictos con el primer push.

---

## Paso 3 — Configurar identidad de Git

La primera vez que uses Git en tu máquina, debes decirle quién eres:

```bash
git config --global user.email "tu@email.com"
git config --global user.name "tu-usuario"
```

---

## Paso 4 — Crear un Personal Access Token en GitHub

GitHub no acepta contraseñas normales. Necesitas un token.

1. Ve a [[github.com/settings/tokens](https://github.com/settings/tokens)](https://github.com/settings/tokens)
2. Click en **Generate new token → Generate new token (classic)**
3. Dale un nombre descriptivo, ejemplo: `wikifork`
4. En **Expiration** elige la duración que prefieras
5. Marca estos dos permisos:
   - ✅ **repo** — control total de repositorios
   - ✅ **workflow** — necesario porque Rails genera `.github/workflows/ci.yml`
6. Click en **Generate token**
7. **Copia el token inmediatamente** — solo se muestra una vez

---

## Paso 5 — Hacer el primer commit

```bash
git add .
git commit -m "Initial commit"
```

---

## Paso 6 — Crear la rama `development`

```bash
git checkout -b development
```

---

## Paso 7 — Conectar con GitHub

```bash
git remote add origin https://github.com/tu-usuario/wikifork.git
```

Verifica que quedó bien:

```bash
git remote -v
```

---

## Paso 8 — Primer push a `development`

```bash
git push -u origin development
```

Cuando te pida credenciales:

- **Username:** tu usuario de GitHub
- **Password:** pega el token (no tu contraseña de GitHub)

---

## Resumen de todos los comandos

```bash
# 1. Crear proyecto
rails new wikifork --database=postgresql --css=tailwind
cd wikifork

# 2. Configurar identidad git (solo la primera vez)
git config --global user.email "tu@email.com"
git config --global user.name "tu-usuario"

# 3. Primer commit
git add .
git commit -m "Initial commit"

# 4. Crear rama development
git checkout -b development

# 5. Conectar con GitHub
git remote add origin https://github.com/tu-usuario/wikifork.git

# 6. Push
git push -u origin development
# Username: tu-usuario
# Password: tu-token-de-github
```

---

## Paso siguiente — Levantar el proyecto

Una vez subido a GitHub, verifica que el proyecto corre:

```bash
rails db:create
bin/dev
```

Abre [http://localhost:3000/](http://localhost:3000) — deberías ver la pantalla de bienvenida de Rails.

> Usa `bin/dev` en lugar de `rails server` porque tu proyecto usa Tailwind,
> y `bin/dev` levanta Rails y el watcher de CSS al mismo tiempo.

```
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
```
## Como crear controlador de pagina 
```
rails g controller pages home about 
```
## Como crear controlador stimulus para paginas 
```
bin/rails generate stimulus sidebar

```
## Good stuff

```
https://tailwindflex.com/@ayyam/reader-ai-your-ai-powered-knowledge-thinking-system
```
```
<%= link_to "home", root_path %>
<%= link_to "about", about_path %>

```
## NEW Rails 8 Authentication Generator
```
bin/rails generate authentication
```
Crea muchas cosas entre ellas los modelos usuarios
```
bin/rails generate authentication
```
Correr migraciones 
correr el server 
```
bin/dev
```
```

class PagesController < ApplicationController
  allow_unauthenticated_access(only: :home)
  def home

  end

  def about
  end
end
```

Crear un usuario desde la consola 
```
rails c
```

```
User.create email_address: "test@gmail.com", password: "123"
```
```
bin/dev
```
```
<% if authenticated %>
<%= Current.session %>
<%= Current.user.email_address %>
<% end %>
```

## Si se quiere saber si esta logueado 
```
before_action :resume_session, only: :home
```
```
<li>
<% if Current.session %>
  <p>Estás logueado ✅</p>
<% else %>
  <p>No has iniciado sesión ❌</p>
<% end %>
</li>
```
## Flash messages 
Agregar alert en authentication 
```
    def request_authentication
      session[:return_to_after_authenticating] = request.url
      redirect_to new_session_path, alert: "Sign in to continue"
    end
```

Agregar notice en sessions_controller 
```
    def request_authentication
      session[:return_to_after_authenticating] = request.url
      redirect_to new_session_path, alert: "Sign in to continue"
    end
```
```
  def create
    if user = User.authenticate_by(params.permit(:email_address, :password))
      start_new_session_for user
      redirect_to after_authentication_url, notice: "Signed in."
    else
      redirect_to new_session_path, alert: "Try another email address or password."
    end
  end
```
En la vista de application
```
  <body>
    <main class="">
      <%= render "shared/navbar" %>
      <%= notice %>
       <%= alert %>
      <%= yield %>
    </main>
  </body>
```
## adding Rails authentication Register

Creando el registration controller 
Crea un controlador llamado registrations_controller.rb
Y hacer los cambios pertinentes como User.new en el metodo def
Y agregar otro before action, agregarlo tambien en session controller
```
before_action :resume_session, only: [ new ]
```
```
class RegistrationsController < ApplicationController
  allow_unauthenticated_access only: %i[ new create ]
 before_action :resume_session, only: [ new ]
  rate_limit to: 10, within: 3.minutes, only: :create, with: -> { redirect_to new_session_path, alert: "Try again later." }

  def new
    redirect_to_ root_path if authenticated?
  end

  def create
    user = User.new(params.permit(:email_address, :password))
    if user.save 
      start_new_session_for user
      redirect_to after_authentication_url, notice: "Signed in."
    else
      redirect_to new_session_path, alert: "Try another email address or password."
    end
  end

def destroy
  terminate_session
  redirect_to new_session_path, status: :see_other
end
end

```
  resource :session, only: [:new, :create, :destroy ]
  resource :registration, only: [:new, :create ]
```

Crear la vista para probar su funcionamiento 
/home/kevin/Desktop/wikifork/app/views/registrations/new.html.erb

```
<div class="mx-auto md:w-2/3 w-full">
  <% if alert = flash[:alert] %>
    <p class="py-2 px-3 bg-red-50 mb-5 text-red-500 font-medium rounded-lg inline-block" id="alert"><%= alert %></p>
  <% end %>

  <% if notice = flash[:notice] %>
    <p class="py-2 px-3 bg-green-50 mb-5 text-green-500 font-medium rounded-lg inline-block" id="notice"><%= notice %></p>
  <% end %>

  <h1 class="font-bold text-4xl">Sign in</h1>

  <%= form_with url: registration_url, class: "contents" do |form| %>
    <div class="my-5">
      <%= form.email_field :email_address, required: true, autofocus: true, autocomplete: "username", placeholder: "Enter your email address", value: params[:email_address], class: "block shadow-sm rounded-md border border-gray-400 focus:outline-blue-600 px-3 py-2 mt-2 w-full" %>
    </div>

    <div class="my-5">
      <%= form.password_field :password, required: true, autocomplete: "current-password", placeholder: "Enter your password", maxlength: 72, class: "block shadow-sm rounded-md border border-gray-400 focus:outline-blue-600 px-3 py-2 mt-2 w-full" %>
    </div>

    <div class="col-span-6 sm:flex sm:items-center sm:gap-4">
      <div class="inline">
        <%= form.submit "Sign up", class: "w-full sm:w-auto text-center rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white inline-block font-medium cursor-pointer" %>
      </div>

      <div class="mt-4 text-sm text-gray-500 sm:mt-0">
        <%= link_to "Forgot password?", new_password_path, class: "text-gray-700 underline hover:no-underline" %>
      </div>
    </div>
  <% end %>
</div>


```
Agregar links de sign in y sign up en el navbar 

```
  <li><%= link_to "Sign in", new_session_path, class: "hover:text-black transition" %></li>
    <li><%= link_to "about", new_registration_path, class: "hover:text-black transition" %></li>

```

Agregar la logica que mostrara u ocultara sign in y sign up dependiendo del estod de autenticacion 

```
    <li>
      <% if authenticated? %>
        <%= Current.user.email_address %>
        
    <%= button_to "Sign out",
      session_path,
      method: :delete,
      class: "text-white bg-red-600 border border-transparent hover:bg-red-700 focus:ring-4 focus:ring-red-300 shadow-sm font-medium leading-5 rounded px-4 py-2.5 focus:outline-none"
    %>
      <% else %>
          <li><%= link_to "Sign in", new_session_path, class: "hover:text-black transition" %></li>
    <li><%= link_to "sign up", new_registration_path, class: "hover:text-black transition" %></li>

      <% end %>
    </li>

```

## Validaciones de seguridad 

en el modelo usuario 
```
validates :email_address, uniqueness: true, presence: true

```
Manejar los las alertas y mensajes 

Moverlas al layout
```
  <% if alert = flash[:alert] %>
    <p class="py-2 px-3 bg-red-50 mb-5 text-red-500 font-medium rounded-lg inline-block" id="alert"><%= alert %></p>
  <% end %>

  <% if notice = flash[:notice] %>
    <p class="py-2 px-3 bg-green-50 mb-5 text-green-500 font-medium rounded-lg inline-block" id="notice"><%= notice %></p>
  <% end %>






```








































