# HALLAZGOS · ZyAudit

> Registro vivo de BUGs, GAPs, ERRORs e IDEAs descubiertos durante la construcción de ZyAudit.  
> Cada entrada incluye el contexto exacto donde apareció, el workaround actual y la propuesta de solución.  
> Este documento alimenta directamente el roadmap de Zymbol v0.0.5 y versiones futuras.

---

## Cómo leer este documento

| Campo | Significado |
|-------|-------------|
| **ID** | Identificador único. Formato: `TIPO-NNN` |
| **Módulo** | Archivo `.zy` donde se encontró el problema |
| **Contexto** | Construcción exacta de Zymbol involucrada |
| **Descripción** | Qué falla, qué falta o qué se propone |
| **Workaround** | Solución temporal utilizada en ZyAudit |
| **Propuesta** | Cómo debería resolverse en el lenguaje |
| **Estado** | `abierto` · `workaround` · `propuesto` · `resuelto vX.X.X` |

---

## BUG — Comportamiento incorrecto en funcionalidad existente

Funcionalidades que Zymbol declara soportar pero que fallan en condiciones específicas encontradas durante la construcción en mandarín.

| ID | Módulo | Contexto | Estado |
|----|--------|----------|--------|
| [BUG-001](#bug-001--variables-mutables-de-módulo-invisibles-en-re-exports) | `召模.zy` | Variables mutables de módulo + capas de re-exportación | resuelto v0.0.5 |
| [BUG-002](#bug-002--captura-de-cli-args--no-declara-la-variable-en-el-scope-semántico) | `主程.zy` | `>< identifier` — analizador semántico no registra la variable capturada | resuelto v0.0.5 |
| [BUG-003](#bug-003--lsp-url-encodea-directorios-unicode-al-resolver-rutas-de-módulos) | `源码/*.zy`, `源码/国际化/*.zy` | LSP URL-encodea directorios con caracteres chinos → `module-not-found` | resuelto v0.0.5 |
| [BUG-004](#bug-004--aridad-de-alias-fn-no-verificada-el-test-estaba-roto-en-tw-y-pasaba-en-vm) | `测试/test_析答.zy` | `答::答_解析` llamada con 2 argumentos; la función toma 1 | resuelto v0.0.8 |
| [BUG-005](#bug-005--s-en-un-grep-perdía-la-barra-y-no-se-contaban-los-comentarios-con-sangría) | `字审/解析.zy` | `"grep -c '^\s*//' "` — el `\s` llegaba a grep como `s` | resuelto v0.0.12 |

---

### BUG-001 · Variables mutables de módulo invisibles en re-exports

- **Módulo:** `召模.zy`
- **Contexto:** Funciones que leen variables mutables de nivel de módulo, llamadas a través de una capa de re-exportación i18n (patrón 3 capas de `I18N.md`).
- **Descripción:** Una función que accede a una variable mutable de módulo (`主机`, `临目`) funciona correctamente cuando se llama directamente (`模::模_检查()`), pero lanza `undefined variable` cuando se llama a través de un módulo de re-exportación (`es::verificar()`). La capa de traducción no preserva el scope del módulo original para las funciones re-exportadas.
- **Caso mínimo:**
  ```
  // 召模.zy
  # .召模 {
      #> { 模_检查 }
      主机 = "http://localhost:11434"
      模_检查() { <~ 主机 }   // accede a variable de módulo
  }

  // i18n/召模_ES.zy
  # .召模_ES {
      <# ../召模 => 模
      #> { 模::模_检查 => verificar }
  }

  // consumidor
  <# ./i18n/召模_ES => es
  es::verificar()   // → Runtime error: undefined variable: '主机'
  ```
- **Workaround:** Diseño sin estado — la configuración viaja como tuple parámetro. Las funciones no acceden a variables de módulo sino a sus parámetros:
  ```
  模_检查(配置) { <~ 配置.主机 $+ "/" ... }
  cfg = 模::模_默认配置()
  es::verificar(cfg)   // ✓ funciona
  ```
- **Propuesta:** El sistema de re-exportación debería preservar el scope del módulo de origen para las funciones re-exportadas, igual que lo hace para las llamadas directas.
- **Estado:** resuelto v0.0.5

---

### BUG-002 · Captura de CLI args `><` no declara la variable en el scope semántico

- **Módulo:** `主程.zy`
- **Contexto:** Construcción `>< identifier` — captura de argumentos de línea de comandos en el tree-walker.
- **Descripción:** El analizador semántico no reconoce `>< 参数列` como una declaración de variable. Todos los usos subsecuentes de `参数列` — incluyendo `总参 = 参数列$#` y accesos dentro de bloques `? {}` — generan `error: undefined variable '参数列'`. El programa ejecuta correctamente en el tree-walker, pero el LSP y `zymbol check` reportan errores.
- **Caso mínimo:**
  ```
  >< 参数列
  总参 = 参数列$#   // → error: undefined variable '参数列'
  ```
- **Workaround:** Pre-declarar la variable con un valor vacío antes de `><`. El semantic analyzer reconoce la asignación inicial y permite los usos posteriores:
  ```
  参数列 = []   // pre-declarar — el runtime sobreescribe con los args reales
  >< 参数列
  总参 = 参数列$#   // ✓ sin error
  ```
- **Propuesta:** `>< identifier` debería registrar `identifier` como variable definida en el scope del analizador semántico, igual que cualquier asignación ordinaria.
- **Estado:** resuelto v0.0.5

---

### BUG-003 · LSP URL-encodea directorios Unicode al resolver rutas de módulos

- **Módulo:** `源码/*.zy`, `源码/国际化/*.zy` — cualquier módulo dentro de un directorio con nombre chino.
- **Contexto:** Importaciones relativas (`<# ./召模 => 模`, `<# ../召模 => 模`) dentro de directorios con nombres en caracteres Unicode.
- **Descripción:** El resolver de módulos del LSP URL-encodea los segmentos chinos de la ruta antes de buscar el archivo en el filesystem. El directorio `源码` se convierte en `%E6%BA%90%E7%A0%81`, produciendo un path que no existe como nombre de archivo literal. El resultado son errores `module-not-found` en el editor para todos los módulos dentro de `源码/` que importan otros módulos del mismo directorio, y para los adapters en `源码/国际化/` que importan desde `源码/`. **El CLI (`zymbol check`, `zymbol run`) resuelve los mismos paths correctamente — el bug es exclusivo del LSP.**
- **Caso mínimo:**
  ```
  // archivo: 源码/译文.zy
  <# ./召模 => 模   // LSP busca %E6%BA%90%E7%A0%81/召模.zy → not found
                    // CLI busca 源码/召模.zy → found ✓
  ```
- **Workaround:** Ninguno disponible sin renombrar el directorio a ASCII. El tool funciona correctamente en ejecución; los errores son únicamente visuales en el editor.
- **Propuesta:** El resolver de módulos del LSP debe normalizar las rutas usando el path del filesystem directamente (sin URL-encoding) al construir rutas absolutas desde importaciones relativas.
- **Estado:** resuelto v0.0.5

---

### BUG-004 · Aridad de `alias::fn` no verificada: el test estaba roto en TW y pasaba en VM

- **Módulo:** `测试/test_析答.zy`
- **Contexto:** Llamada `答::答_解析(净响应, 临目)` — la función se declara `答_解析(原文)`, con un solo parámetro.
- **Descripción:** El test pasaba `临目` (directorio temporal) como segundo argumento en cinco llamadas, resto de una firma anterior. `zymbol check` daba el fichero por bueno, porque la verificación de aridad solo miraba llamadas a funciones locales, no la forma `alias::fn`. El resultado es que el test **estaba roto en el tree-walker** (`Runtime error: function expects 1 arguments, got 2`) y **pasaba en la VM por accidente**: la VM no verificaba la aridad y descartaba el argumento sobrante.
- **Caso mínimo:**

  ```
  // 析答.zy
  # 析答 {
      #> { 答_解析 }
      答_解析(原文) { <~ 原文 }
  }

  // llamada
  <# ./析答 => 答
  >> 答::答_解析("a", "b") ¶   // check: sin errores · TW: lanza · VM: ejecuta e ignora "b"
  ```

- **Workaround:** Ninguno necesario — se corrigieron las cinco llamadas quitando `临目`, y con ellas la variable, que ya no se usaba.
- **Propuesta:** Verificar la aridad también en la forma `alias::fn`, y hacer que la VM falle donde falla el tree-walker.
- **Estado:** resuelto v0.0.8 — `crates/zymbol-semantic/src/call_arity.rs`; el desajuste es error semántico fatal antes de ejecutar, en las tres formas de llamada y en ambos motores. Ver `interpreter/REFERENCE.md` L28 y `interpreter/tests/arity/`. Descubierto barriendo el workspace tras el mismo fallo en `ZethyCLI/main.zy:100` (`ZethyCLI/BUGS.md` BUG-08).

---

### BUG-005 · `\s` en un grep perdía la barra, y no se contaban los comentarios con sangría

- **Módulo:** `字审/解析.zy` (`解_统计行数` y `解_提取函数`)
- **Contexto:** `注释行 = <\ "grep -c '^\s*//' " 路径 " || echo 0" \>`, y lo mismo para las líneas en blanco (`'^\s*$'`) y para descartar comentarios al extraer funciones (`grep -v '^\s*//'`, `grep -v '^\s*#'`).
- **Descripción:** Un String de Zymbol dejaba pasar sin aviso un escape que no conoce, y se quedaba con la letra sin la barra: `"\s"` era `"s"`. grep recibía `^s*//`, «cero o más eses y luego `//`», que sólo casa con un comentario pegado al margen. **Un comentario con sangría no se contaba**: en un fichero con uno al margen y otro sangrado, el recuento daba 1 en vez de 2 (reproducido el 2026-12-07). Y una línea con sólo espacios no contaba como blanca.
- **Caso mínimo:**

  ```
  x = 1
      // con sangría
  // al margen
  ```

  `<\ "grep -c '^\s*//' f.zy" \>` daba `1`; `<\ "grep -c '^\\s*//' f.zy" \>` da `2`.

- **Workaround:** Ninguno: el error no se veía.
- **Propuesta:** Que un escape desconocido sea un error, como ya lo era en un Char.
- **Estado:** resuelto v0.0.12 — D-30 (C-1 de `zymbol-design/CHARACTERS.md`, decidida por el autor el 2026-12-07): un solo juego de escapes para Char y String (`\n \t \r \0 \\ \' \" \{ \}`), y cualquier otro es un error antes de ejecutar, en los cuatro motores. Las cuatro apariciones se corrigieron a `\\s`. Encontrado al barrer el workspace para C-1: de once escapes desconocidos en Strings, nueve querían conservar la barra para otro programa.

---

## GAP — Capacidad ausente en el lenguaje

Construcciones o comportamientos que otros lenguajes tienen, que se necesitan para completar ZyAudit pero que Zymbol aún no implementa. No se consideran bugs — son características pendientes.

| ID | Módulo | Capacidad ausente | Estado |
|----|--------|-------------------|--------|
| [GAP-001](#gap-001--bounds-aritméticos-en-slices) | `解析.zy` | Expresiones aritméticas como bounds en `$[start..end]` | resuelto v0.0.5 |
| [GAP-002](#gap-002--expresión-parentizada-como-ítem-de-) | `解析.zy` | Expresión parentizada como ítem de `$++` | resuelto v0.0.5 |
| [GAP-003](#gap-003--warning-ambiguous-lifetime-en-variables-de-iteración-) | todos | Warning `ambiguous lifetime` en toda variable de iteración `@ var:array` | resuelto v0.0.9 |

---

### GAP-001 · Bounds aritméticos en slices

- **Módulo:** `解析.zy`
- **Capacidad ausente:** Usar expresiones aritméticas directamente como extremos del operador slice `$[start..end]`. Actualmente solo acepta literales enteros o identificadores simples.
- **Caso de uso en ZyAudit:** Parsear salida de `grep -n` requiere calcular posiciones dinámicas: tomar los caracteres antes del `:` (`$[1..p-1]`) y después (`$[p+1..-1]`), donde `p` es el índice encontrado con `$??`.
- **Workaround actual:** Pre-calcular los bounds en variables intermedias antes del slice:
  ```
  // FALLA — aritmética inline en bounds:
  // nlin = linea$[1..p-1]   ← parse error

  // CORRECTO — pre-calcular:
  pend = p - 1
  pst  = p + 1
  nlin  = linea$[1..pend]
  resto = linea$[pst..-1]
  ```
- **Propuesta:** Permitir expresiones aritméticas simples (`+`, `-`) dentro de los bounds de slice:
  ```
  nlin  = linea$[1..p-1]    // debería funcionar
  resto = linea$[p+1..-1]   // debería funcionar
  ```
- **Estado:** resuelto v0.0.5

---

### GAP-002 · Expresión parentizada como ítem de `$++`

- **Módulo:** `解析.zy`
- **Capacidad ausente:** El operador `$++` (build string/array) no acepta expresiones parentizadas como ítems. Solo acepta literales, identificadores simples o llamadas a función directas.
- **Caso de uso en ZyAudit:** Convertir el resultado de un postfix operator (`arr$#`) a string directamente dentro de `$++`:
  ```
  // Intento: convertir longitud de array a string en una línea
  nparams = "" $++ (pparts$#)   ← parse error
  ```
- **Workaround actual:** Variable intermedia para el valor parentizado:
  ```
  // CORRECTO:
  cnt     = pparts$#
  nparams = "" $++ cnt
  ```
- **Propuesta:** Que `$++` acepte expresiones parentizadas como ítems, en línea con el comportamiento de `>>`:
  ```
  // >> ya acepta esto correctamente:
  >> "len=" (arr$#) ¶

  // $++ debería aceptar lo mismo:
  s = "len=" $++ (arr$#)
  ```
- **Estado:** resuelto v0.0.5

---

### GAP-003 · Warning `ambiguous lifetime` en variables de iteración `@ var:array`

- **Módulo:** `主程.zy`, `test_解析.zy`, `test_计量.zy` y cualquier archivo con loops `@ var:array`
- **Capacidad ausente:** El analizador semántico emite `warning: ambiguous lifetime for 'X'` para **toda** variable de iteración en un loop `@ var:array { }`, independientemente de si la variable es usada o no, y sin importar si el nombre se repite.
- **Descripción:** El mensaje de ayuda dice `consider using explicit lifetime annotation`, pero en la práctica ningún mecanismo disponible (`\ var` para destrucción explícita, prefijo `_`, variable distinta) suprime el warning. El warning se dispara porque el analizador considera que la variable de iteración es "modificada dentro del loop" (la reasignación ocurre cada iteración), pero esto es comportamiento esperado del mecanismo de loop y no un error del programador.
- **Caso mínimo:**
  ```
  arr = ["a", "b", "c"]
  @ elem:arr {           // → warning: ambiguous lifetime for 'elem'
      >> elem ¶
  }
  ```
- **Workarounds (verificados en v0.0.6):**
  ```
  @ _elem:arr { >> _elem }   // prefijo _ — SÍ suprime el warning (fix v0.0.5)
  elem = ""                  // predefinir antes del loop — SÍ suprime (fix v0.0.5)
  @ elem:arr { >> elem }
  \ elem                     // destrucción explícita post-loop — NO suprime
  ```
  Nota: `_elem` suprime el warning pero NO marca la variable como no-usada,
  aunque se lea dentro del loop — uso aceptable pero contraintuitivo.
- **Propuesta — anotación de lifetime explícita en la cabecera del loop:**
  El warning ya sugiere `consider using explicit lifetime annotation`. La solución es introducir esa sintaxis directamente en el operador `@`, usando `\` (el operador de destrucción existente) adjunto a la variable de iteración para declarar que su lifetime queda acotado a cada iteración del loop:
  ```
  // Sintaxis actual (genera warning):
  @ elem:arr { >> elem ¶ }

  // Sintaxis propuesta (lifetime explícito — sin warning):
  @ elem\:arr { >> elem ¶ }
  //     ^ \ adjunto al nombre declara: "elem vive solo dentro de cada iteración"
  ```
  Esta sintaxis reutiliza el símbolo `\` ya existente en el lenguaje (`\ x` para destrucción explícita) sin introducir nueva vocabulario. El analizador semántico reconocería `var\` en la cabecera de loop como "variable de iteración con lifetime acotado" y no emitiría `ambiguous lifetime`. En loops donde la variable de iteración sí se necesite fuera del bloque (caso legítimo), se usaría la forma sin `\` y el warning actuaría como advertencia real.
- **Estado:** resuelto v0.0.9 — `interpreter` `2b3e800` (2026-08-22, ERROR-ZYB-003 de ZyBank) separó la marca de variable de bucle (`loop_bound`) de la de lifetime ambiguo, que es lo que esta entrada pedía desacoplar. Verificado el 2026-10-25 con `zymbol 0.0.11`: el caso mínimo de arriba da *No errors or warnings*, y `主程.zy`, `测试/test_解析.zy` y `测试/test_计量.zy` dan cero avisos `ambiguous lifetime`. La propuesta `@ elem\:arr` no hizo falta.
- **Estado anterior (hasta el 2026-10-25):** workaround v0.0.5 — el warning **sigue disparándose en v0.0.6** para la forma natural `@ var:arr` con variable de solo-lectura; se suprime con prefijo `_` o predefinición (verificado). Causa raíz en `zymbol-semantic/src/def_use.rs:536-556`: excluir la variable de loop de la auto-destrucción se implementa marcándola `is_ambiguous`, lo que dispara el warning. Eliminar el falso positivo (desacoplar ambas cosas) queda pendiente como decisión de diseño.

---

## ERROR — Error de compilación o runtime no documentado

Errores producidos por el intérprete o compilador que apuntan a una limitación no documentada del lenguaje.

| ID | Módulo | Error producido | Estado |
|----|--------|-----------------|--------|
| — | — | — | — |

---

## IDEA — Propuestas de mejora al lenguaje

Mejoras al lenguaje Zymbol inspiradas directamente en la experiencia de construir en mandarín.

| ID | Área | Resumen | Estado |
|----|------|---------|--------|
| [IDEA-001](#idea-001--raw-strings-para-bashexec-complejo) | sintaxis | Raw strings para BashExec con `{` `}` literales | descartado |

---

### IDEA-001 · Raw strings para BashExec complejo

- **Área:** sintaxis
- **Motivación:** Cualquier BashExec que contenga sintaxis con llaves — awk, jq, funciones de shell, Python inline — requiere escapar manualmente cada `{` como `\{` y cada `}` como `\}`. Esto crea fricción importante al portar comandos existentes y hace el código difícil de leer y comparar contra la documentación de las herramientas externas.

  Ejemplo real de `解_计算深度`:
  ```
  // Lo que se escribe en Zymbol:
  prof = <\ "awk 'BEGIN\{d=0;m=0\}\{for(i=1;i<=length($0);i++)\{c=substr($0,i,1);if(c==\"\{\")\{d++;if(d>m)m=d\}else if(c==\"\}\")\{d--\}\}\}END\{print m\}' '" 路径 "'" \>

  // Lo que el programador quiere escribir (awk nativo, sin escapar):
  // awk 'BEGIN{d=0;m=0}{for(i=1;i<=length($0);i++){...}}END{print m}' file
  ```
- **Propuesta:** Sintaxis de raw string para BashExec que deshabilite la interpolación `{var}` y trate `{` y `}` como literales. La interpolación se expresaría con una sintaxis alternativa:
  ```
  // Propuesta A — delimitador triple o backtick para raw BashExec:
  prof = <\ `awk 'BEGIN{d=0;m=0}{...}END{print m}' '` 路径 `'` \>

  // Propuesta B — bloque raw con ${var} para interpolación explícita:
  prof = <\raw "awk 'BEGIN{d=0;m=0}{...}END{print m}' '${路径}'" \>
  ```
- **Impacto estimado:** Afecta a todo proyecto Zymbol que use BashExec con herramientas como awk, jq, sed, python3 inline, o cualquier script de shell con bloques `{ }`. Reduce la barrera de entrada para integrar comandos existentes sin traducción manual.
- **Decisión:** Descartado. Cambiar la sintaxis de interpolación es un breaking change de alto impacto. Las alternativas evaluadas (`$var`, `$(expr)`, backtick) tienen conflictos con los operadores de colección (`$`) o introducen nueva vocabulario sin justificación suficiente. La interpolación `{var}` se mantiene; `\{` y `\}` son el costo de usar BashExec con herramientas que emplean bloques `{ }`.
- **Estado:** descartado

---

## Resumen de estado

| Categoría | Total | Abiertos | Con workaround | Propuestos | Resueltos | Descartados |
|-----------|-------|----------|----------------|------------|-----------|-------------|
| BUG | 5 | 0 | 0 | 0 | 5 | 0 |
| GAP | 3 | 0 | 0 | 0 | 3 | 0 |
| ERROR | 0 | 0 | 0 | 0 | 0 | 0 |
| IDEA | 1 | 0 | 0 | 0 | 0 | 1 |
| **Total** | **9** | **0** | **0** | **0** | **8** | **1** |

---

## Historial de resoluciones

Entradas movidas aquí cuando pasan a estado `resuelto`.

| ID | Título | Resuelto en | Cómo |
|----|--------|-------------|------|
| BUG-001 | Variables mutables de módulo invisibles en re-exports | v0.0.5 | `FunctionDef` ahora lleva `origin_module_path`; `eval_traditional_function_call` carga el contexto del módulo de origen en lugar del adaptador |
| BUG-002 | `><` no declara variable en scope semántico | v0.0.5 | Añadido `Statement::CliArgsCapture` en `type_check.rs`; `env.define_var` registra el identificador como `Array(String)` |
| BUG-003 | LSP URL-encodea directorios Unicode | v0.0.5 | `uri_to_path` en `workspace.rs` ahora decodifica `%XX` antes de construir el `PathBuf`; función `percent_decode` sin dependencias externas |
| GAP-001 | Bounds aritméticos en slices `$[start..end]` | v0.0.5 | Nuevo `parse_slice_bound()` en `collection_ops.rs` — envuelve `parse_postfix` con aditividad `+`/`-` sin consumir el separador `..` |
| GAP-002 | Expresión parentizada como ítem de `$++` | v0.0.5 | En `parse_string_insert` (`string_ops.rs`): `can_start` ahora incluye `TokenKind::LParen` además de `can_juxtapose()`, sin afectar otras operaciones |
| BUG-004 | Aridad de `alias::fn` no verificada (test roto en TW, pasaba en VM) | v0.0.8 | `call_arity.rs` construye la tabla alias→función→aridad; la consumen `check`, `run`, `build` y el LSP. Fatal antes de ejecutar, en las tres formas de llamada |
| GAP-003 | Warning `ambiguous lifetime` en variables de iteración | v0.0.9 | v0.0.5 sólo dio el workaround (prefijo `_` o variable pre-definida antes del loop). El falso positivo lo quitó v0.0.9 (`2b3e800`): la variable de bucle lleva su propia marca, `loop_bound`, y ya no se marca ambigua. Sin nueva sintaxis |
| BUG-005 | `\s` en un grep perdía la barra | v0.0.12 | D-30: un escape desconocido es error antes de ejecutar, en Char y en String; `字审/解析.zy` escribe `\\s` |

---

## Historial de descartes

Entradas movidas aquí cuando la propuesta se evalúa y se decide no implementar.

| ID | Título | Decisión | Razón |
|----|--------|----------|-------|
| IDEA-001 | Raw strings para BashExec complejo | No implementado | Cambiar la sintaxis de interpolación `{var}` es un breaking change de alto impacto. Las alternativas evaluadas (`$var`, `$(expr)`, backtick) tienen conflictos con los operadores de colección (`$`) o introducen vocabulario nuevo sin justificación suficiente. El costo de escapar `\{` y `\}` en BashExec se acepta como comportamiento permanente. |
