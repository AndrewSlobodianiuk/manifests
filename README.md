# manifests

Бажаний стан кластера. Argo CD стежить за гілкою `main` і приводить кластер у відповідність,
тому зміни робимо тут комітом, а не через `kubectl`.

- Корінь репозиторію це Helm-чарт застосунку; шаблони в `templates/` (Deployment, Service, ConfigMap, HPA, міграції, PostgreSQL).
- `image.repository` та `image.tag` у `values.yaml` оновлює CI з `web-app`.
- Паролів тут немає: Secret `django-secret` створюється в кластері (див. `infra`).

Перевірка перед комітом:

```bash
helm lint .
```
