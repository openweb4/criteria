<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/openweb4/.github/main/profile/assets/lockup-horizontal-paper-1024.png">
    <img alt="openweb4" src="https://raw.githubusercontent.com/openweb4/.github/main/profile/assets/lockup-horizontal-black-1024.png" width="420">
  </picture>
</p>

<p align="center"><code>The open standard for the agentic internet.</code></p>

<p align="center"><a href="https://github.com/openweb4">Manifesto</a> &nbsp;·&nbsp; <b>Criteria</b> &nbsp;·&nbsp; <a href="https://github.com/openweb4/services">Services</a></p>

<br>

# openweb4 criteria v1.0

An agent-friendly business is open to customers who come through an AI agent. Each level lets the agent do more: read, learn the rules, act and pay. These criteria test that, one level at a time.

## Levels

| Level | Name | An agent can |
| --- | --- | --- |
| L1 | Readable | Read what the business offers, where, when and for how much |
| L2 | Declared | Find out what it may do there, and under which rules |
| L3 | Delegable | Complete the core tasks for a customer, with their permission |
| L4 | Transactable | Commit the customer’s money or sign them up, with responsibility settled in advance |

A business is agent-friendly from L1, and each level goes further. L4 applies only to services that sell or contract.

**What is assessed.** One named service of one business, together with the policies that govern it. A company with two services needs two audits, and any claim of a level names the service and the level.

**What is not assessed.** How good the service is, how well any AI agent behaves, and whether the business allows AI training on its content. Blocking training crawlers is not a fail.

## How an audit works

1. **One level at a time.** A business passes L1 before it can be audited for L2, and so on.
2. **Every criterion must pass.** One marked “only if” is skipped when its condition is not met.
3. **Every fail comes with a reason.** The business learns what was tried, what happened and what was expected.
4. **Any route counts.** A business may meet a criterion through a booking platform, a payment provider or its own staff.
5. **Methods are public, test cases are not.**
6. **Levels expire after 12 months.** Passing a level rechecks and renews those below it. Losing a level loses those above it.
7. **Listings stay true.** The business reports changes to its listed facts, tasks and terms. The auditor may recheck without notice and without a fee.
8. **Anyone can challenge a level** by sending a record of the failure to azazuent@gmail.com. If the auditor reproduces it, the business gets the evidence and has 14 days to fix it, or two working days to answer if customers are at risk. If it misses the deadline, the level is withdrawn. The business can appeal once, to a founder who did not do the audit.
9. **The criteria are versioned.** A level is judged by the version it was audited against until it expires.

## Level 1: Readable

| ID | Criterion | Passes when |
| --- | --- | --- |
| 1.1 | Public pages are open to agents | The site allows an agent that identifies itself to open any page a person can open without signing in, and the agent receives the content |
| 1.2 | Facts are readable without running scripts | Every fact in 1.3 is present as text in the HTML or Markdown the server returns |
| 1.3 | An agent can find the basic facts | It finds what is offered, where, when, at what price or how the price is set, in which languages, and how to make contact. The business confirms that these are correct |

## Level 2: Declared

| ID | Criterion | Passes when |
| --- | --- | --- |
| 2.1 | Core tasks are declared | The business lists the tasks a customer can complete through an agent. The list includes the main thing customers come for, and a way to undo it or to complain |
| 2.2 | Capabilities are machine-readable | Starting from the home page, a program finds the services and declared tasks in a documented, machine-readable format |
| 2.3 | The rules for agents are public | One page, linked from the site, says how an agent identifies itself, what agents may do, what is limited or refused, and the reason for each limit. Being automated is not a reason, and neither is who made the agent |
| 2.4 | Someone answers for the rules | The page gives a contact, and a person replies to a test question within five working days |
| 2.5 | Customers may act through an agent | The terms of service, or the rules page if there are no terms, say so |

## Level 3: Delegable

| ID | Criterion | Passes when |
| --- | --- | --- |
| 3.1 | The deal is the same | A person and an agent who make the same request at the same time get the same offers, price, availability and terms |
| 3.2 | Every core task has a route to the end | An agent that identifies itself can go from the first page to a written confirmation, with no bot check it cannot pass and no step possible only by voice call. An API, a web form, a booking platform, email or a messaging account all count. Steps the customer must do personally can be done remotely |
| 3.3 | The customer can authorize an agent | A customer can let an agent act for them without sharing a password: through delegated sign-in, a one-time confirmation sent to the customer, or a signed permission the business can verify. The agent’s own word is not enough. If the agent acts inside the customer’s account, the customer can end its access at any time |
| 3.4 | Repeating a request does not repeat its effect | The same request sent twice creates one booking or order, or the second is held with a notice that one exists |
| 3.5 | An agent sees the commitment first | Before anything is confirmed, the agent receives the full price, the terms and the way to cancel |
| 3.6 | An agent can understand a failure | A request that cannot be met gets a reply that says what went wrong and what to do next |
| 3.7 | An agent can hand over to a person | A person who can decide replies within the time the business has published, which is no more than two working days |
| 3.8 | Agents finish the core tasks | Agents from different vendors succeed in at least 80% of their attempts at every core task |

### How 3.8 is tested

- Agents from different vendors attempt every core task on the business’s real route, more than once.
- An attempt succeeds when the task is done as asked and the business’s own records show it.
- A failed attempt counts unless the record shows that the business’s route worked and the agent erred.
- Test bookings are arranged with the business, so that they do not take places from customers. Some attempts come unannounced, within a period and limits agreed with the business.
- The business receives the full record of every failed attempt.
- The 80% mark applies to each core task separately and is the same for every business.

## Level 4: Transactable

| ID | Criterion | Passes when |
| --- | --- | --- |
| 4.1 | It is clear who pays for an agent’s mistake | The terms say who bears the cost when an agent makes a mistake within the customer’s authorization, and when it acts outside it. They add no liability for using an agent |
| 4.2 | Big decisions wait for the customer | An irreversible or legally binding action waits for the customer’s confirmation, given at the time, or in advance within a limit the business can verify. Approving a payment confirms that purchase |
| 4.3 | An agent can arrange payment. *Only if the service takes payment* | The agent starts a real payment for the agreed amount through a documented method, and receives a confirmation and a receipt. The customer may approve the payment themselves, for example in a bank app |
| 4.4 | An agent can get a refund. *Only if the service takes payment* | The agent requests a refund. If the published terms allow it, the money is returned. If not, the agent is told which term applies |
| 4.5 | Customers can see what an agent did | The customer can get a record of each action: what, when, and under which authorization |
| 4.6 | An agent can stop a regular order. *Only if the business sells subscriptions or repeat orders* | The agent cancels one, and it ends |

## What the registry declares

Every audit passed produces the facts the registry shows. The registry does not rank or score, so an agent can filter by these facts and decide with its customer.

| From | Declared by the business | Proved by the audit |
| --- | --- | --- |
| L1 | Services, area, hours, prices, languages, contact | Agents can read these facts, and the business has confirmed them |
| L2 | Core tasks, rules for agents, how an agent identifies itself | The declarations can be found, and a person answers |
| L3 | Route for each task, how customers authorize an agent, time to reach a person | Agents completed every core task |
| L4 | Payment methods, refund terms, actions that need confirmation, who pays for an agent’s mistake | Payment worked, and refunds followed the terms |
| Every level | Name of the service and the business, date the facts were last updated | Level, audit date, end date, auditor, version of these criteria |

Core tasks are shown as declared at L2 and as proved from L3, without counts. A level that ends stays visible for 12 months with its end date.

## Licence

These criteria are published by openweb4 under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone may use, adapt and build on them, including commercially, with credit to openweb4 and a note of any changes.

The licence covers this text. It does not cover the private test cases. Only an audit by openweb4 gives an openweb4 level or a place in the registry.

## Sources

The criteria build on published proposals. The live task runs, the responsibility rules and the level-by-level audit are openweb4’s own.

- [Pattison et al., The Agentic Web Requires New Normative Infrastructure](https://arxiv.org/pdf/2606.10711), preprint: access for authorized agents, public rules, limits only for concrete risks, proof of authority (2.3, 2.5, 3.3).
- [Bandara et al., Towards an Agent-First Web](https://arxiv.org/pdf/2606.19116), preprint: equal economic treatment of the agent and the person it represents, delegated access (3.1, 3.3).
- [Cloudflare, Agent Readiness score](https://blog.cloudflare.com/agent-readiness/): open access, Markdown content, machine-readable capabilities (1.1, 1.2, 2.2).
- [Gaikwad, Design Considerations and Profile for HTTP APIs Consumed by AI Agents](https://datatracker.ietf.org/doc/html/draft-gaikwad-agent-friendly-http-api-profile-01), individual Internet-Draft, version 01, not endorsed by the IETF: clear errors, safe retries, previews (3.4, 3.5, 3.6).
