# 🏭 MYPE Manufactureras del Norte del Perú 2019–2024

Análisis de la evolución económica de las Micro y Pequeñas Empresas (MYPE) del sector manufactura en la zona norte del Perú.

**Dataset:** MTPE / PRODUCE / SUNAT — [datosabiertos.gob.pe](https://www.datosabiertos.gob.pe)  
**Registros:** 137,811 | **Período:** 2019–2024 | **Departamentos:** La Libertad, Piura, Lambayeque, Cajamarca, Tumbes

---

## 🔍 Preguntas que responde este análisis

1. ¿Cómo impactó el COVID-19 en las ventas de las MYPE manufactureras del norte?
2. ¿Qué tan pequeño es el grupo que exporta y cuánto valor FOB concentra?
3. ¿Qué departamento creció más entre 2019 y 2024?
4. ¿Cuáles son los subsectores con mayor volumen de empresas y ventas?

---

## 📊 Visualizaciones

| Archivo | Tipo | Descripción |
|---|---|---|
| `01_mapa_crecimiento.png` | Mapa coroplético | Crecimiento de ventas por departamento |
| `02_evolucion_ventas.png` | Líneas | Ventas medianas 2019–2024 con banda COVID |
| `02_evolucion_ventas_interactivo.html` | Plotly interactivo | Hover por año y departamento |
| `03_treemap_subsectores.png` | Treemap | Subsectores por volumen y venta mediana |
| `04_bubble_2019_vs_2024.png` | Bubble + flechas | Trayectoria por departamento |
| `04_bubble_animado.html` | Plotly animado | Evolución año a año con play button |

---

## 🗂️ Estructura

```
mype-manufactura-norte-peru/
├── data/
│   └── mype_manufactura_norte_2019_2024.csv   ← colocar aquí
├── notebooks/
│   └── 01_eda_mype_norte.ipynb
├── assets/outputs/
│   ├── *.png   ← gráficos estáticos (LinkedIn)
│   └── *.html  ← versiones interactivas
├── requirements.txt
└── README.md
```

---

## ⬇️ Dataset

Renombra el CSV descargado a `mype_manufactura_norte_2019_2024.csv` y colócalo en `data/`.

El archivo original tiene separador `|` y encoding `latin-1`.

---

## 🚀 Uso

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_eda_mype_norte.ipynb
```

---

## ☁️ Referencia Azure

https://learn.microsoft.com/azure/container-apps/?wt.mc_id=studentamb_510071

**Autor:** Alexis Casanova  
[LinkedIn](https://www.linkedin.com/in/alexiscasanovaquiroz) · [GitHub](https://github.com/Alexis-Casanova)  
**Licencia:** MIT | Datos: Open Data Commons — datosabiertos.gob.pe
