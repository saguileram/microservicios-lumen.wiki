# Visión general
El presente proyecto se desarrolló con la finalidad de permitir al departamento de gestión de auditorías dependiente de la dirección de auditoria interna planificar las auditorías que se desarrollaran el resto del año.
Objetivo general
Permitir ingresar la planificación de una auditoria con sus campos correspondientes (Código único, fechas de inicio y termino, tipo de auditoria (planificada, extraordinaria), estamento auditado, horas que se van a destinar, etc.).
Además de permitir configurar los equipos de trabajo para una determinada auditoria sea está planificada, extraordinaria o gubernamental, todo esto bajo roles definidos (Supervisor y auditor).
Tecnologías utilizadas
•	PHP 7.2
•	MySQL 5.8
•	Javascript
•	Ajax
•	Jquery
D.O.E 
D/E. N.C.U. 70001639
En este documento se me cito al desarrollador designado a una reunión realizada el día jueves 09 de noviembre de 2017 a las 09:00 hrs. en dependencias de la contraloría general de carabineros para recepcionar requerimiento solicitado.
PHP
PHP (acrónimo recursivo de PHP: Hypertext Preprocessor) es un lenguaje de código abierto muy popular especialmente adecuado para el desarrollo web y que puede ser incrustado en HTML.
JavaScript 
JavaScript (abreviado comúnmente JS) es un lenguaje de programación interpretado, dialecto del estándar ECMAScript. Se define como orientado a objetos, basado en prototipos, imperativo, débilmente tipado y dinámico.
Se utiliza principalmente del lado del cliente, implementado como parte de un navegador web permitiendo mejoras en la interfaz de usuario y páginas web dinámicas
MySQL
MySQL es un sistema de gestión de bases de datos relacional desarrollado bajo licencia dual: Licencia pública general/Licencia comercial por Oracle Corporation y está considerada como la base de datos de código abierto más popular del mundo,12 y una de las más populares en general junto a Oracle y Microsoft SQL Server, sobre todo para entornos de desarrollo web
AJAX
AJAX, acrónimo de Asynchronous JavaScript And XML (JavaScript asíncrono y XML), es una técnica de desarrollo web para crear aplicaciones interactivas o RIA (Rich Internet Applications). Estas aplicaciones se ejecutan en el cliente, es decir, en el navegador de los usuarios mientras se mantiene la comunicación asíncrona con el servidor en segundo plano. De esta forma es posible realizar cambios sobre las páginas sin necesidad de recargarlas, mejorando la interactividad, velocidad y usabilidad en las aplicaciones.
Jquery
jQuery es una biblioteca multiplataforma de JavaScript, creada inicialmente por John Resig, que permite simplificar la manera de interactuar con los documentos HTML, manipular el árbol DOM, manejar eventos, desarrollar animaciones y agregar interacción con la técnica AJAX a páginas web

REQUISITOS PARA LEVANTAR LA APLICACIÓN
 
En primera instancia es necesaria la ejecución del script en formato SQL que contiene la base de datos, tablas, índices y registros necesarios para el funcionamiento de la aplicación, 
Se requiere una versión instalada de PHP 7.2 o posterior y el motor de base de datos MySQL en su versión 5.7 en adelante.
La aplicación contiene dos módulos dedicados a la administración de archivo, estos son biblioteca y ficha de administración de documentos que cumplen con la función de administrar archivos (Word, PDF y PPT) realizando el proceso de UPLOAD para estos sean subidos a las carpetas DOCUMENTOS Y BIBLIOTECA y para su correcto funcionamiento es necesaria la asignación en el servidor de permisos de lectura, escritura y ejecución en las carpetas DOCUMENTOS y BIBLIOTECA.
chmod 777
Los permisos con CHMOD Linux son los que nos dan acceso a archivos y carpetas. CHMOD es el encargado de gestión de permisos. 
Upload
Copiar, subir o cargar un archivo (o fichero) desde un ordenador al sistema servidor.
PROCESO DE UPLOAD 
El archivo SubirArchivo.php ubicado en la carpeta upload de la aplicación, contiene el código que realiza el proceso de subida los archivos a las carpetas del servidor y que contendrá los archivos que administrará el sistema,
Contando además con controles que verifican que el tamaño máximo del archivo no exceda los 10 megabyte o que el archivo que será subido al servidor no este duplicado. 

<?php

if($tamano > 10000000){
        echo "<script type='text/javascript'>";
      echo "alert('EL TAMAя DEL DOCUMENTO NO PUEDE SOBREPASAR LOS 10 MEGABYTES.');";
    echo "limpiaFichaDocumento();\n";
      echo "</script>";  
    }else{
if (file_exists($existe)) {
     echo "<script type='text/javascript'>";
      echo "alert('EL DOCUMENTO ".$archivo." YA EXISTE.');";
    echo "limpiaFichaDocumento();\n";
      echo "</script>";   
}else{
if(copy($_FILES['archivo']['tmp_name'], '../documentos/'.$ruta.$_FILES['archivo']['name']))
{
     echo "<script type='text/javascript'>";
    echo "alert('ARCHIVO SUBIDO A LA CARPETA ".$carpeta."');";
    echo "</script>";
}else{

    echo "alert('ERROR ...');";
    }
 }
}
?>

Variable que contiene el nombre del archivo
$archivo=$_FILES['archivo']['name']; 
Variable que contiene el tamaño del archivo 
$tamano=$_FILES['archivo']['size'];
El array global $_FILES contiene toda la información de los archivos que serán subidos al servidor
PROCESANDO LA PETICION 
Fragmento de código escrito en Jquery que realiza la comunicación con el servidor
                $.ajax({
                    url: "./upload/subirArchivo.php",       
                    type: "POST",            
                    data: data,  
                    contentType: false,      
                    cache: false,             
                    processData:false,      
                    success: function(data){   
                  //Cargamos finalmente el contenido deseado
                $("#content").fadeIn(1000).html(data);
            }, error: function (data){ // Si hay algún error.
             alert("OCURRIO UN ERROR AL SUBIR EL ARCHIVO AL SERVIDOR!!");
                        }           
                });

El archivo upload.js ubicado en la carpeta js/upload.js se encarga de la comunicación de la aplicación con el servidor.
Este código está escrito en la biblioteca de javascript jquery-3.4.1.min y tiene por objetivo relizar la comunicación de forma asíncrona con el servidor a través de un archivo PHP, todo esto relizando peticiones con el método $.ajax()
VALIDACION DE LA EXTENSION DE LOS ARCHIVO
Frumento de código que controla que sean subidos al servidor solo archivos con extensión .PDF, .DOCX, .PPTX.
function subirArchivo(){
  //alert();
    var rutaArchivo                         = document.getElementById("archivo").value;
    var arrayRutaArchivo                = rutaArchivo.split("\\");
    var cantidadArreglo                 = arrayRutaArchivo.length;
    var nombreDelArchivo                = arrayRutaArchivo[cantidadArreglo-1];  
    var archivoServidor                 =   document.getElementById("archivoServidor").value;   
    var extension                           = (rutaArchivo.substring(rutaArchivo.lastIndexOf("."))).toUpperCase();  
    var extensiones_permitidas  = new Array(".PDF",".DOC",".DOCX",".XLS",".XLSX",".PPT",".PPTX");
    var noaceptada                          = true;
    //alert(archivoServidor);
    
     if(rutaArchivo == ""){
    alert("DEBE ADJUNTAR UN ARCHIVO CON LA EXTENSION VALIDA ...");
   document.getElementById("archivo").focus();
   return false;
 }
    
    for (var i = 0; i < extensiones_permitidas.length; i++) {
    if (extensiones_permitidas[i] == extension) {
        noaceptada = false;
    }
  } 
  
  if(noaceptada){
        alert("EL TIPO DE ARCHIVO NO ES PERMITIDO, DEBE SER EN FORMATO DOCX, DOC, XLSX, PPT O PDF");
    document.getElementById("archivo").value = "";
    //document.getElementById("archivo").disabled=""; 
    document.getElementById('submit').disabled = true;
    return false;
  }
  document.getElementById("rutArchi").value = rutaArchivo
 //document.getElementById("archivo").disabled = true;
 document.getElementById("archivo").disabled="true"; 
 document.getElementById("archivoLoad").value=1; 
 document.getElementById('submit').disabled = false;
 return true;
    
}

Este código escrito en lenguaje javascript tiene por objetivo realizar la validación de las extensiones permitidas por la aplicación antes de subir el archivo al servidor
 







PLANIFICACION DE AUDITORIAS
Es el modulo diseñado para la gestión de las auditorias planificadas durante el año, teniendo la posibilidad de incluir auditorias extraordinarias y gubernamentales que no han sido incluidas en la planificación inicial. 
El inicio del proceso comienza con la captura de los siguientes datos presentados en el formulario.
 
Para abrir el formulario como ventana pop up es necesario esta función escrita en JavaScript 
function abrirVentanaPersonal (pagina) {
var opciones="toolbar=no,location=no,directories=no,status=no,menubar=no,scrollbars=no,resizable=no,width=670,height=650,top=0,left=0";
    window.open(pagina,"",opciones);
}
La función creaAuditoria() ubicada en el directorio de la aplicación js/planificacion.js escrita en el lenguaje javascript tiene por objetivo realizar la captura y procesamiento de los parámetros necesarios para registrar la auditoria en el sistema. 
Estos son los parámetros necesarios para realizar la captura:
var auditoria 	= document.getElementById("txtCodigoAuditoria").value;
var anno 	= document.getElementById("cboAnnoAuditoria").value;
var nombre 	= document.getElementById("txtNombreAuditoria").value;
var objetivo 	= document.getElementById("txtObjetivo").value;
var auditado 	= document.getElementById("txtCodEstamento").value;
var finicio	= document.getElementById("txtFechaInicio").value;
var ftermino 	= document.getElementById("txtFechaTermino").value;
var fcaigg 	= document.getElementById("txtFechaCaigg").value;
var tipoAuditoria = document.getElementById("cboTipoAuditoria").value;
var estadoAuditoria = document.getElementById("cboEstadoAuditoria").value;
var hras 	= document.getElementById("txtHorasTrabjadas").value;
var usuario   = document.getElementById("codigoUsuario").value.toUpperCase();
var daincar    = document.getElementById("daincarUsuario").value;


Una vez realizada la captura del dato esta sección del código de la función creaAuditoria() se encarga de realizar la petición al servidor efectuando la comunicación a través de una página PHP, que contiene los parámetros necesarios para llamar al método add_auditoria().
  var divPagina	= document.getElementById("contenidoPagina");
  divPagina.innerHTML="<br><br><center><img src='./img/load.gif'>  CARGANDO ...</center>";

  var objHttpXMLCargaDatos = new AJAXCrearObjeto();

  objHttpXMLCargaDatos.open("POST","./objeto/objAddAuditoria.php",true);
  
  objHttpXMLCargaDatos.setRequestHeader("Content-Type","application/x-www-form-urlencoded");

   objHttpXMLCargaDatos.send("auditoria="+auditoria+"&anno="+anno+"&nombre="+nombre+"&objetivo="+objetivo+"&auditado="+auditado+"&finicio="+finicio+"&ftermino="+ftermino+"&fcaigg="+fcaigg+"&tipoAuditoria="+tipoAuditoria+"&estadoAuditoria="+estadoAuditoria+"&hras="+hras+"&usuario="+usuario+"&daincar="+daincar);
Si la respuesta ha sido exitosa se desplegará un mensaje confirmando el éxito de la operación 
  objHttpXMLCargaDatos.onreadystatechange=function()
  {
  	
    if(objHttpXMLCargaDatos.readyState == 4)
    {
    	//alert(objHttpXMLCargaDatos.responseText);
      if (objHttpXMLCargaDatos.responseText != "ERROR")
      {
      //alert(objHttpXMLCargaDatos.responseText);
        var xml 			 = objHttpXMLCargaDatos.responseText;
        divPagina.innerHTML=xml;
           
               alert('LOS DATOS FUERON INGRESADOS CON EXITO A LA BASE DE DATOS ......        ');
							 //top.listaAuditoria();
          window.opener.location = window.opener.location;
							 window.close();
		
      }

      else
      {
        alert("PROBLEMAS CON LA BASE DE DATOS.");
        divPagina.innerHTML="";
      }
    }

La función validarPlanificacion() es la encargada de comprobar si los valores que ha introducido el usuario cumplen las restricciones impuestas por la aplicación, como se muestra en este extracto de código.
if (hras ==""){
        alert("DEBE INDICAR LAS HORAS DESTINADAS ......          ");
        document.getElementById("txtHorasTrabjadas").focus();
        //limpia(codEstamento);
        return false;
    }
    
  var fechaMayor = comparaFecha(finicio,ftermino);
        //alert(fechaMayor);
    if (fechaMayor == 1){
        alert("LA FECHA DE TERMINO NO PUEDE SER INFERIOR A LA FECHA DE INICIO DE LA AUDITORIA: " + finicio);
        return false;
    } 
     var fechaMayorCaigg = comparaFecha(finicio,fcaigg);
        //alert(fechaMayor);
    if (fechaMayorCaigg == 1){
        alert("LA FECHA DE ENVIO A CAIGG NO PUEDE SER INFERIOR A LA FECHA DE INICIO DE LA AUDITORIA: " + finicio );
        return false;
    }
    
      var fechaIguales = comparaFecha(finicio,ftermino);
        //alert(fechaMayor);
    if (fechaIguales == 0){
        alert("LA FECHA DE TERMINO NO DEBE SER IGUAL A LA FECHA DE INICIO DE LA AUDITORIA: " + finicio);
        return false;
    }
            
  return true;


PROCESO DE ELIMINACION DE UNA AUDITORA PLANIFICADA
 
Función escrita en javascript que permiste visualizar el listado de auditorias planificadas

Fragmento de la función eliminaAuditoria(cod) que recibe como parámetro el código de la auditoria

	
		var msj=confirm("PROCEDER\u00C1 A ELIMINAR LA AUDITORIA DEL SISTEMA \n\u00BFDESEA CONTINUAR?...");
	if (msj){
	
	var usuario 	= document.getElementById("codigoUsuario").value;
	var daincar 	= document.getElementById("daincarUsuario").value;
	
	//alert(cod);

  var divPagina	= document.getElementById("contenidoPagina");
  divPagina.innerHTML="<br><br><center><img src='./img/load.gif'>  CARGANDO ...</center>";

  var objHttpXMLCargaDatos = new AJAXCrearObjeto();

  objHttpXMLCargaDatos.open("GET","./objeto/objDelAuditoria.php?cod="+cod+"&usuario="+usuario+"&daincar="+daincar);
  
  
  objHttpXMLCargaDatos.setRequestHeader("Content-Type","application/x-www-form-urlencoded");

   objHttpXMLCargaDatos.send(null);
Para realizar el proceso completo se utiliza el método delete_auditoria($cod) de la clase escrita en PHP ubicado en el directorio class/class_planificacion.php llamada Planificación que ejecuta la sentencia SQL para realizar la eliminación de la auditoria incluyendo al equipo auditor utilizando como parámetro el código de la auditoria que se desea eliminar,
		public function delete_auditoria($cod)
	{
		
			self::delete_equipo_auditoria($cod);
		
		$sql="DELETE
		      FROM PLANIFICACION_AUDITORIA 
          WHERE 
          PLANIFICACION_AUDITORIA.AUD_CODIGO='".$cod."'";
		$res=mysqli_query(Conectar::con(),$sql);
		//echo $sql;
	}

PROCESO DE MODIFICACION DE UNA AUDITORIA PLANIFICADA
 
La función datoFichaAuditoria(cod) obtiene los datos mediante la llamada a un documento XML, el cual se recorre de la siguiente forma que posteriormente serán modificados
				for(i=0;i<xml.getElementsByTagName("auditoria").length;i++){
					//alert();
				    codigo 		   = xml.getElementsByTagName("codigo")[i].firstChild.nodeValue;
			      nombre	   = xml.getElementsByTagName("nombre")[i].firstChild.nodeValue;
					  anno	 		 = xml.getElementsByTagName("anno")[i].firstChild.nodeValue;
					  estamento  		 = xml.getElementsByTagName("estamento")[i].firstChild.nodeValue;
					  objetivo  		 = xml.getElementsByTagName("objetivo")[i].firstChild.nodeValue;
	          tipoAuditoria  = xml.getElementsByTagName("tipoAuditoria")[i].firstChild.nodeValue;
	          codEstamento 		 = xml.getElementsByTagName("codEstamento")[i].firstChild.nodeValue;
	          estadoAuditoria  = xml.getElementsByTagName("estadoAuditoria")[i].firstChild.nodeValue;
	          hora             = xml.getElementsByTagName("hora")[i].firstChild.nodeValue;
	          finicio          = xml.getElementsByTagName("finicio")[i].firstChild.nodeValue;
	          ftermino         = xml.getElementsByTagName("ftermino")[i].firstChild.nodeValue;
	          fcaigg           = xml.getElementsByTagName("fcaigg")[i].firstChild.nodeValue;
	 
					  document.getElementById("txtNombreAuditoria").value    = nombre;
					  document.getElementById("cboAnnoAuditoria").value = anno;
					  document.getElementById("txtEstamento").value = estamento;
					  document.getElementById("txtObjetivo").value = objetivo;
					  document.getElementById("cboTipoAuditoria").value =  tipoAuditoria;
					  document.getElementById("txtCodEstamento").value = codEstamento;
					  document.getElementById("cboEstadoAuditoria").value =  estadoAuditoria;
					  document.getElementById("txtHorasTrabjadas").value =  hora;
					  document.getElementById("txtFechaInicio").value =  finicio;
					  document.getElementById("txtFechaTermino").value =  ftermino;
					  document.getElementById("txtFechaCaigg").value =  fcaigg;
					  document.getElementById("txtCodigoEstado").value =  estadoAuditoria;

Esta sección contiene parte del código dato_ficha($codigo) cuyo parámetro es el código de la auditoria seleccionada
 
Documento XML

  if($result){
	header ("content-type: text/xml");
  echo "<?xml version=\"1.0\" encoding=\"UTF-8\"?>";
  echo "<root>";
 while($rs=mysqli_fetch_array($result)){
    echo "<auditoria>";
    echo "<codigo>".$rs["AUD_CODIGO"]."</codigo>";
    echo "<anno>".$rs["AUD_ANNO"]."</anno>";
    echo "<nombre>".$rs["NOMBRE"]."</nombre>";
    echo "<codEstamento>".$rs["AUD_ESTAMENTO"]."</codEstamento>";
    echo "<estamento>".$rs["REP_DESCRIPCION"]."</estamento>";
    echo "<objetivo>".$rs["OBJETIVO"]."</objetivo>";
    echo "<finicio>".$rs["FINICIO"]."</finicio>";
    echo "<ftermino>".$rs["FTERMINO"]."</ftermino>";
    echo "<fcaigg>".$rs["CAIGG"]."</fcaigg>";
    echo "<tipoAuditoria>".$rs["TIP_CODIGO"]."</tipoAuditoria>";
    echo "<estadoAuditoria>".$rs["EST_CODIGO"]."</estadoAuditoria>";
    echo "<hora>".$rs["AUD_HORAS"]."</hora>";
    echo "</auditoria>";  
}
 echo "</root>";
 }else{
   echo "VACIO";
 }

La función modificaPlanificacion() ubicada en el directorio de la aplicación js/planificacion.js escrita en el lenguaje javascript tiene por objetivo permitir la captura y procesamiento de los parámetros necesarios para modificar datos de la auditoria en el sistema. 

Estos son los parámetros necesarios para realizar la captura

  var nomAuditoria  = document.getElementById("txtNombreAuditoria").value.toUpperCase();
  var annoAuditoria = document.getElementById("cboAnnoAuditoria").value;
  var estamento     = document.getElementById("txtCodEstamento").value;
  var hora  = document.getElementById("txtHorasTrabjadas").value;
  var finicio = document.getElementById("txtFechaInicio").value;
  var ftermino = document.getElementById("txtFechaTermino").value;
  var fcaigg = document.getElementById("txtFechaCaigg").value;
  var objetivo = document.getElementById("txtObjetivo").value;
  var tipoAuditoria = document.getElementById("cboTipoAuditoria").value;
  var estadoAuditoria = document.getElementById("cboEstadoAuditoria").value;

Una vez realizada la captura del dato para modificar esta sección del código de la función modificarPlanificacion() se encarga de realizar la petición al servidor realizando la comunicación por medio de una página PHP, que contiene los parámetros necesarios para llamar al método escrito en PHP llamado update_planificacion () de la clase planificación.


var divPagina	= document.getElementById("contenidoPagina");
  divPagina.innerHTML="<br><br><center><img src='./img/load.gif'>  CARGANDO ...</center>";

  var objHttpXMLCargaDatos = new AJAXCrearObjeto();

  objHttpXMLCargaDatos.open("POST","./objeto/updatePlanificacion.php",true);
  
  objHttpXMLCargaDatos.setRequestHeader("Content-Type","application/x-www-form-urlencoded");

  objHttpXMLCargaDatos.send("codAuditoria="+codAuditoria+"&nomAuditoria="+nomAuditoria+"&annoAuditoria="+annoAuditoria+"&estamento="+estamento+"&objetivo="+objetivo+"&hora="+hora+"&finicio="+finicio+"&ftermino="+ftermino+"&fcaigg="+fcaigg+"&tipoAuditoria="+tipoAuditoria+"&estadoAuditoria="+estadoAuditoria+"&usuario="+usuario+"&daincar="+daincar);

VISUALIZACION DE LA AUDITORIA PLANIFICADA
La función encargada de generar el listado en la página es listaAuditoria('perfil')
 
La función escrita en PHP es get_auditoria($perfil) esta sección del código indica la forma de calcular los días restantes para el término de una auditoria planificada
La variable $perfil que actúa como parámetro almacena el valor de un numero entero que contiene el codigo del tipo de perfil del usuario.
  $fechaPasoTermino 		= explode("/",$fecha2);
   	$fechaFormatoTermino         = $fechaPasoTermino[2] . "-" . $fechaPasoTermino[1] . "-" . $fechaPasoTermino[0];
   	$f1=date("Y-m-d"); 
    $f2=$fechaFormatoTermino; 
    $diasTermino=(strtotime($f1)-strtotime($f2))/86400; 
    $diasTermino=abs($diasTermino);  
    $diasTermino=floor($diasTermino); 
    //echo $diasTermino."<br>";
    //echo $fecha3;
    //echo "<br>";
    //echo $diasTermino;
    if(strtotime($fechaFormatoTermino) < strtotime($fechaHoy)){
	    $diferencias="<b><font color='red'>".$diasTermino." Dia(s) pasada la fecha de termino de la auditoria."."</font></b>";
	}elseif(strtotime($fechaFormatoTermino) > strtotime($fechaHoy)){
		if($diasTermino <=15){
				$diferencias="<b><font color='orange'>".$diasTermino." Dia(s) restantes para el termino de la auditoria."."</font></b>";
		}else{
			$diferencias="<b><font color='green'>".$diasTermino." Dia(s) restantes para el termino de la auditoria."."</font></b>";
			}		
	}elseif(strtotime($fechaFormatoTermino) == strtotime($fechaHoy)){
		 $diferencias="<b><font color='red'>".$diasTermino." Dia(s) auditoria finalizada."."</font></b>";
	}
auditorDisponible(nombreObjeto)

if(objHttpXMLCargaDatos.responseText!= "VACIO"){
  	//alert(objHttpXMLCargaDatos.responseText);
  	    var xml 				= objHttpXMLCargaDatos.responseXML.documentElement;
	
				var codigo 			= "";
				var grado			= "";
				var nombre		= "";
			

				
				for(i=0;i<xml.getElementsByTagName("auditores").length;i++){
					//alert();
				
					codigo 			= xml.getElementsByTagName('codigo')[i].firstChild.data;
					grado 			= xml.getElementsByTagName('grado')[i].firstChild.data;
					nombre	= xml.getElementsByTagName('nombre')[i].firstChild.data;
					var auditor =  "AUD. " + nombre + " (" + grado + ")";

					var datosOpcion = new Option(auditor, codigo, "", "");
		      document.getElementById(nombreObjeto).options[i] = datosOpcion;
				
				}
		

supervisorDisponible(nombreObjeto)
  	//alert(objHttpXMLCargaDatos.responseText);
  	    var xml 				= objHttpXMLCargaDatos.responseXML.documentElement;
	
				var codigo 			= "";
				var grado			= "";
				var nombre		= "";

				
				for(i=0;i<xml.getElementsByTagName("supervisores").length;i++){
					//alert();
				
					codigo 			= xml.getElementsByTagName('codigo')[i].firstChild.data;
					grado 			= xml.getElementsByTagName('grado')[i].firstChild.data;
					nombre	= xml.getElementsByTagName('nombre')[i].firstChild.data;
					var auditor = "SUP. " + nombre + " (" + grado + ")";

					var datosOpcion = new Option(auditor, codigo, "", "");
		      document.getElementById(nombreObjeto).options[i] = datosOpcion;
				
				}
CREACION DEL EQUIPO AUDITOR
 

Función creaEquipo()
				var arrayAuditor	= new Array();
			var largoAuditor	= document.getElementById("animalesAsignados").length;
			for (i=0;i<largoAuditor;i++){
				arrayAuditor[arrayAuditor.length] = document.getElementById("animalesAsignados").options[i].value;
			}
				var arrayAuditorParametro 			= php_serialize(arrayAuditor);
				//alert(arrayAuditorParametro);
MODIFICACION DE EQUIPO AUDITOR
 
El proceso es similar a la creación del equipo auditor
equipoAsignado(nombreObjeto)
  if(objHttpXMLCargaDatos.responseText!= "VACIO"){
  	//alert(objHttpXMLCargaDatos.responseText);
  	    var xml 				= objHttpXMLCargaDatos.responseXML.documentElement;
	
				var codigoAuditoria = "";
				var codigo 			= "";
				var grado			= "";
				var nombre		= "";
				var cargo     = "";
				var codigoCargo     = "";

				
				for(i=0;i<xml.getElementsByTagName("equipo").length;i++){
					//alert();
				  codigoAuditoria 			= xml.getElementsByTagName('auditoria')[i].firstChild.data;
					codigo 			= xml.getElementsByTagName('codigo')[i].firstChild.data;
					grado 			= xml.getElementsByTagName('grado')[i].firstChild.data;
					nombre	= xml.getElementsByTagName('nombre')[i].firstChild.data;
					codigoCargo	= xml.getElementsByTagName('codigoCargo')[i].firstChild.data;
					cargo	= xml.getElementsByTagName('cargo')[i].firstChild.data;
					if(codigoCargo==50){
					var auditor = "SUP. " + nombre + " (" + grado + ")";
          }else{
          var auditor = "AUD. " + nombre + " (" + grado + ")";
          }
					var datosOpcion = new Option(auditor, codigo, "", "");
		      document.getElementById(nombreObjeto).options[i] = datosOpcion;
				
				}

FUNCIONES PARA ORDENAR

function ordenar(o) {
    var v=new Array();
    for (var i=0; i<o.options.length; i++) {
        v[v.length]=new Array(o[i].text,o[i].value);
    }
    v.sort(compara);
    for (var i=0; i<o.options.length; i++) {
        o[i]=new Option(v[i][0],v[i][1],false,false);
    }
}

function compara(a, b) {
    return (a[0]<b[0]?"-1":"1");
}

ASIGNAR Y QUITAR INTEGRANTES DEL EQUIPO AUDITOR
Solo se debe llamar a los objetos formularios y la función mover datos realiza internamente el proceso para mover los datos.

function asignarEquipo(){
	
	moverDatos('caballosDisponibles','animalesAsignados');
	moverDatos('perrosDisponibles','animalesAsignados');
	
	ordenar(document.getElementById('caballosDisponibles'));
	ordenar(document.getElementById('perrosDisponibles'));
	 
}

FUNCION QUE REALIZA PROCESO DE DESASIGNACION VALIDANDO SI ES UN AUDITOR O UN SUPERVISOR 

Esta funcionalidad tiene más complejidad siendo necesaria el uso de arreglos para que cada lista reciba la información correcta, siendo reutilizada de otra aplicación y cumpliendo a cabalidad el proceso antes señalado esta función escrita en javascript es desasignarAnimal() ubicada en js/planificación.js

function desasignarAnimal(){
	var cantidadAnimalesAsignados = document.getElementById("animalesAsignados").length;
	var animalesAsignados = document.getElementById("animalesAsignados");
	var moverAnimales = new Array;
		
	for (var i=0; i<cantidadAnimalesAsignados; i++){
		moverAnimales[i] = document.getElementById('animalesAsignados').options[i].text;
	}
	
	for (var i=0; i<moverAnimales.length; i++){
		
		var valorOption 	= moverAnimales[i];
		var letraInicial 	= valorOption.substring(0,1);
		var valorCodigo 	= valorOption;
		//alert(letraInicial);
		
		if (animalesAsignados.options[i].selected && letraInicial == "S") {
			moverDatos('animalesAsignados','caballosDisponibles');
			i = moverAnimales
		}
		else if (animalesAsignados.options[i].selected && letraInicial == "A") {
			moverDatos('animalesAsignados','perrosDisponibles');
			i = moverAnimales;
		}
	}
	ordenar(document.getElementById('caballosDisponibles'));
	ordenar(document.getElementById('perrosDisponibles'));
}
PROCESO DE INICIO DE SESION PLATAFORMA AUTENTIFICATIC
En directorio assets/js/main.js 
Este es el código que realiza el proceso para conectarse a la API Autentificatic a través de la librería axios.
Axios es un cliente HTTP basado en Promesas para Javascript, el cual puede ser utilizado tanto en tu aplicación Front-end, como en el Back-end con Nodejs. Utilizando Axios, es muy sencillo enviar peticiones a endpoints REST y realizar operaciones CRUD.
El portal AUTENTIFICATIC permite unificar la autenticación de los usuarios en las diversas plataformas Institucionales, logrando que un funcionario tenga una contraseña única para acceder a los sistemas, proporcionando un sistema de recuperación de contraseña a través de correo electrónico
Código JavaScript desarrollado con axios

//SECCIÓN DE AUTENTIFICATIC

//import axios from 'axios';

var access_token	= '';
var token_type 		= '';
var expires_at 		= '';

//primera llamada a autentificatic
	function iniciar_sesion(){
		//alert("entro1");
		var urlLogin = 'http://autentificaticapi.carabineros.cl/api/auth/login';
		axios.post(urlLogin, {
			headers: {
				'Accept': 'application/json',
				'Content-Type': 'application/x-www-form-urlencoded'
			},
			rut: 		document.getElementById("rut").value,
			password: 	document.getElementById("password").value	
		}).then(response => {
			//loguin correcto
			console.log(response.data);
			access_token = response.data.success.access_token;
			token_type   = response.data.success.token_type;
			expires_at	 = response.data.success.expires_at;
			//alert (expires_at);	
				
			// Guardar data al almacenamiento local actual
			localStorage.setItem("access_token", access_token);
			localStorage.setItem("token_type", token_type);
			localStorage.setItem("expires_at", expires_at);
				
			// limpio campos
			document.getElementById("rut").value = '';
			document.getElementById("password").value = '';
			
			
			/////////// ver porq me valida el token afuera y dentro no
			//validar_token();
			// Obtengo datos del usuario
			//obtener_datos_de_usuario();	
					
			
		}).catch(error => {
			//loguin incorrecto
			console.log(error.response.data);
			console.log(error.response.status);
			//alert ("incorrecto");
		});
        
      } 
      
 //devuelve datos relevantes del usuario logueado
	function obtener_datos_de_usuario(){
		var urlGetUser = 'http://autentificaticapi.carabineros.cl/api/auth/user';
		axios.get(urlGetUser, {	
		headers: {
			'Authorization': token_type+' '+access_token,
			'Accept': 'application/json',
			'Content-Type': 'application/x-www-form-urlencoded'
		}
		}).then(response => {
			console.log(response.data);	
			
			//declaro variables y las lleno con los datos obtenidos
			//fun_photo	= response.data.success.photo;
			//fun_codigo	= response.data.success.user.PEFBCOD;
			fun_codigo			= response.data.success.user.codigo_funcionario;		
			fun_rut				= response.data.success.user.rut;	
			fun_dotacion		= response.data.success.user.dotacion;
			expiration_psw		= response.data.success.user.password_expiration;
			primer_nombre		= response.data.success.user.primer_nombre;	
			apellido_paterno	= response.data.success.user.apellido_paterno;	
			apellido_materno	= response.data.success.user.apellido_materno;	
			//alert (fun_codigo);
			
			//validamos que el password esté vigente (dura 60 días)
			if (expiration_psw <= 0){
				var opcion = confirm("Su Password caducó, ¿desea ir a autentificatic y crear uno nuevo?");
				
				if (opcion == true) {
					window.location = "http://autentificatic.carabineros.cl/password/reset";
				}
			}else{				
				//redireccionamos si la validación está ok			
				window.location	= 'valida.php?fun_codigo='+fun_codigo; 
			}
			
		}).catch(error => {
			console.log(error.response.data.message);
		});
	}

      function validar_token(){
		//alert("access_tokens = " + localStorage.getItem("access_token"));
		  
		var urlGetUser = 'http://autentificaticapi.carabineros.cl/api/auth/validate-token';
		axios.get(urlGetUser, {	
		headers: {
			'Authorization': token_type+' '+access_token,
			'Accept': 'application/json',
			'Content-Type': 'application/x-www-form-urlencoded'
		}
		}).then(response => {
			console.log(response.data);	
		}).catch(error => {
			console.log(error.response.data.message);
		});
	}

	function validar_token(){
		//alert("access_tokens = " + localStorage.getItem("access_token"));
		  
		var urlGetUser = 'http://autentificaticapi.carabineros.cl/api/auth/validate-token';
		axios.get(urlGetUser, {	
		headers: {
			'Authorization': token_type+' '+access_token,
			'Accept': 'application/json',
			'Content-Type': 'application/x-www-form-urlencoded'
		}
		}).then(response => {
			console.log(response.data);	
		}).catch(error => {
			console.log(error.response.data.message);
		});
	}
	
function cerrar_sesion(){
		var urllogout= 'http://autentificaticapi.carabineros.cl/api/auth/logout';
		axios.get(urllogout, {	
		headers: {
			'Authorization': token_type+' '+access_token,
			'Accept': 'application/json'
		}
		}).then(response => {
			console.log(response.data.message);	
			window.location	= 'salir.php'; 
		}).catch(error => {
			console.log(error.response.data.message);
		});
	}


