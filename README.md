# VoxEntrance

Entradas, transiciones y rellenos vocales. C++20 + JUCE 8.0.4. VST3, AU (macOS) y Standalone.

## Estado
- Motor DSP (`Source/DSP`): compilado con g++ 13 y probado (124 casos: sin NaN, pico <= -0.3 dBFS, bordes sin clic, ancla en compás).
- Capa JUCE: processor y editor pasan la revisión de compilador (g++, JUCE 8.0.4); falta compilar y enlazar en Mac y Windows.
- `pluginval` y Ableton: sin probar.

## Arquitectura
    CMakeLists.txt
    Source/Params.h            tabla única de parámetros
    Source/Presets.h           presets por categoría
    Source/DSP/                Common, Backverb, Stutter, TapeDive, EchoRiser, Renderer (C++ puro)
    Source/PluginProcessor.*   captura, render en segundo plano, live, WAV, estado
    Source/PluginEditor.*      interfaz 900x560, escalable 75-150 %
    Source/UI/                 Theme (estilos y perillas), Waveform
    tests/dsp_test.cpp
    prototipo_ui.html          maqueta visual (no es el plugin)

## Estilo
Fondo #121826 -> #0A0D14; texto #E7EAF3 / #8A93A8. Acentos: #A855F7, #22D3EE, #F59E0B, #10B981.
Tarjetas: radio 12, borde blanco 1 px al 15 %. Perillas: arco de 3 px con halo de 8 px.
Tipografía del sistema: logo 22 bold, etiquetas 11.

## Compilar
Necesitas CMake 3.22+, Git e internet (descarga JUCE).

macOS (Xcode instalado), binario universal:

    cmake -B build -G Xcode -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
    cmake --build build --config Release

Windows (Visual Studio 2022 con "Desarrollo para escritorio con C++"), en PowerShell:

    cmake -B build -G "Visual Studio 17 2022" -A x64
    cmake --build build --config Release

Los binarios quedan en `build/VoxEntrance_artefacts/Release/`. `COPY_PLUGIN_AFTER_BUILD` los copia a las
carpetas de plugins; en Windows eso puede requerir abrir la terminal como administrador.

## Tests

    cmake --build build --config Release --target dsp_test
    ctest --test-dir build -C Release

## Validar con pluginval (descárgalo de github.com/Tracktion/pluginval)

    # macOS
    /Applications/pluginval.app/Contents/MacOS/pluginval --strictness-level 8 --validate ~/Library/Audio/Plug-Ins/VST3/VoxEntrance.vst3
    auval -v aufx Vxen Vxlb
    # Windows
    .\pluginval.exe --strictness-level 8 --validate "C:\Program Files\Common Files\VST3\VoxEntrance.vst3"

## Ableton Live
1. Settings > Plug-Ins: activa VST3 (y Audio Units en Mac) y pulsa Rescan.
2. Arrastra VoxEntrance a la pista de voz.
3. CAPTURE, reproduce la voz, elige módulo y ajusta.
4. Arrastra DRAG TO DAW a una pista de audio. Pon el clip al **inicio de un compás**, con Warp desactivado:
   el WAV trae silencio delante para que el ancla caiga justo en un downbeat.

## Cómo se comporta (y límites)
- Un efecto invertido no puede procesar audio que aún no ha llegado. Por eso **LIVE** no es un insert de
  latencia cero: reproduce el clip ya renderizado cada N compases, con el ancla en el tiempo fuerte
  (o al automatizar `trigger`). El audio de entrada pasa sin cambios.
- La alineación asume compás de 4/4.
- El master tiene pitch shift; **no** hay formant shift independiente.
- La captura usa un buffer reservado de un solo escritor (no hace falta `AbstractFifo`).
- Interfaz con el renderizado vectorial de JUCE, sin OpenGL. La onda original va en un carril aparte, no superpuesta.
- El cambio ES/EN afecta etiquetas y tooltips principales, no todos los textos.
- En Standalone, JUCE silencia la entrada por defecto: actívala en Options > Audio Settings. El BPM se ajusta arriba.
- Licencia: JUCE es AGPLv3 o comercial; revísalo antes de distribuir el plugin.
