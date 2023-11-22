To install this plugin after updating your plugins list use the following command:


     sudo pwnagotchi plugins install memtemp-plus

______________________________________________________________________________________

Add the following lines to your /etc/pwnagotchi/config.toml


To edit this file use the following commands:


     sudo nano /etc/pwnagotchi/config.toml  
  
Add the lines below into the config file to save this press CTRL+X , Y , then Enter.
__________________________________________

    main.plugins.memtemp-plus.enabled = true
    main.plugins.memtemp-plus.scale = "celsius"  # options are celsius, fahrenheit, kelvin
    main.plugins.memtemp-plus.orientation = "vertical"  # options are vertical or horizontal
    main.plugins.memtemp-plus.fields = "mem,cpu,temp,freq"  # you can change order
    main.plugins.memtemp-plus.position = "200,70"
    main.plugins.memtemp-plus.linespacing = 12


