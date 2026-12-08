# Agent sandbox architecture visuals

Six editorial animations for the article "i compared 4 agent sandboxes so you don't have to guess which one's safe."

Each GIF is 1200 x 720, 80 frames, 10 fps, 8 seconds, and loops indefinitely. Editable, self-contained SVG sources embed Geist and Geist Mono fonts and official project logo assets. These are architecture illustrations, not exploit experiments, measured performance benchmarks, or safety rankings.

| Article slot | Animation | Editable source |
| --- | --- | --- |
| docker-internals | [GIF](gif/docker-internals.gif) | [SVG](svg/docker-internals.svg) |
| gvisor-internals | [GIF](gif/gvisor-internals.gif) | [SVG](svg/gvisor-internals.svg) |
| kata-internals | [GIF](gif/kata-internals.gif) | [SVG](svg/kata-internals.svg) |
| firecracker-internals | [GIF](gif/firecracker-internals.gif) | [SVG](svg/firecracker-internals.svg) |
| same-attack | [GIF](gif/same-attack.gif) | [SVG](svg/same-attack.svg) |
| workflow-layers | [GIF](gif/workflow-layers.gif) | [SVG](svg/workflow-layers.svg) |

## Sources and scope

- Docker: https://docs.docker.com/engine/security/
- gVisor: https://gvisor.dev/docs/architecture_guide/intro/
- Kata: https://raw.githubusercontent.com/kata-containers/kata-containers/main/docs/design/architecture/README.md
- Firecracker: https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md
- airgap visual identity and logo: https://www.useairgap.dev

Official logo URLs are recorded in `logo-sources.json`. Logos retain their original colours and proportions. Project names and marks belong to their respective owners. Embedded Geist fonts are from the previously supplied airgap visual assets.

The same-attack table assumes intended configuration and no relevant compromise. A credential deliberately exposed to permitted workload code is readable regardless of runtime. Egress depends on deployment policy. MCP is an interface, not an isolation boundary. Local Docker does not become remote execution or a microVM.

## Validation

Multi-frame GIF format, indefinite loop metadata, 8-second duration, dimensions, changing frames, file sizes and SVG XML were checked. All SVG text fits the canvas. Mid-cycle frames were visually inspected. Hashnode upload and playback have not been tested. No article was published.
