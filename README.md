# WhiteLagoon

A villa and hotel booking web application built with ASP.NET Core 8 MVC: a public resort site with date based availability search, customer accounts, Stripe Checkout payments, invoice export, and an admin area with a live dashboard.

## Overview

WhiteLagoon models a resort that rents villas. Visitors browse the villa catalogue, check availability for a date range, and sign in to book. A booking goes through Stripe Checkout; the confirmation page verifies the Stripe session and stores the payment intent. Admins manage villas, villa numbers (the individual rooms inside a villa), amenities and bookings, check guests in and out, and watch revenue and booking charts on a dashboard.

The solution follows the same layer split used across the project: `WhiteLagoon.Domain` (entities), `WhiteLagoon.Application` (services, DTOs, shared utilities), `WhiteLagoon.Infrastructure` (EF Core context, repositories, unit of work, seeding) and `WhiteLagoon.Web` (controllers, Razor views, wwwroot assets).

## Features

### Public site

- Home page with a villa carousel and the villa list (image, occupancy, size, price per night).
- Availability search: pick a check-in date and number of nights and the list reloads over AJAX with the villas that still have a free room.
- Villa detail page with amenities, and a PowerPoint export of the villa details generated from a template.
- Static pages for privacy and errors.

### Accounts

- ASP.NET Core Identity with two roles, `Admin` and `Customer`.
- Registration and login; admins are redirected to the dashboard after login.
- Access denied page, and the cookie is configured with custom access denied and logout paths.

### Villas, rooms and amenities

- Villas: full CRUD with image upload into `wwwroot/images/VillaImage`, old image cleanup on update, and a placeholder image when no file is uploaded.
- Villa numbers: full CRUD for the individual rooms of a villa, with a manually entered room number and free text special details.
- Amenities: full CRUD per villa, restricted to the Admin role.

### Bookings and payments

- Booking form for signed in users, with the number of nights, guest name, email and phone.
- Availability calculation across every night of the stay (`SD.VillaRoomsAvailable_Count`), so overlapping bookings are rejected.
- Stripe Checkout session creation with a single line item in USD, plus success and cancel URLs back into the app.
- Booking confirmation page that retrieves the Stripe session, marks the payment as successful and stores the payment intent id.
- Booking list per user, a booking details page, and admin actions to check in, check out and cancel.
- Booking statuses as constants: pending, approved, checked in, completed, cancelled, refunded.
- Invoice export: fills a Word template (`wwwroot/exports/BookingDetails.docx`) with the guest and booking data and a nights / villa / price table, then returns the document as DOCX or converts it to PDF with Syncfusion.

### Dashboard

- Radial charts for total bookings, total revenue and registered users.
- Line chart for new members against new bookings.
- Pie chart for bookings grouped by customer.
- Chart data comes from JSON endpoints on `DashboardController` and is drawn with ApexCharts.

## Architecture

```
WhiteLagoon.Web (MVC controllers, Razor views, wwwroot)
        │
        ▼
WhiteLagoon.Application (services, DTOs, SD constants and availability logic)
        │
        ▼
WhiteLagoon.Infrastructure (ApplicationDbContext, repositories, unit of work, DbInitializer)
        │
        ▼
WhiteLagoon.Domain (Villa, VillaNumber, Amenity, Booking, ApplicationUser)
```

- Generic `Repository<T>` plus per-entity repositories behind interfaces, coordinated by `UnitOfWork`.
- Business rules and shared constants live in `WhiteLagoon.Application/Common/Utility/SD.cs` (role names, booking statuses, availability calculation).
- `DbInitializer` runs at startup, applies pending migrations, creates the `Admin` and `Customer` roles and seeds one admin account.
- Stripe is configured once at startup from `Stripe:SecretKey`, and the Syncfusion license key is registered the same way.

## Tech Stack

- .NET 8, ASP.NET Core MVC with Razor views
- Entity Framework Core 8 with SQL Server
- ASP.NET Core Identity
- Stripe.net 47.2.0 (Checkout sessions)
- Syncfusion DocIO, DocIORenderer, PDF and Presentation 28.2.4 for invoice and villa detail export
- Bootstrap, jQuery, jQuery unobtrusive AJAX, ApexCharts

## Project Structure

```
WhiteLagoon/
├── WhiteLagoon.Domain/
│   └── Entities/            # Villa, VillaNumber, Amenity, Booking, ApplicationUser
├── WhiteLagoon.Application/
│   ├── Common/DTO/          # chart DTOs
│   ├── Common/Interfaces/   # repository interfaces
│   ├── Common/Utility/      # SD: roles, statuses, availability logic
│   └── Services/            # Villa, VillaNumber, Amenity, Booking, Payment, Dashboard services
├── WhiteLagoon.Infrastructure/
│   ├── Data/                # ApplicationDbContext, DbInitializer
│   ├── Repository/          # generic and per-entity repositories, unit of work
│   └── Migrations/
├── WhiteLagoon.Web/
│   ├── Controllers/         # Home, Account, Villa, VillaNumber, Amenity, Booking, Dashboard
│   ├── ViewModel/           # view models such as HomeVM and VillaNumberVM
│   ├── Views/               # Razor views
│   └── wwwroot/             # css, js (ApexCharts and dashboard scripts), images, exports
└── WhiteLagoon.sln
```

## Getting Started

### Prerequisites

- .NET 8 SDK
- SQL Server or LocalDB
- A Stripe account with test keys (only needed for the payment step)
- A Syncfusion license key (a free Community license works) for the invoice and PowerPoint exports

### 1. Clone

```bash
git clone https://github.com/Mahmoud-Saad-Noaman/WhiteLagoon.git
cd WhiteLagoon
```

### 2. Configure the app

`WhiteLagoon.Web/appsettings.json` needs your own values:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=WhiteLagoon;Trusted_Connection=True;TrustServerCertificate=True"
},
"Stripe": {
  "SecretKey": "YOUR_STRIPE_SECRET_KEY",
  "PublishableKey": "YOUR_STRIPE_PUBLISHABLE_KEY"
},
"Syncfusion": {
  "Licensekey": "YOUR_SYNCFUSION_LICENSE_KEY"
}
```

Keep the keys out of source control, for example with user secrets:

```bash
dotnet user-secrets init --project WhiteLagoon.Web
dotnet user-secrets set "Stripe:SecretKey" "sk_test_..." --project WhiteLagoon.Web
dotnet user-secrets set "Syncfusion:Licensekey" "..." --project WhiteLagoon.Web
```

### 3. Run

```bash
dotnet run --project WhiteLagoon.Web
```

There is no manual migration step: `DbInitializer` applies pending migrations on startup and seeds the roles and the admin account.

### 4. Sign in

The seeded admin account is created in `WhiteLagoon.Infrastructure/Data/DbInitializer.cs`. Use it for the first login and change its password before deploying anywhere public.

To try the customer flow, register a new account (it gets the `Customer` role), pick a villa, choose a check-in date and nights, finalize the booking and pay with a Stripe test card in test mode.

<!-- ## Screenshots -->

<!-- TODO: add screenshot of the home page with the villa list -->
<!-- TODO: add screenshot of the villa detail page -->
<!-- TODO: add screenshot of the booking and payment flow -->
<!-- TODO: add screenshot of the admin dashboard charts -->

## Author

**Mahmoud Noaman** ([GitHub](https://github.com/Mahmoud-Saad-Noaman))

<!-- ## License -->

<!-- TODO: add a LICENSE file (MIT is a common choice) and name it here -->
