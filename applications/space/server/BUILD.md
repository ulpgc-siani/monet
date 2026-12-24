# Generar monet.war

Requisitos: JDK 8, Ant, Maven (`mvn` en el PATH) y Ruby con Sass 3.4.25.
También se puede ejecutar el target `beta` con el Ant integrado en IntelliJ,
seleccionando el JDK 8 para Ant.

Desde esta carpeta:

```sh
export JAVA_HOME="$(/usr/libexec/java_home -v 1.8)"
export PATH="$JAVA_HOME/bin:$PATH"
ant beta
```

El resultado es `build/monet.war`. El target `stable` genera la variante sin
información de depuración. Estos targets no despliegan el WAR.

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
`-Dsass.executable=/ruta/al/sass` y `-Dmaven.executable=/ruta/al/mvn`.
