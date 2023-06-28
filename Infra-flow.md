```mermaid
graph TD;
A((User Pull Request)) -->
B[GitHub Repo] --> C[GCP Cloud Repo]
C <--> D[ACM ConfigController]
D --> E[Cloud Infrastructure]
```