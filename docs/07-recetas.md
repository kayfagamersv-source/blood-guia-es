# 07 · Recetas

Patrones listos para copiar. Todo el código de esta página está en [`ejemplos/guia/`](../ejemplos/guia/) y [`ejemplos/cli/`](../ejemplos/cli/) y se comprueba con `blood check`, `blood test` y `blood lint`.

## 1. CLI que lee un archivo o stdin

Paquete completo en [`ejemplos/cli/main.blood`](../ejemplos/cli/main.blood):

```blood
namespace cli_ejemplo

pub fn main() fails { std.sys.IoError, Malformed } {
    provide { std.sys.Host } {
        let a = std.os.args()
        let s = if a.len() > 0 {
            std.sys.Fs.read_text(a[0])?
        } else {
            std.sys.Stdio.read_all_bytes(std.u64.MAX)?.to_str()?
        }
        std.sys.Stdio.write_out(s)?
    }
}
```

Puntos clave:

- `provide { std.sys.Host }` conecta los servicios reales del sistema en un `main` de paquete raíz; `std.os.args()` necesita `std.sys.Env` (incluido en `Host`).
- **`std.os.args()[0]` es el primer argumento del programa**, no el nombre del ejecutable.
- `std.sys.Host` no incluye `std.os.Libc` (llamadas C directas) ni `std.tasks.*`; para eso se declaran aparte.
- `main` puede devolver `()` o un `u8` como código de salida; los fallos no capturados salen con código 1.

Probado en Windows:

```powershell
cd ejemplos\cli
blood run -- package.blood              # lee el archivo indicado
cmd /c "echo hola desde stdin | blood run"   # sin argumentos: lee stdin
blood build cli_ejemplo.main -o cli.exe
.\cli.exe package.blood
```

## 2. Leer configuración JSON con valor por defecto

```blood
@derive(Copy, std.Json, Eq, std.Show)
pub struct Config {
    pub pagina: u64
}

pub fn leer_pagina() -> u64 needs { std.sys.Fs } {
    let texto = std.sys.Fs.read_text("config.json") ?? ""
    let cfg = std.json.decode<Config>(texto) ?? Config { pagina: 25 }
    cfg.pagina
}
```

- Si el archivo no existe (`read_text` falla `IoError`) o el JSON es inválido (`std.json.Bad`), `??` aplica el valor por defecto.
- Si quieres distinguir «no existe» de «JSON roto», usa `try`/`catch` en vez de `??`.

Test con sistema de archivos en memoria:

```blood
test "config.json en MemFs, con valor por defecto" {
    provide { std.sys.MemFs } {
        assert leer_pagina() == 25
        std.sys.write_text("config.json", "{\"pagina\": 100}")?
        assert leer_pagina() == 100
        std.sys.write_text("config.json", "roto")?
        assert leer_pagina() == 25
    }
}
```

## 3. Contar y ordenar palabras

```blood
pub fn contar_palabras(texto: str) -> Vec<(str, u64)> {
    let m = guia.colecciones.frecuencias(texto.trim().split(" "))
    let salida: Vec<(str, u64)> = []
    for k in m.keys_view() {
        salida.push((k.clone(), m.lookup(k) ?? 0))
    }
    salida.sort_by { a, b => b.1.cmp(a.1) }
    salida
}
```

- `Map.lookup(k)` devuelve `Option<V>`; `m.keys_view()` presta las claves, por eso `k.clone()` al guardarlas en otro sitio.
- Los elementos de `salida` son tuplas `(str, u64)`; se accede con `.0` y `.1`.
- `sort_by { a, b => ... }` debe devolver un `Ordering` (`.cmp` lo da).

## 4. Probar servicios del sistema sin tocar el sistema real

```blood
test "stdio capturado, reloj y entorno de prueba" {
    provide { std.sys.Stdio.Capture, std.sys.Clock.Test, std.sys.Env.Test } {
        assert std.sys.Stdio.Capture.stdout_text()? == ""
        std.sys.Stdio.write_out("hola")?
        assert std.sys.Stdio.Capture.stdout_text()? == "hola"
        assert std.sys.Clock.Test.reading() == 0
        std.sys.Clock.Test.advance(std.time.nanos(5))
        assert std.sys.Clock.now() == 5
        std.sys.Env.Test.set("MODO", "test")
        assert (std.sys.Env.var("MODO") ?? "") == "test"
    }
}
```

- Cada bloque `provide` arranca con estado limpio: stdout vacío, reloj en 0, entorno vacío.
- Escribe en `stdout` con `std.sys.Stdio.write_out(s)?`, en `stderr` con `std.sys.Stdio.eprintln(s)`, y lee entrada con `std.sys.Stdio.read_in(mut bytes)` (0 = EOF).
- `std.sys.Stdio.write_out` acepta `[u8]`; un literal o `str` se convierte solo.

## 5. Property test que encoge el fallo

```blood
pub fn paginas(filas: u64) -> u64 {
    (filas + 24) / 25
}

test "todas las filas caben en las páginas" (seed: u64, mut random: std.Tape) {
    let filas = random.pick(1000)
    assert paginas(filas) * 25 >= filas
}
```

- Si cambias la fórmula a `filas / 25` (redondeo hacia abajo), el test falla, encoge la entrada a `filas = 1` y muestra un token de reproducción:

```powershell
blood test --replay bt1_...
blood test --seeds 0:100
blood test --fuzz 100
```

- Para propiedades más ricas usa el paquete oficial `verify` (`verify.property`, `verify.compare`, `Model`). Añádelo como dependencia de test con `blood pkg add verify --test` y mira `blood guide testing`.

## 6. Concurrencia con `race` y `all`

```blood
test "la réplica más rápida responde primero" {
    provide { std.tasks.Tasks.Deterministic } {
        let origen = race {
            { std.tasks.sleep(std.time.millis(40))?; "primaria" },
            { std.tasks.sleep(std.time.millis(10))?; "réplica" },
        }
        assert origen == "réplica"
    }
}
```

- `race` cancela y espera a los perdedores; `all` une resultados en una tupla; `race_ok` gana con el primer éxito.
- Con `Tasks.Deterministic` los tests son reproducibles y el `sleep` es tiempo virtual.
- En producción/nativo, `std.tasks.PoolTasks` reparte trabajo entre núcleos (`par_map`, `par_for`).

## 7. Compilar, optimizar y empaquetar

```powershell
# Ejecutable de release
blood build guia.main -o guia.exe --release

# Desarrollo con símbolos
blood build guia.main -o guia-dev.exe --dev --symbols

# IR de LLVM (para inspeccionar o toolchains externas)
blood build guia.main --emit ir -o guia.ir

# Biblioteca dinámica con cabecera C
blood build mi_lib --emit cdylib --emit-header mi_lib.h -o mi_lib.dll

# Tests en release
blood test --release
```

- `blood build` acepta `--opt 0|1|2|3|s|z`, `--lto off|thin|full`, `--pgo off|generate|use=PATH`, `--target TRIPLE` y `--emit exe|dylib|cdylib|staticlib|ir`.
- En Windows se enlaza con `lld-link.exe` contra la UCRT. Los `.exe` llevan manifiesto UTF-8 y escala por monitor.
- Para WebAssembly hace falta `wasm-ld` (viene con LLVM) y un `--target` wasm; consulta `blood guide ffi` y `docs/targets.md` del repositorio oficial.

## 8. Añadir una dependencia oficial

```powershell
blood pkg search regex
blood pkg add regex --dry-run    # muestra el Dep y los Grant que añadiría
blood pkg add regex              # edita package.blood y package.lock
blood pkg why regex              # cadena de dependencias
blood pkg update                 # actualiza según las etiquetas de tu compilador
```

- `blood pkg add` imprime los `Grant` necesarios si el paquete usa servicios del anfitrión; añádelos a `package.blood` (o usa `--caps` para limitar la dependencia).
- `blood pkg add github:owner/repo@v1.0.0` añade un paquete de Git; `--path` elige una subcarpeta.
- No hay registro central: los paquetes oficiales se publican con una etiqueta `vX.Y.Z` en Git.

## 9. Explorar un código que no conoces

```powershell
blood map                     # árbol del workspace, deps y puntos calientes
blood map --sig               # firmas públicas
blood map --sig 'std.*json*'  # firmas que coinciden con un glob
blood show std.json.encode --docs
blood show mi_app.sumar --callers
blood guide language
```

- `blood map --sig 'std.*<patrón>*'` es la forma más rápida de descubrir qué ofrece `std` o un paquete añadido.
- `blood show --expanded` y `--docs` muestran detalles y documentación de un símbolo.

## Siguiente paso

[08 · Trampas y recursos](08-trampas-y-recursos.md).
