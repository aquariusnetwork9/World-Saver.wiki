# Installing

World Saver is a proxy plugin. Nothing goes on your Minecraft client.

## Pick the right jar

Each jar is built for one proxy and one Minecraft version. Get it from [Releases](https://github.com/aquariusnetwork9/World-Saver/releases).

| Your proxy | Its Minecraft version | Jar |
| --- | --- | --- |
| ZenithProxy 3.8.x | 1.21.4 | `WorldSaver-<version>+zp.1.21.4.jar` |
| ZenithProxy 3.8.x | 26.3 | `WorldSaver-<version>+zp.26.3.0.jar` |
| AquariusProxy 5.13.x | 1.21.4 | `WorldSaver-<version>+ap.1.21.4.jar` |

The Minecraft version is the one in your proxy's release name, like `3.8.3+java.1.21.4`. A ZenithProxy jar won't load on AquariusProxy and the other way around.

## Install

1. Stop the proxy.
2. Put the jar in the `plugins` folder next to the proxy's `config.json`. Make the folder if it isn't there.
3. Start the proxy.

## Check it loaded

The proxy log shows this line on start:

```
World Saver ready for Minecraft 1.21.4
```

`worldsaver status` should answer. If it doesn't, see [Troubleshooting](Troubleshooting).

World Saver starts switched off. Turn it on with `worldsaver on`. See [Your first save](First-Save).
