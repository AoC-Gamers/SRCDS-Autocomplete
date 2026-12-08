# Diagnóstico de gamedata

[autocomplete.games.txt](../../addons/sourcemod/gamedata/autocomplete.games.txt)
define el selector que engancha la pulsación de Tab en la consola de SRCDS.

| Entrada en Keys | Plataforma | Módulo |
| --- | --- | --- |
| `CTextConsole::ReceiveTab_lin` | Linux x86 | `dedicated_srv.so` o `dedicated.so` |
| `CTextConsole::ReceiveTab_win` | Windows x86 | `dedicated.dll` |

Linux busca el símbolo de `ReceiveTab` y Windows usa un patrón de bytes. La
consola y el estado de la extensión distinguen una clave ausente, un selector
vacío, un selector que no coincide y un fallo al crear el detour. Cualquiera
de esos fallos cancela la carga de la extensión. Para verificar la ABI de
`CTextConsole`, comprueba Tab en una terminal real después de actualizar SRCDS.

En SRCDS Linux x86 build `10097`, se comprobó el rechazo con la clave ausente
y con un símbolo inexistente. Con el gamedata original, escribir `statu` y
pulsar Tab y Enter ejecutó `status`.
