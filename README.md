<p align="center">
  <img src="imagenes/portada.png" width="100%" alt="GiraRuta, Muévete por Girardot. Una buseta amarilla y roja avanza por un camino ámbar.">
</p>

# GiraRuta

GiraRuta es una app gratis que te dice qué buseta tomar en Girardot, Colombia. Escribes a dónde vas y ves qué ruta te sirve, dónde subirte y dónde bajarte.

| Dónde usarla | Estado |
|---|---|
| **App en el navegador:** [giraruta.expo.app](https://giraruta.expo.app) | Funciona en celular y computador |
| **Página del proyecto:** [giraruta.pages.dev](https://giraruta.pages.dev) | Publicada |
| **Android** | [Descargar la versión beta](https://github.com/Estebanpz/giraruta/releases/latest/download/giraruta.apk) (36 MB). Mira [cómo se instala](https://giraruta.pages.dev/instalar). Aún no está en Google Play. |

## Así se ve

| Mira las rutas | Busca tu destino | Revisa la ruta |
|:---:|:---:|:---:|
| <img src="imagenes/app-explorar.webp" width="260" alt="Pantalla Explorar: mapa de Girardot y Flandes con las rutas, el buscador y el aviso de que hay rutas por confirmar."> | <img src="imagenes/app-buscar.webp" width="260" alt="Pantalla Buscar con la palabra SENA: salen el centro de formación y la rotonda SENA."> | <img src="imagenes/app-ruta.webp" width="260" alt="Ficha de la Ruta 4 de Atanasio, confirmada, con los botones «De ida» y «De regreso». En el mapa, la buseta está donde sale la ida y un punto dice «Termina aquí»."> |

La página web tiene un paseo de muestra por Girardot y te ayuda a reconocer cada buseta.

| El paseo | Las busetas |
|:---:|:---:|
| <img src="imagenes/web-paseo.webp" width="400" alt="Página web con el título «Súbete, vamos a Girardot» y una buseta sobre un mapa de la ciudad en 3D."> | <img src="imagenes/web-busetas.webp" width="400" alt="Página web con el título «Reconoce tu buseta» y los dibujos de dos busetas de Atanasio y una de Rápido El Carmen."> |

<sub>Capturas de diciembre de 2026. Mapa: © colaboradores de <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> · <a href="https://openmaptiles.org">OpenMapTiles</a> · <a href="https://openfreemap.org">OpenFreeMap</a>. Las busetas son dibujos propios y los colores pueden variar.</sub>

## Qué puedes hacer

- **Buscar tu destino:** un barrio, un sitio, un cruce o una dirección.
- **Ver las rutas en el mapa**, con su número y su empresa.
- **Cambiar entre ida y regreso:** el mapa marca de dónde sale la buseta y dónde termina.
- **Ubicarte con fotos** de lugares conocidos junto a la ruta.
- **Recibir avisos antes de tu parada**, cuando inicias un viaje.
- **Saber qué pasa en la vía:** trancones, cierres y desvíos que reporta la gente.

Para buscar y viajar no necesitas cuenta. En Android también tienes la burbuja del viaje y el mapa sin internet. Mira [todas las funciones](docs/funcionalidades.md).

## Estado de las rutas

La app tiene 10 rutas. Cada una dice de dónde salió y si está confirmada.

| Empresa | Confirmada | Por confirmar |
|---|---|---|
| Atanasio | 4 | 1, 2, 3, 3A, 5, 6 y 7 |
| Rápido El Carmen | Ninguna todavía | 1 y 2 |

- **Confirmada:** la recorrimos en buseta y la grabamos con GPS, en diciembre de 2026.
- **Por confirmar:** sale de documentos públicos y puede haber cambiado. Pregúntale al conductor antes de subirte.

Mira [por dónde va cada ruta](docs/rutas-y-recorridos.md).

## Fuentes y créditos

- **Mapa y lugares:** © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright), con licencia ODbL.
- **Planos de 1999 del Acuerdo 029 de 2000:** Secretaría de Planeación de Girardot. Licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es), autorizada por la Alcaldía de Girardot. Datos modificados.
- **Acta Girardot–Flandes y carta de Tránsito de 2017:** documentos públicos que consultamos en Ducuara Poveda, E. y Lozano Peralta, P. A. (2018), «Logística del servicio de transporte público automotor colectivo de pasajeros en Girardot», [Universidad Piloto de Colombia](https://repository.unipiloto.edu.co).

La lista completa está en [fuentes de información](docs/fuentes-de-informacion.md) y en [licencias y atribuciones](docs/licencias-y-atribuciones.md).

## Qué hay en este repositorio

Aquí están los documentos del proyecto y, más adelante, los datos abiertos. El código de la app no se publica.

- [Visión del proyecto](docs/vision-del-proyecto.md)
- [Funcionalidades](docs/funcionalidades.md)
- [Rutas y recorridos](docs/rutas-y-recorridos.md)
- [Fuentes de información](docs/fuentes-de-informacion.md)
- [Cartografía y mapas](docs/cartografia-y-mapas.md)
- [Licencias y atribuciones](docs/licencias-y-atribuciones.md)
- [Datos abiertos](data/README.md)

## Ayuda a mejorarla

¿Una ruta cambió o un sitio está mal ubicado? [Cuéntanos cómo corregirlo](CONTRIBUTING.md) o escribe a [estebanpaezl90@gmail.com](mailto:estebanpaezl90@gmail.com).

## Autor

**Esteban Páez Leonel**

[GitHub](https://github.com/Estebanpz) · [LinkedIn](https://www.linkedin.com/in/esteban-paez-leonel/) · [Instagram](https://www.instagram.com/esteban_paezl)

## Licencia

Copyright (c) 2026 Esteban Páez Leonel. Todos los derechos reservados sobre la app, su código, su nombre, su logo y sus textos. Los datos de `data/` tendrán licencia ODbL 1.0. Lee [LICENSE](LICENSE).

GiraRuta es un proyecto independiente. No es de la Alcaldía de Girardot ni de las empresas de transporte.
