```python
{% extends 'base.html' %}

{% block content %}

<section>
    <div class="post">

        {% if posts %}
        <ul>
            {% for post in posts %}
                <li>
                    <h3><a href="{% url 'post_detalle' post.id %}">{{ post.titulo }}</a></h3>
                    {% if post.imagen %}
                    <img class="imagen" src="{{ post.imagen.url }}" alt="Imagen de {{ post.titulo }}" />
                    {% else %}
                        <p>No hay imagen disponible.</p>
                    {% endif %} 
                    <p>{{ post.contenido }}</p>
                    <p>{{ post.fecha_publicacion }}</p>
                </li>
            {% endfor %}
        </ul>
        {% endif %}



        {% if listar_posts_alfabeticamente %}

        <ul>
            {% for post in ultimosposts %}
                <li>{{ post.titulo }}</li>  <!-- Asumiendo que el campo del título es 'titulo' -->
            {% endfor %}

        </ul>
        {% elif listar_posts_fechas %}

        <ul>
            {% for post in ultimosposts %}
                <li>{{ post.titulo }}</li>  <!-- Asumiendo que el campo del título es 'titulo' -->
            {% endfor %}
        </ul>

        {% else %}
                {% for post in ultimosposts %}
                <article class="post">
                    <h3><a href="{% url 'post_detalle' post.id %}">{{ post.titulo }}</a></h3>  <!-- Asegúrate de que el enlace apunte a la vista de detalle del post -->
                    {% if post.imagen %}
                    <img class="imagen" src="{{ post.imagen.url }}" alt="Imagen de {{ post.titulo }}" />
                    {% else %}
                        <p>No hay imagen disponible.</p>
                    {% endif %}

                    <p>Contenido: {{ post.resumen }}</p>
                    <p>Fecha publicación: {{ post.fecha_publicacion }}</p>
                    <p>Autor: {{ post.autor }}</p>
                    <a href="{% url 'post_detalle' post.id %}">Leer más</a>
                </article>
                {% empty %}
                    <p>No hay posts disponibles.</p>  <!-- Mensaje si no hay posts -->
                {% endfor %}
        {% endif %}
    </div>
</section>
{% endblock %}
```

# Templates como base para las demas plantillas:

{% extends 'base.html' %}

La línea {% extends 'base.html' %} indica que esta plantilla hereda de una plantilla base, llamada base.html. Esto significa que esta plantilla reutilizará todo el contenido de base.html y solo sobrescribirá ciertas partes (o bloques) definidos en esa plantilla base. Es útil para mantener un diseño coherente en todas las páginas de tu aplicación.

Por ejemplo, en base.html podrías tener una estructura común (como la barra de navegación, el pie de página, etc.) y usar extends para solo modificar el contenido específico de cada página.

{% block content %} ... {% endblock %}

```python3
<body>
    {% block content %}
    {% endblock %}
</body>
```

El bloque content es una región de la página donde puedes colocar contenido específico. Al definir {% block content %} en la plantilla actual, estás diciendo que lo que coloques entre {% block content %} y {% endblock %} reemplazará lo que está definido en ese bloque en base.html. Es decir, todo el contenido de la sección que has definido (como la lista de posts) se mostrará en esa región de la página.

## Lógica de renderizado de posts:
{% if posts %}

* Aquí estás verificando si la variable posts tiene contenido. Si posts no está vacío, se renderiza una lista de los posts.

{% for post in posts %}

* Este bucle itera sobre cada objeto post en la lista posts y renderiza un fragmento de HTML para cada uno. Esto incluye:
*Mostrar el título de cada post en un enlace que apunta a la vista de detalles del post (mediante la función url de Django que genera la URL correspondiente).
* Mostrar la imagen del post si existe ({% if post.imagen %}), de lo contrario, muestra un mensaje diciendo que no hay imagen.
* Mostrar el contenido del post y la fecha de publicación.

## Manejo de listas condicionales

### Tienes varias listas condicionales:
Alfabéticamente: Si la variable listar_posts_alfabeticamente está definida y es verdadera, renderizas los posts en orden alfabético.
Por fecha: Si la variable listar_posts_fechas está definida y es verdadera, renderizas los posts en orden de fecha.


## Renderizado por defecto

Si ninguna de las opciones anteriores es verdadera (else), renderizas los últimos posts con una estructura más detallada que incluye:
Título, imagen (si está disponible), un resumen del contenido, fecha de publicación y el autor.
Cada post tiene un enlace a su vista de detalle.

{% empty %}

Si el bucle for no encuentra ningún post en la lista ultimosposts, el bloque {% empty %} muestra un mensaje que indica que no hay posts disponibles.






```python3
```






```