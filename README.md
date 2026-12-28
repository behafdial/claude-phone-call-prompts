# Claude phone call prompts for India

Ready-to-use prompts that get Claude to make a real phone call to an Indian (+91) business for you: book a doctor, chase a refund, check medicine stock, collect quotes. Each prompt is filled in and sent from Claude, Claude Code, ChatGPT or Gemini with [Dial by Behaf](https://www.behaf.co/dial?src=github-prompts) connected.

Dial by Behaf is an AI calling assistant by Behaf Private Limited, Chennai, for calls to Indian (+91) numbers. Dia, Dial's AI voice, says she is an AI calling for you, speaks English, Hindi, Bengali, Tamil, Telugu, Kannada, Marathi or Gujarati, and brings back what the business said, with the transcript.

## The prompts

| Category | Prompt |
|---|---|
| Health | [Book a doctor's appointment](prompts/01-book-doctor-appointment.md) |
| Health | [Move or cancel an appointment](prompts/02-reschedule-appointment.md) |
| Health | [Compare lab test prices](prompts/03-compare-lab-test-prices.md) |
| Health | [Check if a medicine is in stock](prompts/04-check-medicine-stock.md) |
| Personal | [Book a salon slot](prompts/05-book-salon-slot.md) |
| Personal | [Book a restaurant table](prompts/06-book-restaurant-table.md) |
| Customer care | [Track a courier parcel](prompts/07-courier-parcel-status.md) |
| Customer care | [Chase a refund and get a ticket number](prompts/08-refund-status-with-ticket.md) |
| Customer care | [Question a higher bill](prompts/09-dispute-a-bill.md) |
| Services | [Check if a repair is ready](prompts/10-service-centre-status.md) |
| Services | [Get a plumber or electrician to come](prompts/11-home-repair-quote.md) |
| Home | [Get quotes from packers and movers](prompts/12-movers-quotes.md) |
| Home | [Check flat listings](prompts/13-rental-listing-check.md) |
| Personal | [Cancel a membership](prompts/14-cancel-membership.md) |
| Developers | [Check supplier stock from Claude Code](prompts/15-claude-code-supplier-check.md) |

## Set up once (about a minute)

1. Sign up free at [dial.behaf.co](https://dial.behaf.co/app/login?src=github-prompts). Your first call is free (up to ₹25).
2. Add Dial as a connector with this address: `https://dial.behaf.co/mcp`
   - **Claude (web or desktop):** Customize → Connectors → + Add → Add custom connector. Guide: [calls from Claude](https://www.behaf.co/make-phone-calls-with-claude)
   - **Claude Code:** `claude mcp add --transport http dial https://dial.behaf.co/mcp`. Guide: [calls from Claude Code](https://www.behaf.co/claude-code-phone-calls)
   - **ChatGPT / Gemini:** [ChatGPT guide](https://www.behaf.co/make-phone-calls-with-chatgpt), [Gemini guide](https://www.behaf.co/make-phone-calls-with-gemini)
3. Paste a prompt, fill the [brackets], answer Claude's questions, check the plan, say yes.

## How to write a good call prompt

- **Who and the number.** Business name and +91 number.
- **One clear goal.** What you want at the end of the call.
- **Your limits.** Times you accept, the most you will pay, what Dia may agree to.
- **What not to share or do.** "Don't book, just ask" is a complete instruction.
- **Language.** Say which one Dia should speak on the call.

Dia can't reach you mid-call, so anything you leave open comes back to you as a question after the call.

## Rules Dial keeps on every call

- Says she is an AI assistant calling for you, and never pretends to be you or a human.
- Never gives an OTP, card, Aadhaar or PAN number, and never pays.
- No sales calls, bulk calls or calls to emergency numbers. In an emergency, call 112 yourself.

## Contributing

Have a call prompt that works well for an Indian errand? Open a pull request with a new file in `prompts/` using the same sections. Keep personal details as [brackets].

## License

[CC BY 4.0](LICENSE). Use, change and share the prompts; credit "Dial by Behaf" with a link to https://www.behaf.co/dial.

Dial by Behaf works with Claude, ChatGPT and Gemini. It is not made or endorsed by Anthropic, OpenAI or Google.

<img src="assets/nvidia-inception-program-badge.svg" alt="NVIDIA Inception program member badge" height="40">

Behaf is a member of NVIDIA Inception.

<sub>© 2025 NVIDIA, the NVIDIA logo, and NVIDIA Inception are trademarks and/or registered trademarks of NVIDIA Corporation in the U.S. and other countries.</sub>

