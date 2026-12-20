# Firma.dev TypeScript SDK

`@firma-dev/sdk` is the official TypeScript client for the [Firma.dev API](https://docs.firma.dev). It exposes the API's endpoints as typed methods with typed request and response models.

## Installation

```bash
npm install @firma-dev/sdk
```

The SDK needs Node.js 18 or later and is meant for server-side use.

## Quickstart

```typescript
import { FirmaClient } from "@firma-dev/sdk";

const firma = new FirmaClient({ apiKey: process.env.FIRMA_API_KEY });

const templates = await firma.templates.listTemplates();
console.log(templates);
```

Never hard-code an API key or commit it to source control. Load it from an environment variable or a secrets manager.

## Documentation

- [TypeScript SDK guide](https://docs.firma.dev/guides/typescript-sdk): authentication, common operations, pagination and error handling.
- [API reference](https://docs.firma.dev/api-reference): every endpoint, request and response.
- [API changelog](https://docs.firma.dev/guides/api-changelog): what changed in each version.

## Versions

The SDK version matches the version of the Firma.dev API it is generated from: SDK 1.46.1 is generated from API version 01.46.01. Each release is published to npm from this repository's GitHub workflow.

## About this repository

The code in this repository is generated from the published Firma.dev API reference. Changes come from the API reference, so pull requests to the generated code are not merged. For questions or problems, email support@firma.dev.

## License

MIT
