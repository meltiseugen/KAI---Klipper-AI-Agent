# KAI ? your Klipper AI assistant

KAI helps you understand and troubleshoot Klipper and Kalico printers. Ask a question in the web app and KAI can bring together printer status, configuration, logs and hardware information to help you investigate the problem.

> **Frontend support:** Mainsail is currently the only supported frontend integration. KAI also has its own web app, which you can open directly at your configured KAI URL (typically `http://<printer-host>/kai/` when the reverse proxy is configured). Other frontend integrations are not currently supported.

## What you can do

- **Investigate printer issues:** explore logs, printer status and host diagnostics with an assistant that can explain its findings and supporting evidence.
- **Get configuration help:** ask for configuration suggestions and review proposed changes alongside checks and manual verification steps.
- **Build printer knowledge:** describe your hardware and let KAI research reference material for your components.
- **Keep context:** revisit investigations and retain confirmed printer information for future conversations.
- **Choose your workflow:** use Chat for questions or Debug for a more diagnostic starting context.

KAI's printer access is read-only. Configuration proposals are for your review; you make printer changes yourself. Chat and Debug require a configured OpenAI API key.

## Take a look

### Investigations

![KAI conversation showing an example printer investigation](docs/images/chat.png)

### Printer knowledge

![KAI printer knowledge screen for adding hardware details](docs/images/printer-knowledge.png)

*Screenshots show the actual app with example data in an isolated preview; no live printer or AI provider was connected.*

## Get started

KAI runs on the Linux host with Moonraker. Put this repository on the host and run the guided installer:

```sh
sh install.sh
```

The installer guides you through setup, including the OpenAI provider, Moonraker connection and optional Mainsail navigation link. Follow the [host installation guide](docs/HOST_INSTALL.md) for prerequisites, download instructions and setup details. Once installed, open KAI from Mainsail or use the configured direct URL.

KAI is an early-stage project. See the [roadmap](BACKLOG.md) for planned work and the [documentation](docs/README.md) for installation, configuration, security and development guides.
