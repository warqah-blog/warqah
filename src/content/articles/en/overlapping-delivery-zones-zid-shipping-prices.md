---
title: "Why is the shipping price lower than expected in your Zid store? Understanding overlapping delivery zones"
description: "Understand how overlapping Zid delivery zones affect the customer-facing shipping fee, distinguish the fee from carrier cost, and test your coverage before changing checkout."
lang: en
category: "Shipping and e-commerce"
author: "Warqah Editorial"
published: 2026-12-30T00:00:00+03:00
image: "/images/warqah-zid-overlapping-delivery-zones-cover.png"
imageAlt: "Editorial illustration of a Saudi merchant reviewing a Riyadh map with two overlapping delivery zones, a parcel and an orange delivery van."
translation: "تداخل-نطاقات-التوصيل-في-زد"
---
A Riyadh merchant sets the customer-facing fee for one shipping method at SAR 27. Later, they create another delivery zone closer to their warehouse and set a fee of SAR 19. A few days later, they notice that a customer has paid SAR 19 when the team expected the larger fee. Is the shipping invoice wrong? Did a promotion change a price without the merchant's knowledge?

There may be a much simpler explanation: the customer's address falls within two active delivery zones connected to the same shipping method.

The [Zid Help Desk guide to delivery zones](https://help.zid.sa/en/logistics/zones) explains that when a shipping method is active in multiple zones and the customer matches overlapping zones, the customer sees the lowest shipping price among the matching zones. That behavior can be useful when you intentionally offer a lower fee to customers near a fulfillment point. It can also produce an unintended difference between the fee you expected and the amount your customer actually pays.

The issue is not just a setting on a dashboard. It concerns the relationship between the areas you can serve, the amount you collect for delivery, the shipping cost you incur, and the promise the customer sees at checkout. This guide explains how to review those relationships without unnecessarily dismantling a delivery setup that already works.

## First, understand what a delivery zone represents

A delivery zone identifies an area that your store serves and connects it to inventory locations and shipping methods. The official Zid documentation distinguishes three zone types that merchants can currently create through the dashboard: city zones, road-distance zones and aerial zones. They represent different ways of defining where a service can be offered, not interchangeable names for the same setting.

A city zone is useful when an existing courier prices or covers shipments according to city boundaries. A road-distance zone describes a reachable distance along roads from one warehouse. An aerial zone uses a straight-line distance around one inventory location. Your merchant might want a simple local fee for an area around a warehouse, or a delivery method whose realistic journey length matters more than the apparent distance on a map.

Consider two addresses at the same straight-line distance from your store. One may be a short drive through accessible streets, while the other requires a different road, an interchange or a diversion. A map radius on its own does not guarantee a delivery duration. The practical question for a store offering an urgent service is which ready parcels can actually be handed over and delivered within the service's operational conditions.

The number of inventory locations and shipping methods that the documented zone types support also differs. Zid describes city zones as allowing one or more inventory locations and shipping methods, while road-distance zones use a single inventory location and method. An aerial zone creates its own local delivery option. Be aware that the Zones capability is being introduced gradually; if you cannot find the Zones page in your Logistics menu, the feature may not be available to your store yet. The ability to view and change it also depends on staff permissions.

Do not confuse this feature with the customized city pricing areas in the shipping method screen. The separate [Zid guide to shipping method details and customer prices](https://help.zid.sa/en/logistics/shipping-method-details) describes city assignments in that screen, with a city assigned only once per method there. That is not the same screen as delivery zones, where a shipping method can be enabled in multiple zones. Identifying which of the two areas of the dashboard you have changed is an important first step in troubleshooting a fee.

## How the lower fee can appear at checkout

Imagine that your store has a single method called Local delivery. You have connected it to two active zones. Zone A covers a broad area and charges SAR 27. Zone B covers a smaller area, partly inside the first, and charges SAR 19. A shopper enters an address in the overlap. When the relevant conditions for both zones are satisfied and both match the same method, the fee displayed to that shopper can be SAR 19 under the documented lower-price rule.

That does not mean Zid necessarily searches every courier in your account, automatically assigns the order to the cheapest courier, or removes every higher-priced service from checkout. The rule in the zones documentation addresses matching zones, particularly the case in which one method is activated in more than one zone. It does not establish a dispatch priority or guarantee which warehouse will fulfill the order. Your store still needs to verify the available methods, the inventory that will supply the item and the actual delivery arrangement.

Similarly, a separate local delivery option created in an aerial zone should not automatically be treated as a duplicate of your national parcel carrier. Depending on your setup, these may be distinct delivery methods that the buyer can select. Review the real choices at checkout instead of assuming a difference in zone name is enough to distinguish two services.

The figures in this example are hypothetical, not published Zid or courier rates. In practice, the calculation may depend on the address, the inventory location, the type of pricing selected and the contents of the cart. A fixed-rate example cannot establish what a particular weight-based or distance-based method will charge for a particular order. That is why a controlled checkout test is more useful than comparing two starting rates in a settings screen.

## The customer's shipping fee is not the merchant's shipping cost

This distinction is the heart of the problem. Your customer-facing shipping fee is the amount the buyer pays under your store's commercial policy. Your cost of delivery is the amount your store bears under its shipping contract or its own delivery operation. Those numbers can differ, even when the customer and merchant see the same method name.

Suppose a carrier charges the merchant SAR 23 for a shipment, including VAT, and both example customer fees are also expressed on that same tax-inclusive basis. If the customer pays SAR 19, the store covers a SAR 4 shipping difference before other charges. If the customer pays SAR 27, the initial difference is SAR 4 in the other direction, again before other charges.

That does not automatically tell you the profit on the order. The margin earned on the products may comfortably cover a shipping subsidy; payment processing, packaging, a second carton or a return may change the outcome. Whatever you include in your calculation, compare prices on a consistent tax basis. If one quote excludes VAT and another includes it, normalize the figures first. For accounting purposes, a merchant that is able to recover VAT should also consider the appropriate tax treatment rather than treating every amount collected or paid as operating revenue or cost.

A useful initial calculation is the customer shipping fee minus the delivery cost the store bears, expressed on the same basis. Track the other relevant charges separately. This helps you see whether a disappointing shipping margin originated in a zone configuration, a different package weight, or an expense that should not be attributed to the carrier's base price.

If twenty shipments a week qualified for the two matching zones and customers were charged SAR 19 instead of the intended SAR 27, the difference in collected delivery revenue would be SAR 160 before any other changes. That is a simple scenario, not a prediction. A lower fee might also encourage shoppers to complete additional profitable purchases. Measure actual results rather than assuming either that a lower fee is always a poor decision or that every additional order covers the lost shipping revenue.

## When an overlap is an advantage

When deliberately designed, an overlapping service area can be a sensible way of serving nearby customers. Take a gift and stationery shop that has ready stock inside Riyadh. If its delivery provider offers a genuinely economical service close to the shop and the store has a sound contribution calculation, it may want to extend that advantage to shoppers near the fulfillment point. A broader area can retain its ordinary fee, with shoppers in the overlap receiving a more attractive one.

There is another scenario where the apparent advantage can cause problems. The merchant intends to charge one amount for ordinary shipping and another amount for urgent delivery, but links the same method to two overlapping areas. The names sound like two separate services to the team even though the checkout configuration is using the same method. If both zones match the customer, the lower-price behavior may defeat the intended distinction.

The solution is not necessarily to eliminate the overlap. First decide whether you are creating a geographic discount on the same delivery method or a genuinely different option. A priority service is a different commercial promise: it has its own eligibility, operating constraints, and expected delivery window. It should not exist just as a more expensive label in two zones competing for the same method.

It is also important to consider shoppers who only qualify for one of your zones. If you disable a cheaper zone during a busy week, will its customers still be able to order using your regular shipping? If some addresses lose all their matching methods, you may have inadvertently prevented sales rather than corrected a fee. Treat changes in coverage as commercial decisions, not merely as adjustments to a visual map.

## A practical checkout test before changing your delivery settings

Create a short inventory of current zone configurations. For each relevant zone, record its name, type, linked warehouse or inventory location, enabled methods, customer pricing model, and fee. Add a separate column for the carrier cost from a confirmed agreement, or mark the cost as unverified. Note the date the information was checked, because the fees and service arrangements may change.

Next identify several representative locations. You need at least one address matching only the first zone, one matching only the second, one in the overlap, and one outside both. Use test address scenarios without unnecessary personal customer information. Choose an available item from the intended fulfillment location and review the pre-payment checkout experience. Where a preview or test store is available, use it instead of making real purchases or generating shipping documents.

For each case, record the shipping method as shoppers see it, the shown fee, and any discrepancy between the shown and expected result. If weight-based fees apply, repeat the exercise with a different eligible cart weight so you can distinguish a change in price caused by the cart from one caused by geography. If a method accepts cash on delivery, inspect the relevant customer-facing charge separately. Do not assume that a cash-on-delivery fee is automatically governed by the same lower shipping-price rule.

A practical test instruction might read: use one ready item, one specified inventory location and a location in the geographic overlap; both zones must be enabled and matched to the same Local delivery method. When that configuration applies, the anticipated fee in our hypothetical example is SAR 19. Write down the actual result and investigate a mismatch before editing another setting. The next test should change one variable at a time.

If you receive a higher fee than expected, check whether the lower-priced zone is active and whether the address truly belongs to that zone. Confirm the method is linked and the fulfillment location relevant. If a service disappears altogether, the [official delivery zones documentation](https://help.zid.sa/en/logistics/zones) identifies conditions that may affect zone status, such as inactive inventory, inactive shipping methods or incomplete configuration. A missing method is not necessarily a price problem.

You may discover that your original price was appropriate and the overlap was the intended discount. In that case, keep it and document the choice, rather than disrupting a workable checkout. If the overlap was accidental, compare the intended coverage with the current configuration and review the consequences of any change before confirming it. Test again afterward.

## Separate cost, service speed and fulfillment readiness

The cheapest delivery option is not necessarily the slowest. Nor does a more expensive choice necessarily provide a faster service. The connection between the fee, the service name and the expected timing should be clear to the customer and supported by what the store can actually fulfill.

Many merchants have both stock items and products that require personalization or production. A fast carrier cannot make a package available for pickup before the shop has assembled and packed it. If you sell custom gifts alongside ready-made presents, do not imply that an unfinished personalized product will arrive within hours solely because the customer's address matches a rapid-delivery zone.

Your staff also needs to know when a ready order can be collected and whether the provider has confirmed coverage. Warqah's earlier guide on [calculating the last order time for Riyadh delivery](https://warqah.blog/ar/articles/آخر-وقت-لطلب-التوصيل-اليوم-الرياض/) explains why the time the merchant needs to finish preparing an order must be considered separately from the time the delivery provider needs to transport it. Geography alone cannot remove that distinction.

As one option for a faster service alongside existing carriers, merchants can consider [ZAJEX in the Zid App Market](https://apps.zid.sa/ar-sa/apps/7242). Its Bullet service is designed for eligible orders inside Riyadh, with a delivery window of one to four hours from assignment to the driver. A merchant with a ready gift, accessory or other eligible packed parcel may benefit from offering that additional choice to a customer who needs it today.

That does not establish that every address displayed in a particular Zid zone, every parcel or every pickup time is automatically eligible for the service. Merchants should verify their own coverage, service configuration, costs and pickup readiness with the provider. Where rapid delivery is a genuine additional option, customers should be able to understand its conditions and choose it when needed, while keeping their regular shipping option.

## Review the actual results after the change

Set aside a short weekly review for the orders in your overlap, especially when you are rolling out a new delivery option. Check that the order was successfully accepted and that its recorded shipping fee matches the policy you decided to offer. Compare the collected fee with the amount invoiced or incurred for the shipment. Review readiness at the fulfillment location, delivery time, failed deliveries and cancellations.

If urgent orders are selling but many of them are not packed by the time they should be handed over, the key improvement may be the way you prepare those orders rather than the shape of the zone. On the other hand, if the team has enough ready stock and can handle a targeted pilot without causing delays elsewhere, the checkout option may be a valuable addition.

Start with a manageable set of eligible products and a service area you can actually support. When you expand or alter pricing, keep a dated record of what changed. Orders taken under different fee configurations should not be pooled as though they all received the same offer. That way you can compare customer choices and contribution accurately.

Ask three questions at the end of the first week: are customers selecting the service for a meaningful reason, do the fees and operational costs fit your margins, and can the team consistently perform what the checkout page promises? If a planned lower price is popular and sustainable, the overlap can be an advantage. If the fee is unexpectedly low, review the matching zones and the intended shipping method before deciding how to correct it.

## The takeaway

Overlapping delivery zones in Zid need not indicate a fault. Where matching zones apply to the same shipping method, a lower customer-facing fee can be the expected outcome. Review the geographic coverage and associated inventory, make the fee deliberate, and keep the customer's shipping charge separate from the cost the merchant pays. Test several locations and cart scenarios before making a live change.

The goal is not to make every shipping price the same, or to make the lowest one win at all costs. It is to let shoppers choose a delivery option suited to their needs while ensuring that the delivery promise and its actual cost are understood by the store.

## Frequently asked questions

### Is the delivery zones feature available to every Zid merchant?
Zid describes the rollout as gradual. If you do not see Zones in your Logistics menu, the feature may not be available to your account yet. Confirm availability and staff permissions in your own dashboard.

### If two zones overlap, will Zid hide every more expensive shipping company?
No such conclusion follows from the documented zone rule. It addresses the lowest shipping price among matching zones, particularly when one method is activated across multiple zones. It does not establish that other distinct methods disappear or that a parcel is automatically assigned to the cheapest courier.

### Does the lower fee mean the store loses money?
Not necessarily. Check the actual carrier charge, the amount collected from the buyer, product margins, packaging and other relevant expenses before deciding whether the shipping subsidy is sustainable.

### How can I test an overlap?
Hold the item and inventory location constant and compare checkout at locations in each zone alone, in their overlap, and outside both. Where relevant, verify cart weights and payment method charges as separate variables. Record what is actually displayed before changing settings.

### Can I keep regular shipping and offer a faster option?
Yes, when your store and delivery arrangements support it and the orders are eligible. Distinguish the additional service by its actual fee, delivery window and coverage, and verify the experience for shoppers before advertising it.
