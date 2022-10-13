## Endpoint-to-Transport-Gate-IMUX

ENP utilizes an IMUX *(Inverse multiplexer, [Wikipedia](https://en.wikipedia.org/wiki/Inverse_multiplexer))* to hot-swap transport gates without causing the endpoint to close. 
<br>

### Specification
- select(id: string)
- unselect()
- add-channel(id: string, bus: [DBus-Specification](https://github.com/christian-bernstein/edge-net-protocol-specification/wiki/DBus#specification))
- remove-channel(id: string)
