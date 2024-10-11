En`enviar_mensaje` con el decorador `@login_required` para que solo los usuarios autenticados puedan utilizarlas.

### Función `enviar_mensaje`

```python
@login_required
def enviar_mensaje(request):
    if request.method == 'POST':
        nombre = request.POST['nombre']
        email = request.POST['email']
        tema = request.POST['tema']
        mensaje = request.POST['mensaje']
        archivo = request.FILES.get('archivo')  # Para el archivo opcional

        # Crear una nueva instancia del modelo
        nuevo_mensaje = MensajeContacto(
            nombre=nombre,
            email=email,
            tema=tema,
            mensaje=mensaje,
            archivo=archivo
        )
        nuevo_mensaje.save()  # Guardar en la base de datos

        messages.success(request, 'Tu mensaje ha sido enviado con éxito.')
        return redirect('inicio')  # Redirigir a la página de inicio o a una página de agradecimiento

    return render(request, 'contacto.html')  # Cambia a tu template si es necesario
```

#### Explicación paso a paso:

1. **Decorador `@login_required`**:
   - Esta función también requiere que el usuario esté autenticado para poder enviar un mensaje. Si no está autenticado, será redirigido a la página de inicio de sesión.

2. **Comprobación del método HTTP**:
   - Si el método de la solicitud es `POST` (es decir, si el formulario fue enviado), el código dentro del bloque `if` será ejecutado.

3. **Extracción de los datos del formulario**:
   - Los datos enviados por el formulario (nombre, email, tema y mensaje) se obtienen de `request.POST`.
     - `nombre = request.POST['nombre']`: Se captura el valor del campo `nombre` del formulario.
     - `email = request.POST['email']`: Se captura el correo electrónico.
     - `tema = request.POST['tema']`: Se captura el tema del mensaje.
     - `mensaje = request.POST['mensaje']`: Se captura el contenido del mensaje.
   - **Archivo opcional**: Se captura un archivo opcional con `request.FILES.get('archivo')`. Este archivo es opcional, por lo que si no se sube ninguno, el valor será `None`.

4. **Creación del objeto `MensajeContacto`**:
   - Se crea una nueva instancia del modelo `MensajeContacto` usando los datos del formulario, incluyendo el archivo si fue subido.
     - `nuevo_mensaje = MensajeContacto(...)` crea un objeto sin guardarlo todavía en la base de datos.
   - **Guardado en la base de datos**: Una vez creado el objeto, se guarda en la base de datos con `nuevo_mensaje.save()`.

5. **Mensaje de éxito**:
   - Después de guardar el mensaje en la base de datos, se muestra un mensaje de éxito utilizando `messages.success(request, 'Tu mensaje ha sido enviado con éxito.')`. Este es un mensaje flash que se puede mostrar en la interfaz para notificar al usuario que su mensaje fue enviado correctamente.

6. **Redirección**:
   - Una vez que el mensaje se ha enviado y guardado, el usuario es redirigido a la página de inicio con `redirect('inicio')`. También podría redirigirse a otra página de agradecimiento si lo prefieres.

7. **Renderización de la página de contacto**:
   - Si el método de la solicitud **no es** `POST` (por ejemplo, si es un `GET` cuando el usuario carga la página por primera vez), la función simplemente renderiza el formulario en la plantilla `contacto.html` para que el usuario pueda completar los campos.

---

### Resumen:

- **`enviar_mensaje`**: Permite a los usuarios autenticados enviar un mensaje de contacto que incluye opcionalmente un archivo adjunto. El mensaje se guarda en la base de datos y se muestra un mensaje de éxito antes de redirigir a la página de inicio.