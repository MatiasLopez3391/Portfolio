# Portfolio

Sitio personal de Matías López, desarrollador backend junior de Mendoza, Argentina.

Publicado en **https://matiaslopez3391.github.io/Portfolio/**

## Estructura

```
sitio/                    # Lo que se publica
├── index.html            # Toda la página: HTML y CSS en un solo archivo, sin dependencias
├── cv/                   # CV en PDF
└── img/                  # Capturas de los proyectos (WebP)
.github/workflows/
└── deploy.yml            # Publica sitio/ en GitHub Pages en cada push a main
```

## Publicación

Cada push a `main` publica la carpeta `sitio/` con GitHub Actions. Requiere, una sola vez, *Settings → Pages → Build and deployment → Source: GitHub Actions*.

Para verlo localmente, alcanza con abrir `sitio/index.html` en el navegador.
