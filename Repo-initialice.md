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
