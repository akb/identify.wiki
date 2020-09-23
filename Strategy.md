# A 2-phase strategy for peer-to-peer authentication

## Phase 1: Integration

Initially, the software should be developed to replace existing auth systems and to strive to be the best example of any software with its feature set. This approach helps drive adoption by allowing it to enter a competitive market without friction as well as provides an opportunity to develop institutional knowledge about existing identity, trust, authentication, and authorization systems.

Concretely, this means that the initial product will enable Chain-of-Trust hierarchical certificates and authorities and will provide token-based auth for HTTP-based applications and services. Integrations with other platforms such as LDAP will also be considered.

## Phase 2: Migration

While the Phase 1 product has value, its primary purpose is to provide a running-start for the Phase 2 product. The primary purpose of the Phase 2 product is to drop the dependency on centralized authority for trust in authentication and confidentiality. The Web-of-Trust approach to authenticity enables trust through mutual peers in lieu of certificate authorities.