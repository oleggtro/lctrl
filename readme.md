# LCTRL Controller PCB

This project attempts to implement an open source free as in freedom
controller/dimmer for up to 3ch LED lighting.

You can either use a single color strip, CW/WW or full RGB strips.
(modifying the design to hold another channel shouldn't be that bad tho,
so feel free to contribute).

## Features

The controller works/will work via Matter over Thread received by the MCU.
Its designed to take up to 5A at 12V (so 60 watts total) over the whole board,
its on you on how to distribute that.

## Caveats

- it will only take 5A or it will break
- barrel jack is center positive, sleeve negative
- only compatible with common anode strips

## License

This project is licensed under `CERN-OHL-W-2.0`.
You can find a simplified explanation of what you're allowed to do on [choosealicense.com](https://choosealicense.com/licenses/cern-ohl-w-2.0/)

Regardless of what choosealicense.com or any other websites say, the only legally
binding license text is always located in `LICENSE`.
