# SpecTrips

**A transport order management platform, from the first booking request to the driver's phone.**

SpecTrips is a production system I designed and built from scratch for a passenger transport and transfer company that serves many business clients at once: corporations, travel agencies, apartment networks and hotels. It replaced phone calls, e-mail threads, messenger chats and shared spreadsheets with one platform that handles the whole life of an order.

![Adding a new order in the dispatcher panel](docs/previews/new-order.gif)

> [!NOTE]
> **This repository is a showcase, not the source code.** The code and all rights to it belong to the client, so it is not published here. Every company name, person, phone number, flight number and price on these screenshots is **fictional**. They come from a demo environment I filled with made-up data for this presentation.
>
> The user interface is in Polish because the system was built for a Polish company. The booking forms for clients are bilingual (Polish and English).
>
> The animations on this page are shortened previews. Full-quality screen recordings are in [`docs/videos`](docs/videos).

---

## Contents

1. [The problem](#1-the-problem)
2. [How the pieces fit together](#2-how-the-pieces-fit-together)
3. [Dispatcher panel](#3-dispatcher-panel)
4. [Admin panel](#4-admin-panel)
5. [Mobile app for drivers and dispatchers](#5-mobile-app-for-drivers-and-dispatchers)
6. [Booking forms for business clients](#6-booking-forms-for-business-clients)
7. [Analytics dashboard](#7-analytics-dashboard)
8. [Notifications: e-mail, WhatsApp, push](#8-notifications-e-mail-whatsapp-push)
9. [Security and accountability](#9-security-and-accountability)
10. [Results for the business](#10-results-for-the-business)
    - [More screenshots](#more-screenshots)
11. [My role](#11-my-role)

---

## 1. The problem

A transfer company working for business clients gets orders from everywhere: a phone call, an e-mail, a WhatsApp message, a row added to a shared spreadsheet. Every client has its own way of ordering, its own price list and its own habits. It is easy to book the same ride twice, miss a last-minute change, or send a driver to the wrong terminal.

SpecTrips puts every step in one place:

1. the client submits a booking through its own form,
2. a dispatcher reviews it and assigns drivers and vehicles,
3. the system sends the details to everyone involved,
4. the driver sees the ride on their phone,
5. the history feeds an analytics dashboard.

One operational engine adapts to each client's specifics, and the dispatch team gets a single, ordered view of all the work.

## 2. How the pieces fit together

SpecTrips consists of five parts that work together:

```mermaid
flowchart LR
    A["Business client"] --> B["Booking form<br/>(personalised, no login)"]
    B --> C["Dispatcher panel"]
    K["Driver on the road"] --> M["Mobile app"]
    M --> C
    C --> D["Assign driver<br/>and vehicle"]
    D --> E["Notifications<br/>e-mail · WhatsApp · push"]
    E --> M
    C -. order history .-> H["Analytics dashboard"]
    I["Admin panel"] -. drivers, fleet,<br/>dictionaries, users .-> C
```

| Part | Used by | What it solves |
|---|---|---|
| Booking forms | Business clients | Ordering a ride without a phone call and without creating an account |
| Dispatcher panel | Dispatchers | Day-to-day management of orders, assignments and sending |
| Mobile app | Drivers, and dispatchers away from the desk | Full access to orders from a phone |
| Admin panel | Administrators | Keeping data, users and the system itself in order |
| Analytics dashboard | Owner and managers | Data for business decisions |

## 3. Dispatcher panel

This is where a dispatcher spends most of the working day. Every order lands here: the ones submitted by clients, the ones reported by drivers from the road, and the ones entered by the team.

![Order list in the dispatcher panel](docs/screenshots/dispatch-order-list.jpg)

**What it does**

- **One list of all orders**, grouped by day, filterable by date range, driver, vehicle or any phrase (a passenger's name, a flight number).
- **Fast order entry.** The form suggests locations, passengers, contact people and flight numbers from earlier data, so nothing is typed twice.
- **Two drivers and two vehicles per order** for groups that do not fit into one car.
- **Sending in one click.** In the order's row the dispatcher ticks who should get the full ride details (drivers, passenger, contact person), and the system prepares and sends the messages.
- **Sending status at a glance:** which orders have already gone to the drivers and which are still waiting.
- **Approval queue.** Corrections sent by clients and orders reported by drivers do not go straight into the schedule. They wait for the dispatcher's decision.
- **Organisational events** in the same view as orders, for example a vehicle in the workshop or a driver's day off, so planning happens in one place.
- **Export** of any period to a spreadsheet (CSV, XLSX) or a document (PDF, DOCX), ready for invoicing a client.
- **Change log** with the values before and after every edit.

<table>
  <tr>
    <td><img src="docs/screenshots/dispatch-new-order.jpg" alt="New order form"></td>
    <td><img src="docs/screenshots/dispatch-edit-order.jpg" alt="Editing an existing order"></td>
  </tr>
  <tr>
    <td align="center"><sub>New order with suggestions from earlier data</sub></td>
    <td align="center"><sub>Editing an order</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/dispatch-new-event.jpg" alt="New organisational event"></td>
    <td><img src="docs/screenshots/dispatch-export.jpg" alt="Export dialog"></td>
  </tr>
  <tr>
    <td align="center"><sub>Organisational event, e.g. a workshop visit</sub></td>
    <td align="center"><sub>Export for invoicing</sub></td>
  </tr>
</table>

### 12 colour themes

Dispatchers look at this screen for hours, sometimes at night. Each person can choose one of twelve colour themes, including dark ones.

![Switching colour themes](docs/previews/themes.gif)

<table>
  <tr>
    <td><img src="docs/screenshots/theme-dark.jpg" alt="Dark theme"></td>
    <td><img src="docs/screenshots/theme-eucalyptus.jpg" alt="Eucalyptus theme"></td>
    <td><img src="docs/screenshots/theme-calm-blue.jpg" alt="Calm blue theme"></td>
  </tr>
</table>

## 4. Admin panel

If the dispatcher panel is the shop floor, the admin panel is the back office. It works like an internal CMS: everything that appears in suggestions and drop-down lists is edited here, without a developer.

![Admin panel home](docs/screenshots/admin-home.jpg)

- **Users and roles.** Every employee has their own account with a role (administrator, manager, driver), and the available features follow the role.
- **Drivers and fleet.** Records of drivers (permanent staff and external contractors) and vehicles, ready to assign. A driver can be messaged on WhatsApp straight from here.
- **Lookup data for suggestions:** locations, passengers, contact people, ticket types, payment methods, flights. Edited directly in the table, like a spreadsheet.
- **Change log with undo.** The full history of added, edited, deleted and sent orders, with before and after values. A mistaken edit can be undone in one click.
- **Error log and version monitor** that help keep the system healthy. (Not shown here, as these screens are technical.)

<table>
  <tr>
    <td><img src="docs/screenshots/admin-drivers.jpg" alt="Drivers table with inline editing"></td>
    <td><img src="docs/screenshots/admin-audit-log.jpg" alt="Change log with before and after values"></td>
  </tr>
  <tr>
    <td align="center"><sub>Drivers, edited directly in the table</sub></td>
    <td align="center"><sub>Change log with undo</sub></td>
  </tr>
</table>

## 5. Mobile app for drivers and dispatchers

Drivers do not sit at a desk, and dispatchers are not always at one either. The mobile app installs on the phone's home screen in one tap, with no app store and no manual updates.

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile-list.jpg" alt="List view"></td>
    <td width="33%"><img src="docs/screenshots/mobile-tiles.jpg" alt="Tile view"></td>
    <td width="33%"><img src="docs/screenshots/mobile-calendar.jpg" alt="Calendar view"></td>
  </tr>
  <tr>
    <td align="center"><sub>List</sub></td>
    <td align="center"><sub>Tiles</sub></td>
    <td align="center"><sub>Calendar</sub></td>
  </tr>
</table>

**For the driver**

- Sees **only their own rides**, nothing about other drivers' work.
- Has every detail at hand: pick-up, stop on the way, destination, number of passengers, flight number, passenger's phone, notes.
- Gets **push notifications** about new, changed and cancelled rides.
- Can **report a ride from the road**, for example when a passenger books directly with them. The report goes to the dispatcher for approval.

**For the dispatcher and manager**

- Full access to all orders and events from the phone.
- Adding, editing and sending orders on the move.
- Approving or rejecting rides reported by drivers.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/previews/mobile-views.gif" alt="Switching between list, tiles and calendar" width="300"></td>
    <td width="50%" align="center"><img src="docs/previews/driver-request.gif" alt="A driver reporting a ride from the road" width="300"></td>
  </tr>
  <tr>
    <td align="center"><sub>Three ways to browse orders</sub></td>
    <td align="center"><sub>A driver reports a ride from the road</sub></td>
  </tr>
</table>

## 6. Booking forms for business clients

This is how a client enters the system. Each client gets **its own personalised, secured link** to a booking form: no account, no password, nothing to install. The form works the same on a computer and on a phone.

- **No login, but secure.** The form opens only from the unique link assigned to that client.
- **The client's own branding.** The header shows the client's logo next to the carrier's.
- **Two languages**, Polish and English, with a switch in the header.
- **Fields tailored to each client.** An apartment network picks addresses from its own list, a company with a fixed office gets the address filled in, a corporate client types any route.
- **Live price.** Clients on a price list see the cost straight away, depending on the route, number of passengers, time of day and return trip.
- **Return trip in the same booking**, without filling the form twice.
- **Instant e-mail confirmation** with a summary of the booking.
- **Corrections without a phone call.** The client sends the form again with "Correction" ticked, and the whole form changes colour so nobody mistakes a change for a new order.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/booking-form-en.jpg" alt="Booking form in English"></td>
    <td width="50%"><img src="docs/screenshots/booking-form-correction.jpg" alt="The same form in correction mode"></td>
  </tr>
  <tr>
    <td align="center"><sub>Booking form for a fictional client, English version</sub></td>
    <td align="center"><sub>Correction mode changes the colour of the whole form</sub></td>
  </tr>
</table>

![Switching the form to correction mode](docs/previews/booking-correction.gif)

## 7. Analytics dashboard

Daily operations produce data that can support decisions. The dashboard turns the order history into charts, and all charts show the same selected period.

![Analytics dashboard](docs/previews/analytics.gif)

- **Orders and passengers over time:** is the business growing, and what do seasonal swings look like.
- **Group sizes**, from single passengers to large groups, for fleet planning.
- **Order types and sources:** how much work comes from client forms and how much is entered by the team.
- **Top locations:** where the traffic really is.
- **Driver and vehicle load:** who and what works the most, and what stands idle.
- **Traffic by day of week and hour:** when the peaks are.

## 8. Notifications: e-mail, WhatsApp, push

Information about an order has to reach the right person, at the right time, through the right channel. Nobody copies data from one place to another by hand.

- **E-mail:** a confirmation for the client after every booking (with a copy for the office) and notifications for the team when an order is created, deleted or withdrawn.
- **WhatsApp:** full ride details sent in one click to the selected people: drivers, passenger, contact person. Every send is recorded in the order's history.
- **Push:** instant alerts in the mobile app about new, changed and cancelled rides, which can be muted for a while.

The drivers get the full set of details with map and flight tracking links. The passenger gets a shorter version with a note in two languages. A message sent to a driver looks like this (fictional data):

```text
Date: 12.11.2026
Pick-up Time: 16:45
Pax: 4

Pick-up Location: KRK Airport Balice
Map: maps.google.com/?q=KRK+Airport+Balice
Flight Number: LO3921
Track: flightradar24.com/data/flights/LO3921

Destination: Hotel Aurora
Map: maps.google.com/?q=Hotel+Aurora

Passenger: +48 512 334 901 - Emma Laurent

1st Driver: +48 558 813 998 - Marek Zawadzki
Car: Mercedes V-Class
Payment: Cash to the driver
```

## 9. Security and accountability

The system stores data about many clients and their passengers, so security was part of the design from day one, not an add-on at the end.

- **No passwords to hand out to clients.** Each client uses a unique link that is practically impossible to guess, so there is nothing to share or leak.
- **Protection against abuse.** Public forms have a limit on the number of submissions, and all data is checked on the server, whatever was typed in the browser.
- **Roles and permissions.** Each employee sees and does only what their role allows. A driver cannot see other drivers' rides.
- **Safe sessions.** Automatic logout after inactivity, with a warning shortly before.
- **Full change history.** Every change to an order (who, when, what exactly) is recorded and can be undone.
- **Controlled flow of requests.** Corrections from clients and rides reported by drivers never change the schedule on their own. A person approves them.
- **Error monitoring.** Problems are logged automatically, and the administrator gets an e-mail about serious ones.

## 10. Results for the business

- **Time saved:** fewer phone calls and no retyping between spreadsheets and messages.
- **Fewer mistakes:** data is entered once, in one place, and reaches everyone who needs it.
- **A professional image:** a personalised, bilingual form with the client's logo makes a very different impression than a shared spreadsheet.
- **Work from anywhere:** drivers and dispatchers have the whole system on their phones.
- **Full transparency:** every change is documented, traceable and reversible.
- **Data instead of gut feeling:** the dashboard gives real grounds for planning the fleet, hiring and pricing.

## More screenshots

<details>
<summary>Dispatcher panel: login, change log, theme picker</summary>

![Login screen](docs/screenshots/login.jpg)
![Change log in the dispatcher panel](docs/screenshots/dispatch-change-log.jpg)
![Theme picker](docs/screenshots/dispatch-themes.jpg)

</details>

<details>
<summary>Admin panel: users and roles</summary>

![Users and roles](docs/screenshots/admin-users.jpg)

</details>

<details>
<summary>Mobile app: new order, driver's view, reporting a ride</summary>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile-new-order.jpg" alt="New order on the phone"></td>
    <td width="33%"><img src="docs/screenshots/driver-list.jpg" alt="Driver's own rides"></td>
    <td width="33%"><img src="docs/screenshots/driver-request.jpg" alt="Driver reporting a ride"></td>
  </tr>
</table>

</details>

<details>
<summary>Booking form on a phone, normal and correction mode</summary>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/booking-form-phone.jpg" alt="Booking form on a phone"></td>
    <td width="50%"><img src="docs/screenshots/booking-form-phone-correction.jpg" alt="Booking form on a phone in correction mode"></td>
  </tr>
</table>

</details>

<details>
<summary>Analytics dashboard</summary>

![Analytics dashboard, first screen](docs/screenshots/analytics-dashboard.jpg)
![Analytics dashboard, full page](docs/screenshots/analytics-full-page.jpg)

</details>

## 11. My role

I designed and built SpecTrips on my own, from analysing the client's problem, through designing the system and its interfaces, to launching it and maintaining it while the company and its clients use it every day.

The work included:

- the dispatcher panel and the admin panel,
- the installable mobile app for drivers and dispatchers,
- bilingual, personalised booking forms for many clients, with automatic pricing,
- e-mail, WhatsApp and push notifications,
- the analytics dashboard,
- security, the change log with undo, and error handling.

---

**Author:** Kacper Tymków

<sub>All data shown in this repository is fictional. The source code of SpecTrips is not published.</sub>
