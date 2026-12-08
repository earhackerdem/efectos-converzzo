# Fork de earhackerdem

Fork de [productoraudiovisual-droid/efectos-converzzo](https://github.com/productoraudiovisual-droid/efectos-converzzo) (MIT) para los harnesses de contenido.

## Qué cambia
- Marketplace renombrado a `efectos-converzzo-ehd` para no chocar con el original si ambos están agregados.
- Versión `1.9.0-ehd.1`: la del original más el sufijo `-ehd.N`.
- Se quitaron los comandos que no encajan con contenido de tecnología (comercio, negocio local, emojis, ofertas):
  - `/ficha`
  - `/ingredientes`
  - `/precio-pop`
  - `/tallas-colores`
  - `/ubicacion`
  - `/cta-whatsapp`
  - `/reencuadre-objeto`
- El `motor/` y `VERSION` quedan intactos: el motor sigue soportando esos efectos y el comando combinado puede usarlos si se piden.

## Traer cambios del original
```
git fetch upstream && git merge upstream/main
```
Si el original agrega comandos, decide si se quedan. Si sube versión, conserva el sufijo `-ehd.N` en `plugin.json` y `marketplace.json`.
