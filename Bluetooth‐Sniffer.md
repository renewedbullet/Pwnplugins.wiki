Bluetooth-Sniffer

Run the following command to install BtS

     sudo pwnagotchi plugins install bluetoothsniffer


_________________

Configuration, please refer to how to edit config.toml on how to edit the config.

     main.plugins.bluetoothsniffer.enabled = true
     main.plugins.bluetoothsniffer.timer = 45 # On how may seconds to scan for bluetooth devices
     main.plugins.bluetoothsniffer.devices_file = "/root/handshakes/bluetooth_devices.json"  # Path to the JSON file with bluetooth devices
     main.plugins.bluetoothsniffer.count_interval = 86400 # On how may seconds to update count bluetooth devices
     main.plugins.bluetoothsniffer.bt_x_coord = 160
     main.plugins.bluetoothsniffer.bt_y_coord = 66


