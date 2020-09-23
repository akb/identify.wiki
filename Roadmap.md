# Status: Pre-v0

I'm currently working towards v0.

## v0: Prototype

Identify is ready to accept outside contributions. It will not yet be considered production-ready, but will have enough functionality to be capable of use in production. At this point, Identify can secure JSON APIs and traditional websites but still relies on public CAs for trust and server-certificate-based TLS for confidentiality. Identities may be referenced using UUIDs or string aliases and provide a passphrase as an initial challenge to authenticate. The API has stabilized and begins adhering to semver.

* Self-hosted app protected by Identify for dogfooding
* Authentication challenge service
* Secret store service
* Client token libraries for Go, JavaScript, Python
* v0.0.1 REST API spec
* Comprehensive test harness
* CLI-based installer
* Web-based admin interface
* Better-than-average UX

## v1: Public Release

Identify is ready for use in production to secure web-based systems. It is hardened and provides features competitive with industry-leading web/cloud auth solutions.

* Certificate authority service
* Hardened
* MFA
* FiDO/YubiKey integration
* Hardware security module integration
* (Maybe) LDAP integration
* Industry-leading UX

## vNext: Next Generation

Identity can operate as a peer in a fully-distributed network. Every node provides its own root cert that can be cross-signed by mutual peers enabling CIA without certificate authorities.

* Password store
* Web-of-trust-based security
* Ready for next-generation of peer-to-peer network apps
* Can operate at edge using TURN/STUN
* Integration with blockchain networks (i.e. Ethereum)
* Integration with Matrix