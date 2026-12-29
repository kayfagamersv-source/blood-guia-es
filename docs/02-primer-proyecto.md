# 02 · Primer proyecto

## Crear un paquete

```powershell
blood new hello
cd hello
```

Blood crea un paquete mínimo:

```text
hello/
  package.blood   # manifiesto del paquete
  main.blood      # código y tests
  AGENTS.md       # recordatorio para agentes
  .gitignore
  .gitattributes
```

`package.blood`:

```blood
Package {
    name: "hello"
    version: "0.1.0"
    entry: "hello.main"
}
```

`main.blood`:

```blood
namespace hello

pub fn greet() -> str {
    "hello from hello\n"
}

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    std.sys.Stdio.write_out(greet())?
}

test "greets" {
    assert greet() == "hello from hello\n"
}
```

Un archivo declara un `namespace` (con puntos, sin `import`). Todo lo que quieras usar desde otro paquete lleva `pub`; lo interno, `priv`. El `entry` es el `pub fn main()` que ejecuta `blood run` por defecto.

## El ciclo de trabajo

| Comando | Qué hace | ¿Edita archivos? |
|---|---|---|
| `blood check` | Comprueba tipos, ownership, efectos y fallos | No |
| `blood test` | Ejecuta los tests (en `main.blood`, `*_tests.blood`, `*_spec.blood`, `tests.blood`) | No |
| `blood run` | Compila y ejecuta el `entry` | No |
| `blood build hello.main -o hello.exe` | Genera un ejecutable nativo | Crea la salida |
| `blood lint` | Lints de sonoridad, estilo y código muerto | No (salvo `--fix`) |
| `blood map` | Árbol del workspace, dependencias, firmas | No |
| `blood show SYM` | Código, firma (`--sig`), llamadores (`--callers`) | No |
| `blood profile ENTRY` | Diagnóstico de rendimiento | No |
| `blood bench` | Banco de pruebas estadístico | No |
| `blood guide [tema]` | Documentación integrada | No |

En `hello`, tal como lo probamos:

```text
> blood check
ok: check

> blood test
ok ... picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0

> blood run
hello from hello

> blood lint
ok: 0 lint findings

> blood build hello.main -o hello.exe
ok: built hello.main -> hello.exe
```

### Motor nativo frente a VM

- `blood test` usa por defecto el **motor nativo** (`--engine native`) y necesita Clang/`lld-link` para enlazar.
- `blood test --engine vm` usa el intérprete BIR: no necesita Clang, ejecuta más despacio y soporta fibras, `--fuzz`, `--trace`, `--replay` y *tapes* de propiedades.
- `blood test --dev` compila en `-O0`; `--release` en `-O3`; `--guard`, `--asan`, `--tsan` y `--ubsan` activan comprobaciones extra.

### Caché incremental

Blood guarda resultados de análisis y tests en una base de datos de usuario (`--db DIR` o `$BLOOD_DB`; por defecto en `~/.cache/blood` o `%LOCALAPPDATA%\blood\cache`). Por eso `blood check` y `blood test` son rápidos tras el primer análisis. Si editas un archivo, los veredictos se sincronizan automáticamente; `--read-only-store` desactiva la escritura en la caché.

Los tests que no han podido cambiar desde la última ejecución aparecen como `cached` y no se reejecutan.

## Cómo se organiza un paquete

```text
mi-app/
  package.blood
  main.blood          # namespace mi_app  (main, tests)
  basicos.blood       # namespace mi_app.basicos
  basicos_tests.blood # tests externos del módulo (opcional)
  datos.blood
```

- **No hay `import`:** para llamar a algo de otro archivo usa su ruta pública completa, por ejemplo `guia.basicos.sumar(2, 3)`. El `namespace` de cada archivo decide su nombre.
- Las funciones y structs internos se marcan `priv`; los públicos, `pub`. Los campos de struct que se usan fuera del paquete también llevan `pub`.
- Los tests pueden ir **inline** (`test "..." { ... }` en el mismo archivo) o en un archivo hermano `foo_tests.blood`.
- `test "Nombre.método"` (con prefijo del tipo) puede acceder a campos privados del tipo desde otro archivo.

### Paquete de ejemplos de esta guía

El paquete [`ejemplos/guia/`](../ejemplos/guia/) es exactamente esto: varios archivos con su `namespace guia.*`, un `main.blood` que recorre todo y 19 tests. Ejecútalo:

```powershell
cd ejemplos\guia
blood run
blood test
blood test -k "básicos"
blood test --list
```

## Siguiente paso

Aprende la sintaxis en [03 · El lenguaje](03-lenguaje.md). Cuando domines el ciclo, construye una aplicación completa en [10 · Proyecto práctico: CLI de tareas](10-proyecto-tareas.md).
