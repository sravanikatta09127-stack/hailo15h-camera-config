# Hailo15H Camera Configuration

This repository contains custom camera configuration scripts for Hailo15H.

## Features

- Hailo15H-only support
- IMX sensor detection
- Lens selection
- Resolution selection
- Medialib configuration switching

## Usage

Show help:

```bash
./setup_hailo_sensor.sh --help
```

Use a specific resolution:

```bash
./setup_hailo_sensor.sh --resolution 4k
```

Use a specific lens:

```bash
./setup_hailo_sensor.sh --lens-name theia_sl410m
```