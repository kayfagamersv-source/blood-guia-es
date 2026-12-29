# 05 · Datos y stdlib

Ejemplos verificados en [`ejemplos/guia/colecciones.blood`](../ejemplos/guia/colecciones.blood), [`efectos.blood`](../ejemplos/guia/efectos.blood) y [`datos.blood`](../ejemplos/guia/datos.blood).

## La biblioteca estándar de un vistazo

`blood guide std` imprime la chuleta completa de firmas. Resumen de lo más usado:

### Texto (`str`)

| Operación | Firma / uso |
|---|---|
| Longitud | `s.len() -> u64`, `s.is_empty() -> bool` |
| Buscar | `s.contains(sub)`, `s.starts_with(pre)`, `s.ends_with(suf)` |
| Encontrar | `s.find(sub) -> u64 fails { NotFound }`, `s.find_from(sub, desde)` |
| Recortar | `s.trim() -> str` |
| Partir / unir | `s.split(sep) -> Vec<str>`, `s.lines() -> Vec<str>`, `std.text.join(vec, sep)` |
| Reemplazar | `s.replace(viejo, nuevo)` |
| Caracteres | `s.chars() -> Chars`, `s.byte(i) -> u8`, `std.text.decode_char(s, i)` |
| Convertir | `std.bytes.of_str(s) -> Vec<u8>`, `std.text.from_utf8(bytes)`, `to_str()` |
| Formatear | `std.text.show(x)`, `std.text.push_u64(mut s, n)`, `push_i64(mut s, n)` |
| ASCII | `std.text.ascii_lower_str(s)`, `eq_ignore_ascii_case(a, b)` |

`str` es un valor de 24 bytes con hasta 23 bytes en línea; se pasa como `view str` prestado. Para duplicarlo: `.clone()` (devuelve `str` propio). La indexación `s[a..b]` requiere fronteras UTF-8 válidas o hace *trap*.

### Números (`std.num`, `std.math`)

```blood
std.num.parse_u64("42")     // u64 fails { Malformed, std.Overflow }
std.num.parse_i64("-7")     // i64
std.num.parse_f64("3.14")   // f64 fails { Malformed }
std.num.min(a, b) / max / clamp
x.to_u64() / to_i64() / to_f64() / to_u8()
```

### Vec, Map, Set

```blood
let v: Vec<u64> = [1, 2, 3]
v.push(4)
v.len(); v.is_empty(); v.contains(2)
v.get(0)?.to_string() // falla NotFound
v.get_cloned(0)  // Option<u64>
v.get_view(0)    // Option<view u64>
v.pop()          // falla NotFound si está vacío
v.sort(); v.sort_by { a, b => b.cmp(a) }
v.slice(0, 2)    // Vec<u64>
v.retain { x => x % 2 == 0 }
v.clear()

let m: Map<str, u64> = Map.new()
m.insert("a", 1)          // move de la clave y el valor
m.lookup("a")             // Option<u64> (copia si es Copy)
m.get("a")                // falla NotFound
m.contains("a"); m.len(); m.remove("a") // Option<u64>

let s: Set<str> = Set.new()
s.insert("x".clone())     // true si era nuevo
s.contains("x"); s.len()
```

- `Vec.new<T>()`, `Vec.with_capacity<T>(n)`, `Vec.filled(n, valor)`.
- `std.NonEmptyVec<T>` (v0.0.26) es un vector que nunca está vacío; `std.Option.cloned(v.get_view(i))` convierte una vista en un valor propio. Ejemplos probados en [09 · Novedades](09-novedades.md).
- Las claves de `Map`/`Set` necesitan `Eq + Hash`; `Map` conserva el orden de inserción hasta un `.remove` (`std.OrderedMap` lo conserva siempre).
- `Map`/`Set` no son resistentes a ataques de hash: para claves que vienen de fuera usa `std.SecureMap`.

### Bytes, compresión y codificación

- `std.bytes.Bytes`: buffer mutable con `push_byte`, `push_str`, `push_bytes`, `push_u64`, `push_u64_le`, `view_of()`, `to_str()`, `std.bytes.of_str(s)`, `Bytes.into_vec(move b)`. Desde v0.0.26, `b.with_vec { mut v => ... }` presta el buffer interno como `mut Vec<u8>`.
- `std.enc.hex_str(bytes)`, `std.enc.base64_str(bytes)`.
- Compresión: `std.compress.gzip`, `std.compress.deflate`, `std.compress.zstd`.
- Utilidades: `std.path.join`, `std.path.parent`, `std.path.normalize`, `std.url`, `std.mime`, `std.time`, `std.rand`, `std.enc`.

## Texto y bytes en la práctica

```blood
pub fn invertir(s: str) -> str {
    let bytes = std.bytes.of_str(s)
    let salida = std.bytes.Bytes.new()
    let i = bytes.len()
    while i > 0 {
        i -= 1
        salida.push_byte(bytes.view_of()[i])
    }
    salida.to_str() ?? ""
}

pub fn normalizar_espacios(s: str) -> str {
    let partes = s.trim().split(" ")
    let limpias: Vec<str> = []
    for p in move partes {
        if !p.is_empty() {
            limpias.push(p)
        }
    }
    std.text.join(limpias, " ")
}
```

- `split` devuelve un `Vec<str>` con cadenas propias; `for p in move partes` transfiere cada una a `p` sin clonar.
- Si iteras con `for p in partes` (préstamo), para guardar `p` en otra colección usa `p.clone()`.
- `Bytes.to_str()` falla `Malformed` si el contenido no es UTF-8 válido; `?? ""` o `?` según el caso.

## JSON con `@derive(std.Json)`

```blood
@derive(std.Json, Eq, std.Show)
pub struct Usuario {
    pub id: i64
    pub nombre: str
}

@derive(std.Json, Eq, std.Show)
pub struct Equipo {
    pub nombre: str
    pub miembros: Vec<Usuario>
}

pub fn usuario_a_json(u: Usuario) -> str {
    std.json.encode(u)
}

pub fn usuario_desde_json(texto: str) -> Usuario {
    std.json.decode<Usuario>(texto) ?? Usuario { id: 0, nombre: "desconocido" }
}
```

- `@derive(std.Json)` genera `std.json.encode` y `std.json.decode` (que falla con `std.json.Bad` si el texto no es válido o no encaja).
- `std.json.decode<T>(texto)` requiere que `T` implemente `std.Json` y falla `std.json.Bad`.
- Campos opcionales: `Option<T>`; para omitir campos vacíos en la salida: `@std.Json(omit_empty)` sobre el campo.
- `std.json.format_pretty(texto)` formatea; `std.json.format_pretty_with(texto, opciones)`.

### Recorrer JSON sin asignar: `std.json.Cursor`

```blood
pub fn campo_id(texto: str) -> u64 {
    let bytes = std.bytes.of_str(texto)
    let cursor = std.json.Cursor.new(bytes.view_of())
    try {
        cursor.field("id")?.as_u64()?
    } catch {
        std.json.Bad { .. } => 0
    }
}
```

`Cursor` es estricto (RFC 8259), no asigna y falla `std.json.Bad`: `.field(nombre)`, `.as_u64()`, `.as_str()`, `.as_str_raw()`, `.next_elem()`, etc. Úsalo para inspeccionar JSON grande sin construir structs.

## Archivos con `std.sys.Fs`

```blood
pub fn tamano_pagina() -> u64 needs { std.sys.Fs } {
    let texto = std.sys.Fs.read_text("pagina.txt") ?? ""
    std.num.parse_u64(texto.trim()) ?? 25
}

pub fn guardar_pagina(n: u64) -> () needs { std.sys.Fs } fails { std.sys.IoError } {
    std.sys.write_text("pagina.txt", "$n\n")?
}
```

Operaciones de `std.sys.Fs` (todas fallan `std.sys.IoError` salvo que se indique):

- `read_text(ruta) -> str fails { std.sys.IoError, Malformed }`
- `read(ruta) -> Vec<u8>`
- `write(ruta, bytes)` / atajo `std.sys.write_text(ruta, texto)`
- `list(ruta) -> Vec<std.sys.DirEntry>`, `exists(ruta) -> bool`, `make_dir_all(ruta)`
- `open(ruta, std.sys.OpenHow.X) -> std.os.Fd`, `close(move fd)`

En tests, `provide { std.sys.MemFs }` evita tocar el disco real (ver [04 · Errores y efectos](04-errores-y-efectos.md)).

## Paquetes y dependencias

Blood no tiene un registro central; los paquetes oficiales viven en el mismo repositorio (`pkg/`) y se declaran en `package.blood`:

```blood
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep { name: "regex", source: .Blood }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    test_deps: [Dep { name: "verify", source: .Blood }]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
    ]
}
```

Comandos útiles:

```powershell
blood pkg search http          # busca paquetes oficiales (sin conexión)
blood pkg add regex            # añade el paquete y sus grants
blood pkg add regex --dry-run  # muestra qué cambiaría sin editar
blood pkg remove regex         # quita el paquete
blood pkg info http            # info del paquete en el workspace
blood pkg why regex            # por qué está una dependencia
blood pkg lock / fetch / update
```

- `source: .Blood` usa la etiqueta de la versión de tu compilador. Para desarrollo entre versiones se puede fijar un commit con `.Git { url, rev, path }`.
- `caps` limita el acceso al anfitrión de cada dependencia (`.Fs`, `.Net`, `.Process`, `.Env`, `.Stdio`, `.Tty`, `.Clock`, `.Random`, `.Db`, `.Scheduler`, o `[]` para ninguna). Si añades un paquete con `blood pkg add`, Blood imprime los `Grant` necesarios.
- **No hay `import` de paquetes:** una vez añadidos, llamas a sus funciones por su namespace (p. ej. `regex...`) y los ves con `blood map` y `blood show`.

### Paquetes oficiales destacados

| Área | Paquetes |
|---|---|
| Red | `http` (HTTP/1.1 y /2, routing, OpenAPI, SSE, WebSocket), `grpc`, `jsonrpc`, `tls` |
| Datos | `sql`, `sql.sqlite`, `bsqlite` (SQLite en Blood), `pg`, `redis`, `kv`, `parquet`, `arrow` |
| Formatos | `csv`, `toml`, `yaml`, `xml`, `md`, `pdf`, `svg`, `proto`, `cbor`, `msgpack`, `semver` |
| Archivos | `zip`, `tar`, `lz4`, `xz`, `snappy`, `brotli` |
| Texto | `regex`, `diff`, `fuzzy`, `syntax`, `ansi` |
| UI | `ui` (escritorio GPU), `ui.web`, `tui`, `terminal` |
| Medios | `image`, `audio`, `color`, `gpu`, `shader`, `motion` |
| Testing | `verify` (property tests y model checking) |

Lista completa en [`blood pkg search`](https://github.com/anomalyco/blood/tree/dev/pkg) y en `blood guide packages`.

## Siguiente paso

[06 · Testing y concurrencia](06-testing-y-concurrencia.md).
