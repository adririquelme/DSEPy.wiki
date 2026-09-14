# 📏 Normal Set Spacing (Espaciado Normal de Familia)

El cálculo del **espaciado normal de familia** (*normal set spacing*) mediante nubes de puntos 3D se basa en determinar la distancia ortogonal entre planos adyacentes pertenecientes a un mismo conjunto o familia de discontinuidades, aprovechando la geometría tridimensional de los parches de roca expuestos (*clusters*).

---

## 1. Fundamento Teórico y Geométrico

En los métodos tradicionales, el espaciado se mide sobre una línea o testigo (*scanline*). En una nube de puntos 3D, las discontinuidades se presentan como agrupaciones discontinuas de puntos (*clusters*) dispersas en el espacio.

Para calcular el espaciado normal de forma analítica y objetiva, el método establece las siguientes premisas geométricas:

1. **Clasificación previa**: Cada punto de la nube debe estar asignado previamente a una familia de discontinuidades (`DS_id`) y a un clúster plano específico (`cluster_id`) mediante herramientas de segmentación.
2. **Paralelización de planos (Vector Normal Único)**: Para evitar distorsiones causadas por variaciones locales de orientación o rugosidad, todos los planos ajustados a los clústeres de una misma familia se fuerzan a compartir el mismo vector normal unitario $(A, B, C)$, correspondiente a la orientación media de esa familia.
3. **Ecuación del plano y posición**: La ecuación general de cada plano ajustado a un clúster se expresa como:
   $$A \cdot x + B \cdot y + C \cdot z + D = 0$$
   Donde $(A, B, C)$ define la orientación de la familia y el término independiente $D$ representa la posición espacial del plano a lo largo del vector normal.
4. **Distancia ortogonal entre planos**: Dado que todos los planos de la familia son paralelos por definición, la distancia perpendicular (espaciado normal) entre dos planos con parámetros de posición $D_1$ y $D_2$ es:
   $$\text{Espaciado Normal} = |D_1 - D_2|$$

---

## 2. Algoritmo de Cálculo en el Espacio 3D

Para determinar qué clúster está vinculado con cuál en un macizo rocoso (donde los planos no son infinitos ni continuos), el algoritmo realiza la conexión analizando la proximidad tridimensional entre los puntos de cada parche:

1. **Ordenación de clústeres**: Todos los clústeres pertenecientes a una familia se ordenan de forma ascendente en función de su parámetro $D$ (creando una lista ordenada $D_{\text{sorted}}$).
2. **Definición del conjunto de búsqueda**: Para un clúster activo $Q$, se conforma un conjunto de puntos de búsqueda $R$ que incluye todos los puntos de la familia excepto los del propio clúster $Q$ (y los procesados previamente).
3. **Identificación del vecino más cercano en 3D**:
   * Se calcula la distancia euclídea tridimensional desde cada punto de $Q$ a cada punto de $R$.
   * Se identifica el punto $p \in R$ que presente la menor distancia física con respecto a $Q$.
   * El clúster al que pertenece dicho punto $p$ ($P_{id}$) se define como el **clúster vecino conectado**.
4. **Cálculo del espaciado**: Se calcula el espaciado normal ortogonal entre el clúster $Q$ y su vecino $P_{id}$ mediante $|D_1 - D_2|$.
5. **Iteración**: El clúster $Q$ se remueve del conjunto $R$ para evitar enlaces duplicados o retrospectivos en las siguientes fases del bucle.
6. **Estadística global**: Tras procesar todos los clústeres de la familia, se genera una distribución de valores de espaciado y se determina el valor medio, la moda, el rango y la función de densidad mediante estimación por kernel (KDE).

---

## 3. Ajuste y Alineación de Clusters

El ruido instrumental del escáner 3D o la rugosidad de la superficie pueden hacer que dos parches expuestos que pertenecen al mismo plano físico continuo tengan valores de $D$ levemente distintos ($D_a$ y $D_b$), interpretándose erróneamente como dos fracturas paralelas distintas.

Para evitar esto, el método aplica una prueba de solapamiento basada en la dispersión de los puntos respecto al plano:

1. Se calcula la desviación estándar ($\sigma_a$ y $\sigma_b$) de las distancias de los puntos de cada clúster respecto a su plano ajustado.
2. Se evalúa la condición de pertenencia al mismo plano:
   $$k \cdot (\sigma_a + \sigma_b) \ge |D_a - D_b|$$
   *(donde $k$ es un parámetro de tolerancia, habitualmente $k = 1$)*.
3. Si la condición se cumple, ambos clústeres se consideran parte de la misma discontinuidad física, redefiniendo $D_b = D_a$, por lo que no se genera un falso espaciado entre ellos.