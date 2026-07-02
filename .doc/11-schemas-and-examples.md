# Шаблоны схем и примеры конфигураций

Этот документ содержит практические шаблоны, которые можно положить в будущий каталог датасета.

## `schemas/metadata.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "PointCloudScanMetadata",
  "type": "object",
  "required": [
    "raw_id",
    "specialist_id",
    "device_id",
    "survey_date",
    "scan_type_code",
    "place_code",
    "scan_local_id",
    "date",
    "operator",
    "sensor",
    "scan_type",
    "location",
    "coordinate_system",
    "source"
  ],
  "properties": {
    "raw_id": {
      "type": "string",
      "pattern": "^raw_[a-z0-9]{2}_[a-z0-9]{4}_[0-9]{8}_[a-z0-9]{3}_[a-z0-9]{5}_[a-z0-9]{3}$"
    },
    "specialist_id": { "type": "string", "pattern": "^[a-z0-9]{2}$" },
    "device_id": { "type": "string", "pattern": "^[a-z0-9]{4}$" },
    "survey_date": { "type": "string", "pattern": "^[0-9]{8}$" },
    "scan_type_code": { "type": "string", "pattern": "^[a-z0-9]{3}$" },
    "place_code": { "type": "string", "pattern": "^[a-z0-9]{5}$" },
    "scan_local_id": { "type": "string", "pattern": "^[a-z0-9]{3}$" },
    "date": { "type": "string", "format": "date" },
    "operator": { "type": "object" },
    "sensor": { "type": "object" },
    "scan_type": {
      "type": "string",
      "enum": [
        "terrestrial_static",
        "mobile_backpack",
        "mobile_handheld",
        "mobile_car",
        "airborne_manned",
        "airborne_uav",
        "synthetic"
      ]
    },
    "location": { "type": "object" },
    "coordinate_system": { "type": "object" },
    "source": { "type": "object" }
  }
}
```

## `configs/label_schema.yaml`

```yaml
label_schema_version: v1.0.0
ignore_label: 255
classes:
  - id: 0
    code: ground
    name_ru: Земля
    description: Поверхность земли, дороги, тротуары, площадки.
  - id: 1
    code: building
    name_ru: Здание
    description: Стены, фасады и конструктивные части зданий.
  - id: 2
    code: vegetation
    name_ru: Растительность
    description: Деревья, кусты, трава и другая растительность.
  - id: 3
    code: pole
    name_ru: Столб
    description: Вертикальные опоры, мачты, столбы освещения.
  - id: 4
    code: vehicle
    name_ru: Транспорт
    description: Автомобили, спецтехника и другие транспортные средства.
```

## `configs/feature_config.yaml`

```yaml
feature_config_version: v1.0.0
point_features:
  xyz:
    enabled: true
    normalized: true
  rgb:
    enabled: true
    normalization: zero_to_one
  intensity:
    enabled: true
    normalization: robust
  normals:
    enabled: true
    radius_m: 0.2
  height_above_ground:
    enabled: true
tile_features:
  density:
    enabled: true
  bbox:
    enabled: true
```

## `configs/split_policy.yaml`

```yaml
split_policy_version: v1.0.0
strategy: by_scan
ratio:
  train: 0.70
  val: 0.15
  test: 0.15
random_seed: 42
constraints:
  prevent_same_scan_across_splits: true
  prevent_same_location_across_splits: false
  balance_classes: true
  min_points_per_class_in_train: 10000
```

## `dataset_manifest.json`

```json
{
  "dataset_id": "segmentation_v1.0.0",
  "task": "segmentation",
  "dataset_version": "v1.0.0",
  "created_at": "2026-07-01T20:00:00+03:00",
  "source": {
    "raw_data_version": "v1.0.0",
    "pipeline_version": "v1.0.0",
    "annotation_version": "v1.0.0",
    "label_schema_version": "v1.0.0"
  },
  "splits": {
    "train": {
      "file": "train.txt",
      "count": 2700
    },
    "val": {
      "file": "val.txt",
      "count": 570
    },
    "test": {
      "file": "test.txt",
      "count": 570
    }
  },
  "quality": {
    "status": "passed",
    "report": "quality_report.json"
  }
}
```

## Чек-лист создания новой версии ML-датасета

1. Проверить наличие всех исходных файлов в `raw/`.
2. Проверить метаданные по схеме.
3. Запустить предобработку с фиксированной версией конфига.
4. Сохранить `processing_report.json`.
5. Проверить или создать аннотации.
6. Сохранить снимок схемы классов.
7. Сформировать split-ы по утвержденной политике.
8. Проверить отсутствие утечек между split-ами.
9. Сформировать `dataset_manifest.json`.
10. Запустить контроль качества.
11. Зафиксировать версию датасета и changelog.
