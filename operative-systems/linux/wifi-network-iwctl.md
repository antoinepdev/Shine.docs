# Conectarse a un dispositivo mediante wifi con `iwctl`

1. Ejecutar `iwctl`
2. Ejecuta `device list` para obtener el nombre de tu interfaz de red inalambrica. Generalmente es `wlan0`, asegurate que `Powered` se encuentre en `on`.
  1. Si `Powered` es `off` entonces ejecuta `device <device-name-mode> set-property Powered on`
3. Escanea las redes disponibles con `station <device-name-mode> scan`
4. Ejecuta `station <device-name-mode> get-networks` para ver las redes encontradas.
5. Conectate a una red en especifico con `station <devuce-name-mode> connect <network-name>`. `Network-name` es el nombre de la red a la que quieres conectarte, ejemplo `"Redmi 9A"`.