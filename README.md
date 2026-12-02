# Light DigiCash in Python

A simplified Python implementation of **DigiCash**, David Chaum's anonymous electronic cash protocol based on blind RSA signatures. I wrote it in 2019 as a programming assignment for the Security Protocols course during my M.Sc.

In DigiCash, a bank signs digital coins *blindly*: it can confirm that a coin is valid without learning which coin it signed. When the coin is later spent at a merchant, the bank can check that it is genuine and not spent twice, but it cannot link the payment back to the customer who withdrew it.

> **Educational code only.** This project was written to learn how the protocol works. It uses textbook RSA and simplified checks, and must not be used for real payments.

## Parties

| File | Role |
| --- | --- |
| `bank.py` | Generates one RSA key pair per coin value, blind-signs coins, checks revealed coins with a cut-and-choose test, and verifies deposits from merchants. |
| `clientwallet.py` | Creates coins, blinds them, reveals the requested ones for checking, and unblinds the bank's signature. |
| `merchant.py` | Accepts a coin and its signature from a customer and deposits it with the bank. |
| `main.py` | Runs the full withdraw, pay, and deposit flow between a customer, a merchant, and the bank. |
| `prime.py`, `utils.py` | Prime generation and helper functions. |

## Running it

Requires Python 3 and only the standard library.

```bash
python main.py
```

## References

- D. Chaum, "Blind Signatures for Untraceable Payments," *Advances in Cryptology: Proceedings of Crypto 82*, 1983.
