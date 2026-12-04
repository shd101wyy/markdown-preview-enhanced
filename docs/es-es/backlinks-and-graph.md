# Retroenlaces y vista de grafo

Ambas funciones trabajan sobre los enlaces entre las notas de un espacio de trabajo: los [wikilinks](markdown-basics.md?id=wikilinks) como `[[Note]]`, los enlaces a otro archivo Markdown y las inserciones. Una nota que enlaza a la nota que estás leyendo es un _retroenlace (backlink)_ de ella.

## Retroenlaces

Los retroenlaces de una nota se muestran al final de su vista previa:

- Haz clic en el botón del eslabón `Toggle backlinks` en la barra inferior de la vista previa.
- O establece `alwaysShowBacklinksInPreview` para mostrarlos en cada vista previa. El botón de fijar (pin) de la parte superior de los retroenlaces activa o desactiva este ajuste.
- El botón de actualizar de los retroenlaces los calcula de nuevo.

Por cada nota que enlaza a la actual se muestra el título de esa nota como un enlace, con el texto de cada lugar que enlaza y un botón que abre la nota en esa línea. Las notas se ordenan por la fecha de su último cambio, la más reciente primero. Los retroenlaces no se muestran en una [presentación](presentation.md).

## Vista de grafo

Ejecuta `Markdown Preview Enhanced: Open Graph View`, o elige `Open Graph View` en el menú contextual de la vista previa o del editor, o haz clic en el botón de la barra inferior de la vista previa. El grafo se abre en un panel junto al editor.

Cada nota del espacio de trabajo es un nodo, y cada enlace entre dos notas es una línea. Cuantos más enlaces tiene una nota, más grande es su nodo. El nodo del archivo activo está marcado, y el grafo se construye de nuevo al guardar un archivo Markdown.

- **Buscar notas**: encuentra una nota por su nombre.
- **Global**: todo el espacio de trabajo. **Local**: solo las notas conectadas con el archivo actual. El deslizador fija a cuántos enlaces de distancia puede estar una nota, de 1 a 5.
- La dirección de los enlaces: todos, solo los enlaces del archivo actual, los enlaces del archivo actual a otros, o los enlaces de otros archivos al actual.
- **Colorear los nodos por carpeta**.
- Arrastra el lienzo para moverlo y gira la rueda del ratón para acercar y alejar. Pasa el ratón por un nodo para resaltar sus enlaces; haz clic en un nodo para abrir la nota — una nota que aún no existe se crea.

[➔ Matemáticas](math.md)
