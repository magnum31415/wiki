---
title: Claude Code - Security Guardrails en WSL
tags:
  - claude-code
  - wsl
  - security
  - azure
  - devops
  - TU_EMPRESA
fecha: 2026-12-14
estado: Pendiente de validación
---

# Claude Code — Security Guardrails en WSL

## 1. Objetivo

Configurar Claude Code en WSL Ubuntu siguiendo la política de seguridad de TU_EMPRESA: desarrollo aprobado, supervisión humana, protección de datos y ausencia de acceso directo a producción.

> [!IMPORTANT]
> La configuración descrita es la propuesta trabajada durante la sesión. No se ha confirmado que todos los cambios estén aplicados ni que las pruebas hayan finalizado. Las políticas corporativas prevalecen sobre los ajustes personales.

## 2. Entorno actual confirmado

- Windows 11 con WSL Ubuntu.
- Claude Code **2.1.325**.
- Configuración de usuario: `~/.claude/settings.json`.
- Se han observado archivos `remote-settings.json`, `policy-limits.json` y sus firmas, lo que sugiere la existencia de políticas remotas. Su contenido y alcance no se han verificado.

## 3. Requisitos de TU_EMPRESA

- Aprobar individualmente cambios de archivos, ejecución de comandos y acceso a la red.
- No utilizar Always Allow, bypass de permisos ni automatización desatendida.
- No acceder ni desplegar directamente en producción.
- Revisar y probar el código generado; utilizar pull requests y revisión humana.
- No enviar datos personales, de pacientes, secretos ni credenciales.
- Utilizar únicamente MCP, conectores, plugins y skills autorizados por Group AI; los agentes requieren el proceso de autorización correspondiente.
- Utilizar dispositivos y cuentas corporativas.

## 4. Estructura de configuración

```text
~/.claude/
├── settings.json
├── CLAUDE.md                 # Propuesto
├── hooks/
│   └── security_guard.py     # Propuesto
├── remote-settings.json     # Existente
└── policy-limits.json        # Existente

/etc/claude-code/
└── managed-settings.json     # Si IT lo despliega
```

## 5. Copia de seguridad e inspección

```bash
mkdir -p ~/.claude/hooks
cp -a ~/.claude/settings.json ~/.claude/settings.json.bak
vim ~/.claude/settings.json
```

Antes de editar, revisar localmente los ajustes existentes y las políticas remotas:

```bash
jq . ~/.claude/settings.json
jq . ~/.claude/remote-settings.json
jq . ~/.claude/policy-limits.json
ls -la /etc/claude-code/
```

No compartir `.credentials.json`, tokens ni contenido corporativo sensible. No modificar los archivos de políticas remotas.

## 6. Permisos de Claude Code

Ejemplo de configuración personal propuesta para integrar con el JSON existente (no sobrescribirlo sin revisar). Se debe comprobar la compatibilidad con la versión instalada y las políticas administradas.

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "defaultMode": "plan",
    "disableBypassPermissionsMode": "disable",
    "allow": [],
    "ask": ["Bash", "Edit", "Write", "WebFetch", "WebSearch"],
    "deny": [
      "Read(**/.env)",
      "Read(**/.env.*)",
      "Read(**/secrets/**)",
      "Read(**/*.tfstate)",
      "Read(**/*.tfstate.*)",
      "Read(**/*.tfvars)",
      "Read(**/*.tfplan)",
      "Read(**/*.pem)",
      "Read(**/*.key)",
      "Read(~/.ssh/**)",
      "Read(~/.azure/**)",
      "Read(~/.aws/**)",
      "Read(~/.kube/**)",
      "Read(//mnt/c/**)",
      "Edit(//mnt/c/**)",
      "Bash(terraform apply *)",
      "Bash(terraform destroy *)",
      "Bash(git push *)",
      "Bash(az *)",
      "Bash(kubectl *)",
      "Bash(sudo *)",
      "Bash(powershell.exe *)",
      "Bash(cmd.exe *)",
      "Bash(wsl.exe *)"
    ]
  }
}
```

- `plan`: comenzar en modo de planificación.
- `ask`: solicitar aprobación humana para herramientas indicadas.
- `deny`: bloquear las operaciones que coincidan con las reglas.
- `disableBypassPermissionsMode`: desactivar el modo bypass, sujeto a compatibilidad y aplicación efectiva.

> [!WARNING]
> Los bloqueos de Azure CLI, kubectl, git push y Terraform apply son medidas conservadoras propuestas, incluso en desarrollo. Las reglas no cubren todos los mecanismos equivalentes de acceso o ejecución. Una lista `allow` vacía no elimina necesariamente permisos de otros ámbitos.

## 7. Sandbox en WSL2

Comprobar el entorno y las dependencias:

```bash
wsl.exe --list --verbose
command -v bwrap
command -v socat
```

Si faltan y está autorizado por IT:

```bash
sudo apt update
sudo apt install -y bubblewrap socat
```

| Paquete | Función |
|---|---|
| bubblewrap | Aislamiento de procesos y sistema de archivos mediante namespaces de Linux. |
| socat | Comunicación con los proxies de red del sandbox. |

Añadir el siguiente bloque al JSON existente:

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "autoAllowBashIfSandboxed": false,
    "allowUnsandboxedCommands": false,
    "filesystem": {
      "denyRead": ["/mnt/c", "~/.ssh", "~/.azure", "~/.aws", "~/.kube"],
      "denyWrite": ["/mnt/c", "/etc/claude-code"]
    }
  }
}
```

Se propone trabajar en `~/repos/` o `~/projects/` en lugar de `/mnt/c/`. Si existen otras unidades Windows montadas, también deben evaluarse. Las restricciones del sandbox se aplican a los procesos aislados, no necesariamente a todas las herramientas de Claude. Instalar los paquetes por sí solo no activa el sandbox.

## 8. Hooks y CLAUDE.md

Se propuso un hook `PreToolUse` en `~/.claude/hooks/security_guard.py` para detectar comandos que accedan a secretos o ejecuten operaciones prohibidas. Un código de salida 2 bloquea la acción en el flujo de hooks descrito.

El hook debe registrarse en `settings.json`, protegerse frente a modificaciones y probarse. Un filtro basado en expresiones regulares no garantiza protección frente a scripts, rutas indirectas, variables o intérpretes alternativos. No se ha confirmado su instalación.

El fichero `~/.claude/CLAUDE.md` debe recoger las reglas de uso autorizado, supervisión humana, protección de credenciales, prohibición de acceso a producción, integraciones aprobadas y comunicación de incidentes. Es una instrucción al modelo, no una barrera de seguridad.

## 9. Diagnóstico y validación

Desde WSL:

```bash
claude --version
claude doctor
claude mcp list
python3 -m json.tool ~/.claude/settings.json
```

| Comando | Función |
|---|---|
| `claude doctor` | Diagnosticar instalación, entorno y configuración. |
| `claude mcp list` | Enumerar servidores MCP y comprobar su estado; puede intentar conectarse a ellos. |
| `python3 -m json.tool` | Validar sintaxis JSON, no la validez semántica de los ajustes. |

Dentro de Claude Code:

```text
/status
/permissions
/sandbox
/hooks
/mcp
```

Revisar las fuentes de configuración y realizar pruebas exclusivamente con datos ficticios.

## 10. Checklist de implementación

- [x] Identificar versión de Claude Code: 2.1.325.
- [x] Identificar configuración local y archivos de políticas remotas.
- [ ] Revisar contenido de políticas efectivas y permisos existentes.
- [ ] Confirmar WSL2 y autorización de IT para instalar dependencias.
- [ ] Validar e integrar settings.json sin perder configuración existente.
- [ ] Comprobar sandbox y dependencias.
- [ ] Configurar y probar hooks y CLAUDE.md.
- [ ] Revisar MCP y plugins autorizados.
- [ ] Probar bloqueos con .env y estados Terraform ficticios.
- [ ] Verificar aprobación individual de comandos, cambios y red.
- [ ] Confirmar ausencia de credenciales y acceso a producción.
- [ ] Solicitar centralización de guardrails a IT Security si procede.

## 11. Controles corporativos adicionales

Para Azure Landing Zones, mantener la autorización fuera de Claude: Azure RBAC, Entra ID PIM, Azure DevOps Branch Policies, revisión de PR, aprobaciones de despliegue y Service Connections OIDC. Preferir un entorno aislado sin credenciales de producción.

La ausencia de SCIM, auditoría de aplicación y retención configurable de Claude Team no se resuelve con ajustes locales. Requiere procedimientos corporativos de offboarding, borrado de conversaciones y controles compensatorios. Según la guía, el contenido eliminado se conserva durante 30 días y Anthropic no puede utilizar los datos de TU_EMPRESA para entrenamiento, aunque conserva derechos de auditoría.

## 12. Referencias

- TU_EMPRESA: *Anthropic Claude Team — User Guide and Terms of Use*, v1.0, secciones 3, 5 y 8.
- [Claude Code — Settings](https://code.claude.com/docs/en/settings)
- [Claude Code — Permissions](https://code.claude.com/docs/en/permissions)
- [Claude Code — Sandbox](https://code.claude.com/docs/en/sandboxing)
- [Claude Code — Hooks](https://code.claude.com/docs/en/hooks)
- [Claude Code — MCP](https://code.claude.com/docs/en/mcp)

> [!NOTE]
> Nota basada en la conversación y en la guía interna. No constituye una certificación de cumplimiento ni una validación de la configuración real. Los ejemplos deben contrastarse con la versión instalada y con Group AI antes de aplicarlos.
