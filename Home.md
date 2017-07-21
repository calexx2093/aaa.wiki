Tecnologias: Spring Boot, Spring MVC, Spring Cloud, JSTL, Base de Datos H2, Spring
Data, JPA, Javascript
El examen es práctico, te dan un proyecto maven ya configurado en el IDE Eclipse, el
proyecto esta hecho en Spring Boot.
Cosas que revisar:
 Ejecutar la clase MainAplication, donde esta el Spring Boot, revisar la consola que
todo levante bien. Tiene un Tomcat inscrustado como libreria, asi que al levantar el
aplicativo debe estar en el puerto 8080. Si la BD tambien esta levantada en ese
puerto, modifcar el puerto en el archivo configuration.properties, agregar la
linea server.port = 8090
 La pagina donde iniciara el aplicativo es welcome.jsp, agregarle esta linea:
<%@ taglib prefix="c"
uri="http://java.sun.com/jsp/jstl/core" %>
Preguntas:
1. Direccionar como pagina de inicio del aplicativo
localhost:8090/evaluacion/ (Enviar como parametro la fecha
del dia) y te dan boton que debe enlazar a otra pagina que
es localhost:8090/evaluacion/start
Solucion:
En la clase ViewController agrega @Controller y un
metodo que direccion a la vista.
---------------------------------------
@Controller
public class ViewController{
@RequestMapping("/")
public String evaluacion(ModelMap model){
//aqui busca la fecha del sistema y colocala en fecha
 model.addAttribute("fecha", "10/02/2016");
 return "welcome";
}
@RequestMapping("/start")
public String start(ModelMap model){
//aqui busca la fecha del sistema y colocala en fecha
 model.addAttribute("fecha", "10/02/2016");
 return "opciones"; // aqui coloca el nombre del otro JSP
}
En los JSPs, la forma de colocar en vista la variables es con ${fecha}, revisar
JSTL
Para enlazar el boton, buscar el Action del Form y agregar action="<c:url
value='/start/'
------------------------------
2. Un Servicio GET, para listar records.
En la clase, RestController agregar:
@RestController
public class RestController{
//Tienes que inyectar el Service
@RequestMapping(method = RequestMethod.GET, value="/api/records")
public Objeto listar() {
// Crear el objeto que devolveras, crear los atributos del Bean y mapearlos con JPA
(@Entity, @Id)que estaran enlazados a la BD
return Objeto
}
//Crear el Dao, DaoImpl, de donde sacaras los datos mapeados en los Beans.
3. Servicio POST para buscar por nombre y fecha.
Con lo realizado anteriormente, sobre el Dao contruir un Find de JPA que busque por
nombre y fecha. inyectar en el Service y eso inyectar en el COntroller.
A nivel de RestController crear otro metodo:
@RequestMapping(method = RequestMethod.POST, value="/api/records/{nombre}")
public Objeto buscar() {
// utilizando el metodo que creaste en el Service, devolver el objetos y objetos que se
encontraron
return Objeto
}
4. Servicio POST, agregar records a la tabla.
En el DAO, construir el add de JPA para ese objeto, inyectar en el Service, eso inyectar en
el controlador
@RequestMapping(method = RequestMethod.POST, value="/api/records/add")
public Objeto agregar(@RequestBody Objeto) {
// utilizando el metodo que creaste en el Service, llamarlo aqui para qu se ejecute
return Objeto
}
Para probar cada uno de esos servicios usarlos sobre POSTMAN:
localhost:8090/evaluacion/api/records GET
localhost:8090/evaluacion/api/add POST, enviarle el body
El properties, las direccion de BD esta en Spring Cloud, la direccion esta en el archivo
properties al cual debe enlazar.



-------------------

{"name": "", "teachname":"", "salary":""}