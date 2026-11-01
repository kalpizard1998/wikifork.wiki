# Guía completa: SQL Server + VS Code + Git + GitHub

Proyecto de ejemplo: **`sql-practice`** con la base de datos **W3SchoolsDB**.

> **Nota sobre nombres y credenciales:** todo lo que aparece entre `<...>` es un marcador de posición.
> Reemplázalo por tus propios datos. Nunca subas contraseñas ni tokens a GitHub.

| Marcador | Reemplázalo por |
|---|---|
| `<TU-USUARIO>` | Tu usuario de GitHub |
| `<TU-CORREO>` | El correo de tu cuenta de GitHub |
| `<TU-TOKEN>` | Tu Personal Access Token de GitHub |
| `<TU-PASSWORD-SQL>` | La contraseña que elijas para el usuario `sa` |
| `<NOMBRE-REPO>` | Nombre de tu repositorio (ej. `sql-practice`) |

---

## Parte 1. Instalaciones (una sola vez)

### 1.1 Git
```powershell
winget install --id Git.Git -e
```
Si `winget` falla, descarga el instalador desde https://git-scm.com/download/win.
Cierra y vuelve a abrir la terminal, luego verifica:
```powershell
git --version
```

### 1.2 Visual Studio Code
```powershell
winget install --id Microsoft.VisualStudioCode -e
```
(o desde https://code.visualstudio.com).

### 1.3 SQL Server (elige UNA opción)

**Opción A: SQL Server Developer o Express (instalación local)**
Descárgalo desde https://www.microsoft.com/sql-server/sql-server-downloads.
Durante la instalación:
- Tipo: **Básica** (más simple).
- Anota el nombre de la instancia (normalmente `localhost` o `localhost\SQLEXPRESS`).

**Opción B: SQL Server en Docker (si ya tienes Docker Desktop)**
```powershell
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=<TU-PASSWORD-SQL>" `
  -p 1433:1433 --name sqlserver -d mcr.microsoft.com/mssql/server:2022-latest
```
La contraseña debe tener al menos 8 caracteres con mayúsculas, minúsculas, números y símbolos.

### 1.4 Extensión SQL Server (mssql) en VS Code
1. Abre VS Code.
2. Ve a Extensiones (`Ctrl + Shift + X`).
3. Busca **SQL Server (mssql)** (publicador: Microsoft) e instálala.

---

## Parte 2. Configuración de Git (una sola vez)

```powershell
git config --global user.name "<TU-USUARIO>"
git config --global user.email "<TU-CORREO>"
```

Verifica:
```powershell
git config --global --list
```

### Personal Access Token en GitHub
GitHub no acepta la contraseña normal en la terminal; necesitas un token.

1. Ve a https://github.com/settings/tokens
2. **Generate new token → Generate new token (classic)**
3. Nombre descriptivo, por ejemplo `sql-practice-pc`
4. Elige la expiración que prefieras
5. Marca el permiso **`repo`** (marca `workflow` solo si usas GitHub Actions)
6. **Generate token** y **cópialo de inmediato**: solo se muestra una vez
7. Guárdalo en un gestor de contraseñas

Al hacer `git push`, cuando pida credenciales:
- Usuario: `<TU-USUARIO>`
- Contraseña: `<TU-TOKEN>`

En Windows normalmente se abre una ventana del navegador para iniciar sesión, y con eso basta.
Las credenciales quedan guardadas, así que no se repite.

---

## Parte 3. Crear el proyecto y subirlo a GitHub

### 3.1 Crear el repositorio vacío en GitHub
En https://github.com/new:
- Nombre: `<NOMBRE-REPO>`
- **No** marques README, .gitignore ni licencia.

### 3.2 Crear la carpeta y abrirla en VS Code
```powershell
mkdir sql-practice
cd sql-practice
code .
```
Abre la terminal integrada con `` Ctrl + ` ``.

### 3.3 Inicializar Git
```powershell
git init
```

### 3.4 Crear el README (paso clave)
```powershell
echo "# sql-practice" > README.md
```

### 3.5 Primer commit
```powershell
git add .
git commit -m "Initial commit"
```

### 3.6 Renombrar la rama a main y conectar con GitHub
```powershell
git branch -M main
git remote add origin https://github.com/<TU-USUARIO>/<NOMBRE-REPO>.git
git remote -v
```

### 3.7 Primer push
```powershell
git push -u origin main
```

---

## Parte 4. Error común: hacer commit sin ningún archivo

Git **no puede hacer un commit si la carpeta está vacía**. Sin commit, la rama `main` no existe
realmente y no hay nada que subir.

### Lo que ocurre
```text
PS C:\...\sql-practice> git init
Initialized empty Git repository in C:/.../sql-practice/.git/

PS C:\...\sql-practice> git add .

PS C:\...\sql-practice> git commit -m "Initial commit"
On branch master

Initial commit

nothing to commit (create/copy files and use "git add" to track)

PS C:\...\sql-practice> git push -u origin main
error: src refspec main does not match any
error: failed to push some refs to 'https://github.com/<TU-USUARIO>/<NOMBRE-REPO>.git'
```

- `nothing to commit` indica que el commit **no se creó**.
- `src refspec main does not match any` significa que la rama `main` no tiene commits.

### Solución
```powershell
echo "# sql-practice" > README.md
git add .
git commit -m "Initial commit"
git push -u origin main
```
No repitas `git init`, `git branch -M main` ni `git remote add origin`. Si repites este último
verás `remote origin already exists`, que es inofensivo.

---

## Parte 5. Archivos SQL del proyecto

Estructura final:
```text
sql-practice/
├── README.md
├── create_database.sql
├── w3schools-sql-server.sql
└── verify_data.sql
```

| Archivo | Función | Orden |
|---|---|---|
| `create_database.sql` | Crea la base de datos `W3SchoolsDB` | 1.º |
| `w3schools-sql-server.sql` | Crea las tablas e inserta los datos de W3Schools | 2.º |
| `verify_data.sql` | Comprueba que tablas y registros se importaron | 3.º |

> **Importante:** `w3schools-sql-server.sql` se ejecuta **una sola vez** sobre una base de datos
> vacía. Si lo ejecutas de nuevo, fallará por tablas ya existentes o duplicará datos.
> Para repetirlo, elimina y vuelve a crear la base de datos.

### 5.1 create_database.sql
```sql
IF DB_ID('W3SchoolsDB') IS NULL
BEGIN
    CREATE DATABASE W3SchoolsDB;
END
GO
```

### 5.2 w3schools-sql-server.sql
Es el script de W3Schools con la estructura de tablas, los registros y las relaciones.
Asegúrate de que empiece con:
```sql
USE W3SchoolsDB;
GO
```

### 5.3 verify_data.sql
```sql
USE W3SchoolsDB;
GO

-- Tablas creadas
SELECT name AS tabla
FROM sys.tables
ORDER BY name;

-- Cantidad de registros por tabla
SELECT t.name AS tabla, SUM(p.rows) AS registros
FROM sys.tables t
JOIN sys.partitions p ON p.object_id = t.object_id AND p.index_id IN (0, 1)
GROUP BY t.name
ORDER BY t.name;
```
Si todas las tablas muestran registros mayores a 0, la importación fue correcta.

---

## Parte 6. Conectarse a SQL Server desde VS Code

1. Abre el panel de la extensión SQL Server (icono de base de datos en la barra lateral).
2. Click en **Add Connection**.
3. Completa los datos:

| Campo | Valor |
|---|---|
| Server name | `localhost` (o `localhost\SQLEXPRESS`; con Docker: `localhost,1433`) |
| Database | `master` (la primera vez) |
| Authentication | SQL Login (o Integrated si usas instancia local con Windows) |
| User | `sa` |
| Password | `<TU-PASSWORD-SQL>` |
| Trust server certificate | Sí / Yes |
| Profile name | `local-sql` |

4. Comprueba que la conexión aparece como activa.

---

## Parte 7. Ejecutar los scripts en orden

Para cada archivo: ábrelo en VS Code, asegúrate de estar conectado y presiona
`Ctrl + Shift + E` (o click derecho → **Execute Query**).

1. **create_database.sql**: conectado a `master`.
2. Cambia la conexión a la base `W3SchoolsDB` (**Change Database**).
3. **w3schools-sql-server.sql**: ejecútalo una sola vez.
4. **verify_data.sql**: confirma tablas y registros.

---

## Parte 8. Subir los archivos SQL a GitHub

```powershell
git status
git add create_database.sql w3schools-sql-server.sql verify_data.sql
git status
git commit -m "Add W3Schools SQL Server database and sample data"
git push
```

Qué debes ver:
- Primer `git status`: archivos en **Untracked files**.
- Segundo `git status`: archivos en **Changes to be committed**.
- Tras `git push`: los archivos aparecen en tu repositorio de GitHub.

### Advertencia de saltos de línea
```text
warning: in the working copy of 'w3schools-sql-server.sql', LF will be replaced by CRLF
```
Es solo una advertencia sobre finales de línea en Windows. **No es un error** y no impide el commit.

---

## Parte 9. Flujo de trabajo diario

```powershell
git add .
git commit -m "Descripción clara del cambio"
git push
```

---

## Parte 10. Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `src refspec main does not match any` | No hay ningún commit | Crear un archivo (README), `git add .`, `git commit` y volver a hacer push |
| `nothing to commit` | Carpeta vacía | Crear al menos un archivo antes del commit |
| `Author identity unknown` | No configuraste nombre y correo | `git config --global user.name` y `user.email`, luego repetir el commit |
| `remote origin already exists` | Ejecutaste `git remote add origin` dos veces | Inofensivo; si la URL era incorrecta: `git remote set-url origin <URL-CORRECTA>` |
| `rejected` / `unrelated histories` | Marcaste README o .gitignore al crear el repo | `git pull origin main --allow-unrelated-histories` y luego `git push -u origin main` |
| Pide contraseña y falla | GitHub no acepta la contraseña normal | Usar el Personal Access Token como contraseña |
| `Database 'W3SchoolsDB' does not exist` | No ejecutaste `create_database.sql` primero | Ejecutarlo y cambiar la conexión a `W3SchoolsDB` |
| `There is already an object named ...` | Ejecutaste `w3schools-sql-server.sql` más de una vez | `DROP DATABASE W3SchoolsDB;` y repetir desde el paso 1 |
| Error de certificado al conectar | SQL Server sin certificado de confianza | Activar **Trust server certificate** en el perfil de conexión |
| `Login failed for user 'sa'` | Contraseña incorrecta o autenticación SQL desactivada | Revisar la contraseña y habilitar el modo mixto de autenticación |

---

## Resumen rápido de comandos

```powershell
# Configuración única
git config --global user.name "<TU-USUARIO>"
git config --global user.email "<TU-CORREO>"

# Proyecto nuevo
mkdir sql-practice
cd sql-practice
git init
echo "# sql-practice" > README.md
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<TU-USUARIO>/<NOMBRE-REPO>.git
git push -u origin main

# Agregar los archivos SQL
git add create_database.sql w3schools-sql-server.sql verify_data.sql
git commit -m "Add W3Schools SQL Server database and sample data"
git push
```