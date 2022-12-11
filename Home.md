Welcome to the Marinus wiki!

```mermaid
graph TD
    U[Users] --> |SAML|P[Proxy]
    U[Users] --> |authN|FIDP[IDP]
    R[Remote Probes] --> |Acitve Scans|I[External Facing Infrastructure]
    L[Local Collectors] --> E[External Data Sources]
    I[External Facing Infrastructure] -.-> |public info about|E[External Data Sources]
    E[External Data Sources] -.->|includes info|PCP[Public Cloud Providers]
    subgraph Local Deployment
        LCRON[Cron] -.-> |initiates|L[Local Collectors]
        LCRON[Cron] -.-> |initiates|SYNC
        L[Local Collectors] --> LDB[(Local MongoDB)]
        P[Proxy] --> W[Web UI]
        W[Web UI] --> LDB[(Local MongoDB)]
        SYNC <--> LDB[(Local MongoDB)]
    end
    W[Web UI] -.-> |trust|FIDP[IDP]
    RDB[(Remote MongoDB)] <--> SYNC
    subgraph Remote Deployment
        RCRON[Cron] -.-> |initiates|R[Remote Probes]
        R[Remote Probes] --> RDB[(Remote MongoDB)]
    end
    subgraph Federation Service
        FIDP[IDP]
    end
```