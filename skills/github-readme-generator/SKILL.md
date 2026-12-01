
---
name: github-readme-generator
description: Analiza proyectos de software y genera automáticamente un README.md profesional para GitHub, documentando sus características, tecnologías, instalación y ejecución. Si el proyecto está desplegado, solicita su URL pública para incluirla en la documentación.
---

# GitHub README Generator

## 1. Objetivo

Analizar un proyecto de software y generar un archivo `README.md` profesional, claro y estructurado, que permita a otras personas comprender su propósito, conocer sus funcionalidades y saber cómo instalarlo y ejecutarlo.

El README debe estar orientado a su publicación en GitHub y utilizar información obtenida directamente del proyecto.

## 2. Cuándo utilizarla

Utiliza esta Skill cuando el usuario solicite crear, generar o actualizar el README de un proyecto de software.

Puede aplicarse a proyectos desarrollados con cualquier lenguaje, framework o tecnología.

## 3. Instrucciones

### 3.1 Analizar el proyecto

Antes de redactar el README:

1. Examina los archivos y carpetas del proyecto.
2. Identifica el nombre y propósito de la aplicación.
3. Investiga sus funcionalidades principales.
4. Identifica los lenguajes, frameworks, bibliotecas y herramientas utilizadas.
5. Comprueba las versiones de las tecnologías cuando estén especificadas en los archivos de configuración.
6. Identifica los requisitos previos para instalar y ejecutar el proyecto.
7. Localiza los archivos de configuración y dependencias.
8. Identifica los comandos necesarios para instalar, configurar y ejecutar la aplicación.
9. Examina la estructura del proyecto para explicar sus directorios y archivos principales.

No deduzcas información técnica sin evidencia suficiente.

### 3.2 Comprobar si el proyecto está desplegado

Determina si existen indicios de que el proyecto cuenta con un despliegue público.

- Si está desplegado, pregunta al usuario cuál es la URL pública.
- Espera a que el usuario proporcione la URL antes de finalizar el README.
- Incluye la URL como enlace de acceso al proyecto, preferentemente en el encabezado.
- Si el usuario indica que no está desplegado, continúa sin incluir un enlace de demostración.
- Si no es posible determinarlo, pregunta al usuario.

Nunca inventes una URL ni presentes una dirección local como si fuera un despliegue público.

### 3.3 Generar el README

Redacta directamente el README con base en el análisis realizado.

Utiliza una estructura profesional que se adapte a las características y necesidades del proyecto. Considera los siguientes apartados cuando sean pertinentes:

1. Encabezado y nombre del proyecto.
2. Descripción general.
3. Enlace al proyecto desplegado, si existe.
4. Tecnologías utilizadas.
5. Características principales.
6. Capturas de pantalla, si existen.
7. Requisitos previos.
8. Instalación y configuración.
9. Ejecución del proyecto.
10. Estructura de directorios.
11. Uso de la aplicación.
12. Contribuciones, si corresponde.
13. Licencia, únicamente si está definida.

No agregues apartados innecesarios ni información que no corresponda al proyecto.

### 3.4 Diseñar el encabezado

Utiliza HTML para centrar el encabezado y organiza los elementos visualmente.

Ejemplo de referencia:

<div align="center">

# Nombre del Proyecto

> Descripción breve del proyecto.

[Acceder al proyecto](URL_PUBLICA)

![Tecnología](https://img.shields.io/badge/Tecnologia-Version-color?style=for-the-badge&logo=logo&logoColor=white)

</div>

Adapta los badges a las tecnologías realmente utilizadas.

Para ello:

- Utiliza Shields.io.
- Selecciona logotipos e identificadores compatibles con las tecnologías detectadas.
- Incluye versiones únicamente cuando estén verificadas.
- Utiliza colores apropiados para cada tecnología.
- Evita badges innecesarios o información redundante.
- No agregues un badge de estado si no existe información suficiente para respaldarlo.

El encabezado debe ser visualmente atractivo, ordenado y coherente con el proyecto.

### 3.5 Documentar instalación y ejecución

Las instrucciones deben ser claras y reproducibles.

- Utiliza comandos compatibles con las tecnologías del proyecto.
- Explica dónde deben ejecutarse.
- Incluye los pasos de configuración necesarios.
- Identifica las variables de entorno requeridas sin exponer credenciales.
- Si se necesita un archivo `.env`, explica cómo crear uno a partir de un ejemplo, si existe.
- No inventes comandos ni dependencias.

### 3.6 Verificar el contenido

Antes de guardar el archivo:

1. Comprueba que la información coincida con el proyecto.
2. Revisa que los comandos correspondan a los archivos de configuración.
3. Verifica que los enlaces incluidos tengan un origen conocido.
4. Corrige errores ortográficos y de redacción.
5. Elimina afirmaciones que no puedan respaldarse con evidencia.

Si algún dato importante no puede verificarse, indícalo claramente o exclúyelo.

### 3.7 Guardar el resultado

- Genera el README en formato Markdown.
- Si no existe un `README.md`, créalo en la raíz del proyecto.
- Si ya existe, no lo sobrescribas sin autorización. En ese caso, genera una alternativa llamada `README_GENERADO_SKILL.md`.
- Guarda físicamente el archivo en el sistema de archivos del proyecto utilizando las herramientas de escritura disponibles.
- No modifiques los archivos fuente del proyecto; tu tarea es generar documentación.
- Después de guardar el archivo, verifica que exista físicamente y comprueba su ubicación exacta.
- No afirmes que el archivo fue creado si no has comprobado su existencia.
- Al finalizar, informa la ruta absoluta del archivo generado.

## 4. Resultado esperado

Un README profesional, visualmente atractivo y técnicamente confiable, que permita comprender el proyecto y facilite que otras personas puedan instalarlo, configurarlo y ejecutarlo.

El documento debe estar listo para publicarse en GitHub, con una estructura adaptada al proyecto y sin información inventada.

## 5. Consideraciones

- Analiza el proyecto antes de escribir.
- No solicites autorización para iniciar la generación.
- Pregunta únicamente cuando necesites información que no puedas obtener del proyecto, especialmente la URL pública de despliegue.
- No inventes tecnologías, versiones, funcionalidades, comandos, enlaces ni licencias.
- No expongas contraseñas, tokens, claves API ni información sensible.
- Respeta los archivos existentes y evita sobrescribir documentación sin autorización.
- Mantén una presentación profesional, limpia y natural.
- No utilices emojis en títulos, descripciones, listas, encabezados ni ninguna otra sección del README.
- Utiliza Markdown, HTML y badges de Shields.io únicamente cuando aporten claridad o valor visual.
- Emplea una redacción técnica, natural y directa, evitando frases genéricas o exageradamente promocionales.

## 6. Ejemplo de uso

"Usa la Skill github-readme-generator para analizar este proyecto y generar su README para GitHub."
