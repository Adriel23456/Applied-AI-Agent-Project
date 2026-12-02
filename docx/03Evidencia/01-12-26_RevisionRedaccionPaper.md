# Revisión integral de la redacción del paper (01-12-26)

Revisión hecha sobre la versión del commit `2d48e46` (simplificación de Daniel). Solo se tocó el paper (`docx/02Papers/00MainPaper`): no se modificó ningún valor numérico, referencia ni resultado. El PDF compila sin errores, sin referencias ni citas rotas, y sigue en 28 páginas. Las 6 cajas desbordadas (*overfull*) que aparecen en las figuras TikZ y tablas de las secciones 4 y 5 ya existían en la versión anterior.

## 1. Principales cambios

**Redacción (todas las secciones)**
- Se simplificaron frases grandilocuentes o abstractas ("de esta subsección depende la validez de todo lo demás", "la separación más limpia disponible", "la transferencia del argumento no requiere justificación adicional", "cuesta algo, pero bastante menos de lo que podría temerse", etc.).
- Se dividieron oraciones largas y se corrigieron frases sin verbo o mal puntuadas (contribución 1, Xenopoulos, justificación del *track*, Magic: The Gathering, brechas fuera de alcance).
- Se unificó la voz impersonal ("se usa", "se cita") en los pocos lugares que usaban primera persona ("usamos", "citamos", "medimos", "presentamos").
- Se quitaron los guiones largos de la nota de la tabla comparativa.
- Erratas: "los mismo", "comparación,por", "distriución", punto doble tras una cita.

**Coherencia interna (afirmaciones que el propio paper contradecía)**
- Abstract: "cientos de estados" → "más de un centenar" (el promedio es 137); el salto de 0.68 a 0.94 se aclara como escenario A.
- Trabajos relacionados: "todos encuentran degradación apreciable" contradecía la tabla (Chitayat et al. mantienen 0.85 a 0.86). Ahora dice "la mayoría" y nombra la excepción.
- Bialecki et al.: el texto decía que las cuatro limitaciones tenían contraparte y solo listaba tres; se añadió la cuarta (completitud), que ya estaba descrita en la sección de representatividad.
- Brill et al.: "observado en la práctica" → "muestran mediante simulación".
- H2: el criterio de la introducción ahora describe el modelo restringido que realmente se usó (turno, quién empieza y Pokémon activos, en la etapa temprana). En la discusión, "no sostenida en general" → "refutada en A y sostenida en B y C", igual que la Tabla IX.
- Discusión: "B4 supera a B0 por casi 0.33" solo vale para A → "entre 0.29 y 0.33".
- Conclusiones: "desde la etapa media domina el estado" no se midió (H2 solo compara inicio y final) → se citan los valores de la etapa final (0.937 frente a 0.769). "Deja de servir" → "pierde buena parte de su valor" (el modelo restringido aún da 0.589 en B).
- Diccionario: se aclara que las 64 características son las 62 públicas más los 2 identificadores de carta. La celda "Agrupación (nunca características)" contradecía que el turno sí entra al modelo.
- Desbalance: el texto decía que se comparan alternativas y se reporta su efecto, pero el desbalance no se corrigió. Ahora se presenta como plan condicional.
- Calibración: se añadió a "Cambios respecto del diseño" que, además de la isotónica prevista, se probó Platt.
- Ética: "cada mitigación se puede comprobar en el código" no aplica a las mitigaciones de uso (apuestas, competencias). Ahora se distinguen las técnicas de las de uso.
- Agente: la referencia a la Sección IV-H para el plan de reemplazar el modelo por B0 apuntaba a un texto que no lo menciona. Se mantuvo la idea sin la referencia.

**Interpretación de métricas**
- Tabla XI (H3): la fila "Contraste" no estaba explicada. Ahora el texto la define (ΔMCB − ΔDSC: positivo apoya H3, negativo indica que el ordenamiento empeora más).
- Tabla VIII (H1): se separan visualmente las filas de todas las partidas de las filas del subconjunto que llega a las tres etapas. Antes, "Final − inicio = 0.317" no coincidía con 0.937 − 0.684.
- SHAP: "explican el 72.8 % de la predicción" → "concentran el 72.8 % de la importancia SHAP total".
- "Las diferencias no se deben al azar de la muestra" → "no se explican por la variación entre partidas de prueba" (el intervalo no incluye la variación por semilla).
- Se marcaron como hipótesis algunas interpretaciones causales: por qué la ablación de diferenciales no cae, por qué las condiciones especiales no mueven la probabilidad, de dónde viene la mejora de H1, la explicación de H3 y la ventaja de B4 sobre B2 (no linealidad o interacciones).
- "Separar las tareas es lo que hace confiable al conjunto" chocaba con la sección de fragilidad → "es lo que hace trazables todas las cifras".

## 2. Contenido eliminado y justificación

| Eliminado | Motivo |
|---|---|
| Lista "Los objetivos se descomponen en tres dimensiones" (Introducción) | Repetía casi palabra por palabra los objetivos específicos 1 a 3. Se sustituyó por una frase que nombra las tres dimensiones al presentar esos objetivos. |
| "Las magnitudes que aún no han sido medidas se nombran como pendientes" (Sec. V) | Restos de la Etapa 1: ya no hay magnitudes pendientes en el texto. |
| "De esta subsección depende la validez de todo lo demás" (Sec. V-G) | Frase de relleno. |
| Frase repetida sobre reportar calidad probabilística junto al ordenamiento (Sec. IV-G) | Ya se dice en Métricas. |
| Promesa de "contrastar si la recomendación de Ojeda et al. aplica aquí" (Recalibración) | Los resultados no hacen ese contraste. Se mantiene la cita y que la calibración se reporta en A y B. |
| "El problema del certamen Hearthstone merece énfasis" sin decir por qué | Se reemplazó por una frase que explica la relevancia. |

**No se eliminó ninguna figura ni tabla.** Cada una sostiene una afirmación del texto. La más cercana a ser redundante es la Fig. 3 (comparabilidad del baseline), que repite en forma visual la lista de diferencias que la sigue. Se conservó porque resume rápido, pero es la primera candidata si hace falta espacio.

## 3. Afirmaciones que requieren validación del equipo

1. **Número de partidas por punto de la curva.** La Sec. II y el objetivo 1 dicen que cada curva por etapa o turno se acompaña del número de partidas que la sustenta, y la metodología dice que "todas las métricas se reportan por etapa". En los resultados solo el AUC aparece por etapa, y la Fig. 8 no muestra el *n* por turno. Hay que añadir ese dato o suavizar las dos frases.
2. **Inflación por fuga (Sec. V-G, última subsección).** Solo se dice que la partición por fila no dio un AUC mayor en B. No hay cifras para A y C, que es justo lo que se quiere demostrar. Conviene añadir los AUC por fila frente a agrupado.
3. **"Entre 3.5 y 4.9 veces más" (H3).** Con los valores redondeados de la Tabla XI salen 3.75 (log loss) y unos 6 (Brier). Hay que confirmarlo con los valores sin redondear.
4. **"22.9 % en log loss contra 8.9 % en AUC" (H3).** El paper no dice respecto de qué se calculan esos porcentajes. El 8.9 % parece calcularse sobre AUC − 0.5, pero no está explicado. Hay que aclarar la base o quitar los porcentajes.
5. **Mazos por día.** La Sec. V y la Tabla VI hablan de un día con solo 48 mazos, mientras que el escenario B dice que el mínimo diario fue de 274 mazos. Probablemente se usan definiciones distintas de mazo, o el 17 de junio está excluido. Conviene aclararlo en una frase.
6. **SHAP 0.113.** Se redactó como "fracción de la importancia total" porque el chequeo de fuga lo compara con un límite de 0.5. Hay que confirmar que es una fracción y no el |SHAP| medio.
7. **Validación humana.** Se dice que hubo 15 cambios, pero solo se describen 14 (10 esperados, 3 condiciones y 1 de energía). Falta el 15.º.
8. **"Sin cambiar el AUC" con la isotónica.** La regresión isotónica genera empates y puede cambiar ligeramente el AUC. Hay que confirmarlo con el valor medido.
9. **"Cuando predice 0.87, gana alrededor del 80 %"**. Hay que confirmar que sale del diagrama de fiabilidad de B en prueba.
10. **AUC final 0.937 frente a un AUC por turno de alrededor de 0.92.** Un profesor puede preguntar cómo la etapa final supera a cada turno. La explicación probable es que al juntar turnos se suma la variación entre turnos. Conviene tener la respuesta preparada.
11. **"Una de cada 300 partidas termina por premios."** Es un dato llamativo para alguien que conoce el juego, y la característica más importante en SHAP es la diferencia de premios. Hay que confirmar la cifra y explicar cómo terminan la mayoría de las partidas (¿por mazo vacío?).
12. **Diseño anidado.** La metodología dice que se prefiere validación anidada cuando el cómputo lo permite. Si no se usó (los resultados describen Optuna con 3 pliegues y luego la validación fija), conviene declararlo en "Cambios respecto del diseño".
13. **"Contador de acciones" frente a "paso".** El primero figura como característica (Progreso) y el segundo como variable de agrupación excluida del modelo. Si son la misma variable, hay una contradicción.
14. **Criterio de selección.** Optuna minimizó la log loss, mientras que la selección de B3 y el control con LightGBM usan AUC. No es una contradicción, pero conviene poder explicarlo en la defensa.
