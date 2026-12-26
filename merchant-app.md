# merchant-app

A business signs up here, sees its money, and gives some of it back.

## It fails. What now?

1. **A new version in the last days?** `pave app status merchant-app` says so. Then go back first. You need no approval:

    ```sh
    pave release rollback merchant-app --reason "the page does not open"
    ```

2. **The page does not open?** Try another page of ours. If that fails too, the way in is broken, and Platform mends it. [The steps](https://pavedroads.github.io/company-handbook/alarms/page-does-not-open/)

3. **The page opens, and a part of it is empty?** Then look at the app behind that part:

    - payments and the till: [payments](https://github.com/pavedroads/team-checkout/blob/main/payments.md)
    - refunds: [refunds](https://github.com/pavedroads/team-checkout/blob/main/refunds.md)
    - payouts: [payouts](https://github.com/pavedroads/team-settlement/blob/main/payouts.md)
    - signing up: the identity check, another company. We can only wait

4. **None of these?** Open [the runbook](https://github.com/pavedroads/product-web-merchant-app/blob/main/docs/when-it-fails.md), beside the code.

While this app is down, no money is lost. Payouts leave at night without it.

## What people notice

| What is wrong | The customer | The business |
|---|---|---|
| `web` | the till does not open | sees nothing, and can't give money back. Its payouts come as always |
| `assistant` | nothing | its agent gets no answer. The page works |

## Who calls it, and whom it calls

| Who | Way | What for |
|---|---|---|
| everybody | in, at `web` | signs up, looks, gives money back |
| agents | in, at `assistant`, may `read` | list payments, refunds and payouts of one business |
| payments, payouts | out | what the pages show |
| refunds | out | what the pages show. `web` also asks it for new ones |
| identity check | out, from `web` only | gets name, address and company number, nothing else |

A card never passes through this app. The browser sends its token to payments itself.

## How a business signs up

1. It types its name, its address and its company number.
2. The identity check says whether it is real.
3. It gets its link, once. With this link it comes back.

## Good to know

- The card processor is a pretend one, and our own `web` shows its card page. That page does not open? Then it is this app.
- To see a business refused, use a company number that ends in 9. It is never found.
- Doors, goals and settings stand in its [app.yaml](https://github.com/pavedroads/product-web-merchant-app/blob/main/app.yaml).

## Who to ask

[Ask me](ask-us.md). At night, whoever is on call for all apps: [the rota](https://github.com/pavedroads/company-org/blob/main/rota.yaml).

## Not there yet

- A phone that rings at night. An alarm is an issue on GitHub, and it names whoever is on call.
- The alarm for slow calls. It is written, and nobody has seen it ring.
- A new link for a business that has lost its own.

The app went live on 25 December 2026. Nobody has gone back a version of it in earnest. [What runs today](https://pavedroads.github.io/company-handbook/look-up/what-runs-today/) says what else was seen.
