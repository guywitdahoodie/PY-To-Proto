# PY To Proto

## Project Overview

PY To Proto is a Python-based library designed to bridge the gap between Python data structures and Google Protocol Buffers (Protobuf).

The library allows developers to define data schemas using familiar Python dataclasses or JSON Typedef (JTD) and dynamically convert them into Protobuf descriptors and message classes.

It also supports generating `.proto` files from these dynamically created descriptors, making it easier to integrate Python applications with systems developed in other programming languages.

## Key Features

- Converts Python dataclasses into Protobuf schemas.
- Supports JSON Typedef (JTD) schema conversion.
- Dynamically generates Protobuf descriptors.
- Creates native Protobuf message classes.
- Supports serialization and deserialization.
- Generates `.proto` files for cross-language integration.
- Eliminates the need for a traditional static compilation workflow.

## Technologies Used

- Python
- Google Protocol Buffers
- JSON Typedef (JTD)
- Python Dataclasses
- Pytest

## Installation

```bash
pip install py_to_proto
```

## Use Cases

- Python application development
- Cross-language data communication
- API and service development
- Structured data serialization
- Protobuf-based system integration

## License

MIT License
