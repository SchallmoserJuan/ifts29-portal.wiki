### 1. Agarrá un issue del tablero
Entrá al Project en GitHub. Agarrá un issue de la columna Ready, asignatelo a vos mismo (campo Assignees), y movelo a In Progress. Nunca agarres más de un issue a la vez.

Si no hay nada en Ready, hablá con Juan para que mueva issues del Backlog. No arranques a trabajar en algo que no tiene issue.

### 2. Creá tu rama desde develop
Antes de tocar cualquier archivo, asegurate de estar en develop actualizado y crear tu rama de ahí.

```bash
# Asegurarte de tener develop al día
git checkout develop
git pull origin develop

# Crear tu rama para el issue
git checkout -b feat/nombre-del-issue

# Ejemplos reales:
git checkout -b feat/modulo-noticias
git checkout -b feat/layout-base
git checkout -b fix/formulario-mobile
```

Nunca trabajes directo en develop ni en main. Si lo hacés, vas a pisar el trabajo de otro.

### 3. Trabajá y commiteá seguido
Hacé commits pequeños y con mensajes descriptivos. Un commit por cada cambio lógico, no uno gigante al final con todo.

```bash
# Formato recomendado para mensajes
git commit -m "feat: agregar listado de noticias con paginación"
git commit -m "feat: conectar API de Sanity al componente de carreras"
git commit -m "fix: corregir desbordamiento del nav en mobile"
git commit -m "chore: actualizar dependencias de Next.js"

# Subir tu rama al repositorio remoto
git push origin feat/modulo-noticias
```
_Commiteá al menos una vez por sesión de trabajo, aunque no esté terminado. Así todos pueden ver el progreso y no perdés trabajo si algo falla._

### 4. Abrí un Pull Request cuando terminaste
Cuando el issue está completo y los criterios de aceptación se cumplen, abrís un PR en GitHub para que alguien lo revise antes de mergear.

```bash
# Plantilla para la descripción del PR (copiá esto)
## ¿Qué hace este PR?
Breve descripción de los cambios realizados.

## Issue relacionado
closes #6

## Capturas (si hay cambios visuales)
[pegar screenshot aquí]

## Checklist
- [ ] Lo probé en mobile y desktop
- [ ] No rompí nada de lo que ya funcionaba
- [ ] Los criterios de aceptación del issue se cumplen
```
_La línea closes #6 es mágica: cuando el PR se mergea, GitHub cierra el issue automáticamente y lo mueve a Done en el tablero._

### 5. Revisión y merge
Cuando abrís el PR, avisá en el grupo que está listo para revisar. Alguien del equipo (idealmente quien no hizo el código) lo revisa, deja comentarios si hay algo, y aprueba. Juan José o Alvaro hacen el merge final a develop.

```bash
# Después del merge, borrar la rama local y remota
git checkout develop
git pull origin develop
git branch -d feat/modulo-noticias
git push origin --delete feat/modulo-noticias
```
_No mergees tu propio PR. Siempre que sea posible, que lo apruebe otra persona. Es el control de calidad mínimo del equipo._