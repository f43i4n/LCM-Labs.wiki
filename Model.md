
product:
  - productID
  - name
  - category
  - producer
  - weight
  - price

Allgemeines Message Model:
message
  - history []
  - body

Spezielle Message Body:
Supply Request
  - productID
  - amount

Supplier Offer
  - productID
  - amount
  - price

Offer Request (Expire 
  - offers: product []

Availability Check
  - products: { productID: string, amount: number }[]

Buy Message
  - products: { productID: string, amount: number }[]
  - address
  - creditCardNumber

Acknowledge Message
  - ack: { true }

Error Message
  - error: string
