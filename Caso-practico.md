Para desarrollar el caso práctico usare Spring Cloud Netflix, que es además Amazon la plataforma con mayor madures para el desarrollo de microservicios, iniciare con el caso de mínimo esfuerzo usando únicamente Spring Boot. 

**Spring Boot:** es parte de las herramientas de la suite Spring que permite la creación rápida de aplicaciones Stand Alone. Proporciona dos tipos de contenedores Tomcat y Jetty, no requieren despliegues WAR ni realiza ningún tipo de generación automática de código.
Existen otras alternativas como WSO2 Microservices Server, Consul, Netflix, 

**Ejemplo básico: ** 

En este ejemplo se expone un servicio RestFull que responde a un llamado con el mensaje “hello world” cuando se invoca la ruta por omisión “/”. Las anotación @Controller significa que la clase usara la implementación Spring del patrón MVC, la anotación @RequestMapping permite definir la ruta por la cual se invocara este servicio, la anotación @ResponseBody define el tipo y la respuesta del método home, que es el que recibe las llamadas a la ruta por omisión “/”.
 
Finalmente el método main se comporta tal cual una aplicación StandAlone de Java, sin embargo al iniciar corre también el contenedor (tomcat o jetty) y la aplicación REST con el patrón MVC automáticamente, no se requiere descargar o inicializar ningún otro componente.

Configuración con maven:


    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>1.3.0.RELEASE</version>
    </parent>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

La clase `hello/SampleController.java`



    package hello;

    import org.springframework.boot.*;
    import org.springframework.boot.autoconfigure.*;
    import org.springframework.stereotype.*;
    import org.springframework.web.bind.annotation.*;

    @Controller
    @EnableAutoConfiguration
    public class SampleController {
        @RequestMapping("/")
        @ResponseBody
        String home() {
            return "Hello World!";
        }
        public static void main(String[] args) throws Exception {
            SpringApplication.run(SampleController.class, args);
        }
    }