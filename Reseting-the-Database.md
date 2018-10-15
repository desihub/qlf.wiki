There are two ways to reset the database:

1) At the project root folder run:

```
docker-compose run app framework/qlf/manage.py shell -c "from dashboard.models import Exposure; Exposure.objects.all().delete();"
```

_This will delete all `Exposures` and corresponding `Process`, `Job` and `Fibermap` rows but won't reset their database primary key numbers._

Or

2) Drop the database tables and restart the backend running `./restartBackend.sh`

_Make sure `RUN_DB_MIGRATIONS=True` on `docker-compose.yml`._