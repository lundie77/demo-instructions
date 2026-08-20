# PR Demo Change Sheet

Use only these two intentional changes in `dags/malware_classifier_training.py`.

## 1. Unpinned image

Before:

```python
image='registry.nightgrid.example/threat-ml/malware-classifier:2026.08.1',
```

After:

```python
image='registry.nightgrid.example/threat-ml/malware-classifier:latest',
```

## 2. Remove KPO resource requirements

Delete:

```python
container_resources=k8s.V1ResourceRequirements(
    requests={'cpu': '16', 'memory': '32Gi'},
    limits={'cpu': '16', 'memory': '32Gi'},
),
```

No `Variable.get()` change is used in this version of the demo.
