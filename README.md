# XML con DOM

Programa en Java que abre un XML de libros, lo cambia en memoria y lo guarda en otro fichero. Es una práctica de Acceso a Datos, de 2.º de DAM (noviembre de 2023).

## Qué hace

1. Abre `Libros.xml` y lo carga entero en memoria como un árbol DOM.
2. Escribe en pantalla el año, el autor y el título de cada libro.
3. Añade «Yerma», de Lorca, y borra «Don Quijote».
4. Guarda el resultado en `LibrosDeDom.xml`, sin tocar el original.

## Cómo está hecho

`AccesoDOM.java` tiene un método para cada paso y `Practica14GuardarElDOMComoXML.java` los llama en orden. Usa las clases de XML que ya trae Java, sin librerías aparte.

La misma lista de libros, leída con SAX en vez de con DOM, está en [AbrirYRecorrerUnXMLConSAX_JAMR](https://github.com/Juaanmr/AbrirYRecorrerUnXMLConSAX_JAMR).

## Cómo probarlo

Abre la carpeta `Practica 1.4. Guardar el DOM como XML` en NetBeans y ejecuta el proyecto. Está hecho con Java 17.
