## Flujo de trabajo
Dadas las restricciones de infraestructura para el uso de multiples ambientes, el equipo tomó la desición de trabajar bajo el siguiente esquema: 
* Monorepo como estrategia de repositorio
* Github flow como flujo de trabajo

![imagen](https://github.com/user-attachments/assets/922f5190-394b-4c29-b248-08f0128f67f1)\
[Introduction to GitHub and Git Version Control Workflow](https://build5nines.com/introduction-to-git-version-control-workflow/)

## Ramas
  
|Nombre rama   |Propósito   |
|---|---|
| main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
| hotfix   | En esta rama se realizan correcciones de errores identificados en la rama principal. |
| feature   | Cada rama contiene la implementación de un microservicio del sistema. |

## Versionamiento

Versionamiento Calendar (CalVer)

Formato: vYYYYMMDD.COUNT_RELEASE.SHORT_SHA
Ej: v20250327.12.aaa9225