Para la creación de una aplicación Web se debe tener en cuenta que está dividida en dos componentes principales: Front-end y Back-end. Teniendo esto como premisa, deberíamos tener el Front-end creado y definido con base a las necesidades del aplicativo por completo. 
Para el caso que nos compete y como método didáctico, se ha definido un aplicativo utilizando una arquitectura por capas en su variante llamada MVC (Modelo – Vista – Controlador) y una base de datos creada con MariaDB. 

**Modelo relacional de la Base de datos:** a continuación, se ilustrará con una imagen el modelo relacional de la base de datos a utilizar. 
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/287fae7c-e0a0-480b-a094-3a336cebbd8d)

La base de datos a utilizar ha sido implementada en un motor de base de datos MariaDB con el nombre de ventas, en donde se han creado cuatro tablas con la siguiente estructura(_**tbl_cliente**_): 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/6ec50cdb-06d5-448a-9f2f-79d07e7ac9ab)


_Índices tbl_cliente_
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/34a8e174-e6bb-4b8e-8ff2-c718d1e40559)

**tbl_detalle_factura**
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/89c1eb92-2ce9-49ff-b2d8-19a758991b92)

_Indices tbl_detalle_factura_
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/7f16474e-8b57-4a19-bac9-38731ca208e0)

**tbl_factura** 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/158ed8d6-e841-48ee-86cf-d348c1995df1)

_Indices tbl_factura_
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/bec746b4-bde5-46d5-ae5f-576e7fe9ad99)

**tbl_producto**
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/f7d62918-01c1-4fc6-9355-4172fe502c38)

_Indices tbl_producto_
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/690c4a7d-6797-42c3-ba9b-42bff9dfb912)<br>
Si se desea, se puede crear una tabla para el control de usuarios y el acceso al sistema

**tbl_usuarios**
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/6fd3d26d-f19a-4d60-8b48-66e303eaca1a)

_Indices tbl_usuarios_
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/1a1fb64c-121f-4c15-a7be-9e627d4e7fd5)

# CREACIÓN DEL PROYECTO EN APACHE NETBEANS 

Nuevo Proyecto: para crear el proyecto Web en Apache Netbeans utilizando el lenguaje de programación Java, se debe proceder de la misma manera al crear una aplicación de escritorio. Se debe seleccionar la opción «New Project» del menú «File» o de la barra de herramientas. Posteriormente, se selecciona «Java with Maven» en «Categories» y, al mismo tiempo, la opción «Web Aplication» en «Projects». 

![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/748fc2ea-00db-47f2-acbe-7a100dd11ea9)

Una vez seleccionado, se presiona el botón «Next» para que aparezca la opción para escribir el nombre del proyecto, que para este ejercicio será Ejercicio1_servlet. La localización se puede dejar como la que aparece por defecto. Después se oprime en «Next».

![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/96a42755-ee06-46ad-b0d2-155c6350d522)
 
Para terminar, se selecciona el servidor que se desea para el proyecto Web, en este caso Apache TomCat, pero también se puede seleccionar Glassfish, pero se debe configurar antes de utilizarlo.

![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/bd3a12a0-6736-4741-ac26-0566787a6ce9)

## Adicionar Librería para MySql
Como se ha realizado en otros proyectos, con Apache Netbeans es necesario adicionar la librería correspondiente al motor de base de datos. Para este caso, como se utilizará MariaDB, se puede utilizar el mismo controlador que para MySql. Se selecciona con clic derecho la carpeta de «Libreries» de la ventana «Projects» y se entra a «Add Library». 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/9405a2f4-699e-4710-97df-2e591b261e7a)

Aquí aparecerá una ventana donde están todos los controladores de librerías que tenga el IDE. Se selecciona MySQLDriver o el correspondiente según la versión del IDE. Si se desea utilizar otra base de datos, se debe buscar y agregar el controlador correspondiente para poder ser utilizado (ej. PostgreSQL, SqlServer, etc.). 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/c0799b76-70ce-4989-a5e8-c064d1737d67)

Así debe quedar la carpeta Libraries después de agregar el controlador de MySQLDriver. La versión puede cambiar de la 8.0.28.jar que aparece en la siguiente figura. 

![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/538e0ddc-8c10-475c-b405-1c794e22aa2a)

## Arquitectura en Capas MVC:
Es el momento de crear las capas para el proyecto de acuerdo con la arquitectura seleccionada. Para este caso, se decidió con el MVC, ya que, es el más sencillo y conocido por la mayoría de los programadores.  

Se crearán dos de las capas básicas como son la capa Modelo y la capa Controlador en el SourcePackeges del proyecto y la capa Vistas en la opción Web Pages (se detallará más adelante). Adicionalmente, en source Packages se agregarán las capas Config (configuraciones generales y clase para la conexión de la base de datos), la capa Interfaces (más adelante se explicará su funcionamiento) y una capa llamada ModeloDAO donde se colocarán todas las opciones para el CRUD (Create, Read, Update y Delete) de la conexión a la base de datos. 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/a61ea234-65df-4620-b3d8-80c91d38ad49)

## Conexión a la Base de datos: 
Es el momento de empezar con el código. Inicialmente, se debe crear un archivo para la clase que servirá en la conexión de la base de datos. Se llamará ClaseConexion.java.
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/fdfb65e1-abb8-4ea3-a2bb-bd3ae62ef56b)

Una vez creada, se digitará el siguiente código que esta comentado para poderlo entender.

`   

    package Modelo; 
    public class ClaseProducto { 
    //Atributos de la clase 
    private String codigo; 
    private String nombre; 
    private Double valor; 
    private int stock; 
 

    //Constructor vacio 
    public ClaseProducto() { 
    } 
 
    //Constructor con todos los atributos 
    public ClaseProducto(String codigo, String nombre, Double valor, int stock) { 
        this.codigo = codigo; 
        this.nombre = nombre; 
        this.valor = valor; 
        this.stock = stock; 
    } 
 
    //Metodos get y set para todos los atributos 
    public String getCodigo() { 
        return codigo; 
    } 
 
    public void setCodigo(String codigo) { 
        this.codigo = codigo; 
    } 
 
    public String getNombre() { 
        return nombre; 
    } 
 
    public void setNombre(String nombre) { 
        this.nombre = nombre; 
    } 
 
    public Double getValor() { 
        return valor; 
    } 
 
    public void setValor(Double valor) { 
        this.valor = valor; 
    } 
 
    public int getStock() { 
        return stock; 
    } 
 
    public void setStock(int stock) { 
        this.stock = stock; 
    } } 
 
             `

Para completar el proceso es necesario crear cada uno de los archivos para cada tabla. 

## Interface: 

la interface es sintácticamente similar a una clase abstracta, en la que se puede especificar uno o más métodos que no tienen cuerpo ( {} ). Esos métodos deben ser implementados por una clase en la capa ModeloDAO para que se definan sus acciones. En esta capa solo se definen los métodos listarProducto, list, adicionar, editar y eliminar.  

Ahora, en la ventana Project, específicamente en la capa Interfaces, se adiciona la clase Inteface pero, posiblemente, no se vea en el menú New ya que no ha sido utilizada. Para este caso, seleccionamos Other y saldrá una ventana auxiliar. 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/5f2498ae-601c-4a54-8c54-cf482b60fc16)

En la ventana auxiliar «New File» en «Filter» digitamos interface y en «File Types» se podrá seleccionar Java Interface. 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/fcbe3d1e-c34f-42ff-9efc-950cb16e6f28)

Se crea la interface con el nombre CRUD.java 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/a7178e1d-5c34-4d81-b36e-c8df40bf67ed)

Posteriormente, se digitará el siguiente código que ya está comentado para su explicación.

`

    package Interfaces. 
    import Modelo.ClaseProducto; 
    import java.util.List; 
 
    public interface CRUD { 
    public List listarProducto(); 
    public ClaseProducto list(String cod); 
    public boolean adicionar(ClaseProducto prod); 
    public boolean editar(ClaseProducto prod); 
    public boolean eliminar (String cod); 
    } 


`

## ModeloDAO Clase Producto DAO: 
Aquí es donde se crean los objetos de bases de datos (DAO) que permitirán la conexión con la base de datos y tendrán una relación con las clases del Modelo. 

Se debe crear un ModeloDAO por cada tabla o clase del modelo anterior. A continuación, se verá el correspondiente a productos y el archivo se llamará ClaseProductoDAO.java.

`
     
    //ClaseProductoDAO 
     

    package ModeloDAO; 
    //Heredamos los métodos de la interfaz 
    import Config.ClaseConexion; 
    import Interfaces.CRUD; 
    import Modelo.ClaseProducto; 
    import java.sql.*; 
    import java.util.ArrayList; 
    import java.util.List; 
     
    //Al agregar implements CRUD trae los nombres de los métodos que al ser colocado se creara los métodos el solo 
    public class ClaseProductoDAO implements CRUD {  
     
    ClaseConexion cn=new ClaseConexion(); //Se crea el objeto cn de tipo ClaseConexion 
    Connection con=null; //Se crea una variable para la conexion 
    PreparedStatement ps=null; //Variable para la preparación de recolección de datos 
    ResultSet rs=null; // Variable para el albergar los resultados de la conexion 
    ClaseProducto p=new ClaseProducto(); // Objeto p de tipo ClaseProducto 
     
    //Método listarProducto para la vista listar 
    @Override 
    public List listarProducto() { 
        ArrayList<ClaseProducto>list=new ArrayList(); 
        String sql="select * from tbl_producto"; 
        try { 
            con=cn.getConnection(); 
            ps=con.prepareStatement(sql); 
            rs=ps.executeQuery(); 
            while(rs.next()){ 
                ClaseProducto prod=new ClaseProducto(); 
                prod.setCodigo(rs.getString("codigo")); 
                prod.setNombre(rs.getString("nombre")); 
                prod.setValor(rs.getDouble("valor")); 
                prod.setStock(rs.getInt("stock")); 
                list.add(prod); 
            } 
        } catch (Exception e) { 
            System.err.println("Error. "+e); 
        } 
        return list; 
    } 
 
    //Método list para la consulta de datos de la tabla producto 
    @Override 
    public ClaseProducto list(String cod) { 
        String sql="select * from tbl_producto where codigo="+cod; 
        try { 
            con=cn.getConnection(); 
            ps=con.prepareStatement(sql); 
            rs=ps.executeQuery(); 
            while(rs.next()){ 
                p.setCodigo(rs.getString("codigo")); 
                p.setNombre(rs.getString("nombre")); 
                p.setValor(rs.getDouble("valor")); 
                p.setStock(rs.getInt("stock")); 
            } 
        } catch (Exception e) { 
            System.err.println("Error. "+e); 
        } 
        return p; 
    } 
 
    //Método adicionar para agregar un registro a productos. Recibe de parámetro un objeto ClaseProducto 
    @Override 
    public boolean adicionar(ClaseProducto prod) { 
        String sql="INSERT INTO tbl_producto(codigo,nombre,valor,stock) VALUES ('"+prod.getCodigo()+"','" 
                +prod.getNombre()+"',"+prod.getValor()+","+prod.getStock()+")"; 
        try { 
            con=cn.getConnection(); 
            ps=con.prepareStatement(sql); 
            ps.executeUpdate(); 
        } catch (Exception e) { 
            System.err.println("Error. "+e); 
        } 
        return false; 
    } 
 
    //Método editar para actualizar un registro en productos. Recibe de parámetro un objeto tipo ClaseProducto 
    @Override 
    public boolean editar(ClaseProducto prod) { 
        String sql="UPDATE tbl_producto SET nombre='"+prod.getNombre()+"',valor="+ 
                prod.getValor()+",stock="+prod.getStock()+" WHERE codigo='"+prod.getCodigo()+"'"; 
        try { 
            con=cn.getConnection(); 
            ps=con.prepareStatement(sql); 
            ps.executeUpdate(); 
        } catch (Exception e) { 
            System.err.println("Error. "+e); 
        } 
        return false; 
    } 
 
    //Método eliminar para borrar un registro en productos. Recibe de parámetro un String para el código 
    @Override 
    public boolean eliminar(String cod) { 
        String sql="DELETE FROM tbl_producto WHERE codigo='"+cod+"'"; 
        try { 
            con=cn.getConnection(); 
            ps=con.prepareStatement(sql); 
            ps.executeUpdate(); 
        } catch (Exception e) { 
            System.err.println("Error. "+e); 
        } 
        return false; 
    } 
     
    } 
`

## Controlador Servlet: 

El controlador recibe los eventos de entrada de la aplicación (un clic, un cambio en un campo de texto, etc.). Contiene una serie de reglas de gestión de eventos, del tipo "SI Evento Z, entonces Acción W". Estas acciones suponen peticiones al modelo o a las vistas. 

Los «servlets» son programas Java que utilizan la interfaz de programación de aplicaciones (API) de servlet Java. Estos programas, que se ejecutan en un servidor web habilitado para Java, amplían las funciones de un servidor web, de forma similar a como se ejecutan applets en un navegador, y amplían las funciones de un navegador. 

Para este caso, el servlet servirá como el controlador de la aplicación, ya que, se ejecutará cada vez que se acceda a un botón submit de un formulario, a un hipervínculo (etiqueta a de html) o un objeto button. 

Para más información sobre este está API, consultar la documentación oficial de Java Oracle o en la documentación de IBM [Servlets - Documentación de IBM](https://www.ibm.com/docs/es/was-nd/9.0.5?topic=applications-servlets) (https://www.ibm.com/docs/es/was-nd/9.0.5?topic=applications-servlets). 

Para crear el controlador se debe dar clic en la capa «Controlador del modelo», «New» y, posteriormente, seleccionar Servlet. El archivo tendrá el nombre de Controlador.java y se debe crear uno por cada tabla de la base de datos o simplificarlo utilizando el comando «Switch», dando a cada caso el nombre de una tabla y enviar por link de la vista el nombre adecuado.
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/1bf9a40a-4182-4e0b-80e1-bdd2d1b1c782)

Cuando se crea la clase servlet se verá como la siguiente imagen: 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/e4733f0d-c7c2-4ca3-a227-981401918c64)

Si se observa, en la línea 41 pasa a la línea 79. En ese sitio aparece «HttpServlet methods». Se debe desplegar y se verán los métodos correspondientes a esta API.
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/3c445486-89c5-4157-8b1f-68870a5030bc)

El método que se trabajará es doGet, como está seleccionado en la imagen anterior. Ahora, veamos el código correspondiente que tiene los comentarios que explican las funciones relevantes. 

`

    package Controlador; 
    //Importar las clases correspondientes a la tabla a trabajar 
    import Modelo.ClaseProducto; 
    import ModeloDAO.ClaseProductoDAO; 
    //Método importar las librerías para las excepciones y el servlet 
    import java.io.IOException; 
    import java.io.PrintWriter; 
    import javax.servlet.RequestDispatcher; 
    import javax.servlet.ServletException; 
    import javax.servlet.http.HttpServlet; 
    import javax.servlet.http.HttpServletRequest; 
    import javax.servlet.http.HttpServletResponse; 
    public class Controlador extends HttpServlet { 
    //Variables para rutas relativas 
    String listar="Vistas/ListarProducto.jsp"; 
    String adicionar="Vistas/NuevoProducto.jsp"; 
    String editar="Vistas/EditarProducto.jsp"; 
    //Objetos para claseProducto y claseProductoDAO 
    ClaseProducto p=new ClaseProducto(); 
    ClaseProductoDAO pDAO=new ClaseProductoDAO(); 
     
    protected void processRequest(HttpServletRequest request, HttpServletResponse response) 
            throws ServletException, IOException { 
        response.setContentType("text/html;charset=UTF-8"); 
        try (PrintWriter out = response.getWriter()) { 
            /* TODO output your page here. You may use following sample code. */ 
            out.println("<!DOCTYPE html>"); 
            out.println("<html>"); 
            out.println("<head>"); 
            out.println("<title>Servlet Controlador</title>");             
            out.println("</head>"); 
            out.println("<body>"); 
            out.println("<h1>Servlet Controlador at " + request.getContextPath() + "</h1>"); 
            out.println("</body>"); 
            out.println("</html>"); 
        } 
    } 
 
    //Método doGet relacionado con el método get del formulario de las vistas para productos 
    @Override 
    protected void doGet(HttpServletRequest request, HttpServletResponse response) 
            throws ServletException, IOException { 
        //Iniciar variable para seleccionar la ruta relativa para acceder a otro sitio 
        String acceso=""; 
        //Iniciar variable para la acción que proviene de una vista y saber que trabajo realizar 
        String action=request.getParameter("accion"); 
 
        //Esta sección del código es la encargada de trabajar las acciones del controlador. Es el núcleo del proceso 
        if (action.equalsIgnoreCase("listarProducto")) { //Si la variable action contiene listarProducto 
            acceso=listar; //La variable acceso se le asigna la ruta correspondiente a listar 
        }else if (action.equalsIgnoreCase("nuevo")) { 
            acceso=adicionar; //La variable acceso se le asigna la ruta correspondiente nuevo registro 
        }else if (action.equalsIgnoreCase("Agregar")) { 
             // Aquí se le asigna a cada atributo del objeto p (tabla producto) los valores que llegan como parámetro 
             // de la vista que lo llamo 
             // request paramero del método que trae la información del formulario o el link que llamo al control 
            String cod=request.getParameter("txtCod"); // getParameter asigna un valor del parámetro enviado 
            String nom=request.getParameter("txtNom"); 
            Double vlr=Double.parseDouble(request.getParameter("txtVlr")); 
            int stock=Integer.parseInt(request.getParameter("txtStock")); 
             // OJO AQUÍ SE DEBE COLOCAR LAS VALIDACIONES DE DATOS QUE CORRESPONDAN DENTRO DEL BACK-END 
            p.setCodigo(cod); 
            p.setNombre(nom); 
            p.setValor(vlr); 
            p.setStock(stock); 
            pDAO.adicionar(p); // se ejecuta el método adicionar de modeloDAO claseProductoDAO 
            acceso=listar; //La variable acceso se le asigna la ruta correspondiente a listar 
        }else if (action.equalsIgnoreCase("editar")) { 
             // setAttribute asigna a request un valor proveniente del mismo request con nombre codprod para enviar 
            request.setAttribute("codprod",request.getParameter("cod"));  
            acceso=editar; //La variable acceso se le asigna la ruta correspondiente a editar 
        }else if (action.equalsIgnoreCase("Actualizar")) { 
            String cod=request.getParameter("txtCod"); 
            String nom=request.getParameter("txtNom"); 
            Double vlr=Double.parseDouble(request.getParameter("txtVlr")); 
            int stock=Integer.parseInt(request.getParameter("txtStock")); 
             // OJO AQUÍ SE DEBE COLOCAR LAS VALIDACIONES DE DATOS QUE CORRESPONDAN DENTRO DEL BACK-END 
            p.setCodigo(cod); 
            p.setNombre(nom); 
            p.setValor(vlr); 
            p.setStock(stock); 
            pDAO.editar(p); // se ejecuta el método editar de modeloDAO claseProductoDAO 
            acceso=listar; //La variable acceso se le asigna la ruta correspondiente a listar 
 
        }else if (action.equalsIgnoreCase("Eliminar")) { 
            String cod=request.getParameter("cod"); 
            p.setCodigo(cod); 
            pDAO.eliminar(cod); // se ejecuta el método eliminar de modeloDAO claseProductoDAO 
            acceso=listar; //La variable acceso se le asigna la ruta correspondiente a listar 
        } 
        // se le asigna a la variable vista la dirección que tiene la variable acceso para llamar la vista correspondiente 
        RequestDispatcher vista=request.getRequestDispatcher(acceso);  
        // se llama la vista correspondiente enviando los parámetros del objeto request 
        vista.forward(request, response); 
    } 
 
    @Override 
    protected void doPost(HttpServletRequest request, HttpServletResponse response) 
            throws ServletException, IOException { 
        processRequest(request, response); 
    } 
 
    @Override 
    public String getServletInfo() { 
        return "Short description"; 
    }// </editor-fold> 
    } 
`

## Modelo en Netbeans: 
A continuación, se verá cómo debe quedar todo el modelo en capas de la aplicación, teniendo en cuenta solo la tabla productos. 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/9ba0911a-76dd-42ef-9135-a26a4b36cd2f)

## Vistas: 
Esta capa está encargada de recibir datos del modelo y los muestra al usuario, al igual que tienen un registro de su controlador asociado (normalmente porque además lo instala). Cada una de las vistas internas en esta capa pueden dar el servicio de actualización, para que sea invocado por el controlador o por el modelo (cuando es un modelo activo que informa de los cambios en los datos producidos por otros agentes). Para el caso del presente proceso, podemos decir que, es donde se deben ubicar todos los componentes del Front-end del proyecto. 

La capa de vistas de este proyecto está inmersa en la capa «Web Pages» generada automáticamente por el proyecto de NetBeans y contiene, para este caso, las vistas de Editar, listar y Nuevo producto. El archivo Index.jsp se encuentra externo a esta capa debido a que, debe quedar como el inicio del proyecto, una vez se genere el mismo como aplicación Web y sea subida al servidor para su puesta en producción. 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/6529a960-233e-4838-9e67-424b19d76dd4)

Cada una de las vistas han sido construidas con html5, css de Bootstrap y lenguaje de expresión para jsp. 

## Vista Listado Productos: 
la primera de las vistas del proyecto es la vista que permite ver el listado de registro de la tabla productos y tiene un archivo con el nombre de ListarProducto.jsp (jsp es Java Server Pages).  

A continuación, se presenta el código correspondiente con comentarios para su explicación. 

`
         
        
        <%@page import="java.util.Iterator"%> 
        <%@page import="java.util.List"%> 
        <!-- Lenguaje de expresión  donde importamos las clases del modelo clase producto y producto DAO --> 
        <%@page import="Modelo.ClaseProducto"%> 
        <%@page import="ModeloDAO.ClaseProductoDAO"%> 
        <!-- Lenguaje de expresión  donde se define la codificación UTF-8 para la pagina --> 
        <%@page contentType="text/html" pageEncoding="UTF-8"%> 
        <!DOCTYPE html> 
        <html> 
        <head> 
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8"> 
         
        <link href="css/bootstrap.css" rel="stylesheet" type="text/css"/> 
        <title>Lista Productos</title> 
    </head> 
    <body> 
        <div> 
           <ul class="nav"> 
                <li class="nav-item"> 
                <!--Link para llamar al controlador y enviar la acción correspondiente y ejecutar la lista de productos --> 
                  <a class="nav-link active" href="Controlador?accion=listarProducto">Productos</a> 
                </li> 
                <li class="nav-item"> 
                  <a class="nav-link" href="#">Clientes</a> <!--Link vista cliente no definido --> 
                </li> 
                <li class="nav-item"> 
                  <a class="nav-link" href="#">Facturacion</a> <!--Link vista facturación no definido --> 
                </li> 
                <li class="nav-item"> 
                  <a class="nav-link" href="#" tabindex="-1" aria-disabled="true">Informes</a> <!--Link vista informes no definido --> 
                </li> 
            </ul>  
        </div> 
        <div class="container"> 
            <h2>Listado de Productos</h2> 
            <!--Link para llamar al controlador y enviar la acción de llamada de la vista de nuevo producto --> 
            <a class="btn btn-success" href="Controlador?accion=nuevo">Agregar Nuevo</a> 
            <br> 
            <br> 
            <!--Tabla para listado de todos los registros de la tabla productos --> 
            <table class="table table-bordered"> 
                <thead> 
                    <tr> 
                        <th class="text-center">Nombre</th> 
                        <th class="text-center">Valor</th> 
                        <th class="text-center">Stock</th> 
                        <th class="text-center">Acciones</th> 
                    </tr> 
                </thead> 
                <!-- Inicio proceso listar--> 
                <!-- Lenguaje de expresión para crear y llenar el objeto dao para mostrar con ciclo cada registro  --> 
                <% 
                    ClaseProductoDAO dao=new ClaseProductoDAO(); 
                    List<ClaseProducto>list=dao.listarProducto(); 
                    Iterator<ClaseProducto>iter=list.iterator(); 
                    ClaseProducto prod=null; 
                    while(iter.hasNext()){ 
                        prod=iter.next(); 
                %> 
                <tbody> 
                    <tr> 
                        <!-- Lenguaje de expresión.  Get para atributos objeto prod de la clase producto--> 
                        <td class="text-center"><%=prod.getCodigo()%></td> 
                        <td class="text-center"><%=prod.getNombre()%></td> 
                        <td class="text-center"><%=prod.getValor()%></td> 
                        <td class="text-center"><%=prod.getStock()%></td> 
                        <td> 
                        <!—Link para llamar al controlador y enviar la acción editar con .  --> 
                        <!-- Lenguaje de expresión.  El código del producto a editar--> 
                            <a class="btn btn-warning" href="Controlador?accion=editar&cod=<%=prod.getCodigo()%>">Editar</a> 
                        <!—Link para llamar al controlador y enviar la acción eliminar con .  --> 
                        <!-- Lenguaje de expresión.  El código del producto a editar--> 
                            <a class="btn btn-danger" href="Controlador?accion=eliminar&cod=<%=prod.getCodigo()%>">Eliminar</a> 
                        </td> 
                    </tr> 
                    <% 
                        } 
                    %> 
                <!-- Lenguaje de expresión Fin proceso listar --> 
                </tbody> 
            </table> 
        </div> 
                 
    </body> 
</html> 
`

Vista resultante con framework boostrap
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/0e0b422f-cf59-471a-b1fc-7d1ee2579585)


## Vista Agregar nuevo Producto: 

la segunda de las vistas del proyecto es la que permite agregar un nuevo registro a la tabla productos y tiene un archivo con el nombre de NuevoProducto.jsp. A continuación, se presenta el código correspondiente con comentarios para su explicación. 

`
    <!-- Lenguaje de expresión donde se define la codificación UTF-8 para la página --> 
    <%@page contentType="text/html" pageEncoding="UTF-8"%> 
    <!DOCTYPE html> 
    <html> 
    <head> 
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8"> 
        <link href="css/bootstrap.css" rel="stylesheet" type="text/css"/> 
        <title>Agregar Producto</title> 
    </head> 
    <body> 
        <div> 
           <ul class="nav"> 
                <li class="nav-item"> 
                <!--Link para llamar al controlador y enviar la acción correspondiente y ejecutar la lista de productos --> 
                  <a class="nav-link active" href="Controlador?accion=listarProducto">Productos</a> 
                </li> 
                <li class="nav-item"> 
                  <a class="nav-link" href="#">Clientes</a> <!--Link vista cliente no definido --> 
                </li> 
                <li class="nav-item"> 
                  <a class="nav-link" href="#">Facturacion</a> <!--Link vista facturación no definido --> 
                </li> 
                <li class="nav-item"> 
                  <a class="nav-link" href="#" tabindex="-1" aria-disabled="true">Informes</a> <!--Link vista informes no definido --> 
                </li> 
            </ul>  
        </div> 
        <div class="container"> 
            <div class="col-lg-6"> 
                <br> 
                <h2 align="center">Agregar Nuevo Producto</h2> 
                <br> 
                <!-- Formulario con acción orientada al Controlador, pero sin asignar method  --> 
                <!-- Por defecto el método es get  --> 
                <form action="Controlador"> 
                    <table class="table table-bordered"> 
                        <tr> 
                            <td><label>Codigo: </label></td> 
                            <td><input class="form-control" type="text" name="txtCod"></td> 
                        </tr> 
                        <tr> 
                            <td><label>Nombre: </label></td> 
                            <td><input class="form-control" type="text" name="txtNom"></td> 
                        </tr> 
                        <tr> 
                            <td><label>Valor: </label></td> 
                            <td><input class="form-control" type="text" name="txtVlr"></td> 
                        </tr> 
                        <tr> 
                            <td><label>Stock: </label></td> 
                            <td><input class="form-control" type="text" name="txtStock"></td> 
                        </tr> 
                        <tr> 
                            <th colspan="2"> 
                                <!--Accion submit al controlador método get del formulario con acción agregar nuevo registro --> 
                                <input class="btn btn-primary" type="submit" name="accion" value="Agregar"> 
                                <!--Link para llamar al controlador y enviar la acción de llamada de la vista de Listar producto --> 
                                <a class="btn btn-dark" href="Controlador?accion=listarProducto">Cancelar</a> 
                            </th> 
                        </tr> 
                    </table> 
                </form> 
            </div> 
        </div> 
    </body> 
</html> 
`
Vista resultante con framework boostrap. 
<br>
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/888c6414-315e-45a3-b24a-9046329bca45)

Vista Editar Producto: tercera y última vista del Front-end que permite editar un registro de la tabla productos y tiene un archivo con el nombre de EditarProducto.jsp. 

Veamos el código que le corresponde a esta vista. La explicación está en los comentarios. 
`
    <!-- Lenguaje de expresión donde importamos las clases del modelo clase producto y producto DAO --> 
    <%@page import="Modelo.ClaseProducto"%> 
    <%@page import="ModeloDAO.ClaseProductoDAO"%> 
    <!-- Lenguaje de expresión donde se define la codificación UTF-8 para la página --> 
    <%@page contentType="text/html" pageEncoding="UTF-8"%> 
    <!DOCTYPE html> 
    <html> 
    <head> 
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8"> 
        <link href="css/bootstrap.css" rel="stylesheet" type="text/css"/> 
        <title>Editar Producto</title> 
    </head> 
    <body> 
        <div> 
           <ul class="nav"> 
                <li class="nav-item"> 
                <!--Link para llamar al controlador y enviar la acción correspondiente y ejecutar la lista de productos --> 
                  <a class="nav-link active" href="Controlador?accion=listarProducto">Productos</a> 
                </li> 
                <li class="nav-item"> 
                  <a class="nav-link" href="#">Clientes</a> <!--Link vista cliente no definido --> 
                </li> 
                <li class="nav-item"> 
                  <a class="nav-link" href="#">Facturacion</a> <!--Link vista facturación no definido --> 
                </li> 
                <li class="nav-item"> 
                  <a class="nav-link" href="#" tabindex="-1" aria-disabled="true">Informes</a> <!--Link vista informes no definido --> 
                </li> 
            </ul>  
        </div> 
        <div class="container"> 
            <div class="col-lg-6"> 
                <br> 
                <!-- Inicio proceso list para buscar el producto específico a editar--> 
                <!-- Lenguaje de expresión para buscar el registro para colocar datos en formulario  --> 
               <% 
                    ClaseProductoDAO dao=new ClaseProductoDAO(); 
                    String codigo=(String)request.getAttribute("codprod"); 
                    ClaseProducto p=(ClaseProducto)dao.list(codigo); 
                %> 
                <!-- Lenguaje de expresión Fin proceso list --> 
                <h2 align="center">Editar Producto</h2> 
                <br> 
                <form action="Controlador"> 
                    <table class="table table-bordered"> 
                        <tr> 
                            <td><label>Codigo: </label></td> 
                            <!-- Lenguaje de expresión. value="<%=p.getxxxxx()%>" para colocar datos buscados --> 
                            <td><input class="form-control" type="text" name="txtCod" value="<%=p.getCodigo()%>" readonly="readonly"></td> 
                        </tr> 
                        <tr> 
                            <td><label>Nombre: </label></td> 
                            <td><input class="form-control" type="text" name="txtNom" value="<%=p.getNombre()%>"></td> 
                        </tr> 
                        <tr> 
                            <td><label>Valor: </label></td> 
                            <td><input class="form-control" type="text" name="txtVlr" value="<%=p.getValor()%>"></td> 
                        </tr> 
                        <tr> 
                            <td><label>Stock: </label></td> 
                            <td><input class="form-control" type="text" name="txtStock" value="<%=p.getStock()%>"></td> 
                        </tr> 
                        <tr> 
                            <th colspan="2"> 
                                <!--Accion submit al controlador metodo get del formulario con acción actualizar registro --> 
                                <input class="btn btn-primary" type="submit" name="accion" value="Actualizar"> 
                                <!--Link para llamar al controlador y enviar la acción de llamada de la vista de Listar producto --> 
                                <a class="btn btn-dark" href="Controlador?accion=listarProducto">Cancelar</a> 
                            </th> 
                        </tr> 
                    </table> 
                </form>  
            </div> 
        </div> 
    </body> 
    </html> 
`


Vista resultante con framework boostrap. 
![image](https://github.com/SoftwareUcompensar/Curso-Backend/assets/138696173/10ffd852-3542-4001-91cd-a4db83c85125)



















