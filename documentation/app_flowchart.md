flowchart TD
  A[User visits site] --> B{Choose Sign In or Sign Up}
  B --> C[Render Sign In Page]
  B --> D[Render Sign Up Page]
  C --> E[User submits sign-in form]
  D --> F[User submits sign-up form]
  E --> G[Call Auth API Route]
  F --> G
  G --> H{Auth Success}
  H -->|Yes| I[Redirect to Dashboard]
  H -->|No| J[Show Error on Auth Page]
  I --> K[Render Dashboard Layout]
  K --> L[Render Dashboard Page]
  L --> M[Fetch Dashboard Data]
  M --> N[Display Dashboard Data]