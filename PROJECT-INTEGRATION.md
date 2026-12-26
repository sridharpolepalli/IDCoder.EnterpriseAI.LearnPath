# Project integration

All modules extend **Enterprise AI Operations Platform**.

## Shared models introduced in Module 01

- Customer: `CustomerId`, `Name`, `Tier`
- Order: `OrderId`, `Customer`, `Lines`, `Status`
- OrderLine: `Sku`, `Quantity`, `UnitPrice`
- InventoryItem: `Sku`, `Name`, `QuantityOnHand`

## Sample identifiers

- Customers: `CUST-01` Northwind Retail, `CUST-02` Contoso Cafe, `CUST-03` Fabrikam Foods
- Orders: `ORD-1001`, `ORD-1002`, `ORD-1003`
- SKUs: `SKU-TEA`, `SKU-MUG`

Later modules must keep these identifiers unless a lesson explicitly versions the contract.

## Configuration

```properties
OPENAI_API_KEY=
GROQ_API_KEY=
OPENAI_MODEL=gpt-6-luna
GROQ_MODEL=openai/gpt-oss-20b
GROQ_BASE_URL=https://api.groq.com/openai/v1
```

Never commit real keys.
