# Megan M. Small | Frontend Case Study

## MLinx Studio Instant Quote Tool

**Live demo:** https://mlinx.studio/tools

### The problem

Service businesses need to turn job details into a clear, actionable estimate without forcing prospects through a long contact form, phone tag, or mandatory account creation.

### My contribution

Designed and iterated on MLinx Studio's instant quote tool using AI-assisted development, applying firsthand service-business pricing and scoping experience to the input controls, itemized price breakdown, and inquiry handoff.

### The interface

The tool pairs industry, service type, property size, cadence, and add-ons alongside a live price range and itemized line-by-line explanation. Recurring discounts are called out separately. Copy and download actions let visitors save an estimate, while a direct inquiry link converts exploration into a qualified lead.

### Verified interaction walkthrough

1. **Cleaning / Standard / 4 bed / 3 bath / biweekly:** \$189–\$222
2. **Increase bedrooms to 5:** \$204–\$239 (size line updates from \$138 to \$156)
3. **Add inside-oven cleaning:** \$229–\$268 (\$30 add-on appears in the itemized breakdown)

*Sample inputs and demo estimates verified in a live browser walkthrough (October 6, 2026); no real customer records or charges.*

### Key design decisions

- **Price ranges over false precision:** Communicates an honest estimate range rather than an over-promising fixed total before scope confirmation.
- **Transparent itemization:** Breaks out base service, property size, recurring discount, and add-ons so clients understand what drives price.
- **Immediate visual feedback:** Keeps the live estimate anchored next to inputs so prospects see pricing impact as they adjust scope.
- **Zero-friction entry:** Lets visitors explore pricing before asking for contact details.

### Stack

Next.js, TypeScript, Tailwind CSS, Vercel.

### Testing scope & next steps

The manual walkthrough verified live state updates across property-size and add-on transitions. Planned hardening includes keyboard focus and screen-reader audits, responsive breakpoint checks, boundary-value assertions, and automated component regression tests covering representative pricing input/output pairs.
