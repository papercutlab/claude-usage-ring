# Claude usage ring: show the percentage

A small UX concept for the Claude desktop app: put the usage percentage **inside the ring** at the bottom of the sidebar, so you can read it without clicking.

**Before:** the ring shows a rough arc. To read the number you click it.
**After:** the number is always visible in the ring. One switch, "Show percentage in ring", turns it off.

## Try it

Open `index.html` in any browser. It is one file, with no dependencies and no network requests.

- The left side plays the current flow with a cursor, a stopwatch and a click counter.
- The right side shows the proposal. You can click the ring and the switch.
- Use the slider to see normal, warning (75%) and critical (90%) colors.

## Notes

- Unofficial concept. Not made, reviewed or endorsed by Anthropic. The interface is a drawing, not a screenshot.
- The stopwatch times the animation. It was not measured with real users.
- Related request: https://github.com/anthropics/claude-code/issues/80261

## License

MIT
