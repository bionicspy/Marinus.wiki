Welcome to the Marinus wiki!

```mermaid
graph TD
    subgraph Remote Deployment
            R[Remote Probes] --> RBB[(Remote MongoDB)]
    end
    U[Users] --> |SAML|P[Proxy]
    U[Users] --> |authN|F[Federation]
    R[Remote Probes] --> |Acitve Scans|I[External Facing Infrastructure]
    L[Local Collectors] --> E[External Data Sources]
    I[External Facing Infrastructure] -.-> |info collected about|E[External Data Sources]
    subgraph Local Deployment
        L[Local Collectors] --> LDB[(Local MongoDB)]
        P[Proxy] --> W[Web UI]
        W[Web UI] --> LDB[(Local MongoDB)]
        SYNC <--> LDB[(Local MongoDB)]
        RBB[(Remote MongoDB)] <--> SYNC
    end
    W[Web UI] -.-> |trust|F[Federation]
```