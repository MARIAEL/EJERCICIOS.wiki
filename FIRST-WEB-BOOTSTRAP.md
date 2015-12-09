En primer lugar copiar el código CDN de [bootstrap](http://www.w3schools.com/bootstrap/bootstrap_get_started.asp)  
Después creamos la estructura que queremos que tenga nuestra web, con el **div container** en primer lugar, después las rows del header, content y footer.  
Es muy importante poner comentarios de donde empieza y termina cada uno.  

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
</head>
<body>

<div class="container"> <!--container start-->
  
  <div class="row"> <!--header start-->
  	cabecera
  </div> <!--header end-->
  
  <div class="row"> <!--content start-->
  	contenido
  </div> <!--content end-->
  <div class="row"> <!--footer start-->
  	pie
  </div> <!--footer end-->
  
</div> <!--container end-->

</body>
</html>
```
A continuación empezamos a delimitar las **col** en que queremos dividirlas.  
```html
<div class="row"> <!--header start-->
  		<div class="col-md-4">logo</div>
  		<div class="col-md-8">menu</div>
  </div> <!--header end-->
```

```html
 <div class="row"> <!--content start-->
  		<div class="col-md-3">lista desordenada</div>
  		<div class="col-md-8">contenido con tres fotos y texto</div>
  </div> <!--content end-->
```

```html
  <div class="row"> <!--footer start-->
  		<div class="col-md-4">direccion</div>
  		<div class="col-md-4">vacio</div>
  		<div class="col-md-4">menu</div>
  </div> <!--footer end-->
```  

En el navegador veríamos la estructura un poco desordenada, pero según la vayamos llenando de contenido tendrá una mejor apariencia.  

![](http://grabilla.com/05c09-e925f839-d540-4739-aa73-4f81c0d3290c.png)


```html
<!DOCTYPE html>
<html lang="es">
<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
</head>
<body>

<div class="container"> <!--container start-->
  
  <div class="row"> <!--header start-->
  		<div class="col-md-4">
  		<img src="https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcSN0FD9UruOsqIrB0JdsPz8p55iAaXeFgN_h49UDpx9IFD1-V9J" width="50%" heigth="100%" alt="logo"></div>
  		<div class="col-md-8">
  			<div class="well">Inicio Servicios Mapa Sobre nosotros Contacto</div>
  		</div>
  </div> <!--header end-->
  
  <div class="row"> <!--content start-->
  		<div class="col-md-3 alert-warning">
  			
  			<ul>
  				<li>alpargatas planas</li>
  				<li>alpargatas con color</li>
  				<li>alpargatas rayadas</li>
  				<li>alpargatas con tacón</li>
  				<li>alpargatas blancas</li>
  				<li>alpargatas económicas</li>
  				<li>alpargatas infantiles</li>
  				<li>alpargatas para hombres</li>
  				<li>alpargatas planas</li>
  				<li>alpargatas con color</li>
  				<li>alpargatas rayadas</li>
  				<li>alpargatas con tacón</li>
  				<li>alpargatas blancas</li>
  				<li>alpargatas económicas</li>
  				<li>alpargatas infantiles</li>
  				<li>alpargatas para hombres</li>
  				<li>alpargatas planas</li>
  				<li>alpargatas con color</li>
  				<li>alpargatas rayadas</li>
  				<li>alpargatas con tacón</li>
  				<li>alpargatas blancas</li>
  				<li>alpargatas económicas</li>
  				<li>alpargatas infantiles</li>
  				<li>alpargatas para hombres</li>
  			</ul>
  		</div>
  		<div class="col-md-9">
  			<div class="row">
  				<div class="col-md-4 well">
  					<img src="https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcQtHvBMSuMslBPvJeY86jBKeZQg_IIHWvlJA_pVHalCptGBQKrI" width="200px" height="200px" alt="alpargatas fucsia">
  				</div>
  				<div class="col-md-4 well">
  					<img src="http://www.huhmagazine.co.uk/images/uploaded/pointer_espadrille_01.jpg" width="200px" height="200px" alt="alpargatas marino">
  				</div>
  				<div class="col-md-4 well">
  					<img src="https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcRC3FXWtFKzDynjWc9kecUwGhG8cwbOJb8e-FjTMgS2FUSY7JXzKg" width="200px" height="200px" alt="alpargatas rayadas">
  				</div>
  			</div>
  			<div class="row well">
  				<p>En un lugar de la Mancha, de cuyo nombre no quiero acordarme, no ha mucho tiempo que vivía un hidalgo de los de lanza en astillero, adarga antigua, rocín flaco y galgo corredor. Una olla de algo más vaca que carnero, salpicón las más noches, duelos y quebrantos los sábados, lantejas los viernes, algún palomino de añadidura los domingos, consumían las tres partes de su hacienda. El resto della concluían sayo de velarte, calzas de velludo para las fiestas, con sus pantuflos de lo mesmo, y los días de entresemana se honraba con su vellorí de lo más fino. Tenía en su casa una ama que pasaba de los cuarenta, y una sobrina que no llegaba a los veinte, y un mozo de campo y plaza, que así ensillaba el rocín como tomaba la podadera. Frisaba la edad de nuestro hidalgo con los cincuenta años; era de complexión recia, seco de carnes, enjuto de rostro, gran madrugador y amigo de la caza. Quieren decir que tenía el sobrenombre de Quijada, o Quesada, que en esto hay alguna diferencia en los autores que deste caso escriben; aunque, por conjeturas verosímiles, se deja entender que se llamaba Quejana. Pero esto importa poco a nuestro cuento; basta que en la narración dél no se salga un punto de la verdad. 
</p>
  			</div>
  		</div>
  </div> <!--content end-->
  <div class="row"> <!--footer start-->
  		<div class="col-md-4 well">Avd. Gregorio Gea,<br> 14 <br> 46920 Mislata</div>
  		<div class="col-md-4"></div>
  		<div class="col-md-4 well">
  		<ul>
  			<li style="list-style-type:none">Inicio</li>
  			<li style="list-style-type:none">Servicios</li>
  			<li style="list-style-type:none">Mapa</li>
  			<li style="list-style-type:none">Sobre Nosotros</li>
  			<li style="list-style-type:none">Contacto</li>
  		</ul>
  			
  		</div>
  </div> <!--footer end-->
  
</div> <!--container end-->

</body>
</html>
```

Veremos esto en el navegador  

![](http://grabilla.com/05c09-92ffb709-4aa7-48c7-ab60-c1f914c72994.pgn)