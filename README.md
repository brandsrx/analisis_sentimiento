# Clasificación de Texto: Mensajes de Telegram UMSA 🚀

Este proyecto implementa un sistema de **Procesamiento de Lenguaje Natural (NLP)** para la clasificación automática de mensajes de texto provenientes de grupos de Telegram universitarios. El objetivo principal es categorizar los mensajes en dos clases: **Académico** y **Social**, utilizando representaciones vectoriales y modelos de aprendizaje supervisado[cite: 1].

## 🎯 Objetivos
*   Aplicar técnicas de preprocesamiento avanzadas (Lematización y Regex para modismos locales)[cite: 1].
*   Comparar representaciones de texto: **Bag of Words (BoW)** y **TF-IDF**[cite: 1].
*   Reducir la dimensionalidad mediante **PCA** para visualización[cite: 1].
*   Evaluar y comparar el desempeño de modelos **Naive Bayes** y **Support Vector Machine (SVM)**[cite: 1].

## 🛠️ Tecnologías y Librerías
*   **Python 3.11+**
*   **Pandas & Numpy**: Manejo de estructuras de datos.
*   **Scikit-learn**: Implementación de modelos y vectorización.
*   **spaCy**: Lematización y tokenización avanzada (modelo `es_core_news_sm`).
*   **Matplotlib & Seaborn**: Visualización de datos y matrices de confusión.

## ⚙️ Metodología

### 1. Preprocesamiento
Se aplicó un flujo de limpieza riguroso para manejar el lenguaje informal de Telegram[cite: 1]:
*   **Normalización**: Conversión a minúsculas y eliminación de caracteres especiales.
*   **Limpieza de URLs y Emojis**: Traducción de emojis a texto semántico.
*   **Regex Personalizado**: Identificación de modismos bolivianos (ej. "x2", "x3") convertidos a la categoría "apoyo"[cite: 1].
*   **Lematización**: Reducción de palabras a su raíz lingüística mediante spaCy[cite: 1].

### 2. Representación Vectorial
Se implementaron dos estrategias para la construcción del vocabulario de **5,640 términos**:
*   **Bag of Words (BoW)**: Basado en la frecuencia absoluta de términos.
*   **TF-IDF**: Ponderación de relevancia basada en la frecuencia inversa de documento[cite: 1].

### 3. Modelado
El dataset fue dividido en **80% entrenamiento** y **20% prueba**, evaluando los siguientes algoritmos[cite: 1]:
*   **Multinomial Naive Bayes**.
*   **SVM (Support Vector Machine)** con kernel lineal.

## 📊 Resultados Experimentales

A continuación se detallan las métricas obtenidas en la fase de evaluación[cite: 1]:

| Modelo | Representación | Accuracy | Precision | Recall | F1-Score |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SVM** | **BoW** | **0.9585** | **0.9591** | **0.9585** | **0.9587** |
| **SVM** | **TF-IDF** | 0.9536 | 0.9532 | 0.9536 | 0.9533 |
| **Naive Bayes** | **BoW** | 0.9052 | 0.9032 | 0.9052 | 0.9034 |
| **Naive Bayes** | **TF-IDF** | 0.8761 | 0.8833 | 0.8761 | 0.8636 |

## 🧠 Análisis Crítico
*   **Mejor Configuración**: El modelo **SVM combinado con BoW** presentó el desempeño más alto, demostrando robustez ante mensajes cortos[cite: 1].
*   **Dimensionalidad**: El uso de **PCA** permitió visualizar un solapamiento entre clases en 2D, lo que justifica la necesidad de modelos de alta dimensionalidad para una clasificación precisa[cite: 1].
*   **Errores Comunes**: El modelo presenta dificultades menores en mensajes de una sola palabra o confirmaciones ambiguas (ej. "Gracias", "Listo")[cite: 1].

## 🚀 Instalación 
1. Instalar dependencias: `pip install -r requirements.txt`
2. Descargar modelo de spaCy: `python -m spacy download es_core_news_sm`


