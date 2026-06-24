# Caso: Posicionamiento de marcas de Pisco Chileno mediante PCA

## 1. Contexto de negocio

Una empresa productora de pisco quiere entender cómo los consumidores perciben las principales marcas del mercado chileno.

El problema de marketing:

> "¿Las marcas están compitiendo por los mismos atributos o existen espacios de diferenciación?"

Para responder se aplica:

* **Análisis de Componentes Principales (PCA)** → reduce muchos atributos a pocos factores.
* **Mapa perceptual** → visualiza la posición relativa de las marcas.

---

# 2. Variables evaluadas

Los consumidores evaluaron atributos como:

| Dimensión    | Variables                           |
| ------------ | ----------------------------------- |
| Producto     | sabor, calidad, variedad            |
| Marca        | prestigio, imagen, nombre           |
| Valor        | precio, promociones, disponibilidad |
| Personalidad | juvenil, moderno, fiestas           |
| Uso social   | regalo, amistad, especial, status   |

---

# 3. Preparación para PCA

La matriz original:

[
X =
\begin{bmatrix}
atributos\ consumidores
\end{bmatrix}
]

Se estandarizan las variables:

[
Z=\frac{x-\mu}{\sigma}
]

porque los atributos están en escalas comparables pero con distinta variabilidad.

---

# 4. Resultado PCA

Los dos primeros componentes explican aproximadamente:

* **Componente 1:** 32%
* **Componente 2:** 11%

Total mapa:

≈ **43% de la variabilidad perceptual**

Esto permite representar el mercado en 2 dimensiones.

---

# 5. Interpretación de ejes (ejemplo para clase)

## Eje X (PC1)

Puede interpretarse como:

**"Marca tradicional vs marca diferenciada/moderna"**

Hacia la derecha:

* imagen fuerte
* calidad
* reconocimiento

Hacia la izquierda:

* menor diferenciación
* atributos más básicos

---

## Eje Y (PC2)

Puede interpretarse como:

**"Consumo premium/social vs consumo cotidiano"**

Arriba:

* regalo
* status
* ocasiones especiales

Abajo:

* consumo casual
* juventud
* fiestas

---

# 6. Mapa perceptual (interpretación)

Con los datos calculados, la posición relativa queda:

| Marca           | Posición interpretada                     |
| --------------- | ----------------------------------------- |
| Capel           | marca fuerte y reconocida                 |
| Ruta Norte      | asociada a atributos positivos de imagen  |
| Alto del Carmen | más diferenciada pero menos social        |
| Mistral         | más asociada a perfil premium/tradicional |
| Campanario      | posición intermedia                       |
| La Serena       | más alejada del liderazgo                 |
| Limarí          | nicho más específico                      |
| Cochiguaz       | posición cercana al centro                |

---

# 7. Lectura estratégica de marketing

Ejemplo de conclusión:

> "El mercado del pisco chileno no está definido solamente por calidad del producto, sino por la personalidad construida alrededor de la marca. Algunas marcas compiten por prestigio y tradición, mientras otras tienen oportunidad de posicionarse en juventud, innovación o consumo social."

---

# 8. Preguntas para discusión en clase

### Pregunta 1

Si fueras gerente de marketing de Mistral:

¿Debes competir contra Capel en calidad o buscar otro territorio?

---

### Pregunta 2

¿Qué espacio vacío aparece en el mapa?

Ejemplo:

"Existe una oportunidad para una marca asociada a modernidad + experiencia premium joven".

---

### Pregunta 3

¿La marca debe cambiar su producto o su comunicación?

PCA ayuda a responder desde la percepción del consumidor.

---

También puedo ayudarte a dejarlo como **ejercicio completo tipo MBA (con enunciado, datos, preguntas y solución)** o generar el **gráfico del mapa perceptual estilo SPSS/Marketing** con estos datos.
