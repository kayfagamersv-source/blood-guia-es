# Anexo · Blood en español (referencia rápida)

Este anexo está pensado para **copiarse o enlazarse desde otros repositorios, cursos, notas o documentación** que quieran incluir Blood en español sin duplicar la guía completa.

- **Guía completa:** <https://github.com/kayfagamersv-source/blood-guia-es>
- **Sitio web (mejor lectura):** <https://kayfagamersv-source.github.io/blood-guia-es/>
- **Ruta de aprendizaje:** <https://github.com/kayfagamersv-source/blood-guia-es/blob/main/RUTA.md>
- **Proyecto práctico (CLI de tareas):** <https://github.com/kayfagamersv-source/blood-guia-es/blob/main/docs/10-proyecto-tareas.md>
- **Repositorio oficial de Blood:** <https://github.com/anomalyco/blood>
- **Versión de referencia:** Blood `0.0.26` (pre-alpha, sin compatibilidad hacia atrás antes de 1.0; cripto/TLS sin auditar).

## Cómo enlazarlo como anexo

Pega este bloque en el README o la documentación de tu proyecto:

```markdown
## Anexo: Blood en español

Guía práctica de Blood (instalación, lenguaje, testing y recetas) en español,
con ejemplos verificados: https://github.com/kayfagamersv-source/blood-guia-es
Léela en línea: https://kayfagamersv-source.github.io/blood-guia-es/

- Ruta de aprendizaje paso a paso: https://github.com/kayfagamersv-source/blood-guia-es/blob/main/RUTA.md
- Proyecto práctico (CLI de tareas): https://github.com/kayfagamersv-source/blood-guia-es/blob/main/docs/10-proyecto-tareas.md
- Referencia rápida: https://github.com/kayfagamersv-source/blood-guia-es/blob/main/ANEXO.md
- Proyecto oficial: https://github.com/anomalyco/blood
```

## Instalación en una línea

```sh
# macOS 15+ (Apple Silicon) y Linux x86-64/arm64
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

```powershell
# Windows 10/11 x86-64 (experimental)
# Requiere LLVM (clang + lld-link), MSVC C++ Build Tools y Windows SDK.
Invoke-WebRequest -UseBasicParsing `
  -Uri "https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.ps1" `
  -OutFile "$env:TEMP\blood-install.ps1"
powershell -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\blood-install.ps1" -Version latest
blood --version
```

## Chuleta de sintaxis

| Escribe | No escribas |
|---|---|
| `pub` / `priv` en ítems y campos | ítems nuevos sin visibilidad |
| `@derive(Copy)`, `linear struct` | `copy struct` |
| `let i: u64 = 0` (mutable por defecto) | `let mut` |
| `loop (i: u64 = 0) { ... continue(i + 1) }` | `recur(...)` |
| `provide { std.sys.MemFs } { ... }` | `region { ... }` |
| `s.len()`, `v.len()`, `m.len()` | `s.len` |
| `.Some(x)`, `.None`, `.Ok(x)`, `.Err(e)` | `Option.Some { value: x }` |
| `f()?`, `f() ?? valor`, `try { f()? } catch { E { .. } => v }` | `match (try f())` |
| `f(mut x)`, `f(move x)` (en la llamada) | `f(x)` con parámetros `mut`/`move` |
| `fn f(x: T) -> U needs { S } fails { E }` | `needs`/`fails` antes de `-> U` |
| `if x is .Some(v)`, `let .Some(v) = x else { ... }` | `match` de dos ramas para todo |
| `std.u64.MAX`, `fail .BadInput` | `u64::MAX`, `fail MyError.BadInput` |
| `'a'`, `'\n'`, `x + 1`, `[]`, `Vec.filled(n, 0)` | `10u8`, `13u8`, `[0; n]`, `Vec.new<T>()` |
| `x.to_u64()`, `"hi $nombre (${u.edad + 1})"` | `as`, `"$u.edad"`, `+` en `str` |
| `for i in 0..n`, `1..=n` | binder tipado o patrón de rango |
| `xs.filter { x => x.ok }`, `A -> B` | `\|x\|`, `\|A\| -> B` |

## Comandos esenciales

| Comando | Para qué |
|---|---|
| `blood new NOMBRE` | Crear un paquete |
| `blood check` | Comprobar tipos, ownership, efectos y fallos |
| `blood test` | Ejecutar tests (añade `--engine vm` si no tienes Clang) |
| `blood run` | Compilar y ejecutar el `entry` |
| `blood build ENTRY -o salida` | Generar ejecutable (`--release` para optimizar) |
| `blood lint` | Lints de sonoridad, estilo y código muerto |
| `blood guide [tema]` | Documentación integrada (`language`, `std`, `testing`, `packages`, `traps`…) |
| `blood map --sig 'std.*json*'` | Descubrir firmas de la stdlib o de un paquete |
| `blood show SYM --docs` | Ver documentación y firma de un símbolo |
| `blood pkg add NOMBRE --dry-run` | Previsualizar una dependencia oficial |
| `blood profile ENTRY` / `blood bench` | Medir rendimiento |

## Errores y servicios en 30 segundos

```blood
// Fallos explícitos en la firma; ? propaga, ?? da un valor por defecto.
pub fn validar(edad: u64) -> u64 fails { Limite } {
    if edad > 120 { fail Limite { max: 120 } }
    edad
}

// Los servicios que usa una función se declaran en needs.
pub fn leer() -> str needs { std.sys.Fs } {
    std.sys.Fs.read_text("datos.txt") ?? ""
}

// Los tests sustituyen servicios reales por capas en memoria.
test "leer sin tocar el disco" {
    provide { std.sys.MemFs } {
        std.sys.write_text("datos.txt", "hola")?
        assert leer() == "hola"
    }
}

// Property test: se ejecuta con varias semillas y encoge el fallo.
test "páginas suficientes" (seed: u64, mut random: std.Tape) {
    let filas = random.pick(1000)
    assert ((filas + 24) / 25) * 25 >= filas
}

// Concurrencia estructurada y determinista en tests.
test "race" {
    provide { std.tasks.Tasks.Deterministic } {
        let origen = race {
            { std.tasks.sleep(std.time.millis(40))?; "primaria" },
            { std.tasks.sleep(std.time.millis(10))?; "réplica" },
        }
        assert origen == "réplica"
    }
}
```

- `Option<T>`: `.Some(v)` / `.None`; `Result<T, E>`: `.Ok(v)` / `.Err(e)`.
- `?` propaga el fallo; `??` sustituye cualquier fallo o `.None`; `try { ... } catch { ... }` captura fallos concretos.
- `main` puede devolver `()` o `u8`; los fallos no capturados salen con código 1.
- `//` y `///` son los únicos comentarios (`/* */` se rechaza); una sentencia por línea.

## Ejecutar los ejemplos de la guía

```powershell
git clone https://github.com/kayfagamersv-source/blood-guia-es
cd blood-guia-es\ejemplos\guia
blood check
blood test
blood lint
blood run
```

Resultado esperado con Blood `0.0.26`: `ok: check`, 19 tests pasados, `ok: 0 lint findings` y una demo por pantalla.

## Más recursos

| Recurso | Enlace |
|---|---|
| Guía completa en español | <https://github.com/kayfagamersv-source/blood-guia-es> |
| Sitio web (mejor lectura) | <https://kayfagamersv-source.github.io/blood-guia-es/> |
| Ruta de aprendizaje | [`RUTA.md`](RUTA.md) |
| Proyecto práctico: CLI de tareas | [`docs/10-proyecto-tareas.md`](docs/10-proyecto-tareas.md) |
| Novedades y actualizaciones | [`docs/09-novedades.md`](docs/09-novedades.md) |
| Glosario y preguntas frecuentes | [`docs/11-glosario-y-faq.md`](docs/11-glosario-y-faq.md) |
| Blood oficial | <https://github.com/anomalyco/blood> |
| Web oficial | <https://blood-lang.org> |
| Changelog oficial | <https://blood-lang.org/changelog> |
| Skill para agentes | <https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md> |
| Issues (reportes e ideas) | <https://github.com/anomalyco/blood/issues> |

## Licencia

Anexo y guía: MIT (ver [`LICENSE`](LICENSE)). Blood es un proyecto de *anomalyco* bajo licencia MIT; esta guía es una contribución independiente de comunidad.
