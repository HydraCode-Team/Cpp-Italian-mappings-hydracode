# Cpp-Italian-mappings-hydracode

Mapping de idioma humano (Italiano) → C++ para [HydraCode](https://github.com/ELBGG/HydraJ-Proyecto-Compiladores), un IDE educativo que transpila palabras clave en un idioma humano a código real.

Este repositorio es un caso de prueba: a diferencia de `Java-mappings-hydracode`, `C-mappings-hydracode`, `Cpp-mappings-hydracode` y `Python-mappings-hydracode` (los 4 idiomas que HydraCode carga por defecto, todos en Español), este mapping NO se carga automáticamente al iniciar la app. Sirve para probar el flujo de "Cargar mapping desde GitHub" del nuevo módulo **Mappings** con un mapping genuinamente nuevo: un idioma humano distinto (Italiano) para un lenguaje de programación ya existente (C++).

## Cómo probarlo

Dentro de HydraCode: barra de actividades → **Mappings** → "Cargar mapping desde GitHub" → pega `https://github.com/HydraCode-Team/Cpp-Italian-mappings-hydracode` → Instalar. Una vez instalado, "Italiano" aparece como opción de idioma humano en Configuración, y se puede escribir C++ usando palabras como `se`/`altrimenti`/`mentre`/`per`/`ritorna` en vez de `si`/`sino`/`mientras`/`para`/`retornar`.

## Formato de `mapping.json`

Ver `Python-mappings-hydracode`'s README para la documentación completa del esquema — este archivo sigue exactamente el mismo formato (`langId`, `keywords`/`types`/`literals`/`modifiers`, `patterns[].from`/`.to`, `blockTemplate` opcional).

## Contribuir

Para proponer un cambio al vocabulario en italiano, abre un PR modificando `mapping.json` directamente.
