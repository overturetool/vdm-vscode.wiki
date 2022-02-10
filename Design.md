# Overview
The extension implements a client-server architecture that uses the SLSP, LSP, and DAP protocols for communication. 
The client implementation is tightly coupled to VS Code, whereas the server implementation is fully decoupled from the client. 
The VDM language support is provided by the server as an implementation of [VDMJ](https://github.com/nickbattle/vdmj) with extended capabilities to support the protocols.
As a result of using the protocols, the server can be reused for any clients that support the protocols, and vice versa. 
Below is an overview of the components in the extension architecture:

<img src="https://github.com/jonaskrask/vdm-vscode/raw/development/documentation/diagrams/ExtensionArchitecture.svg" width="800">

Short description of the components:
- VS Code Components
  - **Generic DAP Client**: Handles the integration of the features enabled by the DAP protocol and provides the messaging infrastructure to handle the protocol on the client side.
  - **DAP Client**: Extends the Generic DAP Client to connect to the Debug Adapter on the server.
  - **Generic LSP Client**: Handles the integration of the features enabled by the LSP protocol and provides the messaging infrastructure to handle the protocol on the client side.
  - **SLSP Client**: Extends the Generic LSP Client with the messaging infrastructure to support the SLSP protocol.
  - **Syntax Highlighting**: Uses TextMate grammars to highlight VDM keywords.
  - **POG Functionality Support**: Implements the functionality to support the POG language feature enabled by the SLSP protocol.
  - **CT Functionality Support**: Implements the functionality to support the CT language feature enabled by the SLSP protocol.
  - **Translate Functionality Support**: Implements the functionality to support the translation language features enabled by the SLSP protocol.
- VDM Language Support Modules
  - **Debug Adapter**: Wraps the VDM Debugger to provide the debug functionality using the DAP protocol.
  - **VDM Debugger**: Provides the VDM debugger functionality.
  - **SLSP Server**: Wraps the VDMJ language support to provide it using the SLSP and LSP protocols.
  - **VDM Language Feature Support**: Provides the VDM language support functionality.

# SLSP Client Features
**_Missing description_**

<img src="https://github.com/jonaskrask/vdm-vscode/raw/development/documentation/diagrams/POGFeatureClassDiagram.svg" width="800">








