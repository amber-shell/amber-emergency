# AmberShell Lifeline - emergency refund (OPS-06)

A single HTML page (`index.html`) that returns the money from an AmberShell deal smart contract to the customer
if AmberShell has stopped working. No libraries, no AmberShell servers, no wallet: the page reads the contract
and sends the external `EmergencyRefund` message via the public toncenter.com. The gas is paid by the contract itself
(its emergency reserve), and the money can go only to the customer's wallet recorded in the contract.

Live page: **https://emergency.ambershell.org/** (GitHub Pages of this repository, custom domain).

## Where to host it

The page must live **outside the AmberShell infrastructure**, otherwise it disappears together with it:

- GitHub Pages of a separate public repository (e.g. `amber-emergency`): put `index.html` at the root,
  Settings -> Pages -> Deploy from branch -> `master` / root. The URL looks like `https://<account>.github.io/amber-emergency/`.
- Any static hosting (Cloudflare Pages, Netlify) - as a second copy.
- The file can also simply be saved and opened in a browser from a computer.

The page URL (with a trailing slash) goes into the frontend variable `NEXT_PUBLIC_LIFELINE_URL` (deal card -> "Terms" -> "Emergency exit").

## URL parameters

`?address=<contract address>&net=testnet|mainnet&lang=ru|en` - prefill the address and the network.

## What has been verified

- The external message serialization matches `ton_core` (Python) bit for bit.
- A paid-out contract on testnet rejected the message with code 409 (WrongState) before paying for gas.
- Reading `get_escrow_data`, the customer address and the USDT wallet balance on a real testnet contract.
- A full emergency refund through the page on a 0.3.0 contract on testnet: 909 tUSDT returned to the customer.
