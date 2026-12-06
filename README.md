# Little Haven Labs

I'm Robert Little. I design and build hardware and software at home and on the bench with a team of Grok bots I direct.

I've used Grok CLI since it launched and Grokbox since it was released. With Grok I've designed circuit boards, 3D models, a rover, and enclosures, and written software in many different languages.

## What I'm building

- **Motor-control network.** My own motor-control network, with custom node boards, a Raspberry Pi host, and my own firmware. Grok helped me design the node boards. The boards are produced and working on my bench.
- **Indoor rover.** A small 3D-printed rover that will run on that network. Grok helped me design the rover model, and the chassis is printing now.
- **JARVAS (Jetson-Assisted Residential Voice Automation System).** My local house assistant runs on Jetson boards at home, with a Rails manager on my Mac. Grok helped me design and build a simple iPhone app for it, and I use it from anywhere over Tailscale.
- **Lantern Brain.** A walkway of lanterns that light up and follow you as you walk. Grok helped me design the weatherproof 3D-printed enclosures. Code: [lantern-project](https://github.com/robertleelittleiii/lantern-project)
- **Custom Ender 3 Pro.** With Grok's help I rebuilt it with a dual print head fed straight from the top, a nozzle cam, and a Raspberry Pi. When the Pi cut power mid-print on an error, the printer's current kept fusing the latching relay, and replacements were too expensive, so my bots and I designed and built a solid-state relay instead.
- **CFS RFID programmer.** I modified the open-source CFS programmer to work with the RFID built into my Creality printers, so I can tag filaments and materials. My fork fixes the material codes so PETG, ABS, and TPU spools no longer show up as PLA. Code: [cfs-programmer](https://github.com/robertleelittleiii/cfs-programmer)
- **Grok jobs dashboard.** A local dashboard that shows what all my Grok bots are working on, and through Tailscale I can watch it from anywhere. Each job type gets its own card, including a 3D viewer for board designs and generated models. It pulls live status from my 3D printers, and I can send a model to my Creality printer remotely.
- **Serial sniffer.** An ESP32 tool I built with my Grok bots that handles four protocols: plain serial, my custom motor-control network, I2C, and SPI. The bots also designed its box and switches.
- **Client project management.** I use Grok bots to project-manage one of my clients' Rails projects.
- **Custom MCP servers.** With Grok I built MCP servers that connect my bots to Apple Mail and Messages. My project manager bot checks them three times a day, tells me when work needs doing, creates my tickets, and runs my monthly billing using a custom LibreOffice template. A public example of my MCP work: [warp-memory-mcp](https://github.com/robertleelittleiii/warp-memory-mcp)

## Other public work

- [silverweb_cms](https://github.com/robertleelittleiii/silverweb_cms), the Rails CMS I built and use for client sites.

Some of these projects aren't public yet. I'll add links here as they are.
