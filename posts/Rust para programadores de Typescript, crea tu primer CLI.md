---
id: 530a6631-73af-4526-8602-50e5b057c4fc
title: Rust para programadores de TypeScript, crea tu primer CLI
tags: []
pinned: false
created: 2026-12-24T05:04:17.374751512+00:00
modified: 2026-12-29T18:36:51.369501748+00:00
---
# Rust para programadores de TypeScript, crea tu primer CLI

Soy programador backend, trabajo con TypeScript todo el tiempo. La semana pasada decidí darle una oportunidad a Rust y crear una mini CLI para gestionar mis finanzas personales y esto fue lo que aprendí:

> Este post no es un manuscrito sagrado, son las notas de alguien que recién está aprendiendo Rust al igual que tú, si encuentras algún error me encantaría que me lo hicieras saber. Por cierto, al final del post te dejé tips para potenciar tu aprendizaje y recursos recomendados ♥️

Antes que nada asumo que tienes instalado Rust, si no, ve a [https://rust-lang.org/es/tools/install/](https://rust-lang.org/es/tools/install/) y sigue la guía de instalación (es bastante sencillo).

## Estructura y ejecución del proyecto

Al instalar Rust se instala automáticamente `cargo`, que es el gestor de paquetes de Rust y quien nos permite compilar, crear ejecutables e instalar dependencias en nuestro código. Es el `npm` de Rust.

Para crear un nuevo proyecto ejecuta `cargo new tu-proyecto`, esto creará una carpeta `tu-proyecto` que tendrá la siguiente estructura:

```text
.
├── Cargo.toml → contiene información sobre el proyecto y las dependencias (es el package.json de Rust)
└── src
    └── main.rs → el entry point de nuestro proyecto
```

Para correr el proyecto ejecuta `cargo run`, esto compilará y ejecutará el proyecto. Usa `cargo check` si solo quieres ver si el proyecto compila, es mucho más rápido que `cargo run` y `cargo build` ya que no genera el ejecutable. Al ejecutar alguno de estos comandos creará en el proyecto una carpeta `/target`, por ahora solo debes saber que creará un binario ejecutable de tu proyecto en `/target/debug/tu-proyecto`.

## Sintaxis básica

```rust
// la función main es el punto de entrada de nuestro programa, es obligatoria en todo proyecto
fn main() {
  println!("Bienvenido a Rust") // println!() es el console.log de Rust
}
```

La sintaxis básica de Rust es similar a TypeScript en varios aspectos:

- `{}` para crear bloques de código
- `let` para definir variables (aunque por defecto, las variables en Rust son inmutables, ya lo veremos más adelante)
- `;` obligatorio (excepto en la última línea de un bloque de código)

Pero en cuanto a conceptos, son lenguajes bastante distintos:

- Rust tiene tipado estático y fuerte. TypeScript también comprueba tipos en compilación, pero esos tipos desaparecen al ejecutar el programa y puedes saltártelos con `any` o con casts. En Rust, si los tipos no encajan, el programa directamente no compila, y esas garantías se mantienen en tiempo de ejecución (salvo que uses `unsafe`). Además, Rust casi no tiene coerciones implícitas entre tipos.
- Usa siempre `"` para cadenas de texto y `'` para caracteres, por ejemplo `'a'`

Como te mencioné antes `println!` es el `console.log` de Rust; el signo `!` representa una macro (no te asustes). Una macro es, en esencia, código que escribe código. Al compilar, el compilador cambia `println!` por más código. No es necesario que profundices, por ahora solo quédate con el concepto.

También puedes imprimir en consola usando `print!`, la diferencia entre ambos es que `println!` añade un salto de línea a la impresión. Tanto `print!` como `println!` solo admiten como primer parámetro una cadena de texto; si quieres imprimir otro tipo de dato, por ejemplo un número, usa `{}` de la siguiente forma:

```rust
fn main() {
    let mi_numero = 2;
    println!("{mi_numero}") // puedes pensar en {} como el ${} de Rust
}
```

Ten en cuenta que `{}` solo acepta tipos de datos primitivos (números, cadenas de texto, booleanos, caracteres, entre otros). No acepta arrays, ni tuplas ni structs (veremos más adelante dichos tipos de datos); en realidad acepta todos los datos con `trait Display`, pero esto es un concepto mucho más avanzado, así que por ahora quédate con que solo acepta primitivos. También puedes imprimir de la siguiente manera:

```rust
fn main() {
    let edad = 19;
    let cantante_favorito = "Fito Páez";
    println!(
        "Mi cantante favorito es {} y tengo {} años",
        cantante_favorito, edad // CUIDADO, el orden importa
    ) // Mi cantante favorito es Fito Páez y tengo 19 años
}
```

## Tipos de datos

| Tipo de dato | Valores que almacena |
| --- | --- |
| `u32` | enteros positivos (de 0 a **4294967295**) |
| `i32` | enteros positivos y/o negativos (de **-2147483648 a 2147483647**) |
| `f64` | flotantes |
| `bool` | booleanos |
| `String` | cadenas de texto |
| `char` | un carácter |

Por si aún no te ha quedado claro, `i32` proviene de `integer de 32 bits`. Por cierto, la `u` en `u32` significa `unsigned integer`. Existen otros valores además del `32`, por ejemplo: `i64`, `u128`, `u16`, etcétera. Mientras mayor sea el número de bits, mayor será el número máximo admitido.

Por norma general:

- usa `u32 o i32` para tipar la mayoría de números enteros positivos (en lo personal me gusta usar `u32`)
- usa `u64` si trabajas con números muy grandes, por ejemplo `unix timestamps`
- si tu programa trabaja con números negativos usa `i32` o `i64` según corresponda.
- si tu programa trabaja con decimales usa `f64` (ten en cuenta que usar `f32` puede reducir la precisión del decimal, por ello usa `f64` a menos que no te importe).

> Existen muchísimos más tipos de datos, pero con esta tabla tendrás resuelto el 90% del tipado de tu proyecto.

## Variables en Rust (mutación)

Las variables en Rust por defecto son inmutables (su valor no puede cambiar), además deben ser declaradas dentro de un bloque de código (`{}`):

> En los siguientes bloques de código se asume que se está escribiendo dentro de la función main, por lo que están dentro de un bloque de código.

```rust
let x: i32 = 5; // Rust, al igual que TypeScript, infiere el tipado, así que no es obligatorio en este caso escribir :i32
x = 6 // tira error
```

Para hacer una variable mutable se le añade la palabra reservada `mut` (el nuevo valor asignado a la variable debe ser del mismo tipo que el valor anterior)

```rust
let mut x = 5;
x = 6;
println!("{x}"); // 6
```

> Usa snake_case para nombrar variables y archivos en Rust

En Rust, también existen las constantes. Estas, a diferencia de las variables, no admiten ser mutadas con `mut` y no infieren el tipado, por lo que debes declararlo explícitamente (arrojará error si no lo haces). Además, pueden ser declaradas sin estar dentro de un bloque de código. Por convención las constantes se escriben en mayúsculas, y separadas por `_` en caso de más de una palabra. Úsalas para guardar números mágicos, valores de configuración y tamaños de arrays.

`const SECRET_NUMBER: u32 = 2;`

## Arrays y tuplas

Los arrays, a diferencia de TypeScript, no permiten modificar su tamaño inicial. Además, solo admiten un tipo de dato. Al igual que en TS puedes acceder a un elemento de un array con `nombre_array[índice]`.

```rust
// para tipar un array se usa [<tipo de dato>; <cantidad de elementos>]
let user_ids: [u32; 4] = [10, 22, 34, 20];

user_ids[3] // devuelve 20
```

Las tuplas son arrays de Rust que admiten distintos tipos de datos. Para acceder a un elemento de una tupla se usa `nombre_tupla.índice`.

```rust
let users: (String, u32) = ("Antoine".to_string(), 19);
users.0 // devuelve Antoine
```

> Fíjate cómo en el código anterior a la cadena de texto `"Antoine"` le añado `.to_string()`, por ahora solo debes saber que todas las cadenas de texto que creas definiéndolas entre `"` no son de tipo `String` sino `&str`, por ello es necesario el `.to_string()`, si no, Rust se quejaría por el error de tipado. Más adelante veremos cuándo usar `String` y cuándo `&str`.

## Control de flujo

### Condicionales

```rust
// condicionales en Rust
let is_blue = true;
let is_red = false;

if is_blue && is_red {
  println!("Es bicolor")
} else if is_blue {
  println!("Es azul")
} else {
  println!("No es azul")
}
```

Como habrás notado en el código anterior es bastante similar a TypeScript pero con matices. En Rust, no es necesario poner entre paréntesis la condición que evalúa el condicional. Además, un detalle importantísimo es que **las condicionales en Rust solo evalúan datos booleanos**.

```rust
let usuario = "Antoine";
if usuario {
  println!("El nombre del usuario es: {usuario}")
}
// Este código tira un error ya que usuario es una cadena de texto, por ello, no se puede evaluar
```

### Bucles

Al igual que en TypeScript, existen `break` y `continue` para interrumpir un bucle.

```rust
// bucles en Rust

// bucle loop (genera un bucle infinito, tú debes manejar la salida usando break o return)
let mut i: u32 = 0;
loop {
    if i > 100 {
        break;
    }
    println!("Hola");
    i += 1;
}

let mut j = 0;
// bucle while
while j < 50 {
    println!("Hola");
    j += 1;
}

// for in de toda la vida
let user_ids: [u32; 4] = [1, 2, 3, 20];
for id in &user_ids {
    println!("{id}");
}

// range for
for numero in 1..100 {  // imprime desde el 1 hasta el 99 (el 100 no se incluye)
    println!("{numero}");
}
```

## Funciones

```rust
fn calculate_percent(total_amount: i32, percent: i32) -> i32 {
    let total_percent = 100;
    total_amount * percent / total_percent // en Rust la última línea de una función es el valor que retorna, asegúrate de no ponerle ';'; si no, retornará () y el compilador te marcará el error
}
```

## Structs: los objetos de Rust

Un struct es el equivalente a una `clase` en TypeScript; para crear un objeto en Rust es necesario crear primero un struct y luego crear una instancia a partir de dicho struct:

```rust
struct Bucket {
  name: String,
  percent: u32,
}

let bucket = Bucket {
    name: "Emergencias".to_string(),
    percent: 10,
};

bucket.name // "Emergencias"
```

Los structs en Rust no solo pueden tener propiedades, sino también métodos:

```rust
const FULL_PERCENT: u32 = 100;
impl Bucket {
    fn calculate_percent_amount(&self, total_amount: u32) -> u32 {
        total_amount * self.percent / FULL_PERCENT // como no tiene `;` el resultado de dicha operación es el valor que retorna la función
    }
}
```

El código anterior quiere decir que el struct `Bucket` va a tener el método `calculate_percent_amount` el cual va a recibir por parámetro un `total_amount`. Seguramente te estarás preguntando por `&self`: es el `this` de Rust (seguramente tampoco te suene `this` en JavaScript si no estás familiarizado con la Programación Orientada a Objetos). Lo que debes tener claro es que aunque `&self` se defina en los parámetros de la función, la función solo admite un parámetro `total_amount: u32`; si quisieras llamar a la función harías:

```rust
bucket.calculate_percent_amount(1000) // en este caso devolvería 100 ya que es 10% de 1000
```

## Construyendo el CLI

> Ya casi tienes todos los conocimientos necesarios para construir el CLI, los conceptos restantes te los explicaré por el camino.

La idea de este CLI es gestionar mis ganancias; verás, divido mis ganancias en cuatro áreas distintas (Emergencias, gastos del hogar, caprichos e inversiones). El objetivo es que al pasarle las ganancias totales, el CLI automáticamente me diga la cantidad de dinero que debo destinar a cada área. ¡Bien, empecemos!

Primero crearemos el proyecto con `cargo new mi-cli`, soy fan del código modular así que dentro de `src/` crearé un archivo `buckets.rs`.

En dicho archivo implementaré toda la lógica de las áreas (en el mundo de las finanzas bucket significa área):

```rust
const FULL_PERCENT: u32 = 100;

struct Bucket {
  name: String, // nombre del área
  percent: u32, // porcentaje destinado a dicha área
}

impl Bucket {
  fn calculate_percent_amount(&self, total_amount: u32) -> u32 {
    total_amount * self.percent / FULL_PERCENT
  }
}

fn get_buckets() -> [Bucket; 4] {
  // como la última línea sin `;` de la fn es el array, la fn devuelve dicho valor
  [
    Bucket { name: "📈 Investments".to_string(), percent: 20 },
    Bucket { name: "🔒 Emergencies".to_string(), percent: 10 },
    Bucket { name: "🏡 Household Expenses".to_string(), percent: 50 },
    Bucket { name: "🥂 Splurges".to_string(), percent: 20 },
  ]
}
```

Ahora necesito exportar `get_buckets` para llamarlo desde mi entry point (main.rs) y obtener los buckets.

## Import y Exports en Rust, viva el código modular

En Rust, si queremos importar código usamos la palabra reservada `mod` seguido del nombre del archivo sin la extensión `.rs`, si queremos exportar código usamos la palabra reservada `pub` (abreviatura de public, público en español). Sé que estarás pensando que con ponerle `pub` delante de la función `get_buckets` bastaría y la verdad es que en un principio sí, pero con matices:

```rust
pub fn get_buckets() -> [Bucket; 4] {
  // ...
}
```

Para importar get_buckets en `main.rs` primero hacemos:

```rust
mod buckets; // se escribe fuera de la fn main
```

Esto nos permitirá acceder a todo el código que hayamos exportado con `pub` en dicho archivo. Podemos acceder usando `buckets::nombre_de_lo_que_queremos_obtener`, en este caso sería `buckets::get_buckets()`.

Sin embargo, aunque obtuvimos todos los `buckets` no podemos acceder a las propiedades de ningún bucket:

```rust
mod buckets;

fn main() {
  for bucket in buckets::get_buckets() {
    println!("{}", bucket.name) // Error: field `name` of struct `Bucket` is private field
  }
}
```

Por defecto, las propiedades y métodos de un `struct` solo son accesibles en el módulo donde fueron definidos (en este caso en `src/buckets.rs`), por lo que si intentamos acceder a ellas nos dirá que el campo es privado. Para convertir un campo en público también debemos usar `pub`. Además, la función `get_buckets` devuelve un array de `Bucket` (`[Bucket; 4]`), por lo que también necesitaremos definir el struct entero como `pub` si no, arrojará `type Bucket is private`.

En nuestro `buckets.rs` nos interesa usar el método `calculate_percent_amount`, y la propiedad `name` de nuestros buckets por ello los volveremos públicos. No nos interesa que `percent` sea público, ya que solo se usa dentro de `calculate_percent_amount` mediante `&self`.

> Sé que esta parte puede ser bastante confusa, sobre todo si no dominas POO, por lo que si te quedó alguna duda, asesórate con la IA

Así quedaría finalmente nuestro `src/buckets.rs`:

```rust
const FULL_PERCENT: u32 = 100;

pub struct Bucket {
  pub name: String,
  percent: u32,
}

impl Bucket {
  pub fn calculate_percent_amount(&self, total_amount: u32) -> u32 {
    total_amount * self.percent / FULL_PERCENT
  }
}

pub fn get_buckets() -> [Bucket; 4] {
  [
    Bucket { name: "📈 Investments".to_string(), percent: 20 },
    Bucket { name: "🔒 Emergencies".to_string(), percent: 10 },
    Bucket { name: "🏡 Household Expenses".to_string(), percent: 50 },
    Bucket { name: "🥂 Splurges".to_string(), percent: 20 },
  ]
}
```

### Vamos a por main.rs

```rust
mod buckets;

fn main() {
  let earnings = 4000;

  for bucket in buckets::get_buckets() {
    let amount = bucket.calculate_percent_amount(earnings);
    println!("{}: {amount}", bucket.name)
  }
}
```

Así quedaría en un principio: recorremos todos los buckets y por cada bucket calculamos la cantidad de dinero destinada y la imprimimos junto al nombre del bucket. Sin embargo, `earnings` solo funciona con 4000, por lo que cada vez que queramos enviar una cantidad de ganancias distintas a 4000 tendríamos que actualizar la variable, lo cual no es ni medianamente escalable. Por ello usaremos la librería estándar para recibir datos por línea de comandos: `clap`.

### Clap

Clap es la librería más utilizada para crear CLIs en Rust. Dentro de las features más destacables de Clap se encuentran:

- mapeo directo de tipos: defines los tipos en un Struct y Clap valida automáticamente que los argumentos que pasa el usuario cumplan con dicho tipado
- generación automática de --help
- generación de --version
- generación de autocompletado para shells (Bash, Zsh, Fish y PowerShell)

En este post no nos meteremos de lleno en Clap, ya que el objetivo es aprender los fundamentos de Rust, sin embargo, sí que tocaremos algo de código. El primer paso es instalar Clap, puedes instalar cualquier dependencia en Rust usando `cargo add <nombre de la dependencia>`.

```bash
cargo add clap --features derive # olvida por ahora lo de --features derive
```

Una vez instalado asegúrate que se refleje en tu `Cargo.toml` de la siguiente manera:

```toml
[dependencies]
clap = { version = "4.6.10", features = ["derive"] }
```

Ahora crearemos un archivo `cli.rs` dentro de `src/` que se encargará de toda la lógica de Clap:

```rust
use clap::Parser;

#[derive(Parser)]
pub struct Cli {
  #[arg(short, long)]
  pub earnings: u32,
}

pub fn get_cli_args() -> Cli {
  Cli::parse()
}
```

Por ahora no es necesario que entiendas el código anterior, como te dije previamente, el objetivo de este post es que aprendas Rust, no Clap y siéndote sincero, actualmente ni yo entiendo muy bien cómo funcionan los `derive` (recuerda que solo llevo una semana con Rust jajaj), solo enfócate en que los fields que pongas adentro del struct serán los argumentos que recibirá tu CLI y `#[arg(short, long)]` permite llamar a dichos argumentos tanto por su nombre largo (el nombre completo del field, en este caso `earnings`) o por su nombre corto (la primera letra del field, en este caso `e`). Además debes saber que `Cli::parse()` es quien se encarga de leer los argumentos escritos por los usuarios, validar y parsear los tipos de datos, si todo está correcto devuelve una instancia de `Cli`, si no, avisa al usuario de que escribió mal el comando.

Por último, en `src/main.rs` importaríamos nuestro archivo `cli.rs` y modificaríamos el valor de la variable `earnings` con el valor obtenido vía CLI:

```rust
mod buckets;
mod cli;

fn main() {
  let earnings = cli::get_cli_args().earnings;

  for bucket in buckets::get_buckets() {
    let amount = bucket.calculate_percent_amount(earnings);
    println!("{}: {amount}", bucket.name)
  }
}
```

Listo, eso es todo. Ahora, al ejecutar el programa de alguna de las siguientes maneras, imprimirá qué cantidad debes destinar a cada área:

```bash
cargo run -- --earnings 100
cargo run -- --earnings=100
cargo run -- -e 100
cargo run -- -e100
```

> Se usa `cargo run -- --earnings 100` en vez de `cargo run --earnings 100` ya que `cargo run` usa sus propias opciones (`--release`, `--bin`, etc.). Para pasarle argumentos a **tu binario**, debes separarlos con `--`

Si quieres que tu programa sea un binario global al que puedes acceder desde cualquier ruta, usa `cargo install --path .` desde la misma carpeta donde está tu `Cargo.toml`, el nombre del binario será el nombre del paquete definido en `Cargo.toml`. Ahora podrás llamar a tu programa con:

```bash
tu-programa --earnings 100
tu-programa --earnings=100
tu-programa -e 100
tu-programa -e100
```

## Tips para aprender Rust

- Itera con la IA: vuelca tus dudas con la IA contándole tus dudas mediante audios (así evitas la fricción que te puede generar escribir todo) y cuando creas haber entendido los conceptos explícaselos en un audio con tus palabras y deja que te corrija, personalmente es la técnica que más uso cuando quiero aprender cualquier cosa
- Léete el libro: *The Rust Programming Language es el libro oficial de Rust (está disponible en español), no le tengas miedo, está sumamente bien escrito.*
- *A programar se aprende programando: de nada te sirve leer 30 posts y ver 40 vídeos si no picas código*
- *La IA en solo lectura: no dejes que la IA pique código, lo que no entiendas se lo mandas y le dices que te explique el por qué; asegúrate de leer primero el error antes de consultar la IA, muchos errores en Rust te proponen la solución, además de decirte qué ocurre*
- *Escribe lo que aprendes: no creerás la cantidad de dudas nuevas que me surgieron escribiendo este post, cuando escribes, obligas al cerebro a pensar más sobre el tema, por lo que casi siempre salen preguntas que no te habías hecho, lo que te obliga a aprender más sobre un tema*

## ¿Qué sigue?

Me alegra que hayas llegado hasta aquí (es mi primer post jajaj), te recomiendo encarecidamente que hagas tus miniscripts en Rust y así vas aprendiendo mientras construyes, eso sí debes sí o sí ver:

- Ownership y Borrowing (OBLIGATORIO, ES EL CORE DE RUST)
- Diferencia entre String y &str (y saber cuándo usar cada uno)
- Vectores
- Lo que necesites para desarrollar tu programa

## Código final y próximos posts

Puedes ver el código final del proyecto en GitHub: [antoinepdev/shine-buckets](https://github.com/antoinepdev/shine-buckets).

Este es mi primer post, pero no pienso quedarme aquí: voy a seguir subiendo artículos sobre Rust y continuando el proyecto con lo que vaya aprendiendo. Si te interesa acompañarme, suscríbete para recibir los próximos.

## Recursos recomendados

- [El Lenguaje de Programación Rust (libro oficial)](https://book.rustlang-es.org/)
- [CD: El mejor canal de YouTube enfocado en Rust que he encontrado hasta la fecha](https://www.youtube.com/channel/UCDkjOIZUe8J693ALRB_-XPA) (me gusta porque explica los conceptos no el código, considero que es una total pérdida de tiempo ver un tutorial en YouTube para aprender la sintaxis de un lenguaje teniendo ya experiencia programando, si quieres ver la sintaxis simplemente pídele a la IA que te muestre, te ahorrarás un montón de tiempo)
- [El subreddit de Rust](https://www.reddit.com/r/rust/) (es realmente inspirador ver todo el software nuevo y útil que se está creando con Rust)
