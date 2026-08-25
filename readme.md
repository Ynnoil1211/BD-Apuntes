# Bases de Datos — Apuntes Maestros

> **Fuentes**: apuntes temáticos de `temas/` (Temas 0-6) consolidados +
> Elmasri & Navathe, _Fundamentos de Sistemas de Bases de Datos_ (Pearson, 2007) como referencia canónica `[cap. N]`.
> **Uso**: documento de referencia navegable. Cada sección lleva prioridad
> (Alta/Media/Baja) para saber qué releer antes de un examen.

---

## Índice

- [Orientación rápida](#orientación-rápida)
- [PARTE I — Introducción y modelo relacional](#parte-i--introducción-y-modelo-relacional)
- [PARTE II — Diseño conceptual: ER y EER](#parte-ii--diseño-conceptual-er-y-eer)
- [PARTE III — Diseño lógico: mapeo a relacional](#parte-iii--diseño-lógico-mapeo-a-relacional)
- [PARTE IV — SQL](#parte-iv--sql)
- [PARTE V — Teoría del diseño: normalización](#parte-v--teoría-del-diseño-normalización)
- [PARTE VI — Metodología práctica y UML](#parte-vi--metodología-práctica-y-uml)
- [PARTE VII — Transacciones](#parte-vii--transacciones)
- [PARTE VIII — Física: almacenamiento, índices y consultas](#parte-viii--física-almacenamiento-índices-y-consultas)
- [Conexiones transversales](#conexiones-transversales)
- [Trampas frecuentes](#trampas-frecuentes)
- [Glosario maestro](#glosario-maestro)
- [Anexo: banco de preguntas](#anexo-banco-de-preguntas)
- [Apéndice: temas fuera de alcance](#apéndice-temas-fuera-de-alcance)

## Orientación rápida

```mermaid
mindmap
  root((Bases de Datos))
    Fundamentos
      Dato · Información · BD · SGBD
      Archivos vs SGBD
      Arquitectura 3 niveles
    Modelo Relacional
      Relación · Tupla · Dominio
      Claves y restricciones
      Álgebra σ π ⋈ ÷
      Cálculo relacional
    Diseño Conceptual
      Entidades · Atributos
      Cardinalidad y participación
      Débiles · EER · Categorías
    Diseño Lógico
      Mapeo pasos 1-9
      Opciones 8A-8D
      EQUIJOIN reconstruye relaciones
    SQL
      DDL · DML · Vistas
      NULLs · JOINs · División
      Seguridad GRANT/REVOKE
    Normalización
      DFs · Clausura X⁺
      1FN → BCNF → 4FN → 5FN
      Descomposiciones sin pérdida
```

```mermaid
graph TD
    P1[PARTE I<br/>Fundamentos y modelo relacional] --> P2[PARTE II<br/>ER y EER]
    P1 --> P4[PARTE IV<br/>SQL]
    P2 --> P3[PARTE III<br/>Mapeo a relacional]
    P3 --> P5[PARTE V<br/>Normalización]
    P1 --> P5
    P4 --> P7[PARTE VII<br/>Transacciones]
    P3 --> P8[PARTE VIII<br/>Física]
    P5 --> P8
```

Ruta de lectura recomendada: I → II → III → V → IV → VII/VIII.
(El álgebra de la Parte I se puede releer justo antes de la Parte IV.)

---

# PARTE I — Introducción y modelo relacional

> Fuentes: Temas 1 y 0; Elmasri caps. 1-2, 5-6. Prioridad: Media (I.1-I.4),
> Alta (I.5-I.7).

## I.1 Definiciones básicas — Prioridad: Media [cap. 1-2]

| Término                | Definición                                                                                                                                                                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dato**               | Hechos registrados con significado implícito                                                                                                                                                                                                                        |
| **Información**        | Datos procesados y organizados para tener significado                                                                                                                                                                                                               |
| **Conocimiento**       | Información + inteligencia/inferencia (saber usar la información)                                                                                                                                                                                                   |
| **Base de datos (BD)** | Colección de datos relacionados, con significado implícito, diseñada para un propósito, de tamaño considerable y con usuarios reales. Propiedades implícitas: representa un **minimundo**, es lógicamente coherente, se diseña/rellena para un propósito específico |
| **SGBD (DBMS)**        | Software que permite **definir** (DDL), **construir** (cargar), **manipular** (consultar/actualizar) y **compartir** la BD entre múltiples usuarios/aplicaciones                                                                                                    |

> **Trampa**: "cualquier colección de datos es una BD" es falso — faltan el minimundo coherente y el propósito.

## I.2 Archivos tradicionales vs. enfoque SGBD — Prioridad: Media [cap. 1-2]

| Aspecto                    | Archivos tradicionales                 | Enfoque SGBD                               |
| -------------------------- | -------------------------------------- | ------------------------------------------ |
| Redundancia                | Alta (cada programa sus datos)         | Controlada/eliminada                       |
| Inconsistencia             | Frecuente (copias distintas)           | Evitada con actualización centralizada     |
| Aislamiento de datos       | Dispersos en formatos distintos        | Accesibles bajo un mismo modelo            |
| Dependencia programa-datos | Programas conocen la estructura física | Independencia (aislamiento programa-datos) |
| Atomicidad                 | Fallo deja datos a medias              | Control de transacciones                   |
| Acceso concurrente         | Sin control → incoherencia             | Control de concurrencia                    |
| Seguridad                  | Sin mecanismos                         | Autorización y vistas                      |
| Integridad                 | Sin restricciones                      | Claves, CHECK, aserciones                  |

**Características del enfoque SGBD** (5):

1. **Naturaleza autodescriptiva**: almacena además los **metadatos** en el **catálogo** (estructura, tipos, restricciones). Permite que el SGBD funcione con cualquier BD sin recompilarse.
2. **Aislamiento programa-datos**: la estructura vive en el catálogo → cambiar el esquema sin tocar programas (**independencia**). Complemento: independencia programa-operación.
3. **Abstracción de datos**: **modelo de datos** = conceptos para describir estructura + restricciones + operaciones. Categorías: conceptuales (ER), de representación (relacional), físicos.
4. **Múltiples vistas**: cada usuario/grupo ve un subconjunto; mecanismo de seguridad y simplificación.
5. **Compartición y concurrencia**: procesamiento multiusuario con **transacciones** (OLTP); consistencia garantizada ante accesos simultáneos (detalle en Parte VII).

## I.3 Arquitectura de tres niveles e independencias — Prioridad: Alta [cap. 2]

```mermaid
flowchart TD
    U[Usuarios / vistas externas] --> E[Nivel EXTERNO<br/>subesquemas / vistas<br/>modelo de representación]
    E -- "mapeo externo→conceptual" --> C[Nivel CONCEPTUAL<br/>esquema conceptual global<br/>modelo conceptual ER]
    C -- "mapeo conceptual→interno" --> I[Nivel INTERNO<br/>esquema interno:<br/>archivos, índices, rutas de acceso]
    I --> F[(Almacenamiento físico)]
    IP["Independencia FÍSICA:<br/>cambiar interno sin tocar conceptual<br/>(fácil, la implementa el SGBD)"] -.-> I
    IL["Independencia LÓGICA:<br/>cambiar conceptual sin romper vistas<br/>(más difícil)"] -.-> C
```

| Nivel      | Esquema              | Qué describe                     | Modelo usado      |
| ---------- | -------------------- | -------------------------------- | ----------------- |
| Externo    | Subesquemas / vistas | Lo que ve cada grupo de usuarios | De representación |
| Conceptual | Esquema conceptual   | Estructura global lógica         | Conceptual (ER)   |
| Interno    | Esquema interno      | Almacenamiento físico            | Físico            |

**Justificación de examen**: la independencia física es fácil porque el nivel conceptual abstrae el almacenamiento; la lógica es más difícil porque las vistas se definen sobre el esquema conceptual y un cambio puede romperlas → requieren mapeos externo→conceptual actualizables.

**Lenguajes del SGBD**: DDL (definición), VDL (vistas), SDL (almacenamiento); DML de alto nivel (declarativo: qué) vs. de bajo nivel (procedural, registro a registro: cómo).

## I.4 Actores, componentes y arquitecturas — Prioridad: Baja [cap. 1-2]

| Actor                         | Rol                                                                                                                                       |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **DBA**                       | Autoriza acceso, coordina/monitoriza, adquiere HW/SW                                                                                      |
| **Diseñadores de BD**         | Identifican datos; diseño conceptual, lógico y físico                                                                                     |
| **Usuarios finales**          | Ocasionales (consultas ad hoc), paramétricos (cajeros: transacciones repetitivas), sofisticados (SQL propio), aislados (hojas de cálculo) |
| **Analistas / programadores** | Implementan transacciones y programas                                                                                                     |
| Detrás de escena              | Diseñadores/implementadores del SGBD, operadores                                                                                          |

- **Módulos del DBMS**: gestor de almacenamiento, compilador DDL, intérprete DML (optimizador + ejecutor), gestor de transacciones, gestor de buffer.
- **Arquitecturas**: centralizada → cliente/servidor de 2 capas → de 3 capas (lógica de negocio en la capa intermedia).
- **Clasificación de DBMS**: por modelo de datos (relacional, OO, NoSQL...), nº de usuarios, distribución (centralizado/distribuido/replicado), coste (comercial/libre), propósito (general/específico).

## I.5 El modelo relacional: estructura, claves y restricciones — Prioridad: Alta [cap. 5]

**Motivación (Codd, 1969)**: los primeros DBMS (IDS, IMS, CODASYL) acoplaban capa lógica y física; el programador reescribía programas con cada cambio de esquema. El punto de partida eran **archivos planos** leídos con parsers propios, con tres problemas: **integridad** (¿qué impide un álbum sin artista?), **implementación** (acceso rápido, concurrencia) y **durabilidad** (fallo a mitad de escritura). El modelo relacional separa: datos en relaciones simples, almacenamiento a cargo del DBMS, acceso con lenguaje de alto nivel.

**Las 3 partes del modelo**: estructura (definición de relaciones), integridad (restricciones), manipulación (interfaz de acceso).

### Conceptos estructurales

| Concepto                | Definición                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| **Relación**            | Conjunto **no ordenado** de tuplas (tabla en la práctica)                                   |
| **Tupla**               | Conjunto de valores de atributos; cada atributo toma valores de su **dominio**              |
| **Dominio**             | Conjunto de valores atómicos/escalares permitidos; **NULL puede ser miembro** si se permite |
| **Esquema de relación** | Su definición (nombre + atributos): la **intención**, rara vez cambia                       |
| **Instancia / estado**  | Conjunto de tuplas actual: la **extensión**, cambia con cada operación                      |

> **Trampa**: la relación es un **conjunto** (sin orden ni duplicados) en teoría; SQL trabaja con **multiconjuntos** → de ahí `SELECT ALL` vs `DISTINCT` (Parte IV).

### Jerarquía de claves

```mermaid
flowchart TD
    SC[Superclave<br/>identifica tuplas, sin minimalidad] --> K[Clave candidata<br/>superclave MÍNIMA]
    K --> PK[Clave PRIMARIA<br/>la candidata elegida]
    K --> AK[Claves ALTERNATIVAS<br/>las demás candidatas]
    PK --> FK[Clave FORÁNEA<br/>atributo que referencia<br/>una PK de otra relación]
```

- Si la tabla no define PK, algunos DBMS crean una interna; autogeneración: IDENTITY (estándar), SEQUENCE (PostgreSQL/Oracle), AUTO_INCREMENT (MySQL).
- Detalle formal de minimalidad y atributos primos: ver [V.1](#v1-fundamentos-formales--prioridad-alta-cap-10).
- Ejemplo M:N `Artist-Album` → tabla puente `ArtistAlbum(artist_id, album_id)` (equivalente al paso 5 del mapeo, Parte III).

### Restricciones de integridad

Restricciones que deben cumplirse en **cualquier instancia**; el DBMS rechaza modificaciones que las violen.

| Restricción         | Garantiza                                   | Violación típica         |
| ------------------- | ------------------------------------------- | ------------------------ |
| De dominio          | Valores dentro del tipo                     | Insertar texto en un INT |
| De clave (unicidad) | No dos tuplas con la misma clave            | Duplicar PK              |
| De entidad          | PK no NULL                                  | PK nula                  |
| Referencial         | Toda FK referencia tupla existente (o NULL) | FK huérfana              |

Acciones ante violación referencial: NO ACTION (rechazar), CASCADE, SET NULL, SET DEFAULT → sintaxis SQL en [IV.1](#iv1-ddl--prioridad-alta-cap-8). Aserciones globales (SQL:92) existen pero casi no se usan (lentas) → [IV.6](#iv6-aserciones-y-tipos-de-datos--prioridad-baja-cap-8).

## I.6 Lenguajes de manipulación: procedural vs declarativo — Prioridad: Media [cap. 5-6]

| Tipo                            | Qué especifica                         | Ejemplo                 |
| ------------------------------- | -------------------------------------- | ----------------------- |
| **Procedural**                  | La estrategia para hallar el resultado | Álgebra relacional      |
| **No procedural (declarativo)** | Solo qué datos se quieren              | Cálculo relacional, SQL |

**Equivalencia de Codd**: álgebra y cálculo son equivalentes en poder expresivo → SQL (declarativo) se implementa sobre álgebra (procedural).

## I.7 Álgebra relacional — Prioridad: Alta [cap. 6]

Basada en el álgebra de conjuntos. Cada operador devuelve una nueva relación (**clausura**) → los operadores se encadenan.

### Operadores fundamentales

| Operador      | Símbolo | Qué hace                                                        | Equivalente SQL         |
| ------------- | ------- | --------------------------------------------------------------- | ----------------------- |
| Selección     | σ       | Filtra tuplas por predicado (∧/∨ combinable)                    | `WHERE`                 |
| Proyección    | π       | Solo atributos indicados; reordena; deriva valores (`b_id-100`) | `SELECT` (DISTINCT)     |
| Unión         | ∪       | En R, en S o en ambas                                           | `UNION`                 |
| Intersección  | ∩       | En ambas                                                        | `INTERSECT`             |
| Diferencia    | −       | En R pero no en S                                               | `EXCEPT`                |
| Producto      | ×       | Todas las combinaciones                                         | `CROSS JOIN`            |
| Concatenación | ⋈       | Combinaciones con valores comunes                               | `JOIN` / `NATURAL JOIN` |

- ∪/∩/− exigen **compatibilidad de esquemas** (mismos atributos).
- Ejemplo: `σ_a_id='a2' ∧ b_id>102(R)` filtra; `π_b_id-100,a_id(σ_a_id='a2'(R))` proyecta derivando valor; `R ⋈ S` natural join por atributos homónimos.

### Operadores extra

| Operador                  | Símbolo | Qué hace                                                                                                                        |
| ------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Renombramiento            | ρ       | Renombra relación/atributos                                                                                                     |
| Asignación                | ←       | Guarda resultado intermedio                                                                                                     |
| Eliminación de duplicados | δ       | Multiconjunto → conjunto                                                                                                        |
| Agregación                | γ       | Agrupa y agrega → `GROUP BY`                                                                                                    |
| Ordenación                | τ       | Ordena → `ORDER BY`                                                                                                             |
| **División**              | ÷       | Tuplas de R relacionadas con **todas** las de S → desarrollo completo en [IV.4](#iv4-consultas-avanzadas--prioridad-alta-cap-8) |

**Procedural vs declarativo en la práctica**: `σ_b_id=102(R ⋈ S)` y `R ⋈ (σ_b_id=102(S))` denotan lo mismo pero ordenan distinto el cómputo; el declarativo plantea la respuesta y el DBMS elige estrategia. Las equivalencias algebraicas son la base de la optimización ([VIII.4](#viii4-procesamiento-y-optimización-de-consultas--prioridad-media-cap-15)).

## I.7bis Cálculo relacional — Prioridad: Media [cap. 6]

- **Cálculo relacional de tuplas**: variables de tupla `{t | P(t)}` — conjunto de tuplas t que cumplen el predicado P. Cuantificadores ∃ (existencial) y ∀ (universal); conectivos ∧, ∨, ¬.
- **Cálculo relacional de dominios**: variables sobre dominios de atributos `{a₁,...,aₙ | P(a₁,...,aₙ)}`.
- Ejemplo (tuplas): `{t | EMPLEADO(t) ∧ t.Sueldo > 30000}` = empleados con sueldo mayor de 30000.
- Es **no procedural** (declara propiedades del resultado, no el algoritmo); equivalente en poder al álgebra (teorema de Codd). SQL es una implementación práctica del cálculo.
- El álgebra es **segura** (todo resultado finito/exprimible); el cálculo puro permite expresiones no seguras → restricción de seguridad.

## I.8 Modelos de datos alternativos — Prioridad: Baja [cap. 5 + CMU 01]

| Modelo           | Idea central                                  | Uso actual                                                        |
| ---------------- | --------------------------------------------- | ----------------------------------------------------------------- |
| Relacional       | Tablas + SQL                                  | La mayoría de DBMS                                                |
| Clave/Valor      | Pares key→value                               | Cachés, sesiones (Redis)                                          |
| Documento        | Documentos JSON jerárquicos                   | Evita el _impedance mismatch_ objeto-relacional (MongoDB)         |
| Grafo            | Nodos + aristas                               | Redes, recomendación (Neo4j)                                      |
| Columna ancha    | Familias de columnas                          | Analytics (Cassandra, Bigtable)                                   |
| Vector           | Arrays 1D de embeddings; vecinos más cercanos | Búsqueda semántica; índices HNSW, IVFFlat; librerías Faiss, Annoy |
| Jerárquico / Red | Pre-relacionales (IMS, CODASYL)               | Obsoleto / legado                                                 |

En documento, la relación M:N vive anidada en el propio documento (sin tabla puente).

---

# PARTE II — Diseño conceptual: ER y EER

> Fuente: Tema 2; Elmasri caps. 3-4. Prioridad: Alta.

**Ciclo de diseño donde encaja esta parte:**

```mermaid
flowchart LR
    M[Minimundo<br/>requisitos] --> ER[Modelado ER/EER<br/>PARTE II]
    ER --> MP[Mapeo a relacional<br/>PARTE III]
    MP --> FN[Normalización<br/>PARTE V]
    FN --> FIS[Diseño físico<br/>PARTE VIII]
```

## II.1 Notación Chen: entidades, atributos, relaciones — Prioridad: Alta [cap. 3]

- **Tipo de entidad**: colección de entidades con propiedades comunes (rectángulo). **Entidad débil**: ver II.3.
- **Atributo**: propiedad (óvalo). Subtipos:

| Tipo             | Definición                             | Ejemplo                                  |
| ---------------- | -------------------------------------- | ---------------------------------------- |
| Simple / atómico | No divisible                           | Sexo                                     |
| Compuesto        | Divisible en partes con sentido        | Nombre → {NombreP, Apellido1, Apellido2} |
| Multivalor       | Conjunto de valores                    | Localizaciones de un dpto. (doble óvalo) |
| Derivado         | Calculable de otros                    | Edad desde FechaNac (punteado)           |
| Clave            | Identifica entidades (subrayado)       | Dni                                      |
| Clave parcial    | Identifica débiles entre sí (punteado) | NombreSubordinado                        |

- **Tipo de relación**: asociación entre entidades (rombo); puede tener atributos propios (ej. Horas en TRABAJA_EN) y **grado** (binaria, ternaria...).

## II.2 Restricciones estructurales — Prioridad: Alta [cap. 3]

### Cardinalidad (binarias)

| Tipo | Significado                        | Ejemplo                          |
| ---- | ---------------------------------- | -------------------------------- |
| 1:1  | Una entidad ↔ una entidad          | EMPLEADO-ADMINISTRA DEPARTAMENTO |
| 1:N  | Una del lado 1 ↔ muchas del lado N | DEPARTAMENTO-EMPLEADO            |
| M:N  | Muchas ↔ muchas                    | EMPLEADO-PROYECTO                |

### Participación

| Tipo        | Significado                            | Notación Chen |
| ----------- | -------------------------------------- | ------------- |
| **Total**   | Toda entidad participa en la relación  | Doble línea   |
| **Parcial** | Algunas entidades pueden no participar | Línea simple  |

Matriz cardinalidad × participación (con ejemplos EMPRESA):

|         | Total                                          | Parcial                               |
| ------- | ---------------------------------------------- | ------------------------------------- |
| **1:1** | Todo dpto. tiene director (DEPARTAMENTO total) | Todo empleado dirige algo (raro)      |
| **1:N** | Todo empleado pertenece a un dpto.             | Un empleado dirige 0..n dptos.        |
| **M:N** | (menos común)                                  | Todo empleado trabaja en ≥0 proyectos |

### Atributos de las relaciones

Una relación M:N o n-aria puede llevar atributos propios (Horas en TRABAJA_EN) que no pertenecen a ninguna entidad sola.

> **Trampa**: "dependencia de existencia" (débil) ≠ participación total; una entidad regular puede participar totalmente sin ser débil.

## II.3 Entidades débiles — Prioridad: Alta [cap. 3]

- **Definición**: entidad sin clave propia suficiente; se identifica por la entidad **propietaria** + su **clave parcial** (línea doble, punteada).
- Ejemplo: SUBORDINADO depende de EMPLEADO; clave parcial NombreSubordinado; clave completa = {DniEmpleado, NombreSubordinado}.
- La relación identificadora es siempre **total** y 1:N del propietario a la débil.
- Mapeo: paso 2 de la Parte III (FK del propietario + clave parcial como PK compuesta).

## II.4 EER: especialización, generalización y herencia — Prioridad: Alta [cap. 4]

### Subclases, superclases y herencia

- **Subclase** = subtipo de una **superclase**: hereda todos sus atributos y relaciones, y añade los propios. Ej.: SECRETARIA, TÉCNICO, INGENIERO ⊂ EMPLEADO.
- **Atributo definidor** (de tipo): atributo de la superclase que indica la subclase (TipoTrabajo).

### Especialización vs generalización

|           | Especialización                                      | Generalización                                          |
| --------- | ---------------------------------------------------- | ------------------------------------------------------- |
| Dirección | Top-down: de la superclase se derivan subclases      | Bottom-up: de entidades comunes se extrae la superclase |
| Proceso   | Detectar diferencias                                 | Detectar similitudes                                    |
| Resultado | El mismo diagrama; solo difiere el proceso de diseño |                                                         |

### Restricciones de especialización

Dos dimensiones independientes:

| Dimensión    | Opción           | Significado                                    | Notación      |
| ------------ | ---------------- | ---------------------------------------------- | ------------- |
| Solapamiento | **Disjunta** (d) | Una entidad pertenece a lo sumo a una subclase | Círculo con d |
|              | **Solapada** (o) | Puede pertenecer a varias                      | Círculo con o |
| Pertenencia  | **Total**        | Toda entidad de C pertenece a alguna subclase  | Doble línea   |
|              | **Parcial**      | Puede no pertenecer a ninguna                  | Línea simple  |

- **Definida por predicado**: condición explícita (TipoTrabajo='Secretaria').
- **Definida por atributo**: el atributo definidor determina la pertenencia (implica disjunta).

### Jerarquías vs entramados

- **Jerarquía**: cada subclase tiene una sola superclase (herencia simple).
- **Entamado (lattice)**: una subclase puede tener varias superclases (**herencia múltiple**, ej. INGENIERO_JEFE ⊂ EMPLEADO y PERSONAL_FIJO) — requiere que compartan clave; si no, es una categoría.

### Categorías (tipos unión)

- Subclase de la **unión** de superclases con claves distintas: PROPIETARIO ⊂ PERSONA ∪ BANCO ∪ EMPRESA (círculo con ∪, líneas dobles).
- Las superclases pueden ser totales o parciales respecto de la categoría.

### Definiciones formales EER

- Especialización Z = {S₁...Sₘ} de C: las subclases son subconjuntos de C con herencia de atributos.
- Restricción de **inclusión**: cada Sᵢ ⊆ C; disjunción: Sᵢ ∩ Sⱼ = ∅.

## II.5 Diseño conceptual, notación alternativa y relaciones n-arias — Prioridad: Media [cap. 3-4]

### Proceso de diseño conceptual

1. Describir el minimundo con lenguaje natural.
2. Identificar tipos de entidad (sustantivos) y relaciones (verbos).
3. Identificar atributos, claves y multivalores.
4. Determinar cardinales y participaciones.
5. Refinar iterativamente (validar con el usuario).

### Refinamientos típicos

- ¿Atributo vs entidad? (si tiene estructura propia o relaciones propias → entidad).
- ¿Relación vs atributo multivalor? (multivalor con más datos → relación aparte).
- Grado de las relaciones: preferir binarias; una ternaria puede descomponerse si las cardinalidades lo permiten, pero **no siempre equivale** (ver trampa abajo).

### Notación (mín, máx)

Par (min, max) en cada extremo de participación: EMPLEADO(0,1)—ADMINISTRA—DEPARTAMENTO(1,1) significa que un empleado administra 0..1 dpto. y todo dpto. exactamente 1 empleado. Regla: min > 0 ⇔ participación total.

### Diagramas de clase UML

| ER               | UML                                   |
| ---------------- | ------------------------------------- |
| Tipo de entidad  | Clase                                 |
| Atributo         | Atributo de clase                     |
| Relación         | Asociación                            |
| Cardinalidad 1:N | Multiplicidades 1..*                  |
| Entidad débil    | Asociación con composición/agregación |
| Especialización  | Herencia (flecha hueca)               |

### Relaciones de grado > 2

- Ternaria OFRECE(PROFESOR, CURSO, LIBRO): la cardinalidad se expone por pares.
- **Trampa**: descomponer una ternaria en binarias cambia el significado cuando la restricción es conjunta ("un libro solo junto con su profesor y curso"); solo es equivalente si existe una dependencia par-a-par (ej. PROFESOR-CURSO determina LIBRO).

---

# PARTE III — Diseño lógico: mapeo a relacional

> Fuente: Tema 3; Elmasri cap. 7. Prioridad: Alta.
> Notación: **negrita** = clave principal · _cursiva_ = foreign key.

**Árbol de decisión del mapeo:**

```mermaid
flowchart TD
    Q{¿Qué elemento del diagrama?}
    Q -- Entidad regular --> R1[Paso 1: relación con sus atributos simples<br/>PK = clave de la entidad]
    Q -- Entidad débil --> R2[Paso 2: relación + FK del propietario<br/>PK = {FK, clave parcial}]
    Q -- Relación 1:1 --> R3[Paso 3: FK en el lado de participación TOTAL<br/>alternativas: mezclada o referencia cruzada]
    Q -- Relación 1:N --> R4[Paso 4: FK en el lado N]
    Q -- Relación M:N --> R5[Paso 5: TABLA NUEVA con ambas FKs<br/>+ atributos de relación; PK = ambas FKs]
    Q -- Atributo multivalor --> R6[Paso 6: tabla nueva con A + FK<br/>PK = {A, FK}]
    Q -- Relación n-aria --> R7[Paso 7: tabla con FKs de todos<br/>los participantes; PK = FKs salvo lado 1]
    Q -- Especialización --> R8[Paso 8: opciones 8A-8D]
    Q -- Categoría unión --> R9[Paso 9: clave sustituta]
```

## III.1 Algoritmo de mapeo ER (pasos 1-7) — Prioridad: Alta [cap. 7]

| Paso  | Entrada               | Regla                                                                                | Clave resultante                              | ¿Por qué?                                            |
| ----- | --------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------- | ---------------------------------------------------- |
| **1** | Entidad regular E     | Relación con atributos **simples** (compuestos → componentes); demás claves → UNIQUE | Una clave de E                                | Cada tupla = una instancia                           |
| **2** | Entidad débil W       | Atributos simples de W + **FK del propietario**                                      | FK + **clave parcial**                        | Sin propietario no se identifica                     |
| **3** | Relación 1:1          | FK en el lado de **participación total** (si ninguna, cualquiera)                    | —                                             | Evitar NULLs                                         |
| **4** | Relación 1:N          | FK en el **lado N**                                                                  | —                                             | Cada tupla N referencia una del lado 1               |
| **5** | Relación M:N          | **Tabla nueva** con ambas FKs + atributos de relación                                | Ambas FKs                                     | Una FK no representa multiplicidad en ambos sentidos |
| **6** | Atributo multivalor A | Tabla nueva con A + FK de su entidad                                                 | {A, FK}                                       | El relacional no admite listas en una tupla          |
| **7** | Relación n-aria       | Tabla con FKs de **todos** los participantes                                         | Todas las FKs **menos** las de cardinalidad 1 | Un lado con `1` ya identifica la combinación         |

**Ejemplos (BD EMPRESA):**

- Paso 1: `EMPLEADO(**Dni**, NombreP, Apellido1, ..., Sueldo)` · `DEPARTAMENTO(**NúmeroDpto**, NombreDpto)` (NombreDpto secundaria).
- Paso 2: `SUBORDINADO(**DniEmpleado**, **NombreSubordinado**, Sexo, FechaNac, Relación)`; PK = {DniEmpleado, NombreSubordinado}.
- Paso 3: ADMINISTRA → `DEPARTAMENTO(..., *DniDirector*, FechaIngresoDirector)`. Alternativas: FK en EMPLEADO (muchos NULLs), **relación mezclada** (fusionar entidades+relación si ambas totales), **referencia cruzada** (tercera tabla, evita NULLs).
- Paso 4: TRABAJA_PARA → `*Dno*` en EMPLEADO; CONTROL (**recursiva**) → `*SuperDni*` en la misma EMPLEADO.
- Paso 5: `TRABAJA_EN(**DniEmpleado**, **NumProy**, Horas)`.
- Paso 6: `LOCALIZACIONES_DPTO(**NúmeroDpto**, **UbicacionDpto**)`.

**Resultado final EMPRESA:**

| Relación            | PK                               | Foreign keys                        | Notas             |
| ------------------- | -------------------------------- | ----------------------------------- | ----------------- |
| EMPLEADO            | Dni                              | SuperDni→EMPLEADO, Dno→DEPARTAMENTO | recursiva CONTROL |
| DEPARTAMENTO        | NúmeroDpto                       | DniDirector→EMPLEADO                |                   |
| LOCALIZACIONES_DPTO | {NúmeroDpto, UbicacionDpto}      | NúmeroDpto→DEPARTAMENTO             | multivalor        |
| PROYECTO            | NumProyecto                      | NumDptoProyecto→DEPARTAMENTO        |                   |
| TRABAJA_EN          | {DniEmpleado, NumProy}           | ambas                               | + Horas           |
| SUBORDINADO         | {DniEmpleado, NombreSubordinado} | DniEmpleado→EMPLEADO                | débil             |

**Regla CASCADA**: FKs de débiles (paso 2), M:N (paso 5) y multivalores (paso 6) → `ON DELETE/UPDATE CASCADE` (dependen del propietario).

## III.2 Mapeo EER: pasos 8 y 9 — Prioridad: Media-alta [cap. 7]

### Paso 8 — especialización {S₁...Sₘ} de superclase C con clave k

| Opción | Estructura                                                 | Válida para                | Problema                                       |
| ------ | ---------------------------------------------------------- | -------------------------- | ---------------------------------------------- |
| **8A** | Tabla de C + tabla por subclase (PK = k, a la vez FK → C)  | **Cualquier** caso         | EQUIJOIN para datos completos                  |
| 8B     | Solo tablas de subclases (todas repiten atributos de C)    | Solo **total** (+disjunta) | Pierde entidades si parcial; duplica heredados |
| **8C** | Tabla única: C + todas las subclases + **atributo tipo t** | Solo **disjunta**          | Muchos NULLs                                   |
| 8D     | Tabla única + **m booleanos** t₁...tₘ                      | Solapada (y disjunta)      | Muchos NULLs                                   |

Detalles:

- **8A**: requiere **dependencia de inclusión** (Lᵢ.k ⊆ L.k). Ej.: `SECRETARIA(**Dni**, PulsacionesPorMinuto)`, etc.
- **8C**: si la especialización es **de atributo definido**, el definidor hace de t; t = NULL si es parcial y la entidad no pertenece a ninguna. Ventaja: sin joins → eficiente.
- **Criterio de elección**: ¿disjunta? → 8C si pocos atributos específicos, si no 8A. ¿Solapada? → 8A u 8D. ¿Total? → 8B posible. Mezclar opciones en distintas ramas del entramado es válido.

### Paso 9 — categorías (tipos unión)

- Superclases con **claves distintas** → crear **clave sustituta** (IdPropietario) agregada como FK en cada superclase (NULL si no pertenece).
- Si comparten clave (VEHÍCULO_REGISTRADO ⊂ COCHE ∪ CAMIÓN) → no hace falta sustituta.
- Subclases compartidas (herencia múltiple): requieren clave común; se mapean con cualquier opción del paso 8.

## III.3 Correspondencia ER↔relacional y materialización — Prioridad: Media [cap. 7]

| Modelo ER           | Modelo relacional             |
| ------------------- | ----------------------------- |
| Tipo de entidad     | Relación de entidad           |
| Relación 1:1 / 1:N  | FK (o relación de relación)   |
| Relación M:N        | Relación de relación + 2 FKs  |
| Relación n-aria     | Relación de relación + n FKs  |
| Atributo simple     | Atributo                      |
| Atributo compuesto  | Conjunto de atributos simples |
| Atributo multivalor | Relación + FK                 |
| Atributo clave      | PK (o secundaria)             |

- Las relaciones **no están explícitas** en el esquema: se reconstruyen con EQUIJOIN entre FK y PK. Nº de joins: 1 para 1:1/1:N, 2 para M:N, n para n-aria.
- > **Trampa**: concatenar atributos coincidentes que NO son PK/FK produce **tuplas falsas** (conexión con directriz 4 de la Parte V).
- Limitación del modelo plano: multivalores en tuplas separadas, sin operador de anidamiento (NEST); modelos OO/anidados lo remedian.
- Herramientas CASE generan el DDL automáticamente con estos algoritmos.

---

# PARTE IV — SQL

> Fuente: Temas 4 y 6.1; Elmasri caps. 8-9, 23. Prioridad: Alta.

**Concepto previo**: SQL = lenguaje global (DDL + DML + vistas + restricciones + seguridad + transacciones). Estándares: SQL-86 → SQL-92 → SQL-99. Terminología: tabla/fila/columna = relación/tupla/atributo. **Esquema SQL** agrupa tablas, restricciones, vistas, dominios; **catálogo** = colección de esquemas (INFORMATION_SCHEMA). Tablas **base** (físicas) vs **virtuales** (vistas).

## IV.1 DDL — Prioridad: Alta [cap. 8]

```sql
CREATE TABLE EMPLEADO (
  Nombre     VARCHAR(15) NOT NULL,
  Dni        CHAR(9)     NOT NULL,
  FechaNac   DATE,
  Sueldo     DECIMAL(10,2),
  SuperDni   CHAR(9),
  Dno        INT         NOT NULL,
  PRIMARY KEY (Dni),
  FOREIGN KEY (SuperDni) REFERENCES EMPLEADO(Dni),
  FOREIGN KEY (Dno)      REFERENCES DEPARTAMENTO(NúmeroDpto) );
```

- `UNIQUE` → claves secundarias. FK circulares: omitir del CREATE y agregar con ALTER TABLE. `CREATE DOMAIN` → tipo reutilizable.
- ADD COLUMN: filas nuevas con NULL (no se puede NOT NULL sin DEFAULT).
- DROP con **CASCADE** (elimina referencias) o **RESTRICT** (solo si nada referencia). DROP TABLE elimina datos **y** definición; DELETE solo vacía.

| Constraint   | Qué hace                                 |
| ------------ | ---------------------------------------- |
| NOT NULL     | Prohíbe NULL (implícito en PK)           |
| DEFAULT v    | Valor por defecto                        |
| UNIQUE       | Clave secundaria                         |
| CHECK (cond) | Restricción de atributo, dominio o tupla |
| PRIMARY KEY  | Integridad de entidad                    |
| FOREIGN KEY  | Integridad referencial + acciones        |

```sql
CONSTRAINT SUPERFKEMP FOREIGN KEY (SuperDni) REFERENCES EMPLEADO(Dni)
       ON DELETE SET NULL ON UPDATE CASCADE
```

Acciones referenciales: **NO ACTION** (por defecto, rechazar) | **CASCADE** (propaga) | **SET NULL** | **SET DEFAULT**. Regla práctica: CASCADE para relaciones de relación, multivalores y entidades débiles (ver III.1).

## IV.2 DML básico — Prioridad: Alta [cap. 8]

```sql
INSERT INTO EMPLEADO VALUES (...);
INSERT INTO EMPLEADO (Nombre, Dno, Dni) VALUES ('Ricardo', 4, '653298653');
INSERT INTO INFO_DEPTS SELECT NombreDpto, COUNT(*), SUM(Sueldo) ... GROUP BY ...;

SELECT E.Nombre, S.Nombre FROM EMPLEADO AS E, EMPLEADO AS S
WHERE E.SuperDni = S.Dni;                       -- recursiva 1 nivel

UPDATE EMPLEADO SET Sueldo = Sueldo*1.1 WHERE Dno IN (SELECT ...);
DELETE FROM EMPLEADO WHERE Dni='123456789';
DELETE FROM EMPLEADO;                            -- vacía TODAS las filas (la tabla queda)
```

- Atributos omitidos → DEFAULT/NULL (NOT NULL sin DEFAULT no omisible).
- Sin WHERE → todas las filas; varias tablas sin condición de concatenación → **producto cruzado** enorme e incorrecto.
- **Alias (AS) = variables de tupla**: obligatorios para autouniones.
- UPDATE: una sola tabla por comando; SET usa el valor viejo a la derecha.

## IV.3 NULLs y lógica de tres valores — Prioridad: Alta [cap. 8]

NULL = desconocido / no disponible / no aplicable (SQL no distingue). Toda comparación con NULL → **UNKNOWN**.

| AND | F   | U   | T   |     | OR  | F   | U   | T   |     | NOT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F   | F   | F   | F   |     | F   | F   | U   | T   |     | T→F |
| U   | F   | U   | U   |     | U   | U   | U   | T   |     | U→U |
| T   | F   | U   | T   |     | T   | T   | T   | T   |     | F→T |

- Solo se seleccionan tuplas con condición **TRUE**; comprobar con `IS [NOT] NULL`.
- Tuplas con NULL en la condición de join se **excluyen**; las agregadas **ignoran NULLs**.

> **Trampa**: `WHERE col = NULL` nunca devuelve filas (resultado UNKNOWN); tampoco `WHERE NOT (col = NULL)`.

## IV.4 Consultas avanzadas — Prioridad: Alta [cap. 8]

### JOINs

| Tipo                      | Qué conserva                                                                   |
| ------------------------- | ------------------------------------------------------------------------------ |
| INNER JOIN (= JOIN)       | Solo tuplas con correspondencia                                                |
| NATURAL JOIN              | Equijoin implícito por atributos homónimos                                     |
| LEFT / RIGHT / FULL OUTER | Conserva tuplas sin correspondencia de un lado (o ambos), rellenando con NULLs |
| CROSS JOIN                | Producto cartesiano                                                            |

Equivalencias de examen: `JOIN ... ON` ≡ `FROM R,S WHERE cond`; LEFT OUTER ≡ INNER ∪ tuplas sin correspondencia con NULLs.

### Subconsultas

- `IN`, `= ANY` ≡ IN; `> ALL`, `<> ANY`; tuplas: `(NumProy, Horas) IN (SELECT ...)`.
- **Correlacionadas**: se evalúan **una vez por tupla** de la externa.
- **EXISTS / NOT EXISTS**: TRUE si el resultado no está vacío.
- UNION / INTERSECT / EXCEPT eliminan duplicados (`ALL` los conserva); exigen compatibilidad de unión.

### Agregación, GROUP BY y HAVING

- Agregadas: COUNT(*), COUNT(DISTINCT col), SUM, MAX, MIN, AVG (ignoran NULLs).
- **GROUP BY**: el atributo de agrupamiento debe aparecer en SELECT junto a las agregadas; NULLs forman su propio grupo.
- **HAVING**: condición **sobre grupos**; WHERE filtra tuplas individuales.

```mermaid
flowchart LR
    F[FROM<br/>tablas y joins] --> W[WHERE<br/>filtra tuplas]
    W --> G[GROUP BY<br/>forma grupos]
    G --> H[HAVING<br/>filtra grupos]
    H --> S[SELECT<br/>proyecta/agrega]
    S --> O[ORDER BY<br/>ordena]
```

> **Trampa**: filtrar grupos con WHERE (o tuplas con HAVING) cambia el resultado.

### Filtros y cálculos

- `BETWEEN` = `a <= x AND x <= b`. `LIKE`: `%` cualquier cantidad, `_` un carácter, `ESCAPE '\'`, apóstrofe → `''`.
- Fechas: `DATE 'AAAA-MM-DD'`, TIMESTAMP, INTERVAL; comparables con `<`; fecha ± intervalo → fecha.
- `ORDER BY [ASC|DESC]` (asc por defecto).

### División relacional en SQL (desarrollo único — ver también I.7)

"Empleados que trabajan en **todos** los proyectos del depto. 5":

```sql
SELECT E.Dni FROM EMPLEADO E
WHERE NOT EXISTS ( SELECT * FROM PROYECTO P
                   WHERE P.NumDptoProyecto = 5
                   AND   NOT EXISTS ( SELECT * FROM TRABAJA_EN T
                                      WHERE T.NumProy = P.NumProyecto
                                      AND   T.DniEmpleado = E.Dni ) );
```

Equivale a `π_Dni(TRABAJA_EN ÷ π_NumProy(σ_NumDptoProyecto=5(PROYECTO)))`: doble NOT EXISTS = "no existe un proyecto del depto. 5 en el que el empleado no trabaje".

## IV.5 Vistas — Prioridad: Media [cap. 8]

```sql
CREATE VIEW TRABAJA_EN1 AS
  SELECT Nombre, Apellido1, NombreProyecto, Horas
  FROM EMPLEADO, PROYECTO, TRABAJA_EN
  WHERE Dni=DniEmpleado AND NumProy=NumProyecto;
```

- Vista = tabla virtual; **siempre actualizada** (se materializa al consultar). Implementación: modificación de consulta o materialización incremental.
- Usos: simplificar consultas frecuentes y **seguridad** (ocultar columnas).
- **Actualizable** si: una sola tabla de definición, incluye la PK y los NOT NULL sin DEFAULT. Con joins: normalmente no. Con agregación: **nunca**. `WITH CHECK OPTION`.

## IV.6 Aserciones y tipos de datos — Prioridad: Baja [cap. 8]

- **CREATE ASSERTION nombre CHECK (condición)**: restricción válida en **todo estado** de la BD; patrón típico `CHECK (NOT EXISTS (SELECT ... violaciones))`. Los CHECK de atributo/tupla solo se evalúan al insertar/actualizar (más eficientes).

| Categoría | Tipos                                                         |
| --------- | ------------------------------------------------------------- |
| Numéricos | INTEGER, SMALLINT, FLOAT/REAL, DOUBLE PRECISION, DECIMAL(i,j) |
| Cadenas   | CHAR(n) (fija), VARCHAR(n) (variable), CLOB                   |
| Bits      | BIT(n), BIT VARYING(n), BLOB                                  |
| Otros     | BOOLEAN, DATE, TIME, TIMESTAMP, INTERVAL                      |

## IV.7 SQL/PSM: procedimientos, funciones y triggers — Prioridad: Media [cap. 9]

### SQL/PSM

Extensión del estándar con estructuras de programación para cuerpos de rutinas almacenadas: `IF/ELSEIF/ELSE`, `WHILE`, `REPEAT...UNTIL`, `FOR ... CURSOR FOR` (una iteración por tupla), `LEAVE`.

### Procedimientos almacenados

- Código que el DBMS **almacena y ejecuta en el servidor**. Ventajas: (1) modularidad y reutilización multiaplicación; (2) menos transferencia cliente↔servidor; (3) restricciones más potentes que aserciones/triggers.
- `CREATE PROCEDURE nombre (parámetros) <cuerpo>;` invocación `CALL nombre(...)`. Modos: IN, OUT, INOUT.

### Funciones

Igual pero devuelven valor: `CREATE FUNCTION ... RETURNS tipo ... RETURN valor;` (un RETURN por rama).

### Triggers (modelo ECA)

- **Evento** (INSERT/UPDATE/DELETE) + **Condición** (opcional) + **Acción** automática.

```sql
CREATE TRIGGER Nombre
BEFORE/AFTER INSERT/UPDATE/DELETE ON Tabla
[FOR EACH ROW / FOR EACH STATEMENT]
[WHEN (condición)]
<acción>;
```

- BEFORE/AFTER: validación previa vs auditoría/propagación. ROW vs STATEMENT: por fila vs por sentencia (más eficiente).
- Riesgos: cascada de triggers → bucles infinitos; lógica oculta fuera de la aplicación.
- vs aserción: la aserción es restricción permanente (rechaza); el trigger es acción programable ante evento.

### Conectividad

SQL incrustado (cursores, C/COBOL), SQLJ (Java, iteradores), SQL/CLI (API con manejadores), ODBC/JDBC (drivers multi-DBMS), PHP (web del lado servidor).

## IV.8 Seguridad: GRANT/REVOKE — Prioridad: Media [cap. 23]

### Modelo de control de acceso discrecional (DAC)

- **Identificador de autorización** = cuenta de usuario o grupo. Dos niveles de asignación de privilegios:

| Nivel                  | Qué controla                                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Cuenta**             | Capacidades generales: CREATE SCHEMA/TABLE/VIEW, ALTER, DROP, MODIFY, SELECT                                                         |
| **Relación (o tabla)** | Privilegios sobre cada relación base o vista: SELECT, UPDATE, DELETE, INSERT, REFERENCES (pueden restringirse a atributos concretos) |

- Cada relación tiene un **propietario** (cuenta que la creó) con todos los privilegios; el DBA crea el esquema con `CREATE SCHEMA ... AUTHORIZATION`.
- Modelo subyacente: **matriz de acceso** (filas = sujetos, columnas = objetos, celdas = permisos).
- Para crear una vista se necesita SELECT sobre todas las relaciones de su definición → las vistas son también mecanismo de autorización (ocultar columnas/filas, ver IV.5).

```sql
GRANT SELECT ON EMPLEADO, DEPARTAMENTO TO A3 WITH GRANT OPTION;
GRANT INSERT, UPDATE(Sueldo) ON EMPLEADO TO A4;
REVOKE SELECT ON EMPLEADO FROM A3;
```

- **WITH GRANT OPTION**: permite al receptor propagar el privilegio (**propagación horizontal**: a más cuentas; **vertical**: a más niveles de profundidad). SQL no limita la propagación; el DBA debe vigilarla.
- **REVOKE** retira privilegios; en la práctica se revoca también a quienes los recibieron por propagación desde la cuenta revocada (efecto cascada, dependiente del DBMS).

### Control obligatorio (MAC) y basado en roles (RBAC)

| Mecanismo                     | Idea                                                                                                    | Reglas clave                                                                                                                                                            |
| ----------------------------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Control obligatorio (MAC)** | Clases de seguridad: TS > S > C > U para sujetos y objetos (modelo Bell-LaPadula)                       | **Seguridad simple**: leer solo si clase(sujeto) ≥ clase(objeto). **Propiedad estrella (\*)**: escribir solo si clase(sujeto) ≤ clase(objeto) — evita fugas hacia abajo |
| **RBAC**                      | Permisos asociados a **roles** (`CREATE ROLE`); usuarios reciben roles; GRANT/REVOKE operan sobre roles | Jerarquía de roles (orden parcial); sesiones activan subconjuntos de roles; flexible y neutral a políticas — puede imitar DAC y MAC                                     |

> **Trampa**: la propiedad estrella es contraintuitiva — un sujeto TS no puede escribir un objeto U, porque permitiría filtrar información de nivel alto hacia nivel bajo.

---

# PARTE V — Teoría del diseño: normalización

> Fuente: Tema 5; Elmasri caps. 10-11. Prioridad: **Alta** — el bloque más teórico.

## V.1 Fundamentos formales — Prioridad: Alta [cap. 10]

### Dependencia funcional (X → Y)

- **Definición formal**: `X → Y ⇔ ∀t₁,t₂ ∈ r: t₁[X] = t₂[X] ⇒ t₁[Y] = t₂[Y]`. X **determina** a Y (X = determinante).
- Por qué existe: restricción **semántica** del minimundo; no se diseña sin conocer el significado de los atributos.
- Propiedades:
  - Si X es clave candidata, X → Y para todo Y ⊆ R.
  - X → Y **no implica** Y → X.
  - Es propiedad del **esquema** (intención): **no puede inferirse de un estado** — un contraejemplo la refuta, pero cumplir en los datos no la demuestra.

> **Trampa**: "vi los datos y Dni → Nombre se cumple" no es demostración; hay que razonar la semántica o exhibir dos tuplas que la violen.

### Reglas de inferencia

| Regla               | Enunciado                |
| ------------------- | ------------------------ |
| RI1 Reflexiva       | X ⊇ Y ⇒ X → Y (trivial)  |
| RI2 Aumento         | {X → Y} ⇒ XZ → YZ        |
| RI3 Transitiva      | {X → Y, Y → Z} ⇒ X → Z   |
| RI4 Descomposición  | {X → YZ} ⇒ X → Y y X → Z |
| RI5 Unión           | {X → Y, X → Z} ⇒ X → YZ  |
| RI6 Seudotransitiva | {X → Y, WY → Z} ⇒ WX → Z |

RI1-RI3 = **reglas de Armstrong**: sólidas (solo DFs válidas) y completas (generan todo F⁺).

### Clausura X⁺ (Algoritmo 10.1)

1. X⁺ ← X.
2. Para cada DF Y → Z de F: si Y ⊆ X⁺, añadir Z.
3. Repetir hasta que X⁺ no cambie.
4. X → Y vale ⇔ Y ⊆ X⁺.

Ejemplo EMP_PROY: con `Dni → NombreE`, `NumProyecto → {NombreProyecto, UbicaciónProyecto}`, `{Dni, NumProyecto} → Horas`: `{Dni, NumProyecto}⁺` = todos los atributos → esa combinación es superclave.

Usos: verificar superclaves (X⁺ = R), comprobar DFs, hallar claves candidatas (quitar atributos mientras siga siendo superclave).

### Equivalencia y cobertura mínima (Algoritmo 10.2)

- F cubre a E si toda DF de E ∈ F⁺; E ≡ F si E⁺ = F⁺.
- **Conjunto mínimo**: (1) un atributo a la derecha; (2) sin atributos redundantes a la izquierda; (3) sin DFs redundantes.
- Ejemplo: E = {B→A, D→A, AB→D} → mínima **{B→D, D→A}**. No es única (depende del orden).

### Superclave, clave y atributo primo

| Concepto            | Definición                                                      |
| ------------------- | --------------------------------------------------------------- |
| **Superclave**      | Conjunto que identifica tuplas (sin minimalidad)                |
| **Clave candidata** | Superclave **mínima**; una es principal, las demás alternativas |
| **Atributo primo**  | Miembro de alguna clave candidata                               |
| **No primo**        | No pertenece a ninguna candidata                                |

Ejemplo: TRABAJA_EN(Dni, NumProyecto, Horas): Dni y NumProyecto primos; Horas no. (Jerarquía completa de claves: [I.5](#i5-el-modelo-relacional-estructura-claves-y-restricciones--prioridad-alta-cap-5).)

## V.2 Directrices informales y anomalías — Prioridad: Alta [cap. 10]

1. **Semántica clara**: cada relación con significado fácil de explicar.
2. **Evitar anomalías** (causadas por redundancia):

| Anomalía     | Ejemplo (EMP_DEPT)                                                                           | Consecuencia                |
| ------------ | -------------------------------------------------------------------------------------------- | --------------------------- |
| Inserción    | Insertar empleado obliga a repetir datos del dpto.; no se puede insertar dpto. sin empleados | Redundancia / imposibilidad |
| Borrado      | Borrar el último empleado del dpto. 5 pierde el departamento                                 | Pérdida de datos            |
| Modificación | Cambiar director del dpto. 5 exige actualizar todas sus tuplas                               | Inconsistencia              |

3. **Evitar NULLs frecuentes**: espacio, ambigüedad (3 significados), problemas en joins/agregación → relación aparte si pocos tienen el dato.
4. **Evitar tuplas falsas**: descomponer solo por pares PK/FK.

## V.3 Formas normales — Prioridad: Alta [cap. 10]

```mermaid
flowchart TD
    R[Relación sin normalizar] --> F1{¿Valores atómicos?}
    F1 -- "no: multivalores/anidados" --> F1R["1FN: relación aparte por multivalor"]
    F1R --> F2{¿Dependencias PARCIALES?<br/>no primo depende de parte de la clave}
    F2 -- sí --> F2R["2FN: descomponer por cada clave parcial"]
    F2 -- no --> F3{¿Dependencias TRANSITIVAS?<br/>no primo determinado por no primo}
    F3 -- sí --> F3R["3FN: separar los determinantes no clave"]
    F3 -- no --> F4{¿Todo determinante es superclave?}
    F4 -- no --> F4R["BCNF: descomponer (puede perder dependencias)"]
    F4 -- yes --> F5{¿MVDs no triviales con<br/>determinante no superclave?}
    F5 -- sí --> F5R["4FN: separar las relaciones 1:N independientes"]
    F5 -- no --> F6{¿JDs no aditivas?}
    F6 -- sí --> F6R["5FN/PJNF: proyecciones binarias/múltiples"]
    F6 -- no --> OK[Normalizada]
```

Proceso (Codd, 1972): análisis descendente, descomponiendo las que fallan. Las definiciones parten de la clave principal y se generalizan a todas las candidatas. **Desnormalización** = recombinar consciente por rendimiento (ver [VIII.5](#viii5-diseño-físico--prioridad-baja-cap-16)).

### 1FN: valores atómicos

Prohíbe multivalores, compuestos como valor y relaciones anidadas. Violación: `UbicacionesDpto = {Valencia, Sevilla, Madrid}`.

| Opción de normalización    | Cómo                                             | Problema                 |
| -------------------------- | ------------------------------------------------ | ------------------------ |
| 1. Relación aparte (mejor) | `LOCALIZACIONES_DPTO(NúmeroDpto, UbicaciónDpto)` | Ninguno                  |
| 2. Expandir la clave       | Una tupla por valor                              | Redundancia              |
| 3. N atributos fijos       | Ubicacion1...3                                   | NULLs, semántica confusa |

Con **dos multivalores independientes** conviene dos relaciones (evita expansión combinatoria → anticipa MVD/4FN).

### 2FN: sin dependencias parciales

- **DF total**: al quitar cualquier atributo de X deja de valer. **Parcial**: (X−{A}) → Y sigue valiendo.
- Definición general: ningún no primo depende parcialmente de ninguna clave candidata. (Clave simple → prueba innecesaria.)
- **EMP_PROY(Dni, NombreE, NumProyecto, NombreProyecto, UbicaciónProyecto, Horas)**, PK {Dni, NumProyecto}: `Dni → NombreE` parcial; `NumProyecto → {...}` parcial; `{Dni, NumProyecto} → Horas` total ✓. Descomposición: EP1(Dni, NumProyecto, Horas) + EP2(Dni, NombreE) + EP3(NumProyecto, NombreProyecto, UbicaciónProyecto).

### 3FN: sin dependencias transitivas

- **DF transitiva**: X → Z → Y con Z no clave ni subconjunto de clave.
- Definición general: toda DF no trivial X → A cumple: **X superclave, o A primo**.
- **EMP_DEPT(Dni, ..., NúmeroDpto, NombreDpto, DniDirector)**: `Dni → NúmeroDpto → DniDirector` transitiva (Z = NúmeroDpto no primo) → descomponer ED1 + ED2(NúmeroDpto, NombreDpto, DniDirector).
- La definición general permite verificar 3FN directamente, sin pasar por 2FN.
- Claves múltiples: PARCELAS (candidatas IdPropiedad y {NombreMunicipio, NúmeroParcela}) → Impuestos parcial de la 2ª → viola 2FN → descomponer y luego aplicar `Área → Precio`.

### BCNF: cada determinante es clave

- Definición: toda DF no trivial X → A con **X superclave**. Más estricta que 3FN: no acepta A primo como excusa.
- **Único caso de divergencia 3FN/BCNF**: determinante no superclave con lado derecho primo.
- **ENSEÑAR(Estudiante, Curso, Profesor)**, F = {{Estudiante,Curso} → Profesor, Profesor → Curso}: claves {Estudiante, Curso}; primos Estudiante y Curso. `Profesor → Curso`: Profesor no superclave pero Curso primo → **3FN ✓, BCNF ✗**. Descomposición BCNF: ENSEÑAR1(Profesor, Curso) + ENSEÑAR2(Profesor, Estudiante) — **pierde** {Estudiante,Curso} → Profesor.

**Checklist de examen (verificar 3FN/BCNF dado F):**

1. Calcular claves candidatas (por clausura).
2. Marcar primos y no primos.
3. Para cada DF no trivial X → A: ¿X superclave? → BCNF ok.
4. Si X no es superclave: 3FN ok solo si A primo; si A no primo → viola también 3FN.

| FN   | Prueba                                          | Remedio                            |
| ---- | ----------------------------------------------- | ---------------------------------- |
| 1FN  | Sin multivalores ni anidados                    | Nueva relación por multivalor      |
| 2FN  | No primos totalmente dependientes de cada clave | Descomponer por claves parciales   |
| 3FN  | Sin no primos determinados por no primos        | Separar determinantes no clave     |
| BCNF | Todo determinante es superclave                 | Descomposición no aditiva sucesiva |

## V.4 Propiedades de las descomposiciones — Prioridad: Alta [cap. 11]

| Propiedad                                  | Definición                                             | ¿Obligatoria?                           |
| ------------------------------------------ | ------------------------------------------------------ | --------------------------------------- |
| Conservación de atributos                  | ∪Rᵢ ⊇ R                                                | Sí (trivial)                            |
| **Concatenación no aditiva (sin pérdida)** | NATURAL JOIN recupera exactamente R, sin tuplas falsas | **Crítica, a cualquier precio**         |
| Conservación de dependencias               | Toda DF imponible sin concatenar                       | Deseable; a veces incompatible con BCNF |

- Verificación: **Algoritmo 11.1** (matriz relaciones × atributos, aplicar DFs igualando símbolos) o **NJB** binaria: R₁,R₂ sin pérdida ⇔ `(R₁∩R₂) → (R₁−R₂)` o `(R₁∩R₂) → (R₂−R₁)` ∈ F⁺.
- **Trade-off clásico**: BCNF garantiza no-aditividad pero puede perder dependencias (ENSEÑAR); 3FN puede lograr ambas (algoritmo 11.4).
- NULLs y tuplas colgantes: descomponer demasiado crea tuplas que desaparecen en INNER JOIN.

### Algoritmos de diseño

| Algoritmo           | Entrada → Salida | Garantiza                                                        |
| ------------------- | ---------------- | ---------------------------------------------------------------- |
| 11.1                | D + F → sí/no    | Verificar no-aditividad                                          |
| 11.2 Síntesis       | F → 3FN          | Conservación (no no-aditividad)                                  |
| 11.3 Descomposición | F → BCNF         | No-aditividad (pierde dependencias)                              |
| **11.4 Síntesis**   | F → 3FN          | **Ambas** (añade relación con una clave si falta) — el preferido |
| 11.4(a)             | R + F → clave K  | Quitar atributos mientras siga siendo superclave                 |

No deterministas: el resultado depende de la cobertura mínima y del orden.

## V.5 Formas normales superiores — Prioridad: Media [cap. 11]

### 4FN y dependencias multivalor (MVD)

- **MVD X →→ Y**: X multidetermina Y. Surge al mezclar dos relaciones 1:N **independientes** en R(X,Y,Z): expansión combinatoria de cada Y con cada Z.
- Trivial: Y ⊆ X o X∪Y = R. Toda DF es un caso particular de MVD.
- **4FN**: toda MVD no trivial X →→ Y con X superclave.
- Ejemplo: EMP(NombreE, NombreProyecto, NombreSubordinado) está en BCNF (todo-clave) pero **no en 4FN** → PROYECTOS_EMP + SUBORDINADOS_EMP.
- Reglas unificadas DF+MVD: complementación, aumento, transitividad, RI7 (DF ⇒ MVD), coalescencia. Verificación NJB′ y Algoritmo 11.5.

> **Trampa**: "está en BCNF" NO implica 4FN — BCNF solo mira DFs, no MVDs.

### 5FN y dependencias de concatenación (JD)

- **JD(R₁,...,Rₙ)**: R se reconstruye sin pérdida concatenando n proyecciones. MVD = JD con n=2.
- **5FN/PJNF**: toda JD no aditiva en F⁺ tiene cada Rᵢ superclave. Ejemplo SUMINISTRO(S, Pieza, Proy): en 4FN, no en 5FN → 3 proyecciones binarias. Rara en la práctica.

### Otras dependencias

- **Inclusión** `R.X ⊆ S.Y`: formalizan la integridad referencial (FK) y clase/subclase. Reglas IDIR1-3.
- **DKNF**: restricciones solo con claves y dominios — límite teórico.
- DFs basadas en funciones: `(Cantidad, PrecioUnitario) → PrecioTotal`.

---

# PARTE VI — Metodología práctica y UML

> Fuente: Elmasri cap. 12. Prioridad: Baja-Media.

## VI.1 Las seis fases del diseño e implementación — Prioridad: Media [cap. 12]

El diseño tiene dos actividades paralelas entrelazadas: **diseño orientado a datos** (estructura de la BD) y **orientado a procesos** (aplicaciones/transacciones).

```mermaid
flowchart TD
    F1[Fase 1<br/>Recopilación y análisis de requisitos] --> F2[Fase 2<br/>Diseño conceptual ER/EER<br/>independiente del DBMS]
    F2 --> F3[Fase 3<br/>Elección del DBMS]
    F3 --> F4[Fase 4<br/>Mapeo / diseño lógico<br/>dependiente del modelo de datos]
    F4 --> F5[Fase 5<br/>Diseño físico:<br/>almacenamiento, ubicación, índices]
    F5 --> F6[Fase 6<br/>Implementación y puesta a punto]
    F6 -. retroalimentación .-> F2
    F6 -. refinamiento .-> F5
```

| Fase                 | Entrada → Salida                                                        | Notas                                                                                                                                                                                                   |
| -------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Requisitos        | Usuarios/documentos → especificación estructurada                       | Técnicas: JAD, DFD, OOA; corregir errores aquí es lo más barato                                                                                                                                         |
| 2. Diseño conceptual | Requisitos → esquema EER + especificaciones de transacciones            | Independiente del DBMS (ver II.5); dos metodologías: **centralizada** (fusionar requisitos primero, un solo esquema) vs **integración de vistas** (un esquema por grupo de usuarios, luego fusionarlos) |
| 3. Elección DBMS     | Coste, modelo, portabilidad → DBMS elegido                              | A menudo ya decidido por la empresa                                                                                                                                                                     |
| 4. Diseño lógico     | Esquema conceptual → esquema en el modelo del DBMS (+ vistas externas)  | Es el mapeo de la Parte III                                                                                                                                                                             |
| 5. Diseño físico     | Esquema lógico → especificaciones de almacenamiento, índices, ubicación | Corresponde al esquema interno (I.3); ver Parte VIII                                                                                                                                                    |
| 6. Implementación    | DDL cargado, transacciones probadas → sistema operativo                 | Puesta a punto continua (refinamiento)                                                                                                                                                                  |

Las fases tienen **bucles de retroalimentación**: rara vez son secuenciales puras.

## VI.2 Esquema de transacciones — Prioridad: Baja [cap. 12]

Durante la fase 2 se documentan además las transacciones esperadas:

- Descripciones de alto nivel de cada transacción y sus relaciones con los usuarios.
- Relación transacción ↔ datos que referencia (útil para saber qué transacciones se afectan si cambia el esquema).
- Estadísticas de uso: frecuencias de consulta/transacción, nº de accesos esperados.
- Tipos: recuperaciones puntuales, actualizaciones, mezclas de recuperación y actualización.

## VI.3 UML aplicado al diseño — Prioridad: Baja [cap. 12]

- Los **diagramas de clase** de UML se basan en extensiones del modelo EER → correspondencia directa con la tabla ER↔UML de [II.5](#ii5-diseño-conceptual-notación-alternativa-y-relaciones-n-arias--prioridad-media-cap-3-4).
- Otros diagramas útiles: casos de uso (requisitos funcionales), secuencia y colaboración (interacción de objetos), estados (ciclo de vida), despliegue (hardware).
- Herramientas CASE (ej. Rational Rose) generan esquemas a partir de diagramas UML.

---

# PARTE VII — Transacciones

> Fuente: Tema 6.2 ampliado con Elmasri caps. 17-19. Prioridad: Media-Alta.

## VII.1 Transacción, ACID y estados — Prioridad: Alta [cap. 17]

- **Transacción** = unidad lógica de trabajo: operaciones READ/WRITE sobre elementos de datos ejecutadas de forma atómica. Su conjunto de lectura (_read-set_) y de escritura (_write-set_) son los elementos que lee/escribe.
- Operaciones básicas: BEGIN_TRANSACTION, READ, WRITE, END_TRANSACTION, COMMIT_TRANSACTION, ROLLBACK (ABORT).

| Propiedad ACID   | Qué garantiza                                        | Subsistema responsable                    |
| ---------------- | ---------------------------------------------------- | ----------------------------------------- |
| **Atomicidad**   | Todo o nada: si falla, rollback                      | Gestor de recuperación (log UNDO)         |
| **Consistencia** | De estado válido a estado válido                     | Programador + restricciones de integridad |
| **Aislamiento**  | Ejecución concurrente ≈ ejecución sin interferencias | Control de concurrencia                   |
| **Durabilidad**  | Lo confirmado sobrevive a fallos                     | Gestor de recuperación (log REDO)         |

Niveles de aislamiento teóricos: nivel 0 (no sobrescribe lecturas sucias) < 1 (no pierde actualizaciones) < 2 (+sin lecturas sucias) < 3 (aislamiento verdadero: +lecturas repetibles).

### Estados de una transacción

```mermaid
stateDiagram-v2
    [*] --> Activa : BEGIN
    Activa --> ParcialmenteConfirmada : END_TRANSACTION
    ParcialmenteConfirmada --> Confirmada : punto de confirmación
    ParcialmenteConfirmada --> Fallida : fallo / violación
    Activa --> Fallida : fallo / abort
    Fallida --> Terminada : ROLLBACK
    Confirmada --> Terminada
    Terminada --> [*]
```

- **Punto de confirmación**: momento en que todas las operaciones de la transacción se ejecutaron con éxito y su efecto está grabado en el log → a partir de ahí es permanente.
- **Log del sistema** (en disco, resistente a fallos): entradas `[start_transaction,T]`, `[write_item,T,X,valor_antiguo,valor_nuevo]`, `[read_item,T,X]`, `[commit,T]`, `[abort,T]`. Con valor_antiguo se hace UNDO (hacia atrás); con valor_nuevo, REDO (hacia adelante).

## VII.2 Planes (planificaciones) y serializabilidad — Prioridad: Alta [cap. 17]

- **Planificación S** de n transacciones: ordenación de sus operaciones respetando el orden interno de cada Ti. Notación abreviada: `r₁(X); w₂(X); c₁; ...` (r=read, w=write, c=commit, a=abort).
- **Operaciones en conflicto**: (1) de transacciones distintas, (2) sobre el mismo elemento X, (3) al menos una es write. Las parejas en conflicto: w-r, r-w, w-w (r-r nunca).
- **Planificación recuperable**: ninguna T se confirma antes que las T' de las que leyó datos escritos. Jerarquía: recuperable ⊂ evita anulación en cascada (solo lee datos confirmados) ⊂ **estricta** (no lee ni sobrescribe datos de transacciones no confirmadas) — la más fácil de recuperar.
- **Serializable**: S es equivalente a alguna planificación **en serie** → correcta. Dos definiciones de equivalencia:
  - **Por resultado**: mismo estado final — insuficiente (depende de los valores iniciales).
  - **Por conflicto** (la usada): mismo orden de todo par de operaciones en conflicto. Si S es equivalente por conflicto a una serie → **serializable por conflicto**.

### Algoritmo 17.1 — prueba de serialización por grafo de precedencia

1. Un nodo por transacción Ti.
2. Arco Ti → Tj si Tj lee X escrito por Ti (después).
3. Arco Ti → Tj si Tj escribe X leído antes por Ti.
4. Arco Ti → Tj si Tj escribe X después de escribirlo Ti.
5. S es serializable ⇔ el grafo es **acíclico**; el orden topológico da la serie equivalente.

Ejemplo — `Sa: r₁(X); r₂(X); w₁(X); r₁(Y); w₂(X); w₁(Y)`:

- Arco T2 → T1: `r₂(X)` precede a `w₁(X)` (conflicto r-w).
- Arcos T1 → T2: `r₁(X)` precede a `w₂(X)` (r-w) y `w₁(X)` precede a `w₂(X)` (w-w).
- Hay ciclo T1 ⇄ T2 → **Sa no es serializable**.

> **Trampa**: "SERIALIZABLE" como nivel de aislamiento SQL (VII.4) no es exactamente serialización por conflicto: significa ausencia de lecturas sucias, irrepetibles y fantasmas.

## VII.3 Control de concurrencia por bloqueos — Prioridad: Media-alta [cap. 18]

| Tipo de bloqueo                          | Estados                                                    | Problema                                        |
| ---------------------------------------- | ---------------------------------------------------------- | ----------------------------------------------- |
| Binario                                  | bloqueado/desbloqueado                                     | Demasiado restrictivo (ni lecturas simultáneas) |
| Compartido/exclusivo (lectura/escritura) | lectura (compartible), escritura (exclusivo), desbloqueado | Necesita protocolo correcto                     |

Compatibilidades: lectura+lectura compatible; escritura con cualquier otro bloqueo del mismo elemento incompatible.

### Protocolo de bloqueo en dos fases (2PL)

- **Fase de expansión (crecimiento)**: solo adquirir bloqueos. **Fase de decrecimiento**: solo liberar. Ningún bloqueo nuevo tras la primera liberación.
- **Teorema**: 2PL garantiza serializable por conflicto.
- Variantes:

| Variante         | Característica                                                                                                       |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- |
| 2PL básico       | Puede producir interbloqueos y anulación en cascada                                                                  |
| 2PL conservador  | Bloquea TODO antes de empezar → libre de interbloqueos, poco práctico                                                |
| **2PL estricto** | Los bloqueos de escritura se liberan solo tras commit/abort → planificaciones estrictas; el más usado en la práctica |
| 2PL riguroso     | Ni lecturas ni escrituras liberadas hasta commit/abort                                                               |

### Interbloqueo (deadlock) e inanición

- **Interbloqueo**: T1 espera un elemento bloqueado por T2 y viceversa (ciclo de esperas).
- **Detección**: grafo de espera (arco Ti→Tj si Ti espera a Tj); ciclo ⇒ interbloqueo → elegir víctima y abortarla.
- **Prevención** (protocolos libres de interbloqueo):
  - Pre-adquisición (2PL conservador), ordenación previa de elementos, no esperar, tiempos limitados.
  - Con marcas de tiempo: **esperar-morir** (wait-die): la más antigua espera; si la nueva quiere un dato de la antigua, muere y renace. **Herir-esperar** (wound-wait): la antigua hiere (aborta) a la nueva; la nueva espera.
- **Inanición**: una transacción nunca consigue bloquear porque otras siempre se adelantan → evitar con marcas de tiempo o prioridades justas.

## VII.4 Otras técnicas de concurrencia — Prioridad: Media [cap. 18]

### Ordenación por marcas de tiempo (TO)

- **Marca de tiempo TS(T)**: identificador único en orden de llegada (contador o reloj). Sin bloqueos → **libre de interbloqueos**.
- Cada elemento X lleva marca_lectura(X) y marca_escritura(X) (TS mayor que haya leído/escrito X).
- **TO básico**: al leer/escribir, comparar TS(T) con esas marcas; si el orden de serialización se viola → abortar T y relanzarla con TS nueva. Garantiza serializable en el orden de las marcas de tiempo; riesgo de anulación en cascada (añadir protocolo para recuperabilidad).
- **Regla de Thomas**: ignora escrituras obsoletas (TS(T) < marca_escritura(X)) → mejora rendimiento pero pierde serialización por conflicto (la conserva por vista).

### Protocolos optimistas (validación/certificación)

Ideal cuando los conflictos son raros. Tres fases:

1. **Lectura**: T lee y calcula en espacio local, sin bloqueos.
2. **Validación**: comprobar que las actualizaciones no violan serialización.
3. **Escritura**: si valida, copiar resultados a la BD; si no, abortar y reiniciar.

Coste mínimo hasta validar; mal rendimiento bajo alta contención (muchos reinicios).

### Multiversión (MVCC)

Guardar varias versiones de X para que lectores no bloqueen a escritores: 2PL multiversión (con modo certificado) y ordenación multiversión por marcas de tiempo. Base del aislamiento _snapshot_ de los DBMS comerciales.

## VII.5 Recuperación — Prioridad: Media [cap. 19]

Objetivo: restaurar al estado consistente más reciente anterior al fallo. Estrategias según cuándo se escribe en disco:

| Técnica                              | Cuándo escribe en la BD                                | Recuperación                                                 | Nombres                             |
| ------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------------ | ----------------------------------- |
| **Actualización diferida**           | Solo tras commit                                       | Solo REDO (nunca hay que deshacer: nada sucio llegó a disco) | NO-UNDO/REDO                        |
| **Actualización inmediata**          | Puede escribir antes de commit                         | UNDO de no confirmadas (+REDO de confirmadas)                | UNDO/REDO (la usual) o UNDO/NO-REDO |
| **Paginación en la sombra (shadow)** | Copia el bloque a otra ubicación; mantiene BFIM y AFIM | Restaurar punteros a la versión anterior                     | NO-UNDO/NO-REDO (sin log estricto)  |

Conceptos:

- **BFIM/AFIM**: imagen antes/después de la actualización; ambas pueden guardarse.
- **Registro anticipado (write-ahead logging, WAL)**: la entrada del log (con BFIM y AFIM) debe volcarse a disco ANTES de escribir el bloque de datos.
- **Robar/no-robar**: ¿puede el buffer forzar a disco páginas de una transacción no confirmada? No-robar simplifica (evita UNDO). **Forzar/no-forzar**: ¿se escriben todas las páginas al commit? No-forzar exige REDO.
- **Checkpoint (punto de control)**: vuelca buffers y escribe `[checkpoint]` en el log periódicamente → acota el trabajo de recuperación: las transacciones confirmadas antes del checkpoint no necesitan REDO.
- Procedimientos tipo: RDU_S/RDU_M (diferida mono/multiusuario, listas de confirmadas desde el checkpoint → REDO) y RIU_S/RIU_M (inmediata → UNDO de activas, REDO de confirmadas tras el último checkpoint).

---

# PARTE VIII — Física: almacenamiento, índices y consultas

> Fuente: Elmasri caps. 13-16. Prioridad: Baja-Media (según alcance del curso).

## VIII.1 Almacenamiento: memoria, discos y buffers — Prioridad: Baja [cap. 13]

- **Jerarquía**: memoria primaria (volátil, rápida) vs secundaria (discos magnéticos, SSD) y terciaria (ópticos, cintas).
- **Disco magnético**: platos, pistas, sectores (bloque = unidad de transferencia), cilindros, cabezales. Tiempo de acceso ≈ seek + latencia rotacional + transferencia.
- **Buffer**: caché en memoria de bloques de disco; gestión por el gestor de buffer (ver VII.5 robar/no-robar). **Doble buffer** permite leer el siguiente bloque mientras se procesa el actual.
- **RAID**: redundancia repartiendo datos en varios discos (segmentación + paridad) para fiabilidad y paralelismo.

## VIII.2 Organización de ficheros — Prioridad: Baja [cap. 13]

| Organización              | Cómo ubica registros                             | Fortaleza / debilidad                                                                            |
| ------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| **Heap (desordenado)**    | Insertar al final                                | Inserción rápida; búsqueda lineal                                                                |
| **Ordenado (secuencial)** | Ordenado por clave de ordenación                 | Búsqueda binaria eficiente; inserciones costosas                                                 |
| **Disperso (hash)**       | Función hash sobre la clave de dispersión → cubo | Acceso puntual O(1); malo para rangos. Variantes dinámicas: extensible (con directorio) y lineal |

Una **organización secundaria** (índices) da acceso eficaz por campos alternos a la organización principal.

## VIII.3 Índices — Prioridad: Media [cap. 14]

### Índices ordenados de un nivel

| Tipo                             | Campo indexado                                   | Estructura                                                                 |
| -------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------- |
| **Principal**                    | Clave de ordenación del fichero (clave)          | Una entrada `<K(i), P(i)>` POR BLOQUE (escaso)                             |
| **De agrupamiento (clustering)** | Campo de ordenación NO clave                     | Una entrada por valor distinto, con puntero al primer bloque de cada grupo |
| **Secundario**                   | Cualquier otro campo; fichero NO ordenado por él | Denso: una entrada por registro (o por valor con indirección)              |

Solo puede haber un índice principal o de agrupamiento (el fichero solo está físicamente ordenado una vez); secundarios ilimitados. El secundario es denso y más costoso, pero evita búsquedas lineales.

### Multinivel y árboles

- Tratar el índice de un nivel como fichero ordenado → indexarlo a su vez (**multinivel**); base de ISAM.
- **Árboles B/B+**: multinivel dinámico que se reequilibra en inserción/borrado. El **B+-árbol** guarda todas las entradas en hojas encadenadas (buenas para rangos) y es la estructura de índice predeterminada en los RDBMS.
- Dispersión extensible como alternativa dinámica.

## VIII.4 Procesamiento y optimización de consultas — Prioridad: Media [cap. 15]

Pipeline de ejecución: SQL → análisis → consulta en álgebra relacional → árbol de consultas → optimizador → **plan de ejecución** (métodos de acceso + algoritmos) → evaluación.

Algoritmos representativos:

- **Ordenación externa** (sort-merge en dos fases) para ORDER BY/GROUP BY.
- **Selección**: búsqueda lineal vs binaria (fichero ordenado) vs índice.
- **Concatenación (JOIN)**: J1 bucle anidado (fuerza bruta; bucle externo = fichero menor), J2 bucle anidado con índice, J3 ordenación-mezcla (si ambos ordenados), J4 dispersión/particionada.

### Optimización heurística (conexión con I.7)

Reglas de transformación algebraica (conmutatividad/asociatividad de ∪, ∩, ⋈; distribución de σ y π sobre ⋈) permiten reordenar árboles. Algoritmo heurístico:

1. Descomponer conjunciones de σ en selecciones individuales.
2. Mover σ lo más abajo posible en el árbol.
3. Reordenar hojas: primero las concatenaciones más restrictivas; evitar productos cartesianos (convertir × en ⋈ moviendo la condición).
4. Encadenar π para proyectar atributos innecesarios cuanto antes.
5. Identificar subárboles ejecutables en un solo paso (pipelining).

**Regla heurística principal**: aplicar primero las operaciones que reducen los resultados intermedios (σ y π lo más abajo posible). El plan final añade métodos de acceso y algoritmos; el coste se estima con estadísticas (tamaños, factores de selección).

## VIII.5 Diseño físico — Prioridad: Baja [cap. 16]

Decisiones de indexación:

1. **¿Cuándo indexar?** Atributos usados en condiciones de igualdad/rango o de join; claves siempre.
2. **¿Qué indexar?** Multiatributo si varias columnas aparecen juntas en consultas (el orden dentro del índice debe reflejar las consultas).
3. **¿Cuál agrupar?** Máximo un principal/agrupado por tabla; favorece rangos; no agrupar si la respuesta sale solo del índice.
4. **¿Árbol o dispersión?** B+-árbol por defecto (igualdad + rango); dispersión solo para igualdad.
5. Ficheros muy volátiles → dispersión dinámica.

**Refinación continua**: monitorizar con utilidades trace/planes de ejecución; refinar índices, diseño y consultas. Casos típicos donde el optimizador NO usa índices: expresiones aritméticas sobre la columna (`Sueldo/365 > 10.50`), tipos incompatibles en comparación, `IS NULL`, `LIKE '%ez'` (prefijo comodín), subconsultas IN mal formuladas, DISTINCT redundantes.

**Desnormalización consciente** (conexión con V.3): pasar deliberadamente de BCNF/4FN a formas más débiles añadiendo atributos que evitan joins frecuentes (ej. informe ASSIGN vs EMP+PROY+EMP_PROY). Trade-off: reintroduce dependencias parciales/transitivas → redundancia. Alternativa: tablas normalizadas + tabla/vista materializada preconcatenada (ej. guardar ENSEÑAR junto a ENSEÑAR1+ENSEÑAR2 de V.3).

---

# Conexiones transversales

| Puente                                   | Conexión                                                                                                              |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Álgebra ↔ SQL                            | Cada consulta SQL es una expresión algebraica; la división ÷ se implementa con doble NOT EXISTS (I.7 ↔ IV.4)          |
| ER → mapeo → normalización               | El mapeo mecánico (III) suele producir esquemas ya cercanos a 3FN; la normalización (V) verifica y corrige            |
| Integridad ↔ aserciones/triggers         | Las restricciones de I.5 se implementan con constraints (IV.1), aserciones (IV.6) o triggers (IV.7), según el alcance |
| Optimización ↔ equivalencias algebraicas | Reordenar σ/⋈ preservando el resultado (I.7) es la base de la optimización heurística (Parte VIII)                    |
| Esquema ↔ estado                         | Intención/extensión (I.5) reaparece en DFs: propiedad del esquema, no del estado (V.1)                                |
| Participación total ↔ FK                 | La elección del lado de la FK en 1:1 (III.1) minimiza NULLs, directriz 3 de V.2                                       |

# Trampas frecuentes

| #   | Trampa                                     | Corrección                                                             | Sección |
| --- | ------------------------------------------ | ---------------------------------------------------------------------- | ------- |
| 1   | "Cualquier colección de datos es una BD"   | Falso: falta minimundo + propósito                                     | I.1     |
| 2   | Confundir independencia física y lógica    | La lógica es más difícil (vistas sobre el conceptual)                  | I.3     |
| 3   | Asumir que SQL maneja conjuntos            | Trabaja con multiconjuntos → DISTINCT                                  | I.5     |
| 4   | ∪/∩/− sin compatibilidad de esquemas       | Exigen mismos atributos                                                | I.7     |
| 5   | `WHERE col = NULL`                         | Nunca devuelve filas → IS NULL                                         | IV.3    |
| 6   | Filtrar grupos con WHERE                   | Usar HAVING (y viceversa)                                              | IV.4    |
| 7   | Inferir una DF de los datos                | Es semántica del esquema                                               | V.1     |
| 8   | Asumir simetría de DFs                     | X → Y no implica Y → X                                                 | V.1     |
| 9   | Asumir 3FN ⇒ BCNF                          | Solo divergen con determinante no superclave y derecho primo (ENSEÑAR) | V.3     |
| 10  | Asumir BCNF ⇒ 4FN                          | BCNF solo mira DFs, no MVDs                                            | V.5     |
| 11  | Preferir BCNF siempre                      | Puede perder conservación de dependencias; no-aditividad es lo crítico | V.4     |
| 12  | Colocar mal la FK en 1:1                   | Va en el lado de participación total                                   | III.1   |
| 13  | Mapear M:N con una FK                      | Exige tabla propia                                                     | III.1   |
| 14  | Joins por atributos homónimos cualesquiera | Generan tuplas falsas; solo PK/FK                                      | III.3   |
| 15  | Confundir DELETE y DROP                    | DELETE vacía; DROP borra definición                                    | IV.1    |

# Glosario maestro

_(Términos principales; definiciones en las secciones indicadas entre paréntesis:_

| Término                                                              | Sección              |
| -------------------------------------------------------------------- | -------------------- |
| Agregación (γ), álgebra relacional                                   | I.7                  |
| Aislamiento (ACID), estados de transacción                           | VII.1                |
| Aserción                                                             | IV.6                 |
| Atributo (simple/compuesto/multivalor/derivado)                      | II.1                 |
| Atributo primo / no primo                                            | V.1                  |
| BCNF, 3FN, 2FN, 1FN                                                  | V.3                  |
| Catálogo, esquema SQL                                                | IV (concepto previo) |
| Clave (candidata/primaria/secundaria/parcial/sustituta/foránea)      | I.5, II.3, III.2     |
| Cobertura mínima, reglas de Armstrong, clausura X⁺                   | V.1                  |
| Categoría (tipo unión), especialización/generalización, entramado    | II.4                 |
| DDL/DML/DCL                                                          | IV.1, IV.2, IV.8     |
| Dependencia funcional/transitiva/parcial, MVD, JD, inclusión         | V.1, V.5             |
| Dominio                                                              | I.5                  |
| Entidad (regular/débil/propietaria)                                  | II.1, II.3           |
| Equivalencias del álgebra (optimización)                             | I.7, VIII.4          |
| EQUIJOIN, tuplas falsas                                              | III.3                |
| Esquema vs instancia (intención/extensión)                           | I.5                  |
| Forma normal 4FN/5FN/PJNF/DKNF                                       | V.5                  |
| GRANT/REVOKE, DAC/MAC/RBAC                                           | IV.8                 |
| Independencia física/lógica, niveles externo/conceptual/interno      | I.3                  |
| Índice (principal/agrupado/secundario/B+-árbol)                      | VIII.3               |
| Interbloqueo, inanición, 2PL, marcas de tiempo, validación optimista | VII.3, VII.4         |
| Log, checkpoint, UNDO/REDO, WAL                                      | VII.1, VII.5         |
| Metadatos, minimundo, modelo de datos, SGBD                          | I.1, I.2             |
| No-aditividad (sin pérdida), conservación de dependencias            | V.4                  |
| Planificación (schedule), serializabilidad, grafo de precedencia     | VII.2                |
| Procedimiento almacenado, función, trigger (ECA)                     | IV.7                 |
| Relación, tupla, superclave                                          | I.5                  |
| Transacción, ACID                                                    | VII.1                |
| Vista (actualizabilidad)                                             | IV.5                 |

# Anexo: banco de preguntas

> Las 56 preguntas de los 7 bloques, agrupadas por prioridad. Formato:
> pregunta → sección donde está la respuesta.

## Prioridad Alta

| #   | Pregunta                                                                                                                    | Sección     |
| --- | --------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 1   | Defina DF formalmente y explique por qué una DF no puede inferirse de una extensión particular                              | V.1         |
| 2   | Calcule X⁺ para un F dado (ej. F = {A→B, B→C, AC→D}; X = A) y diga si A→D se cumple                                         | V.1         |
| 3   | Demuestre si una relación está en 2FN/3FN/BCNF dado su F (checklist)                                                        | V.3         |
| 4   | ¿Cuál es el único caso en que una relación está en 3FN pero no en BCNF? Ejemplifique con ENSEÑAR                            | V.3         |
| 5   | Explique las 3 anomalías de actualización con un ejemplo y relacione cada una con la FN que la elimina                      | V.2, V.3    |
| 6   | ¿Qué garantiza el algoritmo 11.4 que no garantizan 11.2 y 11.3? ¿Por qué BCNF puede perder conservación de dependencias?    | V.4         |
| 7   | Explique por qué una relación todo-clave puede no estar en 4FN. ¿Qué estructura de datos la causa?                          | V.5         |
| 8   | Propiedades de descomposición: ¿cuál es crítica y por qué? ¿Cómo se verifica con NJB?                                       | V.4         |
| 9   | Explique las tres partes del modelo relacional (estructura, integridad, manipulación). ¿Qué problema resolvió Codd?         | I.5         |
| 10  | ¿Por qué el modelo relacional define la relación como conjunto sin orden? ¿Implicaciones frente a SQL (multiconjuntos)?     | I.5         |
| 11  | Liste los 7 operadores fundamentales del álgebra con símbolo y equivalente SQL                                              | I.7         |
| 12  | Escriba en álgebra y en SQL: "artistas de USA que publicaron un álbum en 1995" (σ, ⋈, π)                                    | I.7, IV.4   |
| 13  | ¿Qué es la división (÷)? ¿Cómo se expresa en SQL?                                                                           | IV.4        |
| 14  | Diferencie lenguaje procedural vs declarativo. ¿Por qué las equivalencias algebraicas importan para la optimización?        | I.6, VIII.4 |
| 15  | Defina formalmente tipo de entidad, conjunto de entidades y tipo de relación. ¿Por qué la clave es restricción del esquema? | II.1        |
| 16  | ¿Una relación ternaria equivale a tres binarias? Justifique con SUMINISTRO/PUEDE_SUMINISTRAR y condición de equivalencia    | II.5        |
| 17  | Enumere las 4 combinaciones de restricciones de especialización y su notación. ¿Cuál es la opción por defecto y por qué?    | II.4        |
| 18  | Diferencie categoría (tipo unión) de subclase compartida: subconjunto de qué operación es cada una; herencia en cada caso   | II.4        |
| 19  | ¿Por qué una relación M:N requiere tabla propia y una 1:N no? Justifique con el modelo de FKs                               | III.1       |
| 20  | Mapee un mini-diagrama ER (débil + 1:1 + M:N con atributo) a esquema relacional completo                                    | III.1       |
| 21  | Compare 8A vs 8C: restricciones exigidas y trade-off (JOINs vs NULLs)                                                       | III.2       |
| 22  | ¿Por qué `WHERE col = NULL` no devuelve filas? Explique con la lógica de tres valores                                       | IV.3        |
| 23  | WHERE vs HAVING: qué filtra cada uno y orden de evaluación de las cláusulas                                                 | IV.4        |
| 24  | Escriba en SQL "empleados que trabajan en todos los proyectos del departamento X" (división, doble NOT EXISTS)              | IV.4        |
| 25  | ¿Qué vistas son actualizables? Justifique por qué una vista con agregación no lo es                                         | IV.5        |

## Prioridad Media-alta

| #   | Pregunta                                                                                                                                                  | Sección      |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| 26  | ¿En qué lado se pone la FK de una relación 1:1 y por qué? ¿Qué alternativas existen y cuándo se usan?                                                     | III.1        |
| 27  | ¿Qué es la clave sustituta en el paso 9 y cuándo es necesaria?                                                                                            | III.2        |
| 28  | ¿Cuántos EQUIJOINs se necesitan para reconstruir cada tipo de relación y por qué?                                                                         | III.3        |
| 29  | ¿Por qué se recomienda CASCADA en FKs de entidades débiles, M:N y multivalores?                                                                           | III.1, IV.1  |
| 30  | Explique la correspondencia entre "atributo multivalor" ER y su implementación relacional                                                                 | III.1, III.3 |
| 31  | Diferencia entre INNER, LEFT OUTER y NATURAL JOIN con ejemplo de filas conservadas                                                                        | IV.4         |
| 32  | ¿Qué acciones referenciales existen y cuál usaría para una entidad débil? ¿Por qué?                                                                       | IV.1         |
| 33  | Explique la subconsulta correlacionada: ¿cuántas veces se evalúa y por qué?                                                                               | IV.4         |
| 34  | ¿Por qué los duplicados se conservan por defecto en SQL si la teoría trabaja con conjuntos?                                                               | I.5, IV.2    |
| 35  | ¿Qué garantiza la restricción de integridad referencial y qué opciones hay ante una violación?                                                            | I.5, IV.1    |
| 36  | Compare el modelo documental con el relacional para una relación M:N: ¿dónde vive la asociación en cada uno?                                              | I.8          |
| 37  | Represente la especialización {EMPLEADO → SECRETARIA, INGENIERO, TÉCNICO} con predicado sobre TipoTrabajo: ¿qué restricciones se deducen automáticamente? | II.4         |
| 38  | ¿Cuándo una dependencia de existencia NO produce una entidad débil? Ejemplifique                                                                          | II.3         |
| 39  | ¿Por qué los atributos de una M:N no pueden migrar a una entidad participante, pero los de una 1:N sí (lado N)?                                           | II.2         |
| 40  | En un entramado con herencia múltiple, ¿cuántas veces se hereda un atributo por dos caminos? ¿Qué regla lo garantiza?                                     | II.4         |
| 41  | Defina las 4 propiedades ACID indicando qué mecanismo garantiza cada una                                                                                  | VII.1        |
| 42  | ¿Qué es la serializabilidad y por qué define la corrección de un plan?                                                                                    | VII.2        |
| 43  | Ordene los niveles de aislamiento SQL y explique qué problemas permite cada uno                                                                           | VII.4        |
| 44  | ¿Qué diferencia hay entre aserción y trigger para mantener la integridad?                                                                                 | IV.6, IV.7   |

## Prioridad Media

| #   | Pregunta                                                                                                     | Sección  |
| --- | ------------------------------------------------------------------------------------------------------------ | -------- |
| 45  | Defina BD con sus propiedades implícitas. ¿Cuándo un conjunto de datos NO es una BD?                         | I.1      |
| 46  | Compare archivos tradicionales vs SGBD en redundancia, dependencia programa-datos y concurrencia             | I.2      |
| 47  | Explique las 5 características del enfoque SGBD. ¿Cuál las diferencia de un sistema de archivos?             | I.2      |
| 48  | Diferencie independencia física y lógica. ¿Por qué la lógica es más difícil?                                 | I.3      |
| 49  | Describa los 3 niveles de la arquitectura con sus esquemas y mapeos                                          | I.3      |
| 50  | ¿Qué es un modelo de datos? Clasifíquelos en conceptuales, de representación y físicos con ejemplos          | I.2, I.8 |
| 51  | Diferencie DML de alto nivel vs bajo nivel con ejemplo de uso                                                | I.6      |
| 52  | Explique el rol del DBA y de cada tipo de usuario final. ¿Qué interfaz usa un usuario paramétrico y por qué? | I.4      |
| 53  | ¿Qué ventajas aporta un procedimiento almacenado frente a enviar SQL desde la aplicación?                    | IV.7     |
| 54  | Defina el modelo ECA de triggers; BEFORE/AFTER y FOR EACH ROW vs STATEMENT; riesgo de cascada                | IV.7     |
| 55  | Diferencie procedimiento, función y trigger en SQL/PSM                                                       | IV.7     |
| 56  | Explique con un ejemplo concreto cada uno de los 4 problemas de concurrencia                                 | VII.3    |

Preguntas nuevas cubiertas por las Partes VI-VIII (complemento, sin fuente original):

- Las 6 fases del diseño: ¿cuáles son y dónde hay bucles de retroalimentación? → VI.1
- Metodología centralizada vs integración de vistas → VI.1
- Algoritmo del grafo de precedencia: constrúyalo para un plan dado y decida si es serializable → VII.2
- Planificaciones recuperables / que evitan cascada / estrictas: defínalas y ordénelas → VII.2
- 2PL: enuncie el protocolo, sus variantes y cuál se usa en la práctica → VII.3
- Esperar-morir vs herir-esperar: ¿cómo evitan interbloqueos? → VII.3
- Actualización diferida vs inmediata vs paginación en la sombra: ¿qué operaciones de recuperación exige cada una? → VII.5
- ¿Cuándo conviene un índice secundario y cuándo uno agrupado? → VIII.3, VIII.5

# Apéndice: temas fuera de alcance

| Tema                                | Capítulos  |
| ----------------------------------- | ---------- |
| BD de objetos y objeto-relacionales | 20-22      |
| Seguridad avanzada                  | 23 (resto) |
| BD distribuidas y cliente-servidor  | 25         |
| PHP web                             | 26         |
| XML                                 | 27         |
| Minería de datos                    | 28         |
| Data warehouse y OLAP               | 29         |
| Tecnologías emergentes              | 30         |
