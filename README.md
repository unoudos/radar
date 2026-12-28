# radar

Aviones en un mapa de OpenStreetMap, escrito en [spork-basic](https://github.com/unoudos/spork-basic) (`spk`).

![El radar mostrando aviones sobre Andalucía y el estrecho de Gibraltar](captura.png)

## Solo el mapa

```
spk radar.sb
```

Usa los datos de tu receptor si hay uno en `http://127.0.0.1:8080` (`receptor.sb`, `dump1090` o `readsb`). Si no, los pide a [adsb.lol](https://adsb.lol) (datos con licencia ODbL) y, si falla, a [adsb.fi](https://adsb.fi) (**solo uso personal, no comercial**). Necesita internet para el mapa.

Cambia `LAT` y `LON` en `radar.sb` por la posición de tu antena (vienen puestas las de Málaga).

## Con un SDR

```
rtl_tcp -a 127.0.0.1 -p 1234
spk receptor.sb
spk radar.sb        (en otra terminal)
```

También lee una grabación:

```
rtl_sdr -f 1090000000 -s 2000000 vuelo.bin
spk receptor.sb vuelo.bin
```

**Estado:** el decodificador está probado con mensajes de referencia y señal simulada, todavía no con una antena real.

## Archivos

| Archivo | Para qué |
|---|---|
| `radar.sb` | la aplicación del mapa |
| `receptor.sb` | recibe de `rtl_tcp` y sirve `aircraft.json` por el puerto 8080 |
| `adsb.sb` | decodificador ADS-B (Mode S DF17/18), escrito desde cero |
| `mapa.sb` | librería de mapas sobre Leaflet y OpenStreetMap |
| `aviones.sb` | librería que lee los aviones cercanos |
| `prueba_adsb.sb` | pruebas del decodificador |

## Licencia

MIT. Los mapas son © colaboradores de OpenStreetMap.
