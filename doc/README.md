# Invoice Extraction Tool + AI LLM App

## Overview
This app allows users to upload invoice PDFs, extract structured data
with the Mindee client, store the results, and search or list invoices.

## Core workflow
1. User uploads an invoice PDF.
2. PDF is saved to storage.
3. PDF is parsed using the Mindee client.
4. Structured data is normalized and a CSV is generated.
5. Data is stored in the database.
6. Users can search invoices or list all invoices.

## Features
- Upload invoice PDF
- Persist raw PDF file
- Parse with Mindee client
- Generate CSV from extracted data
- Store data in DB
- Search invoices
- List all invoices
