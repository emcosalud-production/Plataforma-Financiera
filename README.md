# Plataforma financiera EMCOSALUD

Herramienta web de la Dirección Financiera de EMCOSALUD (NIIF para Pymes, vigilado Supersalud).

Módulos:
1. **Estados financieros**: situación financiera, resultados, cambios en el patrimonio, flujo de efectivo, indicadores y notas, comparativos, a partir del balance de prueba por subcategoría de SIIMED. Descargas en Excel, Word y PDF.
2. **Impuestos** (en construcción): retención en la fuente, ReteICA, IVA, ICA y renta.
3. **Supersalud FT** (en construcción): FT001, FT003, FT004, FT006, FT008, FT010, FT018, FT025 y GT010.
4. **Exógena** (en construcción): DIAN, distrital y municipal.
5. **Cartera**: cruce por factura del seguimiento con la cartera y el auxiliar de SIIMED y con HORUS, con la causa y el proceso para corregir cada diferencia, ajustes, observaciones y descarga en Excel. Los datos no van en este repositorio: se cargan en la página y se guardan cifrados en el historial del equipo.

## Privacidad
La página no contiene datos contables. Cada usuario carga sus archivos de Excel y estos se procesan solo en su navegador; no se envían a ningún servidor. Los parámetros del mes (porción no corriente, IPC, firmas, textos de notas) se comparten con el botón **Exportar parámetros a Excel** de Ajustes.

## Publicación
El sitio se publica con GitHub Pages desde la rama `main` (archivo `index.html`).

## Cómo se actualiza
`src/template.html` es la fuente (el marcador `/*DATA*/` se reemplaza por `{"b26":[],"b25":[]}` para generar `index.html`). Cada mejora se publica en `index.html` de la rama `main` y GitHub Pages la sirve en https://emcosalud-production.github.io/Plataforma-Financiera/.
