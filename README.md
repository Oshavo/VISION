# Procesador de Imágenes - Implementación Completa

## 📋 Resumen de Nuevas Funcionalidades

Este documento describe la implementación de 8 nuevas funcionalidades avanzadas de procesamiento de imágenes, integradas en el proyecto existente siguiendo principios SOLID y buenas prácticas.

### ✨ Funcionalidades Implementadas

1. ✅ **Método de Otsu** - Umbralización automática
2. ✅ **Detección de Harris** - Esquinas (Manual y OpenCV)
3. ✅ **Esqueletización** - 3 métodos (Morfología, Zhang-Suen, Distancia)
4. ✅ **Análisis de Perímetro** - Cálculo y visualización
5. ✅ **Segmentación** - K-Means, Watershed, Mean Shift
6. ✅ **Template Matching** - Manual (SSD) y OpenCV
7. ✅ **Descriptores de Región** - 14 características de forma
8. ✅ **Reconocimiento de Objetos** - KNN y SVM

---

## 🚀 Instalación Rápida

### Paso 1: Clonar/Actualizar el Repositorio

```bash
cd tu-proyecto
# El proyecto ya existe, solo necesitas agregar los nuevos archivos
```

### Paso 2: Instalar Dependencias

```bash
# Dependencias básicas (REQUERIDAS)
pip install numpy pillow opencv-python

# Dependencias opcionales para funcionalidades avanzadas
pip install scikit-learn  # Para clasificador SVM
pip install opencv-contrib-python  # Para Zhang-Suen thinning
```

### Paso 3: Estructura de Archivos

Crear la siguiente estructura en tu proyecto:

```
src/core/advanced/
├── __init__.py
├── otsu_threshold.py
├── harris_corner.py
├── skeletonization.py
├── perimeter_analysis.py
├── segmentation.py
├── template_matching.py
├── region_descriptors.py
└── object_recognition.py
```

### Paso 4: Copiar los Archivos

1. Copia cada módulo en `src/core/advanced/`
2. Actualiza `src/core/image_processor.py`
3. Actualiza `src/app/gui/menu_bar.py`
4. Agrega los nuevos métodos a `src/app/main_window.py`

---

## 📖 Guía de Uso

### Interfaz Gráfica (GUI)

#### 1. Umbralización de Otsu

```
Menú: Avanzado → Umbralización → Método de Otsu
```

**Uso:**
- Carga una imagen
- Selecciona el menú
- La imagen se binariza automáticamente con el umbral óptimo

**Cuándo usar:** Cuando necesitas separar objetos del fondo automáticamente

---

#### 2. Detección de Esquinas (Harris)

```
Menú: Avanzado → Detección de Esquinas → Harris (OpenCV/Manual)
```

**Parámetros:**
- `block_size`: Tamaño de vecindad (típicamente 2-5)
- `ksize`: Apertura de Sobel (impar, 3 o 5)
- `k`: Parámetro libre (0.04-0.06)

**Diferencias:**
- **OpenCV**: Más rápido, usa funciones optimizadas
- **Manual**: Más lento, calcula la matriz M píxel por píxel

---

#### 3. Esqueletización

```
Menú: Avanzado → Esqueletización → (3 opciones)
```

**Opciones:**

a) **Morfología Matemática**
   - Erosión iterativa
   - Robusto y confiable
   - Velocidad media

b) **Zhang-Suen**
   - Algoritmo de thinning estándar
   - Requiere opencv-contrib
   - Más rápido

c) **Transformada de Distancia**
   - Basado en distancias euclidianas
   - Buenos resultados para formas simples

**Cuándo usar:** Análisis de formas, reconocimiento de patrones, OCR

---

#### 4. Análisis de Perímetro

```
Menú: Avanzado → Análisis de Perímetro
```

**Configuración:**
- Área mínima: Filtra objetos pequeños (ruido)

**Resultado:**
- Contornos verdes alrededor de objetos
- Texto azul mostrando perímetro de cada objeto

**Aplicaciones:** Control de calidad, análisis morfológico

---

#### 5. Segmentación

```
Menú: Avanzado → Segmentación → (3 métodos)
```

**a) K-Means**
- Agrupa píxeles en k colores
- Parámetro: Número de clusters (2-10)
- Bueno para: Simplificar imágenes, cuantización de color

**b) Watershed**
- Separa objetos tocándose
- Automático, sin parámetros
- Bueno para: Objetos superpuestos

**c) Mean Shift**
- Suaviza preservando bordes
- Automático
- Bueno para: Reducción de ruido, simplificación

---

#### 6. Template Matching

```
Menú: 
1. Archivo → Cargar plantilla...
2. Avanzado → Template Matching → (OpenCV/Manual)
```

**Proceso:**
1. Carga la imagen principal
2. Carga la plantilla (subimagen a buscar)
3. Selecciona el método
4. La ubicación se marca con un rectángulo

**Diferencias:**
- **OpenCV**: Verde, más rápido, multiple métricas
- **Manual (SSD)**: Rojo, más lento, educativo

**Aplicaciones:** Inspección automatizada, búsqueda de logos

---

#### 7. Descriptores de Región

```
Menú: Avanzado → Reconocimiento de Objetos → Visualizar Descriptores
```

**Descriptores calculados:**
- Área y perímetro
- Circularidad (0-1, 1 = círculo perfecto)
- Relación de aspecto (ancho/alto)
- Extensión (área/rectángulo delimitador)
- Solidez (área/envolvente convexa)
- Diámetro equivalente
- Momentos de Hu (7 invariantes)

**Uso:**
```python
# Extraer descriptores programáticamente
descriptors = processor.extract_region_descriptors(min_area=100)

for desc in descriptors:
    print(f"Área: {desc['area']}")
    print(f"Circularidad: {desc['circularity']}")
    print(f"Momentos Hu: {desc['hu_moments']}")
```

---

#### 8. Reconocimiento de Objetos

**Proceso completo:**

##### Paso 1: Entrenar el Clasificador

```python
from src.core.image_processor import ImageProcessor

processor = ImageProcessor()

# Cargar imágenes de entrenamiento
processor.load_image("circulos.jpg")
descriptors_circulos = processor.extract_region_descriptors()

processor.load_image("cuadrados.jpg")
descriptors_cuadrados = processor.extract_region_descriptors()

# Preparar datos de entrenamiento
training_data = []

for desc in descriptors_circulos:
    training_data.append((desc, "círculo"))

for desc in descriptors_cuadrados:
    training_data.append((desc, "cuadrado"))

# Entrenar
processor.train_object_classifier(training_data, classifier_type='knn')
# o classifier_type='svm' si tienes sklearn
```

##### Paso 2: Reconocer en Nueva Imagen

```python
processor.load_image("imagen_test.jpg")
result = processor.recognize_objects(min_area=100)
processor.save_image("resultado.png", result)
```

**Resultado:** Objetos etiquetados con su clase y confianza

---

## 💡 Ejemplos Prácticos

### Ejemplo 1: Análisis de Monedas

```python
from src.core.image_processor import ImageProcessor

def analizar_monedas(ruta_imagen):
    processor = ImageProcessor(ruta_imagen)
    
    # Preprocesar
    processor.to_grayscale()
    processor.apply_otsu()
    
    # Analizar
    descriptors = processor.extract_region_descriptors(min_area=500)
    
    for i, desc in enumerate(descriptors):
        diametro = desc['equivalent_diameter']
        circularidad = desc['circularity']
        
        # Clasificar por tamaño
        if diametro > 100:
            tipo = "Moneda grande"
        elif diametro > 70:
            tipo = "Moneda mediana"
        else:
            tipo = "Moneda pequeña"
        
        print(f"{tipo}: Ø={diametro:.1f}px, C={circularidad:.3f}")
    
    # Visualizar
    result = processor.visualize_descriptors(min_area=500)
    processor.save_image("monedas_analisis.png", result)

# Usar
analizar_monedas("monedas.jpg")
```

---

### Ejemplo 2: Búsqueda de Logo en Múltiples Imágenes

```python
from src.core.image_processor import ImageProcessor
import os

def buscar_logo_en_carpeta(carpeta_imagenes, ruta_logo):
    processor = ImageProcessor()
    processor.load_template(ruta_logo)
    
    resultados = []
    
    for archivo in os.listdir(carpeta_imagenes):
        if archivo.endswith(('.jpg', '.png')):
            ruta = os.path.join(carpeta_imagenes, archivo)
            processor.load_image(ruta)
            
            try:
                # Buscar logo
                result = processor.apply_template_matching_opencv()
                
                # Guardar resultado
                output = f"resultado_{archivo}"
                processor.save_image(output, result)
                
                resultados.append((archivo, "Logo encontrado"))
            except Exception as e:
                resultados.append((archivo, f"Error: {e}"))
    
    # Reporte
    for archivo, estado in resultados:
        print(f"{archivo}: {estado}")

# Usar
buscar_logo_en_carpeta("./imagenes", "logo.png")
```

---

### Ejemplo 3: Clasificador de Formas Geométricas

```python
from src.core.image_processor import ImageProcessor
from src.core.advanced import region_descriptors

def entrenar_clasificador_formas():
    """Entrena un clasificador para círculos, cuadrados y triángulos"""
    
    processor = ImageProcessor()
    training_data = []
    
    # Cargar imágenes de entrenamiento
    shapes = {
        'circulos.jpg': 'círculo',
        'cuadrados.jpg': 'cuadrado',
        'triangulos.jpg': 'triángulo'
    }
    
    for imagen, etiqueta in shapes.items():
        processor.load_image(imagen)
        descriptors = processor.extract_region_descriptors(min_area=200)
        
        for desc in descriptors:
            training_data.append((desc, etiqueta))
    
    # Entrenar
    processor.train_object_classifier(training_data, classifier_type='svm')
    
    print(f"✓ Clasificador entrenado con {len(training_data)} muestras")
    
    return processor

def clasificar_imagen(processor, ruta_test):
    """Clasifica formas en una nueva imagen"""
    processor.load_image(ruta_test)
    result = processor.recognize_objects(min_area=200)
    processor.save_image("formas_clasificadas.png", result)
    print("✓ Clasificación completada")

# Usar
clf = entrenar_clasificador_formas()
clasificar_imagen(clf, "test_formas.jpg")
```

---

## 🔧 Solución de Problemas

### Error: "opencv-contrib not available"

**Problema:** Zhang-Suen no funciona

**Solución:**
```bash
pip uninstall opencv-python
pip install opencv-contrib-python
```

---

### Error: "sklearn not found"

**Problema:** SVM classifier no funciona

**Solución:**
```bash
pip install scikit-learn
```

O usa el clasificador KNN:
```python
processor.train_object_classifier(data, classifier_type='knn')
```

---

### Error: "Template is larger than image"

**Problema:** La plantilla es más grande que la imagen

**Solución:**
- Verifica que la plantilla sea más pequeña
- Redimensiona la plantilla antes de cargarla

---

### Advertencia: "No objects found"

**Problema:** No se detectan objetos

**Solución:**
- Reduce `min_area`
- Verifica la binarización (Otsu puede no ser óptimo)
- Prueba invertir la imagen

---

## 📊 Comparación de Métodos

### Esqueletización

| Método | Velocidad | Calidad | Requisitos |
|--------|-----------|---------|------------|
| Morfología | ⭐⭐⭐ | ⭐⭐⭐⭐ | OpenCV base |
| Zhang-Suen | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | opencv-contrib |
| Distancia | ⭐⭐⭐⭐ | ⭐⭐⭐ | OpenCV base |

### Segmentación

| Método | Velocidad | Objetos Superpuestos | Automático |
|--------|-----------|---------------------|------------|
| K-Means | ⭐⭐⭐ | ❌ | ⚠️ (necesita k) |
| Watershed | ⭐⭐ | ✅ | ✅ |
| Mean Shift | ⭐⭐ | ⚠️ | ✅ |

### Template Matching

| Método | Velocidad | Precisión | Educativo |
|--------|-----------|-----------|-----------|
| OpenCV | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |
| Manual | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

---

## 🎯 Mejores Prácticas

### 1. Preprocesamiento

Siempre preprocesa tus imágenes:
```python
processor.to_grayscale()  # Si la imagen es RGB
processor.apply_otsu()     # Binarizar si es necesario
```

### 2. Parámetros

Ajusta parámetros según tu caso:
- `min_area`: Filtra ruido
- `k` (K-Means): Menos clusters = más simple
- `block_size` (Harris): Más grande = menos esquinas

### 3. Validación

Valida resultados visualmente:
```python
result = processor.visualize_descriptors()
processor.save_image("debug.png", result)
```

### 4. Rendimiento

Para imágenes grandes:
- Redimensiona primero
- Usa OpenCV en lugar de implementaciones manuales
- Aumenta `min_area` para procesar menos objetos

---

## 📚 Referencias

### Algoritmos Implementados

1. **Otsu (1979)**: Threshold Selection Method
2. **Harris (1988)**: Corner Detection Algorithm
3. **Zhang-Suen (1984)**: Thinning Algorithm
4. **K-Means**: Lloyd's Algorithm (1957)
5. **Watershed**: Meyer (1991)
6. **Hu Moments (1962)**: Invariant Image Features

### Documentación OpenCV

- [OpenCV Thresholding](https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html)
- [Feature Detection](https://docs.opencv.org/4.x/dd/d1a/group__imgproc__feature.html)
- [Template Matching](https://docs.opencv.org/4.x/d4/dc6/tutorial_py_template_matching.html)

---

## 🤝 Contribución

Las implementaciones siguen:
- ✅ Principios SOLID
- ✅ Type hints
- ✅ Docstrings
- ✅ Manejo de errores
- ✅ Logging informativo

Para agregar nuevas funcionalidades:
1. Crea un nuevo módulo en `src/core/advanced/`
2. Agrega métodos en `ImageProcessor`
3. Actualiza el menú en `MenuBar`
4. Documenta en README

---

## 📄 Licencia

Compatible con la licencia del proyecto original.

---

## ✉️ Contacto

Para preguntas o mejoras, abre un issue en el repositorio.

---

**¡Disfruta procesando imágenes! 🎨📸**
