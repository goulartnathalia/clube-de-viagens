# ✈ Clube de Viagens

**English** · [Português](README.pt-BR.md)

A web app for a **subscription-based travel agency**. It covers the sales CRM, a miles and points diagnosis, plans with an annual booking limit, miles management and a dashboard for each client.

> **Portfolio project.** The brand, plans, prices and every client are **fictional**. The numbers are there only to show how the business rules work.

![Plans and products dashboard](docs/planos-produtos.png)

## The problem

People who spend a lot on credit cards and want to travel more usually get little out of their points and miles. The agency solves this with a monthly subscription: clients book flights and hotels at cost, up to an annual limit. The top plan adds full miles management.

To run this model, the team needs to know, for each client:
- how much of the booking limit they have used and how much they saved;
- which products of their plan they use;
- which sales stage each lead is at.

Clients, in turn, want to see all of this without asking for a report.

## Features

**For the team**
- **Kanban CRM:** lead, conversation, diagnosis, meeting, proposal, closing with 48h onboarding, and active client. Includes a sales goal, a funnel, an agenda of next steps and a history for each lead.
- **Client diagnosis:**
  - credit card spend (minimum and maximum), trips taken today and trips the client wants to take, loyalty programs and balances;
  - where the client's current card stands in public card rankings;
  - points per year in a low and a high scenario, estimated savings and the recommended plan.
- **Plans and products:** three plans with three tiers each. The app tracks:
  - monthly recurring revenue (MRR);
  - booking-limit usage per client;
  - the break-even point of each subscription;
  - adoption of each product (flights, hotels, insurance, SIM card, car rental, consulting, miles management, community).
- **Miles management:** balances per program, transactions, expiration alerts, and tracking of miles club subscriptions (which card pays for it, when to cancel).
- **Sales import from spreadsheets (CSV):**
  - detects the columns on its own and matches each sale to a client by tax ID, email or name;
  - skips sales that were already imported;
  - adds each sale to the client's booking-limit usage.
- **JSON backup** to export and import all data.

**For the client** (email-only login, no password)
- Read-only dashboard with:
  - booking-limit usage and savings shown as "without the club vs. with the club";
  - the benefits of their plan;
  - miles balances and upcoming expirations.
- **Trip Budgets** (higher plans): expense tracking per trip, with a budget cap, categories and payment sources. Bookings made by the agency are added automatically.
- Works as a **mobile app** (PWA, "Add to Home Screen").

| CRM | Diagnosis |
|---|---|
| ![CRM](docs/crm.png) | ![Diagnosis](docs/diagnostico.png) |
| **Client dashboard** | **Trip Budgets** |
| ![Client dashboard](docs/painel-cliente.png) | ![Trip Budgets](docs/financas-viagens.png) |

> The interface is in Brazilian Portuguese.

## How it works

- **A single `index.html`** in plain JavaScript, with no framework and no build step.
- **Two modes:**
  - **Demo:** with an empty `firebase-config.js`, data lives in the browser's `localStorage`, preloaded with sample data.
  - **Online:** with the config filled in, it runs on **Firebase**'s free plan:
    - **Hosting** for the site;
    - **Authentication** with email magic link or Google;
    - **Firestore** as the database.
- **Server-side security** (`firestore.rules`):
  - accounts listed in the `equipe` (team) collection can access everything;
  - a client can read only their own record and can change only the Trip Budgets fields;
  - internal notes, leads and diagnoses live in collections clients cannot read.
- **Incremental saves:** the app compares each document with its last saved version and writes only what changed, in batches.

## Running it

**Demo:** open `index.html` in a browser, or publish the repository with GitHub Pages. Test accounts:

| Role | Login | Password |
|---|---|---|
| Admin | `admin@demo.com` | `admin123` |
| Client | `Ana4321` | `ana123` |

**Online with Firebase:**
1. Create a project in the [Firebase console](https://console.firebase.google.com).
   - In **Authentication**, enable **Google** and **Email/Password** with email link sign-in.
   - Create a **Firestore** database.
2. In Firestore, create the `equipe` collection with one document whose ID is your email in lowercase.
3. Copy `firebase-config.example.js` to `firebase-config.js` and fill it in with your web app config.
4. Deploy:
   ```
   npx firebase-tools login
   npx firebase-tools deploy --project YOUR-PROJECT
   ```
5. Clients do not need to be added in Firebase. Their email only has to be on their client record.

## Project structure

```
index.html                  the whole app (HTML, CSS and JS)
firebase-config.js          null = demo mode
firebase-config.example.js  Firebase config template
firestore.rules             access rules (team vs. client)
firebase.json               hosting and rules config
manifest.webmanifest, sw.js, icon-*.png   PWA
docs/                       screenshots
```

## Notes

- The card ranking uses public data from Brazilian miles and points websites. It may be out of date and is for reference only.
- This is not financial advice.
