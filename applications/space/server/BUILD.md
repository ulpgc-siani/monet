# Generar monet.war

Requisitos: JDK 8, Ant, Maven y Git.
También se puede ejecutar el target `beta` con el Ant integrado en IntelliJ,
seleccionando el JDK 8 para Ant.

Desde esta carpeta:

```sh
export JAVA_HOME="$(/usr/libexec/java_home -v 1.8)"
export PATH="$JAVA_HOME/bin:$PATH"
ant beta
```

En Windows, con `JAVA_HOME` apuntando al JDK 8:

```bat
ant -f build.xml beta
```

En Windows el build detecta automáticamente el Maven integrado de IntelliJ,
sin necesidad de añadirlo al PATH. Busca el IDE que ejecuta Ant, las instalaciones
de JetBrains en Program Files, las instalaciones por usuario en AppData/Local/Programs
y las ubicaciones habituales de Toolbox, incluidas las antiguas con canales y
números de build. La consola muestra el ejecutable seleccionado.

La prioridad es: ruta explícita, `maven.home` o `MAVEN_HOME`/`M2_HOME`, Maven en
el PATH y, por último, Maven integrado de IntelliJ. Si encuentra varios IDE sin
uno activo identificado, utiliza el lanzador de Maven modificado más recientemente.

Para una instalación en una carpeta personalizada que no se detecte, sigue siendo
posible indicar la ruta real de Maven:

```bat
ant -f build.xml "-Dmaven.executable=C:/herramientas/apache-maven/bin/mvn.cmd" beta
```

El build también detecta `MAVEN_HOME` o `M2_HOME` (la carpeta de Maven que contiene
`bin`). `-Dmaven.executable` tiene prioridad. La comprobación de Maven se realiza
antes de limpiar los archivos temporales. Si no encuentra Maven independiente ni
el integrado de IntelliJ, explica cómo indicar una instalación existente.

También se puede usar `ant -f build.dist.windows.xml beta`: ese archivo importa
el mismo build. Ant ejecuta `mvn.cmd` mediante `cmd.exe`; los estilos Sass se
compilan dentro de Java mediante Maven.

El resultado es `build/monet.war`. El target `stable` genera la variante sin
información de depuración. Estos targets no despliegan el WAR.
El WAR anterior se conserva durante el build y se sustituye cuando el nuevo
archivo temporal termina de empaquetarse. `clean` y `cleanall` sí lo eliminan.

Ant resuelve las dependencias de mobile, federation shared, federation client,
federation setup y Space desde sus POM mediante Maven. Usa las credenciales y el
repositorio local de la configuración habitual de Maven. Los módulos incluidos
en el código fuente se compilan durante el build; sus JAR antiguos se excluyen.
Las dependencias que se empaquetan son las del grafo resuelto del POM de Space.

Antes de resolver Space, el target `prepare-local-modules` ejecuta `clean install`
del reactor `build-support/pom.xml`: mobile shared, federation shared/client,
federation setup y backservice. Así se generan sus JAR y POM desde los fuentes
del checkout y se instalan en el repositorio local de Maven, sin depender de que
esas versiones estén publicadas en Artifactory. Los archivos compilados quedan
en `out/build` y Maven utiliza el mismo JDK que Ant.

Los repositorios de descarga usan `https://artifactory.egeasy.es/artifactory/`.
Se mantienen los IDs `siani-maven-releases` y `siani-maven-snapshot` para utilizar
las credenciales existentes de Maven. En Windows se configuran en
`%USERPROFILE%/.m2/settings.xml`. Si el repositorio responde `401 Unauthorized`,
revisa las credenciales de esos IDs. Consulta la
[configuración de servidores de Maven](https://maven.apache.org/settings.html#servers).

El target `sass` del cliente usa `sass-pom.xml`, con `sass-maven-plugin:3.7.2`,
Ruby Sass 3.7.4 y JRuby incluidos. Maven descarga el compilador y sus dependencias
la primera vez y los conserva en su caché. Se compilan los temas `default` y
`micv` en `Explorer/war/themes`, sin instalar Ruby ni Sass en el sistema.
Los parciales `_*.sass` se utilizan mediante sus imports y no generan CSS propio.

Para recompilar solamente los estilos desde esta carpeta:

```sh
ant -f build.xml build-client-styles
```

La configuración del compilador está documentada en el
[plugin de Sass](https://geodienstencentrum.github.io/sass-maven-plugin/update-stylesheets-mojo.html).

El build admite `-Dgit.executable=/ruta/al/git` y
`-Dmaven.executable=/ruta/al/mvn`.

Si IntelliJ no encuentra las herramientas en el PATH, añade
sus rutas en las propiedades de Ant, sin comillas alrededor de los valores:

```properties
maven.executable=C:/Program Files/Apache Maven/bin/mvn.cmd
git.executable=C:/Program Files/Git/cmd/git.exe
```

Selecciona el JDK 8 en la configuración de ejecución de Ant de IntelliJ.
