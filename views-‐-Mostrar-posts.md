### 6. **Vista `post_detalle`**
```python
def post_detalle(request, post_id):
    post = get_object_or_404(Post, id=post_id)
    comentarios = post.comentarios.all()  # Obtén todos los comentarios del post
    es_colaborador = request.user.groups.filter(name='Colaborador').exists()  # Verifica si es colaborador
    es_administrador = request.user.is_staff  # Verifica si es administrador
    usuario_logeado = request.user.is_authenticated  # Verifica si el usuario está autenticado

    # Editar comentario
    comentario_id = request.GET.get('edit_comentario', None)
    comentario_a_editar = None
    if comentario_id:
        comentario_a_editar = get_object_or_404(Comentario, id=comentario_id)

    # Procesar formulario
    if request.method == 'POST':
        if comentario_a_editar and comentario_a_editar.autor_comentario == request.user:
            form = ComentarioForm(request.POST, instance=comentario_a_editar)
            if form.is_valid():
                form.save()
                return redirect('post_detalle', post_id=post.id)
        else:
            form = ComentarioForm(request.POST)
            if form.is_valid():
                nuevo_comentario = form.save(commit=False)
                nuevo_comentario.post = post
                nuevo_comentario.autor_comentario = request.user
                nuevo_comentario.save()
                return redirect('post_detalle', post_id=post.id)
    else:
        form = ComentarioForm()

    context = {
        'post': post,
        'comentarios': comentarios,
        'form': form,
        'comentario_a_editar': comentario_a_editar,
        'usuario_logeado': usuario_logeado,
        'colaborador': es_colaborador,
        'administrador': es_administrador,
        'mostrar_cargas': False,
        'mostrar_fechas': False,
    }
    return render(request, 'post_detalle.html', context)
```

#### Explicación:
- **Objetivo**: Mostrar los detalles de un post específico, incluyendo sus comentarios. Además, permite añadir o editar comentarios.
- **Comportamiento**:
  - Obtiene el post y sus comentarios.
  - Verifica si el usuario es colaborador, administrador o si está autenticado.
  - Permite que los usuarios editen sus propios comentarios o añadan nuevos.
- **Formulario de comentarios**:
  - Si el método es POST, intenta procesar el formulario de comentarios.
  - Si se está editando un comentario, el formulario se completa con los datos del comentario seleccionado.
  - Si es un nuevo comentario, se guarda en el post correspondiente.
  
El contexto incluye el post, los comentarios, el formulario de comentarios, y los estados del usuario (colaborador, administrador y si está autenticado).