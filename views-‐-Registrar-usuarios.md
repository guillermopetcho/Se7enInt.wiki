# Signup
## Librerias utilizadas: [Librerías y módulos utilizados en views](https://github.com/guillermopetcho/Se7enInt/wiki/Librer%C3%ADas-y-m%C3%B3dulos-utilizados-en-views)
## Regristrar un usuario necesita las implementaciones de models y forms:

* [Forms ‐ Post, Usuario, Perfil, Comentario](https://github.com/guillermopetcho/Se7enInt/wiki/Forms-%E2%80%90-Post,-Usuario,-Perfil,-Comentario)

* [Models ‐ Categoria,Post,Comentario,MensajeContacto,Profile](https://github.com/guillermopetcho/Se7enInt/wiki/Models-%E2%80%90-Categoria,Post,Comentario,MensajeContacto,Profile)

```python
def signup(request):
    if request.method == 'POST':
        user_form = crearusuario(request.POST)
        profile_form = ProfileForm(request.POST, request.FILES)  # Asegúrate de manejar archivos (imágenes)
        
        if user_form.is_valid() and profile_form.is_valid():
            user = user_form.save()
            # Verifica si ya existe un perfil para el usuario
            profile, created = Profile.objects.get_or_create(user=user)
            
            if created:  # Solo guarda si el perfil fue creado y no existía antes
                profile.photo = profile_form.cleaned_data['photo']  # Asigna la imagen si fue subida
                profile.save()  # Guarda el perfil con la foto
            
            messages.success(request, 'Usuario creado con éxito.')
            login(request, user)  # Inicia sesión automáticamente después del registro
            return redirect('inicio')
    else:
        user_form = crearusuario()
        profile_form = ProfileForm()

    return render(request, 'registration/signup.html', {
        'user_form': user_form,
        'profile_form': profile_form,
    })

```



### Descripción General de la Función `signup`

La función `signup` tiene como objetivo permitir que los usuarios se registren en el sistema, creando un nuevo usuario y un perfil asociado. Se manejan tanto los formularios del usuario como del perfil. A continuación, te explico cada parte del código.

### Análisis Paso a Paso

1. **Método de la Solicitud (`request.method`)**:
   ```python
   if request.method == 'POST':
   ```
   - La función primero verifica si la solicitud es de tipo POST. Esto significa que el usuario ha enviado un formulario. Si la solicitud es GET, se renderiza el formulario vacío.

2. **Creación de Formularios**:
   ```python
   user_form = crearusuario(request.POST)
   profile_form = ProfileForm(request.POST, request.FILES)
   ```
   - Aquí se crean dos formularios:
     - `user_form`: Se utiliza para manejar los datos del nuevo usuario.
     - `profile_form`: Se utiliza para manejar los datos del perfil del usuario, incluyendo la posibilidad de subir archivos, como una foto de perfil.

3. **Validación de Formularios**:
   ```python
   if user_form.is_valid() and profile_form.is_valid():
   ```
   - Después de crear los formularios, se valida que ambos sean válidos. Esto incluye verificar que todos los campos requeridos estén llenos y que los datos sean correctos (por ejemplo, un correo electrónico válido).

4. **Guardar Usuario**:
   ```python
   user = user_form.save()
   ```
   - Si ambos formularios son válidos, se guarda el usuario en la base de datos utilizando `user_form.save()`, que crea un nuevo objeto `User`.

5. **Creación o Recuperación del Perfil**:
   ```python
   profile, created = Profile.objects.get_or_create(user=user)
   ```
   - Aquí se verifica si ya existe un perfil asociado al usuario que se acaba de crear. Si no existe, se crea un nuevo perfil automáticamente. La variable `created` se establece en `True` si se ha creado un nuevo perfil, o en `False` si ya existía.

6. **Asignación de la Foto y Guardado del Perfil**:
   ```python
   if created:  # Solo guarda si el perfil fue creado y no existía antes
       profile.photo = profile_form.cleaned_data['photo']  # Asigna la imagen si fue subida
       profile.save()  # Guarda el perfil con la foto
   ```
   - Si se ha creado un nuevo perfil, se asigna la imagen subida (si existe) al campo `photo` del perfil y se guarda el perfil en la base de datos.

7. **Mensajes de Éxito**:
   ```python
   messages.success(request, 'Usuario creado con éxito.')
   ```
   - Se envía un mensaje de éxito que se mostrará al usuario, indicando que el registro se realizó con éxito.

8. **Inicio de Sesión Automático**:
   ```python
   login(request, user)  # Inicia sesión automáticamente después del registro
   ```
   - Después de crear el usuario, se inicia sesión automáticamente, lo que significa que el usuario puede acceder a su cuenta de inmediato sin necesidad de volver a iniciar sesión.

9. **Redirección a la Página Principal**:
   ```python
   return redirect('inicio')
   ```
   - Finalmente, se redirige al usuario a la página principal o de inicio de la aplicación.

10. **Manejo de Solicitudes GET**:
   ```python
   else:
       user_form = crearusuario()
       profile_form = ProfileForm()
   ```
   - Si la solicitud no es POST (por ejemplo, cuando se accede a la página de registro por primera vez), se inicializan formularios vacíos para que el usuario los complete.

11. **Renderizado de la Plantilla**:
   ```python
   return render(request, 'registration/signup.html', {
       'user_form': user_form,
       'profile_form': profile_form,
   })
   ```
   - Finalmente, la función renderiza la plantilla `signup.html`, pasando los formularios como contexto para que sean accesibles en la plantilla.

En la función `signup` que has proporcionado, se utilizan varias funciones y métodos. Aquí tienes un resumen de los códigos usados en esta función, organizados por su propósito:

### Códigos y Funciones Usados en `signup`

1. **Método de la Solicitud**:
   - `request.method`: Verifica el tipo de solicitud (GET o POST).

2. **Formularios**:
   - `crearusuario(request.POST)`: Crea un formulario de usuario usando los datos enviados en la solicitud POST.
   - `ProfileForm(request.POST, request.FILES)`: Crea un formulario de perfil, permitiendo la subida de archivos (como imágenes).

3. **Validación de Formularios**:
   - `user_form.is_valid()`: Verifica si el formulario del usuario es válido.
   - `profile_form.is_valid()`: Verifica si el formulario del perfil es válido.

4. **Guardar Usuario**:
   - `user_form.save()`: Guarda el nuevo usuario en la base de datos.

5. **Obtener o Crear Perfil**:
   - `Profile.objects.get_or_create(user=user)`: Busca un perfil existente asociado al usuario. Si no existe, crea uno nuevo.

6. **Asignación de Foto**:
   - `profile.photo = profile_form.cleaned_data['photo']`: Asigna la foto subida al perfil, solo si el perfil fue creado.

7. **Guardar Perfil**:
   - `profile.save()`: Guarda el perfil (incluyendo la foto si fue asignada).

8. **Mensajes de Éxito**:
   - `messages.success(request, 'Usuario creado con éxito.')`: Muestra un mensaje de éxito al usuario.

9. **Inicio de Sesión Automático**:
   - `login(request, user)`: Inicia sesión al usuario recién creado.

10. **Redirección**:
   - `return redirect('inicio')`: Redirige al usuario a la página de inicio.

11. **Renderizado de Plantilla**:
   - `render(request, 'registration/signup.html', {'user_form': user_form, 'profile_form': profile_form})`: Renderiza la plantilla de registro, pasando los formularios como contexto.

