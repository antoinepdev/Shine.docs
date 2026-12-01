# Clean Architecture

## Folder structure

app/
  src/
    entities/
      User.ts
      Movie.ts
    ports/
      MovieRepository.ts
      UserRepository.ts
    use-cases/
      movies/
        saveMovie.ts
        deleteMovie.ts
      users/
        saveUser.ts
        updateUser.ts
      errors.ts # Se definen los errores de aplicación
    infrastructure/
      env.ts # variables de entrono
      zod/
        parseEnv.ts # validar env variables
      pg/
        pgMovieRepository.ts
        pgUserRepository.ts
      fs/
        utils/
          constants.ts # constantes que solo fs use
          buildMovie.ts
        fsMovieRepository.ts
        fsUserRepository.ts
    utils/
      constants.ts
    index.ts # importa env vars desde infrastructure/env.ts, usa el patron composition root y crea una instancia de cada use-case e infrastructure y le pasa la infrastructure al use-case

## Capas

**Layer scope**:

Capa         Capa de las que depende
entities
ports           entities
use-case        entities, ports
infrastructure  entities, ports

### Entities
  - clases que reflejan las entidades del negocio
  - un archivo por entidad
  - se validan las reglas de negocio que debe cumplir la entidad, si las tiene (ejemplo age > 18)
  - las validaciones se hacen en el constructor antes de hacer this.age = age
  - se inserta lógica de negocio que dependa exclusivamente de la entidad (ejemplo getAgeInHours)
  - las entidades NO DEBEN depender de capas externas

### Ports
  - interfaces que establecen un contrato entre los use-cases y la infrastructure
  -

### Use cases
  - clases que representan los casos de uso de nuestra app
  - un archivo por use-case
  - los use-cases dependen exclusivamente de las entities y de los ports
  - el resto de las dependencias se inyectan vía constructor (variables de entorno, y ports)
  - un use-case NUNCA DEBE importar código de la capa de infrastructura, siempre debe usar el port.
  - todos las propiedades que reciba un use-case vía constructor deben ser privadas, solo se exponen los métodos

### Infrastructure
  - repositorios que llaman a servicios externos (bases de datos, apis, librerías, etc...)
  - una carpeta por tecnología; una clase por repositorio
  - siempre deben implementar un port

### Utils
  - se definen constantes y helpers
  - puede existir en todas las capas siempre y cuando los helpers y constantes creados solo sean usados en un scope igual o menor al que fueron creados

## Feature flow
  1. entities: Se crean o se modifican las entities necesarias
  2. ports: Se crean o se modifican los ports necesarios
  3. use-cases: Se crean o se modifican los use-cases
  3. infrastructure: En caso de ser necesario se añaden las env variables, las utils y se crean o se modifican los repositorios
  5. index.ts: Se instancian las clases, se importan las env
