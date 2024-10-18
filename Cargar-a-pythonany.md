```python
import os
import sys

# Añadir la ruta a tu proyecto (directorio que contiene manage.py)
path = '/home/guillermopetcho/Se7enInt/blog'
if path not in sys.path:
    sys.path.append(path)

# Establecer las configuraciones del proyecto Django
os.environ['DJANGO_SETTINGS_MODULE'] = 'Se7enInt.blog.blog.settings.base'

# Activar el entorno virtual
activate_this = '/home/guillermopetcho/Se7enInt/entorno/bin/activate_this.py'
with open(activate_this) as f:
    exec(f.read(), {'__file__': activate_this})

# Importar y activar la aplicación
from django.core.wsgi import get_wsgi_application
from django.contrib.staticfiles.handlers import StaticFilesHandler

application = StaticFilesHandler(get_wsgi_application())

```