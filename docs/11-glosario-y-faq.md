# 11 · Glosario y preguntas frecuentes

## Glosario

| Término | Qué significa en Blood |
|---|---|
| **Affine** | Tipo que no es `Copy`: se mueve (deja de usarse el original) o se clona con `.clone()`. `str`, `Vec<T>` y casi todo lo que asigna memoria son affine. |
| **`@derive(...)`** | Atributo que genera implementaciones: `Copy`, `Eq`, `Ord`, `Hash`, `Show`, `Json`, `Default`, `std.Hash`, `std.SoA`… |
| **Borrow / préstamo** | Un parámetro normal se presta para lectura; el llamador conserva la propiedad. |
| **`mut`** | Préstamo exclusivo para modificar. Se escribe en la firma (`mut x: T`) y en la llamada (`f(mut x)`). En métodos como `v.push(x)`, el receptor ya lo aporta. |
| **`move`** | Transferencia de propiedad. También en firma y llamada (`f(move x)`). `for x in move xs` consume el contenedor. |
| **`view T`** | Vista de solo lectura que no se posee. `first()`/`last()` y `get_view()` devuelven vistas; para quedarte con el valor usa `.to_owned()` o `.clone()`. Los `str` se pasan como `view str`. |
| **`linear`** | Tipo que debe consumirse exactamente una vez (p. ej. `std.os.Fd` o `Task`). Se declara `linear struct`/`linear enum`; si no quieres que un struct copiable sea `Copy`, `blood lint` sugiere `linear struct`. |
| **Servicio / efecto** | Operación que sale del programa (archivos, reloj, red, entorno, stdio…). Se declara en `needs { ... }`. |
| **`provide`** | Conecta implementaciones de servicios: reales (`std.sys.Host`) o de prueba (`MemFs`, `Clock.Test`, `Tasks.Deterministic`…). Se usa en `main` y en tests. |
| **`layer`** | Implementación de un servicio. `std.sys.MemFs` es una capa de `std.sys.Fs`; puedes escribir las tuyas con `layer MiServicio.Mock: MiServicio`. |
| **Fallo (`fails`)** | Error tipado que una función declara en su firma: `fails { E }`. Se lanza con `fail`, se propaga con `?`, se sustituye con `??` y se captura con `try`/`catch`. |
| **Trap** | Aborto no recuperable (por ejemplo, índice fuera de rango o `s[a..b]` con límites UTF-8 inválidos). No ejecuta `defer` ni se captura con `try`/`catch`. |
| **`Option<T>`** | `.Some(v)` o `.None`. Se desarrolla con `if x is .Some(v)`, `let .Some(v) = x else { ... }`, `match` o `?? valor`. |
| **`Result<T, E>`** | `.Ok(v)` o `.Err(e)`. Tiene `.is_ok()`, `.is_err()`, `.ok()`, `.err()`; `?` hace *early return* con `.Err(e)`. |
| **`namespace`** | Nombre del módulo de un archivo. No hay `import`: llamas por la ruta completa (`guia.basicos.sumar`). |
| **`entry`** | `pub fn main()` que ejecuta `blood run`; se declara en `package.blood`. |
| **Property test** | Test con parámetros `(seed: u64, mut random: std.Tape)`: se ejecuta con varias semillas y, si falla, encoge (*shrink*) la entrada y ofrece un token `--replay`. |
| **`std.Tape`** | Generador determinista que recibe un property test (`random.pick(n)`, etc.). |
| **`--engine vm` / `native`** | `vm` interpreta BIR (sin Clang; soporta fibras, `--fuzz`, `--trace`); `native` compila con LLVM (por defecto). |
| **Caché (`--db`)** | Base de datos de usuario con resultados de análisis y tests (`~/.cache/blood` o `%LOCALAPPDATA%\blood\cache`). Por eso `check` y `test` son incrementales. |
| **`UPGRADE.md` / `api-diff.txt`** | Notas de migración y diferencias de API de cada release; se incluyen en los assets y en la instalación local. |
| **`std.sys.Host`** | Capa que conecta todos los servicios reales del anfitrión; se usa en el `main` del paquete raíz. |
| **`NonEmptyVec<T>`** | Vector que siempre tiene al menos un elemento (nuevo en v0.0.26). |

## Preguntas frecuentes

### ¿Esta guía es oficial?

No. Es una guía de comunidad publicada en [`kayfagamersv-source/blood-guia-es`](https://github.com/kayfagamersv-source/blood-guia-es), independiente de *anomalyco*. La documentación oficial ([repositorio](https://github.com/anomalyco/blood), [web](https://blood-lang.org), [changelog](https://blood-lang.org/changelog)) es la fuente de verdad. Esta guía existe para que los hispanohablantes tengan una opción en su idioma.

### ¿Blood está listo para producción?

No. Está en **pre-alpha temprana**: no hay compatibilidad hacia atrás antes de 1.0, la criptografía y TLS no están auditados y el chequeador de ownership tiene huecos conocidos (ver `SECURITY.md` del repositorio oficial). Úsalo para aprender, experimentar y crear herramientas pequeñas.

### ¿En qué se diferencia de Rust, Go o Zig?

- **Sin GC y sin *lifetimes*:** la seguridad de memoria se basa en préstamos (`mut`/`move`) que se escriben también en la llamada. Es más verboso en las llamadas, pero no hay anotaciones de vida.
- **Efectos y fallos en la firma:** `needs { ... }` y `fails { ... }` hacen explícito lo que una función toca y cómo puede fallar; los tests sustituyen servicios por capas en memoria.
- **Testing de primera clase:** property tests con shrinking, `verify` (model checking) y concurrencia estructurada (`race`, `all`, `fork`) vienen en la stdlib o en paquetes oficiales.
- **Baterías incluidas:** HTTP, SQL, JSON/YAML/TOML, compresión, regex, UI… en el mismo repositorio. Compila a nativo y WebAssembly.
- **Límites actuales:** ecosistema joven, sin *trait objects* (`dyn`), closures que no capturan estado guardado, `Map`/`Set` no resistentes a ataques de hash (usa `std.SecureMap`), Windows experimental y muchos cambios entre versiones.

### ¿Por qué `let` no necesita `mut`?

Porque en Blood las variables locales ya son mutables; `mut` solo se escribe en parámetros y llamadas para indicar préstamo exclusivo. `let mut x = 0` es un error de sintaxis (`old_syntax`).

### ¿Por qué no hay `import`?

Cada archivo declara un `namespace`; para usar algo de otro archivo llamas a su ruta cualificada (`guia.basicos.sumar`). La visibilidad se controla con `pub` y `priv`. Los paquetes se declaran en `package.blood` y se añaden con `blood pkg add`.

### ¿Cómo pruebo código que toca archivos, reloj o entorno?

Declara el servicio en `needs` y sustitúyelo en el test con `provide`:

```blood
test "sin tocar el disco" {
    provide { std.sys.MemFs, std.sys.Clock.Test, std.sys.Stdio.Capture } {
        std.sys.write_text("datos.txt", "hola")?
        assert std.sys.Fs.read_text("datos.txt")? == "hola"
    }
}
```

Capas útiles: `MemFs`, `Clock.Test`/`Clock.Fixed`, `Env.Test`, `Stdio.Capture`/`Stdio.Null`, `Random.Fixed`, `Process.Test` y `Tasks.Deterministic`. Ver [04](04-errores-y-efectos.md) y [06](06-testing-y-concurrencia.md).

### ¿Cómo hago una CLI?

Usa `std.os.args()` dentro de un `main` con `provide { std.sys.Host }`. El primer argumento del programa es `args()[0]` (no el nombre del ejecutable). Tienes un ejemplo completo en [10 · Proyecto práctico](10-proyecto-tareas.md) y otro más corto en [07 · Recetas](07-recetas.md).

### ¿Cómo añado un paquete?

```powershell
blood pkg search regex          # buscar en el catálogo local
blood pkg add regex --dry-run   # ver qué cambios haría
blood pkg add regex             # añadir a package.blood y package.lock
```

No hay un registro central: los paquetes oficiales viven en el repositorio de Blood (`pkg/`) y se fijan a la etiqueta de tu versión. `blood pkg add github:owner/repo@v1.0.0` añade paquetes de Git. Revisa los `Grant`/`caps` que imprime: limitan qué servicios puede usar cada dependencia. Ver [05](05-datos-y-stdlib.md) y [07](07-recetas.md).

### ¿Cómo actualizo Blood y mis proyectos?

En macOS/Linux: `blood update`, `blood pkg update` y `blood rewrite --to X --from Y` (previsualiza y luego `--apply`). En Windows: vuelve a ejecutar el instalador oficial y aplica a mano lo que indique `UPGRADE.md`/`api-diff.txt`. Todo el flujo está en [09 · Novedades y actualizaciones](09-novedades.md).

### ¿Puedo usar Blood en Windows?

Sí, aunque es **experimental** en la serie 0.x. Esta guía se verificó en Windows 11 x64 con Blood 0.0.26, LLVM 23.1.7 (Clang + `lld-link`), MSVC Build Tools 14.44 y Windows SDK 10.0.26100. La UI de escritorio y algunas suites no se han vuelto a probar en Windows desde la reescritura del store. Si no tienes Clang, `blood test --engine vm` funciona sin él.

### ¿Dónde reporto un fallo?

- **De Blood:** reduce un caso mínimo y ábrelo en <https://github.com/anomalyco/blood/issues> con tu versión (`blood --version`) y tu sistema. El repositorio oficial no acepta *pull requests* externos, pero sí issues.
- **De esta guía o sus ejemplos:** abre un issue en <https://github.com/kayfagamersv-source/blood-guia-es/issues> o envía un PR (ver [`CONTRIBUTING.md`](../CONTRIBUTING.md)).

### ¿Puedo usar los ejemplos en mis proyectos, clases o cursos?

Sí: la guía y los ejemplos son MIT (ver [`LICENSE`](../LICENSE)). Si te sirve, enlaza este repositorio; en [`ANEXO.md`](../ANEXO.md) tienes un bloque listo para copiar como anexo.

### ¿Por qué no hay una versión en inglés?

La documentación oficial de Blood ya está en inglés. Esta guía es la opción en español; si quieres ayudar a traducirla o mejorarla, las contribuciones son bienvenidas.

### ¿Cómo apoyo al creador de Blood?

Pasa por <https://github.com/anomalyco/blood>, dale una estrella, comparte la guía, usa Blood en proyectos pequeños y reporta lo que encuentres. Es la mejor forma de ayudar a un proyecto pre-alpha a madurar.
