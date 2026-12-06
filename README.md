●Para iniciar la aplicación:

-Tener Docker Desktop abierto (Tener Activada virtualización y WSL instalado previamente).
-Abrir una terminal en el repositorio local y escribir el comando: docker compose up --build
-Una vez levantada la aplicación, abrir en el navegador: http://localhost:3003

●Para cerrar la aplicación:

-Para cerrar la aplicación con el contenedor, en la misma terminal poner: docker compose down
-Para cerrar la aplicación con el contenedor y eliminar datos de la base de datos usar: docker compose down -v

Desde el realm de ds-2026 (en keycloack) usar estos usuarios:

| Usuario | Contraseña | Perfil |

| `m3-driver` | `m3-driver-123` | Conductor |
| `m3-operator` | `m3-operator-123` | Operador |

Anotaciones:
-Sólo es el módulo 3 (Conductores y vehículos), sin integrarse con los otros módulos.
-la información de los usuarios de keycloack está en 2026-02-TPI\scripts\keycloak\ds-2026.json
