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