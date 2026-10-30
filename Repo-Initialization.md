# Guía: configuración de Git, GitHub y SSH en Windows

**Objetivo:** configurar un entorno de desarrollo local, conectar Git con GitHub mediante SSH usando **una sola cuenta** y publicar un repositorio remoto.

## Datos de ejemplo (placeholders)

Esta guía usa valores ficticios para no exponer datos personales. Reemplázalos por los tuyos:

| Placeholder | Qué poner |
| :--- | :--- |
| `TU_USUARIO_GITHUB` | Tu nombre de usuario de GitHub. |
| `Tu Nombre` | El nombre que aparecerá en tus commits. |
| `tu-correo@example.com` | El correo asociado a tus commits y a tu clave SSH. |
| `TU_USUARIO_WINDOWS` | Tu nombre de usuario de Windows (carpeta `C:\Users\...`). |

> **Seguridad:** nunca publiques tu clave privada (archivo sin `.pub`), contraseñas, tokens ni capturas de pantalla donde aparezcan. Si quieres ocultar tu correo real, puedes usar la dirección `noreply` que GitHub te asigna en *Settings > Emails*.

---

## Descargas necesarias

| Herramienta | Para qué sirve | Enlace de descarga |
| :--- | :--- | :--- |
| Git para Windows | Control de versiones. Incluye `ssh` y `ssh-keygen`. | <https://git-scm.com/downloads/win> |
| Visual Studio Code | Editor de código y terminal integrada. | <https://code.visualstudio.com/download> |
| Cuenta de GitHub | Alojamiento remoto de repositorios. | <https://github.com/signup> |
| PowerShell 7 (opcional) | Terminal moderna. Windows ya incluye una versión. | <https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows> |

---

## Índice

1. [Verificar e instalar Git](#1-verificar-e-instalar-git)
2. [Instalar Visual Studio Code](#2-instalar-visual-studio-code)
3. [Crear el repositorio en GitHub](#3-crear-el-repositorio-en-github)
4. [Configurar la identidad de Git](#4-configurar-la-identidad-de-git)
5. [Comprobar si existen claves SSH](#5-comprobar-si-existen-claves-ssh)
6. [Generar una clave SSH](#6-generar-una-clave-ssh)
7. [Agregar la clave pública a GitHub](#7-agregar-la-clave-pública-a-github)
8. [Verificar la autenticación SSH](#8-verificar-la-autenticación-ssh)
9. [Crear el proyecto local](#9-crear-el-proyecto-local)
10. [Inicializar Git en el proyecto](#10-inicializar-git-en-el-proyecto)
11. [Preparar los archivos para el primer commit](#11-preparar-los-archivos-para-el-primer-commit)
12. [Conectar el repositorio local con GitHub](#12-conectar-el-repositorio-local-con-github)
13. [Publicar el proyecto en GitHub](#13-publicar-el-proyecto-en-github)
14. [Flujo de trabajo habitual](#14-flujo-de-trabajo-habitual)
15. [Diferencias entre los conceptos](#15-diferencias-entre-los-conceptos)
16. [Documentación oficial para consultar](#16-documentación-oficial-para-consultar)
17. [Lista de verificación](#17-lista-de-verificación)

---

## 1. Verificar e instalar Git

Abre PowerShell y comprueba si Git ya está instalado:

```powershell
git --version
```

### Caso A: Git está instalado

Aparecerá algo parecido a:

```text
git version 2.x.x.windows.x
```

Continúa con el siguiente paso.

### Caso B: Git no está instalado

Aparecerá un error indicando que `git` no se reconoce como comando.

1. Descarga el instalador desde <https://git-scm.com/downloads/win> (elige **Git for Windows/x64 Setup**).
2. Ejecuta el instalador. Puedes dejar las opciones por defecto, pero verifica esta:

```text
Git from the command line and also from 3rd-party software
```

Esta opción permite usar Git desde PowerShell, CMD y VS Code.

3. Cierra y vuelve a abrir PowerShell. Comprueba nuevamente:

```powershell
git --version
```

---

## 2. Instalar Visual Studio Code

1. Descarga VS Code desde <https://code.visualstudio.com/download>.
2. Ejecuta el instalador. Se recomienda marcar:
   - **Add "Open with Code" action to Windows Explorer file context menu**
   - **Add to PATH** (necesario para usar el comando `code .` en la terminal)
3. Abre VS Code para confirmar que funciona.

---

## 3. Crear el repositorio en GitHub

1. Crea tu cuenta (si aún no la tienes) en <https://github.com/signup>.
2. Inicia sesión en <https://github.com>.
3. Haz clic en **New repository** (o entra a <https://github.com/new>).
4. Configura los campos:

| Campo | Configuración |
| :--- | :--- |
| Repository name | `sql` |
| Description | `SQL Learning Project` |
| Visibility | Public o Private |
| Add README | No |
| Add .gitignore | No |
| Choose a license | No |

> **Importante:** crea el repositorio **vacío** (sin README, `.gitignore` ni licencia) para evitar conflictos de historial con tu proyecto local.

5. Haz clic en **Create repository**.

La dirección SSH de tu repositorio será:

```text
git@github.com:TU_USUARIO_GITHUB/sql.git
```

---

## 4. Configurar la identidad de Git

Git necesita saber quién es el autor de cada commit.

> Esta configuración **no autentica** tu cuenta de GitHub. Solo define el nombre y el correo que aparecerán en los commits.

```powershell
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@example.com"
```

Verifica la configuración:

```powershell
git config --global --list
```

Resultado esperado:

```text
user.name=Tu Nombre
user.email=tu-correo@example.com
```

---

## 5. Comprobar si existen claves SSH

SSH permite autenticar tu computadora con GitHub sin escribir usuario y contraseña en cada operación.

Antes de generar una clave, comprueba si ya tienes alguna:

```powershell
Get-ChildItem ~/.ssh
```

Puedes encontrar archivos como:

| Archivo | Función |
| :--- | :--- |
| `id_ed25519` | Clave **privada**. |
| `id_ed25519.pub` | Clave **pública**. |
| `known_hosts` | Registro de servidores SSH conocidos. |

- Si **ya existe** `id_ed25519` y `id_ed25519.pub`, puedes reutilizarla: salta al [paso 7](#7-agregar-la-clave-pública-a-github).
- Si **no existe** la carpeta o está vacía, continúa con el siguiente paso.

---

## 6. Generar una clave SSH

```powershell
ssh-keygen -t ed25519 -C "tu-correo@example.com"
```

Aparecerán tres solicitudes:

1. **Ubicación del archivo:** presiona **Enter** para usar la ruta predeterminada (`C:\Users\TU_USUARIO_WINDOWS\.ssh\id_ed25519`).
2. **Passphrase:** puedes escribir una contraseña para proteger la clave privada (recomendado) o dejarla vacía presionando **Enter**.
3. **Confirmación:** repite la misma passphrase.

Al finalizar tendrás dos archivos:

```text
id_ed25519        (privada: nunca la compartas)
id_ed25519.pub    (pública: la que se registra en GitHub)
```

---

## 7. Agregar la clave pública a GitHub

Copia la clave pública al portapapeles:

```powershell
Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard
```

Después:

1. Abre <https://github.com/settings/keys>.
2. Haz clic en **New SSH key**.
3. Completa:

| Campo | Valor |
| :--- | :--- |
| Title | `Windows - SQL Project` |
| Key type | `Authentication Key` |
| Key | Pega la clave pública (`Ctrl + V`) |

4. Presiona **Add SSH key**.

---

## 8. Verificar la autenticación SSH

```powershell
ssh -T git@github.com
```

La primera vez aparecerá un mensaje preguntando si confías en `github.com`. Comprueba la huella digital con la [documentación oficial de GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) y escribe `yes`.

Resultado esperado:

```text
Hi TU_USUARIO_GITHUB! You've successfully authenticated,
but GitHub does not provide shell access.
```

Si aparece `Permission denied (publickey)`:

- Verifica que la clave pública esté agregada en <https://github.com/settings/keys>.
- Verifica que existan los archivos en `C:\Users\TU_USUARIO_WINDOWS\.ssh\`.
- Si tu clave tiene passphrase y SSH no la recuerda, activa el agente (ejecuta PowerShell **como administrador**):

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

Luego, en PowerShell normal:

```powershell
ssh-add ~/.ssh/id_ed25519
```

---

## 9. Crear el proyecto local

```powershell
mkdir sql
cd sql
code .
```

Esto crea la carpeta y la abre en Visual Studio Code.

Estructura de ejemplo:

```text
sql/
├── README.md
├── .gitignore
├── database/
└── exercises/
```

---

## 10. Inicializar Git en el proyecto

Dentro de la carpeta del proyecto:

```powershell
git init
git branch -M main
git status
```

---

## 11. Preparar los archivos para el primer commit

Crea un README:

```powershell
"# SQL Learning Project" | Out-File -Encoding utf8 README.md
```

Agrega los archivos y verifica:

```powershell
git add .
git status
```

Crea el primer commit:

```powershell
git commit -m "chore: initialize SQL learning project"
```

Un **commit** registra una versión de los cambios en el historial local.

---

## 12. Conectar el repositorio local con GitHub

```powershell
git remote add origin git@github.com:TU_USUARIO_GITHUB/sql.git
```

Comprueba la conexión remota:

```powershell
git remote -v
```

Resultado esperado:

```text
origin  git@github.com:TU_USUARIO_GITHUB/sql.git (fetch)
origin  git@github.com:TU_USUARIO_GITHUB/sql.git (push)
```

Si `origin` ya existe, no vuelvas a agregarlo. Actualízalo con:

```powershell
git remote set-url origin git@github.com:TU_USUARIO_GITHUB/sql.git
```

---

## 13. Publicar el proyecto en GitHub

```powershell
git push -u origin main
```

Este comando publica tus commits en GitHub y establece la rama remota como referencia de seguimiento.

Consulta tu repositorio en:

```text
https://github.com/TU_USUARIO_GITHUB/sql
```

---

## 14. Flujo de trabajo habitual

Después de la configuración inicial, cada vez que realices cambios:

```powershell
git status
git add .
git commit -m "feat: add SQL exercises"
git push
```

Comandos adicionales:

```powershell
git log --oneline
git branch
git remote -v
git pull
```

---

## 15. Diferencias entre los conceptos

| Concepto | Función |
| :--- | :--- |
| Git | Control de versiones local |
| GitHub | Alojamiento remoto de repositorios |
| `user.name` | Identidad del autor |
| `user.email` | Correo del autor |
| SSH | Autenticación con GitHub |
| SSH public key | Clave que se registra en GitHub |
| SSH private key | Clave que permanece en tu computadora |
| `git init` | Inicializa Git |
| `git add` | Prepara cambios |
| `git commit` | Registra cambios localmente |
| `git remote` | Configura el repositorio remoto |
| `git push` | Publica cambios en GitHub |
| `git pull` | Recupera cambios remotos |

> **Regla fundamental:** un commit no necesita conexión a GitHub. Puedes trabajar y guardar tu historial localmente sin conexión. SSH solo interviene cuando necesitas comunicarte con el repositorio remoto.

---

## 16. Documentación oficial para consultar

- [Pro Git Book](https://git-scm.com/book): documentación completa de Git.
- [GitHub Authentication](https://docs.github.com/en/authentication): autenticación.
- [Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh): configuración SSH.
- [About Git](https://docs.github.com/en/get-started/using-git/about-git): fundamentos de Git y GitHub.
- [VS Code: control de versiones](https://code.visualstudio.com/docs/sourcecontrol/overview): Git dentro de VS Code.

---

## 17. Lista de verificación

| Elemento | Estado |
| :--- | :--- |
| Git instalado (`git --version`) | ☐ |
| VS Code instalado | ☐ |
| Cuenta de GitHub creada | ☐ |
| Identidad Git configurada | ☐ |
| Clave SSH creada | ☐ |
| Clave pública agregada a GitHub | ☐ |
| Autenticación SSH verificada (`ssh -T git@github.com`) | ☐ |
| Repositorio remoto creado (vacío) | ☐ |
| Repositorio local conectado (`git remote -v`) | ☐ |
| Primer `git push` realizado | ☐ |

> **Recomendación:** guarda esta guía en tu repositorio como `docs/git-github-setup.md` para tener documentadas las herramientas y el flujo de trabajo que utilizas.