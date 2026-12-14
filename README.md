# Bitácora automática Justo

App web para registrar pedidos de reparto en bicicleta desde el celular, con botones grandes.

- **ACEPTÉ** guarda la hora en que aceptas un pedido y empieza a contar el tiempo.
- **ENTREGADO** guarda la hora de entrega y abre un formulario para la zona, el pago, la propina, los km, el restaurante y notas (se puede completar después).
- **Turno**: registra cuándo te conectas y te desconectas, para calcular cuánto ganas por hora real. Se inicia solo al aceptar el primer pedido.
- Al final de la jornada, **Descargar planilla** genera un `.xlsx` con dos hojas (`Pedidos` y `Turnos`), o un CSV si no hay señal.

Los datos se guardan solo en el navegador del teléfono (localStorage). La pantalla se mantiene encendida durante el turno en navegadores que lo permiten.

## Uso

Abre la página en el celular y agrégala a la pantalla de inicio ("Agregar a pantalla de inicio" en Chrome o Safari) para usarla como app.

## Publicar

Settings → Pages → Deploy from a branch → `main` / `(root)`.

---

Hecho por [Lechugaluminio](https://github.com/Lechugaluminio).
