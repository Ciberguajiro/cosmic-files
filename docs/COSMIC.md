# cosmic-files en COSMIC

Categoría: Aplicaciones

## Rol en COSMIC
Gestor de archivos con pestañas, barra lateral y operaciones de archivos.

## Relación con otros componentes
App libcosmic grande; empieza por bugs concretos o vistas/modelos.

## Build, check y pruebas
```bash
just build-release
just check
```

Puntos de entrada útiles: `src/` y `justfile`.

Dificultad orientativa: ★★★

## Contribución en este fork
- Fork: `Ciberguajiro/cosmic-files` · Upstream: `pop-os/cosmic-files`
- Crea una rama antes de editar (`git switch -c fix/...`): este submódulo suele estar en HEAD separado y el repo padre fija un commit concreto.
- Compila y valida este componente antes de actualizar el gitlink en el repo padre.
- Flujo completo: `cosmic-epoch/docs/CONTRIBUTING.md`
- Mapa del escritorio: `cosmic-epoch/docs/ARCHITECTURE.md`
