# Extendivo SafeDoc x402 Example

Secure PDF text extraction and document processing
for autonomous AI agents and automated workflows.

Retrieve structured document content from public PDF
resources without managing PDF processing infrastructure.

## API

- Endpoint: https://api.extendivo.com/v1/safe-doc
- Method: POST
- Price: 0.010 USDC per request
- Protocol: x402 v2
- Network: Base mainnet (eip155:8453)
- Payment scheme: exact
- No API key or subscription

## Features

- Remote PDF retrieval
- PDF text extraction
- Document metadata extraction
- SSRF protection
- Machine-readable document results
- Validated x402 payment requirements
- Coinbase Bazaar extension forwarding

## Use cases

- AI agent document processing
- Research paper text extraction
- Public report processing
- Technical documentation extraction
- Automated document ingestion
- Retrieval-augmented generation workflows

## Install

    npm ci

## Unpaid preflight

    node index.mjs safe-doc

No wallet or private key is required.

The client verifies the price, network, USDC contract
and expected payment recipient.

## Configure paid requests

    cp .env.example .env

Set your wallet private key locally:

    PRIVATE_KEY=0xYOUR_PRIVATE_KEY_HERE

Never commit your private key or .env file.
Use a dedicated wallet with limited funds.

## Execute a paid request

    node index.mjs safe-doc --pay 0.010

## Example request

    {
      "url": "https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf"
    }

The included example uses a publicly available W3C
test PDF document.

## Document processing scope

Extracted content must be treated as untrusted data.

Text extraction quality depends on the source PDF.
Do not assume that extraction guarantees complete
content recovery, factual accuracy or document authenticity.

## Payment safety

- Unpaid mode is the default.
- Explicit payment approval is required.
- Unexpected payment requirements are rejected.
- HTTP redirects are not followed by the payment client.
- Uncertain payments are never automatically retried.
- Review settlement status before authorizing another payment.
- Reported settlement is not independent on-chain verification.

## Official resources

- Website: https://extendivo.com
- Documentation: https://api.extendivo.com/docs/
- OpenAPI: https://api.extendivo.com/portfolio/openapi.json
- Portfolio: https://github.com/Extendivo/extendivo-apis

## Repository scope

Public client integration example only.
The hosted API implementation remains proprietary.
