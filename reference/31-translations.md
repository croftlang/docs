# Translations

A translation is the anti-corruption layer. It maps one context's term to another's, so neither leaks into the other.

> **In DDD terms:** an anti-corruption layer sits between your context and another one, often an older system, so you can use its data without taking on its model. In other languages a translation is closest to a mapping function, such as one that turns an API's response into your own types. In Croft it can't call ports, so all it does is convert what it's given.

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