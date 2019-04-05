- Activate Python environment
- Run Django shell: `./manage.py shell`
- On the shell type this:

`from metadata.model import FileSource, File`

`FileSource.objects.all().delete()`

`File.objects.all().delete()`

`from mapping.models import Mapping`

`Mapping.objects.all().delete()`