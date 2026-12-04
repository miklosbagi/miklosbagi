> [!TIP]
> *“Once men turned their thinking over to machines in the hope that this would set them free.  
>  But that only permitted other men with machines to enslave them.”*
>   
> Frank Herbert, Dune, 1965

# Hey, I’m Miklos.

I tinker with solar inverters, Home Assistant, and self-hosted services.
A lot of what ends up here starts with two things I want to talk to each other.

## Solar and UPS

- [invforge](https://github.com/miklosbagi/invforge) emulates inverters over
  Modbus TCP using captured device data, so I can test Network UPS Tools
  drivers without the hardware on my desk.
- [sigennut](https://github.com/miklosbagi/sigennut) is an experiment in
  getting NUT to see a Sigenergy battery as a UPS.

## Around the homelab

- [ha-hu-energy-tariff](https://github.com/miklosbagi/ha-hu-energy-tariff)
  adds Hungarian electricity tariffs (A1, A2, B, H) to Home Assistant.
- [gluetrans](https://github.com/miklosbagi/gluetrans) updates Transmission’s
  peer port when Gluetun’s forwarded port changes.
- [haci](https://github.com/miklosbagi/haci) gets Home Assistant OS to trust
  a local CA. [ca-init-container](https://github.com/miklosbagi/ca-init-container)
  does the equivalent for Docker containers.
- [scripts](https://github.com/miklosbagi/scripts) is where the stuff too
  small for its own repo goes.

For notes and experiments from ancient times, see [miklosbagi.com](https://miklosbagi.com/).
