# Honorarios · Cirugía Vascular

Calculadora de honorarios médicos para Angiología y Cirugía Vascular, basada en el
**Tarifario de Prestaciones para el Sistema Nacional de Salud** del Ministerio de Salud Pública
del Ecuador.

Abrir: **https://josechiriboga89.github.io/honorarios-vascular/**

Funciona sin conexión y se puede instalar como app en el teléfono o en la computadora
(en el teléfono: *Compartir → Añadir a pantalla de inicio*).

## Qué edición del tarifario usa

La base es la **actualización 2018** (Acuerdo Ministerial 0286-2018). El Acuerdo 00027-2020
(Registro Oficial, Edición Especial 708, 26-jun-2020) derogó la edición 2020 (Acuerdo 00088-2019) y
dispuso que, hasta que se expida un tarifario nuevo, sigue vigente la **edición 2014**
(Acuerdo 00004928). Casi todos los códigos valen igual en ambas; los que solo existen en una de ellas
llevan la etiqueta *solo 2018* o *solo 2014*, con su equivalente en la otra edición cuando lo hay.

## Qué hace

- **53 procedimientos** agrupados por patología, cada uno con sus códigos posibles, la UVR del
  tarifario, el motivo por el que entra cada código y lo que debe constar en el protocolo.
- **Buscador** sobre todos los códigos del tarifario.
- Motor de cálculo con las reglas del tarifario: primario al 100%, secundarios al 50% o al 100% según
  la vía de abordaje, add-on exentos del modificador 51, emergencia y alta complejidad.
- **Equipo quirúrgico** con su porcentaje: cirujano + ayudante (30% o 20%), co-cirujano (150%) o mod. 62.
- **Revisión de auditoría** antes de enviar: códigos que pueden glosarse, códigos de una sola edición,
  cobros al 100% por vía distinta y porcentajes por encima de la norma escrita.
- **Reglas por aseguradora** (por ejemplo, Salud S.A.: un solo 37791 por intervención).
- **Diagnóstico CIE-10** (OMS) por procedimiento, impreso en ambos PDF.
- **Equipos propios** (láser, eco doppler) y neto estimado tras la retención del 10%.
- **PDF** de la planilla de honorarios y de la hoja de preautorización, con firma, sello y logo opcionales.
- **Registro de casos** con estado (pendiente, facturado, cobrado, glosado) y tipo (Grupo / Privado),
  exportable a Excel con una hoja de resumen por médico, y copia de seguridad para pasar a otro equipo.

## Privacidad

Todo se calcula en el navegador: ningún dato de pacientes sale del dispositivo ni se guarda en este
repositorio. El registro de casos, la firma, el sello y el logo se guardan **solo en el navegador** de
quien los carga. No conviene usarlos en computadoras compartidas. Si se borran los datos del navegador,
el registro se pierde: exporta una copia de seguridad de vez en cuando.

La página pide a los buscadores que no la indexen, pero el enlace es público.

## Advertencias de uso

- Un código se factura cuando el gesto se realizó y está documentado en el protocolo operatorio.
- No se desagrega lo que otro código ya incluye (la supervisión radiológica dentro del TEVAR, la
  angioplastia dentro del stent del mismo vaso, la guía por imagen dentro de la ablación endovenosa,
  la infiltración local dentro del procedimiento).
- Los porcentajes por encima de la norma escrita (ayudante 30%, emergencia 15%, co-cirujano 50%)
  corresponden a acuerdos con el centro o la aseguradora y conviene tenerlos por escrito.

## Licencia

Uso personal. El tarifario del MSP es un documento público; las descripciones de los códigos provienen
de ese documento.
