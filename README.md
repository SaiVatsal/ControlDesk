# ControlDesk

A Windows remote-desktop project with client code, signaling infrastructure, documentation, build scripts, and tests.

## Start here

- [User guide](docs/USER_GUIDE.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Installation](docs/INSTALLATION.md)
- [Security design](docs/SECURITY.md)
- [Networking](docs/NETWORKING.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Release validation checklist](docs/RELEASE-TESTS.md)

The documentation describes controller and host roles, attended connections, and trusted-device access. Build and validate the relevant workflows on Windows before relying on them.

## Build from source

The build script targets Windows and .NET 10.0. Install the required SDK and use PowerShell:

```powershell
git clone https://github.com/SaiVatsal/ControlDesk.git
cd ControlDesk
.\scripts\build.ps1 -Configuration Release
.\scripts\test.ps1
```

The repository also includes [publish](scripts/publish.ps1) and [packaging](scripts/package.ps1) scripts. Read them before creating a distribution.

## Deployment

Signaling and relay configuration lives in [deployment/](deployment/). See the [deployment guide](docs/DEPLOYMENT.md) for its setup. Example domains and configuration values must be replaced for a real deployment.

## Scope and validation

This README is an entry point to the source and existing documentation. It does not certify production readiness, security properties, or cross-network connectivity. Windows builds, device access, and deployment behavior require their own validation.

The original project documentation identifies the distribution license as MIT; a standalone license file is not committed at the repository root.

Report reproducible problems through [GitHub Issues](https://github.com/SaiVatsal/ControlDesk/issues).
