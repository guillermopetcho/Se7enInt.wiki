```python
from django.contrib import admin
from django.urls import path
from django.contrib.auth import views as auth_views
from apps.myblog.views import *
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('admin/', admin.site.urls),  # Ruta para el panel de administración
    path('inicio/', listar_posts, name='inicio'),  # Ruta para la vista de inicio
    path('', listar_posts, name='listar_posts'),  # Ruta principal para listar posts
    
    path('acerca_de/', acerca_de, name='acerca_de'),  # Ruta para la vista "Acerca de"
    path('contacto/', contactos, name='contacto'),  # Ruta para la vista de contacto
    
    path('categoria/<int:categoria_id>/', listar_posts_por_categoria, name='listar_posts_por_categoria'),  # Filtrar posts por categoría
    path('post/<int:post_id>/comentario/', agregar_comentario, name='agregar_comentario'),  # Agregar un comentario a un post
    path('post/<int:post_id>/', post_detalle, name='post_detalle'),  # Detalle de un post específico
    path('post/<int:id>/editar/', editar_post, name='editar_post'),  # Editar un post
    path('posts/', listar_posts, name='listar_posts'),  # Listar todos los posts
    
    path('login/', auth_views.LoginView.as_view(template_name='registration/login.html'), name='login'),  # Ruta para iniciar sesión
    path('signup/', signup, name='signup'),  # Ruta para registro
    path('logout/', LogoutView.as_view(), name='cerrar_sesion'),  # Ruta para cerrar sesión

    path('perfil_usuario/<int:user_id>/', perfil_usuario, name='perfil_usuario'),  # Ver perfil de un usuario
    path('enviar_mensaje/', enviar_mensaje, name='enviar_mensaje'),  # Enviar un mensaje de contacto
    
    path('crear_post/', crear_post, name='cargar_publicacion'),  # Crear un nuevo post
    path('comentario/<int:comentario_id>/eliminar/', eliminar_comentario, name='eliminar_comentario'),  # Eliminar un comentario
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)  # Configurar URLs para archivos estáticos en modo debug
```

### Explicación de cada ruta:

1. **`path('admin/', admin.site.urls)`**:
   - Acceso al panel de administración de Django.

2. **`path('inicio/', listar_posts, name='inicio')`**:
   - Ruta para la página principal que lista los posts.

3. **`path('', listar_posts, name='listar_posts')`**:
   - Ruta raíz que también lista todos los posts.

4. **`path('acerca_de/', acerca_de, name='acerca_de')`**:
   - Ruta para la página "Acerca de" que proporciona información sobre el sitio.

5. **`path('contacto/', contactos, name='contacto')`**:
   - Ruta para la página de contacto donde los usuarios pueden enviar mensajes.

6. **`path('categoria/<int:categoria_id>/', listar_posts_por_categoria, name='listar_posts_por_categoria')`**:
   - Filtra y muestra los posts según la categoría especificada en la URL.

7. **`path('post/<int:post_id>/comentario/', agregar_comentario, name='agregar_comentario')`**:
   - Permite a los usuarios agregar un comentario a un post específico.

8. **`path('post/<int:post_id>/', post_detalle, name='post_detalle')`**:
   - Muestra los detalles de un post específico.

9. **`path('post/<int:id>/editar/', editar_post, name='editar_post')`**:
   - Permite a un usuario editar un post específico.

10. **`path('posts/', listar_posts, name='listar_posts')`**:
    - Lista todos los posts en una vista.

11. **`path('login/', auth_views.LoginView.as_view(template_name='registration/login.html'), name='login')`**:
    - Ruta para la página de inicio de sesión.

12. **`path('signup/', signup, name='signup')`**:
    - Ruta para el registro de nuevos usuarios.

13. **`path('logout/', LogoutView.as_view(), name='cerrar_sesion')`**:
    - Ruta para cerrar sesión del usuario.

14. **`path('perfil_usuario/<int:user_id>/', perfil_usuario, name='perfil_usuario')`**:
    - Muestra el perfil de un usuario específico.

15. **`path('enviar_mensaje/', enviar_mensaje, name='enviar_mensaje')`**:
    - Ruta para enviar un mensaje de contacto.

16. **`path('crear_post/', crear_post, name='cargar_publicacion')`**:
    - Permite a un usuario crear un nuevo post.

17. **`path('comentario/<int:comentario_id>/eliminar/', eliminar_comentario, name='eliminar_comentario')`**:
    - Elimina un comentario específico de un post.

18. **`if settings.DEBUG:`**:
    - Añade configuración para servir archivos estáticos en modo de desarrollo (DEBUG activado).

### Resumen
Este conjunto de rutas permite a los usuarios interactuar con diferentes secciones de la aplicación de blog, facilitando la navegación, la autenticación y la gestión del contenido.