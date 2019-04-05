Follow the below steps:
- Activate the Python environment
- Run Django shell: `./manage.py shell`
- Then follow bellow on the shell:

`from indicator.models import Indicator`

`Indicator.objects.all().delete()`
