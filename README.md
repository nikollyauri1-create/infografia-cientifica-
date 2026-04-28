# 🐟 Infografía Interactiva — Calidad del Agua en Truchas

> **Parámetros críticos de calidad del agua para el cultivo sostenible de trucha arcoíris (*Oncorhynchus mykiss*)**  
> Diseñado por: **Nikoll Romina Yauri Mendoza**  
> Fuente: *Trout farming focusing on water quality, feeding, growth, and management*

---

## 📋 Descripción

Infografía interactiva de tipo **Estadística / datos** que visualiza los 8 parámetros fisicoquímicos esenciales para la producción acuícola de trucha arcoíris. El diseño mantiene una interfaz limpia en su estado inicial y revela los datos, gráficos y valores críticos únicamente al interactuar con cada tarjeta.

---

## 🗂️ Estructura del proyecto

```
proyecto/
├── infografia_trucha.html   ← Archivo principal (HTML + CSS + JS en un solo archivo)
├── README.md                ← Este archivo
├── assets/
│   ├── lupavvvv.svg         ← Ícono lupa / investigación
│   ├── nuvesss.svg          ← Ícono nube / aire
│   ├── pezzzz.svg           ← Ícono pez (usado en el header)
│   ├── datos.svg            ← Ícono portapapeles / datos
│   ├── gotaaaaaa.svg        ← Ícono gota de agua
│   ├── tiempo.svg           ← Ícono reloj / tiempo
│   ├── ubiiiii.svg          ← Ícono ubicación / monitoreo
│   └── graficas.svg         ← Ícono gráfico de barras
└── data/
    └── parametros.json      ← (Opcional) Datos externos en formato JSON
```

> **Nota:** Los SVGs ya están embebidos directamente en el HTML. La carpeta `assets/` es opcional si deseas referenciarlos de forma externa. La carpeta `data/` es necesaria solo si activas la carga dinámica de datos (ver sección más abajo).

---

## 🚀 Cómo usar

### Opción 1 — Abrir directamente en el navegador

Simplemente haz doble clic en `infografia_trucha.html`. No requiere servidor ni instalación.

### Opción 2 — Servidor local (recomendado si usas `fetch` para datos externos)

Con Python:
```bash
# Python 3
python -m http.server 8080
```

Con Node.js:
```bash
npx serve .
```

Luego abre `http://localhost:8080/infografia_trucha.html` en tu navegador.

---

## 🎛️ Interactividad

| Acción | Resultado |
|--------|-----------|
| **Hover** sobre una tarjeta | Revela los datos estadísticos, barra de progreso y descripción |
| **Clic / Tap** (móvil) | Mantiene la tarjeta abierta (toggle) |
| **Enter / Espacio** (teclado) | Accesibilidad: abre/cierra la tarjeta |

---

## 📊 Parámetros visualizados

| # | Parámetro | Valor clave | Estado |
|---|-----------|-------------|--------|
| 01 | Oxígeno disuelto (DO) óptimo | 7 – 9 mg/L | ✅ Óptimo |
| 02 | Umbral de estrés por hipoxia | < 5 mg/L | ⚠️ Alerta |
| 03 | Umbral letal por déficit de O₂ | < 3 mg/L | 🔴 Letal |
| 04 | pH para estabilidad biológica | 6.5 – 8.5 | ✅ Óptimo |
| 05 | Amoníaco no ionizado (NH₃) | < 0.02 mg/L | ⚠️ Alerta |
| 06 | Nitritos (NO₂⁻) | < 0.5 mg/L | ⚠️ Alerta |
| 07 | Nitratos (NO₃⁻) | ≤ 50 mg/L | 🔵 Neutro |
| 08 | Reducción de nutrientes (innovación) | 65% | ✅ Meta |

---

## 🔌 Cargar datos externos (opcional)

Para alimentar las tarjetas desde un archivo `parametros.json`, descomenta el bloque `fetch` al final del archivo HTML:

```js
fetch('./data/parametros.json')
  .then(res => res.json())
  .then(data => {
    data.parametros.forEach((param, i) => {
      const cards = document.querySelectorAll('.card');
      if (cards[i]) {
        cards[i].querySelector('.card-title').textContent = param.titulo;
        // Agrega más campos según tu estructura JSON
      }
    });
  })
  .catch(err => console.warn('No se pudo cargar parametros.json:', err));
```

### Estructura sugerida de `parametros.json`

```json
{
  "parametros": [
    {
      "id": 1,
      "titulo": "Rango óptimo de oxígeno disuelto",
      "valor": "7 – 9 mg/L",
      "estado": "safe",
      "descripcion": "Mantener el DO entre 7 y 9 mg/L garantiza procesos fisiológicos eficientes."
    }
  ]
}
```

---

## 🎨 Paleta de colores

| Token | Hex | Uso |
|-------|-----|-----|
| `--c-primary` | `#005F73` | Color principal, íconos, títulos |
| `--c-secondary` | `#0A9396` | Gradientes, barras, gauge |
| `--c-accent` | `#94D2BD` | Strip informativo, acentos suaves |
| `--c-danger` | `#AE2012` | Tarjetas de nivel letal |
| `--c-warn` | `#CA6702` | Tarjetas de alerta / umbral |

---

## 🛠️ Tecnologías utilizadas

- **HTML5** semántico (sin frameworks)
- **CSS3 puro** — Grid, Flexbox, Custom Properties, animaciones con `transition`
- **JavaScript** Vanilla — toggle de tarjetas, hook para `fetch`
- **SVG** embebido e inline — íconos propios del proyecto
- **Google Fonts** — DM Serif Display + DM Sans

---

## ♿ Accesibilidad

- Todas las tarjetas tienen `tabindex="0"` y responden a `Enter` / `Espacio`
- Atributos `aria-label` en tarjetas con contenido descriptivo
- Contraste de colores optimizado para legibilidad de datos

---

## 📱 Responsividad

| Breakpoint | Columnas |
|-----------|---------|
| `< 480px` | 1 columna |
| `≥ 700px` | 2 columnas |
| `≥ 960px` | 3 columnas |

---

## 📄 Licencia

Proyecto académico de uso educativo.  
© 2025 Nikoll Romina Yauri Mendoza — Todos los derechos reservados.
