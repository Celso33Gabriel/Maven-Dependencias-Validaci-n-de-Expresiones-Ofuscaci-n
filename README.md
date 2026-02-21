# Implementación de Pila y Ofuscación Maven

Este repositorio contiene una estructura de datos tipo Pila (Stack) personalizada, distribuida como librería Maven, y un proyecto aplicatívo para la validación de expresiones algebraicas.
Estructura del Proyecto

    umg.edu.gt.data-structure.stack: Librería base con la lógica de la Pila.
    stackHandler: Aplicación que consume la librería y valida expresiones.

## Requisitos

    Java JDK 11 o superior.

    Apache Maven.


## Guía de Uso
### * 1. Instalación de la Librería

Genera el artefacto e instálalo en tu repositorio local (.m2):
Bash
cd umg.edu.gt.data-structure.stack
mvn clean install

### * 2. Compilación y Ejecución

Para compilar y ejecutar el validador de expresiones:
Bash
cd ../stackHandler
mvn clean package
mvn exec:java -Dexec.mainClass="stackHandler.handler.Main"

### * 3. Ofuscación con ProGuard

Para generar un JAR con nombres de métodos y variables protegidos:
Bash
mvn clean package -Pobfuscate
    Los artefactos (original y ofuscado) se generan en la carpeta /target.

## Detalles Técnicos de la Pila

Se implementaron y validaron los siguientes métodos clave:
    size(): Retorna la cantidad de elementos actuales.
    getNodeInit(): Retorna la base de la pila.
