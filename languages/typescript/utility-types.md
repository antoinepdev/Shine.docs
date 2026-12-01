# Utility Types

Transforman la forma de un objeto.

> Las expresiones anidadas se leen **de adentro hacia afuera**: `Partial<Pick<T, K>>` → primero el `Pick`, después el `Partial`

## Leyenda
- T: el tipo original
- K: las keys
- U: otro tipo para comparar
- |: unir dos keys


## Utility types para objectos
### Pick

`Pick<T, K>`: quedarse con solo las keys elegidas

```typescript
type SoloTitulos = Pick<IMovieInput, 'title_cas' | 'title_lat'>
// → { title_cas: string; title_lat: string }
```

### Omit

`Omit<T, K>` — sacar las llaves elegidas (lo inverso a Pick)

```typescript
type SinDescripcion = Omit<IMovieInput, 'description'>
// → IMovieInput sin description
```

### Partial

`Partial<T>` — todas las llaves pasan a ser opcionales

```typescript
type PeliculaParcial = Partial<IMovieInput>
// → { title_en?: string; title_cas?: string; ... todo con ? }
```

### Required

`Required<T>` — todas las llaves pasan a ser obligatorias (lo inverso a Partial)

```typescript
type PeliculaCompleta = Required<IMovieInput>
// → todos los ? desaparecen
```

### Readonly

`Readonly<T>` — todas las llaves pasan a ser de solo lectura

```typescript
type PeliculaCongelada = Readonly<IMovieInput>
// asignar movie.title_en = 'X' → ❌ error de TS
```

### Record

`Record<K, T>` — un objeto cuyas llaves son `K` y cuyos valores son `T`

```typescript
type PorIdioma = Record<'cas' | 'lat', boolean>
// → { cas: boolean; lat: boolean }

type NombrePorIdioma = Record<'cas' | 'lat', string | undefined>
// → { cas: string | undefined; lat: string | undefined }
```

## Utility types para union types

### Exclude

`Exclude<T, U>` — quitar de la unión los miembros que sean asignables a `U`

```typescript
type SinLat = Exclude<'cas' | 'lat' | 'unknown', 'lat'>
// → 'cas' | 'unknown'
```

### Extract

`Extract<T, U>` — quedarse con los miembros asignables a `U` (inverso a Exclude)

```typescript
type SoloIdiomas = Extract<'cas' | 'lat' | 'unknown', 'cas' | 'lat'>
// → 'cas' | 'lat'
```

### NotNullable

`NonNullable<T>` — quitar `null` y `undefined` de la unión

```typescript
type SinVacios = NonNullable<string | null | undefined>
// → string
```

## Utility types para functions

### ReturnType

`ReturnType<T>` — el tipo de retorno de la función

```typescript
type Resultado = ReturnType<typeof getLanguage>
// → 'latino' | 'castellano' | undefined
```

### Parameters

`Parameters<T>` — el tipo de los parámetros (como tupla)

```typescript
type Argumentos = Parameters<typeof toPascalCase>
// → [text: string]
```

### Awaited

 `Awaited<T>` — "destapa" una Promesa

```typescript
type Idioma = Awaited<ReturnType<typeof getLanguage>>
// getLanguage devuelve Promise<'latino' | 'castellano' | undefined>
// → 'latino' | 'castellano' | undefined (sin la Promise)
```

Hay que usarla cuando el tipo ya viene envuelto en `Promise` y necesitás el valor adentro.
