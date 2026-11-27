# p12-portainer · Portainer y portal de proyectos en tungtungsaur.es

Dos stacks de Docker publicados con **Nginx Proxy Manager** en el dominio `tungtungsaur.es` (ampliación de la Práctica 12 de 2º ASIR):

| Stack | Qué es | URL |
|---|---|---|
| **portainer** | Panel web para gestionar el Docker del servidor | https://portainer.tungtungsaur.es |
| **portal_tung** | Portal de proyectos con un mapa en directo (sistema solar) que comprueba si cada proyecto está en línea | https://tungtungsaur.es |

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
