# Market calendars

Reviewed on 15 December 2026. The app uses published exchange calendars. Valid earlier prices remain available when session hours or new prices are unavailable.

| Venue | Verified static coverage | Remaining gap |
| --- | --- | --- |
| Euronext Amsterdam, Paris and Brussels | 2026–2027 holidays and normal trading days, plus 24 and 31 December 2026 half-day hours | Exact hours for 24 and 31 December 2027 remain unconfirmed. |
| Xetra | 2026–2027 holidays; shortened 30 December 2026 session | Final-session hours for 30 December 2027 remain unconfirmed. |
| NYSE, NYSE American, NYSE Arca | 2026–2027 holidays and early closes | None within these years. |
| Nasdaq | 2026–2027 holidays and early closes, with validated date-specific Alpaca hours when available | None within these years. |
| Cboe US equities | 2026–2027 holidays | The early close on 26 November 2027 is confirmed, but its exact hour is not. |

The existing US collector can supply dated session hours within its requested range. A failed fetch does not advance that calendar's receipt time. This does not add requests or change collection frequency. BND continues to use its separate weekday 09:00–17:30 Amsterdam contribution window, which is not an exchange opening schedule.

## Official sources

- [Euronext 2027 calendar, 19 November erratum](https://www.euronext.com/en/media/16439/download) and [holiday hours](https://live.euronext.com/en/resources/trading-hours-holidays). Amsterdam, Paris and Brussels close on 1 January, 26 March and 29 March 2027; 27 and 28 December are full trading days. Do not borrow Dublin's or London's observed holidays.
- On 24 and 31 December 2026, the reviewed Euronext groups finish continuous trading at 13:55 CET, hold their closing auction around 14:00 and finish trading at last at 14:05. RichYet shows the market as closed from 14:05 and uses `~14:00` for an approximate auction time when needed. Stock groups open around 09:00 and ETF groups around 09:04. The market-level indicator starts at 09:00. Direct archive admission still requires a normal session. The app can keep valid earlier quotes, or use independently validated daily history. [Euronext 2026 cash-market appendix](https://www.euronext.com/media/16687/download)
- On 30 December 2026, Xetra continuous trading ends at 14:00 Berlin time. Closing-auction price determination starts no earlier than 14:05. Actual prices retain their source timestamps. [Xetra calendar](https://www.cashmarket.deutsche-boerse.com/cash-en/trading/trading-calendar-and-trading-hours) and [final session notice](https://www.cashmarket.deutsche-boerse.com/resource/blob/5673886/22764993c4b1617c5f465186066344e6/data/Final%20trading%20session%202026.pdf).
- Nasdaq's own 2027 calendar lists a 13:00 Eastern close on 26 November and a full closure on 24 December. Its verified 2027 dates and hours match those already recorded for NYSE. Cboe lists 26 November as an early-close day. [Nasdaq](https://www.nasdaq.com/market-activity/stock-market-holiday-schedule), [NYSE](https://www.nyse.com/trade/hours-calendars), [Cboe](https://www.cboe.com/about/hours/) and [Alpaca calendar API](https://docs.alpaca.markets/us/v1.4.2/reference/getcalendar-1).

## Maintenance

Review the official pages each October and before an unresolved shortened session. The next manual review target in the calendar file is 1 October 2027.

1. Run `npm run calendars:review` to see coverage and pending hours. This command does not fetch websites.
2. Update `data/market-calendars.json` only from the relevant venue's official publication. Keep unconfirmed hours in `uncertainHours`. Do not copy another exchange's dates or times.
3. Run `node tools/update-market-calendars.mjs`, then `npm run check` and `npm test`. Both the PHP and browser artifacts are generated from the same file. Tests cover holidays, year boundaries, daylight saving and incomplete calendar evidence.
4. Deploy both artifacts with their helpers. Review any affected provider's session gate separately: adding early-close times does not automatically authorize parsing prices for a new trading group. Euronext's current direct-price adapter admits only its reviewed normal sessions.

Keep price identity, split/correction checks and actual source dates intact. Calendar coverage alone does not prove fresh quotes or continuous future delivery.
