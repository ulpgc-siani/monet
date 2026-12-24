# Generar monet.war

Requisitos: JDK 8, Ant, Maven, Git y Ruby en el PATH, y Sass 3.4.25
(instalación global o local, como se indica más abajo).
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

También se puede usar `ant -f build.dist.windows.xml beta`: ese archivo importa
el mismo build. No hace falta Bash ni Git Bash. Ant ejecuta `mvn.cmd` y
`sass.bat` mediante `cmd.exe`; la instalación local de Sass se ejecuta con Ruby.

El resultado es `build/monet.war`. El target `stable` genera la variante sin
información de depuración. Estos targets no despliegan el WAR.
El WAR anterior se conserva durante el build y se sustituye cuando el nuevo
archivo temporal termina de empaquetarse. `clean` y `cleanall` sí lo eliminan.

Ant resuelve las dependencias de mobile, federation shared, federation client,
federation setup y Space desde sus POM mediante Maven. Usa las credenciales y el
repositorio local de la configuración habitual de Maven. Los módulos incluidos
en el código fuente se compilan durante el build; sus JAR antiguos se excluyen.
Las dependencias que se empaquetan son las del grafo resuelto del POM de Space.

Si Sass no está instalado, se puede instalar dentro del proyecto, sin modificar
la instalación global de Ruby:

```sh
GEM_HOME="$PWD/../../../out/tools/sass" \
GEM_SPEC_CACHE="$PWD/../../../out/tools/sass/specs" \
gem install sass -v 3.4.25 --no-document --install-dir "$PWD/../../../out/tools/sass"
```

El build del cliente detecta esa instalación automáticamente. También admite
`-Dsass.executable=/ruta/al/sass`, `-Druby.executable=/ruta/al/ruby`,
`-Dgit.executable=/ruta/al/git` y `-Dmaven.executable=/ruta/al/mvn`.

En Windows se puede instalar Sass globalmente con:

```bat
gem install sass -v 3.4.25 --no-document
```

Si IntelliJ no encuentra las herramientas en el PATH, añade
sus rutas en las propiedades de Ant, sin comillas alrededor de los valores:

```properties
maven.executable=C:/Program Files/Apache Maven/bin/mvn.cmd
git.executable=C:/Program Files/Git/cmd/git.exe
sass.executable=C:/Ruby/bin/sass.bat
```

Selecciona el JDK 8 en la configuración de ejecución de Ant de IntelliJ.
