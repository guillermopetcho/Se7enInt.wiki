La función `agregar_comentario`, que permite a los usuarios autenticados agregar un comentario a una publicación específica. Y la función `eliminar_comentario` ambas con el decorador `@login_required` para que solo los usuarios autenticados puedan utilizarlas. 

### Código de la función:

```python
@login_required
def agregar_comentario(request, post_id):
    if request.method == 'POST' and request.user.is_authenticated:
        contenido = request.POST.get('contenido')
        post = get_object_or_404(Post, id=post_id)
        Comentario.objects.create(autor_comentario=request.user, post=post, cuerpo_comentario=contenido)
        return redirect('post_detalle', post_id=post_id)  # Redirige de nuevo a la pag del post

    return redirect('post_detalle', post_id=post_id)  # Redirige de nuevo si no es un POST valido
```

### Explicación paso a paso:

1. **Decorador `@login_required`**:
   - Este decorador asegura que solo los usuarios que hayan iniciado sesión puedan acceder a esta función. Si el usuario no está autenticado, será redirigido a la página de inicio de sesión antes de poder agregar un comentario.

2. **Comprobación del método HTTP y autenticación**:
   - La función primero verifica si la solicitud es de tipo `POST` y si el usuario está autenticado:
     - `if request.method == 'POST' and request.user.is_authenticated`: 
       - **`request.method == 'POST'`**: Esto comprueba que la solicitud se está realizando a través del método `POST`, lo que indica que el formulario del comentario fue enviado.
       - **`request.user.is_authenticated`**: Aunque el decorador `@login_required` asegura que solo los usuarios autenticados puedan acceder a la función, esta comprobación es una medida adicional para confirmar que el usuario ha iniciado sesión.

3. **Extracción del contenido del comentario**:
   - Se obtiene el contenido del comentario del formulario usando `request.POST.get('contenido')`. Este es el texto del comentario que el usuario ingresó en el campo correspondiente del formulario.

4. **Obtención del post**:
   - Se usa `get_object_or_404(Post, id=post_id)` para buscar el post en la base de datos usando su `id`. Si no se encuentra el post, se muestra un error 404.
     - `post_id` es pasado como argumento a la función y corresponde al identificador único del post al cual se va a agregar el comentario.

5. **Creación del comentario**:
   - Si se encontró el post y el contenido del comentario fue enviado, se crea un nuevo comentario:
     - `Comentario.objects.create(autor_comentario=request.user, post=post, cuerpo_comentario=contenido)`:
       - **`autor_comentario=request.user`**: El autor del comentario será el usuario autenticado que hizo la solicitud.
       - **`post=post`**: El comentario se asociará con el post identificado por `post_id`.
       - **`cuerpo_comentario=contenido`**: El contenido del comentario será el texto extraído del formulario.

6. **Redirección al detalle del post**:
   - Después de crear el comentario, se redirige al usuario de vuelta a la página de detalles del post con `redirect('post_detalle', post_id=post_id)`. Esto permite que el usuario vea su comentario recién agregado junto con los demás comentarios del post.

7. **Redirección si no es un `POST` válido**:
   - Si la solicitud no es de tipo `POST` o algo sale mal, la función igualmente redirige al detalle del post con `redirect('post_detalle', post_id=post_id)`. Esto es útil para manejar posibles errores o solicitudes no válidas, evitando que el usuario vea una página en blanco o un error inesperado.

### Resumen:

- **Propósito de la función**: Esta función permite a los usuarios autenticados agregar comentarios a una publicación. 
- **Flujo**: Si el formulario de comentario es enviado (método `POST`), se extrae el contenido, se crea un nuevo comentario y se asocia con el post correspondiente. Después, el usuario es redirigido al detalle del post para ver su nuevo comentario.
- **Manejo de errores**: Si la solicitud no es de tipo `POST` o no se cumple alguna condición, se redirige de vuelta a la página del post, asegurando que el usuario no quede atrapado en una página de error.

Es un patrón bastante eficiente para manejar comentarios en un sistema de publicaciones.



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


### 1. Función Principal `post_detalle`

Aquí se mantiene la función principal `post_detalle`, pero se extrae la lógica de edición de comentarios a una función llamada `editar_comentario`.

```python
def post_detalle(request, post_id):
    post = get_object_or_404(Post, id=post_id)
    comentarios = post.comentarios.all()
    es_colaborador = request.user.groups.filter(name='Colaborador').exists()
    es_administrador = request.user.is_staff
    usuario_logeado = request.user.is_authenticated

    comentario_a_editar = None

    # Verificar si se va a editar un comentario
    comentario_id = request.GET.get('edit_comentario', None)
    if comentario_id:
        comentario_a_editar = get_object_or_404(Comentario, id=comentario_id)

    if request.method == 'POST':
        # Intentar editar un comentario o crear uno nuevo
        form, comentario_a_editar = procesar_comentario(request, post, comentario_a_editar)

        if form and form.is_valid():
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

#### 2. Función de Procesamiento de Comentarios

Aquí definimos la nueva función `procesar_comentario`, que se encargará de manejar tanto la edición como la creación de comentarios.

```python
def procesar_comentario(request, post, comentario_a_editar):
    if comentario_a_editar and comentario_a_editar.autor_comentario == request.user:
        # Editar un comentario existente
        form = ComentarioForm(request.POST, instance=comentario_a_editar)
        if form.is_valid():
            form.save()
            messages.success(request, 'Comentario editado con éxito.')
            return form, comentario_a_editar
    else:
        # Crear un nuevo comentario
        form = ComentarioForm(request.POST)
        if form.is_valid():
            nuevo_comentario = form.save(commit=False)
            nuevo_comentario.post = post
            nuevo_comentario.autor_comentario = request.user
            nuevo_comentario.save()
            messages.success(request, 'Comentario creado con éxito.')
            return form, None

    return None, None  # Si no se procesó nada
```

### Descripción del Código Refactorizado

1. **Función `post_detalle`**:
   - Esta función ahora se encarga de manejar la visualización del post y la recopilación de datos necesarios para renderizar la plantilla.
   - Se llama a la nueva función `procesar_comentario` cuando se envía un formulario (método POST).

2. **Función `procesar_comentario`**:
   - Esta función toma como argumentos la solicitud, el post actual y el comentario a editar (si corresponde).
   - Se encarga de verificar si se debe editar un comentario existente o crear uno nuevo, manejando la lógica de validación y el guardado de datos.
   - Si el formulario es válido, guarda el comentario (ya sea editado o nuevo) y devuelve el formulario y el comentario editado.

### Beneficios de este Enfoque

- **Modularidad**: Separa las preocupaciones, lo que facilita la lectura y el mantenimiento del código.
- **Reutilización**: Si en el futuro necesitas procesar comentarios en otro contexto, puedes reutilizar la función `procesar_comentario`.
- **Claridad**: La función principal se centra en el flujo de la vista, mientras que la lógica de procesamiento de comentarios está encapsulada en su propia función.