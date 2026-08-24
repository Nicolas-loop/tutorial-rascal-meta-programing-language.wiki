**Este archivo es el que se encarga de configurar el entorno de Rascal.**

Los archivos pom son ampliamente usados en proyectos de java que usan las herramientas de Apache Maven (Recuerde que Rascal esta basado en java). Como tal, el archivo contiene información esencial sobre el proyecto y sus dependencias. En nuestro caso nos interesa principalmente, el manejo de dependencias.

```xml
<dependencies>
    <dependency>
      <groupId>org.rascalmpl</groupId>
      <artifactId>rascal</artifactId>
      <version>0.40.17</version>
    </dependency>
    <dependency>  
        <groupId>org.rascalmpl</groupId>
        <artifactId>rascal-lsp</artifactId>
        <version>2.21.0-2</version>
    </dependency>
    <dependency>  
      <groupId>org.rascalmpl</groupId>
      <artifactId>typepal</artifactId>
      <version>0.14.8</version>
      </dependency>
  </dependencies>
```

El código anterior corresponde a las dependencias del proyecto. Donde encontramos rascal, rascal y typepal. Esto le permite al compilador saber que debe buscar para ejecutar el proyecto de manera adecuada. 

Para más información de la librería de typepal, puede encontrarla [aqui](https://www.rascal-mpl.org/docs/Packages/org.rascalmpl.typepal/).
Para información de otras librerias u otros paquetes, dirigirse [aqui](https://www.rascal-mpl.org/docs/Packages/).

## Problemas con proyectos creados en MacOS

En algunos casos los proyectos de rascal creados desde MacOS no generan un archivo pom.xml de manera automática. Esto puede generar problemas al momento de ejecutar el proyecto en computadores con Windows. En estos casos se recomienda añadir manualmente el archivo pom.cml