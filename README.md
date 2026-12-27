# Anatomía de un LLM

Diagrama general interactivo, en español, de la arquitectura de un modelo de lenguaje grande (LLM) tipo *decoder-only*. Se lee de abajo hacia arriba, siguiendo la secuencia visual de la Figura 1 de *Attention Is All You Need* (Vaswani et al., 2017), y cada caja se abre con clic para ver su explicación.

**▶ Pruébalo en línea:** <https://jcteacher-lab.github.io/anatomia-llm/>

---

## Qué contiene

- **31 elementos clicables** que recorren el camino completo: texto de entrada, tokenización, embeddings, codificación posicional, el bloque Transformer (atención, normalización, red *feed-forward* y conexiones residuales), la salida y el muestreo del siguiente token.
- **Entrenamiento e inferencia** diferenciados con leyenda de colores, para no mezclar lo que ocurre al entrenar con lo que ocurre al generar.
- **«Formas y costo»** en cada etapa: qué forma tiene el tensor y qué cuesta computarlo.
- **«En los papers»**: la referencia original de cada pieza, con enlace a arXiv.
- **Segundo gráfico detallado** por etapa, además del diagrama general.
- Navegación con botón **Inicio / Diagrama general** y botones **← Anterior** / **Siguiente →** rotulados con el elemento destino.
- Alerta breve de lectura que aparece **solo la primera vez por sesión** del navegador.

## Cómo se usa

Abre el enlace de arriba, o descarga `index.html` y ábrelo con doble clic: es un solo archivo HTML con CSS y JavaScript integrados, sin dependencias externas, y funciona sin internet (salvo los enlaces a los papers).

## Referencias

- Vaswani, A. et al. (2017). *Attention Is All You Need*. <https://arxiv.org/abs/1706.03762>
- Ba, J. L. et al. (2016). *Layer Normalization*. <https://arxiv.org/abs/1607.06450>
- He, K. et al. (2015). *Deep Residual Learning for Image Recognition*. <https://arxiv.org/abs/1512.03385>
- Sennrich, R. et al. (2015). *Neural Machine Translation of Rare Words with Subword Units*. <https://arxiv.org/abs/1508.07909>
- Kingma, D. P. & Ba, J. (2014). *Adam: A Method for Stochastic Optimization*. <https://arxiv.org/abs/1412.6980>

## Licencia

Este proyecto se distribuye bajo la **GNU General Public License v3.0 (GPL-3.0)**. El texto completo está en el archivo [`LICENSE`](LICENSE) y en <https://www.gnu.org/licenses/gpl-3.0.html>.

## Créditos

Desarrollado con la asistencia de **Muse, agente de IA**, bajo la dirección y el criterio del autor.

## Proyectos relacionados

Más proyectos del autor en GitHub: <https://github.com/jcteacher-lab>

- [**Simulador de Función de Transferencia**](https://github.com/jcteacher-lab/transferfunction) — sistemas de control con retroalimentación, bloques arrastrables, Bode y Nyquist. [Pruébalo en línea](https://jcteacher-lab.github.io/transferfunction/).
- [**Simulador del Sistema Solar**](https://github.com/jcteacher-lab/sistemasolar) — cuerpos con elementos orbitales reales y cinturón de asteroides. [Pruébalo en línea](https://jcteacher-lab.github.io/sistemasolar/).
- [**Simulador Interactivo del Perceptrón Mark I**](https://github.com/jcteacher-lab/MarkI) — potenciómetros en 1958, gradiente hoy. [Pruébalo en línea](https://jcteacher-lab.github.io/MarkI/).
- [**EduVideo**](https://github.com/jcteacher-lab/eduvideo) — herramienta didáctica de evaluación de videos educativos. [Pruébalo en línea](https://jcteacher-lab.github.io/eduvideo/).
