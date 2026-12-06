Etapa 1: Lo básico 
Estructura del documento: <!DOCTYPE html>, <html>, <head>, <body>
Etiquetas y atributos: <etiqueta atributo="valor">contenido</etiqueta>

Texto: 
<h1>Título principal</h1>
<h2>Subtítulo</h2>
<p>Un párrafo con <strong>negrita</strong> y <em>cursiva</em>.</p>
<p>Primera línea<br>Segunda línea</p>
<hr>
<br> salta de línea y <hr> dibuja una línea separadora. Ninguna de las dos se cierra.

Listas: 
<ul>, lista con viñetas
<ol>, lista numeradas
<li>, la informacion que vas a poner en la lista

Enlaces e imágenes: <a href="">, <img src="" alt="">
• href es el destino del enlace; target="_blank" lo abre en pestaña nueva.
• src es la ruta de la imagen; alt es su descripción para lectores de pantalla y para cuando no carga.
Comentarios: <!-- así -->


Etapa 2: Organizar contenido
Tablas: 
<table>, tabla
<tr>, filas
<th>, columnas
<td>, informacion que pondras

Contenedores: <div> y <span>
Lección 2: contenedores genéricos
• <div> es una caja en bloque: ocupa todo el ancho y sirve para agrupar.
• <span> es una caja en línea: envuelve un trozo de texto dentro de un párrafo.


Etiquetas semánticas (muy importantes): 
Etiqueta
<header>
Cabecera de la página o de una sección (logo, título)
<nav>
Menú de navegación
<main>
Contenido principal, uno por página
<section>
Bloque temático con su propio título
<article>
Contenido independiente (una noticia, una entrada de blog)
<aside>
Contenido lateral o secundario
<footer>
Pie de página o de sección

• <form> agrupa los campos. action es adónde se envían los datos y method es cómo.
• <label for="x"> se conecta con el campo cuyo id es x. Al hacer clic en la etiqueta, se activa el campo. Es obligatorio para accesibilidad.
• name es el nombre con que viajan los datos.


Tipo
type="text"
Texto corto
type="email"
Correo (valida el formato)
type="password"
Contraseña (oculta los caracteres)
type="number"
Números, con min y max
type="date"
Selector de fecha
type="checkbox"
Casilla (varias opciones)
type="radio"
Una sola opción entre varias
<textarea>
Texto largo
<select>
Lista desplegable

codigo:
<fieldset>
  <legend>Plan</legend>
  <label><input type="radio" name="plan" value="basico"> Básico</label>
  <label><input type="radio" name="plan" value="pro"> Pro</label>
</fieldset>

<label for="pais">País</label>
<select id="pais" name="pais">
  <option value="co">Colombia</option>
  <option value="mx">México</option>
</select>

<label for="msg">Mensaje</label>
<textarea id="msg" name="msg" rows="4"></textarea>

• required: el campo no puede quedar vacío.
• minlength / maxlength: largo mínimo y máximo.
• min / max: rango para números y fechas.
• pattern: expresión regular para formatos específicos.
• placeholder: texto de ayuda dentro del campo. No sustituye al <label>.

