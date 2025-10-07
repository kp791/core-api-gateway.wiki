* Mandatory authentication using one or more mechanisms: OAuth2 (recommended for enterprise), JWT (for stateless token verification), API key (for machine-to-machine/service integration), or mutual TLS (for strong, certificate-based identity).
* Use centralized identity provider integration (e.g., OpenID Connect) to avoid custom login flows and provide single sign-on for enterprise users.
* Require HTTPS for all communication and enforce TLS 1.2+ for transport security.
* Rate limiting and request quotas per user/client to ensure fair usage and prevent overload.
* Implement auditing and observability at the gateway level (log every request, trace identities, and expose metrics).