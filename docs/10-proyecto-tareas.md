# 10 · Proyecto práctico: una CLI de tareas

Vamos a construir juntos una aplicación completa y real: **`tareas`**, una CLI que guarda tus tareas en JSON y permite añadirlas, listarlas y marcarlas como hechas. No necesita dependencias externas y todo el código está en [`ejemplos/tareas/`](../ejemplos/tareas/).

Al terminar sabrás:

- modelar datos con structs y `@derive(std.Json)`;
- escribir métodos que mutan colecciones;
- separar la lógica de la persistencia con `needs { std.sys.Fs }`;
- construir una CLI con `std.os.args()`, `match` sobre cadenas y `provide { std.sys.Host }`;
- probarla entera con `MemFs` y `Stdio.Capture`, sin tocar tu disco ni tu consola reales.

## 1. Estructura del paquete

```text
ejemplos/tareas/
  package.blood   # manifiesto
  modelo.blood    # namespace tareas.modelo   (datos y lógica)
  almacen.blood   # namespace tareas.almacen  (cargar/guardar JSON)
  main.blood      # namespace tareas          (CLI, main y tests)
```

Puedes copiar la carpeta o crear la tuya con `blood new tareas` y reemplazar los archivos. `package.blood`:

```blood
Package {
    name: "tareas"
    version: "0.1.0"
    entry: "tareas.main"
}
```

## 2. El modelo (`modelo.blood`)

```blood
namespace tareas.modelo

/// Una tarea del listado. `@derive(std.Json)` genera `encode`/`decode`.
@derive(std.Json, Eq, std.Show)
pub struct Tarea {
    pub id: u64
    pub texto: str
    pub hecha: bool
}

/// Lista completa, tal como se guarda en `tareas.json`.
@derive(std.Json, Eq, std.Show)
pub struct ListaTareas {
    pub tareas: Vec<Tarea>
}

pub fn ListaTareas.vacia() -> ListaTareas {
    ListaTareas { tareas: [] }
}

/// Añade una tarea al final y devuelve su id (1, 2, 3...).
pub fn ListaTareas.agregar(mut l: ListaTareas, texto: str) -> u64 {
    let id = l.tareas.len() + 1
    l.tareas.push(Tarea { id, texto: texto.clone(), hecha: false })
    id
}

/// Marca una tarea como hecha. Devuelve `false` si el id no existe.
pub fn ListaTareas.marcar(mut l: ListaTareas, id: u64) -> bool {
    for t in mut l.tareas {
        if t.id == id {
            t.hecha = true
            return true
        }
    }
    false
}

/// Cuántas tareas quedan por hacer.
pub fn ListaTareas.pendientes(l: ListaTareas) -> u64 {
    let n: u64 = 0
    for t in l.tareas {
        if !t.hecha {
            n += 1
        }
    }
    n
}

/// Representación de texto: una línea por tarea con `[x]` o `[ ]`.
pub fn ListaTareas.texto(l: ListaTareas) -> str {
    let lineas: Vec<str> = []
    for t in l.tareas {
        let marca = if t.hecha { "x" } else { " " }
        lineas.push("[$marca] ${t.id}. ${t.texto}")
    }
    if lineas.is_empty() {
        "No hay tareas."
    } else {
        std.text.join(lineas, "\n")
    }
}
```

Decisiones que conviene entender:

- **`@derive(std.Json, Eq, std.Show)`** genera la serialización, la igualdad y el formato de depuración. No lleva `Copy` porque `str` y `Vec` son tipos *affine* (se mueven o se clonan).
- **`agregar(mut l: ListaTareas, texto: str)`**: `mut` indica que la función modifica la lista; el llamador escribe `lista.agregar(...)` y el receptor ya aporta ese `mut`. `texto` llega prestado, por eso se guarda con `texto.clone()`.
- **`for t in mut l.tareas`** recorre los elementos en su sitio (`t.hecha = true`). Con `for t in l.tareas` solo se leen (como en `pendientes` y `texto`).
- **`texto()`** construye un `Vec<str>` de líneas y las une con `std.text.join`; los `str` no se concatenan con `+`.
- La interpolación usa `${...}` para expresiones: `"${t.id}"`, `"${lista.pendientes()}"`.

## 3. Persistencia (`almacen.blood`)

```blood
namespace tareas.almacen

const ARCHIVO: str = "tareas.json"

/// Carga la lista; si el archivo no existe o está roto, devuelve una lista vacía.
pub fn cargar() -> tareas.modelo.ListaTareas needs { std.sys.Fs } {
    let texto = std.sys.Fs.read_text(ARCHIVO) ?? ""
    std.json.decode<tareas.modelo.ListaTareas>(texto) ?? tareas.modelo.ListaTareas.vacia()
}

/// Guarda la lista como JSON.
pub fn guardar(l: tareas.modelo.ListaTareas) -> () needs { std.sys.Fs } fails { std.sys.IoError } {
    std.sys.write_text(ARCHIVO, std.json.encode(l))?
}
```

- `cargar` **no falla**: si `read_text` falla (no existe, sin permisos…) usa `""`, y si el JSON es inválido `??` devuelve una lista vacía. Para una app de tareas es un comportamiento razonable de arranque.
- `guardar` sí declara `fails { std.sys.IoError }`: si no se puede escribir, queremos que el error suba y se vea.
- Ambas declaran `needs { std.sys.Fs }`. En `main` se conecta el sistema real; en los tests, `MemFs`.
- `ARCHIVO` es una constante `str`; cámbiala y cambia el nombre del archivo en todo el paquete.

## 4. La CLI (`main.blood`)

```blood
namespace tareas

priv fn ayuda() -> str {
    "Uso: tareas <comando>\n  agregar <texto>   Añade una tarea\n  listar            Muestra las tareas\n  hecha <id>        Marca una tarea como hecha\n"
}

/// Ejecuta un comando de la CLI. Los tests la llaman con un `MemFs` y `Stdio.Capture`.
pub fn ejecutar(argumentos: Vec<str>) -> () needs { std.sys.Fs, std.sys.Stdio } fails { std.sys.IoError } {
    let lista = tareas.almacen.cargar()
    if argumentos.is_empty() {
        std.sys.Stdio.write_out(ayuda())?
        return
    }
    match argumentos[0] {
        "agregar" => {
            if argumentos.len() < 2 {
                std.sys.Stdio.write_out("Falta el texto de la tarea.\n")?
            } else {
                let id = lista.agregar(argumentos[1])
                tareas.almacen.guardar(lista)?
                std.sys.Stdio.write_out("Tarea $id agregada.\n")?
            }
        },
        "listar" => {
            std.sys.Stdio.write_out("${lista.texto()}\n")?
            std.sys.Stdio.write_out("Pendientes: ${lista.pendientes()}\n")?
        },
        "hecha" => {
            if argumentos.len() < 2 {
                std.sys.Stdio.write_out("Falta el id de la tarea.\n")?
            } else {
                let id = std.num.parse_u64(argumentos[1]) ?? 0
                if lista.marcar(id) {
                    tareas.almacen.guardar(lista)?
                    std.sys.Stdio.write_out("Tarea $id marcada como hecha.\n")?
                } else {
                    std.sys.Stdio.write_out("No existe la tarea $id.\n")?
                }
            }
        },
        _ => {
            std.sys.Stdio.write_out(ayuda())?
        },
    }
}

pub fn main() fails { std.sys.IoError } {
    provide { std.sys.Host } {
        ejecutar(std.os.args())?
    }
}
```

Puntos clave:

- **`ejecutar` recibe los argumentos** como `Vec<str>` prestado. Declara los servicios que usa (`needs { std.sys.Fs, std.sys.Stdio }`) y el único fallo que deja escapar (`fails { std.sys.IoError }`).
- **`match` sobre cadenas** (`"agregar"`, `"listar"`, `"hecha"`, `_`) evita cadenas de `if`. Fíjate en las comas al final de cada brazo.
- **`std.num.parse_u64(argumentos[1]) ?? 0`**: si el usuario escribe `hecha abc`, `parse_u64` falla y `?? 0` lo convierte en un id inexistente, con mensaje claro.
- **`main`** conecta todos los servicios reales con `provide { std.sys.Host }` y pasa `std.os.args()` a `ejecutar` con `?`. **`std.os.args()[0]` es el primer argumento del programa**, no el nombre del ejecutable.
- Cuando ejecutas con `blood run`, los argumentos van después de `--`: `blood run -- agregar "comprar pan"`.

## 5. Tests (`main.blood`)

Los tests viven al final del mismo archivo:

```blood
test "agregar, listar y marcar" {
    provide { std.sys.MemFs, std.sys.Stdio.Capture } {
        ejecutar(["agregar", "comprar pan"])?
        ejecutar(["agregar", "regar plantas"])?
        assert std.sys.Stdio.Capture.stdout_text()? == "Tarea 1 agregada.\nTarea 2 agregada.\n"

        std.sys.Stdio.Capture.clear_stdout()
        ejecutar(["listar"])?
        let salida = std.sys.Stdio.Capture.stdout_text()?
        assert salida.contains("[ ] 1. comprar pan")
        assert salida.contains("[ ] 2. regar plantas")
        assert salida.contains("Pendientes: 2")

        std.sys.Stdio.Capture.clear_stdout()
        ejecutar(["hecha", "2"])?
        assert std.sys.Stdio.Capture.stdout_text()? == "Tarea 2 marcada como hecha.\n"

        std.sys.Stdio.Capture.clear_stdout()
        ejecutar(["listar"])?
        let despues = std.sys.Stdio.Capture.stdout_text()?
        assert despues.contains("[x] 2. regar plantas")
        assert despues.contains("Pendientes: 1")

        std.sys.Stdio.Capture.clear_stdout()
        ejecutar(["hecha", "99"])?
        assert std.sys.Stdio.Capture.stdout_text()? == "No existe la tarea 99.\n"
    }
}

test "persistencia en tareas.json" {
    provide { std.sys.MemFs } {
        let lista = tareas.modelo.ListaTareas.vacia()
        lista.agregar("estudiar Blood")
        tareas.almacen.guardar(lista)?
        let otra = tareas.almacen.cargar()
        assert otra.tareas.len() == 1
        assert otra.tareas[0].texto == "estudiar Blood"
        assert tareas.modelo.ListaTareas.pendientes(otra) == 1
        std.sys.write_text("tareas.json", "json roto")?
        let recuperada = tareas.almacen.cargar()
        assert recuperada.tareas.len() == 0
    }
}
```

- Cada `provide` arranca con estado limpio: un `MemFs` vacío y stdout vacío. No se escribe nada en tu disco real.
- `Stdio.Capture.stdout_text()` devuelve lo impreso hasta el momento; `clear_stdout()` lo vacía entre comandos.
- En los tests puedes usar `?` sin declarar `fails`: si algo falla, el test falla con ese error.
- `otra.tareas[0].texto` indexa el `Vec` y lee el campo; como `texto` es `str` prestado, se compara directamente con el literal.

## 6. Ejecutar y compilar

```powershell
cd ejemplos\tareas

blood check                    # ok: check
blood test                     # 2 tests pasados
blood lint                     # ok: 0 lint findings

blood run -- agregar "comprar pan"
blood run -- agregar "regar plantas"
blood run -- listar
blood run -- hecha 1
blood run -- listar

Get-Content tareas.json
blood build tareas.main -o tareas.exe
.\tareas.exe listar
```

Salida esperada:

```text
Tarea 1 agregada.
Tarea 2 agregada.
[ ] 1. comprar pan
[ ] 2. regar plantas
Pendientes: 2
Tarea 1 marcada como hecha.
[x] 1. comprar pan
[ ] 2. regar plantas
Pendientes: 1
{"tareas":[{"id":1,"texto":"comprar pan","hecha":true},{"id":2,"texto":"regar plantas","hecha":false}]}
```

`tareas.json` se crea en el directorio donde ejecutas el programa; está en `.gitignore` para que no lo subas por accidente. Bórralo con `Remove-Item tareas.json` cuando quieras empezar de cero.

## 7. Ejercicios para ampliarlo

| Nivel | Reto | Pista |
|---|---|---|
| Fácil | Comando `deshacer <id>` | Como `marcar`, pero `t.hecha = false` |
| Fácil | Comando `pendientes` que solo cuente | Reutiliza `ListaTareas.pendientes` |
| Medio | Comando `borrar <id>` | Recorre `mut l.tareas`, quita con `swap_remove` o construye un `Vec` nuevo |
| Medio | Salida JSON bonita con `--json` | `std.json.format_pretty(std.json.encode(lista))` |
| Medio | Id inválido con mensaje específico | Usa `try { std.num.parse_u64(...)? } catch { _ => ... }` en vez de `?? 0` |
| Avanzado | Fecha límite opcional | Añade `limite: Option<str>` a `Tarea` y comprueba cómo se serializa |
| Avanzado | Ordenar por pendientes primero | `l.tareas.sort_by { a, b => ... }` |

Para cada reto: edita, ejecuta `blood test`, añade un test que lo cubra y termina con `blood check` y `blood lint` en verde.

## 8. Lo que has practicado

- [03 · El lenguaje](03-lenguaje.md): structs, métodos, `mut`, `match`, `for`, interpolación.
- [04 · Errores y efectos](04-errores-y-efectos.md): `needs`, `provide`, `fails`, `?`, `??`.
- [05 · Datos y stdlib](05-datos-y-stdlib.md): `Vec`, `str`, `std.text.join`, `std.json`, `std.sys.Fs`.
- [06 · Testing y concurrencia](06-testing-y-concurrencia.md): tests con `MemFs` y `Stdio.Capture`.
- [07 · Recetas](07-recetas.md): CLI con `std.os.args()` y `std.sys.Host`.

Siguiente: [09 · Novedades y actualizaciones](09-novedades.md) o [11 · Glosario y FAQ](11-glosario-y-faq.md).
