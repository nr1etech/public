<div style="background: gray; padding: 20px">
    <img width="200" src="https://nr1e.com/images/logo-tagline.svg" />
</div>

# NR1E Public Monorepo

This monorepo contains NR1E public libraries, examples, and documentation. It aims to provide reusable
utilities and components to speed up development by reducing boilerplate code and standardizing common patterns.

## Structure

 - `.github/workflows` - Reusable CI/CD workflows
 - `logging` - Logging utilities
 - `lucia-adapter-dynamodb` - DynamoDB adapter for Lucia authentication library

The `@nr1e/adyen`, `@nr1e/aws`, `@nr1e/commons`, `@nr1e/gohighlevel`, `@nr1e/middesk`, `@nr1e/qwik-icons`,
`@nr1e/qwik-ui` and `@nr1e/usps` packages are no longer developed in this repository. They are still published to
[npm](https://www.npmjs.com/org/nr1e).

## Contributors

To have your changes merged into a release, you must generate a changset. From the root
of the project, you must issue the following command and answer the questions. It's 
recommended you do this with your changes, not after.

```bash
npx @changesets/cli
```
