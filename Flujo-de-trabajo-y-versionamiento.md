## Flujo de trabajo
Dadas las restricciones de infraestructura para el uso de multiples ambientes, el equipo tomó la desición de trabajar bajo el siguiente esquema: 

### Flujo de trabajo: Github flow
![imagen](https://github.com/user-attachments/assets/922f5190-394b-4c29-b248-08f0128f67f1)\
Tomado de [Introduction to GitHub and Git Version Control Workflow](https://build5nines.com/introduction-to-git-version-control-workflow/)

### Estrategia del repositorio: Monorepo
![imagen](https://github.com/user-attachments/assets/a6d718f0-590f-495b-a62c-7e84d187b450)\
Tomado de [Development challenges of working with monorepos and multirepos](https://www.raftt.io/post/development-challenges-of-working-with-monorepos-and-multirepos.html)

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