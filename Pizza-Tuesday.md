## Background
### What is Pizza Tuesday
Pizza Tuesday is a networking event for eligible partners that occurs once a month and gives Partners the opportunity to meet other partners and their guests, discuss their experiences of running the business, share tips and ideas. It was first introduced at Express Day 2012 and it became a permanent fixture following a positive reception by the network.

Partners who successfully sign up at least a single Customer or Partner per month will be invited to sign up via the Event Booking system to attend a Pizza Express restaurant of their choice and will be entitled to a main course and drink paid for by the company.

### Quiz & Trophy Qualifiers
Every month a quiz is created by Marketing based on news, information & training videos published on the Partner Portal. All Partners attending the Pizza Tuesday event participate in the quiz and can earn prizes.

As an additional Incentive, at each Pizza Tuesday Event, Partners who attend have the opportunity to be awarded a Trophy. 
Partners are awarded points for the amount of services gathered in the previous month?
Those with the highest points wins a trophy. Confirm - 1 winner or 5?
On the Monday (Day before Pizza Tuesday) - A Trophy qualifiers email is sent to all Pizza Tuesday hosts
The email contains a list of the top 5 Partners (Names and ID numbers) booked on and how many points they have earned.
List is determined by looking at all Partners booked and what their activity is.
Data providing Total Number of services gathered per month is required


### When
Pizza Tuesday events take place once a month, usually 3rd / 4th Tuesday of the month and eligibility to attend is based on the Partner's activity from the previous calendar month.

**Confirmed Dates for 2019**
* January 22nd - live on the old booking system
* February 26th - live on the old booking system
* March 19th - live on the old booking system 
* April 30th - live on the old booking system
* May 21st - live on the old booking system 
* June 18th -  live on the old booking system & dry run on new booking system
* July 23th - target launch
* August 20th
* September 17th
* October 15th
* November 19th
* There's no Pizza Tuesday in December, and anyone who qualifies in November and December can attend January's Pizza Tuesday

### Reasons for change
* Import of the CSV file from Pizza Express and issuing of the vouchers to Partners who have booked is done manually
* Part of the GOOB (Get Out Of Bill) initiative
* Incorporation of all Partner events into the new Booking Centre
* Current system doesn't track no shows (in Jan19 we have seen 20% of no shows) which costs the business as all vouchers are purchased up front.
* Current system doesn't differentiate between guests & partners.
* Partners don’t tend to bring guests even though they qualify to do so.
* Popular venues book up fairly quickly so partners are unable to book on (50% missing out on what is a very popular event): this could be mitigated by sending reminders to anyone who booked Pizza Tuesday tickets and reminding them about the upcoming appointment or even prompting them to release tickets if they no longer can make the date.

### Contacts
**Pizza Express**
Tony Rich: tony.rich@pizzaexpress.com

**Internal staff with historical Pizza Tuesday knowledge**
* Andy Weeks
* John Byers
* Shobhna Harvey

### Qualifying Criteria
**Existing Partners**
Partners must successfully gather at least one customer or Recruit one Partner during the preceding calendar month. Vouchers are issued as follows:
* One voucher is issued to a Partner if they have successfully signed up one Customer or Partner.
* Two vouchers are issued to Partners on a single position that have successfully signed up two or more Customers and/or two or more Partners.
* Three vouchers are issued to Partners on a joint position that have successfully signed up three or more Customers and/or three or more Partners. (Max 3 vouchers)

** Additional vouchers earned give the Partner an opportunity to invite guests to attend the Pizza Tuesday event with them. Guests can be anyone - they do not have to be a Partner.

**The qualifying count applies to:**
* All new customer applications that you have personally gathered (excluding those accounts flagged as Home Moves, COU, Sales and CRAFS).
* All new Partner applications (excluding those positions flagged as House positions, IRs and CFRs).

**New Partners**
All new Partners who sign up to the Business are automatically offered a space for Pizza Tuesday for the month following their sign up date. For example: An ID who signs up in September is invited to the October PT event. If joint position, both are invited. No activity is required.

**Hosts**
* A host (Trainer) will be appointed by the Admin team and allocated to that event.
* Hosts do not have to qualify when bookings open. Hosts are automatically booked.
* If they do not qualify through the normal activity based process, then Hosts will receive a 'complimentary' voucher each month. This is issued automatically.
* Hosts also receive £25 Pizza Tuesday credit every month towards prizes for the quiz winners. This is paid in to their commission.

***

## Current Process
[Current Pizza Express Process Flow](https://www.lucidchart.com/documents/edit/7a716d00-66bf-4f46-b52b-ae33d806cb9e/0)



### Integration dependencies
* CSV file of voucher codes received from Pizza Express
* Bill
* MSSQL
* Old Event Booking System
* Sparkpost

***

## New Process

[Proposed changes](https://github.com/utilitywarehouse/partner/pull/62)

### Teams involved
* Partner Services
Creating / editing events
Arranging bookings with Pizza Express
Manual bookings
* Technology Partner Inspiration
* Design Tribe
* Marketing

### Integration dependencies
* Eagle Eye issuing voucher codes
* Partner events / PRM?
* Mongo
* PostgreSQL
* Unicom/Sparkpost?

###  Code repositories
* [Specification by Example](https://github.com/utilitywarehouse/partner-portal-sbe/tree/master/features/partner-incentives/pizza-tuesday)
* [Desktop Designs](https://utilitywarehouse.invisionapp.com/d/main#/projects/prototypes/17242790)
* [Mobile Designs](https://utilitywarehouse.invisionapp.com/share/7BRXI4OJAT9)
* [Email Designs](https://utilitywarehouse.invisionapp.com/share/T9RSXF9MBSX)
* [Eligibility Service](https://github.com/utilitywarehouse/partner-pt-eligibility-api)
* [Event Booking API](https://github.com/utilitywarehouse/partner-event-booking-api)
* [Event Booking UI](https://github.com/utilitywarehouse/partner-event-booking-ui)
* [PRM Admin API](https://github.com/utilitywarehouse/prm-event-booking-api)
* [PRM Admin UI](https://github.com/utilitywarehouse/partner-event-booking-ui)



Blurb
Historical Process Flow
Reasons for Change
Web and Bill integration considerations

New Pizza Tuesday
Architecture

Back end work
- APIS / Services
- Integration with Eagle Eye
- Integration with Bill (if any)
- Reporting

Front end work
Switch off old booking system - what is involved
Designs
Better Partner Experience

Marketing / Copywriting

Teams - go to

Benefits to the company

Nice to haves for the future