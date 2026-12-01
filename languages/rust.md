## Crear nuevo proyecto
`cargo new project-name`

## Compilar y ejecutar proyecto
- `cargo build` compila el proyecto y genera un binario ejecutable en `/target/debug/project-name`

Para ejecutar el binario escribe `/target/debug/project-name`

- `cargo run` compila y ejecuta el proyecto con un solo comando

- `cargo check` verifica rápidamente si el código compila y se salta el paso de crear un ejecutable (es mucho más rápido que `cargo build` o `cargo run`)

- `cargo build --release` compila y optimiza el proyecto para producción. Además, crea un binario ejecutable en `/target/release/project-name`


## Variables
Las variables en rust por defecto son inmutables (su valor no puede cambiar).

`let x = 5;`

Para hacer una variable mutable se le añade la palabra reservada `mut` (el nuevo valor asignado a la variable debe ser del mismo tipo que el valor anterior)

`let mut x = 5;`
`x = 6;`

En rust, también existen las constantes. Éstas, a diferencia de las variables, no admiten ser mutadas con `mut`.
Por convención las constantes se escriben en mayúsculas, y separadas por `_` en caso de más de una palabra.

`const SECRET_NUMBER = 2;`

### Mutar tipo de dato de la variable | Shadowing
`mut` no permite mutar la variable con un nuevo valor que tenga un tipo de dato distinto al que ya poseía. Para ello podemos definir de nuevo la variable y darle otro valor

```rs
fn main() {
    let x = 5;

    let x = x + 1;

    {
        let x = "Hola";
        println!("The value of x in the inner scope is: {x}");
    }

    println!("The value of x is: {x}");
}
```
El código devolverá:
The value of x in the inner scope is: hola
The value of x is: 6



## Rules
- usa snake_case para nombrar archivos de rust
- las constantes se escriben en mayúsculas, y separadas por `_` en caso de más de una palabra.
