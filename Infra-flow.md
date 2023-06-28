```mermaid
graph TD;
A((User Pull Request)) -->
B[GitHub Repo] --> C[GCP Cloud Repo - Sync from GH]
C <--> D[ACM ConfigController]
D --> E[Cloud Infrastructure]
```