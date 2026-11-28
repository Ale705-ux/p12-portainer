# p12-portainer · Portainer y portal principal de Erebor Systems

> **Dominios actualizados (noviembre de 2026).** Este despliegue se hizo con los dominios de la práctica, que son los que aparecen en los ficheros y en el manual. Ahora está publicado en el dominio de mi empresa, **ereborsystems.com** (Erebor Systems):
>
> - `tungtungsaur.es` (portal) → https://ereborsystems.com y https://www.ereborsystems.com
> - `portainer.tungtungsaur.es` → no cambia


Dos stacks de Docker publicados con **Nginx Proxy Manager** (ampliación de la Práctica 12 de 2º ASIR):

| Stack | Qué es | URL |
|---|---|---|
| **portainer** | Panel web para gestionar el Docker del servidor | https://portainer.tungtungsaur.es |
| **portal_tung** | Portal principal de Erebor Systems: reúne todos los proyectos y sus subproyectos, con un mapa en directo (sistema solar con lunas) que comprueba si cada uno está en línea | https://ereborsystems.com |

**Manual paso a paso:** [MANUAL.md](MANUAL.md)

```
p12-portainer/
├── portainer/docker-compose.yml     Portainer CE (LTS) en la red proxy, sin puertos publicados
└── portal_tung/
    ├── docker-compose.yml           nginx:alpine sirviendo la carpeta html en solo lectura
    └── html/
        ├── index.html               El portal (HTML, CSS y JavaScript en un solo fichero)
        └── proyectos.json           Lista de proyectos: añadir uno es añadir una entrada
```

Autor: **Alejandro Padilla Acedo** · 2º ASIR · IES Politécnico Jesús Marín · 2026/2027
