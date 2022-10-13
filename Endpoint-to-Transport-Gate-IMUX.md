## Endpoint-to-Transport-Gate-IMUX

ENP utilizes an IMUX[^IMUX] to hot-swap transport gates without causing the endpoint to close. 
<br>
*Tip: The IMUX can be used as a clientside*

### Specification
- select(id: string)
- unselect()
- add-channel(id: string, bus: `DBus-Specification`)
- remove-channel(id: string)

[^IMUX]: Inverse multiplexer ([Wikipedia](https://en.wikipedia.org/wiki/Inverse_multiplexer))]()