---
title: Claude Code — Comandos y funciones
aliases:
  - Claude Code CLI
  - Claude Code Cheatsheet
tags:
  - claude-code
  - ia
  - wsl
  - devops
  - security
created: 2026-12-14
claude_version: "2.1.325"
platform: WSL Ubuntu
---

# Claude Code — Comandos y funciones

Guía de consulta rápida para Claude Code en WSL Ubuntu, con licencia Team y supervisión humana.

Relacionado: [[Claude-Code-WSL-Security-Guardrails]]

> [!NOTE] Alcance
> Referencia práctica, no inventario exhaustivo. Contrastada con la documentación oficial el 14/12/2026. La disponibilidad depende de la versión, licencia, plataforma y políticas corporativas. Escribe `/` o `/help` dentro de tu instalación para comprobar los comandos disponibles.

## 1. Comandos imprescindibles

| Terminal WSL | Dentro de Claude Code | Finalidad |
|---|---|---|
| `claude` | — | Abrir sesión |
| `claude --version` | `/status` | Versión |
| `claude doctor` | `/doctor` | Diagnóstico |
| `claude auth status` | `/status` | Cuenta y estado |
| `claude mcp list` | `/mcp` | Inventario MCP |
| `claude --continue` | `/resume` | Recuperar conversación (no son equivalentes exactos) |
| `claude --permission-mode plan` | `/plan` | Planificación |
| — | `/memory` | Instrucciones y memoria |
| — | `/permissions` | Permisos |
| — | `/hooks` | Hooks |
| — | `/sandbox` | Sandbox |
| — | `/usage` | Consumo |

## 2. CLI — comandos desde WSL

### Sesiones y modelos

| Comando | Uso |
|---|---|
| `claude --help` | Ayuda CLI |
| `claude "Explica este proyecto"` | Iniciar con una petición |
| `claude -c` | Continuar última conversación del directorio |
| `claude -r` | Selector de sesiones |
| `claude -r "mi-sesion"` | Recuperar por nombre o ID |
| `claude -n "review-terraform"` | Nombrar sesión |
| `claude --model sonnet` | Seleccionar modelo para la sesión |
| `claude --effort high` | Ajustar esfuerzo de razonamiento |
| `claude --permission-mode plan` | Iniciar en planificación |
| `claude --resume ID --fork-session` | Crear una copia de una sesión |
| `claude --add-dir ../lib` | Ampliar directorio accesible; requiere autorización |

### Instalación y autenticación

| Comando | Uso |
|---|---|
| `claude --version` | Versión instalada |
| `claude doctor` | Diagnóstico de solo lectura |
| `claude update` | Actualizar según política IT |
| `claude auth login` | Autenticación |
| `claude auth login --sso` | Forzar SSO |
| `claude auth status` | Estado JSON |
| `claude auth status --text` | Estado legible |
| `claude auth logout` | Cerrar sesión |

### MCP y plugins

| Comando | Uso |
|---|---|
| `claude mcp list` | Listar servidores configurados en el contexto |
| `claude mcp get NOMBRE` | Consultar un servidor |
| `claude mcp --help` | Ayuda de gestión MCP |
| `claude plugin --help` | Ayuda de plugins |

> [!WARNING] Entorno corporativo
> No añadir servidores MCP, plugins o conectores sin aprobación. Un inventario vacío no impide que se agreguen después ni acredita el estado de otros proyectos.

### Modo no interactivo (referencia)

| Opción | Uso |
|---|---|
| `-p` / `--print` | Responder y finalizar |
| `--output-format json` | Respuesta estructurada |
| `--output-format stream-json` | Eventos JSON en streaming |
| `--max-turns N` | Limitar iteraciones |
| `--no-session-persistence` | No guardar la sesión local de ese proceso |

> [!WARNING] Automatización
> No utilizar el modo no interactivo para ejecutar tareas desatendidas en TU_EMPRESA. Su presencia en la CLI no implica autorización. Desactivar persistencia local tampoco elimina la retención del proveedor.

## 3. Slash commands — funciones dentro de Claude Code

### Ayuda, configuración y seguridad

| Función | Descripción |
|---|---|
| `/help` | Ayuda y menú de comandos |
| `/status` | Estado de cuenta, modelo y configuración |
| `/config` | Preferencias; alias `/settings` |
| `/doctor` | Diagnóstico interactivo; puede proponer correcciones |
| `/doctor prompt-audit` | Auditar instrucciones y conflictos (desde 2.1.283) |
| `/permissions` | Revisar o cambiar reglas de herramientas |
| `/hooks` | Consultar hooks |
| `/sandbox` | Gestionar aislamiento; no desactivarlo en el entorno corporativo |
| `/mcp` | Consultar y gestionar conexiones |
| `/plugin` | Gestión de plugins |
| `/memory` | Gestionar instrucciones y memoria automática |
| `/skills` | Inventario de skills |
| `/skill-doctor` | Examinar consumo de contexto de skills, si disponible |
| `/agents` | Orientación sobre gestión de subagentes |
| `/debug` | Diagnóstico con registros; pueden contener datos sensibles |
| `/login` | Autenticarse |
| `/logout` | Cerrar sesión |

### Contexto, memoria y conversaciones

| Función | Descripción |
|---|---|
| `/init` | Generar instrucciones iniciales CLAUDE.md |
| `/context` | Visualizar ocupación de contexto |
| `/context all` | Desglose detallado |
| `/compact` | Resumir conversación para liberar espacio |
| `/compact Conserva el plan y las decisiones` | Compactar con un objetivo |
| `/autocompact` | Consultar o ajustar umbral de compactación |
| `/clear` | Nueva conversación; no elimina necesariamente el historial |
| `/reset` | Alias de `/clear` |
| `/resume` | Recuperar conversaciones |
| `/rename NOMBRE` | Nombrar sesión |
| `/branch NOMBRE` | Bifurcar conversación |
| `/btw PREGUNTA` | Consulta lateral sin incorporarla al historial principal |
| `/recap` | Resumen breve |
| `/rewind` | Restaurar conversación o archivos desde checkpoint |
| `/export archivo.txt` | Exportar conversación; proteger información interna |
| `/copy` | Copiar respuesta |
| `/exit` | Salir; alias `/quit` |

### Modelos, consumo e interfaz

| Función | Descripción |
|---|---|
| `/model` | Selector de modelos |
| `/model sonnet` | Seleccionar Sonnet, si autorizado |
| `/effort` | Ajustar razonamiento |
| `/effort high` | Esfuerzo alto |
| `/effort status` | Consultar esfuerzo actual |
| `/usage` | Límites y consumo |
| `/cost` | Alias de `/usage` |
| `/stats` | Estadísticas de uso |
| `/fast` | Gestionar modo rápido, según plan y disponibilidad |
| `/theme` | Tema visual |
| `/output-style` | Estilo de respuestas |
| `/statusline` | Configurar barra de estado |
| `/keybindings` | Configuración de teclado |
| `/ide` | Integraciones IDE |

### Ingeniería y revisión

| Función | Descripción |
|---|---|
| `/plan DESCRIPCIÓN` | Preparar plan antes de cambios |
| `/diff` | Revisar modificaciones del árbol de trabajo |
| `/code-review` | Buscar errores en cambios de código |
| `/review` | Alias de `/code-review` |
| `/security-review` | Analizar riesgos de seguridad en el diff de la rama; requiere origin |
| `/simplify` | Revisar y aplicar simplificaciones; exige supervisión |
| `/run` | Lanzar la aplicación para probarla, si disponible |
| `/verify` | Comprobar comportamiento de la aplicación, si disponible |
| `/tasks` | Inspeccionar tareas y subagentes |
| `/reload-skills` | Recargar skills aprobadas |
| `/reload-plugins` | Recargar plugins aprobados |

> [!IMPORTANT] Revisión de código
> Usar revisiones locales y con aprobación humana. No utilizar opciones que publiquen comentarios, apliquen correcciones o abran PR automáticamente sin la autorización correspondiente. Los checkpoints no revierten cambios en sistemas remotos.

## 4. Funciones restringidas en TU_EMPRESA

El producto puede ofrecer estas funciones, pero la política corporativa descrita en la guía de seguridad limita su uso. No se incluyen ejemplos de activación.

| Función | Motivo de restricción |
|---|---|
| `/remote-control` | Acceso remoto; en la configuración observada figuraba deshabilitado |
| `/loop`, `/schedule` | Ejecución repetitiva o programada |
| `/background`, `/fork`, `/batch`, `/subtask` | Trabajo delegado o en segundo plano: requiere evaluación y supervisión |
| `/ship`, `/steward`, `/autofix-pr` | Publicación y cambios automáticos |
| `/ultrareview`, `/teleport` | Trabajo o revisión en cloud; requiere autorización |
| `/fewer-permission-prompts` | Puede reducir aprobaciones obligatorias |
| `/update-config`, `/import` | Pueden modificar guardrails o importar integraciones |
| `/feedback`, `/bug`, `/share` | Riesgo de compartir información interna |
| `--dangerously-skip-permissions` | Bypass prohibido |

## 5. Atajos de teclado — WSL Ubuntu

### 5.1. Modelos y modos

| Atajo | Comando relacionado | Acción |
|---|---|---|
| `Alt+P` | `/model` | Abrir selector de modelo |
| `Alt+T` | — | Activar/desactivar Extended Thinking |
| `Alt+O` | `/fast` | Activar/desactivar Fast Mode, si está disponible |
| `Shift+Tab` | `/plan` (entre otros modos) | Cambiar modo de permisos; mantener modos autorizados |

### 5.2. Sesión, navegación y edición

| Atajo | Comando relacionado | Acción |
|---|---|---|
| `/` | — | Menú de funciones |
| `?` | — | Consultar atajos disponibles |
| `Tab` | — | Completar sugerencia |
| `Esc` | — | Interrumpir acción actual |
| `Esc` dos veces | `/rewind` | Menú de checkpoints |
| `Ctrl+C` | — | Interrumpir actividad |
| `Ctrl+D` | `/exit` | Salir desde prompt vacío |
| `Ctrl+O` | — | Mostrar salida detallada |
| `Ctrl+T` | — | Mostrar/ocultar lista de tareas |
| `Ctrl+R` | — | Buscar en el historial |
| `Ctrl+L` | — | Redibujar pantalla |
| `Ctrl+G` | — | Abrir editor externo |
| `Ctrl+S` | — | Guardar temporalmente el prompt |
| `Ctrl+J` | — | Insertar salto de línea |
| `Alt+V` | — | Pegar una imagen en WSL |
| Flecha arriba / abajo | — | Navegar por historial o menús |

### 5.3. Personalizar atajos

Ejecutar `/keybindings` dentro de Claude Code para editar `~/.claude/keybindings.json`.

Ejemplo opcional: asignar `Alt+M` al selector de modelo. Integrar el bloque con la configuración existente, sin sobrescribir otros atajos.

```json
{
  "$schema": "https://www.schemastore.org/claude-code-keybindings.json",
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "alt+m": "chat:modelPicker"
      }
    }
  ]
}
```

> [!NOTE] Compatibilidad
> Los atajos anteriores proceden de la guía de referencia comentada; comprueba su disponibilidad con `?` o `/keybindings` en tu versión. Windows Terminal puede interceptar algunas combinaciones. Evita `Ctrl+M`, que tradicionalmente equivale a Enter en terminales Linux. El ejemplo de personalización no se ha aplicado ni probado en tu instalación.

> [!WARNING] Seguridad corporativa
> No utilizar atajos para activar modos que eliminen la aprobación humana individual. No modificar los guardrails mediante `/permissions` o `/sandbox` sin autorización.

## 6. Flujo recomendado para Terraform y Azure DevOps

```bash
cd ~/projects/mi-proyecto
claude --permission-mode plan
```

Dentro de Claude Code, ejecutar individualmente según la tarea:

```text
/status
/memory
/permissions
/hooks
/plan Revisa el módulo Terraform sin acceder a Azure ni a secretos
/diff
/code-review
/usage
```

Revisar el plan, aprobar individualmente acciones permitidas, validar cambios con datos ficticios y usar el proceso corporativo de PR. No conceder acceso a producción ni desplegar desde Claude.

## 7. Diagnóstico de guardrails en WSL

```bash
whoami
claude --version
claude auth status
claude doctor
claude mcp list
command -v bwrap
command -v socat
jq empty ~/.claude/settings.json
ls -l ~/.claude/hooks/security_guard.py
```

Prueba del hook personalizado, sin ejecutar el comando contenido en el JSON:

```bash
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"cat .env"}}' | python3 ~/.claude/hooks/security_guard.py
echo $?
```

Resultado esperado: `2` (bloqueado). Consultar [[Claude-Code-WSL-Security-Guardrails]] para la implementación. No compartir credenciales ni salidas con datos sensibles.

> [!IMPORTANT] Estado de validación
> El registro del hook en settings.json no acredita su ejecución efectiva. La guía no se ha probado directamente en tu instalación. Evitar ejecutar Claude como root y confirmar las políticas remotas tras autenticarse.

## 8. Referencias oficiales

- [CLI reference](https://code.claude.com/docs/en/cli-reference)
- [Commands](https://code.claude.com/docs/en/commands)
- [Interactive mode](https://code.claude.com/docs/en/interactive-mode)
- [Settings](https://code.claude.com/docs/en/settings)
- [Permissions](https://code.claude.com/docs/en/permissions)
- [Hooks](https://code.claude.com/docs/en/hooks)
- [Sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Memory](https://code.claude.com/docs/en/memory)
- [MCP](https://code.claude.com/docs/en/mcp)
- [Skills](https://code.claude.com/docs/en/skills)
- [Keyboard shortcuts](https://code.claude.com/docs/en/interactive-mode#keyboard-shortcuts)
- [Keybindings](https://code.claude.com/docs/en/keybindings)
