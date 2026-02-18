# Flush Warranty

**Flush Warranty** is a React-based web platform that allows homeowners to book septic inspections, select subscription plans, sign digital contracts, and pay online seamlessly. The platform integrates deeply with GoHighLevel (GHL) APIs, enabling automated workflows and real-time synchronization of customer data, contracts, and service updates.

## Features

- **Frontend Development:** Complete React-based UI with responsive design for desktops and mobile devices.
- **GoHighLevel Integration:** Direct API integration for customer data, contract updates, and service workflow management—no separate database required.
- **Automated Workflows:** Email notifications for new sign-ups, active-customer updates, contract changes, and password resets using GHL automation.
- **Digital Contracts:** Real-time updates of PDF contracts, e-signature capture, and client signature tracking.
- **Subscription Payments:** Recurring billing with NMI Payment-Transact API for secure transaction processing and subscription management.
- **User-Friendly UI:** Consumer-friendly design with plan comparisons, quote requests, FAQs, and account management.

## Technologies Used

- **Frontend:** React, React Router, Tailwind CSS / Material-UI
- **API Integration:** GoHighLevel (GHL) API, NMI Payment-Transact API
- **Automation:** GHL workflow automation for email and contract updates
- **Other Tools:** PDF generation & e-signature handling, responsive web design

## Key Highlights

- Built a fully synchronized system with GHL, eliminating the need for a separate database.
- Automated notifications and contract updates to reduce manual overhead.
- Integrated secure recurring payments for subscription-based services.
- Designed a clean and intuitive interface, improving user experience and engagement.

## Usage

1. **Book a Service:** Homeowners can choose a plan and book inspections online.
2. **Sign Contracts Digitally:** Upload and sign contracts seamlessly with real-time updates.
3. **Manage Account:** View subscription, payment history, and upcoming maintenance schedules.
4. **Automated Updates:** Receive notifications automatically for plan changes, contracts, and payments.

---

## Project Structure
flush-warranty/
├── src/
│ ├── components/ # Reusable UI components
│ ├── pages/ # React pages and routing
│ ├── services/ # API integration with GHL & NMI
│ ├── utils/ # Helper functions (PDF generation, notifications)
│ └── styles/ # CSS / Tailwind configuration
├── public/ # Static assets
├── package.json
└── README.md
