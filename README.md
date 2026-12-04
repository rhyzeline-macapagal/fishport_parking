# Mercedes Municipal Fishport Parking System

## Project structure

```text
parking/
├── schema.sql
├── api/
│   ├── {index.php,.htaccess,auth.php,billing.php,database.php,config.sample.php}
│   ├── tests/billing_test.php
│   └── tools/generate_hash.php
└── web/
    ├── app/
    │   ├── login
    │   ├── entrance
    │   ├── exit
    │   ├── lost-ticket
    │   ├── dashboard
    │   ├── transactions
    │   └── settings
    ├── components/
    ├── lib/
    └── .env.example
```

## API summary

- `POST /api/auth/login`
- `POST /api/tickets/entry`
- `GET /api/tickets/{token}`
- `POST /api/tickets/{token}/checkout` with `confirm_payment: false` for a preview or `true` to close the ticket
- `POST /api/tickets/lost`
- `GET /api/dashboard/stats`
- `GET, PUT /api/rates`
- `GET, POST /api/users` (admin settings)
- `GET /api/transactions`

The QR code contains only a 32-byte random ticket token. Plate numbers and database IDs are never encoded in the QR payload.
