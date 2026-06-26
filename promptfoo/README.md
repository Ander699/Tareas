# Chatbot Educativo - Prompt Testing con Promptfoo y Gemini

## Integrantes

* Anderson Buitrago Guerrero
* Daniel Jose Sierra Ricaurte

---

# Descripción

Este proyecto corresponde a la actividad práctica de **Inteligencia Artificial I**, cuyo objetivo es implementar y evaluar un chatbot educativo utilizando **Promptfoo** y **Google Gemini 2.5 Flash**.

Se realizaron pruebas automatizadas para verificar la calidad, claridad y consistencia de las respuestas generadas por la inteligencia artificial mediante diferentes prompts y casos de prueba.

---

# Objetivos

* Configurar un entorno de Prompt Testing.
* Implementar un chatbot educativo basado en IA.
* Evaluar automáticamente las respuestas generadas.
* Comparar el comportamiento de diferentes prompts.
* Aplicar conceptos de QA (Quality Assurance) para Inteligencia Artificial.

---

# Tecnologías utilizadas

* Node.js
* npm
* Promptfoo
* Google Gemini 2.5 Flash
* YAML

---

# Configuración del proyecto

## Instalar Promptfoo

```bash
npm install -g promptfoo
```

## Configurar la API de Gemini

En Windows (CMD):

```cmd
set GOOGLE_API_KEY=TU_API_KEY
```

O utilizando un archivo `.env`:

```env
GOOGLE_API_KEY=TU_API_KEY
```

---

# Archivo de configuración

El proyecto utiliza el archivo:

```text
promptfooconfig.yaml
```

Este archivo contiene:

* Provider: `google:gemini-2.5-flash`
* Dos prompts educativos.
* Casos de prueba.
* Assertions para validar las respuestas.

---

# Prompts evaluados

## Prompt 1

```text
Eres un profesor de secundaria.
Explica el siguiente tema de forma sencilla y clara:
{{tema}}
```

Este prompt genera explicaciones detalladas para estudiantes.

---

## Prompt 2

```text
Resume el siguiente tema en máximo 50 palabras:
{{tema}}
```

Este prompt produce respuestas breves y fáciles de comprender.

---

# Casos de prueba

Se evaluaron los siguientes temas:

* Inteligencia Artificial
* Sistema Solar

Cada tema fue procesado con ambos prompts.

---

# Assertions utilizadas

Se emplearon diferentes tipos de validación:

* `javascript`

```javascript
output.length < 700
```

Permite comprobar que la respuesta no exceda la longitud esperada.

---

# Resultados obtenidos

Durante las pruebas se observaron los siguientes resultados:

## Prompt de explicación

* Generó respuestas completas y correctas.
* No cumplió con la condición de longitud.
* Resultado: **FAIL**.

## Prompt de resumen

* Generó respuestas claras y concisas.
* Cumplió todas las condiciones definidas.
* Resultado: **PASS**.

---

# Análisis

Las pruebas evidencian que el diseño del prompt influye directamente en la respuesta del modelo de inteligencia artificial.

El prompt orientado a explicar conceptos proporciona información más extensa, mientras que el prompt de resumen produce respuestas más cortas y adecuadas para restricciones de longitud.

Promptfoo permitió identificar automáticamente estas diferencias mediante las assertions configuradas.

---

# Evidencias

## Figura 1. Resultados de las pruebas - Inteligencia Artificial

![Resultados Inteligencia Artificial](images/image1.png)

**Descripción:** En esta prueba se observa que el prompt de explicación no cumple la condición `output.length < 700`, por lo que obtiene **FAIL**. En cambio, el prompt de resumen cumple todas las assertions y obtiene **PASS**.

---

## Figura 2. Resultados de las pruebas - Sistema Solar

![Resultados Sistema Solar](images/image2.png)

**Descripción:** Se evidencia el mismo comportamiento: el prompt de explicación genera una respuesta demasiado extensa (**FAIL**), mientras que el prompt de resumen produce una respuesta breve y correcta (**PASS**).

---

# Ejecución

Para ejecutar las pruebas:

```bash
promptfoo eval
```

Para visualizar el reporte:

```bash
promptfoo view
```

---

# Conclusiones

* Se configuró correctamente Promptfoo con Google Gemini 2.5 Flash.
* Se diseñaron dos prompts con diferentes objetivos educativos.
* Se automatizaron las pruebas mediante Promptfoo.
* Las evaluaciones permitieron detectar diferencias en la calidad y longitud de las respuestas.
* Prompt Testing facilita la validación de modelos de IA antes de su implementación en un chatbot educativo.
