# 01 · Instalación

Blood es un compilador auto-hospedado que genera código nativo (LLVM) y WebAssembly. Para **escribir y probar** código solo necesitas el binario `blood` y su `std-store`; para **compilar y enlazar ejecutables nativos** necesitas además Clang 16+ (o superior), `lld-link` y las bibliotecas del sistema.

> Estado actual: `v0.0.26` (28 de diciembre de 2026). Windows x86-64 es **experimental**; macOS 15+ (Apple Silicon) y Linux x86-64 / arm64 son las plataformas principales.

## Windows 10/11 x86-64 (experimental)

### 1. Requisitos

| Pieza | Para qué | Cómo se consigue |
|---|---|---|
| Windows 10/11 x86-64 | Sistema | — |
| **PowerShell 5.1 o 7** | Instalador y scripts | Ya viene con Windows |
| **Clang 16+ y `lld-link.exe`** | Compilar y enlazar programas Blood | `winget install --id LLVM.LLVM -e` |
| **MSVC C++ Build Tools** | Bibliotecas de importación y runtime | Instalador de Visual Studio (carga «Desarrollo para escritorio con C++») |
| **Windows 10/11 SDK** | Cabeceras y librerías del sistema | Se instala con las Build Tools |

Sin Clang, `blood check`, `blood test --engine vm` y `blood guide` funcionan, pero `blood test` nativo, `blood run` y `blood build` fallan al enlazar (`clang: program not executable`).

### 2. Instalar Blood

Descarga el instalador oficial, inspéccionalo y ejecútalo. Instala en `%LOCALAPPDATA%\Programs\Blood` (sin permisos de administrador) y añade `bin` al `PATH` de usuario:

```powershell
Invoke-WebRequest -UseBasicParsing `
  -Uri "https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.ps1" `
  -OutFile "$env:TEMP\blood-install.ps1"

powershell -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\blood-install.ps1" -Version latest
```

El instalador:

- comprueba el **SHA-256** del ZIP `blood-<versión>-windows-x86_64.zip` contra `SHA256SUMS.txt` antes de extraer;
- ejecuta una prueba de humo de `blood.exe --version`;
- instala `blood.exe`, `std-store` versionado y la *skill* para agentes en `share\blood\skill`;
- añade `%LOCALAPPDATA%\Programs\Blood\bin` al `PATH` de usuario y avisa si falta alguna herramienta.

### 3. Instalar LLVM (Clang + `lld-link`)

```powershell
winget install --id LLVM.LLVM -e --accept-package-agreements --accept-source-agreements
```

Queda en `C:\Program Files\LLVM\bin`. Si el instalador de LLVM no lo añade al `PATH`, agrégalo a tu `PATH` de usuario y abre una terminal nueva. Comprueba:

```powershell
clang --version
lld-link --version
```

### 4. Verificar

Abre una terminal **nueva** y ejecuta:

```powershell
blood --version
# blood 0.0.26 (#2be6ca2d, store vintage #33f2e756)
```

Si `blood` no aparece, cierra y abre la terminal o reinicia la sesión; el `PATH` de usuario se actualiza con un mensaje `WM_SETTINGCHANGE`.

## macOS y Linux

En macOS 15+ (Apple Silicon) y Linux (x86-64 con glibc 2.27+ y CPU Haswell/Zen o superior; arm64 con Graviton2/Raspberry Pi 5 o superior):

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

- Instala `blood` y `std-store` en `~/.blood` (verifica SHA-256 y usa escritura atómica).
- Para **compilar** proyectos hace falta Clang 16+ (`$BLOOD_CC` permite indicar otro `clang`).
- `blood update` instala la última versión en macOS/Linux. En Windows hay que volver a ejecutar el instalador.
- La caché vive en `~/.cache/blood` (`%LOCALAPPDATA%\blood\cache` en Windows).

## Editor y *skill* para agentes

- **LSP:** `blood lsp` implementa el servidor de lenguaje. En el repositorio oficial hay extensiones para VS Code, Zed, Neovim y Sublime Text en [`editors/`](https://github.com/anomalyco/blood/tree/dev/editors).
- **Skill de agente:** el instalador de Windows ya deja una copia en `%LOCALAPPDATA%\Programs\Blood\share\blood\skill`. Este repositorio la tiene instalada para OpenCode en `.agents/skills/blood/` (con `SKILL.md`, `references/` y `examples/`). Un agente con esa skill puede escribir y probar Blood sin adivinar sintaxis.
- **Guías sin conexión:** `blood guide list` muestra todos los temas (`language`, `effects`, `testing`, `packages`, `concurrency`, `ui`, `perf`, `ffi`, `traps`, `upgrading`…). `blood guide std` imprime la chuleta de firmas de la biblioteca estándar.

## Problemas frecuentes

| Síntoma | Causa y solución |
|---|---|
| `clang: error: unable to execute command: program not executable` | Falta `clang.exe` o `lld-link.exe` en el `PATH`. Instala LLVM y abre una terminal nueva. |
| `blood: command not found` | El `PATH` de usuario no se ha recargado. Abre terminal nueva o añade `%LOCALAPPDATA%\Programs\Blood\bin` (Windows) / `~/.blood/bin` (Unix). |
| `blood test` sin Clang | Usa `blood test --engine vm` (intérprete) o instala LLVM para el motor nativo. |
| Error de enlace con MSVC | Faltan las Build Tools con la carga de C++ o el Windows SDK. Revisa el instalador de Visual Studio. |
| `blood: instala la versión X.Y.Z` | El proyecto fija una versión en `toolchain` o en `package.blood`. Usa `blood toolchain use X.Y.Z` (macOS/Linux) o instala esa versión en Windows. |
| Quieres borrar la caché | `blood cache prune --dry-run` y luego `blood cache prune` (o `--max-gb N`). |

## Siguiente paso

Continúa con [02 · Primer proyecto](02-primer-proyecto.md).
