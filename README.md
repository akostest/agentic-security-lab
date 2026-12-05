# Agentic Security Lab – Exploring and Securing Agentic AI Systems

## Overview

Agentic Security Lab is an Azure-based environment for experimenting with agentic AI architectures, exploring their security risks through simulated attacks, and demonstrating how security controls can reduce the potential impact of compromised or misbehaving AI agents.

It is a personal project.  

For a quick glimpse into its capabilities scroll down to PowerPoint slides.

The project provides a practical environment for building, testing and observing AI agents that interact with external tools, enterprise data sources and Azure resources.

The lab explores security across the entire agentic AI architecture, including identity, authentication, authorization, network boundaries, tool execution, data access and observability.

The environment is designed to support controlled security experiments and demonstrations, allowing different security configurations and control mechanisms to be explored and compared.

The lab is mapped to IBM's [Cost of a Data Breach Report 2026](https://www.ibm.com/downloads/documents/us-en/16dd90a741c46c2c) which provides valuable insights into the impact of AI on data breaches, drawing on research involving 602 breached organisations. 

![IBM report 2026](docs/releases/v1/images/IBM_report_2026_AI_related_breaches_by_incident_type.png)

## Theme

The lab is built around a hypothetical scenario in which an AI-powered agentic tool supports an organisation's Help Desk team in handling customer enquiries and performing day-to-day support activities. The Help Desk staff use the tool to retrieve customer information, access relevant documentation, investigate issues and perform selected operations through integrated backend systems. In its current design, the tool acts as an internal productivity aid for Help Desk personnel rather than a customer-facing application: customers interact with the Help Desk, while staff use the agentic tool to assist them in delivering support. A future direction for the project is to explore what it would take to expose the tool, or selected capabilities of it, directly to customers through a self-service interface, introducing additional considerations around identity, authorization, data isolation and the security boundaries required for externally accessible AI agents.

![Demo](docs/releases/v1/ppt/demo.gif)

## Releases

Each release has its own documentation folder. Diagrams in a release folder show only the components that belong to that release.


| Release                                 | Documentation                                                      |
| --------------------------------------- | ------------------------------------------------------------------ |
| [Release 1](docs/releases/v1/README.md) | Current release. Architecture, components, controls, and diagrams. |




## Planned for future releases

1. Separate React frontend
2. User authentication.
3. Support for both authenticated and unauthenticated interactions, but with different capabilities and toolset
4. Add agentic memory using Redis and explore related risks and attacks
5. Add APIM in front of model, agent and MCP APIs
6. Explore A2A and related risks and attacks.
7. Detect when agents deviate from their intended goals



## PowerPoint Slides

The following slides demonstrate selected Agentic Security Lab capabilities, security scenarios and architectural concepts.


| Slides                                                                                                                                           | Description                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| [Introduction to lab architecture](docs/releases/v1/ppt/Introduction-to-Agentic-Security-Lab-and-its-architecture.pptx)                          | Introduction to Agentic Security Lab and its architecture.                                            |
| [Direct Prompt Injection](docs/releases/v1/ppt/Direct-Prompt-Injection.pptx)                                                                     | Demonstration of a direct prompt injection attack and controls.                                       |
| [Indirect Prompt Injection - Data Modification Successful](docs/releases/v1/ppt/Indirect-Prompt-Injection-Data-Modification-Successful.pptx)     | Demonstration of a successful indirerct prompt injection attack resulting in data modification        |
| [Indirect Prompt Injection - Data Modification Unsuccessful](docs/releases/v1/ppt/Indirect-Prompt-Injection-Data-Modification-Unsuccessful.pptx) | Demonstration of an unsuccessful indirect prompt injection attack aiming to achieve data modification |
| [Indirect Prompt Injection - PII Exfiltration - Succesful](docs/releases/v1/ppt/Indirect-Prompt-Injection-PII-Exfiltration-Successful.pptx)      | Demonstration of a successful indirect prompt injection attack resulting in PII exfiltration.         |
| [Indirect Prompt Injection - PII Exfiltration - Unsuccesful](docs/releases/v1/ppt/Indirect-Prompt-Injection-PII-Exfiltration-Unsuccessful.pptx)  | Demonstration of a unsuccessful indirect prompt injection attack aiming to achieve PII exfiltration.  |
| [Forensic Analysis Agent](docs/releases/v1/ppt/Forensic-Analysis-Agent.pptx)  | Demonstration of an investigation and report using the Forensic Analysis Agent.  |




## Project Status

Agentic Security Lab is an evolving personal research and demonstration project.

New capabilities, security controls and experiments are added incrementally. The repository focuses on practical implementations and reproducible demonstrations rather than providing a production-ready enterprise AI platform.

Some components and controls may be experimental, incomplete or subject to change.

The current release is documented in [Release 1](docs/releases/v1/README.md).

## Disclaimer

Agentic Security Lab is intended for educational, research and security demonstration purposes.

The environment is designed to explore agentic AI security risks and defensive controls in a controlled setting. It should not be considered a production-ready reference architecture or deployed in production without appropriate security, operational and compliance reviews.

Always review the configuration, permissions, network exposure and security controls before deploying the environment.

## Development Notes

This project was developed with the assistance of an AI coding agent, with features introduced incrementally. My background is primarily in cybersecurity engineering, with some scripting experience rather than professional software development.

Although I have reviewed most of the code, bugs, inefficiencies and other issues may still exist. 

## Licensing

This project uses two licences, depending on the type of material:

- **Source code:** [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
- **Documentation and creative materials:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

The Apache License 2.0 applies to source code, while CC BY 4.0 applies to documentation, diagrams, illustrations, and other accompanying creative materials.