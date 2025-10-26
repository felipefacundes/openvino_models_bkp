# OpenVINO Models for Music Separation in Audacity

## Overview

This repository provides pre-trained OpenVINO models specifically configured for music separation tasks in Audacity 3.7.1 with OpenVINO R4.2 integration. These models enable real-time audio source separation directly within Audacity, allowing users to isolate vocals, drums, bass, and other instruments from mixed audio tracks.

## Features

- **Optimized Performance**: Models are optimized using Intel OpenVINO Toolkit for accelerated inference
- **Multiple Source Separation**: Capable of separating vocals, drums, bass, and other instruments
- **Audacity Integration**: Seamlessly integrates with Audacity 3.7.1 through OpenVINO 2025.3 backend
- **Cross-Platform**: Compatible with various hardware architectures supported by OpenVINO

## Prerequisites

- Audacity 3.7.1 or later
- OpenVINO 2025.3 runtime
- Intel CPU with supported instruction sets (SSE4.2, AVX2, AVX512)

## Installation

### Package Installation

```bash
# Install the package using your preferred AUR helper
yay -S openvino-models

# Or manually with makepkg
makepkg -si
```

### Manual Installation

1. Download the `openvino-models.tar` file
2. Extract to the appropriate directory:
```bash
tar -xf openvino-models.tar -C /usr/lib/
```

## Model Specifications

The package includes the following pre-trained models for music separation:

- **Vocals Separation**: Isolate vocal tracks from mixed audio
- **Instrument Separation**: Separate individual instruments (drums, bass, guitar, etc.)
- **Background Removal**: Remove or reduce background elements
- **Stem Separation**: Split audio into multiple stems for advanced editing

## Usage in Audacity

1. Open Audacity 3.7.1
2. Load your audio file
3. Navigate to `Effect > OpenVINO > Music Separation`
4. Select the desired separation model
5. Configure parameters as needed
6. Apply the effect to separate audio sources

## File Structure

```
/usr/lib/openvino-models/
├── music_separation/
│   ├── vocals/
│   ├── drums/
│   ├── bass/
│   └── instruments/
├── configuration/
└── metadata/
```

## Dependencies

- `openvino` (>= 2025.3)
- Audacity (>= 3.7.1) with OpenVINO plugin support

## License

This package is distributed under the Apache License 2.0. See the LICENSE file for more details.

## Support

For issues and questions:
- OpenVINO Documentation: https://docs.openvino.ai/
- Audacity Support: https://forum.audacityteam.org/
- Package Issues: GitHub Issues page

## Contributing

Contributions to improve model performance or add new separation capabilities are welcome. Please ensure all models are compatible with OpenVINO 2025.3 and Audacity's plugin architecture.

## Version History

- **3.7.1_R4.2-2**: Updated models for improved separation quality
- **3.7.1_R4.2-1**: Initial release with basic music separation capabilities

## Acknowledgments

- Intel OpenVINO Team for the inference optimization framework
- Audacity Development Team for the plugin architecture
- The open-source community for continuous improvement contributions

---

*Note: This package requires proper hardware support for optimal performance. Performance may vary based on CPU capabilities and audio file characteristics.*
