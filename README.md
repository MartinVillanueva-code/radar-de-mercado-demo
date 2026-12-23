<p align="center">
  <img src="logo.png" alt="Radar de Mercado" width="150" />
</p>

<h1 align="center">Radar de Mercado</h1>

<p align="center"><em>Aplicación de investigación y selección de productos para vender en Mercado Libre México, con precios y decisiones sustentados con evidencia.</em></p>

## ¿Qué es?

**Radar de Mercado** es una aplicación web de uso propio (Next.js + PostgreSQL) que ayuda a un vendedor de Mercado Libre México a decidir **qué producto vender, a qué precio y con qué proveedor**. Se integra con Mercado Libre **únicamente mediante su API oficial** (OAuth 2.0 con permisos de solo lectura) o mediante importación de CSV; no usa scraping ni servicios de terceros.

> Las capturas muestran el **modo DEMO** con datos sintéticos claramente etiquetados como tales. Los datos reales se capturan desde la API oficial de Mercado Libre o desde CSV, y quedan separados de los datos DEMO.

## Funcionalidades principales

- **Nichos y tracks**: seguimiento de búsquedas o categorías con snapshots periódicos, filtros de publicación y métricas de demanda: velocidad de ventas, banda de precios P25/P50/P75 con IQR y tamaño mínimo, GMV estimado y competencia (vendedores activos, top 5, catálogo, antigüedad).
- **Gráficas**: distribución de precios, evolución de la banda por día, demanda por nicho y composición de la competencia.
- **Motor de precios e impuestos**: cálculo por tramos de comisión, cargo fijo, envío por peso/precio/reputación, Full, publicidad y devoluciones; IVA 16% o fronterizo 8%, ISR de plataforma, RESICO o manual, retenciones; piso, precio objetivo, techo de mercado y precio recomendado.
- **Calculadora**: reproduce y guarda análisis de rentabilidad para el canal Mercado Libre y el canal directo.
- **Candidatos**: ficha por candidato con veredicto manual (`IR` / `OBSERVAR` / `NO IR`) con bitácora inmutable, versionado de recomendaciones, cascada de rentabilidad, curva de margen y matriz de sensibilidad.
- **Comparador**: hasta 4 candidatos con pesos ajustables y explicación de la recomendación.
- **Proveedores y cotizaciones**: RFC/factura, scorecard, MOQ, tiempo de entrega, vigencia, costo puesto en casa y exportación CSV.
- **Exportables**: ficha del candidato en Markdown y HTML imprimible, análisis de precios y CSV con fuentes y fechas.
- **Datos**: conexión OAuth oficial con tokens cifrados y refresh rotatorio, importación/exportación CSV, capturas manuales y programadas, y modo DEMO separado del entorno real.

## Capturas

| Inicio | Panel del nicho |
|---|---|
| ![Inicio](screens/01-inicio.png) | ![Panel del nicho](screens/02-panel-nicho.png) |

| Ficha de candidato | Calculadora |
|---|---|
| ![Ficha de candidato](screens/03-ficha-candidato.png) | ![Calculadora](screens/04-calculadora.png) |

| Comparador de candidatos |
|---|
| ![Comparador](screens/05-comparador.png) |

## Uso previsto de la API de Mercado Libre

- Autorización mediante **OAuth 2.0** (authorization code) con la cuenta titular del vendedor.
- Permisos solicitados: **solo lectura** (`read`) y **acceso offline** (`offline_access`) para renovar el token. No se solicita escritura.
- Consultas de solo lectura: `GET /sites/MLM/search` y `GET /items` (multiget) para obtener precios, cantidades vendidas y datos públicos de publicaciones del sitio MLM (México).
- El uso es propio y privado: investigación de mercado y cálculo de precios. La aplicación **no publica, modifica ni elimina** publicaciones, ventas, envíos ni datos de la cuenta.

## Notas

- Aplicación local de un solo usuario, sin autenticación multiusuario, pensada para ejecutarse en el equipo del vendedor.
- Todas las tarifas, comisiones e impuestos que usa el cálculo son parámetros versionados con fuente, fecha de observación y vigencia; cuando falta una tarifa se muestra una advertencia en lugar de inventarla.
