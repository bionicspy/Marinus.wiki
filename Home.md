Welcome to the Marinus wiki!

```mermaid
graph TD
    RDB[(Remote MongoDB)] <--> SYNC
    subgraph Remote Deployment
            R[Remote Probes] --> RBB[(Remote MongoDB)]
    end
    U[Users] --> |SAML|P[Proxy]
    U[Users] --> |authN|F[Federation]
    R[Remote Probes] --> |Acitve Scans|I[External Facing Infrastructure]
    L[Local Collectors] --> E[External Data Sources]
    I[External Facing Infrastructure] -.-> |public info about|E[External Data Sources]
    subgraph Local Deployment
        L[Local Collectors] --> LDB[(Local MongoDB)]
        P[Proxy] --> W[Web UI]
        W[Web UI] --> LDB[(Local MongoDB)]
        SYNC <--> LDB[(Local MongoDB)]
    end
    W[Web UI] -.-> |trust|F[Federation]
```