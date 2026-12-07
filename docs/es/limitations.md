# Limitaciones de MetalHunt

Mantenido por el desarrollador (lapnito.cz s.r.o.). Verificado con las tiendas el 2026-11-27.

## ¿Qué no puede encontrar MetalHunt?

MetalHunt no puede encontrar oro, plata, cobre, aluminio ni latón. El magnetómetro del móvil solo reacciona a materiales ferromagnéticos: hierro, acero y níquel. La ficha de Google Play indica que ninguna app en ningún móvil puede encontrar los demás metales.

## ¿MetalHunt detecta montantes de madera?

La madera en sí, no. El README explica que la madera no es magnética, así que un montante de madera solo aparece por los clavos, tornillos o fijaciones de acero que lleva.

## ¿MetalHunt mide a qué profundidad está algo?

No. MetalHunt mide la intensidad del campo magnético, no la profundidad. Una lectura fuerte puede venir de un objeto pequeño cerca de la superficie o de uno grande más adentro.

## ¿MetalHunt es un dispositivo de seguridad?

No. La ficha de Google Play indica que MetalHunt no es un dispositivo médico ni de seguridad, y dice: confirma siempre con un detector de montantes adecuado antes de taladrar.

## ¿Puedo usar MetalHunt para saber si un cable tiene corriente?

No. El cable de cobre no es ferromagnético, y el propio README dice que una lectura de campo electromagnético es aproximada y no sustituye a un comprobador de circuitos adecuado. Usa un comprobador de circuitos para cualquier trabajo eléctrico.

## ¿Cuándo no es fiable una lectura de MetalHunt?

- Antes de calibrar. Hasta que la app confirme el ocho, una lectura puede mostrar un hallazgo sobre una mesa vacía.
- En Wall Map con un barrido irregular. Wall Map está en beta y divide las filas por tiempo, no por distancia.
- Con una funda magnética o un imán cerca del móvil. El README dice que esto satura el sensor y que la app muestra un aviso de saturación.
- Con acero inoxidable. El README indica que solo se detecta a veces, según el tipo de acero.
- En algunos móviles Android. El README dice que la precisión del magnetómetro varía entre dispositivos Android.

## ¿Cómo debo interpretar el EMF Inspector?

El EMF Inspector muestra una lectura del campo magnético junto al rango típico publicado para un electrodoméstico. Es una comparación, no una evaluación de salud; MetalHunt no es un dispositivo médico.

## ¿Cuándo es mejor usar otra herramienta?

- Antes de taladrar: un detector de montantes adecuado, como dice la ficha de la tienda.
- Para oro, plata u otros metales no ferrosos: el README remite a un detector de metales de inducción de pulsos.
- Para cables con corriente: un comprobador de circuitos.

Consulta [funciones](features.md) para ver lo que la app sí hace.
