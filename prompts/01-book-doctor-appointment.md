# Book a doctor's appointment

**Category:** Health

## Prompt

Copy this into Claude (with Dial connected), fill the [brackets], and send.

```text
Call [Clinic name] on +91 [number] and book a [first visit / follow-up] with [Dr. name or speciality] for [patient name], age [age], for [one-line reason]. Any slot on [day] between [time] and [time] is fine. Fee up to ₹[amount]. Take the first slot that fits and repeat back the doctor, date, time and fee. Use [language].
```

## Claude should ask you first

Dia, Dial's AI voice, can't reach you once the call starts, so settle these before you say yes:

- Patient name and age
- First visit or follow-up, and patient ID if they have one
- Which days and times you would accept
- Highest fee you are fine with

## Dia may agree to

- Book one slot inside your window and fee

## Dia must not

- Share your address, date of birth or health history beyond the one-line reason
- Give an OTP, card, Aadhaar or PAN number, or pretend to be you

## Languages

Write [language] as English, Hindi, Bengali, Tamil, Telugu, Kannada, Marathi or Gujarati.
