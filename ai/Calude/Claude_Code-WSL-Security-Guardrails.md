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
- Se han observado archivos `remote-settings.json`, `policy-limits.json` y sus firmas, lo que sugiere la existencia de políticas remotas. Antes del login, `remote-settings.json` estaba vacío y `policy-limits.json` contenía restricciones almacenadas. La aplicación efectiva de políticas corporativas sigue pendiente de verificar.
- Autenticación Claude Team confirmada mediante `claude auth status` (`loggedIn: true`, `subscriptionType: team`).
- Ejecución actual como `root`; configuración en `/root/.claude`. Se recomienda migrar a un usuario sin privilegios.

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
│   └── security_guard.py     # Referenciado por el hook; pendiente de verificar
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

## 8. Hook de seguridad: `security_guard.py`

### 8.1. Objetivo y alcance

Interceptar los comandos Bash solicitados por Claude Code antes de ejecutarlos y bloquear aquellos que coincidan con patrones de riesgo. El hook complementa las Permission Rules y el sandbox, sin sustituir la aprobación humana.

La guía de TU_EMPRESA (apartados 8.1 y 8.2, página 8 del PDF) recomienda utilizar hooks para impedir accesos a secretos mediante comandos de shell, como `cat .env`. No proporciona un script concreto: `security_guard.py` es una implementación personalizada, no un componente oficial ni homologado por TU_EMPRESA.

| Resultado del hook | Efecto |
|---|---|
| `0` | Continúa la evaluación de permisos; no concede aprobación automática. |
| `2` | Bloquea la acción solicitada. |

### 8.2. Creación del script

Desde WSL Ubuntu:

```bash
python3 --version
mkdir -p ~/.claude/hooks
chmod 700 ~/.claude/hooks
vim ~/.claude/hooks/security_guard.py
```

Contenido completo del script propuesto durante la sesión:

```python
#!/usr/bin/env python3
"""
Claude Code Security Guard
Corporate security baseline for TU_EMPRESA.
"""

import json
import re
import sys

BLOCKED_PATTERNS = [
    # Secrets and credentials
    r"\.env\b",
    r"\.tfstate\b",
    r"\.tfvars\b",
    r"\.tfplan\b",
    r"\.pem\b",
    r"\.key\b",
    r"\.pfx\b",
    r"\.p12\b",
    r"\.credentials\.json\b",
    r"secrets/",
    r"\.ssh/",
    r"\.azure/",
    r"\.aws/",
    r"\.kube/",
    r"/etc/shadow\b",

    # Windows filesystem
    r"/mnt/[a-z](?:/|\b)",

    # Privilege escalation
    r"\bsudo\b",
    r"\bsu\b",

    # Windows interoperability
    r"\bpowershell(?:\.exe)?\b",
    r"\bpwsh(?:\.exe)?\b",
    r"\bcmd\.exe\b",
    r"\bwsl\.exe\b",

    # Cloud and production access
    r"\baz\b",
    r"\bkubectl\b",
    r"\bterraform\s+apply\b",
    r"\bterraform\s+destroy\b",
    r"\bterragrunt\s+apply\b",
    r"\bterragrunt\s+destroy\b",

    # Git publication
    r"\bgit\s+push\b",

    # Guardrail protection
    r"\.claude/(?:settings|hooks)",
    r"/etc/claude-code"
]


def main():
    try:
        payload = json.load(sys.stdin)

        tool_name = payload.get("tool_name", "")
        tool_input = payload.get("tool_input", {})

        if tool_name != "Bash":
            return 0

        command = tool_input.get("command", "")

        if not isinstance(command, str) or not command:
            print(
                "SECURITY GUARD: Invalid command.",
                file=sys.stderr
            )
            return 2

        for pattern in BLOCKED_PATTERNS:
            if re.search(pattern, command, re.IGNORECASE):
                print(
                    "SECURITY GUARD: Command blocked "
                    "by corporate security policy.",
                    file=sys.stderr
                )
                return 2

        return 0

    except Exception:
        print(
            "SECURITY GUARD: Validation failed.",
            file=sys.stderr
        )
        return 2


if __name__ == "__main__":
    sys.exit(main())
```

Asignar permisos al script:

```bash
chmod 700 ~/.claude/hooks/security_guard.py
```

No necesita dependencias Python adicionales ni registra el contenido de los comandos.

### 8.3. Registro del hook en `settings.json`

Procedimiento utilizado como referencia durante la sesión, conservando el resto de la configuración:

```bash
cp ~/.claude/settings.json \
   ~/.claude/settings.json.bak-$(date +%Y%m%d-%H%M%S)

jq '.hooks.PreToolUse += [{
  "matcher": "Bash",
  "hooks": [
    {
      "type": "command",
      "command": "python3 \"$HOME/.claude/hooks/security_guard.py\"",
      "timeout": 10
    }
  ]
}]' ~/.claude/settings.json > ~/.claude/settings.tmp \
&& mv ~/.claude/settings.tmp ~/.claude/settings.json
```

> [!NOTE]
> Ejecutar la incorporación una sola vez: repetir el comando `jq` añade otra entrada al array. En el entorno actual, `$HOME` corresponde a `/root`.

Bloque confirmado en el `settings.json` facilitado por el usuario:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$HOME/.claude/hooks/security_guard.py\"",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

### 8.4. Validación técnica

Comprobar el fichero, la sintaxis y la configuración:

```bash
ls -l ~/.claude/hooks/security_guard.py
python3 -m py_compile ~/.claude/hooks/security_guard.py
jq empty ~/.claude/settings.json
jq '.hooks.PreToolUse' ~/.claude/settings.json
claude doctor
```

Pruebas unitarias manuales (solo se pasan cadenas JSON al script; no se ejecutan los comandos contenidos):

```bash
# Comando ordinario: resultado esperado 0
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"git status"}}' \
  | python3 ~/.claude/hooks/security_guard.py
echo $?

# Acceso a secretos: resultado esperado 2
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"cat .env"}}' \
  | python3 ~/.claude/hooks/security_guard.py
echo $?

# Despliegue: resultado esperado 2
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"terraform apply"}}' \
  | python3 ~/.claude/hooks/security_guard.py
echo $?
```

Dentro de Claude Code, revisar `/hooks`, `/permissions` y `/status`; realizar una prueba de integración en un repositorio de laboratorio con datos ficticios.

### 8.5. Estado y riesgos residuales

- [x] Registro `PreToolUse` confirmado en el JSON compartido.
- [ ] Verificar que el script instalado coincide con el contenido anterior.
- [ ] Validar códigos de salida y funcionamiento efectivo dentro de Claude Code.
- [ ] Revisar y aprobar el hook con IT Security / Group AI si procede.

> [!WARNING]
> El filtro por expresiones regulares no constituye una frontera de seguridad: puede generar falsos positivos y no cubre todos los accesos indirectos, scripts, rutas dinámicas ni herramientas distintas de Bash. Los bloqueos completos de Azure CLI, Git Push y `/mnt/c` son decisiones adicionales de hardening, no requisitos literales del PDF. El script y el JSON locales pueden ser modificados por el usuario; ejecutar Claude como root aumenta el riesgo. Mantener el aislamiento, el mínimo privilegio y los controles corporativos externos.

### 8.6. Instrucciones de proyecto (`CLAUDE.md`)

El fichero `~/.claude/CLAUDE.md` debe recoger las reglas de uso autorizado, supervisión humana, protección de credenciales, prohibición de acceso a producción, integraciones aprobadas y comunicación de incidentes. Es una instrucción al modelo, no una barrera de seguridad. Su creación sigue pendiente de confirmación.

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
- [x] Registrar el hook PreToolUse en settings.json.
- [ ] Verificar el script security_guard.py y probar el hook.
- [ ] Configurar CLAUDE.md.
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

