# Translations

A translation is the anti-corruption layer. It maps one context's term to another's, so neither leaks into the other.

> **In DDD terms:** this is the anti-corruption layer that keeps another system's model out of yours. You've probably written one already, as a function that turns an API's response into your own types.

## Writing one

A translation is written like a [function](19-functions.md): it takes the other context's term and gives back your own. Here Billing turns Shipping's consignment into one of its own charges.

```croft
// in context Billing
translation ConsignmentToCharge(consignment: Shipping.Consignment): Charge =
  match consignment.goods {
    General(count) -> Charge.Freight(containers: count)
    Reefer -> Charge.Power(days: 20)
    Hazardous(class) -> Charge.Surcharge(class: class)
  }
```

Shipping still talks about consignments and Billing still talks about charges. Only the translation needs to know both.