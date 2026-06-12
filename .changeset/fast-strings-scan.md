---
'@gql.tada/cli-utils': patch
---

Speed up turbo generation by skipping GraphQLSP call discovery for files that do not contain GraphQL-looking string-call documents, avoiding checker-backed import tracing for direct imports, and reusing duplicate document types within the same run.
