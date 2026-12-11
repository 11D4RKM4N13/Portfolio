---
title: 'Fundamentos de Android: Persistencia de datos local'
description: Aprende a implementar bases de datos con Room, cómo gestionar la capa de datos y algo más.
date: 2026-11-11
tags: [Android, Fundamentos]
level: intermediate
series: Fundamentos de Android
seriesOrder: 1
draft: true
---

<!--
  ESQUELETO: cada sección indica qué contar. Sustituye las notas por tu texto
  y borra este comentario. Los bloques de código son un punto de partida mínimo.
-->

Una aplicación necesita guardar datos localmente para garantizar la disponibilidad offline, permitiendo que los
usuarios naveguen y utilicen la aplicación sin conexión a Internet mediante cachés locales. Esto mejora la
experiencia de usuario al evitar pantallas en blanco, asegurar la integridad de los datos tras cierres 
de la aplicación o reinicios del dispositivo, y optimizar el rendimiento al reducir la dependencia inmediata de la red.

## Qué vas a aprender

- Qué es Room y qué problema resuelve frente a usar SQLite directamente.
- Las tres piezas de Room: Entity, DAO y Database.
- Cómo leer datos de forma reactiva con Flow.
- Cómo encaja Room en la capa de datos con un repositorio.

## Opciones para guardar datos en Android

Comparación breve para ubicar Room. Ajusta la tabla a tu criterio:

| Opción | Cuándo usarla |
| ------ | ------------- |
| DataStore | Preferencias y valores sueltos (tema, idioma, token) |
| Archivos | Imágenes, documentos, contenido sin estructura |
| Room | Datos estructurados que se consultan, filtran o relacionan |

## Qué es Room

Android nos describe Room como una biblioteca de persistencia de datos de Andriod Jetpack
que actúa como una capa de abstracción sobre SQLite, diseñada para simplificar el manejo de bases
de datos locales en aplicaciones de Android con Kotlin.

Room tiene 3 pilares principales sobre los cuales funciona: Las **Entities** (clases que representan las tablas de la base de datos),
los **DAO** (Data Access Object, interfaces que definen las operaciones de consulta, inserción y actualización) y la clase **RoomDatabase**
(que orquesta el acceso a la base de datos).

## Configuración del proyecto

Dependencias necesarias en `build.gradle.kts` (usa la versión estable más reciente de Room y KSP):

```kotlin
plugins {
    id("com.google.devtools.ksp")
}

dependencies {
    implementation("androidx.room:room-runtime:<versión>")
    implementation("androidx.room:room-ktx:<versión>")
    ksp("androidx.room:room-compiler:<versión>")
}
```

**room-runtime** es la librería principal de Room, parte de Android Jetpack.
Y para que funcione correctamente se debe complementar con un procesador de anotaciones:
**KSP** (Kotlin Symbol Processing) de amplia recomendación actualmente para desarrollos con Kotlin.

Y adicionalmente, suele integrarse con extensiones opcionales como **room-ktx** para soportar **Corrutinas de Kotlin** y
**room-paging** para manejar conjuntos de datos grandes de manera eficiente.

## Las tres piezas de Room

Vamos a construir una apliación que nos permita gestionar un listado de tareas offline,
por lo cual vamos a utilizar Room para lograr insertar, actualizar y eliminar la información de la aplicación.

### 1. Entity: la tabla

```kotlin
@Entity(tableName = "tareas")
data class Tarea(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val titulo: String,
    val completada: Boolean = false,
)
```
Como se menciono anteriormente, Room tiene 3 pilares, el primero son las Entities, en este caso
tenemos una **data class** de Kotlin que representa una tarea en nuestra aplicación. 

Y como elementos nuevos empezamos a ver **anotaciones** que van dotando a la clase de características propias de Room, como por ejemplo la
anotación **@Entity(tableName = "tareas")**, esta anotación le dice a nustra aplicación, que la data class será interpretada por SQLite
como una tabla en la base de datos, y la propiedad *tableName* indica el nombre de esa tabla, si no se define esta propiedad, la tabla quedará
por defecto con el nombre de la data class

La anotación que sigue es *'@PrimaryKey'*, esto nos quiere decir que el miembro de la data class id, será la clave primaria de nuestra tabla
en la base de datos.

Finalmente como miembros de la clase tenemos: id, clave primaria, titulo y completada, estas serán las columnas de nuestra tabla en la base de datos.

### 2. DAO: las operaciones

```kotlin
@Dao
interface TareaDao {
    @Query("SELECT * FROM tareas ORDER BY id DESC")
    fun observarTodas(): Flow<List<Tarea>>

    @Insert
    suspend fun insertar(tarea: Tarea)

    @Update
    suspend fun actualizar(tarea: Tarea)

    @Delete
    suspend fun eliminar(tarea: Tarea)
}
```

Explica: por qué las escrituras son `suspend`, por qué la lectura devuelve `Flow`
y que Room comprueba la consulta SQL al compilar.

### 3. Database: el punto de acceso

```kotlin
@Database(entities = [Tarea::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun tareaDao(): TareaDao
}
```

Y cómo crear la instancia (una sola para toda la app):

```kotlin
val db = Room.databaseBuilder(context, AppDatabase::class.java, "app.db").build()
```

Explica por qué debe ser única: inyección de dependencias (Hilt) o un singleton.

## La capa de datos: el repositorio

Explica por qué la UI no debería hablar directamente con el DAO.

```kotlin
class TareaRepository(private val dao: TareaDao) {
    val tareas: Flow<List<Tarea>> = dao.observarTodas()

    suspend fun agregar(titulo: String) = dao.insertar(Tarea(titulo = titulo))
}
```

## Mostrar los datos en la UI

Cómo el ViewModel expone los datos del repositorio (por ejemplo con `stateIn`)
y cómo la pantalla se actualiza sola cuando cambia la base de datos.

## Un caso real

Un ejemplo de tu experiencia: por ejemplo, guardar transacciones o validaciones
localmente cuando el dispositivo no tiene conexión y sincronizarlas después.

## Errores comunes

- Hacer consultas en el hilo principal.
- Crear varias instancias de la base de datos.
- Cambiar una Entity sin subir la versión ni definir una migración.
- Otro error que hayas visto en proyectos reales.

## Resumen

- Punto clave 1
- Punto clave 2
- Punto clave 3

Una frase que anuncie el siguiente artículo de la serie.

## Para practicar

Un ejercicio corto: por ejemplo, añadir a la Entity un campo de fecha y una
consulta que devuelva solo las tareas pendientes.

