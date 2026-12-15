---
name: shannon-zipf-sda
description: Load when working on the situación de aprendizaje shannon_zipf (situaciones_de_aprendizaje/shannon_zipf) — LyX sources, fichas, aplicación/ and motivacion/. Covers the always-regenerate-the-PDF rule and which people to tag (Signed-off-by) in commits for this activity.
---

# SDA shannon_zipf — flujo de trabajo

## Regla del PDF (dura)

Siempre que si edite cualquier `.lyx` de esta actividad (el documento principal
`shannon_zipf.lyx` o cualquier `Ficha_*.lyx`), hay que regenerar también el PDF
con `lyx -e pdf2 shannon_zipf.lyx` y commitear el `.lyx` y el `shannon_zipf.pdf`
juntos en el mismo commit. Nunca dejar un `.lyx` modificado sin su PDF
actualizado.

## Personas en los commits (tags)

- Siempre, automático vía el hook `commit-msg` del repo (no duplicar a mano):
  `Co-Authored-By: Mistral Vibe <vibe@mistral.ai>` y
  `Signed-off-by: Sebastian Mitterle <smitterle@mathume.com>`.
- `Signed-off-by: Marcos Salgado <Marcos.Salgado1@alu.uclm.es>` cuando el cambio
  toque material compartido con él (p. ej. la carpeta `aplicación/`).
- `Signed-off-by: Lidiia Tsekhmeistruk <Lidiia.Tsekhmeistruk@alu.uclm.es>` cuando
  haya revisado o aportado al cambio (p. ej. las fichas).
- No poner `Acked-by` ni firmas de ninguna otra persona salvo que el usuario lo
  pida explícitamente en la conversación.

## Flujo habitual

1. Editar el `.lyx` (o archivos de `aplicación/` / `motivacion/`).
2. Si hubo cambios en `.lyx`: `lyx -e pdf2 shannon_zipf.lyx` y comprobar que no
   aparecen errores LaTeX nuevos respecto a los ya conocidos.
3. Proponer el mensaje de commit y esperar a que el usuario lo apruebe.
4. Commit en la rama `d_ii_sda`; push a `origin` solo cuando el usuario lo pida.
