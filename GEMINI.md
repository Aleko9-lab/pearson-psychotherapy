# Pearson Psychotherapy Clinic — Project Rules

Follow these permanent project rules whenever working on this repository.

## Tech Stack & Deployment
- **Framework & Styling:** Astro + Tailwind CSS.
- **Hosting / Deployment:** Deployed to Cloudflare Workers via GitHub.

## Clinic Contact Information
- **Phone:** 613-698-5115 (`tel:6136985115`, JSON-LD: `+1-613-698-5115`)
- **Email:** kristinapearson.counselling@gmail.com
- **Address:** 201-2609 Fenton Rd, Ottawa, ON K1T 3T8 (Findlay Creek)

## Fees, Consultations & Direct Billing
- **Session Rate:** $185 / 50 min (HST-exempt).
- **Consultation:** Free 15-minute phone consultation.
- **Direct Billing (3-Tier Status — never imply coming-soon portals are active today):**
  1. **Available Now:** Direct billing is LIVE for **Sun Life**.
  2. **Coming Soon — TELUS Health eClaims:** Registered and launching shortly for participating insurers, including Canada Life (PSHCP), Manulife, Desjardins, iA Financial, Beneva, Equitable Life, Chambers of Commerce Group Insurance, Cowan, Johnston Group, Maximum Benefit, and People Corporation.
  3. **Coming Soon — Additional Portals:** **Medavie Blue Cross** (including Veterans Affairs Canada [VAC], RCMP, and Canadian Armed Forces [CAF] coverage) and **Green Shield Canada (GSC)**.
  - **In the Meantime (All Other Plans):** Clients pay at the time of their session and receive an official CRPO receipt immediately afterward for fast online reimbursement through their insurer's portal or app.

## Booking Rules
- **No Direct Owl Practice Links:** Never add direct Owl Practice self-booking links anywhere on the site.
- **CTA Routing:** All "Book Now" and consultation CTAs must route to `/book-now`.

## Regulatory & Compliance (CRPO / PHIPA)
- **CRPO Standard 6.2 (No Testimonials):** Never add client testimonials, reviews, or star ratings anywhere on the site.
- **Privacy:** Include PHIPA-appropriate privacy notices on web forms (web forms and email are not guaranteed confidential and must not be used for sensitive PHI or emergencies).

## Copy & Terminology
- **Relationship Challenges:** Always use `"Relationship Challenges"` in visible copy across the site. Keep the existing URL (`/services/relationship-issues`) and icon filename (`/images/icons/relationship-issues.png`) unchanged.

## Design & Performance
- **Colour Palette:** Preserve the existing palette:
  - Muted sage: `#dce4df`
  - Deep teal: `#145359`
  - Dark navy: `#1b3c70`
  - Steel blue: `#4a80a8`
- **Mobile Performance:** Keep heavy `bg-fixed` and `backdrop-blur` styles desktop-only (`md:`).
