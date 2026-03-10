# TelecomX - Análisis de Evasión de Clientes

Proyecto desarrollado como parte del Challenge 2 del programa Oracle Next Education (ONE) en colaboración con Alura LATAM.

---

## Descripción

Telecom X tiene una tasa alta de cancelaciones de clientes y necesita entender por qué. En este proyecto trabajé con los datos de la empresa para identificar qué factores están más relacionados con la evasión, usando Python y las principales librerías de análisis de datos.

El proceso incluyó cargar los datos desde una API en formato JSON, limpiarlos, analizarlos y generar visualizaciones que ayuden a entender el comportamiento de los clientes.

---

## Estructura del proyecto

```
telecomx-churn-analysis/
│
├── TelecomX_LATAM.ipynb       # Notebook con el análisis completo
├── TelecomX_Data.json         # Datos originales en JSON
├── TelecomX_diccionario.md    # Descripción de las columnas
└── README.md
```

---

## Tecnologías usadas

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Requests

---

## Cómo ejecutarlo

El notebook está pensado para correr en Google Colab. Solo hay que subirlo desde `Archivo → Subir notebook` y ejecutar las celdas en orden. No requiere instalar nada extra, todas las librerías ya vienen en Colab.

---

## Lo que hice (ETL)

**Extracción:** cargué los datos directamente desde la URL de la API con `requests` y los normalicé con `pd.json_normalize()` porque el JSON venía anidado en grupos (customer, phone, internet, account).

**Transformación:** encontré algunos problemas en los datos que tuve que corregir:
- `Charges.Total` estaba como string y lo convertí a numérico
- Había 11 valores nulos en esa columna que imputé con la mediana
- 224 registros tenían el campo `Churn` vacío y los eliminé
- Simplifiqué los nombres de las columnas quitando los prefijos anidados
- Creé dos columnas nuevas: `Churn_num` (versión numérica del churn) y `Num_Servicios` (cantidad de servicios adicionales por cliente)

El dataset quedó con 7,043 registros listos para analizar.

---

## Principales hallazgos

- Los clientes con contrato mes a mes tienen una tasa de churn mucho más alta que los de contratos anuales o bianuales
- La fibra óptica, siendo el servicio más caro, tiene la mayor tasa de evasión (~42%). Algo no está funcionando bien ahí
- Los clientes que cancelan llevan en promedio 18 meses, contra 37 de los que se quedan. Los primeros meses son los más críticos
- Los adultos mayores tienen una tasa de churn notablemente más alta que el resto
- A más servicios adicionales contratados, menos probabilidad de cancelar
- El cheque electrónico es el método de pago con más evasión asociada

---

## Recomendaciones

- Incentivar los contratos largos con descuentos o beneficios
- Mejorar el acompañamiento a clientes nuevos en los primeros 6 meses
- Revisar la propuesta de valor del servicio de fibra óptica
- Crear planes o soporte especial para el segmento de adultos mayores
- Promover la contratación de servicios adicionales en paquetes
- Incentivar el cambio a débito automático como método de pago


