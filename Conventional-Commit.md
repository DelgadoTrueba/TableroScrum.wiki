https://www.conventionalcommits.org/en/v1.0.0/

Los commit sirven para manetener un historial de los cambios que se han producio en un proyecto.

Cada persona tiene una forma de nombrar los commits y esto no en correcto a la hora de trabajar en equipo.

Para evitar este problema se ha propueso utilizar el estandar de conventional commits:

**Ejemplo**

<type>[optional scope]: <description>

[optional body]

[optional footer(s)]


Esto es tanto muy util para las personas como para las máquinas. gracias a que los commits siempre van a estar descritos de una forma estandar se pueden generar herramientas que automaticen acciones basandose en la estructura de los commits 
(herramientas de análisis del historico de cambios commits).
cambios automaticos en ficheros
control de versiones automatico

##Herramientas que aseguran el uso de convential commit
(commitlint)[https://github.com/conventional-changelog/commitlint]
problema deberiamos de ejecutar esta herramienta de forma manual antes de subir el commit al repositorio

solucion hasky
https://github.com/typicode/husky
Es una herramienta de configurador de hooks de git.
Por ejemplo antes de hacer un push ejecutar los test