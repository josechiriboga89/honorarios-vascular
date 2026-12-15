# Honorarios · Cirugía Vascular

Calculadora de honorarios médicos para Angiología y Cirugía Vascular, basada en el
**Tarifario de Prestaciones para el Sistema Nacional de Salud** del Ministerio de Salud Pública
del Ecuador (versión 2014 con las actualizaciones incorporadas).

Aplicación de un solo archivo: `index.html`. No necesita servidor, build ni dependencias locales.

## Qué hace

- **53 procedimientos** agrupados por patología (aorta, carótida y TSA, endovascular periférico,
  cirugía abierta periférica, accesos de diálisis, accesos venosos, venoso profundo y superficial,
  visceral y renal, amputaciones, linfáticos, consulta y seguimiento).
- Cada procedimiento trae sus códigos en cinco secciones — procedimiento principal y alternativas,
  acceso/injerto/cierre, imagen y guía, gestos complementarios y eventualidades — con la UVR del
  tarifario, el motivo por el que entra cada código y qué debe constar en el protocolo operatorio.
- **Buscador** sobre los 6.973 códigos del tarifario, con los vasculares de descripción revisada.
- Motor de cálculo con las reglas del tarifario: procedimiento primario al 100%, secundarios al 50%
  o al 100% según la vía de abordaje (regla 2.6.4.b), códigos add-on exentos del modificador 51,
  modificadores de emergencia y alta complejidad, y los repartos de ayudantía y co-cirugía.
- **Combinación de procedimientos** en una misma hoja de cobro.
- Exporta **PDF**: planilla de honorarios (con UVR, punto y valores) y hoja de códigos para
  preautorización (sin punto quirúrgico ni UVR).

## Uso

Abrir `index.html` en cualquier navegador, o publicarlo con GitHub Pages:

1. En el repositorio: **Settings → Pages**
2. *Source*: `Deploy from a branch` · Branch: `main` · Folder: `/ (root)`
3. En un minuto queda disponible en `https://<usuario>.github.io/<repositorio>/`

La generación de PDF usa jsPDF desde CDN, así que requiere conexión a internet la primera vez.

## Reglas del tarifario aplicadas

| Regla | Aplicación |
|---|---|
| 2.6.3 / 2.6.4 | Procedimientos múltiples: 100% el de mayor UVR, 50% los secundarios de la misma vía; 100% si la vía de abordaje o el momento del día son distintos |
| Códigos complementarios | Los marcados "lístese separadamente" están exentos del modificador 51: se reconocen al 100% |
| 2.6.3.A | Bilaterales: modificador 50 en el segundo |
| 2.6.5 | Ayudantías: 20% primer ayudante, 10% segundo; no se reconocen residentes ni posgradistas |
| 2.6.2 | Dos cirujanos (modificador 62): 125% repartido en partes iguales |
| 2.6.6 | El honorario quirúrgico incluye los controles hasta el día 7 |
| 2.8 | Procedimiento no listado (37799): honorario a criterio médico con informe de sustento |
| Modificadores | Emergencia y alta complejidad (5% para cirugía vascular de aneurismas, intervencionismo por imagen y todo procedimiento ≥ 21 UVR) |

## Advertencias de uso

- Un código se factura cuando el gesto se realizó y está documentado en el protocolo operatorio.
- No se desagrega lo que otro código ya incluye: la supervisión radiológica dentro del TEVAR,
  la angioplastia dentro del stent del mismo vaso, la guía por imagen dentro de la ablación endovenosa,
  o la infiltración local dentro del procedimiento quirúrgico.
- Los porcentajes de ayudantía y de emergencia configurables por encima de la norma escrita
  corresponden a acuerdos con el centro o la aseguradora y conviene tenerlos por escrito.

## Licencia

Uso personal. El tarifario del MSP es un documento público; las descripciones de los códigos
provienen de ese documento.
