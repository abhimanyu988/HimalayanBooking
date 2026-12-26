# HimalayanBooking

A lightweight English and Hindi enquiry tool for homestays. Guests choose dates and a room, check an estimated total in rupees and prepare a WhatsApp message. The host confirms the final price and availability.

## Try a five-minute pilot

1. [Download index.html](https://github.com/abhimanyu988/HimalayanBooking/raw/refs/heads/main/index.html) and open it in a desktop browser. Choose **Owner**.
2. Replace both sample rooms using the room selector. Save each edit. Use a business WhatsApp number you have permission to publish, including country code.
3. Block one test night. Check that the owner calendar prevents an overlapping block and allows a stay starting on checkout day.
4. Select **Download guest page**. Open the exported HTML in a fresh browser. It should show your prices, hide owner controls and omit private blocks. To test on a phone, serve the exported file on a static site you control with the host’s permission.
5. Ask a tester to choose two nights, check the total, switch language and review the WhatsApp recipient and message. Stop before sending unless the host expects a test.
6. [Report what happened](https://github.com/abhimanyu988/HimalayanBooking/issues/new?template=pilot.md). GitHub reports are public. Omit personal details.

## Before sharing

- Owner settings and blocks are local to one browser and can disappear when storage is cleared. Keep a separate booking register.
- The exported page is a snapshot. Export and replace it after price or number changes. Anyone with the file can read the business number.
- There is no live inventory, payment processing or automatic reservation. Verify every request against your register.
- No analytics or sign-up. Opening WhatsApp passes the enquiry to WhatsApp.
