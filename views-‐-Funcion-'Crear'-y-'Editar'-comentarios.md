Voy a explicarte detalladamente las dos funciones: `eliminar_comentario` y `enviar_mensaje`, ambas con el decorador `@login_required` para que solo los usuarios autenticados puedan utilizarlas.

### Función `eliminar_comentario`

```python
@login_required
def eliminar_comentario(request, comentario_id):
    comentario = get_object_or_404(Comentario, id=comentario_id)
    post_id = comentario.post.id  # Almacenar el ID del post antes de eliminar el comentario

    if request.user == comentario.autor_comentario or request.user.is_staff:  # Solo el autor o admin pueden eliminar
        comentario.delete()
    return redirect('post_detalle', post_id=post_id)  # Redirige de nuevo al detalle del post
```

#### Explicación paso a paso:

1. **Decorador `@login_required`**:
   - Solo los usuarios autenticados pueden acceder a esta función. Si no has iniciado sesión, te redirige a la página de inicio de sesión.

2. **Obtención del comentario**:
   - Se usa `get_object_or_404(Comentario, id=comentario_id)` para buscar el comentario por su `id`. Si no se encuentra el comentario, la función retorna un error 404.
   
3. **Recuperación del `post_id`**:
   - Se obtiene el `id` del post al que pertenece el comentario (`comentario.post.id`). Esto es importante para redirigir de vuelta al detalle del post una vez que el comentario se haya eliminado.

4. **Verificación de permisos**:
   - Se comprueba si el usuario autenticado es el autor del comentario (`request.user == comentario.autor_comentario`) o si es un administrador (`request.user.is_staff`). 
     - **Autor del comentario**: Solo el usuario que creó el comentario puede eliminarlo.
     - **Administrador**: Un administrador también tiene el poder de eliminar cualquier comentario.

5. **Eliminación del comentario**:
   - Si se cumplen las condiciones (el usuario es el autor o administrador), se elimina el comentario mediante `comentario.delete()`.

6. **Redirección al post**:
   - Después de eliminar el comentario, la función redirige al detalle del post con `redirect('post_detalle', post_id=post_id)`, para que el usuario vea el post actualizado sin el comentario eliminado.

---

### Resumen:

- **`eliminar_comentario`**: Permite a los usuarios eliminar sus propios comentarios o a los administradores eliminar cualquier comentario. Después de la eliminación, redirige al post del comentario eliminado.