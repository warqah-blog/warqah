---
title: "Delivery time slots on Salla and Zid: how to fulfil the window your customer chooses"
description: "Learn how Saudi merchants can offer delivery time slots on Salla and Zid, confirm parcel readiness and delivery capacity, and avoid unsupported checkout promises."
lang: en
category: "Shipping and delivery"
author: "Warqah Editorial"
published: 2026-12-27T00:00:00+03:00
image: "/images/WARQAH-2026-12-26-delivery-time-slots-cover.png"
imageAlt: "A Riyadh merchant checks a calendar and clock beside a packed parcel and an orange delivery van."
translation: "اختيار-موعد-التوصيل-في-سلة-وزد"
---
Imagine a gift store offering a delivery window for Thursday afternoon. A shopper pays for a box of gifts and selects 4–7 pm because the recipient will be home. On Thursday morning, the merchant discovers that the gift card still needs to be written, or that the delivery team has already committed its capacity to another part of Riyadh. What looked like a convenient checkout feature has become a promise that nobody is in a position to fulfil.

The problem is not allowing customers to select a time. It is the difference between a time a customer selects and a time an operation can actually deliver. **A delivery window shown at checkout must be connected to order preparation, stock at the location that will dispatch the parcel, and real delivery capacity.** A form field, a date calculated by the storefront, and an agreed time-window service are different tools. A successful booking interface does not establish a reserved courier or a ready parcel.

This guide explains how Saudi online stores on Salla or Zid can make delivery appointments useful without promising a service that their carrier does not support. It is intended for merchants selling gifts, small ready-to-ship goods, customised products and other orders where the customer cares about the time of arrival.

## First distinguish three kinds of delivery timing

**Delivery as soon as possible.** The shopper pays for a faster service for a parcel that is ready to go, rather than selecting a guaranteed hour. Examples include a forgotten gift or a small replacement part an electrician needs that afternoon. A service with a delivery duration of a few hours does not automatically mean a driver can wait until seven or arrive at precisely five.

**Preferred appointment.** A customer requests Thursday afternoon, for example. The merchant captures that preference and checks if it can be fulfilled. If nobody has confirmed the capacity, the request should be described as a preference subject to confirmation, not a guaranteed appointment. A date field alone should not make the shopper believe a carrier is already allocated.

**Confirmed delivery window.** The merchant can prepare the order and get it from the dispatch location to the recipient in a specified window. That might be operated by its own delivery team or by a carrier that actually supports the agreed arrangement. Before offering a confirmed window, establish how reservations are counted, how a full window is removed from availability, and who handles changes to an already-confirmed booking.

Try to offer one clear kind of delivery timing per service. Do not advertise instant delivery at an exact future time unless both parts of that offer are supported by the real workflow.

## What a Salla checkout appointment does

Salla's [cart order-options guide](https://help.salla.sa/article/إعداد-خيارات-الطلب-في-السلة/pxpzpi5ujxdglq2ex62sk2qa) documents additional order fields, including an appointment field. Depending on the configuration, a merchant can set days or date-and-time options, manage booking controls, and exclude certain appointments. The guide, updated in December 2026, says this order-options feature is available on Salla Pro and Special plans.

The key distinction is that it is a storefront order option. It does not by itself establish that an external delivery app received the selected time or reserved a vehicle to deliver the order. The field could be appropriate for scheduling a service, planning production, or collecting a shopper's preferred delivery time.

If you are considering using the appointment field for deliveries, take these four steps before using it with customers:

1. Decide whether the field represents the requested preparation time, the delivery window, or a preference requiring confirmation. Give it a label that reflects precisely that meaning.
2. Review a test order and verify that the preparation team can see the date and period before the parcel is handed over.
3. Check what happens if an order is placed for an address outside the cities with appointment-based delivery. A general cart field must not accidentally create a promise to customers outside the relevant area.
4. Check whether the delivery method itself supports the requested appointment and how the selected information is passed into the operational workflow. If the association is not supported, use an explicitly conditional preference or keep the feature unavailable until the process is ready.

The same documentation says the order-options feature is not available in Mahally, quick purchase or product landing pages. A merchant also cannot add the appointment field to a manually created order; the customer supplies it. Treat those channels separately. A storefront might have a perfectly usable appointment option in its normal checkout but no such input for a different order channel. Do not invent a chosen time for an order that never asked the buyer to supply one.

Gifts introduce a second dependency. A buyer's gift message is not confirmation that the intended recipient has accepted the gift or provided a delivery address. Salla's [physical and digital gifting documentation](https://help.salla.sa/en/article/gifting-system-send-digital-physical-gifts/jdp7jsgo6axct2md8yce6lcn) explains the recipient-confirmation and address steps for the native physical-gift flow. If your store uses that particular flow, verify completion before dispatch. If your store instead sells a standard product with a gift-message field, confirm the recipient through your established order process rather than assuming the native gift flow is enabled.

## How time windows work in Zid's local-delivery settings

Zid's [local delivery and store pickup guide](https://help.zid.sa/ar/logistics/local-delivery) describes a different approach. For local delivery options, eligible merchants can show a calculated delivery date or allow a shopper to select a period. Depending on the mode, options include the earliest day, a cut-off for the automatic-date mode, an optional daily order limit, and configured days and delivery periods. Access depends on the merchant's plan and permissions.

Importantly, Zid's guide distinguishes these local-delivery settings from shipping-company services. Do not assume that turning on a local delivery scheduling feature changes the behaviour of every integrated shipping app. Check which checkout option the customer is selecting, how their selected time appears in the order, and which delivery team will actually receive the parcel.

Start in a city where your actual dispatch location is confirmed. Use familiar period labels such as afternoon or evening, with clear beginning and ending times. Exclude days when the service cannot operate. Do not take the example limits shown in platform documentation as delivery capacity for your own company. A daily order limit may help in an automatic-date workflow; several separate delivery windows still require operational coordination if they share the same delivery team.

Compare the date shown to a shopper in checkout with the date recorded on the shipping card in a test order. Then examine what the warehouse team can see, and whether the service that will receive the parcel can honour the interval. Successful data entry is only the first part of the test. A date printed on an order is not proof that a parcel will arrive by that date.

## Set availability using your real capacity

A merchant should not use the number of slots displayed on a calendar as the capacity of its operation. Start with three constraints:

- How many orders the dispatch team can finish preparing and packing before the departure needed for that interval.
- How many parcels the delivery team or agreed carrier can actually deliver during that interval, given the relevant service areas.
- What types and sizes of parcels can be accepted, and whether any of those orders need special handling.

Here is a worked fictional example. A gift store can finish eight boxes before 4 pm. Its delivery team confirms that six parcels can be delivered between 4 pm and 7 pm in the relevant area. The store might make only five appointments available at first, preserving room for one operational exception. That is not a recommended standard number for all stores; it illustrates why the lower real constraint and a sensible buffer should determine what can be sold.

When the window fills, offer the next available window. Do not accept several additional appointments in the hope that a rush delivery service will solve the problem at the last minute. If an external carrier cannot confirm future delivery windows, capture the preference subject to confirmation or offer a separate fastest-available service for ready orders.

It is equally important to avoid delaying preparation because the customer chose a later delivery appointment. Assign an internal time for stock verification, assembling the order, writing any gift card, and closing the transport carton. That gives customer support an opportunity to deal with a problem before a driver arrives.

## Four checkout scenarios worth testing

**A ready gift requested for the afternoon.** The item is available at the actual dispatch location, fully packed, and has verified recipient details. If your agreed local delivery method supports that area and period and you have capacity, show a confirmed window. If the customer instead chooses a priority service, describe its delivery duration and the conditions rather than promising an exact arrival hour.

**A customised gift.** The requested name or message still has to be prepared. Payment does not make the parcel ready to dispatch. Ask the preparation team to supply a realistic completion time before confirming the delivery appointment. Even if preparation finishes early, do not send a parcel before the customer can receive it if the service was sold as a specific window.

**A Riyadh order after today's window fills.** Offer a later period, or another eligible method only if that method has real additional availability. Do not allow a second checkout label to book the same already-full vehicle capacity. Protect the appointments customers have already secured.

**An order containing stock in two locations.** Creating one checkout appointment is not enough when part of the order is not at the Riyadh dispatch point. Verify the origin of the items and whether the order can be collected as one eligible parcel. If it is helpful and supported, discuss a separate delivery for the ready item with the shopper, explaining the timing and charges. The alternative might be one delivery after the entire order is ready. See [ZAJEX's guide to mixed orders](https://zajex.co/en/blog/mixed-order-delivery) for the one-shipment-versus-two decision.

These cases are more useful than a single test in which everything is in stock, the recipient lives nearby, and all the drivers are available. They expose the situations in which a checkout promise can stop matching the operation.

## Keep an appointment record from order to handover

A store does not need a large new system on its first day. It needs one reliable source of truth that everyone on the team uses. For each eligible order, retain the order reference, delivery method, area, time of order acceptance or payment, preferred time, confirmed window, dispatch location, time the parcel became ready, courier assignment and actual delivery. Record the reason for any change to the appointment.

Consider three orders booked between 4 pm and 7 pm. The first parcel is only completed at 6:30 pm because a personalised card was missing. The second is packed at noon, but no courier is assigned until late in the evening. The third is handed to the courier in time, but the recipient cannot be reached. All three might miss their promised windows, yet the operational causes are different. Each one calls for a different corrective action.

Signing off a shipping label is not the same as handing a parcel to a driver. Signing off a customer order is not the same as successful delivery. Use an actual carrier handover event and final delivery record when evaluating performance. Retain the original promised period if an order is rescheduled so you can measure how often the original expectation was met.

Make sure the person responsible for dispatch sees the relevant window early enough to act. For example, an order that needs gift wrapping should be visible to the wrapping team before the preparation deadline, not only when a driver has arrived. The person managing the delivery schedule should see the ready-to-ship status and any exception requiring their attention.

Protect customer information as well. Keep a personal gift message with the merchant's preparation information. Only provide the courier the verified delivery details and necessary instructions for the actual handover. Do not use the purchaser's phone as the recipient's number or reveal the gift recipient's address outside the authorised delivery workflow.

## Communicate when something changes

Suppose the confirmed delivery was for this evening, and the merchant now discovers the item is unavailable at its Riyadh location. The team should not silently request a driver or automatically move the delivery to tomorrow. Notify the customer of the real constraint, explain the available alternatives, and establish the replacement plan.

A simple example of wording is: “Your order is taking longer to prepare than expected. We won't be able to meet the original evening window. We can offer the next available appointment or discuss the options with you.” Only include an alternative period once capacity has been confirmed. If the order is not ready for dispatch, do not blame the carrier.

Changes during delivery may require additional coordination. If the recipient requests a different address or a later handover after a driver is assigned, check the current shipment state and the provider's supported procedure rather than creating a second active shipment. Keep one owner of the exception and make sure the recipient and the driver are working from the same confirmed information.

For a merchant building this process, exceptions are often more revealing than successful deliveries. If the same problem occurs repeatedly, it may indicate that the appointment is offered before preparation can be confirmed or that the available windows are tighter than the actual service can reliably support.

## Where delivery within hours fits in

Some Riyadh merchants need an additional fast delivery option, not an elaborate timetable reservation system. A solution such as [ZAJEX](https://zajex.co/en/) can provide an urgent option for eligible ready orders alongside a merchant's usual delivery methods. ZAJEX Bullet is designed for Riyadh delivery within one to four hours from assignment to the driver until handover. Express in Riyadh is within 24 hours. Its Salla and Zid integrations provide a route to adding services according to merchant settings and the actual agreement.

Those descriptions do not establish that ZAJEX supports future time-window booking or an exact arrival at five o'clock. If your business wants a specifically scheduled service from any external provider, confirm that the provider supports the chosen arrangement, how it receives the appointment and what happens if its capacity is full. Never sell an unsupported appointment based solely on the existence of an integration.

There is a more modest way to start: keep your normal shipping, and trial the fast service for a limited number of ready, eligible Riyadh orders. Check that the customer understands what the fast option means. Measure actual preparation time and delivery duration, and review the cases that did not complete successfully. Then decide whether the merchant really needs reserved windows, a simple priority method, or both through separately supported workflows.

## What to measure after the first week

Track the number of eligible orders that selected a delivery appointment among orders where the appointment was genuinely offered. Avoid dividing by all visitors to the website, including customers buying products or shipping to areas that could never use it.

Measure on-time delivery against the original confirmed window for appointments that have reached their delivery deadline. Record accepted appointments that were moved, the reasons why, and availability that reached its capacity. Keep the punctuality measure for confirmed appointments separate from the delivery duration of an urgent option. The two measure different promises.

Separate the time between order acceptance and readiness from the time between courier assignment and delivery. If a substantial portion of the customer's waiting time is spent on personalisation or packaging, choosing a faster carrier alone will not resolve the problem. If demand for ready parcels appears after the current departure cut-off, improved preparation coverage or additional verified delivery capacity might be more appropriate than changing the promised window for everybody.

Review the economics too. Do not call all booking fees profit. Reconcile actual customer charges against delivery invoices, and consider any additional preparation cost created by the appointment service. If there are twenty paid bookings, the merchant needs to know what was actually charged, what was delivered, and what exceptions affected those bookings. Estimating demand from visits to the appointment selector is no substitute for reviewing the actual orders.

## Frequently asked questions

### Does selecting a Salla appointment automatically reserve a courier?

No. The documented cart option records a customer's selection according to the merchant's configuration. Confirm independently how the chosen time reaches the delivery operation and whether the carrier can honour it. A field may be useful without representing a confirmed booking.

### Does Zid's automatic delivery appointment work with all carriers?

The documented feature is for the local delivery options described in Zid's guide. Check the merchant's plan, permissions, and the actual delivery method. Do not assume that it automatically changes the behaviour of every third-party shipping app or carrier.

### How should a merchant handle orders from other channels?

If the order channel did not offer an appointment, do not record a date as if the customer selected it. Use an explicit coordination and confirmation process where supported, and make the agreed timing available to the dispatch team before assigning a courier.

### Can I replace time-window delivery with urgent delivery?

It may be simpler for a ready order whose buyer wants it quickly, but speed does not offer exactly the same promise as a specified appointment. Select the method according to what the buyer needs and what your delivery operation can actually fulfil.

### When should I close new bookings for a window?

Close or limit new bookings when you cannot prepare the additional parcels, when confirmed delivery capacity is no longer available, or when a relevant location or product is not eligible. Keep track of existing accepted orders and communicate any changes to those customers separately.

## Conclusion

A delivery appointment is valuable when the customer understands it and the merchant can honour it. Before presenting time windows at checkout, verify preparation and stock, reserve only real availability, and check the flow of information to the team that will deliver the order. Do not interpret a date displayed in Salla or Zid as a courier reservation without evidence. A Saudi merchant can retain its everyday delivery options and offer an additional urgent or scheduled option for the customers who need it, with a clear promise it can actually keep.
