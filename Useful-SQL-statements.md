Get tickets/orders:
```sql
SELECT
    o."Id" as "Order Id"
    ,o."CreatedAt" as "Order Placed At"
    ,u."Name" as "Order Placed By"
    ,o."AmountPaidCents" as "Order Paid Amount"
    ,t."Id" as "Ticket Id"
    ,tt."Name" as "Ticket Type"
    ,t."TicketName" as "Badge Name"
    ,t."LegalName" as "Legal Name"
    ,t."PreferredName" as "Preferred Name"
    ,u."Email" as "Order Account Email Address"
    ,t."EmailAddress" as "Ticket Holder Email Address"
    ,t."DateOfBirth" as "Ticket Holder Date of Birth"
    ,t."MealRequirements" as "Meal Requirements (flags)"
    ,t."KnownAllergens" as "Medical Requirements"
    ,t."CabinGrouping" as "Cabin Preferences"
    ,t."AcceptedTermsAndConditions" as "Accepted T&C"
FROM
    "Tickets" t
JOIN
    "TicketTypes" tt ON t."TicketTypeId" = tt."Id"
JOIN
    "Orders" o ON t."OrderId" = o."Id"
JOIN
    "Users" u ON o."OrderedById" = u."Id"
```

Total quantity of tickets ordered:
```sql
SELECT
    tt."Name"
    , COUNT(t)
FROM
    "Tickets" t
JOIN
    "TicketTypes" tt ON t."TicketTypeId" = tt."Id"
GROUP BY
    tt."Name"
```

Quantity of tickets with at least partial payments:
```sql
SELECT
    tt."Name"
    , COUNT(t)
FROM
    "Tickets" t
JOIN
    "TicketTypes" tt ON t."TicketTypeId" = tt."Id"
JOIN
    "Orders" o ON t."OrderId" = o."Id"
WHERE
    o."AmountPaidCents" > 0
GROUP BY
    tt."Name"
```