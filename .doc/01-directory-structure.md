# Иерархия директорий и назначение элементов

## Полное дерево

```text
pointcloud_dataset/
  README.md
  dataset.yaml
  schemas/
    metadata.schema.json
    annotation.schema.json
    pipeline.schema.json
    dataset_manifest.schema.json
  raw/
    scans/
      {raw_id}/
        {raw_id}.e57
        {raw_id}.laz
        metadata.json
        checksum.sha256
        acquisition_notes.md
  processed/
    {pipeline_version}/
      pipeline_manifest.json
      {raw_id}/
        cloud_normalized.laz
        cloud_filtered.laz
        transform.json
        processing_report.json
        tiles/
          {tile_id}.laz
          {tile_id}.json
  annotations/
    {annotation_version}/
      annotation_manifest.json
      label_schema_snapshot.yaml
      {raw_id}/
        classification.json
        segmentation.parquet
        objects.json
        annotation_report.json
        quality_report.json
  ml_datasets/
    classification/
      {dataset_version}/
        dataset_manifest.json
        train.txt
        val.txt
        test.txt
        samples/
    segmentation/
      {dataset_version}/
        dataset_manifest.json
        train.txt
        val.txt
        test.txt
        samples/
    detection/
      {dataset_version}/
        dataset_manifest.json
        train.txt
        val.txt
        test.txt
        samples/
  configs/
    preprocessing.yaml
    label_schema.yaml
    split_policy.yaml
    feature_config.yaml
  experiments/
    {experiment_id}/
      config.yaml
      dataset_manifest.json
      metrics.json
      logs/
      artifacts/
  models/
    {model_id}/
      model.pt
      model_card.md
      training_config.yaml
      metrics.json
  inference/
    {run_id}/
      inference_config.yaml
      predictions/
      metrics.json
      report.md
```

## Корневые файлы

### `README.md`

Человеко-читаемое описание датасета:

- назначение;
- список задач ML;
- описание классов верхнего уровня;
- правила доступа;
- контакты ответственных;
- краткая инструкция по использованию.

### `dataset.yaml`

Машиночитаемый паспорт датасета. В нем фиксируются:

- название датасета;
- версия;
- владелец;
- поддерживаемые задачи;
- путь к схеме классов;
- активные версии сырья, разметки и ML-выборок;
- ограничения лицензии и доступа.

## `schemas/`

Каталог JSON Schema или аналогичных схем валидации.

Рекомендуемые файлы:

- `metadata.schema.json` - структура метаданных съемки;
- `annotation.schema.json` - структура аннотаций;
- `pipeline.schema.json` - структура конфигураций обработки;
- `dataset_manifest.schema.json` - структура манифеста ML-датасета.

Схемы нужны для автоматической проверки данных перед обучением и публикацией.

## `raw/`

Содержит исходные данные без изменений. Этот слой нельзя перезаписывать после регистрации съемки. Если исходный файл оказался неверным, создается новая съемка или новая версия загрузки с отдельным идентификатором.

Типовое содержимое:

- оригинальный файл облака точек;
- метаданные съемки;
- контрольная сумма;
- заметки оператора;
- дополнительные файлы прибора, если они нужны для восстановления данных.

## `processed/`

Содержит результаты предобработки. Директория группируется по версии пайплайна, потому что один и тот же сырой скан можно обработать разными способами.

Примеры результатов:

- удаление шума;
- нормализация координат;
- преобразование системы координат;
- вычисление нормалей;
- тайлинг;
- формирование отчетов обработки.

## `annotations/`

Содержит разметку. Разметка версионируется отдельно, потому что она может исправляться независимо от сырья и пайплайна обработки.

Типы разметки:

- класс сцены;
- класс точки;
- идентификатор объекта;
- 3D bounding box;
- полигональная или воксельная маска;
- статус проверки аннотации.

## `ml_datasets/`

Содержит готовые наборы для обучения. Каждый ML-датасет должен указывать, из каких версий данных, аннотаций и пайплайна он собран.

Разделение по задачам:

- `classification/`;
- `segmentation/`;
- `detection/`.

Внутри каждой задачи данные группируются по версии датасета.

## `configs/`

Содержит конфигурации, используемые для обработки и сборки датасетов.

Основные файлы:

- `preprocessing.yaml` - параметры очистки и нормализации;
- `label_schema.yaml` - классы и правила разметки;
- `split_policy.yaml` - правила разбиения на train/validation/test;
- `feature_config.yaml` - признаки, которые извлекаются из облака точек.

## `experiments/`

Содержит результаты обучения моделей. Каждый эксперимент должен быть связан с конкретным ML-датасетом, конфигурацией модели и версией кода.

## `models/`

Содержит обученные модели, которые прошли отбор или используются для инференса. В отличие от `experiments/`, здесь хранятся не все пробные запуски, а только значимые модели.

## `inference/`

Содержит результаты применения модели к новым данным:

- конфигурацию инференса;
- предсказания;
- метрики, если известна разметка;
- отчет по запуску.
