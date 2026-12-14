---
title: "Where Is My Order? How Online Stores Can Reduce Shipment Tracking Questions"
description: "A guide for Saudi online stores: clarify shipment statuses, write tracking and delay messages, and measure Where Is My Order inquiries per 100 orders."
lang: "en"
category: "Shipping and E-commerce"
author: "Warqah Editorial"
image: "/images/warqah-reduce-order-tracking-questions.jpg"
imageAlt: "Editorial illustration of a merchant following a parcel from the packing counter to a courier and the customer's door."
translation: "تقليل-استفسارات-تتبع-الشحنات"
published: 2026-12-14T00:00:00+03:00
---
When customers ask “Where is my order?”, they may have already read your confirmation. Perhaps the message included a reference number but no obvious place to use it. Perhaps the tracking page said “label created,” and they took that to mean the courier had picked up the parcel. Or perhaps it showed “on the way” when the one thing they wanted to know was whether it would arrive today. Adding a tracking link to every message will not solve all three problems.

Start with what your store can reliably tell a customer: what actually happened, when it happened, and what to expect next. Show an estimated arrival if you have a defensible estimate. If you do not, tell customers when you will update them again, especially when a promised date is at risk. This guide covers the period between payment and delivery, with examples you can adapt for Salla, Zid, or another storefront based on the events your carrier actually provides.

## Separate the order number, the tracking number, and the shipment status

The order number identifies the sale inside your store. It helps staff find the payment, products, and order history. The tracking number identifies a shipment with the carrier. One store order can have two tracking numbers if its items leave in two parcels. Customers who only have their order number should be able to reach those parcels through the store's order details rather than hunt for a separate email for every box.

The wording of the status matters more than the number. Printing a label does not mean that a driver has collected the parcel. [UPS explains in its Saudi Arabia tracking guide](https://www.ups.com/sa/en/support/tracking-support/where-is-my-package/understanding-tracking-status) that “Label Created” indicates the carrier received shipment details, and that the status changes once the parcel is in its possession and moving. [FedEx's tracking guidance](https://www.fedex.com/en-tr/customer-support/faq/receiving/tracking-questions/fedex-tracking-status-meaning.html) makes the same practical distinction: a label can exist while a sender is still preparing the parcel for handover. Labels differ by carrier. The rule for your store stays the same: do not send “Your order is on its way” just because a waybill was created.

| Confirmed event | What customers see | When to use it |
| --- | --- | --- |
| Order accepted and not yet ready | We're preparing your order | After order confirmation, even before a label exists. |
| Label created and parcel ready; collection unconfirmed | Your order is ready for carrier pickup | Only once your team confirms the parcel is ready. |
| Carrier confirmed receipt | The carrier has received your parcel | Share its tracking link and a supported estimate if available. |
| Parcel on its final delivery run | Your parcel is out for delivery | Do not use for a movement between sorting facilities. |
| Expected timing slips or delivery attempt fails | We're checking your order; next update by [time] | Explain what you know and what happens next. |
| Carrier registered delivery | Your parcel was marked as delivered | Give customers a clear way to report a missing parcel. |

If your integration provides only two events, communicate those two accurately. Do not invent intermediate milestones by counting hours since checkout. Staff can handle a significant exception manually while you check which events the integration supports. Use a test order to compare three timestamps: the carrier event, the store's status change, and receipt of the message on a test phone. An enabled notification can still go out before the event it claims to describe, or hours after the customer needed it.

## Make tracking useful on a phone

[Baymard's order-tracking usability research](https://baymard.com/research-articles/integrate-tracking-info) shows why important shipment information belongs in the store's own experience rather than making customers assemble it from an account page, a confirmation email, and a carrier website. Your page does not need a live map or a detailed interface. Start with the current state, the time of the latest update, and an explanation of the next step.

Put the current status at the top, followed by the latest timestamp and the estimated arrival; use “Arrival estimate not available yet” if appropriate. Link to tracking from the order confirmation and the order details page, and show the carrier and tracking number for customers who want to dig further. If you offer guest checkout, use your platform's secure guest order lookup rather than forcing customers to create an account. Do not expose complete delivery addresses or phone numbers on pages that can be opened by guessing an order number.

Give each parcel its own status and link when an order ships in parts. “Parcel 1 of 2 delivered; parcel 2 is in transit” is much more helpful than marking the whole order delivered. Where your platform supports it, show which items are in each parcel. Someone who has received one gift out of two needs to recognize which product is still coming, not just count the number of packages.

Check that a date change is reflected wherever customers look. Updating the automated support reply is not enough if the order page still shows yesterday's estimate. Until the systems agree, show when the store last refreshed its information and provide a direct link to the carrier. Try the full path on a phone without signing into the admin panel, then test both a valid tracking link and an expired one. For the second case, check whether the customer can immediately see another secure route to their order or reach someone who can help.

## Four message templates you can adapt

A message should mark a meaningful change or prompt an action. You do not have to notify customers about every movement between sorting facilities; keep those in the tracking history. Send updates through the normal order channel where possible. Avoid duplicating the same message by SMS, email, and WhatsApp without a good operational reason. Replace every bracketed field with a confirmed detail before enabling the template.

**1. After order confirmation**

> Hi [name], we’ve confirmed order [order number] from [store] and we’re getting it ready. We’ll send your tracking link after the carrier receives the parcel.

If checkout displayed an estimate, repeat it in the confirmation so the customer can find the original expectation. For a made-to-order item, give the confirmed preparation time. Do not send customers to an empty tracking page looking for an update you know will not appear that day.

**2. After the carrier receives the parcel**

> Hi [name], [carrier] has received order [order number]. Track your parcel here: [link]. Estimated delivery: [supported date or range].

Remove the date sentence if the carrier has not given you a reliable estimate. Verify that the link goes to the right parcel, especially after reprinting a label or changing the carrier. If part of the order is still in the store, say that the carrier has received the first parcel rather than suggesting that everything has left.

**3. During the final delivery run**

> Order [order number] is out for delivery. Track the latest update here: [link]. If you have important instructions for receiving it, contact us through [channel].

Add an arrival window only if the carrier provides one. “Out for delivery” does not establish that a parcel will arrive within the hour. If your store cannot pass new instructions to the driver once the route starts, do not promise that a note submitted through your store will be followed. Tell the customer which channel can help them check their options for that shipment.

**4. If the store can no longer meet the estimate**

> Hi [name], order [order number] is running past its expected delivery time. The last confirmed update is [status]. We’re checking it and will update you by [day and time], even if a new arrival time isn’t confirmed yet.

This is a promise to communicate, not a promise about delivery. Pick a time when somebody on your team is assigned to follow up. If a new delivery estimate is confirmed, share it as soon as you have it and tell the customer if they need to do anything. If the carrier has not replied by the time you promised an update, say that clearly and share the next step rather than leaving the customer to ask again.

## Respond when tracking stops moving

Start with the last verified event and identify who owns the next action. If there is no carrier acceptance event, check with your packing team: Was the item ready? Was it included in the pickup batch? Is the displayed tracking number still the active one? If receipt by the carrier is confirmed, check the carrier's tracking record or escalate through your agreed process. Log the acceptance time and case reference so the customer does not have to start over if they contact the store again.

A gap between scans does not mean a parcel is lost. UPS, for example, explains that a shipment may remain “On the Way” until its final delivery stage. Pay attention to the promised arrival rather than using a fixed number of quiet hours for every service. Two hours without an update can matter on a same-day local delivery, but the same gap is not a meaningful signal on its own for an intercity shipment. Agree on a point to escalate for each service and make sure the team can respond when that point is reached.

If tracking shows delivery but the customer cannot find the parcel, open a case and request only the information you need, using a private and secure channel. Check the recorded delivery time and any available proof. Repeating the word “delivered” or sending the customer to sort it out alone does not resolve the report. Assign an owner and give them a time for the next response. If the problem is an incomplete or incorrect address, see our [guide to fixing a shipping address before delivery](https://warqah.blog/en/articles/fix-shipping-address-before-delivery/) for when the store can intervene and when to check with the carrier.

## A Riyadh gift-store example

Imagine a gift store receives two orders for the same item at 11 a.m. One customer chooses regular delivery; the other selects a faster local option. The first box is packed and waiting for the scheduled pickup. The second is assigned to a driver who has not yet confirmed collection from the store. Sending “Your order is on its way” to both customers creates a false expectation, even though both parcels are going to addresses in Riyadh. The first customer can see “ready for carrier pickup.” The second can see the last confirmed stage, which should not be described as collection until you have that event.

One local example is [ZAJEX](https://zajex.co/en), which offers eligible orders within Riyadh a fast service targeting one to four hours from driver assignment. That service window does not necessarily include all the store's preparation time before assignment. If a customer orders at 11 a.m. but the store assigns the parcel at 1 p.m., those two hours still matter to the arrival that the shopper expects. Use the actual events from your carrier, whether that is ZAJEX or another provider, and do not display an urgent delivery option for an item whose availability or readiness you cannot confirm. Each option can meet a different need while still giving customers a clear picture of their own shipment.

## Run a one-week test instead of counting messages sent

Choose a comparable group of orders, such as standard shipments within Riyadh, and establish your baseline for the prior week. Tag “Where is my order?” support conversations. In the primary metric, count each order with an inquiry once, even if the customer sent multiple messages or switched from email to WhatsApp. Track repeat contacts separately: they tell you whether the first response resolved the question. Give comparable groups the same opportunity to reach their delivery outcomes; newer orders may look artificially better if most of their scheduled deliveries have not happened yet.

Calculate **orders with at least one tracking inquiry per 100 orders** by dividing the number of affected orders by all orders in that group, then multiplying by 100. Here is an illustrative example: 36 out of 200 equals 18 inquiries by unique order per 100 orders. A similar group with 22 out of 200 equals 11 per 100, a seven-point drop. Track actual on-time delivery alongside those numbers. If deliveries were unusually early that week, fewer customers might have asked even with the same messages. Also note how often your team contacted customers about an expected delay before they asked.

If questions still arrive just after confirmation, review the way that message explains preparation and arrival. If most questions come after customers open tracking, make sure the link is accessible and shows a real update. If the questions pile up when a parcel is out for delivery, check whether staff are implying a one-hour arrival despite having no confirmed window. Run one change at a time as far as practical; changing the tracking page, the carrier, and the messages in the same test makes it hard to tell what mattered.

## Frequently asked questions

**Is the arrival time on the tracking page guaranteed?**  
If the provider calls it an estimate, keep that qualification. A shopper buying for a particular occasion should see a useful delivery expectation before payment, accounting for store preparation and carrier transit wherever practical. If you send data to Google Shopping, [Google Merchant Center's documentation](https://support.google.com/merchants/answer/14949917?hl=en) explains the use of cutoff, handling, and transit times in estimated delivery. Keep those values aligned with what your store actually displays.

**Should I notify customers every time the carrier updates tracking?**  
Focus on events that change expectations or require action: carrier handover, the final delivery run, or a meaningful delay. Leave other events in the tracking history. If a failed delivery attempt changes what the customer should do, explain the action and the right channel instead of forwarding an unexplained carrier status code.

Start with the stage that generates the most questions and make it understandable in one sentence. After a week, compare how many orders led to an inquiry and read a handful of conversations that repeated despite the change. Tracking is working when customers understand what has happened and what to expect, and your team knows when to intervene rather than waiting for a complaint.
