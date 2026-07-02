# Аннотации и схемы классов

## Назначение слоя `annotations/`

Аннотации описывают смысловую информацию поверх облаков точек:

- класс сцены;
- класс точки;
- принадлежность точки объекту;
- границы объектов;
- статус проверки разметки.

Аннотации отделены от `raw/` и `processed/`, потому что разметку часто исправляют, расширяют и проверяют независимо от геометрии.

## Структура

```text
annotations/
  v1.0.0/
    annotation_manifest.json
    label_schema_snapshot.yaml
    raw_07_ld01_20260701_car_msk01_001/
      classification.json
      segmentation.parquet
      objects.json
      annotation_report.json
      quality_report.json
```

## Схема классов

Файл:

```text
configs/label_schema.yaml
```

Пример:

```yaml
label_schema_version: v1.0.0
ignore_label: 255
classes:
  - id: 0
    code: ground
    name_ru: Земля
    task_usage: [segmentation]
  - id: 1
    code: building
    name_ru: Здание
    task_usage: [segmentation, detection]
  - id: 2
    code: vegetation
    name_ru: Растительность
    task_usage: [segmentation]
  - id: 3
    code: pole
    name_ru: Столб
    task_usage: [segmentation, detection]
  - id: 4
    code: vehicle
    name_ru: Транспорт
    task_usage: [segmentation, detection, classification]
```

Важно: при публикации версии аннотаций нужно сохранять снимок схемы классов в `label_schema_snapshot.yaml`. Это защищает старую разметку от случайного изменения текущей схемы.

## Классификация

Файл:

```text
classification.json
```

Используется, если метка относится ко всей сцене, тайлу или объекту.

Пример:

```json
{
  "raw_id": "raw_07_ld01_20260701_car_msk01_001",
  "annotation_version": "v1.0.0",
  "scene_labels": [
    {
      "label": "urban_road",
      "confidence": 1.0
    }
  ],
  "tile_labels": [
    {
      "tile_id": "raw_07_ld01_20260701_car_msk01_001_tile_x0003_y0012_z0000",
      "label": "road_with_poles"
    }
  ]
}
```

## Семантическая сегментация

Рекомендуемый формат:

```text
segmentation.parquet
```

Рекомендуемые колонки:

```text
point_id: int64
tile_id: string
class_id: int16
is_ignored: bool
annotator_id: string
updated_at: string
```

Если сегментация хранится по тайлам, можно использовать:

```text
segmentation/
  {tile_id}.parquet
```

## Инстанс-сегментация

Для инстанс-сегментации добавляется `instance_id`.

Рекомендуемые колонки:

```text
point_id: int64
tile_id: string
class_id: int16
instance_id: string
```

Если точка не принадлежит объекту, `instance_id` может быть `null`.

## Объекты и 3D bounding boxes

Файл:

```text
objects.json
```

Пример:

```json
{
  "raw_id": "raw_07_ld01_20260701_car_msk01_001",
  "objects": [
    {
      "object_id": "obj_000001",
      "class_id": 3,
      "class_code": "pole",
      "bbox_3d": {
        "center": [12.4, 8.1, 2.2],
        "size": [0.4, 0.4, 4.1],
        "rotation_xyz": [0.0, 0.0, 0.12]
      },
      "source": "manual",
      "status": "verified"
    }
  ]
}
```

## Статусы аннотаций

Рекомендуемые статусы:

- `draft` - черновая разметка;
- `review_required` - нужна проверка;
- `verified` - проверено;
- `rejected` - отклонено;
- `deprecated` - устаревшая версия.

## Отчет разметки

Файл:

```text
annotation_report.json
```

Содержит:

- количество размеченных точек;
- количество объектов;
- распределение классов;
- список аннотаторов;
- дату начала и окончания разметки;
- инструменты разметки;
- замечания.

## Контроль качества аннотаций

Файл:

```text
quality_report.json
```

Проверяет:

- неизвестные `class_id`;
- точки без меток;
- объекты без точек;
- bounding boxes с нулевыми размерами;
- слишком маленькие или слишком большие объекты;
- конфликт семантической и инстанс-разметки;
- согласованность классов с `label_schema_snapshot.yaml`.
