# 03 · El lenguaje

Esta página resume la sintaxis de Blood `0.0.26` con ejemplos que están en [`ejemplos/guia/basicos.blood`](../ejemplos/guia/basicos.blood) y [`colecciones.blood`](../ejemplos/guia/colecciones.blood). Para el detalle completo, usa `blood guide language` o [`skills/blood/references/language.md`](https://github.com/anomalyco/blood/blob/dev/skills/blood/references/language.md).

## Reglas de oro

1. **Ownership:** los parámetros se prestan (lectura); `mut`/`move` se escriben en la firma y en la llamada (`bump(mut n)`, `f(move x)`).
2. **Longitud:** `s.len()`, `xs.len()`, `m.len()` — siempre con paréntesis.
3. **Fallos:** `fn f(x: T) -> U needs { S } fails { E }`; se propagan con `?`, se sustituyen con `??`, se capturan con `try`/`catch`.
4. **Efectos:** `needs { Servicio }` declara lo que usas; `provide { Capa } { ... }` lo conecta en `main` o en tests.
5. **Sintaxis:** `@derive(...)`, `continue(..)`, `pub`/`priv`, `.` en vez de `::`, `if x is .Some(v)`, `"$x ${e + 1}"`, retorno por última expresión.

## Archivo, namespace y visibilidad

```blood
namespace mi_app.basicos

pub struct Punto { pub x: i64, pub y: i64 }

const MAX: u64 = 100

pub fn sumar(a: u64, b: u64) -> u64 { a + b }

priv fn helper() -> u64 { 1 }
```

- `//` y `///` (documentación) son los únicos comentarios; `/* */` se rechaza.
- No hay `import`: se usa la ruta cualificada (`mi_app.basicos.sumar`).
- `pub` exporta; `priv` oculta. Los campos de struct usados desde fuera también llevan `pub`.
- Los ítems del *prelude* (`Vec`, `Option`, `Result`, `Map`, `Set`, `Ordering`, `Box`, `Shared`, `Mutex`, `Atomic`, `NotFound`, `Eq`, `Copy`, `Show`…) se usan sin prefijo.

## Variables y tipos

```blood
let n: u64 = 1         // let ya es mutable por defecto
n += 1                 // los operadores compuestos funcionan
let x = 0              // si el tipo no se infiere: let x: u64 = 0
let nombre = "Ada"     // str
let letras: Vec<u8> = ['a', 'b'] // el char literal toma el tipo del hueco (u8)
```

- **No existe `let mut`**: `let` es mutable hasta que se presta. `mut` solo aparece en parámetros y llamadas.
- Enteros: `u8 u16 u32 u64 i8 i16 i32 i64`. Literales con sufijo cuando hace falta: `1u64`, `10i32`, `3.5f64`.
- `'x'` es un literal de carácter que toma el tipo del hueco (`u8`, `u32`…); no existe `b'x'` (para bytes, `b"texto"`).
- Booleanos: `true`, `false`; operadores `&&`, `||`, `!`, `==`, `!=`, `<`, `<=`, `>`, `>=`.
- Cadenas: `"texto"`, interpolación `"$nombre"` y `"${expresión}"`; raw `r"..."` / `r#"..."#`; bloques `"""..."""`. No se concatena con `+`; se usa interpolación o `Vec`/`Bytes`.

## Funciones

```blood
pub fn sumar(a: u64, b: u64) -> u64 { a + b }

pub fn bump(mut n: u64) { n += 1 }        // parámetro mutable

pub fn saludar(nombre: str) -> str {
    "Hola, $nombre!"
}

pub fn factorial(n: u64) -> u64 {
    let acc: u64 = 1
    for i in 1..=n {
        acc *= i
    }
    acc
}
```

- La última expresión es el valor de retorno; `return` también existe (útil dentro de bucles).
- Los parámetros se prestan (lectura). Si la función muta el argumento: `fn f(mut x: T)`, llamada `f(mut x)`. Si lo consume: `fn f(move x: T)`, llamada `f(move x)`.
- Son **métodos** las funciones cuyo primer parámetro es el tipo y viven en su mismo namespace:

```blood
pub fn Punto.suma(p: Punto) -> i64 { p.x + p.y }

let p = Punto { x: 2, y: 5 }
let s = p.suma()
```

## Control de flujo

```blood
if edad > 120 { ... } else { ... }       // if es una expresión

for i in 0..n { ... }                    // rango exclusivo
for i in 1..=n { ... }                   // rango inclusivo
for x in xs { ... }                      // presta cada elemento
for x in mut xs { ... }                  // edita cada elemento en su sitio
for x in move xs { ... }                 // consume el Vec (xs debe ser tuyo)

while i < xs.len() { ... }

let v = loop (i: u64 = 0, acc: u64 = 0) {   // loop con estado tipado
    if i > n { break acc }
    continue(i + 1, acc + i)
}
```

- `match` sobre enums, números, cadenas (con `|`) y tuplas; las armas aceptan guardas `pat if cond => ...`:

```blood
match forma {
    .Circulo(r) if r > 10 => "círculo grande",
    .Circulo(_) => "círculo",
    .Rect { w, h } if w == h => "cuadrado",
    .Rect { w: _, h: _ } => "rectángulo",
    .Vacio => "vacío",
}
```

- `for ... else { ... }`: el `else` se ejecuta si el bucle termina sin `break` (útil para búsquedas).
- `if x is .Some(v) { ... }`, `while paso() is .Some(v) { ... }`, `let .Some(v) = x else { return }` y alternativas `x is .A | .B` son la forma idiomática de desenvolver variantes.

## Structs, enums y derives

```blood
@derive(Copy, Eq, std.Show)
pub struct Punto {
    pub x: i64
    pub y: i64
}

@derive(Copy, Eq, std.Show)
pub enum Forma {
    Circulo { r: u64 }
    Rect { w: u64, h: u64 }
    Vacio
}
```

- `@derive(Copy)` hace el tipo copiable bit a bit; sin `Copy`, el tipo es *affine* (se mueve o se clona con `.clone()`).
- `@derive(Eq)` habilita `==`/`!=`; `std.Ord` orden; `std.Show` formateo (`"$e"`, `std.text.show(x)`); `std.Json` JSON; `std.Hash` claves de `Map`/`Set`; `std.Default`, `bind.Pack`, `cli.Command`, `abi.C` y más.
- Una variante con un solo campo nominado se construye y se hace match en posición 0: `Option.Some(x)` o `.Some(x)`, `.Some(v)`.
- Las variantes con varios campos usan llaves: `.Rect { w, h }`; las variantes unidad no llevan paréntesis: `.Vacio`.
- Los campos pueden tener valor por defecto (`qty: u64 = 1`) y se pueden omitir; `..otro` copia el resto en un literal de struct.
- Un struct vacío se escribe `struct Marca {}`.

## Genéricos y traits

```blood
pub fn mayor<T: std.Ord + std.Copy>(move a: T, move b: T) -> T {
    match a.cmp(b) {
        .Less => b,
        _ => a,
    }
}

let m = mayor<u64>(3, 9)   // se puede omitir <u64> si el tipo se infiere
```

Las cotas más usadas: `Eq`, `Ord`, `Hash`, `Copy`, `Clone`, `Show`, `Default`, `Discard` (por defecto en `fn`/`impl`/`trait`). `impl` y `trait` permiten escribir implementaciones propias (`blood guide language`).

## Closures

```blood
xs.map { x => x * 2 }
xs.filter { x => x % 2 == 0 }
xs.sort_by { a, b => b.cmp(a) }
```

- La sintaxis canónica es `{ params => expr }`, tipo `A -> B` o `(A, B) -> C`.
- Sin parámetros: `retry() { ... }`; con bloque: `{ x => ... }`.
- Los closures son de segunda clase: se pasan a llamadas y no capturan estado guardado. Para concurrencia se usan tareas (`fork`, `all`, `race`).

## Ownership en la práctica

- Un parámetro normal es un **préstamo de lectura**. Para devolver algo que posees, o lo recibes por `move` o lo clonas.
- `mut` es préstamo exclusivo; `move` transfiere la propiedad.
- `.clone()` duplica un dueño; `.to_owned()` convierte una vista `view T` en propia; `[T]` se convierte en `Vec<T>` con `.to_vec()`.
- Los `str` se pasan como `view str` (prestado); para guardar uno dentro de una colección hace falta un `str` propio: `.clone()` o consumir con `for p in move partes`.
- Los métodos sobre el receptor (`v.push(x)`, `m.insert(k, v)`) aportan solos el `mut` del receptor.

```blood
pub fn frecuencias(palabras: Vec<str>) -> Map<str, u64> {
    let m: Map<str, u64> = Map.new()
    for p in palabras {
        let actual = m.lookup(p) ?? 0
        m.insert(p.clone(), actual + 1)
    }
    m
}
```

## Colecciones y comprehensions

```blood
let xs: Vec<u64> = [1, 2, 3]
xs.push(4)
let ys = xs.map { x => x * 2 }
let zs = [i * i for i in 0..n]            // comprehension

let vistos: Set<str> = Set.new()
let m: Map<str, u64> = Map.new()
```

- `Vec.new<T>()`, `Vec.with_capacity<T>(n)`, `Vec.filled(n, valor)`, `[]` (se infiere el tipo).
- `v.get(i)` falla con `NotFound`; `v.get_cloned(i)` y `v.get_view(i)` devuelven `Option`.
- `m.lookup(k)` devuelve `Option`; `m.get(k)` falla con `NotFound`; `m.contains(k)` devuelve `bool`.
- `Map` y `Set` no están protegidos contra ataques de hash (no son *HashDoS-safe*); para claves no confiables usa `std.SecureMap`.

## Módulos y archivos del ejemplo

| Archivo | Namespace | Qué muestra |
|---|---|---|
| `basicos.blood` | `guia.basicos` | Structs, métodos, `let`, `loop`, closures, genéricos, interpolación |
| `errores.blood` | `guia.errores` | `fails`, `fail`, `?`, `??`, `try`/`catch`, `Option`, `Result` |
| `colecciones.blood` | `guia.colecciones` | `Vec`, `Map`, `Set`, `sort_by`, `slice`, comprehensions |
| `efectos.blood` | `guia.efectos` | `needs`, `provide`, `MemFs`, `Clock.Fixed`, texto y bytes |
| `datos.blood` | `guia.datos` | `@derive(std.Json)`, `encode`/`decode`, `Cursor` |
| `propiedades.blood` | `guia.propiedades` | Property tests |
| `concurrencia.blood` | `guia.concurrencia` | `race` y `all` |
| `main.blood` | `guia` | Recorrido que conecta todos los módulos |

## Siguiente paso

[04 · Errores y efectos](04-errores-y-efectos.md).
