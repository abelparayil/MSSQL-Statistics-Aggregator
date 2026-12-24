# SQL Statistics Parser

Paste the messages SQL Server prints with `SET STATISTICS TIME, IO ON` and get the totals for the whole batch, so you don't have to add up each statement by hand.

**[Open the tool](https://abelparayil.github.io/MSSQL-Statistics-Aggregator/)**

<a href="https://abelparayil.github.io/MSSQL-Statistics-Aggregator/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dark.png">
    <img src="docs/screenshot.png" alt="SQL Statistics Parser with sample data loaded">
  </picture>
</a>

## What it shows

- Total CPU time and elapsed time, in milliseconds
- Total logical reads
- Logical reads for each table, highest first

## How to use it

1. In SQL Server Management Studio, turn statistics on and run your query:

   ```sql
   SET STATISTICS TIME, IO ON;
   -- your query here
   ```

2. Copy everything from the **Messages** tab.
3. Paste it into the tool and select **Calculate totals**.

To see how it works first, select **Load sample**.

## How the totals are counted

- CPU and elapsed time include SQL Server's parse and compile times as well as execution times.
- Logical reads include LOB logical reads (large text and binary columns).
- The tool reads the English output of SQL Server.

## Privacy

Everything runs in your browser. What you paste or type is never sent to a server.

## Run it locally

The whole tool is one file with no build step. Download `index.html` and open it in a current version of Chrome, Edge, Firefox or Safari. It only goes online to load its fonts, and falls back to system fonts without a connection.

## Related tools

- [PPLIO Universal Sync Tester](https://github.com/abelparayil/PPLIO-API-Request-Creator): build and sign test payloads for the PPLIO sync endpoints
- [API Payload Decoder & Verifier](https://github.com/abelparayil/PPLIO-API-Payload-Decoder-Verifier): decode a Base64 API payload and verify its HMAC-SHA256 hash
- [Encrypted Storage Data Decryptor](https://github.com/abelparayil/PPLIO-Encrypted-Storage-Data-Decryptor): decrypt AES-GCM strings from browser local storage into readable JSON

## License

This project is licensed under the [MIT License](LICENSE).
