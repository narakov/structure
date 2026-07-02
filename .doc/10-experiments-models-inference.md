# Эксперименты, модели и инференс

## Назначение

Каталоги `experiments/`, `models/` и `inference/` связывают датасет с ML-жизненным циклом:

- обучение моделей;
- сравнение метрик;
- сохранение финальных моделей;
- применение моделей к новым облакам точек;
- анализ предсказаний.

## Эксперименты

Структура:

```text
experiments/
  exp_20260701_segmentation_pointnet2_0001/
    config.yaml
    dataset_manifest.json
    metrics.json
    logs/
    artifacts/
```

### `config.yaml`

Содержит параметры обучения:

```yaml
experiment_id: exp_20260701_segmentation_pointnet2_0001
task: segmentation
model:
  architecture: pointnet2
  num_classes: 5
training:
  epochs: 100
  batch_size: 8
  learning_rate: 0.001
  random_seed: 42
data:
  dataset_id: segmentation_v1.0.0
  dataset_manifest: ml_datasets/segmentation/v1.0.0/dataset_manifest.json
code:
  git_commit: unknown
```

### `metrics.json`

Пример:

```json
{
  "experiment_id": "exp_20260701_segmentation_pointnet2_0001",
  "task": "segmentation",
  "metrics": {
    "val_miou": 0.71,
    "val_accuracy": 0.89,
    "test_miou": 0.68
  },
  "per_class": {
    "ground": { "iou": 0.91 },
    "building": { "iou": 0.78 },
    "vegetation": { "iou": 0.66 },
    "pole": { "iou": 0.42 },
    "vehicle": { "iou": 0.63 }
  }
}
```

## Модели

Структура:

```text
models/
  model_20260701_segmentation_pointnet2_v1/
    model.pt
    model_card.md
    training_config.yaml
    metrics.json
```

В `models/` попадают только модели, которые имеют практическую ценность: лучшие версии, базовые модели, production-кандидаты.

## Карточка модели

Файл:

```text
model_card.md
```

Должен содержать:

- назначение модели;
- архитектуру;
- обучающий датасет;
- версии данных и разметки;
- метрики;
- ограничения;
- известные ошибки;
- допустимые сценарии применения;
- недопустимые сценарии применения.

## Инференс

Структура:

```text
inference/
  infer_20260701_model_v1_new_site_0001/
    inference_config.yaml
    predictions/
    metrics.json
    report.md
```

### `inference_config.yaml`

Пример:

```yaml
run_id: infer_20260701_model_v1_new_site_0001
model_id: model_20260701_segmentation_pointnet2_v1
input:
  raw_id: raw_07_ld01_20260701_car_msk01_001
  source: processed/v1.0.0/raw_07_ld01_20260701_car_msk01_001/tiles
output:
  prediction_format: parquet
  save_probabilities: true
runtime:
  batch_size: 8
  device: cuda
```

## Предсказания

Для сегментации:

```text
predictions/
  {tile_id}_predictions.parquet
```

Колонки:

```text
point_id
predicted_class_id
confidence
instance_id
```

Для детекции:

```json
{
  "objects": [
    {
      "class_id": 3,
      "confidence": 0.92,
      "bbox_3d": {
        "center": [12.4, 8.1, 2.2],
        "size": [0.4, 0.4, 4.1],
        "rotation_xyz": [0.0, 0.0, 0.12]
      }
    }
  ]
}
```

## Связь с данными

Каждый эксперимент, модель и inference-run должны ссылаться на:

- `dataset_version`;
- `pipeline_version`;
- `annotation_version`;
- `label_schema_version`;
- `model_id`;
- `raw_id` или список входных файлов.

Без этих связей невозможно понять, на каких данных получены метрики или предсказания.
