# Onboarding para nuevos desarrolladores

Este documento sirve como guía rápida para que un nuevo integrante del equipo de desarrollo configure su entorno y pueda empezar a trabajar con los bots.

---

## 1. Accesos iniciales
- [ ] Acceso a la cuenta de GitHub de la organización.
- [ ] Permisos en el servidor interno (`\\servidor\desarrollos\`).
- [ ] Agregado a los grupos de comunicación interna (WhatsApp / Teams).

---

## 2. Herramientas necesarias
- [ ] **Git** instalado y configurado con tu usuario de GitHub.
- [ ] **Python 3.11** (preferido) o compatible.
- [ ] **pip** y **venv** activos.
- [ ] **Visual Studio Code** (u otro editor con soporte para Python).
- [ ] **Pre-commit** y **Ruff**:
  ```bash
  pip install pre-commit ruff
  ```

---

## 3. Clonar el template
1. Crear un nuevo repo desde el template `bot-template` en GitHub.
2. Clonar el repo en tu PC:
   ```bash
   git clone https://github.com/<org>/<nuevo-bot>.git
   cd <nuevo-bot>
   ```

---

## 4. Configuración inicial
1. Instalar dependencias:
   ```bash
   pip install -r requirements.txt   # si existe
   pre-commit install
   ```
2. Copiar `.env.example` a `.env` y completar variables requeridas (paths, URLs, etc.).
3. Verificar que la estructura de carpetas sea correcta (`src/bot_x/`, `assets/`, `docs/`, etc.).

---

## 5. Primer build de prueba
1. Ejecutar PyInstaller para generar un `.exe` local:
   ```bash
   pyinstaller pyinstaller.spec --noconfirm --clean
   ```
2. Confirmar que se creó `dist/main_gui.exe`.
3. Ejecutar el `.exe` en tu PC para un **smoke test** básico.

---

## 6. Flujo de trabajo con Git
- **Nueva tarea:** crear rama `feature/…`, `fix/…` o `chore/…` desde `main`.
- **Commits:** seguir convención `type(scope): descripción`.
- **PRs:** abrir siempre PR a `main` → revisión por otro dev → merge.
- **Releases:** usar los scripts `tools/make_release.*` y seguir el [Checklist de releases](Checklist-de-releases).

---

## 7. Dónde encontrar ayuda
- Revisar la [Wiki del Handbook](Home).
- Consultar el `RUNBOOK.md` del bot para soporte específico.
- Preguntar en el canal interno de desarrollo.

---
Con estos pasos deberías estar listo para empezar a contribuir con bots nuevos o mantener los existentes.
