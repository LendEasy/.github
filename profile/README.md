![LendEasy — a conversation, a signed agreement and a payment come together on one account](https://raw.githubusercontent.com/LendEasy/.github/main/profile/assets/lendeasy.svg)

# AI-native loan management and servicing

**LendEasy’s AI agents work directly on the loan.** They can take a payment over the phone, follow up on a promise to pay or turn a hardship request into a signed agreement and a new repayment schedule.

U.S. lenders use the same platform to launch products, fund loans and service accounts through payoff. LendEasy supports **consumer and commercial installment loans**, **buy now, pay later (BNPL)**, **earned wage access (EWA)** and **merchant cash advances**.

[Explore the platform](https://www.lendeasy.ai/platform) · [Browse all 24 case types](https://www.lendeasy.ai/platform/case-library) · [Documentation](https://docs.lendeasy.ai/) · [API reference](https://docs.lendeasy.ai/api-reference)

## From a loan agreement to a live portfolio

Start with a consumer installment loan agreement and fee schedule. AI drafts the product, showing where it found the rate, fees and repayment terms. Your team reviews a sample repayment schedule and annual percentage rate before publishing the product, approving applications and funding loans.

The **[Loan Management System](https://www.lendeasy.ai/platform/lending-core) (LMS)** tracks principal, interest and fees from funding through payoff or charge-off. It posts payments, handles returns, tracks delinquency and produces balanced journal entries. For consumer loans, LendEasy also prepares Metro 2 credit reporting files and tracks disputes and corrections.

For **merchant cash advances**, a funder buys a share of a business’s future sales. LendEasy compares what the merchant pays each period with the agreed minimum and opens a case for staff to review a shortfall.

## How AI agents resolve servicing cases

LendEasy’s **[AI Agents](https://www.lendeasy.ai/ai-agents)** serve borrowers by phone, text and email, and through voice and chat in the portal. They can identify several requests in one message, open the right cases, read supporting documents and draft replies from the borrower’s loan record.

- **Collections.** An agent can take an authorized payment on the call. If the borrower promises to pay on Friday, LendEasy can follow up then and check whether the account is current before closing the case.
- **Payment investigations.** When a borrower says “I already paid,” the agent asks when and how much. If there’s no matching payment on the loan, LendEasy can pause collection calls and open an investigation.
- **Hardship.** An agent reads the dates on a medical leave certificate. Under a lender’s [relief policy](https://www.lendeasy.ai/solutions/hardship), an eligible borrower might qualify for three deferred payments automatically. A fourth could require a specialist’s approval. Once the borrower signs the offer, LendEasy updates the loan and checks the new payment dates and amounts against the signed terms.

The **[Borrower Portal](https://www.lendeasy.ai/platform/borrower-portal)** carries the lender’s own brand. Borrowers can check balances and due dates, set up autopay, make payments, request relief, upload documents and sign agreements.

## How lenders stay in control

**[Servicing CRM & Case Management](https://www.lendeasy.ai/platform/case-management)** gives teams 24 configurable case types, including disputes over credit reporting, fraud investigations, disaster relief, military protections and bankruptcy. Staff see the conversation, evidence and deadlines together. They can ask the AI copilot for a case briefing, a payoff amount or the reason a task landed in their queue.

Lenders set the limits on what agents can do without staff approval. They can authorize automatic replies to eligible requests by verified email or in signed-in portal chat. Staff approve every SMS reply.

The **[Compliance Engine](https://www.lendeasy.ai/compliance)** checks proposed actions against the federal, state and local rules configured for the account and the lender’s own policies. Before a call, it checks that the hour is allowed in every time zone associated with the borrower’s phone and addresses. A bankruptcy stay can stop collections across channels. The case records the decision and why it was made.

## LendEasy on GitHub

**[LendEasy Core](https://www.lendeasy.ai/open-source)** includes all five products. Lenders will be able to run and adapt the same software LendEasy hosts. We also offer managed hosting, integrations and support.

We’ll release LendEasy Core as open source under the Apache License 2.0 on **January 7, 2027**.

### Public repositories

- **[vogon](https://github.com/LendEasy/vogon)** handles speech, interruptions and transfers to a person on phone and browser calls.
- **[vogon-contract](https://github.com/LendEasy/vogon-contract)** defines the Turn API that lets an application receive call events and tell Vogon what to say.
- **[vogon-rust](https://github.com/LendEasy/vogon-rust)** is an experimental Rust implementation of the voice gateway.
