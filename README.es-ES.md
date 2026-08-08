

# Haru-V Engine

Una reescritura basada en Vulkan de [Haru Engine](https://github.com/andyroiiid/haru).

![Screenshot](screenshot.png)

## Estado

- Renderizado
    - [x] Renderizado básico de Vulkan
    - [x] Canal de renderizado diferido
    - [x] Iluminación basada en física
    - [x] Mapas de sombras en cascada
    - [x] Integración de FXAA
- Edición de niveles
    - [x] TrenchBroom modificado: https://github.com/andyroiiid/TrenchBroom-Haru
    - [x] Formato de nivel personalizado (ver docs/haru.hexpat)
- Entidades del juego
    - [x] Controlador en primera persona
    - [x] Pinceles BSP estáticos/kinemáticos/simulados físicamente
    - [x] Entidades estilo Quake/Hammer
- Scripting
    - [x] Eventos de entidades
    - [x] Script de nivel en Lua
- Interfaz de usuario (UI)
    - [ ] Sistema de interfaz en modo inmediato
- Audio
    - [x] Integración con [FMOD](https://fmod.com/)
- Física
    - [x] Integración con PhysX 5
    - [x] Extrapolación/interpolación del movimiento de cuerpos rígidos
    - [x] Controlador de personaje con predicción de movimiento mediante [filtro de Kalman](https://en.wikipedia.org/wiki/Kalman_filter)

## Dependencias

- [Vulkan SDK](https://www.lunarg.com/vulkan-sdk/)
    - Obviamente...
- [fmt](https://github.com/fmtlib/fmt)
    - Actualmente es solo una dependencia de spdlog
- [spdlog](https://github.com/gabime/spdlog)
    - Biblioteca de registro
- [physfs](https://github.com/icculus/physfs)
    - Abstracción del sistema de archivos
- [simdjson](https://github.com/simdjson/simdjson)
    - Análisis de JSON
- [glfw](https://github.com/glfw/glfw)
    - Gestión de ventanas
- [glslang](https://github.com/KhronosGroup/glslang)
    - Compilación de shaders en tiempo de ejecución y generación de SPIR-V.
- [VulkanMemoryAllocator](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator)
    - ¿Biblioteca de facto para la gestión de memoria de Vulkan?
- [glm](https://github.com/g-truc/glm)
    - Matemáticas
- [stb](https://github.com/nothings/stb)
    - stb_image.h para carga de imágenes
- [tinyobjloader](https://github.com/tinyobjloader/tinyobjloader)
    - Carga de modelos OBJ
- [PhysX](https://github.com/NVIDIA-Omniverse/PhysX)
    - Motor de física
- [lua](https://github.com/lua/lua)
    - Lenguaje de scripting
- [FMOD](https://www.fmod.com/)
    - Sistema de audio
- [Tracy](https://github.com/wolfpld/tracy)
    - Perfilador
