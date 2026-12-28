# Check supplier stock from Claude Code

**Category:** Developers

## Prompt

Copy this into Claude (with Dial connected), fill the [brackets], and send.

```text
Before I order the parts in [parts.csv], call the supplier on +91 [number] and check which ones are in stock today and the price of each. Use [language]. Write the answers into [notes/stock.md].
```

## Claude should ask you first

Dia, Dial's AI voice, can't reach you once the call starts, so settle these before you say yes:

- Supplier number
- Which file lists the parts

## Dia may agree to

- Nothing. Questions only

## Dia must not

- Place an order or pay
- Give an OTP, card, Aadhaar or PAN number, or pretend to be you

## Languages

Write [language] as English, Hindi, Bengali, Tamil, Telugu, Kannada, Marathi or Gujarati.
