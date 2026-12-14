# Animales de Hidalgo

App de Android en Kotlin y Jetpack Compose sobre ocho animales representativos del estado de Hidalgo.
Versión 1.1: ilustraciones vectoriales, un apartado con la foto real de cada animal y un mapa para registrar dónde se vio.

## Cómo abrirla

1. Descomprime el archivo ZIP.
2. En Android Studio elige **File > Open** y selecciona la carpeta `AnimalesHidalgo` que contiene `app` y `gradle`.
3. Espera a que termine la sincronización de Gradle (la primera vez necesita internet).
4. Presiona **Run**. Funciona desde Android 8.0 (API 26). El mapa necesita internet.

## Qué se usó de cada proyecto

| Proyecto | Concepto | Dónde está |
|---|---|---|
| Banderas, Collage | `Row`, `Column`, `Box` y `weight` | `ui/InicioScreen.kt` |
| Paises, justificar | Ficha con imagen y textos de `strings.xml` | `ui/DetalleScreen.kt` |
| Affirmations | `data class`, `Datasource` y `LazyColumn` | `data/`, `ui/CatalogoScreen.kt` |
| Woof | Tarjetas expandibles, animación, colores y fuentes | `ui/CatalogoScreen.kt`, `ui/theme/` |
| DiceRoller | Estado y elección al azar con un botón | `ui/SorpresaScreen.kt` |
| Tip Calculator | Campos de texto y validación de números | `ui/AgregarScreen.kt` |
| Unscramble | `ViewModel`, `StateFlow`, juego y pruebas | `ui/JuegoViewModel.kt`, `ui/JuegoScreen.kt` |
| Cupcake | Navegación entre pantallas | `ui/AnimalesApp.kt` |
| SQL Basics, Inventory, Bus Schedule | Base de datos Room: guardar, consultar, eliminar y migrar | `data/`, `ui/BitacoraViewModel.kt` |
| (nuevo) | Mapa con MapLibre dentro de Compose (`AndroidView`) | `ui/MapaHidalgo.kt` |

## Imágenes

- Ilustraciones: dibujos vectoriales hechos para esta app (`res/drawable`).
- Fotos reales: Wikimedia Commons, con licencias Creative Commons (`res/drawable-nodpi/foto_*.jpg`). Los autores y licencias aparecen bajo cada foto y en la pantalla **Fuentes**.

## Créditos

- Mapa: OpenFreeMap © OpenMapTiles, con datos de © colaboradores de OpenStreetMap. Se muestra con MapLibre.
- Fuentes tipográficas Montserrat y Abril Fatface (SIL Open Font License), tomadas del proyecto Woof.
