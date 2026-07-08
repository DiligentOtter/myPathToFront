# Front

Monorepo de proyectos frontend.

## Clonar

```bash
git clone <url-del-repo>
git submodule update --init --recursive
```

### Si ya clonaste sin el submodule step

Corré esto desde la raíz del repo:

```bash
git submodule update --init --recursive
```

### Para actualizar los submódulos después de un pull

```bash
git pull
git submodule update --recursive
```

## Estructura

```
Front/
├── JS-TS/           # Proyectos JavaScript / TypeScript
│   └── ts-practice/
├── Svelte/          # Proyectos Svelte
│   ├── PrimeraPagina/      → submódulo
│   ├── Sierra-Banco-Front/ → submódulo
│   └── Sveltekit/          → (vacío, placeholder)
├── CSS-TAILWIND/    # Proyectos CSS / Tailwind (vacío, placeholder)
└── README.md
```
