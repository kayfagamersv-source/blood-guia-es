# 09 · Novedades y actualizaciones

Blood cambia rápido: está en **pre-alpha** y no hay compatibilidad hacia atrás antes de 1.0. Esta página explica cómo leer las novedades oficiales, qué trajo la versión `0.0.26` (la que usa esta guía) y cómo actualizar tu copia sin sorpresas.

- **Changelog oficial:** <https://blood-lang.org/changelog>
- **GitHub Releases:** <https://github.com/anomalyco/blood/releases>
- **Notas de migración:** `UPGRADE.md` y `api-diff.txt` (en los archivos de cada release y en tu instalación local)

El código de esta página está en [`ejemplos/guia/novedades.blood`](../ejemplos/guia/novedades.blood) y se ejecuta con `blood test`.

## Qué muestra el changelog oficial

A fecha de diciembre de 2026, la página lista **8 versiones** (`v0.0.19` a `v0.0.26`). Cada una incluye:

| Sección | Qué encuentras |
|---|---|
| Cabecera | Versión, commit, plataformas (macOS arm64, Linux x86-64, Linux arm64 y **Windows x86-64 experimental**), enlaces a release, compare y checksums |
| Highlights | Lo más visible de la versión |
| Breaking | Cambios que rompen compatibilidad (si los hay) |
| Upgrade | Pasos concretos: actualizar deps, `blood rewrite --to X --from Y`, revisar `api-diff.txt` |
| Assets | `blood-<versión>-<plataforma>.*`, `UPGRADE.md`, `api-diff.txt`, `api-sigs.tar.gz`, `SHA256SUMS.txt` con su **SHA-256** |

Todas las versiones repiten la misma advertencia: pre-alpha sin compatibilidad hacia atrás y **cripto/TLS sin auditar** (`std.crypto`, `pkg/crypto`, `pkg/bls`, `pkg/jwt`, `pkg/kzg`, `pkg/merkle`, `pkg/secp256k1`, `pkg/tls`). No las uses en producción.

## v0.0.26 — la versión de esta guía

Publicada el 28 de diciembre de 2026 (commit `5e39bf1`). Es la versión con la que se verificaron todos los ejemplos de este repositorio.

### Novedades destacadas

- **`std.NonEmptyVec<T>`:** un vector que por construcción siempre tiene al menos un elemento.
- **`std.Option.cloned`:** convierte `Option<view T>` en `Option<T>`.
- **`std.bytes.Bytes.with_vec`:** presta el buffer interno como `mut Vec<u8>`.
- **Matemáticas `f64`:** `sqrt`, `abs`, `pow`, `ln`, `exp`, `sin`, `cos`, `floor`, `ceil`, `round`…
- **Paquetes y herramientas:** `blood pkg search`, descarga automática de dependencias (auto-fetch) y el pase `drop-batches` de `blood rewrite`.
- **Paquetes y formatos:** `tls.Tls`, `crypto.Crypto`, `tls.openssl` (sin auditar), Brotli, OTLP/gRPC, `Image16`/TGA/TIFF, mejoras en JSON/`Show`…

### `NonEmptyVec`: listas que nunca están vacías

```blood
let n = std.NonEmptyVec.one(10u64)
n.push(20u64)
let largo = n.len()                         // 2
let primero: u64 = n.first().to_owned()     // first()/last() devuelven view T

// De Vec a NonEmptyVec: si está vacío, devuelve Err con el Vec original
match std.NonEmptyVec.from_vec([1, 2, 3]) {
    .Ok(v) => v.len(),   // 3
    .Err(v) => v.len(),  // 0
}

// Rellenar con un NonZeroU64 (el número nunca es 0)
if std.NonZeroU64.new(3) is .Some(k) {
    let tres = std.NonEmptyVec.filled(k, 9u64)
    assert tres.len() == 3
}
```

Detalles que descubrimos al probarlo:

- `first()` y `last()` devuelven `view T`, no `T`. Para quedarte con una copia usa `.to_owned()` (o `.into_vec()` si quieres el `Vec` entero).
- `from_vec` **conserva** el vector original en `.Err` si estaba vacío; no lo pierdes.
- No se puede construir un `NonEmptyVec` vacío: se crea con `one`, `filled` o `from_vec` (solo en `.Ok`) y se amplía con `push`. `pop()` devuelve `Option<T>`: solo quita el último si quedan al menos dos; cuando queda uno devuelve `.None` para no vaciarlo.

### `Option.cloned`: de vista a dueño

```blood
let xs: Vec<u64> = [4, 8, 15]
let segundo: Option<u64> = std.Option.cloned(xs.get_view(1)) // .Some(8)
```

`Vec.get_view(i)` devuelve `Option<view T>` (prestado). `std.Option.cloned` copia el valor si existe y sigue siendo `None` si no. Para tipos no `Copy` necesita `T: Clone`.

### `Bytes.with_vec`: trabajar con el buffer interno

```blood
let b = std.bytes.Bytes.new()
b.push_byte(65)               // "A"
b.with_vec { mut v =>
    v.push(66)                // "B"
}
b.to_str() ?? ""              // "AB"
```

El closure recibe `mut Vec<u8>` (se escribe `{ mut v => ... }`) y puede leer o modificar el buffer sin copiarlo.

### Matemáticas `f64`

```blood
pub fn hipotenusa(a: f64, b: f64) -> f64 {
    std.f64.sqrt(a * a + b * b)
}

assert hipotenusa(3.0f64, 4.0f64) == 5.0f64
assert std.f64.abs(-2.5f64) == 2.5f64
```

### `blood pkg search`: catálogo sin conexión

```powershell
blood pkg search              # lista todo el catálogo de primera parte (119 entradas en v0.0.26)
blood pkg search regex        # regex  [pure]  regular expressions  (blood pkg add regex)
```

Es una búsqueda local sobre el catálogo incluido en el compilador: funciona sin red y no abre el workspace. Para añadir un paquete sigue usando `blood pkg add`.

### Cambios que rompen (breaking)

La nota de `v0.0.26` es larga: es una versión con muchos cambios internos y de API. Algunos de los que cita el changelog:

- Sube el pin mínimo de toolchain a `0.0.26` y cambia formatos internos de caché (`CACHE_FORMAT 43`, `WIRE_VERSION 32`, `FORM_VERSION 5`).
- **`std.bytes.Writer` desaparece:** usa `Vec<u8>`.
- Renombres: `MmapAdvice`/`FileAdvice` → `AccessAdvice`; `gzip.Bits` → `deflate.Bits`; `Compression.None` → `Identity`.
- Paquetes: `otel.http` sustituye al exportador HTTP de `log.otlp`; cambios en `image`, `tui`, `ui`, `audio`, `sql`, `http`…
- Desaparecen `blood daemon` y las variables `BLOOD_DAEMON*`; varias banderas de CLI cambian de comportamiento.

No memorices esta lista: antes de migrar, lee **`UPGRADE.md`** y **`api-diff.txt`** de la versión destino (están en `%LOCALAPPDATA%\Programs\Blood\share\blood\migrations\` en Windows o en `~/.blood/toolchains/v<versión>/share/migrations/` en macOS/Linux).

## v0.0.25 — parche de regresiones

Salida directamente de `v0.0.24` para corregir cinco regresiones y bugs, más ajustes de tooling y docs. **Sin cambios rompedores nuevos.** Lo más interesante:

- **Rendimiento del chequeo de ownership (`#8148`, el PR que analizamos):** `flow_write_rebound` reutiliza `TypeMemo` y se salta parámetros «limpios»; según el autor, hasta −45 % de instrucciones y −72 % de asignaciones en compilaciones de prueba. Es el mismo tipo de optimización que puedes medir en tus proyectos con `blood profile`.
- **`view_escapes` (`#8147`):** corrige un falso rechazo al actualizar desde `v0.0.23`.
- **`test_caps` para derives de `test_deps` (`#8143`):** respeta los permisos del paquete que escribe el test sin dar capacidades extra a producción.
- **ThinLTO (`#8352`), consultas por lotes (`#8367`), baseline de `api-diff` (`#8331`).**

Si vienes de `v0.0.24`, basta `blood update` (o subir el pin a `0.0.25`). Si vienes de `v0.0.23`, primero actualiza deps y luego aplica las reglas de migración de `v0.0.24`.

## Versiones anteriores

- **`v0.0.24`** fue una versión con cambios rompedores (enum `IoKind.NotPermitted`, cambios de variantes de enum, etc.). El changelog incluye el flujo `blood pkg update` → `blood rewrite --to 0.0.24 --from 0.0.23` → `--apply`.
- **`v0.0.19` a `v0.0.23`** están documentadas en el changelog con sus highlights, fixes y checksums.

Esta guía no reproduce todas las notas: el changelog oficial es la fuente de verdad. Aquí solo resumimos lo que afecta a quien aprende con ella.

## Cómo actualizar tu copia

### 1. Actualiza el compilador

```powershell
# macOS / Linux
blood update --check          # 0 = al día, 1 = hay versión nueva, 2 = error
blood update                  # instala la última estable y la fija por defecto
blood toolchain use 0.0.26    # o fija una versión concreta (sin la "v")
```

- En **Windows**, `blood update` imprime los pasos del instalador; vuelve a ejecutar el `install.ps1` oficial (ver [01 · Instalación](01-instalacion.md)). `blood toolchain install/default` y la descarga automática no están disponibles en Windows.
- `blood update --check` no modifica nada; `--offline` evita la red.

### 2. Actualiza las dependencias

```powershell
blood pkg update              # reescribe package.lock; admite --dry-run y --offline
blood pkg fetch               # descarga y verifica lo que dice package.lock
```

`source: .Blood` se fija a la etiqueta `v<versión>` de tu compilador. Si el lock sigue en una versión vieja, prueba con `$env:BLOOD_TOOLCHAIN = "local"` (o `BLOOD_TOOLCHAIN=local` en macOS/Linux) antes de `blood pkg update`.

### 3. Aplica las migraciones (macOS/Linux)

```sh
blood rewrite --to 0.0.26 --from 0.0.25            # previsualiza
blood rewrite --to 0.0.26 --from 0.0.25 --apply    # aplica (árbol de git limpio)
```

- `--apply` exige un árbol limpio; si tienes cambios sin commit usa `--allow-dirty`.
- En **Windows**, `blood rewrite` con `--to`, `--pass` o `RULES.blood` no está disponible (termina con código 2): edita a mano guiándote por `UPGRADE.md` y `api-diff.txt`. `blood rewrite --list` sí funciona.

### 4. Verifica

```powershell
blood check
blood test
blood lint
blood --version
```

Si actualizas desde esta guía, ejecuta también los ejemplos: si una versión nueva rompe algo, lo verás en local y en el CI del repositorio (que instala siempre la última versión publicada).

## Verificar los binarios a mano

Cada release publica los SHA-256 en su página y en `SHA256SUMS.txt`. Para comparar la descarga de Windows de `v0.0.26`:

```powershell
Get-FileHash .\blood-0.0.26-windows-x86_64.zip -Algorithm SHA256
# Debe coincidir con:
# 99ce754484151e748bb0a02d67c5e2889c25ba56f1b1a805a28bc4d96d3f3cbb
```

En macOS/Linux:

```sh
sha256sum blood-0.0.26-linux-x86_64.tar.gz
# 48d8559540831112ae35d5699db990eec5176566eee8e3ac29505fd34e62c1e6
```

Los valores buenos son los que aparecen en <https://blood-lang.org/changelog> para la versión que descargues; si no coinciden, no lo instales.

## Siguiente paso

Consulta el [Glosario y preguntas frecuentes](11-glosario-y-faq.md) o vuelve a la [Ruta de aprendizaje](../RUTA.md).
