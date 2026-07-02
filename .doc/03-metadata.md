# Метаданные съемок и датасета

## Назначение метаданных

Метаданные отвечают на вопросы:

- откуда взялись данные;
- кто и когда их получил;
- каким прибором они были получены;
- в какой системе координат представлены точки;
- какие ограничения и особенности есть у данных;
- как связать сырой файл с обработанными версиями, аннотациями и ML-выборками.

Без метаданных облако точек быстро становится трудно использовать: невозможно надежно сравнивать сцены, контролировать утечки между выборками и воспроизводить обработку.

## Метаданные датасета

Файл:

```text
pointcloud_dataset/dataset.yaml
```

Пример:

```yaml
dataset:
  id: urban_pointcloud_dataset
  name: Urban Point Cloud Dataset
  version: v1.0.0
  owner: "Research Team"
  language: ru
  tasks:
    - classification
    - semantic_segmentation
    - instance_segmentation
    - detection
  coordinate_system_default:
    epsg: 32637
    units: meters
  label_schema: configs/label_schema.yaml
  active_annotation_version: v1.0.0
  active_pipeline_version: v1.0.0
```

## Метаданные съемки

Файл:

```text
raw/scans/{raw_id}/metadata.json
```

Пример:

```json
{
  "raw_id": "raw_07_ld01_20260701_car_msk01_001",
  "specialist_id": "07",
  "device_id": "ld01",
  "survey_date": "20260701",
  "scan_type_code": "car",
  "place_code": "msk01",
  "scan_local_id": "001",
  "date": "2026-07-01",
  "operator": {
    "name": "Иванов И.И.",
    "organization": "ООО Геоскан",
    "role": "field_operator"
  },
  "sensor": {
    "sensor_id": "ld01",
    "manufacturer": "Example LiDAR",
    "model": "LDR-120",
    "serial_number": "LDR-00042",
    "accuracy_mm": 10,
    "range_m": 120,
    "calibration_date": "2026-06-15"
  },
  "scan_type": "mobile_car",
  "location": {
    "place_code": "msk01",
    "name": "Moscow test site",
    "country": "RU",
    "city": "Moscow",
    "epsg": 32637
  },
  "coordinate_system": {
    "epsg": 32637,
    "units": "meters",
    "vertical_datum": "local"
  },
  "environment": {
    "weather": "clear",
    "temperature_c": 22,
    "precipitation": "none",
    "lighting": "day"
  },
  "source": {
    "format": "e57",
    "files": [
      {
        "path": "raw_07_ld01_20260701_car_msk01_001.e57",
        "size_bytes": 123456789,
        "sha256": "..."
      }
    ]
  },
  "data_quality_notes": [
    "Небольшие шумы около стеклянных поверхностей",
    "Часть сцены перекрыта припаркованным транспортом"
  ]
}
```

## Обязательные поля

Минимально обязательные поля:

- `raw_id`;
- `specialist_id`;
- `device_id`;
- `survey_date`;
- `scan_type_code`;
- `place_code`;
- `scan_local_id`;
- `date`;
- `operator`;
- `sensor`;
- `scan_type`;
- `location`;
- `coordinate_system`;
- `source.format`;
- `source.files`;
- контрольная сумма исходного файла.

## Необязательные, но полезные поля

- погодные условия;
- освещенность;
- параметры траектории;
- скорость движения платформы;
- параметры синтетической генерации;
- сведения о калибровке;
- ограничения использования;
- комментарии оператора.

## Метаданные синтетических данных

Для `scan_type_code = syn` нужно дополнительно сохранять:

- генератор или движок;
- версию генератора;
- seed;
- параметры сцены;
- источник 3D-моделей;
- уровень шума;
- метод имитации сенсора.

Пример:

```json
{
  "synthetic_generation": {
    "generator": "custom_scene_generator",
    "generator_version": "v0.4.2",
    "seed": 12345,
    "noise_model": "lidar_gaussian_v1",
    "source_assets": ["building_pack_v2", "road_pack_v1"]
  }
}
```

## Связи с другими слоями

`raw_id` должен повторяться в:

- `processed/{pipeline_version}/{raw_id}/`;
- `annotations/{annotation_version}/{raw_id}/`;
- `ml_datasets/{task}/{dataset_version}/dataset_manifest.json`;
- отчетах экспериментов и инференса.

Это позволяет восстановить цепочку происхождения данных для любой точки, тайла, объекта или предсказания.
