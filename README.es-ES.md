# EdGBA

**&#x26a0;&#xfe0f; Trabajo Experimental en Progreso**

Un IDE para crear juegos de Game Boy Advance  

<img src="share/edgba_mapeditor.png" width = 640>

![](share/edgba_compile_and_run.gif)

### Características
- Editor de Mapas, Sprites y Código
- Importación de Tilesets y Spritesheets
- Generación de código C
- Despliegue y ejecución 

### Primeros Pasos
1. Descarga la última versión (release build)
2. Si aún no tienes uno, instala un emulador. Aquí tienes algunos buenos:
    - [mGBA](https://mgba.io)
    - [VisualBoyAdvance](https://visualboyadvance.org/)
3. Configura el Emulador de GBA desde el Menú 
    - `Config->Set GBA Emulator` 
4. Echa un vistazo a los [ejemplos de juegos](games/)   

### Desarrollo
#### Windows
1. Clona el repositorio 
    - `https://github.com/138paulmiller/EdGBA.git`
2. Instala las Herramientas 
    - [Qt5](https://download.qt.io/official_releases/qtcreator/5.0/5.0.3/)

#### Debian/Ubuntu Linux
1. Clona el repositorio
    - `git clone https://github.com/138paulmiller/EdGBA.git`
2. Instala las Herramientas 
    - `sudo apt-get install build-essential`
    - `sudo apt-get install qtcreator`
    - `wget https://download.qt.io/new_archive/qt/5.7/5.7.0/qt-opensource-linux-x64-5.7.0.run`
    - `chmod +x qt-opensource-linux-x64-5.7.0.run ./qt-opensource-linux-x64-5.7.0.run`


### Agradecimientos
- [Tonc](https://www.coranac.com/tonc/text/toc.htm)
- [GBATEK](https://problemkaputt.de/gbatek.htm)
