# Predicción temprana de diagnósticos CIE-10 en MIMIC-IV-ED

Notebooks para preparar los datos y volver a ejecutar las comparaciones de representación textual, modelos planos, clasificación extrema, aprendizaje long-tail e integración jerárquica. Los archivos de MIMIC no se incluyen.

## Requisitos y acceso a MIMIC

MIMIC-IV-ED es un conjunto retrospectivo de visitas al servicio de urgencia de Beth Israel Deaconess Medical Center entre 2011 y 2019. La versión 2.2 contiene aproximadamente 425.000 visitas y seis tablas: `edstays`, `diagnosis`, `medrecon`, `pyxis`, `triage` y `vitalsign`. Para este flujo se usan `edstays`, `triage` y `diagnosis`. La tabla `patients` de MIMIC-IV se puede añadir para estimar la edad.

La descarga está restringida. Cada persona que ejecute los notebooks necesita su propia cuenta y autorización de PhysioNet, completar el curso CITI requerido, subir el informe de capacitación y aceptar el acuerdo de uso de datos (DUA) del proyecto. Revisa las instrucciones vigentes en PhysioNet:

- [MIMIC-IV-ED v2.2: descripción, archivos y acceso](https://physionet.org/content/mimic-iv-ed/2.2/)
- [MIMIC-IV v2.2: tabla `patients`](https://physionet.org/content/mimiciv/2.2/)
- [Instrucciones de capacitación CITI](https://physionet.org/about/citi-course/)
- [Preguntas frecuentes sobre credenciales y acceso](https://physionet.org/about/faqs/)

Para citar MIMIC-IV-ED, usa la referencia de PhysioNet: Johnson et al., *MIMIC-IV-ED (version 2.2)*, 2023, [doi:10.13026/5ntk-km72](https://doi.org/10.13026/5ntk-km72).

## Preparar los archivos

Descarga y descomprime los archivos autorizados en tu computador. El notebook `00_preprocesamiento.ipynb` abre un selector de archivos de Colab: selecciona `edstays.csv.gz`, `triage.csv.gz` y `diagnosis.csv.gz`. También puedes seleccionar `patients.csv.gz`, que se encuentra en el módulo `hosp` de MIMIC-IV y aporta `anchor_age` y `anchor_year`.

No es necesario descargar ni subir `medrecon`, `pyxis` o `vitalsign`: el análisis usa los signos vitales de triage. El diagnóstico de referencia es el primer diagnóstico ICD-10 (ICD-10-CM), de acuerdo con `seq_num`, reducido a la categoría de tres caracteres. Se conservan las 571 categorías fijadas en `data/reference/target_classes_571.csv`.

Al terminar, el primer notebook descarga `mimic_preprocessed.zip`. Cada notebook posterior abre un selector local y recibe ese archivo y, cuando corresponda, el ZIP generado por la etapa anterior. No se montan carpetas de Google Drive ni se necesitan rutas personales.

## Orden de ejecución

Ejecuta los notebooks en este orden:

1. `00_preprocesamiento.ipynb`: integra las tablas, limpia variables T=0 y crea particiones agrupadas por paciente.
2. `01_texto_tfidf_medcpt.ipynb`: genera TF-IDF y embeddings MedCPT del motivo de consulta.
3. `02_gridsearch_modelos_planos.ipynb`: compara configuraciones de MLP, Random Forest y Logistic Regression en `early_stop`.
4. `03_comparacion_modelos_planos.ipynb`: entrena los tres modelos con cada representación y compara sus probabilidades en `evaluation`.
5. `04_xmc_bonsai.ipynb`: entrena Bonsai-i y calcula cobertura de candidatos. El notebook descarga el código fuente desde el [repositorio original de Bonsai](https://github.com/xmc-aalto/bonsai) y registra el commit utilizado.
6. `05_long_tail_lt3.ipynb`: incorpora similitud semántica MedCPT entre el motivo de consulta y las descripciones de las 571 etiquetas; selecciona el peso semántico en `early_stop`.
7. `06_integracion_jerarquia_lt3_bonsai.ipynb`: entrena un gate y expertos Head–Body–Tail, compara las rutas Hard/Soft y agrega LT3 y las máscaras de candidatos Bonsai. La evaluación final se calcula una vez sobre `evaluation`.

Los archivos procesados y las predicciones se guardan como ZIP locales. Para pasar de una etapa a otra, carga el ZIP anterior cuando el selector lo solicite. Las salidas contienen identificadores de visita/paciente y predicciones por registro; mantenlas en un entorno autorizado y no las subas a GitHub.

## Diseño reproducible

- La división usa `StratifiedGroupKFold` con `subject_id`, cinco folds y semilla `20260921`. Dentro de cada fold, `GroupShuffleSplit` separa `fit` y `early_stop` con semilla `20260921 + fold`.
- En el notebook de preprocesamiento se guarda una tabla de particiones por `stay_id`; no se publican índices por paciente.
- El vocabulario TF-IDF, la imputación, el escalamiento, PCA y los modelos se ajustan usando solo `fit`.
- `early_stop` se usa para elegir hiperparámetros, `lambda` y beam. `evaluation` se usa para informar resultados después de fijar esas opciones.
- La métrica primaria es Macro-F1 sobre el universo fijo de 571 etiquetas. También se calculan Accuracy, F1 ponderado, Top-3, Top-5, log-loss, ECE y Tail Macro-F1.
- Las bandas se calculan dentro de cada fold: Head >100, Body 20–100 y Tail <20 ocurrencias en `fit`.
- El paquete no incluye la partición histórica exacta por visita. Por ello, los notebooks recrean el protocolo con una partición determinista, pero no prometen recuperar exactamente cada cifra publicada si el archivo fuente, el preprocesamiento o la partición originales difieren.

En Colab, la configuración inicial evalúa el fold 0 para reducir el tiempo de ejecución. En `04_xmc_bonsai.ipynb`, cambia `FOLDS_TO_RUN = [0]` por `FOLDS_TO_RUN = list(range(5))` para entrenar Bonsai en todos los folds. La representación MedCPT requiere descargar los pesos del modelo desde Hugging Face; Bonsai-i requiere compilar su implementación C++ en el runtime. El notebook 06 entrena tres expertos por clasificador y puede requerir varias horas según el hardware.

## Resultados agregados de referencia

Los CSV de `results/` contienen resultados agregados de ejecuciones previas, sin datos por paciente. `reference_hierarchical_variants_fold0.csv` corresponde a una comparación de un solo fold con 29.879 visitas y 571 categorías. `reference_head_body_tail_5fold.csv` resume cinco folds por banda de frecuencia. Se conservan como referencia para contrastar el orden de magnitud; no son salidas de una ejecución de estos notebooks. La partición recreada desde los archivos MIMIC puede cambiar las métricas, por lo que los CSV históricos no se presentan como una reproducción exacta del nuevo flujo.

## Contenido del repositorio

```text
data/reference/   Universo de 571 etiquetas y su jerarquía CIE-10
notebooks/        Siete etapas de ejecución
results/          Resultados agregados de referencia
requirements.txt  Versiones base de Python
```

## Uso responsable de los datos

El acuerdo de PhysioNet requiere acceso individual. No compartas los datos, archivos intermedios, particiones, predicciones ni modelos derivados. El repositorio incluye únicamente código, descripciones de etiquetas y métricas agregadas. Verifica las condiciones actuales del DUA antes de ejecutar o redistribuir cualquier derivado.
