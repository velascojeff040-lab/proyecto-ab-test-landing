# 🧪 Experimento A/B en una página de inicio

Análisis de un experimento A/B para decidir qué versión de una landing page (**A** o **B**) conviene implementar, usando pruebas estadísticas en Python.

## 🎯 Conclusión

**Se recomienda la página B.** Convierte más usuarios y quienes convierten gastan más.

| Métrica | Página A | Página B | Diferencia |
|---|---|---|---|
| Usuarios | 19,982 | 20,018 | — |
| Usuarios convertidos | 2,512 | 3,194 | — |
| Tasa de conversión | 12.57% | 15.96% | +3.4 puntos (≈27% relativo) |
| Gasto promedio por usuario convertido | 61.09 | 68.75 | +12.5% |

Las diferencias en conversión y gasto entre A y B son estadísticamente significativas (p < 0.001).

## ❓ Preguntas de negocio

1. ¿Qué página genera mayor gasto promedio?
2. ¿Qué página tiene mayor tasa de conversión?
3. ¿La fuente de tráfico se relaciona con la conversión?
4. ¿El tipo de usuario se relaciona con la conversión?

## 📂 Datos

40,000 usuarios únicos, del 1 al 28 de enero de 2026, sin valores nulos ni filas duplicadas.

| Columna | Descripción |
|---|---|
| `user_id` | Identificador del usuario |
| `date` | Fecha de exposición |
| `landing` | Versión mostrada (A o B) |
| `region` | Región geográfica |
| `dispositivo` | Mobile o Desktop |
| `traffic_source` | Canal de llegada |
| `user_type` | Nuevo o Recurrente |
| `converted` | 1 si convirtió, 0 si no |
| `gasto` | Monto gastado (0 si no convirtió) |

## 🔬 Metodología

| Análisis | Prueba | Valor p | Resultado |
|---|---|---|---|
| Gasto de usuarios convertidos, A vs B | t de Student | < 0.001 | Significativo |
| Tasa de conversión, A vs B | Z de proporciones | < 0.001 | Significativo |
| Fuente de tráfico y conversión | Chi-cuadrado | 0.034 | Significativo |
| Tipo de usuario y conversión | Chi-cuadrado | 0.474 | No significativo |

Nivel de significancia: 0.05.

## 📊 Segmentos

**Fuente de tráfico:** Email 14.99%, Ads 14.74%, Referral 13.88%, Organic 13.79%. Organic aporta el mayor volumen, pero las diferencias de conversión entre canales son pequeñas.

![Conversión por fuente de tráfico](images/conversion_fuente_trafico.png)

**Tipo de usuario:** Nuevo 14.36%, Recurrente 14.09%. No hay evidencia de asociación.

![Conversión por tipo de usuario](images/conversion_tipo_usuario.png)

## 💡 Recomendaciones

- Implementar la página B.
- Mantener Organic por su volumen y evaluar más inversión en Email y Ads, considerando antes su costo.
- No priorizar estrategias distintas para usuarios nuevos y recurrentes con la evidencia actual.

## 🗂️ Estructura

```
proyecto-ab-test-landing/
├── data/
│   └── landing_experiment.csv
├── images/
│   ├── conversion_fuente_trafico.png
│   └── conversion_tipo_usuario.png
├── notebooks/
│   └── ab_test_landing_page.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## ▶️ Cómo ejecutarlo

```bash
git clone https://github.com/velascojeff040-lab/proyecto-ab-test-landing.git
cd proyecto-ab-test-landing
pip install -r requirements.txt
jupyter notebook notebooks/ab_test_landing_page.ipynb
```

## 🛠️ Herramientas

Python, pandas, SciPy, statsmodels, seaborn, Matplotlib y Jupyter.

## 👤 Autor

**Jefferson Velasco** — [LinkedIn](https://www.linkedin.com/in/jefferson00velasco/) · [GitHub](https://github.com/velascojeff040-lab)
