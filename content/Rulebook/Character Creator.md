---
publish: true
title: Character Creator
---

Use this form to create your character. See [[2 Character Creation|Character Creation]] for detailed guidance.

<div id="lcc-app"><p><em>Loading the character creator… If nothing appears, reload the page. (Inside Obsidian you only see this note’s source; the form runs on the published site.)</em></p></div>

<style>
/* Page frame: theme variables, cards, form controls, buttons, pills, messages and shared widgets.
Everything is scoped under #lcc-app so the site's own styles are not affected. Colours come from
the site theme (--light, --darkgray, --secondary); the --lcc-* variables below derive from them.
Breakpoints: 760px (the form narrower than the site's content column), 600px (phones; the main
mobile layout), 480-500px (small phones). min-width 501px / 601px rules are the desktop side of
the same breakpoints.
Class prefixes: lcc-a- attributes; lcc-r- rank tables; lcc-t- and lcc-mt- the talent browser and
my talents; lcc-pick- and lcc-chip spell picks; lcc-pack- and lcc-px- packs and pack extras;
lcc-shop- the shop; lcc-gear- your gear; lcc-s- and lcc-w- stats and weapons; lcc-an-, lcc-rad-
and lcc-hb- analysis charts; lcc-npc- and lcc-st- the backstory; lcc-cheat- the cheat sheet. */
#lcc-app {
--lcc-muted: color-mix(in srgb, var(--darkgray) 80%, var(--light));
--lcc-ok: #2e6b34;
--lcc-bad: #a3231b;
--lcc-warn: #8a5a00;
--lcc-line: color-mix(in srgb, var(--darkgray) 14%, transparent);
--lcc-border: color-mix(in srgb, var(--darkgray) 25%, transparent);
--lcc-todo: #c98a00 /* amber for "to do" markers and open-items messages */;
--lcc-todo-strong: #b07a00;
--lcc-soft: color-mix(in srgb, var(--secondary) 6%, var(--light));
--lcc-r: 10px;
font-size: 0.95rem;
line-height: 1.45;
margin: 1rem 0;
color: var(--darkgray);
accent-color: var(--secondary);
}
#lcc-app * {
box-sizing: border-box;
}
#lcc-app :focus-visible {
outline: 2px solid var(--secondary);
outline-offset: 2px;
}
/* --- Step cards --- */
#lcc-app .lcc-card {
border: 1px solid var(--lcc-line);
border-radius: var(--lcc-r);
padding: 1.1rem 1.2rem 1.2rem;
margin: 0 0 1rem 0;
background: var(--light);
scroll-margin-top: 4.2rem;
}
#lcc-app .lcc-card > h3 > span {
display: inline-flex;
align-items: center;
gap: 0.55rem;
}
#lcc-app h4 {
margin: 1.2rem 0 0.5rem 0;
font-size: 1rem;
}
#lcc-app h4:first-child {
margin-top: 0;
}
/* --- Form controls --- */
#lcc-app label {
display: block;
font-size: 0.82rem;
font-weight: 600;
color: var(--darkgray);
margin: 0.5rem 0 0.25rem 0;
}
#lcc-app input[type="text"],
#lcc-app input[type="search"],
#lcc-app select {
width: 100%;
min-height: 2.4rem;
padding: 0.4rem 0.6rem;
border: 1px solid var(--lcc-border);
border-radius: 7px;
background: var(--light);
color: var(--darkgray);
font: inherit;
}
#lcc-app input:focus,
#lcc-app select:focus {
outline: none;
border-color: var(--secondary);
box-shadow: 0 0 0 3px color-mix(in srgb, var(--secondary) 18%, transparent);
}
#lcc-app select.lcc-auto,
#lcc-app .lcc-auto {
width: auto;
max-width: 100%;
}
#lcc-app .lcc-grow {
flex: 1 1 220px;
}
#lcc-app .lcc-grid {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
gap: 0.2rem 1rem;
}
#lcc-app .lcc-grid label {
margin-top: 0;
}
#lcc-app .lcc-top {
display: flex;
gap: 1rem;
align-items: flex-end;
flex-wrap: wrap;
}
/* --- Buttons and links --- */
#lcc-app button {
font: inherit;
cursor: pointer;
border: 1px solid var(--lcc-border);
background: var(--light);
color: var(--darkgray);
border-radius: 7px;
padding: 0.3rem 0.7rem;
margin: 0;
}
#lcc-app button:hover:not(:disabled) {
border-color: var(--secondary);
color: var(--secondary);
}
#lcc-app button:disabled {
opacity: 0.5;
cursor: not-allowed;
}
#lcc-app button.lcc-primary {
background: var(--secondary);
color: var(--light);
border-color: var(--secondary);
padding: 0.65rem 1.2rem;
font-weight: 700;
}
#lcc-app button.lcc-primary:hover {
filter: brightness(1.1);
color: var(--light);
}
#lcc-app .lcc-linkbtn {
border: 0;
background: none;
padding: 0;
color: var(--secondary);
font-weight: normal;
text-decoration: underline;
text-underline-offset: 2px;
font-size: inherit;
}
#lcc-app a.lcc-link {
color: inherit;
text-decoration: none;
}
#lcc-app a.lcc-link.lcc-rules {
font-size: 0.78rem;
font-weight: normal;
color: var(--lcc-muted);
text-decoration: underline;
text-underline-offset: 2px;
margin-left: 0.3rem;
}
#lcc-app a.lcc-link:hover {
color: var(--secondary);
text-decoration: underline;
text-underline-offset: 3px;
}
/* --- Pills, status words and messages --- */
#lcc-app .lcc-pill {
display: inline-block;
line-height: 1.5;
padding: 0.12rem 0.6rem;
border-radius: 999px;
border: 1px solid var(--lcc-line);
font-size: 0.8rem;
white-space: nowrap;
background: var(--light);
}
#lcc-app .lcc-pill.lcc-ok {
color: var(--lcc-ok);
border-color: color-mix(in srgb, var(--lcc-ok) 35%, transparent);
}
#lcc-app .lcc-pill.lcc-warn {
color: var(--lcc-warn);
border-color: color-mix(in srgb, var(--lcc-warn) 35%, transparent);
}
/* A rules page that is still a work in progress (see wipPillHtml). */
#lcc-app .lcc-pill.lcc-wip {
color: var(--lcc-warn);
border-style: dashed;
border-color: color-mix(in srgb, var(--lcc-warn) 45%, transparent);
font-size: 0.72rem;
vertical-align: 0.1em;
}
/* a limit not reached yet ("0 of 2"): information, not a state */
#lcc-app .lcc-pill.lcc-pill-quiet {
color: var(--lcc-muted);
}
#lcc-app .lcc-pill.lcc-bad {
color: var(--lcc-bad);
border-color: var(--lcc-bad);
}
#lcc-app .lcc-ok {
color: var(--lcc-ok);
}
#lcc-app .lcc-bad {
color: var(--lcc-bad);
}
#lcc-app .lcc-warn {
color: var(--lcc-warn);
}
#lcc-app .lcc-muted {
color: var(--lcc-muted);
font-weight: normal;
}
#lcc-app .lcc-hint {
color: var(--lcc-muted);
font-size: 0.84rem;
margin: 0.35rem 0 0.2rem 0;
line-height: 1.4;
}
#lcc-app .lcc-bar {
display: flex;
flex-wrap: wrap;
gap: 0.5rem;
align-items: center;
margin: 0.2rem 0 0.6rem 0;
}
#lcc-app .lcc-subhead {
display: flex;
flex-wrap: wrap;
gap: 0.6rem;
align-items: center;
margin: 0 0 0.4rem 0;
}
#lcc-app .lcc-msg {
border-radius: 8px;
padding: 0.6rem 0.85rem;
margin: 0.5rem 0;
background: color-mix(in srgb, var(--lcc-todo) 7%, var(--light));
border: 1px solid color-mix(in srgb, var(--lcc-todo) 30%, transparent);
font-size: 0.88rem;
}
#lcc-app .lcc-msg.lcc-warn {
color: var(--lcc-warn);
background: color-mix(in srgb, var(--lcc-warn) 8%, var(--light));
border-color: color-mix(in srgb, var(--lcc-warn) 25%, transparent);
}
#lcc-app .lcc-okmsg {
color: var(--lcc-ok);
background: color-mix(in srgb, var(--lcc-ok) 7%, var(--light));
border-color: color-mix(in srgb, var(--lcc-ok) 25%, transparent);
}
/* --- Segmented control --- */
#lcc-app .lcc-seg {
display: inline-flex;
border: 1px solid var(--lcc-border);
border-radius: 8px;
overflow: hidden;
}
#lcc-app .lcc-seg label {
margin: 0;
padding: 0.4rem 0.9rem;
font-size: 0.86rem;
font-weight: 600;
color: var(--lcc-muted);
cursor: pointer;
}
#lcc-app .lcc-seg label + label {
border-left: 1px solid var(--lcc-border);
}
#lcc-app .lcc-seg label.on {
background: var(--secondary);
color: var(--light);
}
#lcc-app .lcc-seg input {
position: absolute;
opacity: 0;
pointer-events: none;
}
/* --- Steppers (− value +) --- */
#lcc-app .lcc-stepper {
display: inline-flex;
align-items: center;
gap: 0.15rem;
}
#lcc-app .lcc-stepper b {
min-width: 2.1rem;
text-align: center;
font-variant-numeric: tabular-nums;
}
#lcc-app .lcc-sbtn {
width: 2.1rem;
height: 2.1rem;
padding: 0;
border-radius: 50%;
font-size: 1.05rem;
line-height: 1;
display: inline-flex;
align-items: center;
justify-content: center;
}
/* The + of an add button is drawn with two bars rather than the "+" character, whose place in
its line differs from font to font (on the site's font it sat low in the circle). The button
keeps its "+" text, hidden, and its aria-label. */
#lcc-app .lcc-add {
position: relative;
width: 2.2rem;
height: 2.2rem;
padding: 0;
border-radius: 50%;
font-size: 0 !important;
color: var(--secondary);
border-color: color-mix(in srgb, var(--secondary) 45%, transparent);
}
#lcc-app .lcc-add::before,
#lcc-app .lcc-add::after {
content: "";
position: absolute;
left: 50%;
top: 50%;
width: 0.7rem;
height: 2px;
border-radius: 1px;
background: currentColor;
transform: translate(-50%, -50%);
}
#lcc-app .lcc-add::after {
transform: translate(-50%, -50%) rotate(90deg);
}
/* The − and + of a stepper are drawn the same way. */
#lcc-app .lcc-sbtn[data-delta] {
position: relative;
font-size: 0 !important;
}
#lcc-app .lcc-sbtn[data-delta]::before,
#lcc-app .lcc-sbtn[data-delta="1"]::after {
content: "";
position: absolute;
left: 50%;
top: 50%;
width: 0.65rem;
height: 2px;
border-radius: 1px;
background: currentColor;
transform: translate(-50%, -50%);
}
#lcc-app .lcc-sbtn[data-delta="1"]::after {
transform: translate(-50%, -50%) rotate(90deg);
}
#lcc-app table {
width: 100%;
border-collapse: collapse;
margin: 0.3rem 0;
}
#lcc-app th,
#lcc-app td {
padding: 0.35rem 0.4rem;
border-bottom: 1px solid var(--lcc-line);
text-align: left;
vertical-align: middle;
}
#lcc-app td.n,
#lcc-app th.n {
text-align: center;
white-space: nowrap;
}
#lcc-app details {
margin: 0.2rem 0;
}
#lcc-app details > summary {
cursor: pointer;
font-weight: 600;
padding: 0.25rem 0;
}
#lcc-app .lcc-card > h3 > span:first-child {
flex: 1 1 auto;
min-width: 0;
}
#lcc-app .lcc-card > h3 {
margin: 0 0 0.8rem 0;
display: flex;
justify-content: space-between;
align-items: center;
gap: 0.5rem;
font-size: 1.15rem;
flex-wrap: nowrap;
}
#lcc-app .lcc-card > h3 small {
flex: none;
}
#lcc-app .lcc-reset {
font-size: 0.85rem;
color: var(--lcc-muted);
border-color: transparent;
background: transparent;
text-decoration: underline;
text-underline-offset: 2px;
min-height: 2.4rem;
}
#lcc-app .lcc-reset:hover:not(:disabled) {
color: var(--lcc-bad);
border-color: transparent;
}
#lcc-app .lcc-reset[data-armed] {
color: var(--lcc-bad);
border-color: var(--lcc-bad);
text-decoration: none;
font-weight: 600;
}
#lcc-app .lcc-num {
display: inline-flex;
align-items: center;
justify-content: center;
width: 1.6rem;
height: 1.6rem;
border-radius: 50%;
background: var(--secondary);
color: var(--light);
font-size: 0.85rem;
font-weight: 700;
flex: none;
}
#lcc-app th {
font-size: 0.76rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.04em;
color: var(--lcc-muted);
}
#lcc-app th:first-child,
#lcc-app td:first-child {
padding-left: 0;
}
#lcc-app th:last-child,
#lcc-app td:last-child {
padding-right: 0;
}
#lcc-app .lcc-abbr {
font-size: 0.8rem;
color: var(--lcc-muted);
}
#lcc-app .lcc-num.ok {
background: var(--lcc-ok);
}
#lcc-app .lcc-num.todo {
background: var(--lcc-todo-strong);
}
#lcc-app .lcc-num.info {
background: color-mix(in srgb, var(--darkgray) 45%, var(--light));
}
#lcc-app .lcc-linkbtn.quiet {
color: inherit;
font-weight: normal;
}
#lcc-app th.r,
#lcc-app td.r {
text-align: right;
white-space: nowrap;
font-variant-numeric: tabular-nums;
}
#lcc-app td.r small {
display: block;
font-size: 0.76rem;
color: var(--lcc-muted);
}
#lcc-app button.lcc-sbtn:not(:disabled) {
border-color: color-mix(in srgb, var(--darkgray) 55%, transparent);
color: var(--darkgray);
}
#lcc-app button.lcc-sbtn:disabled {
opacity: 1;
border-color: color-mix(in srgb, var(--darkgray) 12%, transparent);
border-style: solid;
color: color-mix(in srgb, var(--darkgray) 28%, transparent);
background: transparent;
}
#lcc-app button.lcc-toggle {
border: 1px solid var(--lcc-border);
border-radius: 999px;
padding: 0.35rem 0.9rem;
min-height: 2.4rem;
background: transparent;
color: var(--darkgray);
font-weight: 600;
}
#lcc-app button.lcc-toggle.on {
background: color-mix(in srgb, var(--secondary) 13%, var(--light));
border-color: var(--secondary);
color: var(--secondary);
box-shadow: inset 0 0 0 1px var(--secondary);
}
/* --- Drop zones and file buttons --- */
#lcc-app .lcc-dropzone {
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
gap: 0.25rem;
width: 100%;
min-height: 7rem;
padding: 1rem;
border: 2px dashed var(--lcc-border);
border-radius: 10px;
text-align: center;
cursor: pointer;
background: var(--light);
}
#lcc-app .lcc-dropzone.over,
#lcc-app .lcc-dropzone:hover {
border-color: var(--secondary);
background: color-mix(in srgb, var(--secondary) 5%, var(--light));
}
#lcc-app .lcc-dropzone input,
#lcc-app .lcc-filebtn input {
position: absolute;
width: 1px;
height: 1px;
opacity: 0;
overflow: hidden;
}
#lcc-app .lcc-filebtn:hover {
border-color: var(--secondary);
color: var(--secondary);
}
#lcc-app .lcc-dropzone:focus-within,
#lcc-app .lcc-filebtn:focus-within {
outline: 2px solid var(--secondary);
outline-offset: 2px;
}
#lcc-app .lcc-hint code,
#lcc-app .lcc-dropzone code {
font-family: var(--codeFont, ui-monospace, monospace);
font-size: 0.88em;
padding: 0.05rem 0.32rem;
border-radius: 4px;
background: color-mix(in srgb, var(--darkgray) 10%, transparent);
color: var(--darkgray);
white-space: nowrap;
}
#lcc-app .lcc-filebtn {
position: relative;
display: inline-flex;
align-items: center;
justify-content: center;
cursor: pointer;
min-width: 6.6rem;
min-height: 2.5rem;
padding: 0.3rem 0.8rem;
border: 1px solid color-mix(in srgb, var(--darkgray) 30%, transparent);
font-size: 0.84rem;
font-weight: 600;
color: var(--darkgray);
background: var(--light);
border-radius: 999px;
}
#lcc-app .lcc-dropzone b {
font-size: 1rem;
letter-spacing: normal;
line-height: 1.35;
}
#lcc-app .lcc-dropzone span {
font-size: 0.85rem;
color: var(--lcc-muted);
font-weight: 400;
line-height: 1.35;
}
#lcc-app .lcc-h4sub {
font-weight: 400;
font-size: 0.85rem;
}
#lcc-app .lcc-status {
font-size: 0.8rem;
font-weight: 600;
padding: 0.15rem 0.6rem;
border-radius: 999px;
white-space: nowrap;
}
#lcc-app .lcc-status.ok {
color: var(--lcc-ok);
background: color-mix(in srgb, var(--lcc-ok) 10%, transparent);
}
#lcc-app .lcc-status.opt {
color: var(--lcc-muted);
background: color-mix(in srgb, var(--darkgray) 7%, transparent);
}
#lcc-app .lcc-status.todo {
color: var(--lcc-warn);
background: color-mix(in srgb, var(--lcc-warn) 11%, transparent);
}
/* Utility: keeps a short value (a price, a weight) on one line. */
#lcc-app .lcc-nw {
white-space: nowrap;
}
/* Small screens and other media. */
@media (hover: none) {
#lcc-app a.lcc-link:hover {
color: inherit;
text-decoration-color: color-mix(in srgb, var(--darkgray) 40%, transparent);
}
#lcc-app button:hover:not(:disabled) {
border-color: var(--lcc-border);
color: inherit;
}
}
@media (max-width: 600px) {
#lcc-app .lcc-top > .lcc-grow {
flex-basis: 100%;
}
#lcc-app {
font-size: 1rem;
}
#lcc-app .lcc-card {
padding: 0.9rem 0.85rem 1rem;
}
#lcc-app .lcc-sbtn {
width: 2.75rem;
height: 2.75rem;
}
#lcc-app .lcc-add {
width: 2.5rem;
height: 2.5rem;
}
#lcc-app .lcc-reset {
align-self: flex-end;
min-height: 2.2rem;
}
#lcc-app .lcc-top {
justify-content: flex-end;
gap: 0.2rem;
position: relative;
padding-top: 0;
}
#lcc-app .lcc-top .lcc-reset {
position: absolute;
top: -0.45rem;
right: 0;
margin: 0;
padding: 0.2rem 0;
align-self: auto;
}
#lcc-app .lcc-subhead .lcc-muted {
font-size: 0.82rem;
}
}
/* The site styles every checkbox as an Obsidian task-list box: a -1.4rem left margin, a 2px shift
and a faint border. Inside the form a checkbox sits where it is put, with a visible border. */
#lcc-app input[type="checkbox"] {
margin: 0;
transform: none;
flex: none;
width: 1.1rem;
height: 1.1rem;
border-color: color-mix(in srgb, var(--darkgray) 55%, transparent);
}
#lcc-app input[type="checkbox"]:focus-visible {
outline: 2px solid var(--secondary);
outline-offset: 2px;
border-color: var(--secondary);
}
/* Read out by screen readers, not shown */
#lcc-app .lcc-sronly {
position: absolute;
width: 1px;
height: 1px;
overflow: hidden;
clip-path: inset(50%);
white-space: nowrap;
}
/* Level Up: a pill button on the select's line */
#lcc-app .lcc-levelrow {
display: flex;
gap: 0.5rem;
align-items: stretch;
}
#lcc-app .lcc-levelrow select {
width: 9.5rem;
flex: none;
}
#lcc-app button.lcc-levelup {
border: 1px solid var(--lcc-border);
border-radius: 999px;
min-height: 2.4rem;
min-width: 6.5rem;
padding: 0.35rem 0.95rem;
font-weight: 600;
white-space: nowrap;
background: transparent;
color: var(--darkgray);
}
#lcc-app button.lcc-levelup:disabled {
opacity: 1;
color: var(--lcc-muted);
border-style: dashed;
font-weight: 400;
}
/* The gold bar: the gold left at the left, the Unlimited Funds chip at the right */
#lcc-app .lcc-goldbar {
justify-content: space-between;
}
#lcc-app .lcc-pill.lcc-gold {
white-space: normal;
max-width: 100%;
}
#lcc-app label.lcc-funds {
display: inline-flex;
align-items: center;
gap: 0.5rem;
margin: 0;
font-weight: 400;
font-size: 0.88rem;
white-space: nowrap;
cursor: pointer;
border: 1px solid var(--lcc-border);
border-radius: 999px;
padding: 0.3rem 0.85rem 0.3rem 0.7rem;
min-height: 2.2rem;
}
#lcc-app label.lcc-funds:hover {
border-color: var(--secondary);
}
#lcc-app label.lcc-funds:has(:checked) {
background: color-mix(in srgb, var(--secondary) 10%, var(--light));
border-color: var(--secondary);
}
@media (max-width: 600px) {
#lcc-app .lcc-goldbar {
flex-direction: column;
align-items: flex-start;
}
#lcc-app .lcc-levelrow select {
width: auto;
flex: 1 1 auto;
}
#lcc-app button.lcc-levelup {
min-height: 2.75rem;
}
}
/* Sticky progress bar and step menu. */
#lcc-app .lcc-nav {
position: static;
z-index: 5;
display: flex;
flex-direction: column;
align-items: stretch;
gap: 0.3rem;
padding: 0.55rem 0.7rem;
margin: 0 0 1rem 0;
background: color-mix(in srgb, var(--light) 94%, transparent);
backdrop-filter: blur(6px);
border: 1px solid var(--lcc-line);
border-radius: var(--lcc-r);
}
#lcc-app .lcc-navstep {
width: 1.85rem;
height: 1.85rem;
padding: 0;
border-radius: 50%;
font-size: 0.8rem;
font-weight: 700;
display: inline-flex;
align-items: center;
justify-content: center;
border: 2px solid var(--lcc-line);
background: var(--light);
color: var(--lcc-muted);
}
#lcc-app .lcc-navstep.ok {
background: var(--lcc-ok);
border-color: var(--lcc-ok);
color: #fff;
}
#lcc-app .lcc-navstep.cur {
box-shadow:
0 0 0 2px var(--light),
0 0 0 4px var(--secondary);
}
#lcc-app .lcc-navstep:hover:not(:disabled) {
border-color: var(--secondary);
}
#lcc-app .lcc-navpanel {
flex-basis: 100%;
display: grid;
gap: 0.15rem;
padding: 0.3rem 0 0.1rem;
border-top: 1px solid var(--lcc-line);
margin-top: 0.2rem;
}
#lcc-app .lcc-navrow {
display: flex;
align-items: center;
gap: 0.6rem;
border: 0;
background: transparent;
text-align: left;
padding: 0.45rem 0.3rem;
min-height: 2.75rem;
border-radius: 6px;
}
#lcc-app .lcc-navrow:hover {
background: var(--lcc-soft);
}
#lcc-app .lcc-navrow .lcc-navstep {
flex: none;
}
#lcc-app .lcc-navrowtext {
display: flex;
flex-direction: column;
min-width: 0;
}
#lcc-app .lcc-navrowtext small {
font-size: 0.78rem;
color: var(--lcc-muted);
font-weight: normal;
}
#lcc-app .lcc-navstep.todo {
border-color: var(--lcc-todo);
color: #8a5a00;
background: color-mix(in srgb, var(--lcc-todo) 10%, var(--light));
border-style: dashed;
}
#lcc-app .lcc-navstep.info {
border-style: dotted;
border: 2px solid transparent;
background: color-mix(in srgb, var(--darkgray) 10%, var(--light));
color: var(--lcc-muted);
}
#lcc-app .lcc-navlist {
list-style: none;
margin: 0;
padding: 0;
display: grid;
grid-template-columns: 1fr 1fr;
grid-template-rows: repeat(5, auto);
grid-auto-flow: column;
column-gap: 1.2rem;
row-gap: 0.1rem;
}
#lcc-app .lcc-navlist li {
margin: 0;
padding: 0;
}
#lcc-app .lcc-navlist li::before {
content: none;
}
#lcc-app button.lcc-navitem {
display: flex;
align-items: center;
gap: 0.6rem;
width: 100%;
border: 0;
background: transparent;
text-align: left;
padding: 0.3rem 0.4rem;
min-height: 2.5rem;
border-radius: 6px;
font-weight: normal;
}
#lcc-app button.lcc-navitem:hover:not(:disabled) {
background: var(--lcc-soft);
}
#lcc-app .lcc-navitem .lcc-navstep {
flex: none;
}
#lcc-app .lcc-navlabel {
flex: 1;
min-width: 0;
font-weight: 700;
font-size: 0.92rem;
color: var(--darkgray);
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;
}
#lcc-app .lcc-navword {
font-size: 0.8rem;
color: var(--lcc-muted);
white-space: nowrap;
}
#lcc-app .lcc-navword.todo {
color: var(--lcc-warn);
font-weight: 700;
}
#lcc-app .lcc-navword.ok {
color: var(--lcc-ok);
}
#lcc-app .lcc-navword.info {
color: var(--lcc-muted);
}
#lcc-app .lcc-menuword {
font-size: 0.78rem;
margin-left: 0.1rem;
}
#lcc-app .lcc-navmenu-btn {
display: none;
gap: 0.45rem;
}
#lcc-app #lcc-check:not(:empty) {
margin-bottom: 1rem;
}
/* Small screens and other media. */
@media (max-width: 480px) {
#lcc-app .lcc-navlist {
display: none;
}
#lcc-app .lcc-navmenu-btn {
display: inline-flex;
align-items: center;
justify-content: flex-start;
gap: 0.2rem;
font-weight: 700;
font-size: 0.9rem;
border: 0;
background: transparent;
padding: 0.35rem 0.1rem;
min-height: 2.6rem;
flex: 1 1 auto;
min-width: 0;
}
#lcc-app .lcc-navmenu-btn > span:first-child {
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;
}
#lcc-app .lcc-nav {
position: sticky;
top: 0;
flex-direction: row;
align-items: center;
flex-wrap: wrap;
padding: 0.3rem 0.6rem;
gap: 0.4rem;
}
}
@media (max-width: 600px) {
#lcc-app .lcc-nav {
flex-wrap: wrap;
row-gap: 0.35rem;
padding: 0.4rem 0.5rem;
}
#lcc-app .lcc-navstep {
width: 1.75rem;
height: 1.75rem;
font-size: 0.75rem;
}
#lcc-app .lcc-navlist {
grid-template-columns: 1fr;
grid-auto-flow: row;
grid-template-rows: none;
}
}
/* Load Character drop zone. */
#lcc-app .lcc-loadhead {
display: block;
}
#lcc-app .lcc-loadhead .lcc-hint {
margin: 0;
}
#lcc-app .lcc-load.over .lcc-loaddrop {
border-color: var(--secondary);
background: color-mix(in srgb, var(--secondary) 5%, var(--light));
}
#lcc-app .lcc-loadconfirm {
margin-top: 0.6rem;
}
#lcc-app .lcc-loadbtns {
display: flex;
gap: 0.5rem;
flex-wrap: wrap;
margin-top: 0.6rem;
}
#lcc-app .lcc-load .lcc-msg {
margin-top: 0.6rem;
margin-bottom: 0;
}
#lcc-app .lcc-load {
padding-top: 0.6rem;
padding-bottom: 0.6rem;
}
#lcc-app .lcc-loaddrop {
position: relative;
margin: 0;
min-height: 0;
padding: 0.7rem 1rem;
}
#lcc-app .lcc-loaddrop b {
font-size: 1.02rem;
}
/* Step 1: name, level and attributes. */
#lcc-app .lcc-arow {
display: grid;
grid-template-columns: minmax(8rem, 1fr) 9.5rem 3.6rem 4.6rem 3.6rem;
gap: 0.5rem;
align-items: center;
padding: 0.35rem 0 1.15rem 0;
border-bottom: 1px solid var(--lcc-line);
position: relative;
}
#lcc-app .lcc-ahead {
font-size: 0.75rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.04em;
color: var(--lcc-muted);
}
#lcc-app .lcc-ahead span:not(:first-child),
#lcc-app .lcc-atotal {
text-align: center;
}
#lcc-app .lcc-atotal b {
font-size: 1.1rem;
}
#lcc-app .lcc-atotal small {
display: block;
font-size: 0.76rem;
color: var(--lcc-muted);
line-height: 1.2;
}
#lcc-app .lcc-ahead span:nth-child(2) {
text-align: center;
}
#lcc-app .lcc-arow > .lcc-amod,
#lcc-app .lcc-arow > .lcc-atotal {
text-align: center;
font-variant-numeric: tabular-nums;
}
#lcc-app .lcc-arow > .lcc-acell {
justify-self: center;
}
#lcc-app .lcc-attrs {
display: grid;
gap: 0;
margin-top: 0.7rem;
}
#lcc-app .lcc-amod.zero {
color: var(--lcc-muted);
}
#lcc-app .lcc-ahead > span:not(:first-child) {
text-align: center;
justify-self: center;
}
#lcc-app .lcc-arow.lcc-ahead {
padding-top: 0;
padding-bottom: 0.35rem;
}
#lcc-app .lcc-acell {
display: flex;
flex-direction: column;
align-items: center;
position: relative;
}
#lcc-app .lcc-aname .lcc-abbr {
white-space: nowrap;
}
#lcc-app .lcc-whogrid {
grid-template-columns: minmax(0, 1fr) minmax(0, 1fr) auto;
}
/* A narrow card (a sidebar beside it, a split window): Name and Player on the first row, Level with
Level Up on the second. The phone rule below still makes one column. */
#lcc-app #lcc-who {
container-type: inline-size;
}
@container (max-width: 700px) {
#lcc-app .lcc-whogrid {
grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
row-gap: 0.8rem;
}
#lcc-app .lcc-whogrid > div:last-child {
grid-column: 1 / -1;
}
}
#lcc-app .lcc-alegend {
margin-top: 0.4rem;
}
#lcc-app .lcc-arow,
#lcc-app .lcc-arow.lcc-ahead {
padding-bottom: 0.35rem;
}
#lcc-app .lcc-arow .lcc-aname {
display: flex;
align-items: center;
justify-content: space-between;
gap: 0.6rem;
min-width: 0;
}
#lcc-app .lcc-arow .lcc-aname .lcc-cost {
position: static;
display: inline;
text-align: right;
white-space: nowrap;
margin: 0;
}
/* Small screens and other media. */
@media (max-width: 600px) {
#lcc-app #lcc-who {
padding-bottom: 0.4rem;
}
#lcc-app .lcc-arow .lcc-sbtn {
width: 2.75rem;
height: 2.75rem;
}
#lcc-app .lcc-whogrid {
grid-template-columns: minmax(0, 1fr);
}
#lcc-app .lcc-whogrid > div:first-child {
grid-column: 1/-1;
}
#lcc-app #lcc-who .lcc-grid {
row-gap: 0.8rem;
}
#lcc-app .lcc-arow {
grid-template-columns: minmax(0, 1fr) 7.9rem 1.9rem 2.1rem 2.1rem;
column-gap: 0.25rem;
row-gap: 0;
}
#lcc-app .lcc-arow .lcc-stepper {
gap: 0.15rem;
}
#lcc-app .lcc-ahead > span {
font-size: 0.66rem;
}
#lcc-app .lcc-aname .lcc-abbr {
display: block;
font-size: 0.72rem;
line-height: 1.1;
}
#lcc-app .lcc-arow .lcc-aname {
font-size: 0.86rem;
overflow-wrap: anywhere;
flex-direction: column;
align-items: flex-start;
justify-content: center;
gap: 0.05rem;
}
#lcc-app .lcc-arow .lcc-aname .lcc-cost {
text-align: left;
white-space: normal;
font-size: 0.72rem;
}
}
/* Steps 2-3: ancestry facts and rank lists (skills, expertise, saves). */
#lcc-app .lcc-facts {
display: grid;
grid-template-columns: repeat(3, minmax(0, 1fr));
gap: 0.6rem;
margin: 0.8rem 0 0.2rem 0;
}
#lcc-app .lcc-facts span {
border: 1px solid var(--lcc-line);
border-radius: 8px;
padding: 0.35rem 0.7rem;
min-width: 0;
}
#lcc-app .lcc-facts small {
display: block;
font-size: 0.76rem;
color: var(--lcc-muted);
text-transform: uppercase;
letter-spacing: 0.04em;
}
#lcc-app .lcc-ranks {
display: grid;
grid-template-columns: 1fr;
gap: 0 1.2rem;
}
#lcc-app .lcc-ranks.two {
grid-template-columns: 1fr 1fr;
}
#lcc-app .lcc-rank {
display: grid;
grid-template-columns: minmax(0, 1fr) 6.6rem 3rem;
gap: 0.4rem;
align-items: center;
padding: 0.2rem 0;
border-bottom: 1px solid var(--lcc-line);
min-height: 2.6rem;
}
#lcc-app .lcc-rtotal {
text-align: center;
font-variant-numeric: tabular-nums;
}
#lcc-app .lcc-rank > .lcc-stepper {
justify-self: center;
}
#lcc-app .lcc-rhead {
min-height: 0;
border-bottom: 0;
font-size: 0.76rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.04em;
color: var(--lcc-muted);
padding: 0;
}
#lcc-app .lcc-rhead span:nth-child(2) {
text-align: center;
}
#lcc-app .lcc-rhead span:last-child {
text-align: center;
}
#lcc-app .lcc-addexp {
margin-top: 0.6rem;
max-width: none;
}
#lcc-app .lcc-hd-sm {
display: none;
}
#lcc-app .lcc-rname .lcc-abbr {
white-space: nowrap;
}
#lcc-app .lcc-rname a.lcc-link {
font-weight: 400;
}
/* The two narrow columns leave the name room for the longest skill ("Animal Handling Awa") on one
line, so every row of the table has the same height. */
#lcc-app .lcc-rank.inc {
grid-template-columns: minmax(0, 1fr) 6.6rem 2.4rem 2.4rem;
gap: 0.3rem;
}
#lcc-app .lcc-ranks.two .lcc-rank.inc .lcc-rname .lcc-abbr {
display: block;
font-size: 0.72rem;
line-height: 1.1;
}
#lcc-app .lcc-rinc {
text-align: center;
font-variant-numeric: tabular-nums;
color: var(--lcc-ok);
font-weight: 600;
}
#lcc-app .lcc-rhead.inc span:nth-child(3) {
text-align: center;
}
#lcc-app .lcc-ranks.two .lcc-rhead.inc .lcc-hd-lg {
display: none;
}
#lcc-app .lcc-ranks.two .lcc-rhead.inc .lcc-hd-sm {
display: inline;
}
#lcc-app .lcc-ranks:not(.two) .lcc-rank.inc {
grid-template-columns: minmax(0, 1fr) 6.6rem 5.2rem 3rem;
}
#lcc-app button.lcc-rinc {
border: 0;
background: transparent;
padding: 0;
font: inherit;
font-weight: 700;
color: var(--lcc-ok);
cursor: pointer;
text-decoration: underline dotted;
text-underline-offset: 3px;
min-height: 2.1rem;
justify-self: center;
}
#lcc-app .lcc-rinc.none {
color: var(--lcc-muted);
font-weight: 400;
opacity: 1;
}
#lcc-app .lcc-rname .lcc-abbr,
#lcc-app .lcc-ranks.two .lcc-rank.inc .lcc-rname .lcc-abbr {
display: inline;
font-size: 0.78rem;
line-height: inherit;
white-space: nowrap;
margin-left: 0.15rem;
}
/* The "ranks left" pill again, under a long rank table: phones only. */
#lcc-app .lcc-subfoot {
display: none;
margin: 0.5rem 0 0 0;
}
/* Small screens and other media. */
@media (max-width: 600px) {
#lcc-app .lcc-subfoot {
display: flex;
}
#lcc-app .lcc-rname {
font-size: 0.92rem;
}
#lcc-app .lcc-rank {
min-height: 2.9rem;
padding: 0.1rem 0;
grid-template-columns: minmax(0, 1fr) 7.9rem 2.8rem;
}
#lcc-app .lcc-ranks.two {
grid-template-columns: 1fr;
}
#lcc-app .lcc-rcol.second .lcc-rhead {
display: none;
}
#lcc-app .lcc-hd-lg {
display: none;
}
#lcc-app .lcc-hd-sm {
display: inline;
}
#lcc-app .lcc-facts {
grid-template-columns: 1fr;
gap: 0;
border: 1px solid var(--lcc-line);
border-radius: 8px;
max-width: none;
}
#lcc-app .lcc-facts span {
display: flex;
justify-content: space-between;
align-items: baseline;
border: 0;
border-bottom: 1px solid var(--lcc-line);
border-radius: 0;
padding: 0.45rem 0.7rem;
}
#lcc-app .lcc-facts span:last-child {
border-bottom: 0;
}
#lcc-app .lcc-ranks {
grid-template-columns: 1fr;
}
#lcc-app .lcc-rank.inc {
grid-template-columns: minmax(0, 1fr) 7.6rem 2.1rem 2.5rem;
gap: 0.25rem;
}
#lcc-app .lcc-ranks:not(.two) .lcc-rank.inc {
grid-template-columns: minmax(0, 1fr) 7.6rem 2.1rem 2.5rem;
}
/* One column on phones: if a name still needs a second line on a very narrow screen, every row
of the table grows with it instead of one row standing out. */
#lcc-app .lcc-rcol {
display: grid;
grid-template-columns: minmax(0, 1fr);
grid-template-rows: auto;
grid-auto-rows: 1fr;
}
#lcc-app .lcc-rcol.second {
grid-template-rows: none;
}
#lcc-app .lcc-ranks:not(.two) .lcc-rhead.inc .lcc-hd-lg {
display: none;
}
#lcc-app .lcc-ranks:not(.two) .lcc-rhead.inc .lcc-hd-sm {
display: inline;
}
#lcc-app .lcc-rank .lcc-rname {
overflow-wrap: anywhere;
min-width: 0;
padding-right: 0.2rem;
}
#lcc-app .lcc-rname .lcc-abbr,
#lcc-app .lcc-ranks.two .lcc-rank.inc .lcc-rname .lcc-abbr {
display: block;
margin-left: 0;
font-size: 0.72rem;
line-height: 1.1;
}
}
/* Step 4: talent browser and my talents. */
#lcc-app .lcc-cost {
display: block;
font-size: 0.76rem;
color: var(--lcc-muted);
line-height: 1.2;
}
/* As high as a Remove button, so a row without one (the additional ancestry) has the same height
and its text sits in the middle like the others. */
#lcc-app .lcc-mthead {
display: flex;
justify-content: space-between;
align-items: center;
gap: 0.5rem;
flex-wrap: nowrap;
min-height: 2.2rem;
}
#lcc-app .lcc-tgroup {
border-top: 1px solid var(--lcc-line);
padding: 0;
}
/* --- One talent in the browser ---
As compact as a taken talent's row: a small + and little air. Phones keep a finger-sized +
(see the small-screen rules). */
#lcc-app .lcc-talent {
display: grid;
grid-template-columns: 1.8rem 1fr auto;
gap: 0.6rem;
align-items: start;
padding: 0.35rem 0;
border-top: 1px dashed var(--lcc-line);
}
#lcc-app .lcc-talent > .lcc-add {
width: 1.8rem;
height: 1.8rem;
}
#lcc-app .lcc-talent.blocked .lcc-tname {
opacity: 0.7;
}
#lcc-app .lcc-tname {
font-weight: 600;
}
#lcc-app .lcc-req {
font-size: 0.8rem;
color: var(--lcc-muted);
}
#lcc-app .lcc-why {
font-size: 0.8rem;
color: var(--lcc-bad);
}
/* taken as often as it can be: not an error */
#lcc-app .lcc-why.lcc-why-limit,
#lcc-app .lcc-mtlimit {
font-size: 0.8rem;
color: var(--lcc-muted);
}
#lcc-app .lcc-group-h {
display: flex;
justify-content: space-between;
align-items: center;
font-size: 0.76rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.05em;
color: var(--lcc-muted);
margin: 0.8rem 0 0.45rem 0;
padding-bottom: 0.2rem;
border-bottom: 1px solid var(--lcc-line);
}
#lcc-app .lcc-group-h .lcc-pill {
text-transform: none;
letter-spacing: 0;
}
#lcc-app .lcc-swap {
font-size: 0.76rem;
font-weight: 600;
text-transform: none;
letter-spacing: 0;
color: var(--lcc-muted);
margin-right: 0.3rem;
}
#lcc-app p.lcc-swap {
margin: -0.15rem 0 0.45rem 0;
font-size: 0.8rem;
color: var(--lcc-muted);
}
#lcc-app .lcc-mtname {
flex: 1 1 auto;
min-width: 0;
}
#lcc-app .lcc-mtname small {
display: block;
font-size: 0.78rem;
color: var(--lcc-muted);
font-weight: normal;
}
#lcc-app .lcc-mytalent label:first-of-type {
margin-top: 0.4rem;
}
/* --- My talents --- */
#lcc-app .lcc-mylist {
display: grid;
margin: 0.4rem 0 0.8rem 0;
gap: 0;
}
#lcc-app .lcc-caret {
display: inline-block;
width: 0;
height: 0;
border-left: 5px solid transparent;
border-right: 5px solid transparent;
border-top: 6px solid currentColor;
margin-left: 0.5rem;
vertical-align: middle;
}
#lcc-app .lcc-mytalent {
background: var(--light);
border: 0;
border-bottom: 1px solid var(--lcc-line);
border-radius: 0;
padding: 0.2rem 0;
}
#lcc-app #lcc-add > h4 {
margin-top: 1.3rem;
}
#lcc-app .lcc-chev {
flex: none;
width: 0.5rem;
height: 0.5rem;
border-right: 2px solid currentColor;
border-bottom: 2px solid currentColor;
transform: rotate(-45deg);
opacity: 0.55;
margin-right: 0.3rem;
}
/* --- LP meter --- */
#lcc-app .lcc-lpmeter {
display: grid;
grid-template-columns: repeat(2, minmax(0, 1fr));
border: 1px solid var(--lcc-line);
border-radius: 8px;
overflow: hidden;
margin: 0.2rem 0 0.8rem 0;
}
#lcc-app .lcc-lpcell {
padding: 0.45rem 0.7rem;
border-right: 1px solid var(--lcc-line);
min-width: 0;
}
#lcc-app .lcc-lpcell:last-child {
border-right: 0;
}
#lcc-app .lcc-lpcell small {
display: block;
font-size: 0.76rem;
color: var(--lcc-muted);
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;
}
#lcc-app .lcc-lpcell b {
font-size: 1rem;
}
#lcc-app .lcc-lpcell.lcc-warn {
background: color-mix(in srgb, var(--lcc-todo) 8%, var(--light));
}
#lcc-app .lcc-lpcell.lcc-warn b {
color: var(--lcc-warn);
}
#lcc-app .lcc-lpcell.lcc-ok b {
color: var(--lcc-ok);
}
#lcc-app .lcc-copies {
flex: none;
}
#lcc-app .lcc-copies .lcc-stepper b {
min-width: 2.4rem;
}
#lcc-app .lcc-tgroup > summary::-webkit-details-marker {
display: none;
}
/* The same triangle as a talent group's (.lcc-tgcaret), so both read as "this folds". */
#lcc-app .lcc-tgroup > summary > span:first-child::before {
content: "";
display: inline-block;
width: 0;
height: 0;
border-left: 0.32rem solid transparent;
border-right: 0.32rem solid transparent;
border-top: 0.42rem solid var(--lcc-muted);
margin-right: 0.45rem;
vertical-align: 0.1em;
transition: transform 0.15s;
transform: rotate(-90deg);
}
#lcc-app .lcc-tgroup[open] > summary > span:first-child::before {
transform: none;
}
#lcc-app .lcc-tcount {
font-weight: normal;
font-size: 0.85rem;
color: var(--lcc-muted);
white-space: nowrap;
}
#lcc-app .lcc-tcount .lcc-pill {
font-size: 0.75rem;
}
#lcc-app button.lcc-remove:hover:not(:disabled),
#lcc-app button.lcc-remove:focus-visible {
border-color: color-mix(in srgb, var(--lcc-bad) 50%, transparent);
color: var(--lcc-bad);
}
#lcc-app .lcc-mtactions {
display: flex;
align-items: center;
gap: 0.5rem;
flex: none;
}
#lcc-app p.lcc-swap.lcc-dups {
margin: 0.6rem 0 0.2rem 0;
font-weight: normal;
}
#lcc-app .lcc-tgroup > summary > span:first-child {
flex: none;
}
#lcc-app .lcc-lpcell.lcc-bad {
background: color-mix(in srgb, var(--lcc-bad) 8%, var(--light));
}
#lcc-app .lcc-lpcell.lcc-bad b {
color: var(--lcc-bad);
}
/* --- Talent groups and trees --- */
#lcc-app button.lcc-tgh {
width: 100%;
background: transparent;
border: 0;
border-bottom: 2px solid var(--lcc-line);
border-radius: 0;
cursor: pointer;
text-align: left;
font-family: inherit;
min-height: 2rem;
padding-left: 0;
padding-right: 0;
}
#lcc-app button.lcc-tgh:hover:not(:disabled) {
color: var(--dark);
}
#lcc-app button.lcc-tgh:disabled {
cursor: default;
opacity: 1;
}
#lcc-app .lcc-tgcaret {
display: inline-block;
width: 0;
height: 0;
border-left: 0.32rem solid transparent;
border-right: 0.32rem solid transparent;
border-top: 0.42rem solid currentColor;
margin-right: 0.45rem;
vertical-align: 0.1em;
transition: transform 0.15s;
}
#lcc-app .lcc-tgh.shut .lcc-tgcaret {
transform: rotate(-90deg);
}
#lcc-app button.lcc-tgh:disabled .lcc-tgcaret {
display: none;
}
#lcc-app .lcc-tgh {
display: flex;
justify-content: space-between;
align-items: baseline;
gap: 0.6rem;
margin: 0.55rem 0 0.1rem 0;
padding-bottom: 0.2rem;
border-bottom: 2px solid var(--lcc-line);
font-size: 0.78rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.05em;
color: var(--lcc-muted);
}
#lcc-app .lcc-tgh > span:last-child {
font-weight: 600;
text-transform: none;
letter-spacing: 0;
font-size: 0.8rem;
}
#lcc-app .lcc-tgh + .lcc-tgroup {
border-top: 0;
}
#lcc-app #lcc-treebtn:empty {
display: none;
}
#lcc-app .lcc-tgroup > summary {
cursor: pointer;
font-weight: 600;
padding: 0.3rem 0;
display: flex;
justify-content: space-between;
align-items: center;
gap: 0.6rem;
list-style: none;
padding-left: 0.2rem;
}
#lcc-app .lcc-talent > .lcc-add {
align-self: start;
}
#lcc-app .lcc-talent .lcc-tname {
display: flex;
flex-wrap: wrap;
align-items: center;
column-gap: 0.4rem;
min-height: 1.8rem;
}
#lcc-app .lcc-talent > .lcc-cost-pill {
align-self: start;
margin-top: 0.12rem;
}
/* A row with nothing under the name: the +, the name (however it wraps) and the cost share one
centre line. A row with a requirement or reason under the name keeps them at its top. */
#lcc-app .lcc-talent.lcc-oneline {
align-items: center;
}
#lcc-app .lcc-talent.lcc-oneline > .lcc-add,
#lcc-app .lcc-talent.lcc-oneline > .lcc-cost-pill {
align-self: center;
margin-top: 0;
}
#lcc-app .lcc-req.met {
color: var(--lcc-ok);
}
/* --- Search and filters --- */
#lcc-app .lcc-filters .lcc-toggle {
white-space: nowrap;
}
#lcc-app #lcc-treebtn {
display: inline-flex;
gap: 0.5rem;
flex-wrap: wrap;
}
#lcc-app .lcc-spchoice {
display: grid;
grid-template-columns: minmax(0, 1fr) minmax(0, 1.5fr);
gap: 0.5rem 0.8rem;
max-width: calc(100% - 7.5rem);
margin-top: 0.35rem;
}
#lcc-app .lcc-spchoice label {
margin-top: 0;
}
#lcc-app .lcc-spmany {
display: grid;
grid-template-columns: repeat(3, minmax(0, 1fr));
gap: 0.4rem;
}
#lcc-app .lcc-spmany > label {
grid-column: 1/-1;
}
#lcc-app .lcc-mtline {
line-height: 1.5;
}
#lcc-app .lcc-mtline > b {
font-weight: 700;
}
#lcc-app .lcc-mtmeta,
#lcc-app .lcc-mtpick {
color: var(--lcc-muted);
font-size: 0.9rem;
}
/* The pick status is a line of its own under the name, on every screen. */
#lcc-app .lcc-mtpick {
display: block;
line-height: 1.3;
padding-bottom: 0.2rem;
}
#lcc-app .lcc-mtpick.todo {
color: var(--lcc-warn);
}
#lcc-app .lcc-lpcell.lcc-neutral b {
color: var(--darkgray);
}
/* Remove and Remove all have one width, so they form a column at the right edge and the
steppers a second column left of it. */
#lcc-app .lcc-mytalent .lcc-remove {
width: 6.6rem;
min-width: 0;
padding: 0.2rem 0.4rem;
min-height: 2.2rem;
font-weight: 500;
}
/* --- Talent choices --- */
#lcc-app .lcc-choicebox {
margin: 0.45rem 0 0.1rem 0;
padding: 0.55rem 0.75rem 0.7rem 0.75rem;
border-radius: 8px;
background: color-mix(in srgb, var(--darkgray) 4%, var(--light));
border: 1px solid var(--lcc-line);
}
#lcc-app .lcc-choicebox label:first-of-type {
margin-top: 0;
}
#lcc-app .lcc-choicebox select {
max-width: 100%;
}
#lcc-app .lcc-choicebox .lcc-spchoice {
max-width: none;
grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
margin-top: 0;
}
#lcc-app .lcc-choicebox .lcc-spchoice select {
width: 100%;
}
#lcc-app .lcc-lpnote {
margin: 0.35rem 0 0 0;
}
#lcc-app button.lcc-remove {
flex: none;
min-width: 6.6rem;
border: 1px solid color-mix(in srgb, var(--darkgray) 22%, transparent);
background: transparent;
font-size: 0.84rem;
font-weight: 600;
padding: 0.3rem 0.8rem;
min-height: 2.5rem;
text-decoration: none;
border-radius: 999px;
color: var(--darkgray);
}
/* Small screens and other media. */
@media (max-width: 600px) {
#lcc-app .lcc-tgroup {
padding: 0;
}
#lcc-app .lcc-tgh {
margin-top: 0.8rem;
min-height: 2.4rem;
padding-bottom: 0.3rem;
}
#lcc-app button.lcc-remove {
min-height: 2.75rem;
}
#lcc-app .lcc-tgroup > summary > span:first-child {
flex: 1 1 auto;
}
#lcc-app .lcc-lpcell {
padding: 0.4rem 0.5rem;
}
#lcc-app .lcc-lpcell small {
white-space: normal;
line-height: 1.2;
}
#lcc-app .lcc-filters #lcc-q {
grid-column: 1/-1;
}
#lcc-app .lcc-tgroup > summary {
min-height: 2.75rem;
flex-wrap: wrap;
row-gap: 0;
padding-top: 0.35rem;
padding-bottom: 0.35rem;
}
#lcc-app .lcc-talent .lcc-tname {
min-height: 2.5rem;
}
#lcc-app .lcc-talent > .lcc-add {
width: 2.5rem;
height: 2.5rem;
}
#lcc-app .lcc-cost-pill {
grid-column: 2;
justify-self: start;
}
#lcc-app .lcc-talent {
grid-template-columns: 2.5rem minmax(0, 1fr) auto;
padding: 0.35rem 0;
}
#lcc-app .lcc-talent > .lcc-cost-pill {
grid-column: 3;
justify-self: end;
align-self: start;
margin-top: 0.45rem;
}
#lcc-app .lcc-filters .lcc-toggle {
width: 100%;
padding-left: 0.75rem;
padding-right: 0.75rem;
font-size: 0.9rem;
}
#lcc-app .lcc-spchoice {
grid-template-columns: 1fr;
max-width: none;
}
#lcc-app .lcc-spmany {
grid-template-columns: 1fr;
}
/* every row has the same air above and below, and Remove sits level with the name block */
#lcc-app .lcc-mytalent {
padding: 0.5rem 0;
}
#lcc-app .lcc-mthead {
flex-wrap: nowrap;
align-items: center;
min-height: 2.75rem;
}
/* Remove sits at the top right of every row. A copy stepper does not fit beside it, so it goes
on a line of its own under the name. */
#lcc-app .lcc-mytalent:has(.lcc-copies) .lcc-mthead {
flex-wrap: wrap;
}
#lcc-app .lcc-mytalent:has(.lcc-copies) .lcc-mtactions {
display: contents;
}
#lcc-app .lcc-mytalent:has(.lcc-copies) .lcc-mtname {
flex: 1 1 0;
order: 1;
}
#lcc-app .lcc-mytalent:has(.lcc-copies) .lcc-remove {
order: 2;
flex: none;
}
#lcc-app .lcc-mytalent:has(.lcc-copies) .lcc-copies {
order: 3;
flex: 1 1 100%;
margin: 0.3rem 0 0 0;
}
#lcc-app .lcc-mtactions {
margin-left: auto;
flex: none;
}
#lcc-app .lcc-mtline .lcc-mtmeta {
display: block;
font-size: 0.85rem;
}
#lcc-app .lcc-mtline .lcc-mtdot {
display: none;
}
#lcc-app .lcc-mtline .lcc-mtpick {
font-size: 0.85rem;
}
#lcc-app .lcc-mytalent .lcc-remove {
min-height: 2.75rem;
}
#lcc-app .lcc-choicebox .lcc-spchoice {
grid-template-columns: 1fr;
}
#lcc-app .lcc-filters {
display: grid;
gap: 0.5rem;
grid-template-columns: 1fr 1fr;
}
#lcc-app .lcc-filters > .lcc-toggle[data-act="toggleLocked"] {
grid-column: 1/-1;
}
#lcc-app .lcc-filters #lcc-treebtn .lcc-toggle {
font-size: 0.84rem;
padding-left: 0.3rem;
padding-right: 0.3rem;
}
#lcc-app #lcc-treebtn {
display: contents;
}
}
/* Step 5: spell and technique picks, prepared spells. */
#lcc-app .lcc-pick {
border: 1px solid var(--lcc-line);
border-radius: 8px;
padding: 0.8rem 0.95rem 0.9rem;
margin: 0.7rem 0;
}
#lcc-app .lcc-pick:first-child {
margin-top: 0;
}
#lcc-app .lcc-pick-text {
color: var(--lcc-muted);
font-size: 0.84rem;
margin: 0.2rem 0 0.3rem 0;
}
#lcc-app .lcc-pick-math {
font-size: 0.84rem;
margin: 0.2rem 0;
}
#lcc-app .lcc-chips {
display: flex;
flex-wrap: wrap;
gap: 0.45rem;
}
#lcc-app button.lcc-chip {
border: 1px solid color-mix(in srgb, var(--darkgray) 30%, transparent);
border-radius: 999px;
background: var(--light);
color: var(--darkgray);
padding: 0.35rem 0.85rem;
font-size: 0.88rem;
line-height: 1.2;
min-height: 2.1rem;
}
#lcc-app button.lcc-chip:hover:not(:disabled) {
border-color: var(--secondary);
color: var(--secondary);
}
/* "WIP" after a spell or technique whose rules page is still a work in progress. */
#lcc-app .lcc-wipmark {
margin-left: 0.35rem;
padding: 0 0.3rem;
border: 1px dashed currentColor;
border-radius: 4px;
font-size: 0.68rem;
letter-spacing: 0.04em;
color: var(--lcc-warn);
}
#lcc-app button.lcc-chip.on,
#lcc-app button.lcc-chip.on:hover {
background: color-mix(in srgb, var(--lcc-ok) 12%, var(--light));
border-color: var(--lcc-ok);
color: var(--lcc-ok);
font-weight: 700;
box-shadow: inset 0 0 0 1px var(--lcc-ok);
}
#lcc-app button.lcc-chip:disabled {
opacity: 1;
color: color-mix(in srgb, var(--darkgray) 72%, var(--light));
border-style: dashed;
border-color: var(--lcc-border);
background: transparent;
}
#lcc-app button.lcc-chip.dup:disabled {
border-style: solid;
background: var(--lcc-soft);
}
#lcc-app button.lcc-chip small {
font-size: 0.75rem;
color: var(--lcc-muted);
}
#lcc-app .lcc-pick-head {
display: flex;
justify-content: space-between;
gap: 0.5rem;
flex-wrap: nowrap;
align-items: flex-start;
}
#lcc-app .lcc-pick-head > span:first-child {
flex: 1 1 auto;
min-width: 0;
}
#lcc-app .lcc-pick-head > .lcc-status {
flex: none;
}
#lcc-app .lcc-prepchips button.lcc-chip.on,
#lcc-app .lcc-prepchips button.lcc-chip.on:hover {
background: color-mix(in srgb, var(--lcc-ok) 12%, var(--light));
color: var(--lcc-ok);
border-color: var(--lcc-ok);
box-shadow: inset 0 0 0 1px var(--lcc-ok);
}
/* Small screens and other media. */
@media (hover: none) {
#lcc-app button.lcc-chip:hover:not(:disabled) {
border-color: color-mix(in srgb, var(--darkgray) 30%, transparent);
color: var(--darkgray);
}
#lcc-app button.lcc-chip.on:hover {
color: var(--lcc-ok);
border-color: var(--lcc-ok);
}
}
@media (max-width: 600px) {
#lcc-app button.lcc-chip {
min-height: 2.5rem;
font-size: 0.92rem;
}
}
/* Step 6: premade packs, shop and your gear. */
#lcc-app #lcc-cart table + .lcc-grid {
margin-top: 1rem;
}
/* --- Worn armour and shield --- */
#lcc-app .lcc-worn {
margin-top: 0.6rem;
}
#lcc-app .lcc-worn > .lcc-muted {
font-size: 0.8rem;
}
/* --- Shop --- */
#lcc-app .lcc-shopbox > summary {
font-size: 1rem;
font-weight: 700;
padding: 0.3rem 0;
cursor: pointer;
}
#lcc-app .lcc-shopbox[open] > summary {
margin-bottom: 0.5rem;
}
/* --- Premade Packs --- */
#lcc-app .lcc-packbox {
margin: 0.4rem 0 1rem 0;
border: 1px solid var(--lcc-line);
border-radius: 8px;
background: var(--light);
}
#lcc-app .lcc-packbox > summary {
cursor: pointer;
padding: 0.6rem 0.9rem;
min-height: 2.75rem;
display: list-item;
}
#lcc-app .lcc-packsum {
font-weight: 700;
}
#lcc-app .lcc-packname a.lcc-link {
color: var(--darkgray);
}
#lcc-app .lcc-packname .lcc-pill {
margin-left: 0.35rem;
font-size: 0.75rem;
}
#lcc-app .lcc-pack {
display: grid;
align-items: center;
padding: 0.55rem 0;
border-top: 1px solid var(--lcc-line);
grid-template-columns: minmax(0, 1fr) auto auto;
grid-template-areas: "n p b" "l p b";
gap: 0.15rem 0.9rem;
}
#lcc-app .lcc-packname {
font-weight: 600;
grid-area: n;
}
#lcc-app .lcc-packlist {
font-size: 0.83rem;
color: var(--lcc-muted);
line-height: 1.4;
grid-area: l;
}
/* Prices and buttons have fixed widths so they line up from one pack to the next. */
#lcc-app .lcc-packprice {
font-variant-numeric: tabular-nums;
white-space: nowrap;
grid-area: p;
min-width: 3.6rem;
text-align: right;
}
#lcc-app .lcc-packbtn {
grid-area: b;
}
/* --- Treasure Pouch: a section of its own under the items, in the same table so that its
columns line up with theirs. Its heading looks like the "Your Gear" heading. --- */
#lcc-app .lcc-geartbl tr.lcc-pouch > th {
border-bottom: 0;
padding: 1.2rem 0 0.1rem 0;
font-size: 1.02rem;
font-weight: 700;
color: var(--dark);
text-transform: none;
letter-spacing: 0;
}
#lcc-app .lcc-geartbl tr.lcc-gearnone > td {
border-bottom: 0;
padding-left: 0;
}
/* What the coins, the gemstones and the whole pouch come to. */
#lcc-app .lcc-geartbl tr.lcc-pouchsum > td {
color: var(--lcc-muted);
font-size: 0.9rem;
border-bottom: 0;
padding-top: 0.25rem;
padding-bottom: 0.1rem;
}
#lcc-app .lcc-geartbl tr.lcc-pouchsum:not(.lcc-pouchtot) > td:first-child {
padding-left: 0.9rem;
}
#lcc-app .lcc-geartbl tr.lcc-inpouch + tr.lcc-pouchsum > td {
padding-top: 0.45rem;
}
#lcc-app .lcc-geartbl tr.lcc-pouchtot > td {
color: var(--darkgray);
font-size: 1rem;
font-weight: 700;
padding-bottom: 1.4rem;
}
#lcc-app .lcc-totof {
font-size: 0.8rem;
margin-left: 0.3rem;
}
/* the value of a pouch row at the end of its name's line: phones only (see below) */
#lcc-app .lcc-sumgp {
display: none;
}
/* an item that costs more than the gold left: its price, the reason, is grey and its name is
faded like the name of a locked talent */
#lcc-app .lcc-shoptbl tr.lcc-dear .lcc-shopcost {
color: var(--lcc-muted);
}
#lcc-app .lcc-shoptbl tr.lcc-dear .lcc-shopname {
opacity: 0.7;
}
/* why some + buttons of the shop are faded */
#lcc-app p.lcc-shopshort {
margin: 0.5rem 0 0.1rem 0;
}
#lcc-app .lcc-coinqty {
font-weight: 700;
}
/* --- Your Gear table --- */
#lcc-app .lcc-geartbl td.lcc-wt small,
#lcc-app .lcc-geartbl td.r small {
display: block;
font-size: 0.75rem;
color: var(--lcc-muted);
}
/* the total stands apart from the pouch above it: space, its rule, space */
#lcc-app .lcc-geartot td {
border-top: 2px solid var(--lcc-line);
padding-top: 0.7rem;
}
#lcc-app .lcc-geartot.over td b {
color: var(--lcc-bad);
}
#lcc-app .lcc-gmeta {
display: none;
}
#lcc-app .lcc-geartbl {
width: 100%;
table-layout: auto;
}
#lcc-app .lcc-geartbl td:first-child {
overflow-wrap: anywhere;
min-width: 0;
}
#lcc-app .lcc-geartbl td {
vertical-align: top;
}
#lcc-app .lcc-geartbl td.n {
vertical-align: top;
}
#lcc-app .lcc-shopbox {
margin-top: 1rem;
border-top: 0;
padding-top: 0;
}
#lcc-app h4.lcc-shoph {
margin: 0 0 0.5rem 0;
font-size: 1rem;
}
#lcc-app #lcc-cart {
margin-top: 1.1rem;
}
#lcc-app .lcc-shoptbl {
width: 100%;
border-collapse: collapse;
}
/* A shop row is as compact as a talent row in Add Talents: the same small + and the same air.
Phones keep a finger-sized + (see the small-screen rules). */
#lcc-app .lcc-shoptbl td {
padding: 0.2rem 0.4rem;
vertical-align: middle;
border-bottom: 1px solid var(--lcc-line);
}
#lcc-app .lcc-shoptbl td.lcc-addcell {
width: 1.8rem;
padding-left: 0;
padding-right: 0.2rem;
}
#lcc-app .lcc-shoptbl .lcc-add {
display: block; /* not inline: an inline button rests on the text's baseline, 3px low */
width: 1.8rem;
height: 1.8rem;
}
#lcc-app .lcc-shoptbl .lcc-shopwt {
width: 5.5rem;
white-space: nowrap;
color: var(--lcc-muted);
font-size: 0.9rem;
}
#lcc-app .lcc-shoptbl .lcc-shopcost {
width: 5rem;
white-space: nowrap;
}
#lcc-app .lcc-shopinfo {
font-size: 0.82rem;
}
#lcc-app .lcc-shoptbl td.r {
text-align: right;
}
#lcc-app #lcc-shop details > summary {
list-style: none;
display: flex;
justify-content: space-between;
align-items: center;
font-size: 0.76rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.04em;
color: var(--darkgray);
padding: 0.55rem 0;
border-bottom: 2px solid var(--lcc-line);
cursor: pointer;
min-height: 2.4rem;
box-sizing: border-box;
}
#lcc-app #lcc-shop details > summary::-webkit-details-marker {
display: none;
}
#lcc-app #lcc-shop details > summary::before {
content: "";
display: inline-block;
width: 0;
height: 0;
border-left: 5px solid currentColor;
border-top: 4px solid transparent;
border-bottom: 4px solid transparent;
margin-right: 0.55rem;
transition: transform 0.15s;
}
#lcc-app #lcc-shop details[open] > summary::before {
transform: rotate(90deg);
}
#lcc-app #lcc-shop details > summary > .lcc-muted {
margin-left: auto;
text-transform: none;
letter-spacing: 0;
font-weight: 500;
}
#lcc-app .lcc-pack.on .lcc-packname {
color: var(--lcc-ok, #2f6b3a);
}
#lcc-app .lcc-packbox,
#lcc-app .lcc-shopbox,
#lcc-app #lcc-cart {
margin: 0.9rem 0 0 0;
padding: 0.75rem 0.9rem 0.85rem 0.9rem;
border: 1px solid var(--lcc-line);
border-radius: 10px;
background: var(--light);
}
#lcc-app .lcc-packbox > h4.lcc-packsum {
font-size: 1rem;
padding: 0;
margin: 0 0 0.25rem 0;
}
#lcc-app .lcc-packbox .lcc-packs {
padding: 0;
}
#lcc-app h4.lcc-gearh {
margin-top: 0;
}
#lcc-app #lcc-cart:empty {
display: none;
}
#lcc-app .lcc-packbox h4,
#lcc-app .lcc-shopbox h4,
#lcc-app #lcc-cart h4.lcc-gearh {
font-size: 1.02rem;
}
#lcc-app .lcc-packbox > .lcc-hint {
padding: 0;
margin: 0 0 0.4rem 0;
}
#lcc-app .lcc-packs {
display: flex;
flex-direction: column;
margin: 0;
}
/* What a pack lists but the shop does not sell. */
#lcc-app .lcc-packnote {
display: block;
margin-top: 0.15rem;
}
/* Why this pack cannot be bought right now. */
#lcc-app .lcc-packshort {
color: var(--lcc-warn);
}
/* Buy Pack and Remove Pack are one button in two states: same width, same lettering. */
#lcc-app button.lcc-packbtn {
width: 7.8rem;
min-width: 0;
padding-left: 0.4rem;
padding-right: 0.4rem;
font-size: 0.88rem;
font-weight: 600;
}
/* Small screens and other media. */
@media (max-width: 600px) {
#lcc-app #lcc-cart .lcc-grid {
row-gap: 0.8rem;
}
#lcc-app .lcc-pack {
/* the price goes under the name, so names stay on one line */
grid-template-columns: minmax(0, 1fr) auto;
grid-template-areas: "n b" "p b" "l l";
}
#lcc-app .lcc-packprice {
text-align: left;
min-width: 0;
font-size: 0.88rem;
color: var(--lcc-muted);
}
#lcc-app .lcc-geartbl .lcc-gw {
display: none;
}
#lcc-app .lcc-gmeta {
display: block;
font-size: 0.8rem;
line-height: 1.35;
color: var(--lcc-muted);
margin-top: 0.1rem;
}
#lcc-app .lcc-geartot .lcc-gmeta {
font-size: 0.88rem;
color: var(--darkgray);
}
/* The Qty column is exactly as wide as a stepper, so the steppers end at the card's edge. */
#lcc-app .lcc-geartbl th.n,
#lcc-app .lcc-geartbl td.n {
width: 7.9rem;
padding-left: 0;
padding-right: 0;
}
/* In the pouch the values form a column of their own at the end of the name column, under
the word "Value": every coin, every gemstone and the sums. */
#lcc-app .lcc-geartbl .lcc-sumgp {
display: block;
float: right;
margin-left: 0.6rem;
font-variant-numeric: tabular-nums;
}
#lcc-app .lcc-geartbl tr.lcc-pouchsum .lcc-gmeta {
font-weight: 400;
}
#lcc-app .lcc-geartot.over .lcc-gmeta b {
color: var(--lcc-bad);
}
/* weight and AC stand on the small line under the name */
#lcc-app .lcc-shoptbl .lcc-shopwt,
#lcc-app .lcc-shoptbl .lcc-shopinfo {
display: none;
}
/* the price is as wide as its text, so the name has the rest of the row */
#lcc-app .lcc-shoptbl .lcc-shopcost {
width: 1%;
}
#lcc-app .lcc-shoptbl .lcc-gmeta {
margin-top: 0;
}
#lcc-app .lcc-shoptbl td {
padding: 0.35rem 0.25rem;
}
#lcc-app .lcc-shoptbl td.lcc-addcell {
width: 2.5rem;
padding-right: 0.25rem;
}
#lcc-app .lcc-shoptbl .lcc-add {
width: 2.5rem;
height: 2.5rem;
}
#lcc-app .lcc-packbox,
#lcc-app .lcc-shopbox,
#lcc-app #lcc-cart {
padding: 0.65rem 0.7rem 0.75rem 0.7rem;
}
#lcc-app button.lcc-packbtn {
width: 7rem;
padding-left: 0.3rem;
padding-right: 0.3rem;
}
}
/* Step 7: calculated stats, special skills and weapon attacks. */
#lcc-app .lcc-stats {
display: grid;
grid-template-columns: repeat(auto-fill, minmax(170px, 1fr));
gap: 0.55rem;
}
#lcc-app .lcc-stitle {
display: block;
font-size: 0.76rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.04em;
color: var(--lcc-muted);
white-space: normal;
overflow-wrap: anywhere;
line-height: 1.25;
}
/* --- Stat cards --- */
#lcc-app .lcc-stat b {
display: block;
font-size: 1.3rem;
line-height: 1.3;
}
#lcc-app .lcc-calc {
display: block;
margin-top: 0.1rem;
font-size: 0.76rem;
line-height: 1.35;
color: var(--lcc-muted);
}
#lcc-app .lcc-after {
display: block;
margin-top: 0.1rem;
}
#lcc-app .lcc-after.lcc-dmg {
margin-top: 0.15rem;
color: var(--darkgray);
font-size: 0.88rem;
}
/* --- Attribute and save tiles --- */
#lcc-app .lcc-attrline {
display: grid;
grid-template-columns: repeat(8, minmax(0, 1fr));
gap: 0.4rem;
margin: 0 0 0.8rem 0;
}
#lcc-app .lcc-attrbox small {
font-size: 0.74rem;
text-transform: uppercase;
letter-spacing: 0.04em;
}
#lcc-app .lcc-attrbox small a.lcc-link {
color: var(--lcc-muted);
font-weight: 700;
}
#lcc-app .lcc-attrbox b {
font-size: 1.15rem;
font-variant-numeric: tabular-nums;
}
#lcc-app .lcc-attrbox:not(.hassave) {
justify-content: flex-start;
}
/* --- Boxes: Armour, Evasion, Resources --- */
#lcc-app .lcc-minibox {
border: 1px solid var(--lcc-line);
border-radius: 8px;
padding: 0.5rem 0.8rem;
background: var(--light);
display: flex;
flex-direction: column;
gap: 0.1rem;
}
#lcc-app .lcc-minibox > b {
font-size: 1.4rem;
line-height: 1.2;
}
#lcc-app .lcc-minibox small {
font-size: 0.76rem;
color: var(--lcc-muted);
}
#lcc-app .lcc-armgrid {
display: grid;
grid-template-columns: repeat(3, minmax(0, 1fr));
gap: 0.3rem 1rem;
margin-top: 0.2rem;
}
#lcc-app .lcc-armv {
display: flex;
flex-direction: column;
min-width: 0;
}
#lcc-app .lcc-armv > b {
font-size: 1.4rem;
line-height: 1.2;
}
#lcc-app .lcc-armv .lcc-stitle a.lcc-link,
#lcc-app .lcc-minibox .lcc-stitle a.lcc-link {
color: var(--lcc-muted);
}
#lcc-app .lcc-boxh {
display: block;
margin-bottom: 0.35rem;
font-weight: 700;
font-size: 0.95rem;
color: var(--darkgray);
}
#lcc-app .lcc-attrbox {
display: flex;
flex-direction: column;
align-items: center;
border: 1px solid var(--lcc-line);
border-radius: 8px;
background: var(--light);
padding: 0.45rem 0.25rem 0.5rem 0.25rem;
}
#lcc-app .lcc-attrbox > b {
font-size: 1.25rem;
line-height: 1.25;
}
#lcc-app .lcc-attrbox .lcc-savev {
padding-top: 0.25rem;
border-top: 1px solid var(--lcc-line);
color: var(--lcc-muted);
width: 100%;
text-align: center;
display: flex;
flex-direction: column;
align-items: center;
gap: 0.05rem;
margin-top: 0.4rem;
padding: 0.4rem 0 0 0;
font-size: 0.7rem;
text-transform: uppercase;
letter-spacing: 0.05em;
}
#lcc-app .lcc-attrbox .lcc-savev b {
color: var(--darkgray);
margin-left: 0.15rem;
font-size: 1.1rem;
margin: 0;
text-transform: none;
letter-spacing: 0;
line-height: 1.2;
font-variant-numeric: tabular-nums;
}
#lcc-app .lcc-boxrow {
display: grid;
gap: 0.5rem;
margin: 0 0 0.8rem 0;
align-items: stretch;
grid-template-columns: minmax(0, 3fr) minmax(0, 1fr);
}
#lcc-app .lcc-resbox {
margin: 0 0 0.8rem 0;
}
#lcc-app .lcc-resbox .lcc-boxh a.lcc-link {
color: var(--darkgray);
}
#lcc-app .lcc-specials {
border: 1px solid var(--lcc-line);
border-radius: 8px;
padding: 0.55rem 0.8rem 0.3rem 0.8rem;
background: var(--light);
margin-top: 0;
}
#lcc-app .lcc-specials > .lcc-boxh {
margin-bottom: 0.1rem;
border-bottom: 0;
}
#lcc-app .lcc-spect {
font-size: 0.76rem;
color: var(--lcc-muted);
line-height: 1.25;
}
#lcc-app .lcc-spect a.lcc-link {
color: var(--lcc-muted);
}
#lcc-app .lcc-anhead .lcc-boxh {
margin-bottom: 0.2rem;
}
#lcc-app .lcc-ecbox .lcc-armv {
margin-top: 0.2rem;
}
#lcc-app .lcc-specials .lcc-boxh {
margin-bottom: 0.15rem;
}
/* --- Weapon Attacks --- */
#lcc-app .lcc-weapons > .lcc-boxh + .lcc-wrow {
border-top: 0;
}
#lcc-app .lcc-wname a.lcc-link {
color: var(--darkgray);
}
#lcc-app .lcc-wv {
display: flex;
flex-direction: column;
min-width: 0;
}
#lcc-app .lcc-wv > b {
font-size: 1.25rem;
line-height: 1.25;
}
/* "Disadvantage: Heavy (2), Str +1" under the attack of a weapon too heavy for the character */
#lcc-app .lcc-wv small.lcc-wdis {
color: var(--lcc-warn);
font-weight: 600;
}
#lcc-app .lcc-wv small {
font-size: 0.76rem;
color: var(--lcc-muted);
}
/* "Ki Strike: +2d8 on a hit" under the Unarmed Strike's damage */
#lcc-app .lcc-wv small.lcc-wextra {
color: var(--darkgray);
}
/* --- Companion (Animal Companion): the chosen creature's numbers, notes and actions --- */
#lcc-app .lcc-companions {
gap: 0.6rem;
margin: 0.75rem 0 0.8rem 0;
}
#lcc-app .lcc-comp + .lcc-comp {
border-top: 1px solid var(--lcc-line);
padding-top: 0.6rem;
}
#lcc-app .lcc-comphead {
display: flex;
flex-wrap: wrap;
align-items: baseline;
gap: 0.2rem 0.6rem;
font-weight: 600;
}
#lcc-app .lcc-compstats {
display: grid;
grid-template-columns: repeat(5, minmax(0, 1fr));
gap: 0.3rem 1rem;
margin-top: 0.3rem;
}
#lcc-app .lcc-compstats > span {
display: flex;
flex-direction: column;
min-width: 0;
}
#lcc-app .lcc-compstats b {
font-size: 1.15rem;
line-height: 1.25;
}
#lcc-app .lcc-compnote {
margin: 0.4rem 0 0 0;
font-size: 0.86rem;
color: var(--lcc-muted);
}
#lcc-app .lcc-compfeat {
margin: 0.4rem 0 0 0;
padding-left: 1.1rem;
font-size: 0.9rem;
line-height: 1.4;
}
#lcc-app .lcc-wdmg {
font-size: 0.95rem;
line-height: 1.3;
padding-top: 0.15rem;
}
#lcc-app .lcc-resgrid {
display: grid;
gap: 0.5rem 1rem;
margin-top: 0.2rem;
grid-template-columns: repeat(auto-fit, minmax(9.5rem, 1fr));
}
#lcc-app .lcc-wname {
font-weight: 700;
align-self: start;
padding-top: 0;
}
#lcc-app .lcc-boxsub {
display: block;
font-weight: 400;
font-size: 0.8rem;
margin: 0.1rem 0 0 0;
}
#lcc-app .lcc-anbox > .lcc-boxh,
#lcc-app .lcc-ansent > .lcc-boxh {
display: block;
text-align: center;
}
/* --- Special Skills table --- */
#lcc-app .lcc-sgrid > * {
padding: 0.5rem;
border-top: 1px solid var(--lcc-line);
min-width: 0;
}
#lcc-app .lcc-sgrid > .lcc-sh {
font-size: 0.72rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.04em;
color: var(--lcc-muted);
border-top: 0;
padding: 0.2rem 0 0.3rem 0;
}
#lcc-app .lcc-sh.c,
#lcc-app .lcc-sv {
text-align: center;
}
#lcc-app .lcc-sname {
padding-top: 0.75rem;
}
#lcc-app .lcc-sname b a.lcc-link,
#lcc-app .lcc-sname b {
color: var(--darkgray);
}
#lcc-app .lcc-sv {
display: flex;
flex-direction: column;
gap: 0.35rem;
align-items: center;
}
#lcc-app .lcc-sv.none {
color: var(--lcc-muted);
padding-top: 0.75rem;
}
#lcc-app .lcc-svi {
display: flex;
flex-direction: column;
align-items: center;
}
#lcc-app .lcc-svi > b {
font-size: 1.25rem;
line-height: 1.25;
}
#lcc-app .lcc-svi > small {
font-size: 0.74rem;
color: var(--lcc-muted);
}
#lcc-app .lcc-svl {
font-size: 0.74rem;
color: var(--lcc-muted);
}
#lcc-app .lcc-svl a.lcc-link {
color: var(--lcc-muted);
}
#lcc-app .lcc-stat {
border: 1px solid var(--lcc-line);
border-radius: 8px;
padding: 0.5rem 0.7rem;
min-height: 5.4rem;
overflow-wrap: anywhere;
display: flex;
flex-direction: column;
justify-content: flex-start;
min-width: 0;
}
#lcc-app .lcc-stat .lcc-calc {
overflow-wrap: break-word;
}
/* Cards in one row of the grid share three row tracks (title, value, calculation), so their values
line up even when one title needs two lines, and no card keeps an empty line for a second one.
The space between card rows is a margin, because a row gap would also open up inside each card. */
@supports (grid-template-rows: subgrid) {
#lcc-app .lcc-corestats {
row-gap: 0;
}
#lcc-app .lcc-corestats > .lcc-stat {
display: grid;
grid-template-rows: subgrid;
grid-row: span 3;
align-content: start;
min-height: 0;
margin-bottom: 0.55rem;
}
#lcc-app .lcc-corestats > .lcc-stat > .lcc-calc {
min-height: 1.66rem;
}
}
#lcc-app .lcc-sgrid {
display: grid;
grid-template-columns: minmax(0, 1.1fr) repeat(var(--n), minmax(0, 1fr));
align-items: start;
column-gap: 0;
}
#lcc-app .lcc-sgrid > .lcc-sh:first-child,
#lcc-app .lcc-sgrid > .lcc-sname {
padding-left: 0;
}
#lcc-app .lcc-wrow {
display: grid;
gap: 0.3rem 0;
align-items: start;
padding: 0.4rem 0;
border-top: 1px solid var(--lcc-line);
grid-template-columns: minmax(0, 1.1fr) repeat(3, minmax(0, 1fr));
}
#lcc-app .lcc-wrow > * {
padding-left: 0.5rem;
padding-right: 0.5rem;
}
/* The first column (weapon name, and the header's "Weapon") lines up with the card's text. */
#lcc-app .lcc-wrow > :first-child {
padding-left: 0;
}
#lcc-app .lcc-wrow > .lcc-wv {
align-items: center;
text-align: center;
}
#lcc-app .lcc-wprops {
display: block;
font-weight: 400;
font-size: 0.78rem;
color: var(--lcc-muted);
margin-top: 0.25rem;
line-height: 1.35;
}
#lcc-app .lcc-wprops .lcc-spect {
display: block;
}
#lcc-app .lcc-wprops a.lcc-link {
color: var(--lcc-muted);
}
#lcc-app .lcc-weapons {
display: block;
margin: 0.75rem 0 0.8rem 0;
}
#lcc-app .lcc-whead {
font-size: 0.72rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.04em;
color: var(--lcc-muted);
padding: 0.2rem 0 0.3rem 0;
border-top: 0;
}
#lcc-app .lcc-whead > span:not(:first-child) {
text-align: center;
}
#lcc-app .lcc-weapons > .lcc-whead + .lcc-wrow {
border-top: 1px solid var(--lcc-line);
}
#lcc-app .lcc-corestats {
margin: 0 0 0.8rem 0;
grid-template-columns: repeat(3, minmax(0, 1fr));
}
#lcc-app .lcc-provisional {
margin-bottom: 0.8rem;
}
/* The short weight warning under the Carrying Capacity card: one amber line, as far from the
cards above as from the box below. */
#lcc-app p.lcc-carrywarn {
margin: 0.6rem 0 0.8rem 0;
font-size: 0.88rem;
font-weight: 600;
color: var(--lcc-warn);
}
/* Small screens and other media. */
@media (max-width: 600px) {
#lcc-app .lcc-compstats {
grid-template-columns: repeat(3, minmax(0, 1fr));
}
#lcc-app .lcc-armgrid .lcc-armv > .lcc-stitle {
min-height: 2.5em;
display: flex;
align-items: flex-start;
}
#lcc-app .lcc-armgrid {
grid-template-columns: repeat(3, minmax(0, 1fr));
column-gap: 0.5rem;
}
/* Older browsers without subgrid: two lines reserved for every stat title, so neighbouring
cards' values line up. */
@supports not (grid-template-rows: subgrid) {
#lcc-app .lcc-stat > .lcc-stitle {
min-height: 2.9em;
display: flex;
align-items: flex-start;
}
}
#lcc-app .lcc-attrline {
grid-template-columns: repeat(4, minmax(0, 1fr));
}
#lcc-app .lcc-stats {
grid-template-columns: repeat(2, minmax(0, 1fr));
}
#lcc-app .lcc-boxrow {
grid-template-columns: 1fr;
}
#lcc-app .lcc-attrbox .lcc-savev {
flex-direction: row;
justify-content: center;
gap: 0.35rem;
align-items: baseline;
}
#lcc-app .lcc-wname {
grid-column: 1/-1;
}
#lcc-app .lcc-sgrid {
grid-template-columns: repeat(var(--n), minmax(0, 1fr));
}
#lcc-app .lcc-sgrid > .lcc-sh:first-child {
display: none;
}
#lcc-app .lcc-sname {
grid-column: 1/-1;
padding: 0.6rem 0.5rem 0 0;
}
#lcc-app .lcc-sname + .lcc-sv,
#lcc-app .lcc-sname ~ .lcc-sv {
border-top: 0;
}
#lcc-app .lcc-sh.c {
font-size: 0.66rem;
}
#lcc-app .lcc-wrow {
grid-template-columns: repeat(3, minmax(0, 1fr));
}
#lcc-app .lcc-wrow > .lcc-wname {
grid-column: 1/-1;
padding-right: 0;
}
#lcc-app .lcc-wrow > .lcc-wv {
padding-left: 0.2rem;
padding-right: 0.2rem;
}
}
@media (min-width: 601px) {
#lcc-app .lcc-wrow {
grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.8fr) minmax(0, 0.8fr) minmax(0, 1.4fr);
}
}
@media (max-width: 500px) {
#lcc-app .lcc-wrow {
display: block;
}
#lcc-app .lcc-wrow > .lcc-wname {
display: block;
margin-bottom: 0.25rem;
}
#lcc-app .lcc-wrow > .lcc-wv {
display: grid;
grid-template-columns: 5rem minmax(0, 1fr);
align-items: baseline;
text-align: left;
padding: 0.15rem 0;
column-gap: 0.5rem;
}
#lcc-app .lcc-wrow > .lcc-wv > .lcc-spect {
grid-row: 1 / span 2;
}
#lcc-app .lcc-wrow > .lcc-wv > b {
font-size: 1.1rem;
}
#lcc-app .lcc-wrow > .lcc-wv > small {
grid-column: 2;
}
#lcc-app .lcc-whead {
display: none;
}
}
@media (min-width: 501px) {
#lcc-app .lcc-wrow:not(.lcc-whead) .lcc-wv > .lcc-spect {
display: none;
}
#lcc-app .lcc-wrow:not(.lcc-whead) > .lcc-wname {
padding-top: 0.2rem;
}
}
@media (max-width: 760px) {
#lcc-app .lcc-corestats {
grid-template-columns: repeat(2, minmax(0, 1fr));
}
}
/* Step 8: character analysis charts. */
#lcc-app .lcc-ana {
display: flex;
flex-direction: column;
gap: 0.7rem;
}
#lcc-app .lcc-anbox {
border: 1px solid var(--lcc-line);
border-radius: 8px;
padding: 0.6rem 0.9rem 0.7rem 0.9rem;
background: var(--light);
min-width: 0;
}
#lcc-app .lcc-ansent {
border-left: 4px solid var(--secondary);
}
#lcc-app .lcc-antext {
font-size: 1.15rem;
line-height: 1.45;
margin: 0.05rem 0 0 0;
}
#lcc-app .lcc-antext b {
color: var(--secondary);
font-weight: 700;
}
#lcc-app .lcc-anhead {
display: flex;
justify-content: space-between;
align-items: baseline;
gap: 0.3rem 0.8rem;
flex-wrap: wrap;
}
/* --- Source of Power bar --- */
#lcc-app .lcc-anbar {
display: flex;
height: 1.5rem;
border-radius: 6px;
overflow: hidden;
margin: 0.45rem 0 0.55rem 0;
background: color-mix(in srgb, var(--darkgray) 8%, transparent);
}
#lcc-app .lcc-anbar > span {
display: block;
height: 100%;
}
#lcc-app .lcc-anbar > span + span {
border-left: 2px solid var(--light);
}
#lcc-app .lcc-anlegend {
display: flex;
flex-wrap: wrap;
gap: 0.3rem 1.1rem;
font-size: 0.9rem;
}
#lcc-app .lcc-anlegend > span {
white-space: nowrap;
}
#lcc-app .lcc-anlegend i {
display: inline-block;
width: 0.8rem;
height: 0.8rem;
border-radius: 3px;
margin-right: 0.4rem;
vertical-align: -0.08em;
}
#lcc-app .lcc-anlegend b {
font-weight: 600;
color: var(--lcc-muted);
margin-left: 0.15rem;
font-variant-numeric: tabular-nums;
}
/* --- Talent Groups donut --- */
#lcc-app .lcc-donutwrap svg {
flex: none;
}
#lcc-app .lcc-donutn {
font-size: 26px;
font-weight: 700;
fill: var(--darkgray);
}
#lcc-app .lcc-donutl {
font-size: 12px;
fill: var(--lcc-muted);
}
/* --- Role Profile radar --- */
#lcc-app .lcc-radgrid {
fill: none;
stroke: color-mix(in srgb, var(--darkgray) 28%, transparent);
stroke-width: 1.1;
}
#lcc-app .lcc-radshape {
/* not see-through: the grid stays behind the shape */
fill: color-mix(in srgb, var(--secondary) 18%, var(--light));
stroke: var(--secondary);
stroke-width: 2.5;
stroke-linejoin: round;
}
#lcc-app .lcc-raddot {
fill: var(--secondary);
stroke: var(--light);
stroke-width: 1.5;
}
#lcc-app .lcc-radlbl.top {
fill: var(--darkgray);
font-weight: 700;
}
#lcc-app .lcc-radlbl.low {
fill: var(--lcc-warn);
}
#lcc-app .lcc-donutwrap {
display: flex;
align-items: center;
margin-top: 0.4rem;
flex-wrap: nowrap;
gap: 0.9rem;
}
#lcc-app .lcc-anlegcol {
flex-direction: column;
gap: 0.3rem;
font-size: 0.86rem;
}
#lcc-app .lcc-angrid > .lcc-anbox:first-child {
display: flex;
flex-direction: column;
}
/* Label size in the chart's own units: small enough that the side labels leave the hexagon most
of the card's width. */
#lcc-app .lcc-radlbl {
fill: var(--lcc-muted);
font-size: 15px;
}
#lcc-app .lcc-angrid {
display: grid;
gap: 0.7rem;
grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
align-items: stretch;
}
#lcc-app .lcc-angrid > .lcc-anbox {
display: flex;
flex-direction: column;
}
#lcc-app .lcc-angrid > .lcc-anbox .lcc-radar {
flex: 1 1 auto;
}
/* --- LP per Talent Tree bars --- */
#lcc-app .lcc-hbars {
display: flex;
flex-direction: column;
gap: 0.45rem;
margin-top: 0.55rem;
}
#lcc-app .lcc-hbar {
display: grid;
grid-template-columns: minmax(6rem, 11rem) minmax(0, 1fr);
gap: 0.8rem;
align-items: center;
}
#lcc-app .lcc-hbl {
text-align: right;
font-size: 0.92rem;
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;
}
#lcc-app .lcc-hbf {
display: block;
height: 1.55rem;
border-radius: 3px;
min-width: 4px;
flex: none;
}
#lcc-app .lcc-hbv {
font-weight: 700;
font-size: 0.9rem;
white-space: nowrap;
font-variant-numeric: tabular-nums;
}
#lcc-app .lcc-hbv small {
font-weight: 400;
color: var(--lcc-muted);
margin-left: 0.15rem;
}
#lcc-app .lcc-hbt {
display: flex;
align-items: center;
gap: 0.5rem;
min-width: 0;
position: relative;
}
#lcc-app .lcc-radar {
width: 100%;
display: block;
margin: 0.1rem auto 0 auto;
overflow: visible;
max-width: none;
}
/* The donut grows with the card's width up to 220px, with room around it; the donut and its
legend sit in the middle of the height the Role Profile beside it gives the row, so any spare
height is shared above and below rather than left under the legend. */
#lcc-app .lcc-angrid > .lcc-anbox:first-child .lcc-donutwrap {
flex: 1 1 auto;
flex-direction: column;
align-items: center;
justify-content: center;
flex-wrap: nowrap;
gap: 1rem;
margin-top: 0.5rem;
}
#lcc-app .lcc-angrid > .lcc-anbox:first-child .lcc-donutwrap svg {
width: min(100%, 220px);
height: auto;
aspect-ratio: 1;
}
#lcc-app .lcc-angrid > .lcc-anbox:first-child .lcc-anlegcol {
flex-direction: row;
flex-wrap: wrap;
justify-content: center;
gap: 0.35rem 1.1rem;
}
#lcc-app .lcc-anbox .lcc-anhead {
justify-content: center;
text-align: center;
}
/* Small screens and other media. */
@media (max-width: 600px) {
#lcc-app .lcc-antext {
font-size: 1.05rem;
}
#lcc-app .lcc-donutwrap {
flex-wrap: wrap;
}
#lcc-app .lcc-hbar {
grid-template-columns: 1fr;
gap: 0.1rem;
}
#lcc-app .lcc-hbl {
font-size: 0.85rem;
text-align: left;
}
#lcc-app .lcc-hbars {
gap: 0.55rem;
}
#lcc-app .lcc-angrid > .lcc-anbox:first-child .lcc-donutwrap {
flex-direction: column;
justify-content: flex-start;
}
#lcc-app .lcc-angrid > .lcc-anbox:first-child .lcc-donutwrap svg {
width: min(100%, 190px);
}
}
@media (max-width: 760px) {
#lcc-app .lcc-angrid {
grid-template-columns: 1fr;
}
}
@media (min-width: 601px) {
#lcc-app .lcc-hbars {
display: grid;
grid-template-columns: max-content minmax(0, 1fr);
column-gap: 0.8rem;
row-gap: 0.45rem;
padding: 0 0.4rem;
}
#lcc-app .lcc-hbar {
display: contents;
}
#lcc-app .lcc-hbl {
max-width: 14rem;
}
}
/* Step 9: backstory, quick facts and NPCs. */
/* A Quick Facts question above its answer; the answer sits at the bottom, so the two boxes of a
row line up when one question wraps. */
#lcc-app .lcc-qfact {
display: flex;
flex-direction: column;
justify-content: flex-end;
gap: 0.2rem;
margin: 0;
font-size: 0.88rem;
font-weight: 600;
color: var(--darkgray);
}
#lcc-app .lcc-qfact input {
width: 100%;
margin: 0;
font-weight: 400;
}
#lcc-app .lcc-npcs {
display: flex;
flex-direction: column;
gap: 0;
margin: 0.6rem 0 0.8rem 0;
}
/* --- NPC cards --- */
#lcc-app .lcc-npcf {
display: block;
margin: 0;
}
#lcc-app .lcc-npcf input {
width: 100%;
margin: 0;
font-weight: normal;
}
#lcc-app .lcc-npcl {
display: none;
}
/* --- Portrait --- */
#lcc-app .lcc-portrait {
margin: 0.3rem 0 1rem 0;
}
#lcc-app .lcc-portpic {
position: relative;
width: 13rem;
max-width: 70%;
margin: 0.9rem auto 0;
}
#lcc-app .lcc-portpic img {
width: 100%;
height: auto;
border-radius: 8px;
border: 1px solid var(--lcc-line);
}
/* --- Text and list sections --- */
#lcc-app .lcc-stsec {
margin: 1.1rem 0 0 0;
}
#lcc-app .lcc-stsec > h4 {
margin: 0 0 0.15rem 0;
}
#lcc-app .lcc-stsec > .lcc-hint {
margin: 0 0 0.45rem 0;
}
#lcc-app #lcc-storywrap textarea {
width: 100%;
box-sizing: border-box;
font: inherit;
font-size: 0.95rem;
line-height: 1.45;
padding: 0.5rem 0.65rem;
border: 1px solid var(--lcc-line);
border-radius: 6px;
background: var(--light);
color: var(--darkgray);
resize: none;
overflow: hidden;
field-sizing: content;
min-height: 2.75rem;
}
#lcc-app #lcc-storywrap textarea:focus {
outline: 2px solid color-mix(in srgb, var(--secondary) 55%, transparent);
outline-offset: 1px;
}
/* --- Rich text box of a text section, with its formatting buttons under it in one frame --- */
#lcc-app .lcc-rich {
border: 1px solid var(--lcc-line);
border-radius: 6px;
background: var(--light);
}
#lcc-app .lcc-rich:focus-within {
outline: 2px solid color-mix(in srgb, var(--secondary) 55%, transparent);
outline-offset: 1px;
}
#lcc-app .lcc-richbox {
box-sizing: border-box;
padding: 0.5rem 0.65rem;
font-size: 0.95rem;
line-height: 1.45;
color: var(--darkgray);
white-space: pre-wrap;
overflow-wrap: anywhere;
outline: none;
cursor: text;
}
#lcc-app .lcc-richbox > div,
#lcc-app .lcc-richbox p {
margin: 0;
}
#lcc-app .lcc-richbox ul,
#lcc-app .lcc-richbox ol {
margin: 0;
padding-left: 1.5rem;
}
#lcc-app .lcc-richbox ul {
list-style: disc outside;
}
#lcc-app .lcc-richbox ol {
list-style: decimal outside;
}
#lcc-app .lcc-richbox li {
margin: 0;
padding: 0;
}
#lcc-app .lcc-richbox li::marker {
color: var(--secondary);
}
#lcc-app .lcc-richbox b,
#lcc-app .lcc-richbox strong {
font-weight: 700;
color: inherit;
}
#lcc-app .lcc-richbox i,
#lcc-app .lcc-richbox em {
font-style: italic;
}
/* Titles in a box are plain bold lines, a little larger for the upper levels; the page's own
heading styles (font, colour, margins) do not belong here. */
#lcc-app .lcc-richbox h1,
#lcc-app .lcc-richbox h2,
#lcc-app .lcc-richbox h3,
#lcc-app .lcc-richbox h4,
#lcc-app .lcc-richbox h5,
#lcc-app .lcc-richbox h6 {
margin: 0;
padding: 0;
border: 0;
font: inherit;
font-weight: 700;
font-size: 1.12em;
line-height: 1.45;
color: inherit;
letter-spacing: 0;
text-transform: none;
}
/* Air above a title is what tells it from a bold line. */
#lcc-app .lcc-richbox > * + h1,
#lcc-app .lcc-richbox > * + h2,
#lcc-app .lcc-richbox > * + h3,
#lcc-app .lcc-richbox > * + h4,
#lcc-app .lcc-richbox > * + h5,
#lcc-app .lcc-richbox > * + h6 {
margin-top: 0.45em;
}
#lcc-app .lcc-richbox h1 {
font-size: 1.3em;
}
#lcc-app .lcc-richbox h2 {
font-size: 1.2em;
}
#lcc-app .lcc-richbox h3 {
font-size: 1.16em;
}
#lcc-app .lcc-fmtbar {
display: flex;
gap: 0.15rem;
padding: 0.2rem 0.3rem;
border-top: 1px solid var(--lcc-line);
border-radius: 0 0 5px 5px;
background: color-mix(in srgb, var(--darkgray) 4%, var(--light));
}
#lcc-app button.lcc-fmtbtn {
display: inline-flex;
align-items: center;
justify-content: center;
width: 2rem;
height: 1.9rem;
min-width: 0;
min-height: 0;
margin: 0;
padding: 0;
border: 0;
border-radius: 4px;
background: transparent;
color: var(--darkgray);
font: inherit;
font-size: 1rem;
font-weight: 600;
line-height: 1;
cursor: pointer;
box-shadow: none;
}
#lcc-app button.lcc-fmtbtn svg {
display: block;
fill: currentColor;
}
#lcc-app button.lcc-fmtbtn:hover {
background: color-mix(in srgb, var(--darkgray) 11%, transparent);
}
#lcc-app button.lcc-fmtbtn[aria-pressed="true"] {
background: color-mix(in srgb, var(--secondary) 14%, transparent);
color: var(--secondary);
}
#lcc-app button.lcc-fmt-bold {
font-weight: 800;
}
#lcc-app button.lcc-fmt-italic {
font-family: Georgia, "Times New Roman", serif;
font-style: italic;
font-size: 1.1rem;
}
#lcc-app .lcc-qfacts {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 0.7rem 1rem;
margin-top: 0.6rem;
}
#lcc-app .lcc-stlist {
display: flex;
flex-direction: column;
gap: 0.45rem;
}
#lcc-app .lcc-stitem {
display: grid;
grid-template-columns: 1.6rem minmax(0, 1fr) 2.4rem;
gap: 0.4rem;
align-items: start;
}
#lcc-app .lcc-stnum {
font-weight: 700;
color: var(--lcc-muted);
text-align: right;
padding-top: 0.55rem;
font-variant-numeric: tabular-nums;
}
#lcc-app .lcc-stdel:hover {
color: var(--lcc-bad);
border-color: var(--lcc-bad);
}
#lcc-app .lcc-stadd {
margin-top: 0.55rem;
}
#lcc-app .lcc-npcs2 {
display: flex;
flex-direction: column;
gap: 0.7rem;
margin: 0.3rem 0 0.7rem 0;
}
#lcc-app .lcc-npcc {
border: 1px solid var(--lcc-line);
border-radius: 8px;
padding: 0.6rem 0.8rem 0.75rem 0.8rem;
background: var(--light);
}
#lcc-app .lcc-npcc .lcc-npcdel {
min-width: 0;
min-height: 2.2rem;
padding: 0.2rem 0.8rem;
}
#lcc-app .lcc-npcbody {
display: grid;
grid-template-columns: 7.5rem minmax(0, 1fr);
gap: 1.1rem;
align-items: start;
}
#lcc-app .lcc-npcfields .lcc-npcdesc {
grid-column: 1/-1;
}
#lcc-app .lcc-npcc .lcc-npcl {
display: block;
font-size: 0.78rem;
font-weight: 600;
color: var(--lcc-muted);
margin-bottom: 0.15rem;
}
#lcc-app .lcc-npcc .lcc-npcf {
display: block;
margin: 0;
}
#lcc-app .lcc-npcc input[type="text"] {
width: 100%;
margin: 0;
}
#lcc-app .lcc-npcpic {
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
gap: 0.15rem;
width: 7.5rem;
height: 9rem;
border: 1.5px dashed var(--lcc-line);
border-radius: 8px;
cursor: pointer;
color: var(--lcc-muted);
font-size: 0.85rem;
text-align: center;
margin: 0;
position: relative;
overflow: hidden;
}
#lcc-app .lcc-npcpic:hover {
border-color: var(--secondary);
color: var(--darkgray);
}
#lcc-app .lcc-npcpic input {
position: absolute;
opacity: 0;
width: 1px;
height: 1px;
}
#lcc-app .lcc-npcpic.has img {
width: 7.5rem;
height: 9rem;
object-fit: cover;
border-radius: 8px;
border: 1px solid var(--lcc-line);
}
#lcc-app #lcc-storywrap textarea,
#lcc-app #lcc-storywrap input[type="text"] {
font-weight: 400;
font-size: 0.95rem;
}
#lcc-app #lcc-storywrap textarea::placeholder,
#lcc-app #lcc-storywrap input::placeholder {
color: color-mix(in srgb, var(--lcc-muted) 70%, transparent);
font-style: italic;
}
#lcc-app #lcc-storywrap textarea[rows="2"] {
min-height: calc(2.9em + 1rem + 2px);
}
#lcc-app #lcc-storywrap textarea[rows="3"] {
min-height: calc(4.35em + 1rem + 2px);
}
#lcc-app #lcc-storywrap textarea[rows="10"] {
min-height: calc(14.5em + 1rem + 2px);
}
#lcc-app .lcc-stdel {
width: 2.4rem;
height: 2.4rem;
border: 1px solid var(--lcc-line);
background: transparent;
color: var(--lcc-muted);
font-size: 1.25rem;
line-height: 1;
cursor: pointer;
border-radius: 999px;
}
#lcc-app .lcc-npcpic:not(.has) {
border: 2px dashed var(--lcc-border);
color: var(--darkgray);
}
#lcc-app .lcc-npcrow1 {
grid-column: 1/-1;
display: flex;
align-items: flex-end;
gap: 0.6rem;
}
#lcc-app .lcc-npcrow1 > .lcc-npcf {
flex: 1 1 auto;
min-width: 0;
}
#lcc-app .lcc-npcrow1 > .lcc-npcdel {
flex: none;
min-height: 2.6rem;
}
#lcc-app .lcc-npcfields {
display: grid;
gap: 0.45rem 0.6rem;
grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
}
#lcc-app .lcc-picimg {
display: block;
cursor: pointer;
margin: 0;
position: relative;
}
/* The site gives every image a margin; here it would push the picture away from its frame and
from the remove button on its corner. */
#lcc-app .lcc-picimg img {
display: block;
margin: 0;
}
#lcc-app .lcc-picimg:hover img,
#lcc-app .lcc-picimg:focus-within img {
outline: 2px solid var(--secondary);
outline-offset: 1px;
}
#lcc-app .lcc-picimg input {
position: absolute;
opacity: 0;
width: 1px;
height: 1px;
}
#lcc-app button.lcc-picx:hover {
background: var(--light);
border-color: var(--darkgray);
}
#lcc-app .lcc-npcc.blank .lcc-npcdel {
visibility: hidden;
display: none;
}
#lcc-app .lcc-npcpic.has {
border: 0;
cursor: default;
gap: 0.25rem;
position: relative;
display: block;
width: 7.5rem;
height: 9rem;
padding: 0;
overflow: visible;
}
/* The remove button sits on the picture's corner, half outside it, so it is clearly a button
of its own and does not cover the face; the invisible ring makes it easy to tap. */
#lcc-app button.lcc-picx {
position: absolute;
top: -0.55rem;
right: -0.55rem;
width: 1.7rem;
height: 1.7rem;
min-width: 0;
min-height: 0;
padding: 0;
display: flex;
align-items: center;
justify-content: center;
border: 1px solid var(--lcc-border);
border-radius: 999px;
background: var(--light);
color: var(--darkgray);
font-size: 1.1rem;
line-height: 1;
cursor: pointer;
box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}
#lcc-app button.lcc-picx::after {
content: "";
position: absolute;
inset: -0.4rem;
}
#lcc-app button.lcc-stadd {
margin: 0;
display: flex;
align-items: center;
justify-content: center;
gap: 0.4rem;
width: fit-content;
min-width: 9.5rem;
min-height: 2.6rem;
padding: 0.4rem 1.1rem;
border: 1.5px dashed color-mix(in srgb, var(--darkgray) 28%, transparent);
border-radius: 8px;
background: transparent;
color: var(--darkgray);
font: inherit;
font-weight: 600;
font-size: 0.92rem;
text-align: left;
cursor: pointer;
}
/* Adding removes nothing, so the button darkens instead of turning red. */
#lcc-app button.lcc-stadd:hover,
#lcc-app button.lcc-stadd:focus-visible {
border-color: var(--dark);
color: var(--dark);
background: color-mix(in srgb, var(--darkgray) 6%, transparent);
}
#lcc-app .lcc-stlist > button.lcc-stadd {
margin-left: 2rem;
}
#lcc-app button.lcc-npcadd {
margin-top: 0.2rem;
}
#lcc-app .lcc-npcrow3 select {
width: 100%;
font-weight: normal;
}
#lcc-app .lcc-npcdel-bottom {
display: none;
}
#lcc-app .lcc-npcrow3 {
grid-column: 1/-1;
display: grid;
grid-template-columns: minmax(0, 1fr) minmax(0, 1fr) minmax(0, 1.3fr);
gap: 0.6rem;
align-items: stretch;
}
/* Labels may wrap to two lines ("Stance toward ..."); the fields still line up at the bottom. */
#lcc-app .lcc-npcrow3 > .lcc-npcf {
display: flex;
flex-direction: column;
justify-content: flex-end;
}
#lcc-app .lcc-npcnote {
display: none;
grid-column: 1/-1;
margin: -0.2rem 0 0;
}
#lcc-app .lcc-npcc.nostance .lcc-npcnote {
display: block;
}
/* Small screens and other media. */
@media (max-width: 600px) {
#lcc-app .lcc-npcl {
display: block;
font-size: 0.76rem;
font-weight: 600;
color: var(--lcc-muted);
margin-bottom: 0.1rem;
}
#lcc-app .lcc-qfacts {
grid-template-columns: 1fr;
}
#lcc-app button.lcc-fmtbtn {
width: 2.75rem;
height: 2.5rem;
}
#lcc-app button.lcc-picx::after {
inset: -0.55rem;
}
#lcc-app .lcc-npcpic,
#lcc-app .lcc-npcpic.has img {
width: 5.5rem;
height: 6.6rem;
}
#lcc-app .lcc-npcfields .lcc-npcdesc {
grid-column: 1/-1;
}
#lcc-app .lcc-stitem {
grid-template-columns: 1.2rem minmax(0, 1fr) 2.4rem;
}
#lcc-app .lcc-stlist > button.lcc-stadd {
margin-left: 1.6rem;
}
#lcc-app .lcc-npcpic {
width: 100%;
height: auto;
min-height: 3.4rem;
flex-direction: row;
gap: 0.5rem;
justify-content: flex-start;
padding: 0.5rem 0.7rem;
box-sizing: border-box;
}
#lcc-app .lcc-npcfields > .lcc-npcf:first-child {
grid-column: 1/-1;
}
#lcc-app #lcc-storywrap .lcc-npcdesc textarea[rows="3"] {
min-height: calc(2.9em + 1rem + 2px);
}
#lcc-app .lcc-npcpic.has {
flex-direction: row;
align-items: center;
gap: 0.8rem;
width: 5.5rem;
height: 6.6rem;
}
#lcc-app .lcc-npcpic.has img {
width: 5.5rem;
height: 6.6rem;
}
#lcc-app .lcc-npcpic:not(.has) {
width: 5.5rem;
height: 6.6rem;
min-height: 0;
flex-direction: column;
justify-content: center;
padding: 0;
text-align: center;
}
#lcc-app .lcc-npcpic:not(.has),
#lcc-app .lcc-npcpic.has,
#lcc-app .lcc-npcpic.has img {
width: 4.4rem;
height: 5.3rem;
}
#lcc-app .lcc-npcpic:not(.has) {
padding: 0.4rem;
box-sizing: border-box;
}
#lcc-app .lcc-npcpic:not(.has) span {
font-size: 0.78rem;
line-height: 1.15;
}
#lcc-app .lcc-npcfields {
grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
}
#lcc-app .lcc-npcrow1 input[type="text"] {
height: 2.75rem;
box-sizing: border-box;
}
#lcc-app .lcc-npcbody {
grid-template-columns: 4.4rem minmax(0, 1fr);
gap: 0.6rem;
display: block;
position: relative;
}
#lcc-app .lcc-npcbody > .lcc-npcpic {
position: absolute;
top: 0;
left: 0;
}
#lcc-app .lcc-npcrow1 {
padding-left: 5.1rem;
min-height: 5.3rem;
box-sizing: border-box;
}
#lcc-app .lcc-npcrow1 > .lcc-npcdel {
min-height: 0;
height: 2.75rem;
align-self: flex-end;
padding: 0.2rem 0.6rem;
font-size: 0.8rem;
min-width: 0;
}
#lcc-app .lcc-npcrow3 {
grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
}
#lcc-app .lcc-npcrow3 > .lcc-npcnote {
order: 1;
margin: -0.3rem 0 0;
}
#lcc-app .lcc-npcrow3 > .lcc-npcf:last-of-type {
order: 2;
grid-column: 1/-1;
}
#lcc-app .lcc-npcdel-top {
display: none;
}
#lcc-app .lcc-npcdel-bottom {
display: inline-flex;
align-items: center;
justify-content: center;
grid-column: 1/-1;
justify-self: end;
min-height: 2.75rem;
padding: 0.2rem 0.8rem;
font-size: 0.85rem;
}
#lcc-app .lcc-npcrow1 > .lcc-npcf {
flex: 1 1 auto;
}
}
/* Step 10: checks, cheat sheet and export. */
/* The same space above the button (after the checks) and below it (before the explanation). */
#lcc-app .lcc-export-btn {
margin: 0.25rem 0 0.9rem 0;
}
/* Optional backstory reminders inside the green "Ready" box: rows like the Still open list. */
#lcc-app .lcc-optional {
margin-top: 0.5rem;
font-size: 0.9rem;
}
#lcc-app .lcc-optional ul.lcc-todo {
margin-bottom: 0;
}
#lcc-app .lcc-optional ul.lcc-todo li {
border-top-color: color-mix(in srgb, var(--lcc-ok) 22%, transparent);
}
#lcc-app .lcc-optional .lcc-todorow {
min-height: 2.4rem;
padding: 0.35rem 0.1rem;
}
/* Warnings (heavy or untrained gear, too much weight, work-in-progress rules): allowed, so a box
of their own under the Still open list or the Ready box, in the warning colour. */
#lcc-app .lcc-warnlist {
background: color-mix(in srgb, var(--lcc-warn) 6%, var(--light));
border-color: color-mix(in srgb, var(--lcc-warn) 25%, transparent);
}
#lcc-app .lcc-warnlist > b {
color: var(--lcc-warn);
}
#lcc-app .lcc-warnlist ul.lcc-todo li {
border-top-color: color-mix(in srgb, var(--lcc-warn) 20%, transparent);
}
#lcc-app .lcc-cheat {
margin-top: 1.1rem;
padding: 0.75rem 0.9rem 0.9rem 0.9rem;
border: 1px solid var(--lcc-line);
border-radius: 10px;
background: var(--light);
}
#lcc-app .lcc-cheat h4 {
margin: 0 0 0.2rem 0;
font-size: 1.02rem;
}
/* "Talents" is one of the four parts and looks like the three tick rows around it; where they
have a tick box it has a triangle, because it opens the list of talents to tick. */
#lcc-app .lcc-cheatpick > summary {
cursor: pointer;
list-style: none;
}
#lcc-app .lcc-cheatcaret {
width: 1.1rem;
flex: none;
display: flex;
justify-content: center;
}
#lcc-app .lcc-cheatpick > .lcc-hint,
#lcc-app .lcc-cheatpick > .lcc-cheatlist {
margin-left: 1.6rem;
}
#lcc-app .lcc-cheatpick > .lcc-hint {
margin-top: 0;
}
#lcc-app .lcc-cheatpick[open] {
margin-bottom: 0.5rem;
}
#lcc-app .lcc-cheatlist {
display: grid;
grid-template-columns: repeat(2, minmax(0, 1fr));
gap: 0.15rem 1.2rem;
}
/* The parts of the booklet that are not talents (cover, rules sections): one row each, so the
note behind each name has room. */
#lcc-app .lcc-cheatlist.lcc-cheatparts {
grid-template-columns: 1fr;
margin: 0.2rem 0 0.1rem 0;
}
#lcc-app .lcc-cheatparts .lcc-muted {
font-size: 0.85rem;
margin-left: 0.25rem;
}
#lcc-app .lcc-cheatlist input {
width: 1.1rem;
height: 1.1rem;
margin: 0.15rem 0 0 0;
flex: none;
accent-color: var(--secondary);
}
#lcc-app .lcc-cheat-btn {
min-height: 2.75rem;
}
#lcc-app .lcc-cheatbtns {
display: flex;
flex-wrap: wrap;
gap: 0.5rem 0.6rem;
margin-top: 0.7rem;
}
#lcc-app p.lcc-cheatadvice {
margin: 0.55rem 0 0 0;
}
/* a line that stands where the list of talents would be */
#lcc-app p.lcc-cheatnote {
margin: 0.4rem 0 0.4rem 1.6rem;
}
#lcc-app .lcc-cheatpick > summary::-webkit-details-marker {
display: none;
}
#lcc-app .lcc-cheatcaret::before {
content: "";
display: block;
width: 0;
height: 0;
border-left: 6px solid currentColor;
border-top: 5px solid transparent;
border-bottom: 5px solid transparent;
transition: transform 0.15s;
}
#lcc-app .lcc-cheatpick[open] .lcc-cheatcaret::before {
transform: rotate(90deg);
}
#lcc-app .lcc-cheatlist label.lcc-cheatitem,
#lcc-app .lcc-cheatlist summary.lcc-cheatitem {
display: flex;
gap: 0.5rem;
min-height: 2.2rem;
padding: 0.2rem 0;
font-weight: 400;
cursor: pointer;
margin: 0;
font-size: 0.92rem;
align-items: center;
}
#lcc-app .lcc-todo-hint {
color: var(--lcc-warn);
}
#lcc-app ul.lcc-todo {
padding-left: 1.1rem;
list-style: none;
padding: 0;
margin: 0.4rem 0;
}
#lcc-app ul.lcc-todo li {
margin: 0;
border-top: 1px solid color-mix(in srgb, var(--lcc-todo) 22%, transparent);
}
#lcc-app .lcc-todorow {
display: flex;
align-items: center;
gap: 0.6rem;
width: 100%;
text-align: left;
border: 0;
background: transparent;
border-radius: 0;
padding: 0.55rem 0.1rem;
min-height: 2.75rem;
}
#lcc-app .lcc-todorow b {
flex: none;
font-size: 0.82rem;
color: #7a4f00;
/* as wide as the longest step name ("5 · Spells & Techniques"), so the texts line up */
min-width: 10.8rem;
}
#lcc-app .lcc-todorow span:not(.lcc-chev) {
flex: 1;
min-width: 0;
}
#lcc-app .lcc-todorow:hover:not(:disabled) {
color: var(--secondary);
border-color: transparent;
}
/* Small screens and other media. */
@media (max-width: 600px) {
#lcc-app .lcc-export-btn {
width: 100%;
}
#lcc-app .lcc-cheatlist {
grid-template-columns: 1fr;
}
#lcc-app .lcc-cheatlist label.lcc-cheatitem,
#lcc-app .lcc-cheatlist summary.lcc-cheatitem {
min-height: 2.75rem;
}
#lcc-app .lcc-cheat-btn {
width: 100%;
}
/* on a phone the file to read comes first: the button and its sentence */
#lcc-app .lcc-cheat-btn[data-mode="screen"],
#lcc-app .lcc-advscreen {
order: -1;
}
#lcc-app p.lcc-cheatadvice {
display: flex;
flex-direction: column;
gap: 0.3rem;
}
#lcc-app .lcc-todorow {
flex-wrap: wrap;
row-gap: 0.1rem;
}
#lcc-app .lcc-todorow b {
min-width: 0;
flex-basis: 100%;
}
#lcc-app .lcc-todorow span:not(.lcc-chev) {
flex: 1 1 0;
}
}
/* Toast messages. */
#lcc-app .lcc-toast.show {
opacity: 1;
visibility: visible;
pointer-events: auto;
transform: translate(-50%, 0);
transition:
opacity 0.2s,
transform 0.2s;
}
#lcc-app .lcc-toastmsg {
flex: 1 1 auto;
padding-top: 0.2rem;
min-width: 0;
}
#lcc-app .lcc-toastwarn {
display: inline;
}
#lcc-app .lcc-toast {
position: fixed;
left: 50%;
bottom: 1.2rem;
z-index: 1000;
transform: translate(-50%, 1.5rem);
opacity: 0;
visibility: hidden;
pointer-events: none;
display: flex;
align-items: flex-start;
gap: 0.6rem;
max-width: min(36rem, calc(100vw - 1.5rem));
width: max-content;
padding: 0.7rem 0.55rem 0.7rem 1rem;
border-radius: 10px;
font-size: 0.95rem;
line-height: 1.4;
transition:
opacity 0.2s,
transform 0.2s,
visibility 0s linear 0.2s;
background: var(--light);
color: var(--darkgray);
border: 1px solid var(--lcc-line);
border-left: 4px solid var(--secondary);
box-shadow:
0 10px 30px rgba(0, 0, 0, 0.2),
0 2px 6px rgba(0, 0, 0, 0.08);
}
/* what the rules check changed: one kind a line, a little apart */
#lcc-app .lcc-toast .lcc-fixline + .lcc-fixline,
#lcc-app .lcc-toastmsg > :not(.lcc-fixes) + .lcc-fixes,
#lcc-app .lcc-toastmsg > .lcc-fixes:not(:first-child) {
margin-top: 0.35rem;
}
/* a long message scrolls on a phone instead of covering most of the screen */
#lcc-app .lcc-toastmsg {
max-height: 40vh;
overflow-y: auto;
}
#lcc-app .lcc-toast .lcc-linkbtn {
font-weight: 700;
text-decoration: underline;
text-underline-offset: 2px;
margin-left: 0.2rem;
color: var(--secondary);
}
#lcc-app .lcc-toastmsg b {
color: var(--dark);
}
#lcc-app .lcc-toastx {
flex: none;
width: 2.2rem;
height: 2.2rem;
border: 0;
border-radius: 6px;
background: transparent;
font-size: 1.4rem;
line-height: 1;
cursor: pointer;
opacity: 0.85;
color: var(--darkgray);
}
#lcc-app .lcc-toastx:hover,
#lcc-app .lcc-toastx:focus-visible {
opacity: 1;
background: color-mix(in srgb, var(--darkgray) 12%, transparent);
}
/* Small screens and other media. */
@media (prefers-reduced-motion: reduce) {
#lcc-app .lcc-toast,
#lcc-app .lcc-toast.show {
transition: none;
}
}
@media (max-width: 600px) {
#lcc-app .lcc-toast {
bottom: 0.75rem;
width: calc(100vw - 1.5rem);
font-size: 0.9rem;
}
}
</style>

<script>
(function () {
"use strict";
/* Legends RPG character creator for Quartz 5.
Everything (talents, ancestries, skills, spells, items, rule numbers) is read at runtime from
Quartz's search index, static/contentIndex.json, so the form follows the published rules.
Authoring note: this script lives inside a Markdown note. Keep it free of double square
brackets, double percent signs and backticks, and keep the HTML above it on one line. */
var ROOT_ID = "lcc-app";
var STORE = "legends-character-creator-v1";
var OB = "\x5B\x5B",
CB = "\x5D\x5D";
/* Two colons (a Dataview inline field) and a code fence, for the same reason. */
var C2 = "\x3a\x3a",
BT3 = "\x60\x60\x60";
/* Shop categories. An item's category is the first tag it has, in this order. */
var CAT = {
SHIELDS: "Shields",
ARMOUR: "Armour",
WEAPONS: "Weapons",
PACKS: "Packs",
KITS: "Kits & Tools",
POTIONS: "Potions",
GEMS: "Gemstones",
ALCHEMY: "Alchemical Items",
GEAR: "Adventuring Gear"
};
/* Gemstones in the shop: every stone on the Gemstone page is sold as dust (karat 0) and in five
sizes. A stone's own page may give other weights and prices in its table. */
var GEM_SIZES = [
{ karat: 0, grams: 1, price: 1 },
{ karat: 1, grams: 2, price: 10 },
{ karat: 2, grams: 4, price: 25 },
{ karat: 3, grams: 6, price: 50 },
{ karat: 4, grams: 8, price: 100 },
{ karat: 5, grams: 10, price: 200 }
];
var ITEM_CATEGORIES = [
["shield", CAT.SHIELDS],
["armour", CAT.ARMOUR],
["weapon", CAT.WEAPONS],
["pack", CAT.PACKS],
["kit", CAT.KITS],
["potion", CAT.POTIONS],
["alchemical_item", CAT.ALCHEMY],
["poison", CAT.ALCHEMY]
];
/* Shown wherever the character has no name yet. */
var UNNAMED = "Unnamed Character";
var ATTRS = [
"Strength",
"Precision",
"Agility",
"Constitution",
"Awareness",
"Charisma",
"Intelligence",
"Sorcery"
];
var ABBR = {
Strength: "Str",
Precision: "Pre",
Agility: "Agi",
Constitution: "Con",
Awareness: "Awa",
Charisma: "Cha",
Intelligence: "Int",
Sorcery: "Sor"
};
var SIZES = ["Tiny", "Small", "Medium", "Large", "Huge"];
/* 2.3 Choose an Ancestry, size table (Agi, Str, Pre, Con). */
var SIZE_ADJ = {
Small: { Agility: 2, Strength: -2, Precision: 1, Constitution: -1 },
Medium: {},
Large: { Agility: -2, Strength: 2, Precision: -1, Constitution: 1 }
};
/* Fallbacks; the live rule pages override these where they can be read. */
var RULES = {
lp: 20,
ancestryLp: 5,
extraAncestryLp: 1,
untrainedAttack:
-5 /* Untrained Armour Penalty: to attack rolls in armour or a shield without its training */,
gold: 200,
pbBudget: 5,
pbMin: -2,
pbMax: 4,
lpPerLevel: 5,
maxLevel: 30,
pbCost: { "-2": -2, "-1": -1, 0: 0, 1: 1, 2: 2, 3: 4, 4: 6 },
arrays: {
Balanced: [3, 2, 2, 1, 0, -1, -1, -2],
Focused: [4, 2, 1, 0, 0, -1, -1, -2],
Generalist: [2, 1, 1, 1, 0, 0, 0, 0]
},
carry: { base: 30, per: 5, attr: "Strength" },
stackKg: 2.5,
saveRanks: 4,
skillRanks: 10,
skillCap: 4,
expRanks: 4,
expCap: 2,
baseHp: 12,
baseAc: 8,
baseEc: 10,
attrLimit: 5,
restHpDiv: 3,
accurate: 1 /* Accurate weapons: bonus to attack rolls */
};
/* Increased Health table: from this Constitution up, the hit points each copy of the talent gives
(0 or lower: 2, ..., 6 or higher: 8). The rules have no Hit Dice. Replaced by the table on the
Increased Health page when it can be read (readHealthTable). */
var HEALTH = [
{ minCon: -99, hp: 2 },
{ minCon: 1, hp: 3 },
{ minCon: 2, hp: 4 },
{ minCon: 3, hp: 5 },
{ minCon: 4, hp: 6 },
{ minCon: 5, hp: 7 },
{ minCon: 6, hp: 8 }
];
/* Pages the rules renamed: a saved character with the old name loads under the new one. Only
pages whose rules stayed the same; a page that became something else is dropped as before. The
old Servitude talents are not here: the owner wants talents the rules dropped to be removed
(2026-12-27), so they go with the "No longer in the rules" message. */
var RENAMED = [
["Greater Metamagic Options", "Greater Metamagic"],
["Runic Shield", "Shield Runes"],
["Runic Mantle", "Runeplate"],
["Rune of Health", "Rune of Healing"],
["Rune of Message", "Rune of Communication"],
["Rune of Warding against Death", "Rune of Life"]
];
var NUMW = {
one: 1,
two: 2,
three: 3,
four: 4,
five: 5,
six: 6,
seven: 7,
eight: 8,
nine: 9,
ten: 10,
eleven: 11,
twelve: 12,
a: 1,
an: 1
};
/* The kinds of thing a talent lets the player pick. tag: the rules tag such an item carries.
words: how a talent's text names the kind; they are tried in this order, so "ki technique" comes
before "technique" and "cantrip" before "spell". label, plural: what the form calls one of them
and a group of them. cantrip: for spells, whether the kind is only cantrips or only levelled spells. */
var PICK_KINDS = [
/* Metamagic options: a Greater one is one the Greater Metamagic Options page lists */
{
tag: "metamagic",
words: /greater metamagic/,
label: "Greater Metamagic Option",
plural: "Greater Metamagic Options",
within: "Greater Metamagic Options"
},
{
tag: "metamagic",
words: /metamagic/,
label: "Metamagic Option",
plural: "Metamagic Options",
notWithin: "Greater Metamagic Options"
},
{ tag: "spell", words: /cantrip/, label: "Cantrip", plural: "Cantrips", cantrip: true },
{ tag: "alchemical_formula", words: /formula/, label: "Alchemical Formula", plural: "Alchemical Formulas" },
{ tag: "rune", words: /rune/, label: "Rune", plural: "Runes" },
{ tag: "schema", words: /schema/, label: "Schema", plural: "Schemas" },
{ tag: "ki_technique", words: /ki technique/, label: "Ki Technique", plural: "Ki Techniques" },
{ tag: "martial_technique", words: /technique/, label: "Martial Technique", plural: "Martial Techniques" },
{ tag: "fighting_stance", words: /stance/, label: "Fighting Stance", plural: "Fighting Stances" },
{ tag: "spell", words: /spell/, label: "Spell", plural: "Spells", cantrip: false }
];
/* Each tag once: an entry with one of these tags is something a talent can hand out. */
var PICK_TAGS = [];
PICK_KINDS.forEach(function (kind) {
if (PICK_TAGS.indexOf(kind.tag) < 0) PICK_TAGS.push(kind.tag);
});
var MAX_SPELL_LEVEL = 9;
/* talent.maxCopies of a talent the rules let you take any number of times. */
var UNLIMITED_COPIES = 99;
/* Shown, on the page and in the note, for a weapon whose rules page gives no attack action. */
var NOT_STATED = "not stated";
/* A coin's weight when its rules page states none. */
var DEFAULT_COIN_KG = 0.03;
/* How long a notification stays (milliseconds); afterHover = once the pointer or focus has left it. */
var TOAST_MS = { short: 6000, normal: 10000, long: 20000, afterHover: 4000 };
/* How often an open page asks the site whether the rules or the creator changed (also each time
the player comes back to the tab, at most every UPDATE_MIN_GAP_MS) */
var UPDATE_EVERY_MS = 5 * 60 * 1000,
UPDATE_MIN_GAP_MS = 30 * 1000;
var CASTING_EXCLUDE = { Martial: 1, Alchemy: 1, Runecraft: 1, Artifice: 1 };
/* GM copy: every export is also POSTed to this endpoint (Apps Script web app) so a copy lands in the GM's
Drive. Empty string = off. */
var GM_UPLOAD_URL =
typeof window !== "undefined" && typeof window.LCC_GM_UPLOAD === "string"
? window.LCC_GM_UPLOAD
: "https://script.google.com/macros/s/AKfycbwDFN5UZQjX1zsIEhNFZ4EPl1CDtiux2X41dXvm8T68PD1uheeFVMhqjXIOaIk437m9iw/exec";
var GM_UPLOAD_TOKEN =
typeof window !== "undefined" && window.LCC_GM_TOKEN ? window.LCC_GM_TOKEN : "lgnds-7f3a9c2e";
/* ---------- small helpers ---------- */
function esc(s) {
return String(s == null ? "" : s)
.replace(/&/g, "&amp;")
.replace(/</g, "&lt;")
.replace(/>/g, "&gt;")
.replace(/"/g, "&quot;");
}
var decoder = null;
function decode(s) {
if (!s) return "";
if (s.indexOf("&") < 0) return s;
if (!decoder) decoder = document.createElement("textarea");
decoder.innerHTML = s;
return decoder.value;
}
function num(w) {
if (w == null) return NaN;
w = String(w).toLowerCase();
return NUMW[w] != null ? NUMW[w] : parseInt(w, 10);
}
function sgn(n) {
n = round2(n);
return (n >= 0 ? "+" : "−") + Math.abs(n);
}
function field(text, name) {
var re = new RegExp("(?:^|\\n)[ \\t]*" + name + C2 + "[ \\t]*([^\\n]*)", "i");
var m = re.exec(text);
return m ? m[1].trim() : null;
}
function plural(n, w) {
return n + " " + w + (n === 1 ? "" : "s");
}
function noteLink(t) {
return OB + t + CB;
}
function uniq(a) {
var s = {},
out = [];
a.forEach(function (x) {
if (!s[x]) {
s[x] = 1;
out.push(x);
}
});
return out;
}
function sum(a) {
return a.reduce(function (x, y) {
return x + y;
}, 0);
}
/* A spell's level from its tags ("1st" to "9th"); 0 for a cantrip or a spell without a level tag. */
function spellLevel(entry) {
for (var level = 1; level <= MAX_SPELL_LEVEL; level++) if (entry.has(ordinalTag(level))) return level;
return 0;
}
function ordinalTag(n) {
return n === 1 ? "1st" : n === 2 ? "2nd" : n === 3 ? "3rd" : n + "th";
}
function rootPath() {
var slug = document.body && document.body.getAttribute("data-slug");
if (!slug) return "/";
var depth = slug.split("/").length - 1;
var p = "./";
for (var i = 0; i < depth; i++) p += "../";
return p;
}
/* The rules index. The site lets browsers keep it for 10 minutes, so right after the rules are
published a plain fetch (or Quartz's own fetchData) can give the old rules: "no-cache" asks the site
each time, and an unchanged index costs only a short "not modified" answer. Quartz's copy is the
fallback when that request fails. */
/* What identifies a published version of a file: its ETag, else its date and size. INDEX_TAG is
that of the rules index last read (see app/20-updates.js, which checks it again later). */
var INDEX_TAG = "";
function responseTag(r) {
return (
r.headers.get("etag") || [r.headers.get("last-modified"), r.headers.get("content-length")].join("|")
);
}
function indexUrl() {
return rootPath() + "static/contentIndex.json";
}
function loadIndex() {
return fetch(indexUrl(), { cache: "no-cache" })
.then(function (r) {
if (!r.ok) throw new Error("The site index answered " + r.status + ".");
var tag = responseTag(r);
return r.json().then(function (idx) {
INDEX_TAG = tag;
return idx;
});
})
.catch(function (err) {
try {
if (typeof fetchData !== "undefined" && fetchData && fetchData.then) return fetchData;
} catch (e) {
/* not on Quartz */
}
throw err;
});
}
function escapeRegExp(s) {
return String(s).replace(/[.*+?^${}()|\\\x5B\x5D\/]/g, "\\$&");
}
/* Starts a browser download of a Blob. */
function downloadBlob(blob, fileName) {
var url = URL.createObjectURL(blob),
link = document.createElement("a");
link.href = url;
link.download = fileName;
link.style.display = "none";
/* The site's page router follows every click on a link to the same site, and a blob address
counts as one: the file then arrives under a random name. Both lines keep the router out. */
link.setAttribute("data-router-ignore", "");
link.addEventListener("click", function (event) {
event.stopPropagation();
});
document.body.appendChild(link);
link.click();
setTimeout(function () {
URL.revokeObjectURL(url);
link.remove();
}, 1000);
}
/* Shows a file in a new browser tab; when the browser blocks the tab, downloads it instead. The
address stays valid for ten minutes, long enough to load, print or save it. */
function openBlob(blob, fileName) {
var url = URL.createObjectURL(blob),
tab = window.open(url, "_blank");
if (!tab) {
URL.revokeObjectURL(url);
downloadBlob(blob, fileName);
return;
}
setTimeout(function () {
URL.revokeObjectURL(url);
}, 600000);
}
/* Money and weights are shown to two decimals. */
function round2(n) {
return Math.round(n * 100) / 100;
}
function optionHtml(value, label, selected, disabled) {
return (
'<option value="' +
esc(value) +
'"' +
(selected ? " selected" : "") +
(disabled ? " disabled" : "") +
">" +
esc(label) +
"</option>"
);
}
/* Pill colour for a budget: green when exactly spent, red when over, amber while some is left. */
function budgetPillClass(left) {
return left === 0 ? "lcc-ok" : left < 0 ? "lcc-bad" : "lcc-warn";
}
function cap1(x) {
return x.charAt(0).toUpperCase() + x.slice(1);
}
function dataUrlBytes(u) {
var m = /^data:[^;]+;base64,(.*)$/.exec(u || "");
if (!m) return null;
var bin = atob(m[1]),
out = new Uint8Array(bin.length);
for (var i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
return out;
}
function bytesDataUrl(b, type) {
var bin = "";
for (var i = 0; i < b.length; i += 8192) bin += String.fromCharCode.apply(null, b.subarray(i, i + 8192));
return "data:" + type + ";base64," + btoa(bin);
}
/* Sorts objects with a title A–Z. */
function compareTitles(p, q) {
return p.title.localeCompare(q.title);
}
/* ---------- rules data from the index ---------- */
function Entry(e) {
this.slug = e.slug;
this.title = decode(e.title || "") || e.slug.split("/").pop().replace(/-/g, " ");
this.tags = (e.tags || []).map(function (t) {
return String(t).toLowerCase();
});
this.links = e.links || [];
this._raw = e.content || "";
this._text = null;
}
Entry.prototype.text = function () {
if (this._text == null) this._text = stripQueries(decode(this._raw));
return this._text;
};
/* A Dataview query in a rules page ("TABLE WITHOUT ID ... FROM #talent ... SORT ...") is published
as its own text: it is not rules text, so it is left out. */
function stripQueries(s) {
return s.replace(
/(^|\n)(?:TABLE|LIST|TASK)\b[^\n]*(?:\n(?:FROM|WHERE|SORT|GROUP BY|FLATTEN|LIMIT)\b[^\n]*)+/g,
"$1"
);
}
Entry.prototype.has = function (t) {
return this.tags.indexOf(t) >= 0;
};
/* Each reader looks at one page and adds it to D if it is that kind of page. */
var SKILL_LIST_PAGE = /^(general skills?|expertises?|expert skills?)$/i;
var ENTRY_READERS = [
function talent(e, D) {
if (!e.has("talent")) return;
var t = parseTalent(e, D);
if (!t) return;
D.talents.push(t);
D.talentByTitle[t.title.toLowerCase()] = t;
},
function ancestry(e, D) {
if (e.has("talent") || !e.has("ancestry") || e.has("keyword") || !(e.has("common") || e.has("rare")))
return;
var a = parseAncestry(e);
D.ancestries.push(a);
D.ancByTitle[a.title.toLowerCase()] = a;
},
function generalSkill(e, D) {
if (!e.has("general_skill") || SKILL_LIST_PAGE.test(e.title) || /template/i.test(e.title)) return;
var modifier = field(e.text(), "Modifier") || "";
D.skills.push({
title: e.title,
attr:
ATTRS.filter(function (a) {
return modifier.indexOf(a) >= 0;
})[0] || null
});
},
function expertise(e, D) {
if (e.has("expert_skill") && !SKILL_LIST_PAGE.test(e.title) && !/template/i.test(e.title))
D.experts.push({ title: e.title });
},
function save(e, D) {
if (/ Saving Throw$/.test(e.title) && !/^Death /.test(e.title) && e.has("keyword"))
D.saves.push({ title: e.title, attr: e.title.split(" ")[0] });
},
function item(e, D) {
var it = parseItem(e);
if (!it) return;
D.items.push(it);
D.itemBySlug[it.slug] = it;
},
/* "Starting Stamina": "Your starting Stamina Maximum equals 3 + your Constitution, to a minimum
of 3" (earlier "equals your Constitution") holds for every character. Mana has its own rule
(Mana Maximum in app/10-step-stats.js). */
function startingResource(e, D) {
if (!/^Starting /.test(e.title)) return;
var r = parseResourceMax(e.text(), true);
if (r && !/^Mana/.test(r.name)) {
r.from = e.title;
D.startRes.push(r);
}
},
function formula(e, D) {
if (!/(Save DC|Attack Modifier)$/.test(e.title)) return;
var f = parseFormula(e);
if (f) D.formulas.push(f);
}
];
function buildData(index) {
var D = {
bySlug: {},
byTitle: {},
talents: [],
talentByTitle: {},
ancestries: [],
ancByTitle: {},
skills: [],
experts: [],
saves: [],
items: [],
itemBySlug: {},
formulas: [],
issues: [],
startRes: [] /* resource maximums every character has: { name, attr, from } */,
rankNames: {},
wip: {} /* slugs of pages that include the Work in Progress page */
};
Object.keys(index).forEach(function (k) {
var e = new Entry(index[k]);
if (!e.slug) e.slug = k;
D.bySlug[e.slug] = e;
if (/Transclude of work-in-progress/i.test(e._raw)) D.wip[e.slug] = 1;
var lt = e.title.toLowerCase();
/* Quartz's tag pages ("tags/defensive") list pages; they are never what a name links to */
if (/^tags\//.test(e.slug)) return;
if (!D.byTitle[lt] || e.slug.split("/").length < D.byTitle[lt].slug.split("/").length) D.byTitle[lt] = e;
});
var all = Object.keys(D.bySlug).map(function (k) {
return D.bySlug[k];
});
readRules(D);
all.forEach(function (e) {
if (/^\s*</.test(e.text()) || e.has("template")) return;
ENTRY_READERS.forEach(function (read) {
read(e, D);
});
});
D.talents.sort(compareTitles);
D.ancestries.sort(compareTitles);
D.skills.sort(compareTitles);
D.experts.sort(compareTitles);
D.saves.sort(function (p, q) {
return ATTRS.indexOf(p.attr) - ATTRS.indexOf(q.attr);
});
addGemstones(D);
addShieldClasses(D);
D.items.sort(compareTitles);
D.talents.forEach(function (t) {
t.ranks.forEach(function (gain) {
if (!isSkill(D, gain.name)) D.rankNames[gain.name] = 1;
});
});
var titles = [];
D.talents.forEach(function (t) {
titles.push({ name: t.title, type: "talent" });
});
D.ancestries.forEach(function (a) {
titles.push({ name: a.title, type: "ancestry" });
});
titles.push({ name: "Spellcasting", type: "anyCasting" });
titles.sort(function (a, b) {
return b.name.length - a.name.length;
});
D.reqNames = titles;
D.talents.forEach(function (t) {
t.req = parseReq(t.reqText, D);
if (t.req.bad) D.issues.push(t.title + ": requirement not recognised (“" + t.reqText + "”)");
});
/* Rules pages the parser could not read; shown in the browser console for the rules editor. */
if (D.issues.length && typeof console !== "undefined")
console.info("Character Creator, rules data notes:", D.issues);
return D;
}
function isSkill(D, name) {
var n = name.toLowerCase();
return (
D.skills.some(function (s) {
return s.title.toLowerCase() === n;
}) ||
D.experts.some(function (s) {
return s.title.toLowerCase() === n;
})
);
}
/* "Your [starting] Stamina Maximum equals [3 + ]your Constitution[, to a minimum of 3]":
{ name, attr, base, min } (base and min 0 when not given). */
function parseResourceMax(t, starting) {
var m = new RegExp(
"Your " +
(starting ? "starting " : "") +
"([A-Z][a-z]+(?: Point)?) Maximum equals (?:(\\d+) \\+ )?your ([A-Z][a-z]+)(?:,? to a minimum of ([+\u2212-]?\\d+))?",
"i"
).exec(t);
return m
? { name: m[1], attr: m[3], base: +(m[2] || 0), min: m[4] ? +m[4].replace("\u2212", "-") : 0 }
: null;
}
/* The Increased Health table, as the index runs its cells together: "ConstitutionHit Points-1 or
lower20314253647586 or higher9" (Constitution -1 or lower: 2, 0: 3, ..., 6 or higher: 9). The
Constitution values count up by one, so the hit points are what lies between them; the shortest
reading that fits is taken. Returns HEALTH's rows, or null when the text is not such a table. */
function readHealthTable(t) {
var m = /Constitution\s*Hit Points?\s*([+\u2212-]?\d+) or lower\s*([\s\S]*?) or higher\s*(\d+)/i.exec(
t || ""
);
if (!m) return null;
var low = +m[1].replace("\u2212", "-"),
body = m[2].replace(/\s+/g, ""),
last = +m[3];
/* body = hp(low) con hp(con) ... con(high); fit reads the hit points of con, whose
Constitution is already read, then the next Constitution */
function fit(at, con, high, rows) {
var next = String(con + 1);
for (var len = 1; len <= 3; len++) {
var hp = body.slice(at, at + len),
after = at + len + next.length;
if (!/^\d+$/.test(hp) || body.slice(at + len, after) !== next) continue;
var got = rows.concat([{ minCon: con === low ? -99 : con, hp: +hp }]);
if (con + 1 === high) {
if (after === body.length) return got;
} else if ((got = fit(after, con + 1, high, got))) return got;
}
return null;
}
for (var high = low + 1; high <= low + 15; high++) {
var rows = fit(0, low, high, []);
if (rows && rows.length) return rows.concat([{ minCon: high, hp: last }]);
}
return null;
}
function page(D, title) {
return D.byTitle[title.toLowerCase()] || null;
}
function parseCostTable(t) {
var out = {},
n = 0,
m,
re = /(?:^|\n)[ \t|]*([+\u2212\-]?\d+)[ \t|]+([+\u2212\-]?\d+)[ \t|]*(?=\n|$)/g;
while ((m = re.exec(t))) {
out[String(parseInt(m[1].replace("\u2212", "-"), 10))] = parseInt(m[2].replace("\u2212", "-"), 10);
n++;
}
return n >= 3 && out["0"] != null ? out : null;
}
/* The same table from the Point Buy page's HTML: each two-cell row becomes a "value | cost" line. */
function costTableFromHtml(html) {
var doc = new DOMParser().parseFromString(html, "text/html"),
lines = [];
doc.querySelectorAll("table tr").forEach(function (tr) {
var cells = tr.querySelectorAll("td");
if (cells.length < 2) return;
var value = parseInt(cells[0].textContent.replace("\u2212", "-"), 10),
cost = parseInt(cells[1].textContent.replace("\u2212", "-"), 10);
if (!isNaN(value) && !isNaN(cost)) lines.push(value + " | " + cost);
});
return parseCostTable(lines.join("\n"));
}
function setCostTable(tbl) {
var keys = Object.keys(tbl).map(Number);
RULES.pbCost = tbl;
RULES.pbMin = Math.min.apply(null, keys);
RULES.pbMax = Math.max.apply(null, keys);
}
/* Rule numbers read from the rules pages: [page title, pattern, apply(match)]. A rule keeps its
default in RULES (core/01-config.js) when its page or sentence is missing. */
var RULE_READERS = [
[
"2.5 Select Talents",
/starts with (\d+)/i,
function (m) {
RULES.lp = +m[1];
}
],
[
"2.5 Select Talents",
/spend (\d+) of them on Ancestry/i,
function (m) {
RULES.ancestryLp = +m[1];
}
],
[
"Level Up",
/level up grants you (\d+)/i,
function (m) {
RULES.lpPerLevel = +m[1];
}
],
[
"2.3 Choose an Ancestry",
/For (\d+) LP, you may select an additional/i,
function (m) {
RULES.extraAncestryLp = +m[1];
}
],
[
"Accurate",
/\+(\d+) bonus to Attack Rolls you make with this Weapon/i,
function (m) {
RULES.accurate = +m[1];
}
],
[
"Untrained Armour Penalty",
/take a [−-](\d+) penalty to Attack Rolls/i,
function (m) {
RULES.untrainedAttack = -m[1];
}
],
[
"2.6 Buy Starting Equipment",
/starting fund of (\d+)/i,
function (m) {
RULES.gold = +m[1];
}
],
[
"2.4 Build a Background",
/Distribute (\d+) Ranks? among your Saving Throws/i,
function (m) {
RULES.saveRanks = +m[1];
}
],
[
"2.4 Build a Background",
/Distribute (\d+) Ranks? among your General Skills[\s\S]*?cannot exceed Rank (\d+)/i,
function (m) {
RULES.skillRanks = +m[1];
RULES.skillCap = +m[2];
}
],
[
"2.4 Build a Background",
/Distribute (\d+) Ranks? among your Expertis[\s\S]*?cannot exceed Rank (\d+)/i,
function (m) {
RULES.expRanks = +m[1];
RULES.expCap = +m[2];
}
],
[
"Carrying Capacity",
new RegExp(
"Carrying Capacity\\s*=\\s*(\\d+(?:\\.\\d+)?)\\s*\\+\\s*(\\d+(?:\\.\\d+)?)\\s*[×x*]\\s*(" +
ATTRS.join("|") +
")\\s*(kg)?",
"i"
),
function (m) {
RULES.carry = {
base: +m[1],
per: +m[2],
attr: m[3].charAt(0).toUpperCase() + m[3].slice(1).toLowerCase()
};
}
],
[
"Long Rest",
/Hit Points? equal to (?:your )?(?:Hit Point Maximum|MAX HP)\s*\/\s*(\d+)\s*\+\s*Constitution/i,
function (m) {
RULES.restHpDiv = +m[1];
}
],
[
"Point Buy",
/You have (\d+) points/i,
function (m) {
RULES.pbBudget = +m[1];
}
],
[
"Point Buy",
/highest .*? start with is \+?(\d+)/i,
function (m) {
RULES.pbMax = +m[1];
}
],
[
"Point Buy",
/reduced below [−\-](\d+)/i,
function (m) {
RULES.pbMin = -m[1];
}
],
[
"Starting Hit Points",
/equals? (\d+) \+ Constitution/i,
function (m) {
RULES.baseHp = +m[1];
}
],
[
"Armour Class",
/Armour Class is (\d+)/i,
function (m) {
RULES.baseAc = +m[1];
}
],
[
"Evasion Class",
/= (\d+) \+ Agility/i,
function (m) {
RULES.baseEc = +m[1];
}
],
[
"Attribute Limit",
/base Attribute Limit of \+?(\d+)/i,
function (m) {
RULES.attrLimit = +m[1];
}
]
];
function readRules(D) {
RULE_READERS.forEach(function (r) {
var p = page(D, r[0]),
m = p && r[1].exec(p.text());
if (m) r[2](m);
});
var p = page(D, "Point Buy");
if (p) {
var t = p.text(),
table = parseCostTable(t.slice(Math.max(0, t.search(/Cost/))));
if (table) setCostTable(table);
}
if ((p = page(D, "Standard Array"))) {
var arrays = {},
m,
re = /([A-Z][a-z]+)\.\s*((?:[+−\-]?\d\s*,\s*){7}[+−\-]?\d)/g;
while ((m = re.exec(p.text())))
arrays[m[1] ] = m[2].split(",").map(function (x) {
return parseInt(x.replace("−", "-").trim(), 10);
});
if (Object.keys(arrays).length) RULES.arrays = arrays;
}
}
function parseAncestry(e) {
var t = e.text();
var size = (field(t, "Size") || "").replace(/[^A-Za-z]/g, "") || null;
var speed = parseInt(field(t, "Speed") || "", 10);
var a = {
slug: e.slug,
title: e.title,
primary: e.has("common"),
size: size,
speed: isNaN(speed) ? null : speed,
lifespan: field(t, "Lifespan"),
/* its "Additional" field ("1 LP"): what taking it as the additional ancestry costs; null uses the
Choose an Ancestry rule (RULES.extraAncestryLp). extraLpLarge is the price when it makes the
character Large ("1 LP normally, 4 LP only if you become Large"), null when the field has none */
extraLp: (function (m) {
return m ? +m[1] : null;
})(/Additional:{2}\s*(\d+)\s*LP/i.exec(t)),
extraLpLarge: (function (m) {
return m ? +m[1] : null;
})(/Additional:{2}[^\n]*?(\d+)\s*LP(?: only)? if you become Large/i.exec(t)),
sizeStep: 0,
speedBonus: 0,
penalty: null /* Giant Ancestry's Clumsy: { name, amount, skills } */
};
var clumsy =
/([A-Z][A-Za-z ]*)\. You take a [−-](\d+) penalty to Attack Rolls(?: and ([^.\n]+?) Checks)?/.exec(t);
if (clumsy)
a.penalty = {
name: clumsy[1],
amount: +clumsy[2],
skills: (clumsy[3] || "").split(/\s*,\s*|\s+and\s+/).filter(Boolean)
};
if (/Creature Size increases by one category/i.test(t)) a.sizeStep = 1;
var m = /Walking Speed increases by (\d+) metre/i.exec(t);
if (m) a.speedBonus = +m[1];
return a;
}
function resName(n, D) {
n = String(n).trim();
if (/ Points$/.test(n)) return n.slice(0, -1);
if (/ Dice$/.test(n) && !(D && D.byTitle[n.toLowerCase()])) return n.replace(/ Dice$/, " Die");
return n;
}
function resPlural(n) {
return / Point$/.test(n) ? n + "s" : / Die$/.test(n) ? n.replace(/ Die$/, " Dice") : n;
}
/* A talent page as the fields the form needs; null when the page has no LP cost. Each parse… step
below reads one kind of rule sentence from the text. */
function parseTalent(e, D) {
var t = e.text(),
costMatch = /(\d+)\s*LP/i.exec(field(t, "Cost") || "");
if (!costMatch) {
D.issues.push(e.title + ": no LP cost found");
return null;
}
var talent = {
slug: e.slug,
title: e.title,
entry: e,
cost: +costMatch[1],
reqText: field(t, "Requirements") || field(t, "Requirement") || "",
tree: decode(field(t, "Tree") || ""),
group: decode(field(t, "Group") || ""),
ranks: [],
ec: 0,
speed: 0,
ac: 0,
baseAc: 0,
trains: [],
resources: [],
resMax: [],
resInc: [],
health: false,
mana: false,
attrChoice: 0,
attrGain: {},
carry: 0,
protective: null,
perTake: null,
creature: null,
companionHp: null,
skillPractice: null,
options: [],
picks: [],
prepared: null,
memory: null,
addsLists: [],
maxCopies: 1,
exclusivePact: /can['’]t form a pact with any other entity/i.test(t)
};
talent.isAncestry = /Ancestry Talent/i.test(talent.group) || e.has("ancestry");
if (!talent.group) talent.group = talent.isAncestry ? "Ancestry Talent" : "Other";
parseCopyLimit(talent, t);
parseFlatBonuses(talent, t);
parseResources(talent, t, D);
parseChoices(talent, t);
parseSpellRules(talent, t, e, D);
return talent;
}
/* How often the talent can be taken: once (default), a fixed number, per level, or without limit. */
function parseCopyLimit(talent, t) {
var m = /can be taken (once|twice|thrice|(\d+|[a-z]+) times)/i.exec(t);
if (m) {
talent.maxCopies = m[1] === "once" ? 1 : m[1] === "twice" ? 2 : m[1] === "thrice" ? 3 : num(m[2]) || 1;
return;
}
m =
/(?:can take|may take|can be taken)[^.]*?a number of times equal to (?:(twice|two times|three times|thrice|half of|half) )?your Level/i.exec(
t
);
if (m) {
/* "half of your Level" (the Practice talents): rounded down, as the core rules round everything */
talent.perLevel = !m[1] ? 1 : /half/i.test(m[1]) ? 0.5 : /three|thrice/i.test(m[1]) ? 3 : 2;
talent.maxCopies = UNLIMITED_COPIES;
/* "..., up to 7 times": the per-level count stops there (Martial and the other Practice talents) */
var cap = /your Level,? up to (\d+|[a-z]+) times/i.exec(t);
if (cap) talent.perLevelCap = num(cap[1]) || undefined;
return;
}
/* "... equal to half of your Runecraft Rank" (Runic Capacity), "... your Invocation Rank, up to 6 times" */
m =
/(?:can take|may take|can be taken)[^.]*?a number of times equal to (half of )?your ([A-Z][a-z]+) Rank(?:,? up to (\d+|[a-z]+) times)?/.exec(
t
);
if (m) {
talent.perRank = { name: m[2], half: !!m[1], cap: m[3] ? num(m[3]) : 0 };
talent.maxCopies = UNLIMITED_COPIES;
return;
}
if (
/can be taken (?:any number of times|multiple times|more than once|several times|repeatedly)|(?:you can|you may) take this \S*\s?talent (?:again|more than once|multiple times)|each time you take this talent/i.test(
t
)
)
talent.maxCopies = UNLIMITED_COPIES;
}
/* Ranks, Evasion Class, Walking Speed and Armour Class bonuses, and health/mana increases. */
function parseFlatBonuses(talent, t) {
var m,
re = /Increase (?:your )?([A-Z][A-Za-z]+) Rank by (\d+)/g;
while ((m = re.exec(t))) talent.ranks.push({ name: m[1], amount: +m[2] });
if ((m = /Increase your Evasion Class by (\d+)/i.exec(t))) talent.ec = +m[1];
if ((m = /Increase your Walking Speed by (\d+) met(?:re|er)/i.exec(t))) talent.speed = +m[1];
else if ((m = /your Walking Speed increases by (\d+) met(?:re|er)/i.exec(t)) && unconditional(t, m.index))
talent.speed = +m[1];
/* a fixed attribute gain: "You gain +1 Strength" (Elevated Strength), "Increase your Strength by 1" */
var attrs = ATTRS.join("|"),
re2 = new RegExp(
"(?:\\bgain \\+(\\d+) (" + attrs + ")|Increase your (" + attrs + ") by (\\d+))\\b",
"gi"
);
while ((m = re2.exec(t))) {
if (!unconditional(t, m.index)) continue;
var attr = properAttr(m[2] || m[3]);
if (attr) talent.attrGain[attr] = (talent.attrGain[attr] || 0) + +(m[1] || m[4]);
}
if ((m = /Your Carrying Capacity increases by ([\d.]+) kg/i.exec(t))) talent.carry = +m[1];
/* Heavy Armour Master: "While wearing Heavy Armour, the armour's Protective value is increased by 1" */
if (
(m =
/While wearing (Light|Medium|Heavy) Armour, the armour\S* Protective value is increased by (\d+)/i.exec(
t
))
)
talent.protective = { armourType: m[1][0].toUpperCase() + m[1].slice(1).toLowerCase(), amount: +m[2] };
/* Light Armour Master: "While wearing Light Armour, you ignore the armour's Restricting property";
Medium Armour Master: "... the armour's Restricting value is decreased by 1" (also spelt
"degreased" in the rules) */
if (
(m = /While wearing (Light|Medium|Heavy) Armour, you ignore the armour\S* Restricting property/i.exec(t))
)
talent.restricting = {
armourType: m[1][0].toUpperCase() + m[1].slice(1).toLowerCase(),
ignore: true,
amount: 0
};
else if (
(m =
/While wearing (Light|Medium|Heavy) Armour, the armour\S* Restricting value is (?:decreased|degreased|reduced|lowered) by (\d+)/i.exec(
t
))
)
talent.restricting = {
armourType: m[1][0].toUpperCase() + m[1].slice(1).toLowerCase(),
ignore: false,
amount: +m[2]
};
/* Relentless Endurance: "Each time you take the Increased Stamina talent, gain 1 additional Stamina Point" */
if (
(m =
/Each time you take the ([A-Z][A-Za-z' ]+?) talent, gain (\d+|[a-z]+) additional ([A-Z][a-z]+) Points?/i.exec(
t
))
)
talent.perTake = { talent: m[1], amount: num(m[2]) || 1, name: m[3] };
if (
(m = /\+(\d+) bonus to (?:your )?Armour Class/i.exec(t) || /Increase your Armour Class by (\d+)/i.exec(t))
)
talent.ac = +m[1];
/* Granite Skin: "Your base Armour Class is 13" (used when better than the worn armour) */
if ((m = /Your base Armour Class is (\d+)/i.exec(t))) talent.baseAc = +m[1];
talent.trains = trainedClasses(t);
/* Increased Health: "Increase your Hit Point Maximum and current Hit Points by 3 + your
Constitution, minimum 2" (healthInc, worked out like a resource increase); before 1.24 "by the
amount shown in the table below" (the table is HEALTH) */
var hm =
/Increase your Hit Point Maximum and current Hit Points by (?:your )?(?:(\d+) \+ )?(\u00bd |half (?:of )?)?(?:your )?([A-Z][a-z]+)(?: \(minimum (?:increase of )?(\d+)\)|,? (?:to a |with a )?minimum(?: of)? (\d+))?/.exec(
t
);
if (hm && properAttr(hm[3]))
talent.healthInc = {
attr: properAttr(hm[3]),
base: +(hm[1] || 0),
half: !!hm[2],
min: +(hm[4] || hm[5] || 0)
};
talent.health =
!!talent.healthInc ||
/Increase your Hit Point Maximum and current Hit Points by the amount shown/i.test(t);
if (talent.health && !talent.healthInc) HEALTH = readHealthTable(t) || HEALTH;
talent.mana = /Increase your Mana Maximum by your Sorcery/i.test(t);
}
/* Whether the words at index are always in effect: not in a sentence that starts "While", "When",
"If" or "During" (Symbiotic Physique: "While your Living Armour is active, your Walking Speed
increases by 2 metres"), and not a table cell, where one option's text runs straight on from the
option's name (Totem of Body: "Hare's SwiftnessYour Walking Speed increases by 2 metres"). */
function unconditional(t, index) {
var before = t.slice(0, index),
start = Math.max(before.lastIndexOf("."), before.lastIndexOf("\n")),
sentence = before.slice(start + 1).trim();
if (/^(?:While|When|If|During)\b/i.test(sentence)) return false;
return !(sentence && /^[A-Z]/.test(t.charAt(index)) && !/[,;:]$/.test(sentence));
}
/* An attribute name as ATTRS spells it ("strength" -> "Strength"), or "" when it is none. */
function properAttr(name) {
return (
ATTRS.filter(function (a) {
return a.toLowerCase() === String(name).toLowerCase();
})[0] || ""
);
}
/* The armour or shield classes a training talent covers: "Using Light or Medium Shield will not
impose Untrained Armour Penalty" gives ["Light Shield", "Medium Shield"]. */
function trainedClasses(t) {
var m = /(?:Using|Wearing)\s+(.+?)\s+will not impose Untrained Armour Penalty/i.exec(t);
if (!m) return [];
var parts = m[1].split(/\s*(?:,|\bor\b|\band\b)\s*/).filter(Boolean),
kind = /\b(Armour|Shield)s?$/.exec(parts[parts.length - 1]);
return parts.map(function (part) {
part = part.replace(/^(?:an?|the)\s+/i, "").replace(/Shields$/, "Shield");
return /\b(Armour|Shield)$/.test(part) || !kind ? part : part + " " + kind[1];
});
}
/* A shield's class (Light, Medium, Heavy): its page's first line ("Light Shield"), or the class
page that lists it ("Heavy Shield" lists Tower Shield). */
function addShieldClasses(D) {
["Light", "Medium", "Heavy"].forEach(function (cls) {
var page = D.byTitle[cls.toLowerCase() + " shield"];
if (!page) return;
page.links.forEach(function (slug) {
var it = D.itemBySlug[slug];
if (it && !it.shieldClass) it.shieldClass = cls;
});
});
}
/* Resource pools: fixed amounts (Ki Points, Rage Dice...), maximums equal to an attribute, and
increases of a maximum by an attribute. */
function parseResources(talent, t, D) {
var m,
re =
/You (?:have|gain) (\d+|[a-z]+)(?: additional)? ([A-Z][A-Za-z]*(?: [A-Z][A-Za-z]*)* (?:Points?|Dice|Die))\b/g;
while ((m = re.exec(t))) {
var amount = num(m[1]);
if (amount > 0) talent.resources.push({ name: resName(m[2], D), amount: amount });
}
/* Metamagic: "Your Metamagic Point Maximum is 2"; Increased Metamagic: "Increase your Metamagic
Point Maximum by 1" */
re =
/(?:Your ([A-Z][A-Za-z]*(?: [A-Z][A-Za-z]*)* Point) Maximum is|Increase your ([A-Z][A-Za-z]*(?: [A-Z][A-Za-z]*)* Point) Maximum by) (\d+)\b/g;
while ((m = re.exec(t)))
talent.resources.push({ name: resName(m[1] || m[2], D), amount: +m[3], max: true });
var max = parseResourceMax(t, false);
if (max) talent.resMax.push(max);
/* "Increase your Stamina Maximum by your Constitution (minimum 1)", and since 2026-12-21 "by your
2 + ½ Constitution, minimum of 1" (half the attribute, rounded down): { name, attr, base,
half, min } */
re =
/Increase your (?!Mana )([A-Z][a-z]+(?: Point)?) Maximum by (?:your )?(?:(\d+) \+ )?(\u00bd |half (?:of )?)?(?:your )?([A-Z][a-z]+)(?: \(minimum (?:increase of )?(\d+)\)|,? (?:to a |with a )?minimum(?: of)? (\d+))/g;
while ((m = re.exec(t)))
talent.resInc.push({ name: m[1], attr: m[4], base: +(m[2] || 0), half: !!m[3], min: +(m[5] || m[6]) });
}
/* Choices made when taking the talent: an attribute, Skill Practice skills, one lettered option, or
a creature (Animal Companion). */
function parseChoices(talent, t) {
var m;
/* Animal Companion: "taking the form and statistics of a Natural Beast with Threat Level 2 or
lower. Its creature type is Fey Spirit, and its Intelligence is -1." */
if (
(m =
/form and statistics of an? (Natural|Magical) Beast with Threat Level (?:of )?(\d+)( or lower)?/i.exec(
t
))
) {
var type = /Its creature type is ([A-Z][A-Za-z ]*?)[,.]/.exec(t),
int = /its Intelligence is ([+\u2212-]?\d+)/i.exec(t);
talent.creature = {
kind: m[1][0].toUpperCase() + m[1].slice(1).toLowerCase(),
maxThreat: +m[2],
orLower: !!m[3],
type: type ? type[1] : "",
intelligence: int ? int[1].replace("\u2212", "-") : ""
};
}
/* Beast Bond: "Your animal companion's Hit Point Maximum gains bonus of 5 × your Spirituality Rank" */
if (
(m = /companion\S* Hit Point Maximum gains (?:a )?bonus of (\d+) \u00d7 your ([A-Z][a-z]+) Rank/i.exec(t))
)
talent.companionHp = { per: +m[1], rank: m[2] };
if ((m = /Increase one of your Attributes by (\d+)/i.exec(t))) talent.attrChoice = +m[1];
/* Increased Resilience: one more rank to put in a saving throw */
if ((m = /Increase one of your Saving Throw Ranks by (\d+)/i.exec(t))) talent.saveRanks = +m[1];
var one = /Increase the Rank of one of your General Skills or Expertises by (\d+)/i.exec(t);
if (one) {
var many = /Increase the Rank of (\w+) different General Skills or Expertises by (\d+)/i.exec(t);
talent.skillPractice = { one: +one[1], many: many ? num(many[1]) : 3, manyBy: many ? +many[2] : 1 };
return;
}
if (/(?:Select|Choose) one of the following/i.test(t)) {
var options = [],
re = /(?:^|\n)\s*\(?([a-z])\)\s*([^\n]+)/g;
while ((m = re.exec(t))) options.push(m[1] + ") " + m[2].trim());
if (options.length > 1) talent.options = options;
}
}
/* Spells and techniques: lists the talent adds to, unlocks, picks, prepared spells and extra
prepared slots (Spell Memory), and which linked pages can be picked. */
function parseSpellRules(talent, t, e, D) {
var m,
re = /(?:These|The following) [^.\n]*? (?:are|is) added to your ([A-Z][A-Za-z ]*? List)/g;
while ((m = re.exec(t))) talent.addsLists.push(m[1]);
talent.unlocks = /are unlocked|\bYou unlock the\b/i.test(t);
talent.picks = parsePicks(t, D);
var prep =
/choose a number of spells from your ([A-Z][A-Za-z ]*?) equal to (\d+) \+ ([A-Z][a-z]+) \+ ([A-Z][a-z]+) Rank and add them to your ([A-Z][A-Za-z ]*?)(?: list)?\./i.exec(
t
);
if (prep)
talent.prepared = {
from: prep[1],
base: +prep[2],
attr: prep[3],
rank: prep[4],
dest: prep[5],
cantripHalf: /prepare two Cantrips? in place of one/i.test(t)
};
if ((m = /You can prepare (\w+) additional (Prepared [A-Za-z ]+? Spells)/i.exec(t))) {
var dest = m[2],
memory = /^(\w+) Spell Memory$/.exec(e.title);
if (memory) dest = "Prepared " + memory[1] + " Spells";
talent.memory = { n: num(m[1]), dest: dest };
}
/* "The following 1st Level Martial techniques are unlocked": a linked item of another level (a
stray link below the table, such as Blinding Strike on Martial Techniques I) is not offered */
var unlockLevel = /The following (\d)(?:st|nd|rd|th) Level [^.\n]*? (?:are|is) unlocked/i.exec(t);
talent.pickLinks = e.links.filter(function (s) {
var x = D.bySlug[s];
return (
x &&
PICK_TAGS.some(function (tag) {
return x.has(tag);
}) &&
!(unlockLevel && spellLevel(x) && spellLevel(x) !== +unlockLevel[1])
);
});
}
/* What a talent's wording asks the player to pick ("two 1st Level Spells", "a Rune"):
{ tag, label, level (a spell level or null), cantrip (spells only) }, or null when the words name
none of PICK_KINDS. */
function nounKind(noun) {
var words = (noun || "").toLowerCase(),
level = /(\d)(?:st|nd|rd|th) level/.exec(words),
kind = PICK_KINDS.filter(function (k) {
return k.words.test(words);
})[0];
if (!kind) return null;
var asked = { tag: kind.tag, label: kind.label, level: level ? +level[1] : null };
if (kind.cantrip != null) asked.cantrip = kind.cantrip;
if (kind.within) asked.within = kind.within;
if (kind.notWithin) asked.notWithin = kind.notWithin;
if (asked.level) asked.label = ordinalTag(asked.level) + " Level " + asked.label;
return asked;
}
function parsePart(s, fallbackNoun) {
s = s.replace(/^(?:either|unlocked)\s+/i, "").trim();
var m = /^(one|two|three|four|five|six|seven|eight|a|an|\d+)\b\s*(?:unlocked\s+)?(.*)$/i.exec(s);
if (!m) return null;
var k = nounKind(m[2] || fallbackNoun) || nounKind(fallbackNoun);
if (!k) return null;
return { n: num(m[1]), kind: k };
}
/* The picks a talent asks for, read from sentences such as "Choose two Cantrips from the Arcane
Spell List and add them to your Spellbook." Each pick is { alts, pool, dest, text }:
alts  the alternatives ("two cantrips, or one cantrip and one spell"), each a list of parts
{ n, kind }
pool  where the items come from: { type: "own" } (the talent's own list),
{ type: "list", list } (a named list) or { type: "unlocked" } (items already unlocked)
dest  the list on the character sheet the items are added to
text  the rules sentence, shown above the choices */
function parsePicks(t, D) {
var picks = [];
/* Lines, and the sentences within a line (each full stop stays with its sentence). */
var sentences = t.replace(/\.\s+/g, ".\n").split("\n");
sentences.forEach(function (sentence, i) {
sentence = sentence.trim();
var pick =
parsePickSentence(sentence, D) || parseUnlockAndLearn(sentence, (sentences[i + 1] || "").trim(), D);
if (pick) picks.push(pick);
});
return picks;
}
/* Greater Metamagic Options: "You unlock the Greater Metamagic options below and learn one of them."
with the next sentence "Add it to your Learned Metamagic Options." read as one pick from the
talent's own list. */
function parseUnlockAndLearn(s, next, D) {
var m =
/\bunlock the (.+?) (?:below|listed below) and (?:learn|choose|select) (one|two|three|four|a|an|\d+) of them\.?$/i.exec(
s
),
add = m && /^Add (?:it|them) to your ([A-Z][A-Za-z ]*?)(?: list)?\.?$/.exec(next);
if (!add) return null;
var pick = parsePickSentence(
"Choose " + m[2] + " " + m[1] + " from the list below and add them to your " + add[1] + ".",
D
);
if (pick) pick.text = s + " " + next;
return pick;
}
function parsePickSentence(s, D) {
if (
!/\b(?:choose|select|learn)\b/i.test(s) ||
/a number of/i.test(s) ||
/:\s*$/.test(s) ||
s.indexOf(C2) >= 0
)
return null;
var verb = /\b(?:Choose|Select|Learn)\s+(.*)$/i.exec(s),
source = verb && pickSource(verb[1]);
if (!source) return null;
var named = /add (?:them|it) to your ([A-Z][A-Za-z ]*?)(?: list)?\.?$/i.exec(verb[1]),
namedDest = named ? named[1].trim() : "",
alts = source.quantity
.split(/\s+or\s+/i)
.map(function (alt) {
/* "two Metamagic options, or one Greater Metamagic option," leaves an empty part */
return alt
.split(/\s+and\s+|,\s*/i)
.filter(function (part) {
return part.trim();
})
.map(function (part) {
return parsePart(part, namedDest);
});
})
.filter(function (parts) {
return parts.length && parts.every(Boolean);
});
if (!alts.length) return null;
return { alts: alts, pool: source.pool, dest: pickDestination(namedDest, source, D), text: s };
}
/* Splits what follows "Choose" into the quantity text ("two Cantrips") and the pool the items come
from; null when the sentence names neither a list nor a destination. */
function pickSource(rest) {
var quantity,
pool,
from =
/^(.*?)\s+from (?:your |the )?(this list|the following list|following list|the list below|list below|[A-Z][A-Za-z ]*? List)\b/i.exec(
rest
);
if (from) {
quantity = from[1];
pool = /this list|following|below/.test(from[2].toLowerCase())
? { type: "own" }
: { type: "list", list: from[2] };
} else {
var added = /^(.*?)\s+and add (?:them|it) to/i.exec(rest);
if (!added) return null;
quantity = added[1];
pool = { type: "own" };
}
if (!quantity) return null;
if (/unlocked/i.test(quantity) && pool.type === "own") pool = { type: "unlocked" };
return { quantity: quantity, pool: pool };
}
/* The sheet list a pick fills: the one its sentence names, otherwise "Learned <kind>s" when the
rules have that page ("Learned Metamagic Options"), else "Known <kind>s". Spells learned from a
tradition's spell list go to that tradition's Learned list. */
function pickDestination(namedDest, source, D) {
var dest = namedDest;
if (!dest) {
var kind = nounKind(source.quantity),
kinds = kind ? kind.label.replace(/^\d\w\w Level /, "") + "s" : "";
dest = !kind
? "Choices"
: D && D.byTitle["learned " + kinds.toLowerCase()]
? "Learned " + kinds
: "Known " + kinds;
}
if (/^Learned Spells?(?: List)?$/i.test(dest) && source.pool.list) {
var tradition = /^(\w+) Spell List$/i.exec(source.pool.list);
if (tradition) dest = "Learned " + tradition[1] + " Spells";
}
return dest;
}
/* A weapon page starts with its rarity and category ("Common Sword", "Rare Crossbow"): the category
is the line's last word. "" when the first line is not like that. */
function weaponCategoryLine(t) {
var m = /^\s*(?:[A-Z][a-z]+ )?([A-Z][a-z]+)\s*(?:\n|$)/.exec(t);
return m && !/^(Weapon|Equipment)$/.test(m[1]) ? m[1] : "";
}
/* A price in gp, all its coins added up: "1 gp 2 sp" is 1.2, "5 sp" 0.5; null when it names no coin.
Counted in copper, so 3 sp is 0.3 gp and not 0.30000000000000004. */
function priceInGp(text) {
var coin = /(\d+(?:\.\d+)?)\s*(gp|sp|cp)\b/gi,
copper = 0,
found = false,
m;
while ((m = coin.exec(text || ""))) {
copper += +m[1] * { gp: 100, sp: 10, cp: 1 }[m[2].toLowerCase()];
found = true;
}
return found ? Math.round(copper) / 100 : null;
}
function parseItem(e) {
var groups = ["equipment", "alchemical_item", "potion", "poison", "adventuring_item", "kit", "pack"];
if (
!groups.some(function (g) {
return e.has(g);
})
)
return null;
if (e.has("keyword") || e.has("group") || e.has("item_group") || e.has("talent")) return null;
var t = e.text();
var priceS = field(t, "Cost") || field(t, "Price");
var price = priceInGp(priceS),
m;
var cat = ITEM_CATEGORIES.filter(function (c) {
return e.has(c[0]);
})[0];
var it = {
slug: e.slug,
title: e.title,
price: price,
shopCategory: cat ? cat[1] : CAT.GEAR,
tags: e.tags,
armour: null,
props: field(t, "Properties") || "",
damage: field(t, "Damage") || "",
category: field(t, "Category") || (e.has("weapon") ? weaponCategoryLine(t) : ""),
/* the tag, or the first line ("Rare Potion") */
rare: e.has("rare") || /^\s*Rare [A-Z]/.test(t)
};
var a = field(t, "Armour");
if (a && (m = /([+\-]?\d+)/.exec(a))) it.armour = +m[1];
/* Arm Guard: "You can add this piece to any Light or Medium Armour": worn on top of other armour */
if ((m = /add this piece to any ([A-Z][a-z]+(?: or [A-Z][a-z]+)*) Armour/.exec(t)))
it.addsTo = m[1].split(" or ");
it.weight = field(t, "Weight") || "";
it.attackAct = field(t, "Attack") || "";
it.dtype = field(t, "Type") || "";
if (it.shopCategory === CAT.PACKS) {
var pm = /includes:\s*\n([\s\S]*?)(?:\n\s*\n|\n-{3}|$)/i.exec(t);
it.contents = pm
? pm[1]
.split("\n")
.map(function (x) {
return x.replace(/^\s*[-*]\s*/, "").trim();
})
.filter(Boolean)
: [];
}
it.armourType = e.has("light") ? "Light" : e.has("medium") ? "Medium" : e.has("heavy") ? "Heavy" : null;
var sc = /^\s*(Light|Medium|Heavy) Shield\s*(?:\n|$)/.exec(t);
it.shieldClass = it.shopCategory === CAT.SHIELDS && sc ? sc[1] : null;
return it;
}
/* --- gemstones as shop items ---
The Gemstone page lists every stone next to its dust ("Ruby   Ruby Dust"). */
function gemstoneNames(D) {
var page = D.byTitle.gemstone,
/* the published table has no spaces between its cells: "…MagicEmeraldEmerald Dust…" */
row = /([A-Z][A-Za-z]+)\s*\1 Dust(?![a-z])/g,
names = [],
m;
while (page && (m = row.exec(page.text()))) names.push(m[1]);
return uniq(names);
}
/* One stone in one size as a shop item. Its weight and price come from the table on the stone's
own page when that has a row for it ("2 Karat Ruby4 g25 gp", with or without spaces between the
cells), else from GEM_SIZES. The
dust uses its own rules page as slug when there is one; a sized stone has no page. */
function gemItem(D, gem, size) {
var title = size.karat ? size.karat + " Karat " + gem : gem + " Dust",
page = D.byTitle[title.toLowerCase()],
own = D.byTitle[gem.toLowerCase()],
row =
own &&
new RegExp(escapeRegExp(title) + "\\s*([\\d.]+)\\s*g\\s*([\\d.]+)\\s*gp", "i").exec(
own.text().replace(/\s+/g, " ")
);
return {
slug: page ? page.slug : title.toLowerCase().replace(/\s+/g, "-"),
title: title,
gem: gem,
karat: size.karat,
price: row ? +row[2] : size.price,
weight: (row ? +row[1] : size.grams) + " g",
shopCategory: CAT.GEMS,
tags: ["gemstone"],
armour: null,
armourType: null,
props: "",
damage: "",
category: "",
attackAct: "",
dtype: "",
rare: false
};
}
function addGemstones(D) {
gemstoneNames(D).forEach(function (gem) {
GEM_SIZES.forEach(function (size) {
var it = gemItem(D, gem, size);
if (D.itemBySlug[it.slug]) return;
D.items.push(it);
D.itemBySlug[it.slug] = it;
});
});
}
function propN(props, name) {
var m = new RegExp(name + "\\s*\\((\\d+)").exec(props || "");
return m ? +m[1] : new RegExp("\\b" + name + "\\b").test(props || "") ? 0 : null;
}
function parseFormula(e) {
var t = e.text();
var m = new RegExp(escapeRegExp(e.title) + "\\s*=\\s*([^\\n]+)").exec(t);
if (!m) return null;
return { title: e.title, expr: m[1].trim() };
}
/* ---------- requirements ----------
A talent's "Requirements" line is parsed once, when the rules load (buildData), into
{ groups: [ [item, ...], ...] }
The talent may be taken when every item of at least one group holds: "A and B or C" gives
[ [A, B], [C] ]. No requirement gives { groups: [] }. A line that is not understood gives
{ bad: true, groups: [] }; such a talent stays locked and is listed in D.issues.
An item is one of
{ type: "rank", name, n }      "Arcane Rank 2", "Any Arcane Rank 2+"
{ type: "patron" }             "Patron", "Has Patron"
{ type: "list", name }         "Arcane Spell List must not be empty"
{ type: "learned", name }      "Learned Arcane Spells has Spells"
{ type: "talent", name }       the title of a talent
{ type: "ancestry", name }     the title of an ancestry
{ type: "anyCasting" }         the word "Spellcasting": any Spellcasting talent
{ type: "level", n }           "Level 5+": the character's level
{ type: "maximum", name, n }   "Metamagic Point Maximum 6+" (or "> 5"): a resource maximum of at least n
unmetRequirementText (app/02-derived.js) checks the items against the character. */
/* Requirement wordings with a fixed shape; item(match) builds the item. Titles are matched after
these, from D.reqNames. */
var REQUIREMENT_PATTERNS = [
{
pattern: /^([A-Z][A-Za-z]*(?: [A-Z][A-Za-z]*)*) Maximum\s*(>=|\u2265|>)\s*(\d+)/,
item: function (m) {
return { type: "maximum", name: m[1], n: m[2] === ">" ? +m[3] + 1 : +m[3] };
}
},
{
pattern: /^([A-Z][A-Za-z]*(?: [A-Z][A-Za-z]*)*) Maximum\s+(\d+)\+/,
item: function (m) {
return { type: "maximum", name: m[1], n: +m[2] };
}
},
{
pattern: /^Level (\d+)\+?/,
item: function (m) {
return { type: "level", n: +m[1] };
}
},
{
pattern: /^(?:Any )?([A-Z][A-Za-z]+) Rank (\d+)\+?/,
item: function (m) {
return { type: "rank", name: m[1], n: +m[2] };
}
},
{
pattern: /^(?:Any Pact|(?:Has )?Patron)\b/i,
item: function () {
return { type: "patron" };
}
},
{
pattern: /^([A-Z][A-Za-z ]*? List) must not be empty/,
item: function (m) {
return { type: "list", name: m[1] };
}
},
{
pattern: /^(Learned [A-Za-z ]+?) has Spells?/,
item: function (m) {
return { type: "learned", name: m[1] };
}
}
];
/* The talent or ancestry title (or "Spellcasting") that text starts with, as a whole word.
D.reqNames is sorted longest first, so "Arcane Spellcasting" wins over "Arcane". */
function leadingRequirementName(text, D) {
var lower = text.toLowerCase();
return D.reqNames.filter(function (known) {
var length = known.name.length;
return lower.substr(0, length) === known.name.toLowerCase() && !/[A-Za-z0-9]/.test(text.charAt(length));
})[0];
}
/* Splits a requirement line into its items and the connectives between them ("and", "or", ",").
Returns null when some part of the line is not understood. */
function requirementTokens(line, D) {
var items = [],
connectives = [],
pos = 0;
while (pos < line.length) {
var rest = line.slice(pos),
space = /^\s+/.exec(rest),
word = /^(and|or)\b/i.exec(rest);
if (space) {
pos += space[0].length;
continue;
}
if (rest[0] === "," || rest[0] === ";") {
connectives.push(",");
pos++;
continue;
}
if (word) {
connectives.push(word[1].toLowerCase());
pos += word[0].length;
continue;
}
var fixed = null,
match = null;
for (var i = 0; i < REQUIREMENT_PATTERNS.length && !match; i++) {
fixed = REQUIREMENT_PATTERNS[i];
match = fixed.pattern.exec(rest);
}
if (match) {
items.push(fixed.item(match));
pos += match[0].length;
continue;
}
var known = leadingRequirementName(rest, D);
if (!known) return null;
items.push({ type: known.type, name: known.name });
pos += known.name.length;
}
return { items: items, connectives: connectives };
}
function parseReq(text, D) {
var line = (text || "").replace(/\s+/g, " ").trim();
if (!line || line === "-" || /^none$/i.test(line)) return { groups: [] };
var tokens = requirementTokens(line, D);
if (!tokens || !tokens.items.length) return { bad: true, groups: [] };
var items = tokens.items,
connectives = tokens.connectives,
hasOr = connectives.indexOf("or") >= 0,
hasAnd = connectives.indexOf("and") >= 0,
onlyAncestries = items.every(function (item) {
return item.type === "ancestry";
});
/* What a comma means depends on the rest of the line. "A, B or C" is a list of alternatives, and
so is a plain list of ancestries ("Dwarven Ancestry, Elven Ancestry": a character has one or
two). In every other line ("A, B and C", "A, B") a comma means "and". */
var commaMeans = (hasOr && !hasAnd) || (!hasOr && !hasAnd && onlyAncestries) ? "or" : "and",
groups = [ [items[0] ] ];
for (var j = 1; j < items.length; j++) {
var connective = connectives[j - 1] === "," ? commaMeans : connectives[j - 1] || "and";
if (connective === "or") groups.push([items[j] ]);
else groups[groups.length - 1].push(items[j]);
}
return { groups: groups };
}
function itemLabel(x) {
if (x.type === "rank") return x.name + " Rank " + x.n + "+";
if (x.type === "patron") return "a pact (a Pact of the \u2026 talent)";
if (x.type === "list") return "something on your " + x.name;
if (x.type === "learned") return "spells on your " + x.name;
if (x.type === "anyCasting") return "a Spellcasting talent";
if (x.type === "level") return "Level " + x.n + "+";
if (x.type === "maximum") return x.name + " Maximum " + x.n + "+";
return x.name;
}
/* ---------- state ---------- */
/* written into every saved zip; set it to the new version number with every release */
var APP_VERSION = "1.30";
/* The saved character, S: everything the player chose and nothing that is computed.
v                 version of this save format
name, player, level
method            "pb" (point buy) or "sa" (standard array)
pb                point buy: attribute name -> value bought
saName, sa        standard array: the chosen array's name, and attribute name -> position in
that array of the value placed on it
primary, extra    titles of the primary and the additional ancestry ("" when none)
saves, skills, expertise    title -> ranks bought
talents           the taken talents, one entry per copy, in the order they were added:
{ id, title, choice }
choice holds what the talent asks the player to choose, if anything:
{ attr }                    an attribute to increase
{ mode: "one", skill }      Skill Practice on one skill
{ mode: "many", skills }    Skill Practice spread over several skills
{ option }                  one lettered option
nextId            id for the next talent copy
picks             pick key (talent copy id and pick number, see pickKey) ->
{ alt, items }: which alternative was chosen, and the slugs picked
prepared          name of a prepared list -> slugs of the spells prepared in it
gear              item slug -> quantity owned
packs             slug of a premade pack -> true once it was bought (its items are in gear)
armour, shield    slug of the worn armour and the carried shield ("" when none)
cheat             talent title -> true or false, when the player ticked or unticked it for the
cheat sheet by hand
portrait          the portrait as a data URL ("" when none)
npcs              NPC cards: { name, rel, where, stance, status, faction, desc, pic }
story             Backstory answers by STORY_FIELDS key (see freshStory)
ui                screen state that is not exported (see freshUi) */
function freshState() {
var pb = {};
ATTRS.forEach(function (a) {
pb[a] = 0;
});
return {
v: 1,
name: "",
player: "",
level: 1,
npcs: [{}],
method: "pb",
pb: pb,
saName: "",
sa: {},
primary: "",
extra: "",
saves: {},
skills: {},
expertise: {},
talents: [],
nextId: 1,
picks: {},
prepared: {},
gear: {},
unlimitedGold: false,
packs: {},
armour: "",
shield: "",
cheat: {},
portrait: "",
story: freshStory(),
ui: freshUi()
};
}
/* Screen state that is remembered between visits but not exported: searches, open groups, menus. */
function freshUi() {
return {
q: "",
shopQ: "",
showLocked: false,
browse: false,
navOpen: false,
closedGroups: {},
openTrees: {},
shopOpen: {}
};
}
/* Empty Backstory answers: one string per text field, a list of boxes per list field. */
function freshStory() {
var story = { facts: {} };
STORY_FIELDS.forEach(function (f) {
if (f.type === "text") story[f.key] = "";
if (f.type === "list") {
story[f.key] = [];
for (var i = 0; i < (f.startWith || 1); i++) story[f.key].push("");
}
});
return story;
}
function isBlankNpc(n) {
return !["name", "rel", "where", "desc", "pic", "faction"].some(function (k) {
return String((n || {})[k] || "").trim();
});
}
/* Old saves started with 4 NPC cards and 3 knife slots; drop the untouched extras. */
function trimBlankRows(s) {
if (Array.isArray(s.npcs)) while (s.npcs.length > 1 && isBlankNpc(s.npcs[s.npcs.length - 1])) s.npcs.pop();
var story = s.story;
if (story && typeof story === "object")
storyFieldsOfType("list").forEach(function (f) {
var list = story[f.key];
if (Array.isArray(list))
while (list.length > 1 && !String(list[list.length - 1] || "").trim()) list.pop();
});
}
/* Brings a saved character (from this browser or a zip) up to the current shape: every field
present, answers to removed questions moved, and untouched extra rows dropped. */
function upgradeState(s) {
var f = freshState();
Object.keys(f).forEach(function (k) {
if (s[k] == null) s[k] = f[k];
});
Object.keys(f.ui).forEach(function (k) {
if (s.ui[k] == null) s.ui[k] = f.ui[k];
});
if (!Array.isArray(s.npcs) || !s.npcs.length) s.npcs = [{}];
upgradeStory(s);
trimBlankRows(s);
return s;
}
function upgradeStory(s) {
var story = (s.story = s.story && typeof s.story === "object" ? s.story : {}),
fresh = freshStory();
Object.keys(fresh).forEach(function (k) {
var ok = Array.isArray(fresh[k])
? Array.isArray(story[k]) && story[k].length
: typeof story[k] === typeof fresh[k];
if (!ok) story[k] = fresh[k];
});
/* Versions before 1.10 kept the quick facts as a list ("trivia") */
if (Array.isArray(story.trivia)) {
story.trivia.forEach(function (answer, i) {
var key = LEGACY_TRIVIA_KEYS[i];
if (!String(answer || "").trim() || !key) return;
if (REMOVED_FACTS[key]) moveRemovedAnswer(story, REMOVED_FACTS[key], answer);
else if (!story.facts[key]) story.facts[key] = answer;
});
delete story.trivia;
}
if (story.facts.peeve != null) {
moveRemovedAnswer(story, REMOVED_FACTS.peeve, story.facts.peeve);
delete story.facts.peeve;
}
REMOVED_SECTIONS.forEach(function (removed) {
if (story[removed.key] == null) return;
moveRemovedAnswer(story, removed, story[removed.key]);
delete story[removed.key];
});
}
/* The character saved in this browser (brought up to date), or a new empty one. */
function loadState() {
try {
var s = JSON.parse(localStorage.getItem(STORE) || "null");
if (s && s.v === 1) return upgradeState(s);
} catch (e) {
/* storage unavailable */
}
return freshState();
}
/* Returns false when the browser would not store it (storage off, or full, e.g. after a large picture). */
function saveState(S) {
try {
localStorage.setItem(STORE, JSON.stringify(S));
return true;
} catch (e) {
return false;
}
}
/* ---------- capitals font for the cheat sheet PDF ----------
Written by tools/make_caps_font.py; do not edit by hand.
Subset of Cinzel Bold. Copyright (c) 2012 Natanael Gama (www.ndiscovered.com), with Reserved Font Name Cinzel. Licensed under the SIL Open Font License, Version 1.1, http://scripts.sil.org/OFL
The subset has a name of its own because the licence reserves the name of the original
for the unmodified font. The licence text is in src/fonts/OFL.txt.
data is the font program (CFF), deflated and base64-coded without its padding;
widths and glyphs are for WinAnsi codes 32..255. */
var CAPS_FONT = {
name: "LegendsCapitals-Bold",
bbox: [-34, -279, 1357, 944],
ascent: 800,
descent: -200,
capHeight: 700,
stemV: 150,
widths: [
250, 269, 362, 574, 557, 740, 807, 200, 423, 423, 388, 481, 230, 380, 222, 426, 653, 392, 616, 563,
619, 554, 629, 544, 603, 629, 218, 393, 493, 481, 481, 461, 989, 716, 674, 780, 828, 631, 595, 836,
861, 386, 384, 757, 616, 953, 865, 878, 655, 882, 747, 578, 666, 821, 727, 971, 729, 702, 661, 417,
426, 417, 552, 500, 536, 644, 604, 682, 748, 563, 534, 730, 750, 352, 340, 673, 548, 863, 779, 777,
585, 766, 657, 514, 599, 704, 636, 869, 650, 635, 606, 379, 257, 379, 493, 250, 708, 250, 247, 544,
448, 673, 492, 493, 600, 1107, 578, 313, 1071, 250, 661, 250, 250, 247, 241, 454, 435, 367, 500, 800,
600, 486, 514, 313, 953, 250, 606, 702, 250, 269, 587, 603, 541, 702, 257, 526, 600, 848, 381, 506,
600, 380, 245, 600, 244, 481, 401, 348, 536, 250, 532, 218, 600, 260, 404, 506, 747, 832, 789, 487,
716, 716, 716, 716, 716, 716, 971, 780, 631, 631, 631, 631, 386, 386, 386, 386, 828, 865, 878, 878,
878, 878, 878, 411, 874, 821, 821, 821, 821, 702, 646, 1029, 644, 644, 644, 644, 644, 644, 864, 682,
563, 563, 563, 563, 340, 340, 340, 340, 748, 779, 777, 777, 777, 777, 777, 481, 777, 704, 704, 704,
704, 635, 571, 635
],
glyphs: (
"space exclam quotedbl numbersign dollar percent ampersand quotesingle parenleft parenright asterisk plus " +
"comma hyphen period slash zero one two three four five six seven " +
"eight nine colon semicolon less equal greater question at A B C " +
"D E F G H I J K L M N O " +
"P Q R S T U V W X Y Z bracketleft " +
"backslash bracketright asciicircum underscore grave a b c d e f g " +
"h i j k l m n o p q r s " +
"t u v w x y z braceleft bar braceright asciitilde .notdef " +
"Euro .notdef quotesinglbase florin quotedblbase ellipsis dagger daggerdbl circumflex perthousand Scaron guilsinglleft " +
"OE .notdef Zcaron .notdef .notdef quoteleft quoteright quotedblleft quotedblright bullet endash emdash " +
"tilde trademark scaron guilsinglright oe .notdef zcaron Ydieresis space exclamdown cent sterling " +
"currency yen brokenbar section dieresis copyright ordfeminine guillemotleft logicalnot softhyphen registered macron " +
"degree plusminus twosuperior threesuperior acute .notdef paragraph periodcentered cedilla onesuperior ordmasculine guillemotright " +
"onequarter onehalf threequarters questiondown Agrave Aacute Acircumflex Atilde Adieresis Aring AE Ccedilla " +
"Egrave Eacute Ecircumflex Edieresis Igrave Iacute Icircumflex Idieresis Eth Ntilde Ograve Oacute " +
"Ocircumflex Otilde Odieresis multiply Oslash Ugrave Uacute Ucircumflex Udieresis Yacute Thorn germandbls " +
"agrave aacute acircumflex atilde adieresis aring ae ccedilla egrave eacute ecircumflex edieresis " +
"igrave iacute icircumflex idieresis eth ntilde ograve oacute ocircumflex otilde odieresis divide " +
"oslash ugrave uacute ucircumflex udieresis yacute thorn ydieresis"
).split(" "),
data:
"eNrsnXucz9X2//f7M1eDj4YZZsyYGfdrqIlEU1JqkpJJR86ZLpJJR2HCOTIp1KTcJiGRSCSlJl3URIRxiUwoTDQuY9xN7nNhzGf/" +
"1nN9hkqd71f9ju83384/n8fn8/683/u999rr8lprr722Y3xdxnGc0I49H+7Z56H+N3bv98iA7o/2v7xd30cf4o9GxZeZ4hpOcY0K" +
"pjjKVRztUxzi+0jJ3Ei/20/f5Ff0faVxNYwp/KDyqSHBxs9xyldal3e8f9+kAb2e6NerZ5/2Ax/ve9fAB/v3HBDTNynmxkf6DO75" +
"aAwtN425sW+/Jx5/5OFeA2Ia9GgYc2XzK66MuaP7gO59ussdt3R/rHtMg3/+859N+zz0SP8eff/R8/GeDzXt0fexhk1i/vnIgF4x" +
"CT3793z8Hz0firm5b58B8txjPcsabxrT8ZEePfv0l78G9nmo5+MxA3r1jLnr1o4xnfr17OO9u+yGJjF/6fl4/0f69om5oukVrWN6" +
"DRjQr3WzZv17PP5IvwH9m/Z/5NGmfR9/uFmnmzueRxjt/nnXjHFMLWPm+pmRxtR2zAfG1DVmijH1jPnQx9T3MZ/4mMa+ZoExzY1Z" +
"6GPGGPOFMWONucKY14y50mWWGNPCMUt9zNU+ZoVj2hizyph2xnzpZ1405kbHfG1Me2PeMuZmY9b5mFt8zLc+5jZfk23MncZ852PG" +
"G5NjzARjOhvzhjEJLrPNmInG3O2Y7T6mq4/Z5Zi/GbPbmOBy5lVjphkz05iXjZllzNvGjDImzZjyxsQZM8CYCGMqGvOEMS5jHjDG" +
"15hKxjxuTIwxKcb4GNPLmEhjLjOmrTGJxtxnzLXGXGdMOce8YExfY9zGGWHM340ZZExvx/zDmEeM+acxNxgTaMxAaGZ6GtPdmIeN" +
"8TPO88Y8aMxDxtxvzHRjohwjnDXJmDnG+Bsz2JgKxkw1JsCYmsbca8zrxrxjTD/HzDBGZuBNY5KMmWzM9cYMMSbVmKeMecaYJ40Z" +
"aszTxmwRPje+TgXXYJ/Ffk/45wVuC5pTYXTFYvfey64MdgWfrvLX0Jiqn4etqz4uIq9Gjaip0bfFPFTzrlqf1f66zr11C+q9Xv+T" +
"BssajWt8U5MHLk9ourDZt1fcduXyq7a0LHd1j1b9Wz91bd3rAq9v2LbJDa+023rT+PYlNx+KD731sw7bOva4o2Un9521OjdKeOWu" +
"nLsndXXuWfrX0YlD7n33vgn3Zz8wrfuYB79+aGDP4w/vfeSFv8/v/f1jDR5b0Ser79xkIfbjLw+oP2DzwBP/ODDojSf+MrhfygNP" +
"rhqy7elOQ1cO3/jMkdTbn+v+fOcX9o9aOHZv2rYXd710+/ixE29++b1Jaa98NqXuq82nzph2//Smr1/z+qEZz77Re+a0Wb3fvGL2" +
"9bO/nJPz9pG5s95r8/7AeVU+8Pmw3Ud3fVxufoP5d39y+6c+nw7KGPpZ1c/eXTBnoc/CBz//YnHk4gVflPti25KgJaFLOy17ftn8" +
"ZXmZD2buzDyx3H956+V9lm9a0WrFYyumrXx21YgvX1odunrqmoprLvvqyrWpWcfWt9yQ/e1dGzdsGr/5kc2TN2/Krp59c3bm1mu2" +
"Tdz2/fZrd87aNWbXjF0rdk/fM35f+30l+48cujp/+uH1RyocGXAk52j1o+uOxR67/XjlMxHuzdZ5MC3RutYH54daW1ia7G9t6bh8" +
"a3flZVv7Xfd4a9/ulGht8fYMa4+uibM2bFmaLS24JT1M/m4fbe1B+W23DZePIz3kkbxJQRHDh1mzuXeqNeX2F1pb1CJTGt3bNET+" +
"rJdkTVV5wDTwi7bmst6p8hnboNCalHH5ftYcnFPob80VrXOtfbZPiJ+12adzranUThrPo6kDbY22FKGtSn+rBVnnuqkNJ8rvmdny" +
"ll0j0qUzK6TV4OB8ecuhVOlgYsNo67lJGjXvJCWFWpM0KMGagtFZ1nTfICMN6h/rBx3uliuu041T5Y4bhAKmUnaQNZ2kQVNHOmDa" +
"DDXW1JVr9sRHsdbUXiJdya+UaE2EvMnmDEm2pjIE2AgptgQJpRb1kSF/zn3bWyVYuzI4P9CaEJf8/fXepD87tbv1j7U+49sauaN8" +
"vSTpx+TYWGuTFiVbe6pT4jPWPpwkvb8hJMXaZBmc/QK6yT/jpeOTu8jVTadz/+Q0NAekS67C7RlyR83ms6ypvjep7EN/8mH3hE/x" +
"XrPb1yWWfXDN+3HumvcWvVkek94c6Der6r+/Wfsif2+Jjf2vpy6n4f919n9c3uXjOjor1KscTOvO+V6FYdoxeJSIqVeQqYrlCa+i" +
"sbsPh3iVj/1e7lGFZLcyHpSU/b5rkFdx2aNpiYHSXb5urBn/Z6f03xMbWtdnAelyx+VHhX19a2eL9p6WYU1kqehsgVjW1GcUdoE0" +
"1aSxNL1ZnjcR0GetkEKQpvDwWhjXbpGPzfzchXEwMkS7qWZ82R/ZMHzdjaKb8qQ90/RQ6vPWFsib7FZ5sd21SgaxhLtPFYs5OEEz" +
"EVEZttQWJwjVN3LPIaGf/V6oYw/zvl3D034r1RmTl+r7j86C6ojiT6kOF1wY1XO7SRdy5C9TeaB8NBHS2oPj8oXqb+fGW9enC0QB" +
"C+AVWkVPEmpUnimEDTkhtjFMjKG1UCMcA2lEs5vKMO+hCtKElYftTmEqwaFCm50ZQowfsKH6717IoLfsQwb0lh9kCrVl4VWZwegO" +
"ccLfr4lmKf1hNjPfU4THHOXjAfi5UnoIM++qIiT0eQIJMOVpZp1YFLuDCf6oo7xpPpNksMyrdZaFL+yWqfKmxgKI7FdiPoy/yJTd" +
"KsQyvnzLFQ60u+cI7QqZgH3FCdKPk+PyhVanxTyZFkhyFBx5B9/iZa699GkhZswYwQSmFiPbKPNvrhF2s6cgVz0E40wH+TcKJRsm" +
"jGcClphp0vhfEde/qJr481q6ou3WZx6EyoxsGDqMljAqbzAjn9PmCkY5ey2slRotRBvcq9A6VWSazLATsdLnZvSsFBauhcDmoDct" +
"NFs/MFNuL+oaFCDkgHOE72Skew+HBEj/4Qe5ze/sHcog6+j1NhmazYkTJl9HM57ms6SZp+emWqcBOmTWBuEI0xqye+D/OpNFjrbS" +
"XeXrFZOnyO0FAzOlzSD43uY0lLe+PXmKvPUHsE4xPLpSGMIWBsj4NvKUndow0HrmrUuU+fOd2lBeUDVd+LeCag3Gvh/odDwY8Xxa" +
"6F/6xWEmaYv0yu6BaXaKZrAHGGVuhayIZ6SZ7QhYORoohE52Nz22vHY3dj5c9JUJFVkwtfl4mbuLNuSHWTNdRM1TUgDr7AG1WeT9" +
"ILQ9SPf3hKQIExS2j/bXEQ/zs84PSQLxSr8UxnJ6jYyTeU6dL9OR4xctXax9OjfA/e78U3eGlmnUwkqJQo8KHzF3tRikQXwi4bzd" +
"wvTGgWjbRooSKN3YQqhotw1KGClcCAF2I9nbWiVIB050m0IHsoPowLVDjbT2Nsq+30iRtHag+aHpqP2PYpF+ec78HSH5CEa5OVLo" +
"NEXIasrJXJjrmNaA2SIg18K6zXEPDH/8bU6hYPrBg6VrFsU/HgveHEXfZ0Gu9GGpoNzS5AkpodbVA/scOSFFZr0j9kWsymLpHZ2h" +
"Kfsqk6SNvIrzsBxA8D1CvQQ5Q08ZAwkKJwXJFHSjH4Zp6ojwfpMI986TqRylf6AWxtLgEmVaRvMWGsoMSgh0FwlqXC3vdWpvmSKK" +
"ZSc80eY+YeQPYJFFAO0kNWobU4RRewuzGx/+eQPqpfDOFQWZ1a1Zjqw+IAJhBqNKp82Ij7LmMUCLFWVv7qbdr0S7mzpCBfvkPJES" +
"E9gZbelBFc6dFCTTXAOOWcWsvQMpwnCXJg41ESUvWdtTpsIOYJJioEYEPPM6AxqEsixISxwpMzeJcd2NiWmzLG2TmKl1iaL5CsVF" +
"MO/WjPfT0W6Qrji187JltEXpIf6X0JgbgfRGoUBSEMKtKP3Dk4JkhN+0yLzTGr8KWcPeF3TdekLKcFVy3cP/IsYE0LGmf+wgQSuj" +
"s4QPbftoEfiOq9IFHXTLjf9QRhfZcF342PXWvu9Kk8HnzE56WsBL/9hPhLleEaVxjqTW3AqmgKzuok7WNJIJcC0sTjgnrdUYUoXZ" +
"+HA1EdQoXq5mfEe2dLR0XU5DZBTetRilvBkyht0AnW1BcefL6d9Vd+aLbjXjoXoqZjgbsPUd+vZRQMVzPFtlWZp8DlIEtiFfOpMy" +
"D7gzFoDQTeCIfQGQdQPdaIeRUPswEiXcb06hPPlsxyx/HU8TUdG/ZTye00CGDzBxm5icO0RGPXZV+u8a4zgsXyrD+3GMfTCR543R" +
"M1o7OAyjxgTYp2QkThSBiBTVk2lIROIt6b8Y90zglXfc8zPPjnuYdd3Ls2uD4tSgTl2W9qi42Ax/KThtamRD6fST8qgTLsaUHso7" +
"msO2HgIdtbGoOWUGUvTL/J/YUTCS147ui2TiC5Uov7CjmJkc9N73dPVrEI0lQGJTRIU6tTD3c9qlyVvbMJ5S3qrQ+jvV2VjEzA3c" +
"frKtwY5ikQWEy1vTs4Owo9LtMjtKsMBrR/UlakeHTsvw/7m18c43MhwBxfbMxrWF3K720cLE3wzOZYJp0ELMPEQy70Rsr/Mm1+W3" +
"Ihr6Oq1EGV/0aJLTRBRX6Zrc+EtuFoEll8AsXiua5GyUqkHhb4pSOR9Il0s3FGT+Z24uytyYtdL2pRX9MnPka+mmpiH/YYmLI65/" +
"EQh3UaNqjnuCCPX68Cn/mcGLMIP3WlcMZrPOpKDQcw7xjz3Cx/lFjyYF/WqPDqW+Lb0hVLN9biod6TfrgjriNFub5f0x0c/7Ty/v" +
"zSaygniDtaCl7TZFZLlEwJZJXZcoZGxOH/8HZ/id07kEGOBUD706P8AAZTTA4C7qan1ipaNO+x7ZoROtZ1/NeNGclVZEy+tiGIDh" +
"+SoE+o4Amgna2V1rs+T5h8Mh/35QxxK6/ilGL4cQ2idIlS1gaI/iGBtiQO/LxJgUHIel9ZLEUfqKuGFXXOYUQM/MtERxlP6Oh2oZ" +
"wn0ETNfjXNVlkgbVjP9VR4loywpoOkHjinx7yZUmcxaCou3NaAdAxhh8tSjkdxKs0B+GzKOd1/HSniTkexM+3bW4Zs0qiYdo3myX" +
"JkSoAT9ZnP/KaPfLiL3FdEmJcBf1E8ptz6h6IbzgatQFt54LxhAFjQQVyE3pEWcZEg415UqT/axnfVzyOZZ1pZ1j2VoTCHLgg+bB" +
"6NsE6Rmnk/TU4xFR9CxcJbPozE3lPRozICoQSeAyEhVVa03cb3kXlIokSJCnEULiq2Z7hsjJJt5wQXKyJu7C5MQj4ufcBGQ1GQm0" +
"Lb+th2Cuvnu3DrZd2s/bd5eMt063XoUTQ/8bwp+I/SVB0ETnE2TiT4kx7FcIsZsh/5QQsMeFEoLumk9k5i/++vHbwgelgRtTLiHC" +
"LJBe/M6lXqeZSG1ppf2Fl9BwO0Q2vNRwaV0xVqVVdK3wUqHyVtHpFwb1Buf+LqhnnpPRlborJV4qRJloTZP94hJ9Tpd/+o50r0Hi" +
"UW9zxhACK00PwWoZpE2jRDuOzmps7dzwKQ8HDpc/Rq6IfsqaoT2yD1kzfmBmdevqUpzAUNXmE6SKFNxgIrC1tQ6l/nyo7iIByxXm" +
"Z1pXf43O1WJJ57fSZwkx+1qEIBWmnCMS9FFKBf5GIv1osBIbyo8cFlot0OHczGojTK8wwGuCXpwEosZm2WDp+V7CvuEsCtQgbFef" +
"tcLKDKnxDBb6wqeEW+PLAkU5gnfVxRzYIjXFunIWMSP+FWv3sjZwgD4eaYwhrCwfnpVoPWCR9QCgptOjOizHVYaB97bOlYZvYAbf" +
"4W1PQAEXMh9JNNgeJcacAIQpx4qvzWZWHHBNbiTrpvB2Lgu0DXpkB7oft657iaP/96E/V3wv+u1FNSzD/Cqq0VljFfFCOG6TFwHo" +
"ZIE5/2t3oGit9QklxWX1R5ovkiNz5tksw/G4RPg9q/GzPI1TZToLMxLk2feEZKVPzU6SC98NEn4+vSautyBYQGJOBaLgR6WH1mwg" +
"VFqO8PzR3qny2EEWfGAwm0/IOzQqQ8iLFIYi0/XFJjsPb5kSJuirc/6Zm2SE5fqEyHAdbmkO39QF6sYdnTVKYO9C4VHnRsBq/bRE" +
"65morhAQ5yAf+Sjpg0wvL2XKw7UXMgK522kyMHOi/A5JgTfBurm0XI0O1WcWTwkR3UUDrCuEVLXP/aJDdRkJqlfuTxS4pthUE8Gb" +
"dsM521GHZka8sNiAaRkB1hMgKMPZeSLWT5c3/UeJQYZLs+jB/DmF1W1p8VDxC+32fuB0bYf/d+NLbm8fLST8YaRK0ZYpKlI1470/" +
"ECnvP9tZU9k9D/skdDc1taEWmQIBR+NgOmLWrSdKFzzLyThHiScqM2GuQqBu6zZFlIzvPPHUvDaNhT4TocYO/q3ZPzZCcxH8ddgo" +
"GaFFF9DFxVzlV0fnoq7yfwWV2qmi+TNN58DM86dzmHUWNA05dZ9IeyWW/5MAvwNEXdloljaiod5kBGMA9uMoU6sfXDOj8Gd3ots0" +
"pYRnzSi8aWlKdE9CcL6veIao5rfw0VLIF1mJ/K6EHe5BnFNYNRyNktUPrtlniZxcAzK/Bs7iWfssixDSVLR2+X3hFR/X3N8J/LEs" +
"FwL8gzEXS7qkXFq0+UgI4vPqkt+V5vkyNFvVq/DSGvGNrI/a+y6lpMwxMmS7Zkb8pUXo1aLjfcr3u4gplCdhyxVpiRePLn2Rhjmk" +
"Y51Hl65Eg5QuLwI49YNr59OFZ710kaaELkOs6wdRrq5PMhKk19+DnaOANmsI5y5ZES1iVQsrmYk1+hiAUxkgNmcjKTs6yF6M78dB" +
"voCFbAjrzEBTdSAJcMl+VtBXYSwXMdQ6XMxFzbXGVLRvlQAEw6BeB4PeiZ47CL3vTUuMKKPRJIj3I42eZM43gH4fhJPf04d5jedK" +
"6Z+nweEQGc4BuONK/j/J4vl1gKv4ZWnVf51m7ZnXVqS+5MEPa4UVTP1FyVHC/7xscz3yzapj578iqcPNcBZiGt+fmV39LHnRxGfJ" +
"K0aVB5eTiBGD/9Ma7so+HBIFP7oeEyb0GTbjUgYi99DleHTXpaIIittZ3wiM6U/8mbJct/N9mhShuHddZgS4/9+2LkPI9l9H7Z/Y" +
"MqUsav92hax/tS7D7T9bl9Hnf7ouw/i9qyBwxnmrIDYAb8zuQUoPwQ/qHbpwvg6uiRNm8+WlOeiBrUBKH80f1cSgIFi4FyhvANY2" +
"Bo+yBr2dAt9xzRxkrmPh2csbp04YKwzEioqJGJ42RqQmNVpg54OIvQlIF5ji6pHtb52aq9JlrC5SUzw3I4z3DEkWpspVR5cZWo3m" +
"3YVMLdJEub4kzEyjc4OJJ6xEWM3UhvKetYp6YZGHYL+BeGujMxJEj7Sj4RbwyC6YYqfGJeKSo92Ttau/SCgcDf1rwnZRYKn9qIbt" +
"uky1vlfhOb9Uo+L/MoiwN+knQYSOLBVt06jBeUEEXHANIrjiSZ5qN59kzzvJq70c2n8Jwd9htK61WSgDaJ9PG6XEB/ajEUpQFYdR" +
"29vIKBpGju1z6IYKOk7oRV+9GdKFo7PCrBnLnL0hbZsMnPYHyCY6RRbnu/1jZWoe4/cZzNt8EhAToFyX/YUR7hetU1EI7GpUIUtI" +
"dquuDv2vB7QuZHHB+ZTf1zUo/N3UDfwpeUeA2StoSm5xQvUfSftTyn7C6H5G2XBrHoX/zoAWPkOPJyB5d3VKjHAXpVq/W9qaG4X3" +
"x/lFXyFXV6U/Z+1t4/LXWzt4Q/5ia9P7hMyVtnENKqMCzDRe0wSN+gAa/Ul8iA/w5rx69WFUv+rVy8hB+zU9XRPL97LacdE+Jn9R" +
"8gti9Z7qlPi0NQP6x5b4WDN+Qkpb6zTyiy5pJO02DSkSXFkuKK6oeaAteY786bdLRWDLVDObJVQ1j6FrF6aayz5m636EMlUf5S6Q" +
"kW3I/4VkLmPFulZe9tlA39nYEWEjZRgCfc11BZe3WeYlDxS3GxJsa1B4PgM1r5T4EwZSVzYH7fiv5fSW+8SjNhWE6zWP1tRZI/zv" +
"EECrrgtWTPsNjM2Dw9IcntnUIlM02evK37DYIdY0S0nZPQI3ldL3E0zPYTh+DoNaDUbdDQOuUTvSj8zxXIJVhUMQpHA4pwTRq4qA" +
"HAStV0FpboYLKtLsLnD75SzcT2Uiwmhx04x4aWcenHE5QcpOvGE/M/ZYj2wR2e70MShAdLL9Cj/eIAd5ALYQdqFshGlb4hRs5Zmm" +
"WIvliNP9qMgz6GJfINQBulMbD3UrkLU+7LgJiFkxO0gYNxmrVp5A5JXEre5DcLo0Tq3uhQZ2FFs+rkAvPLcsLcrd0ZoStgjsmp8p" +
"0rGZUUUglLkQvjqM5kLz1+/OynALpkR/X4H2a8Sb7sBwmC6EElohj99AiQXjvKnV0vlyM+KFohVp+CUWQ+3S5mSI+jFB36BXV4Af" +
"fSH+jg35wkHDGOPHmPMMLr5CiK5oqJGZLkaWPoUZaoHEMmnzJvjpGzyGdODD6O7xooFbIIg5ELE6i+K7z+5Zsdn9sJC4IEvB22tp" +
"cB0tvA05PSQQPK/fuOUjRv8XZjOQWejVLi3w7FaNPTDaRqz0MeZrLkO4jNneHCsq3m6FOesA1LvQ2n5Eqlt6iNBpOmb1QealIzM2" +
"HKXuz24B44uq6aDrwMzqVUDe5cxdvWkZgTJNTj0hhOuM4CuBJytI6n+UfyfDkf6LkscLeWH8xTDe87TdFpmXf54RmneQKfXcPjzt" +
"kptisgVuQnj/70/xLOsaIze41jXFyfoBFViscSewYSEqYKMulAxJDrSex+bTx426J4GAlSK1cphdHjQBqwQE2s4fxZZlFzFRouHL" +
"LyEOSXaKuRZvpB74hAi5idPVCu+Cm8xG6ceqxrcB2z1gRF1C2M1EbFPA+nOccCj15zhBUwnkIbyzCFZlajHNnsMh0dbVAbj4nGZq" +
"8FLrIVJZT0F4v7N7zjL9on+ZHOUuireum0bGidkaJlPRMUv+jIRRq6E8DzFJeVDBaSuM5Bk4glTwJ7BOFgX5EX1/F6Km5uCGPI/l" +
"nE9wAm/LjG2XJjhmiBIsAqo6+HIa8w/Bg4vsHh+hL51oPTvysulABzFnJpJ5r0bHDyEZeTjEZqSAfU9KY1I4EhltX6Z8MqhmM5Dg" +
"I0S0N5j+YTzEWV1SoqyT2j2eVzMXDpipKna3Cp54JG6TvtofEjgZYv4ufoKDKpMFG1P+PLRGwM+n9ec/STz+rTkTYcCNpfsL/9wU" +
"7HjppQe7MSMrasb/uSdus3TqoibxmoFIzJJKiX9eOudaVw2W+DVXBC9McMiaOHkwnMhAJCr4AANjj689MiFFAFIn6YHnQTy+v4gd" +
"cF7rkuLn3Spsj9GF6njDVQnshYO0aE5wgbzcsxRiFRRkjpdh1tBduOCvI+izbOgWSmqA00z8sdL+7chRLOfCHVQoWAOa1cf//Avw" +
"MACHuBIIJ18svKt8YkMBZPVBEKGAnVrM82Ugq8gJKfQBAgUFxfnrFuLQrkE4nroxuWy0EYw2FLx3ANLqaAtcbLqaCm59Hat0DZtW" +
"P8XfK9QoF9xIFNzTEW589nRu0ZGzhDiuCSKgsKrQ/6eEEM/N8/WJ2GFKBJzqeqjuI3hDm/HRK3ckUnGELSMDs0l9LdcPJOsw/quI" +
"vVTD4rZObEiSwWvirzn9wXhbRdV7ajQoPPuALSUI2xz4EwJEva5zPg+8JYjcVX1EutzWEJRWCe3TAPa8jLmrofBROiqckWddJ4Pz" +
"ybs8fl+GNLiZUOMWPOYIoGMUrHGwNFlG25JNlS151TuY/zNLjDQfBQeEMsA63K582HBRcsRkf2+Y0wTpnt8gHZ0BWxacziUEMHkK" +
"OTLMYhi7abeD3vNYlzpcwLa1VLYYXw+4eAYsu0RfFgnWO8IbqyGwNRGaiGpBEWXNeV9YrjjBz3reJSZE2NS4byE02ZBZqUdcfjdI" +
"JLdm/Ovy6gzmNZeoVBuZT8+BOUJYuwsceADdkANU2YPPkF0vKWKINMj0FPlFn3tXQSZAlM3OdjcB9z1Quyb+TCTeb+XZeC0voaK+" +
"gzKjsdr15vNQHqnSl6Fc9mEFtivsXZUeUdYctALx3i0vc39pnSNrz2aAQEAdMPys+SLsdNwOvfKIQBwNnyL06w2jnOF1yez89Q2A" +
"F8gctscAZiEIW03CujViY730U8pZz3zAmxBOJtDo7vZ6dG83kYhcYF4VNqOaxUIUz0oateXSEonTaH4LQpEHHXYTr9rWIvMXAJ4U" +
"rwvJIi5oRerZcsHozjVDkmE0+hKCZNTF3YxANhtmB0VMVhZTGj0jPtTvx6sXui7fH2OyQHdSX+SZCEn5Q8/EB78+C1VFY1xiRYqO" +
"MOMrWB/8z5T+YkqnW1dfFO1qnBM7nTCm7rNZjBldCoKZ0yckokR0lvM4ZmdSL6xToO4rOIV+O4nlX0P49RRhwWyUnGepevKbGImF" +
"xMvJowwiuvsDnQ0oTSasoPPw62GFuPApHwoRNRVPA0RsYjHHihP8rWecKP/Sf2BMLB0oTA/xs64G6lbVweLIUPxkXM6dgIrfF+gy" +
"E0RzlF7FAsq/myZc+J00iWz4/0eTsdZhBd/VfzLqrWi44DJ7BhYlwGK/Z7Y+RP2dQp6Okp5A7M5z4yoq0GwF9+UTS94BOj+Gsd07" +
"M1tLj6wCmmoFmuLa1IY5wKj2skxQhaHVpssVF+RKP+qzoT9Rzf23bM0y9SDFLLYH2e+BWm72CO3FRucT69lPJjKtllWgqZuXPVF+" +
"pzKdu7HsO1EPlQDEDbDp+ZhkTz+w+/D+saKkurGCvR4keQ8T10wwAHS4gkTUly96dUCCUJs1p+WPTG3U1kWl9lXyGp9mv2vftZnC" +
"rds05PxnpqFZLkzneunSqg4I7XdSV+zPzf539I+1rmkXcXOLLSL//fs5hX92SrfpNsX6XKeVgZaCpTYQm8hhiOvWlH2YplCAayYO" +
"No/D0+OaqYM/2Zz1jObo8Q28oibbaJcNziVtCB92X3OZRROJtQgluWg/hM0hkrQN7/cg79vPrOWxHp7Hmw+So1SNddRavK829iWU" +
"NbBqukW0P/WqfLEZt49I/7PP32Hyi0Mv6Rp/fyP0dN/gP7fSK+pvfW4iiPN+d9KQ95JK8i6ysZyKAmtRYR8yAjuOLLnnmcx9zG1/" +
"DY40ooel7FGKAoLtgCRWNSWJCfZ0j+yAsl1ZNi9bxrmuqVb401VNLthTrXPPpvJthIN2QukdTMxGXSrU5dkxzFwx1HpRI5QtkGIP" +
"u5tqctM2zcfjYw0L2raIpDJTTnutCYRTbiGUfFShCqD+awJdqohhP2tnZgdazxr6UIQG8CVfw1ThfeWJxR7GCBzi2wmtmvgObmEo" +
"tRkpeCesisLagyo5DMjcfXRWxLPCCCtGZ5VV+Stuiz94AFbXyNt+2DYY4FqR90XCnSOItW4+ERtmzRgUUm11KPcrpRCZHwBXh1WR" +
"6YJ6ERUhGDUO5+K0ROlxXYIyMo1+tpRyZeY5il2bAYTtMsSpsPYW8VDcKDYhsusejWEVsgheHvqYKDB1NUh/ULdAgQ5MarQMuG5S" +
"UoA3/8VaMo73M+oDIP/c3rDkyYyEYdapReqPeQ4UPgDaXQ5bDGFh/68QKAMma63L8rj2/gT5zdXQyJdgcEvCdI3pwm1kAZshgPYR" +
"hJTDmLeXyR+2maKRS9eRYe0qx5axSPWfrye2fTnr9uy2s7Ph2feQ0PXog+3wZGaHOOHBIr09AQkkv8m0wZJvIrL++tSG1a2dTJLS" +
"cq0bS/A1IyMhyv2xdSUzpNPzAAX7YJ974ZQvmJll3JtMGNxoRcsnudMHAf0IulIB17y5PUOGM5Mpv5WLj+IxjmN+enCtA6HUTQhP" +
"Kpih5t6kKFVQ1kzbTs2PcAT7K3IY0lmJqIIjPIsgu41iFp4A9Y0iUepasMg1eMcjIdgYFMj2CSlU6hvOKkhnot1XwHTXQ+r61GJg" +
"wd2alzfk+zHOJ1iXP61ZQV6O/aOPtj0S9QSu9IuY6lW6FDCcVYT12UF3/KxG37CyGn1dL7RG39dna/S9eLZGX/2BmRkinU+1yBwj" +
"2I7ojG5CrMfgrusQF+iWzsRQ0v8eah57Y97lS5ORLM0XQ4oPqtCghp1+grs99TQxc5cqSIa1D2LvY9S5SUmElcbli2R11vTOzSCR" +
"oajCvhixzxny5+jMp5HUfsQwGlI71j4D/b7TAr39dCfvEJIKbsf3nYbvm4gxuReM9CGGdzqUHa7B/jSZdh2GiNAvhxGN/QrHnh6k" +
"w7mAIoMls/XQtYuZ1u/AaDegwOrVSzo3NCRyHyjhAL3MJTXu9w/Ns2QRGZJDyDKpjzodjpY4Cr/8nuHGWVc02xA+xWGzhV2DziZ0" +
"v0WvV9LMalhsLs3YpiHC+CN49Q9qBVmCME1ZpPKgyiLVwyLJ79vZSaJRipHCIETmWwxrATb1FKVI7besNu5C92zH5K1H9dioDFFy" +
"Y5HJ4yzivKga9RrCRFbFBe75Hu5YmYi+0nUxbX26bjc8inicwjhm0dkiRHOrdnuduB6e15uGCJ+X1xo2NVgFCeMGXYDbBXwyypJ1" +
"tHLQLkyAF0ezIHKAwOsuFcSTfiItzrcqrq5ehRDQCSO29nKfkIsa8Hcqyo2e6hqj+b83TVrJ9iJPE2vdPs0I0Pz23JaXWIWumRr9" +
"Hxn5fcQ375LMOV4dpkslLeYFkWVPHbTtf+b8dwlcS+mta3qLzItXK+Wo2EZPNFug/zNFv32KYqxziP03D98C1DkKmPD2AZDj7YMu" +
"jGkfptcma6hCEFlDNYCsYdDuADOVqwda9MimD7q2tEudT1If9kGCA/iau7yIriBT+hC6ZcpE/c5pD+f2DFRlwqPUzdJKaZvxDvsf" +
"ZR9/U8bjnSddCCVI8a1ul/TOE4rbO08g6LJ5ghC72DrhnSdNmNZ5GkOMS+cpLZdE7ja6BU/nCZT2PWZhJVUEWJ7S1gPcu61rEkG5" +
"wx3ZqxQOH1YCaLnRF5EhKQLkKTtjAsWceDz0oghucLdmziIYidHjDTDqx/Bj1WPfy2g8XBvRqzBMfAy6+wM8v6w0+TFrl4gzbe2z" +
"cPHnBFaS6PlsGp5HD24FOCbR7mgczfuBF3eC8rYQABoG+KiZGy9/B/CP18eIQDhW0YOpyF8wIYyZc/FjmzHuYSDWkYhnHPPXhjEN" +
"g3SjiOHIc3hUY0AvAwDA19GrllCpUfiUaHeRY11Z8pzrjqA46v7lx8YK0wTlkhsWhS8UBuQ5gKDnajH6nIbyurrSO08x+TRb9c4a" +
"oGiHQjTViGFVJUVFrkXoBkVabZGJOGj1lxpkv4eR8/6TVqkU4amn+yZz9XwFJGUfYSp128vEYU2csGKVtVnCigVRhBPgY7sPb6Uq" +
"CC5Kd2QFsZHxO2EwJ4AYSH3lrVw9LQRScbs9QMhOno7Qlmi1NrGpk7qdTIWBTX+mKkCwBnhD5DPaOls1XS9KY4W4pxDHVCV4ILSK" +
"cJfMt8517dKq0hJbzexO5HIvC/pVgftReOme4gRa2kh6eQ0G7zDr4XhlVZmg6GkZQrfyo0n82z1Q6abVQaO5rTpxsp/QjSRCTz19" +
"Vy541dLXPZqVBy12LjER2pdh/u6SpcJQVJ57eVDCxV2bnCItlD44Ij3UO08BZedw7CdXgCQPEwViU5XhbCVrUss3GgfBrEaYRA+s" +
"iGR2TJDS4WhcspcrSYCkG9UIkvyEDs3VOQ3Ohw56CAb6Zj//H9B93SPjymbaS4c3KAXTbHTW76nWHEPxoEemNvzjju5K6sqN1xXo" +
"3wax6Pj5EAttc/GRW1UxCqWPbkz54xL1cxEB13RNZbkgaEQoSqDRU2dhEW//17BoiPBb6cNLzB93/FGrCLGQ8uI95qpAN52XJ5hv" +
"oknzCdeQP6hrF+rf0fOfAjQp+n2iaHt6p15t7Yc5Df8eRdG4p3oVPm3NEyPSd1jz7Iro6tY51SeEcbHUYsAn4ViyanqO0wxyob3v" +
"4uUmqEKWn3uuda7unUoCasFc8l9y1WYQj6mGga2hNpu6qM737dmoXIOFOYeYEKEtUxUwUMNLMd2EzpqPKcdhOJ6DCtx0EagwmDON" +
"gjhTyURB6TCWfPajYnfpQSk6zrp7NXiEmrCoxH0kXulNufMABAWpILkqednSyl0Cw5yHh5KyMBtIk8mIq2Ksq6J1YuCpioTYa+u5" +
"VtWCwq3x0dxgVquu0qNdiE0HknZrqvFgeWJPh4B3P3DPMTZR2yupGHcUJOetGEcE+SnWUe4ExnIIl92zLE0aj2N65kGYvtgzHxYq" +
"wiGmPCe82RH7GqjQ73tdxALw7wHIVAFs7oHz6m5MCXQ3ta5oWOtTXSX1TspP4D0Bby+811O/2KtrR0gzztFFSly1qshKGKnJXqva" +
"lRzd8poEf3AFUc/ybKU3NTBPYaimnzB0qwQmonP+OUgNrvp1SL25A6nej1vXaqpIPzRTz3tpRbZToXTA040Fkz3SaWf2TBZ9ihYI" +
"O9gPkdHv49g9uA1dd1pX39RGgpl3DKc07fH7BE2YxVjTcvgmx3Uv7W6GBZy0RYwynLUTBxzkZqi1BKY44Xpaz15B854ZH8WS9LVX" +
"s3kZaROWCGvDF61mJ5GmPZ0VhFK4pb7MiCcX58RBmxyDB4pRHXvJ2tvFVNnTueHaEeEb0VxO1VYJomWO7S9EZhCSPfSEqlEmWld/" +
"FiULLoyyznZ5xNX1dK7uflBUH4WiDyO8qRHVXTqsuGSh+6csyXhakPA/nlz1Qt3jeEu636iyIhXfgLA/bz6ruvXEKyLb9SPOw1fw" +
"hmjXJQoNj6SL8+RUm0+NuyNafzEXLmIqTSjMWEPhf21xX5wOqSLazldE2nrflwHZihOoLlaAmmhKvLv9omRRLh+fZt0uEnlzuFoN" +
"hygUXF4DAWV87CqJsq76QohLfKF4qR7qsmXKn2firPMsTsxDGvtpwow9zmCfB7xdh3d2PaZ3DMrgeSbwW5raCM3HoEr/iQJZAhhe" +
"ys2PQ/N/4oM2XkHVj/lr4nytfQ7Xbx439cKeziEy8Tb070Tbeu0JDMQTbFm9A5U3CZz8F1ydrnqCFBZSrz3XODVa+jxY9IDrZT0d" +
"8SLmnasHu8qVdilR5im5yafZusTfVQ0Ok/B1taBLabwEJVzjdUHiUknBGw1jbuiUeCmR+RWO8JquGZ8XqRLcCT0MNu5SUkOuKdWC" +
"rOv+4p/XgVuNsVtMyVATTtLJGqZ7CcC5IqT6TJM6fm2Ik0GXDVA/6TBLexIbVm9h90MWZknPxfPWgUPltYDk1yvKyoUiV7NNrD12" +
"8gg/79gyJeLXKfQY5nY9AUY9Su8DAnYtCJ15+pL39Fhr0qR+wH9qiPHUZeFYRtdmY0r1X6fY1cxlU4Z0EJj8HVa9VuPUKO/uNJs9" +
"MFPEsxq5Id/SN6pJ2BWElRfkECL+JXE1v0/G3anMkTbN0xJ7RQnFW8nzPqFkaFyyFeC6kpXQSbcxXCKMTpXoqYSt51No3O7hjzmg" +
"5FU8sRqxn6ulf6IyZHzD4ZXDMOugYE7huxzP1kPwNBLMvIPe6mHOG4M4ZPgURYdMkDqAmjm2nppvtkDXGryZY3qHFjP6Fou8iynb" +
"AaNt0NJxDQrJV0PFnMTGTxok7oi5Wj03ZitG9xXOPJs59uUWzoYt1FBAkB5NQqU581r3+ADp2Ck8uq/xBUgQs1vVv09nPaWqliLb" +
"D5flE210IJ6L01bySZ0yvpjYbVB+JxtDfBDUHVo2qT6snALyGAXsuxao0RruGQE9RuE8f42H3Qy3vXa9pPFjRc7F/R4jCoR8nopp" +
"iUBKwgrOfbqVuR6KVyZDHO72WqYIe2936+mawMtvYbE8DP+y2SxFjMBcvQuOTIKJ3wUTqvttPuCdBh67G/Z6gCWGgR2oQRaHsDTW" +
"kxYZFLWgvKXf7hKOl/Y0pIFf6Y1409EwyHkAteX1K3V3d53TulSjx38z8v0awIbLdkVl4FdqBTCRASekBfD3ZCwH5e7EMBwgOF6V" +
"fkQRWLEhRJKPwUmXs0nL3ErnmzBjGyD+JwzQBUZmlUjsCv0uxdc9BO+UoO2OtDUyl2nwYC4e9TToUZ5RirMXobmC0vAzzPJbNDcD" +
"GeyCejgFkablUkcnkXk7w/LRQhRfPCO6f0V0hLu9NaeF75ztawmQthnJBugaSILDgkA1dG5VRLkGm49MebSMty6z9RwG9Z+tTe39" +
"J4pgTDU47AC8uEt12yJcj7oqIrtgbA7W8XLlfuxMbgF71E5SPv1szelgDSeU1Zz2/pOLZd6PRtAQWA0Aijj9Qt1BYOimUxtKxztg" +
"ZZpAqW/Q15+AqZ1V6VCX2TuKYffw7SBSWAI5jmipxJ2Qawz8PxU+rTA6C89b8yGLMHHPwAZzmNvpqIq7tO46WnJaNhGb+1DaZ2hz" +
"Iesk8bT2wODcCHdRsPV97qPYTsLqM1dE32Bt/7zs56ztnthwlbVjQ1I+ETTbIU7IlY4prDQ3lYI3evY8r0nAjDzCFEycS8Es1Z//" +
"oD+qP7XcWHOYhWvn6+MX0GGqj9fp+pePltTutTFFBOCvpcmNrHl6dJZIvd1fWCJDyCxNLpL3+vWbVSQEOdNcGMT5OzsBvGq4AxED" +
"VcMDiGcMxFRx7Xw1PB/FoddGYlhGEQfi2jm1HuV+9eOy2CLb/4XWk6iXycKhhrfsAbToLgJUhmw5T50Q9UO1MJryDIJxAN2Y1ynx" +
"XJCnSqdEoqlaq3wPhNhN3lUVImk1NT7EUpZzRE9K0gAauaKmCqFHRwOaxG883F5LdT8ex40aXkN2tVbUa1rSDSuQT8CvFDBwTG9G" +
"HRQDH48wI3NZc/qGb0e1PpOe4EypRbuXF2turKkMQ3nAQ3rO72HM82VQcbMGJhGT7WRC1sZmfY7pr4rNzenIIVxsEDXN0L+xWpxC" +
"cxmnUsfhLixokG4930zpBaNVDLSQLdz5HXG2FjBrDt+aooJ2ofqvYCqLAHyVeOIHPNIoOrYFk9GI0N93dKdCJQLYD2qDOBUNoNPt" +
"vP9mVmTNk4j+BEiryW/jGhRGuUuqWLOP8xKmc+K13ar7GBBPlulMFa1MSrfr1kuSti9HZl18NEJVctyxacv58aYT2qwJMqun2Gd2" +
"xhgEDjX+k0U+oyi9ulorBvrBIJuZsS95gQ/TsV3jgVMY22fYR11hfR11UDQinSgaty+EojFEOFYzrOthxGx6MhZd9mYOZSViAWrg" +
"AVONOOP+E95dZYII1/HgVlYTNzNnH+Ki216FUdZOVKWHjfkCi38bsVk/Iht/1YPpixuj7PahCrfS+nG4/COifJWQqC05qqBggUim" +
"tD1RgAPEYf+i+4b1aO9uqI+bgA7JWDX/BoWYd9jrFmjFqfSmGaphLZgv+r6MQKbFqSTT7nrl99Vwu524aR/Ny/8DTym24VenFB3x" +
"5vaM/1NTWhx2qUjav5wWlbT/W9NinYcAot3Z8vUHmRM+Lj1R0WjBv0lUulvX7QKEXb06oPxOaVFWLNZqPJAiHQxV6T1jdeVkK2Zt" +
"LUuzgbo9BC/8yKAEuas7aCwINFSOxSjTCg1Zk07pUU2ttUx1dpDgr/6s0Lm9mSxaZAEzrNn0Z5e1WDpMShIwE9IlZaJ+Jz9Fk+7h" +
"mqrAKOozgYMEzBwHMvUnq0xfU5YiBf7SVDZLKH+Viy1K3jyptibAvcY6J4T2Zx2hipy8ZMKYlyrwxBF6so/oiTlEd9/XnLXRzIsl" +
"r24ZfV4IdSbpijHJHzYTB+xWIMlgoLbTXjeyhAd7U32kZcxHMI2GHYaT3YkNJ1rPKWCbqUjdSK5bEwJYOsy69V5+CnKRDnxM/V2b" +
"TMjgPhY33yYusIQ0q9eBH3/DXHVFhtKOzoqyTgctexDGkrQBpoaAWS4DkofNEbeW1030hwj9xNn7/fv2LzQY/wI+y4Lc+D81qQeI" +
"H3B20/5vzeuuBCWWnoj9UxPQV9D3pbVj3/hD9hUiXn/meRsrmuSibtc3j2KEl4RP+fOS+TnrbJB2yuIJhfgogXqCs6ZIhRO+P6Q1" +
"DSDp0eKE6JLa1rMAz72/sKzTXssV1gFyHOfV4eCtEI15afG7APpYTsjl2bo3adhLMr7qRMVrgI2O4fVvwW5Umckat3jdZxawtM2B" +
"hMZF2KCGHsMNze7ARfYHxVTCjHC0m/PeimiBVHWAQlUwOtF4/m5SQ8NZYOflZCkMsq4v0ABddc1Ga8sFsJxuqgI1qhAzOEwUYisY" +
"poBUc/u+8InnB+z/nUIB5wFgWpGGA4A43cnnfR0avELFwMsGZkqv6wJpjrOCUg2LF0woIFTP0wgEx5QTPvXsax+tlQqjEPkarO8c" +
"0WOaeaqSYi5KxpduIavqbEYLeVfNCWhVJdXgqtToUdWLIqxTl4TbTLnk+UdUxtm77RkQTRNurAKPtaJMYVED66zQHJloeMVNKpJ2" +
"QAs+1iAPB3oIpSZY17h1iaSI5YD6dtDvEKYhjPjyYTpoE+S3U4GXvwKe3q5FFcNoszLvjmaGqhCVqqVZaBXSiCrVbZVAdt06Ng2E" +
"gSVDiYdovX42S9ujzL+dCJ8lgllfpv2ZmjJXjejcMdYhQvVUVJhMmojQ5kR0vtJinxV043gtmDsGvH5I8y34WVnzm2cLW3pKGdQd" +
"vLlq81kC9/cDOw4BQHahqvPRyNv8oiOelga/X5UOgKTsud1HY9SSMBFQthoSGXxfhjQ7lC218+gs+2ZtJ4o92f1IvxtxOQhX7SZs" +
"JE1EaHOCTVuo3KVaZyX5DGU4MkgPvA+DcJXpEZlNdh+x7JOs8dgn9OjTtEQCjXtmsOu9GpuhC4ioBTOt4fQvHEVURpj1HbOGTaLq" +
"FKH0GFTJQT2kEPJXjuQEmHkygZ7DeqhULCfQagDfu5awl+7/BFWfHEkuebVubGs4uYWt67mQbB/q1Jt6pqH+muTifzUc9fGBqGlH" +
"3uNXVpG+MhGvGE1356NuOCuVFSakeEnxN9JRLnoVqMeJYy4QHPCnJ7g5LMS8xIoYHUbBlkGistljYH+62etlXTdj6D7VbWF5rA+8" +
"BR5ZwStW822WrnvqhrCEocbfOjdRk7iFnlIXwAmn9jSq9ySe7lf0X3dFbWEDk2eL2pEtiJRhkW01Wj0AehzpkvKStNid7gWRiBk4" +
"h0Ic12BFamJ064AYrtEyGHoc3CZOkfCwQFeaPSGFxFAqZ7m0GkVjUICMwE+G41wrGvV3BlHNU9K/0ufINbhYpMBX/Z8hxSTr3Dwj" +
"Xo9pvZOFjpcxZckg2FpnP8wjcDbXzPvYX/3gmhnLtW1nP/RZvUZTHKqT09DXms4sVTTGc3wJtdgY46ofGxmgXksHlekH18xjoJ6N" +
"mDT94FnvNWkq2l0yxporbkmvqlkXE4WmIUR7TBT8qaA3DOhdg7rGLtcyGL2Jnr8DBrsMcf1+bVaUyE+vwokUfmGpxBcs0UcXUqB8" +
"awI30sXAibZ0IKf32l0qv9jy/bqOeYiUE+97vSnoftF+7seFKtJfZ68ecOhBqAeghq5EA1zPSLqyHuerh3zfBf18mYZY5R44YkbT" +
"kOps8aNSNe9qSRAuBefi761zo0S6t3VgobcN7sKumvF+nJG3kKXwHD1TAziwm/Wm5eNQCFeq3/4gonwHorWKpfJRWl38RGx14WJe" +
"+RJa7zbg6CME+96ltRmsqO7GHdnANGV1myKDbYa6SRLYx8bjuzgI70RsbOhE8B/J6L2heV04sA24sTOv8QU8tceg+mjWAS/IJkfG" +
"D0O5kHXZADo+BXg0BzJmkDcxC/vIqXfW0zRkWNhhkSVw5b38t57GleIv6HnpuGR9wLT9ccmmYYXvLchMe2GYYPRNtbNvsOY0yOlR" +
"PATDNKwl0KqHQg0CBb8DyGuJeH1EfLSiHtp1Ixd9GUt70Fwb2O8ePUTsIZ6ZQ2Z3W97Xl6kpnZkt3DQdKOBhXJ+y3XAXXL0ROn7X" +
"OT/QPdC6msNYGznyVwGEGTjU6Pwdaj7r6bLchJOg++81k2Mjp0G/rsm+M7NFilsKqvOEiN8jTHAt/PGI7trQctYeZooFBHuQyd+l" +
"BUgKwrV4bI4Wmq7OIjI/WJj3/rOLzS97YdFquskCDrBa0XpCQWaA9XwAw9+d2FC6m4HZWtGeUt+tF+QGuK+yDlbItSM4X09p1CI+" +
"R+ecXd/VovubO0onPHp+1kGIlI4z+261oAmi+xDkV1FTbSD5YNy4NfBZMRGm52I5Rl13nN7L4m5TBruYdue2NWNlXovqdrDONcH5" +
"60QLsvBbgNEKgMnmkmbRB5PfA+rXYnF0Daa0Bu5ovxHpYdbRaGxocL6f+2nrOOICOd2mMkYt66suRE2CzW7Yt5ae0wirxLK+UYwg" +
"RTPD3+qmEro4vhWJ4jNxcg0O/l58tncY0XsjKPf9DrygiudvtD0dG5Kt50Wywj8Bq1yEH3a7ViI5g7wEUI7kG7rj5lpf8kvaEIPw" +
"oJidOYVCHgvFL0cLPwxyeZlBzT2UOtaa90qT5fNuqjY9polOKJyn9MADHKtC4X6PB/YuB4KZj1IezrFBjQQKLyCh3tlO3o99Hu85" +
"B78zBzP4Dv7Ex8hqDDy9F401jdPy7BBNE9IUwYdAGo8yE9kQrRFq4UG0XDt0w7RqQWHW87Uebvkd9uQQ03sItvlOqyvHJUcP83f3" +
"tE6qqANntKZcx8MmIThArWnoSt1ujErtqIlFrB08jPC+ygJCO1h6hI6VFY2ntbAy32ah6HSsFhqOVB0Cdd7BcjWjgVW8oxVkzmZs" +
"i5G8fXiFH3abIl89DP21SBY1ntRd00zpk2RzZGGfhwZzOMCbsNmjcEkHPIlhukjDIXWGak92rpYf5LVvooiazk6S1mbJlDuVKYFh" +
"WkNZD3wRA7ttoJcOSu4LLI4DeNuIujuJ1VzBH9uZw++xEZNZSrkaw5tDJ+qQlcVYTZv9ZzdJt8LFiYFTLtefMI4nkRFxJlzpk7oh" +
"6EN0gS/TvgEMrJmeBu6+Vw/wo0utAUOVmYPGOKI1mPkoWDEYFVbAv8EsfhRyy2VcK0J/PIhWyIIRWqKzFGzrHCzS85oIzSxjmrJw" +
"l7KQ3w/RDj7rEgMR1QEySue+VWyp18jQIdZithN9Ps6kbTsc8pK1a+mpP1K7E8lqpqtZLPL05h4LsrgPQxSOANyFQCaU5WOJyGi6" +
"JZQJReO8qSdmQvO/KRsx/43x7LZiZB9GW5YDenOIsPGZmf2s6JamFbIGW/Mi7a7GeJS0yBST8S33ToGuvZizBE0V0yW2rmjrUi7O" +
"hpOmarkWXvlPWLCUxauK0mfHD+E7jta4FcXzVO3sQHfRXdbVlsPJ12nGaz2mbC91G2rJEEpbEWHcgiSGj87y03331mmiis6Paamg" +
"B2cFo4jdcKWbiQ2eJw6PE9UJJydSs2TOHnZhD/TAxJ1AKflpgCgGeXPBl52IkQYBverBW+FJrIfyEk9aSIqI+mGuumnkGIQJnk11" +
"rgrI0GnskOOPnd/UiiCZ1aU/lEgNxqknhXB8ofHhZEVzOUrNh55GsTidC49/3Uqssp2OoI5DN7wCsdMxONMOh0TpO6xTvxsxybqg" +
"n1cUB+ubLceu2EOw2wEY5TA/c07EitYeR61u0xpuqsnEPcrwbsY9eMDFAdXxgKRP6W0T1MubSOUalP5KOJjyGTYPqdyRGi2DrQWD" +
"T12b5ecusK7bxVZf0JyZfsJ3zpV60u5heO4YiX1u9E4wWaBOP0ymjERQwBYMxV7s0Tx0agH92QEoKKVGuBLBVBjHOmdV0JebTlPt" +
"0eaxY56tadLIYVTeMf46pqlNrRKY8rmpZc8vx+PQyXc2MMrmJ6j+GKwHVDYlAnWKHYL2GO8uZihF+L7FhEr2E3S2u9EMJ5D409Sw" +
"9OwQCfNsFRCrj1qzSFeztSrgDyqVgMKjNHIchfcD67r2FLldpwnCLIQ5/UB+p3QpWg9VPoqwu5noylDDag7hjbNp82pE+5ooYg96" +
"EusDaYny5un9ZgW4ixpY1/My0AuTJcoau9rq3jMlh/XAku1RKZWhRiR45HKWy33gHT1b3AVTR4Nfj7Ia7YN620yHfNDCaxjkt3pC" +
"D398qXtgUe2esikWLHu1nnCK0WuphRJh1sWd84X532aJYR6j/xYlpRDD1S4tqsxone5KrHQos70WLDQN+3A5PuNzH+EEtIU7v6ZX" +
"NWjoWx4PWCaPm3q4QyQimHrgEl3HbxbLM23Q5avR/rUQwrm60KAqbSVJh4aZW88/x7R4Pqcb71+UHGhdG4Q7SlcpqPx9nEOi4L+d" +
"c/B6fx/nnAn2Ese5Ss+f/2PpVnfJs4JE2E0TR3mVf596hSv/iOq15DOBNYQ4biFI9R/p/G3S6S55xZrPBVG5Vim7lOiJUR7uOYpj" +
"dgg8shGvt0T3sGAuxoCpq/abFWZtPvxxUleXeH+xniU2lNImJVC2BIcqmbnwxTBJE9L4CbjjKFi5POxeBa+hHKn3JoQxNUkkMvmo" +
"OhghQL0Ne5P8vJre+NPKMV5XAD47wbqPt2MliM+72DlfJqiE+jx6dIs9yvADu02ZLh2l5oCtAw3j9Zz0JlDpfp5qiK/5eo9s4adh" +
"1qxhDW8VlY41UsJZljK16KZXgKyTSYJoj2pZjN/5mH4gWFwzNwByk9RNQ3vxrLkBcPJSdzZBrUxK8hX+ojES7E0rgnj30Ml7QMw1" +
"mHa91oIQRkuQZg1SLVYxeW/pxgHkcRfgUa+tnpkd7S4ZJ/CTWpv3UoDKXAfnFqKN7iE1rRIlhk0zLRG6G7teD6f5fXV8cFK+1Rgc" +
"MD2CqF0rrL4ecdMNYPpNTsPJ+jnEmoqozdlIfQSEWQWu/ZY4TWPm+33muz4Bn93wyJYebK9Zv4iSn/fwsmP4Oddp0jTM/yWj2cVa" +
"y1L1eIDqlDC2W7mlCYDkKBqzIT7BnbwlaFz+aq2jIY8g2I1g1Hl4cdztXWbUIsh1UR9LsBNtb0mXSe3tPcXNlUF1B6eXsFDpNeoG" +
"ohTCODNsEjpk+aFUuXm20JLrG7TA4a28PQwgHoBC8YdzKRpm4lkg9EWBqrY3sEEQIL4EDqhAEIC6t6YD5umUhphJs58Pw4fx7QRq" +
"yRcxEw99lNcc2BLA3Hz+1qK5p84+bPfxjYdtCex4QjPc4bBCYsO+zNQJAl5heDI0QNza24DpoJ5t+2jR+BVQKSX4r+U25I/y/qYT" +
"ge4zbazpKyNxBlAZ01tUPAZO1A/9yYfdAatzzX6HM6QfXPN+nLvmvUVvlseE84elJfr+rFnCoL+32Xnex6LdZ5qJ7lyUXOInXe6e" +
"0/Ap4ZQJKUW+yrDW9AREH0R3cKKeXYrCDIKxdkDDnSi23bS8B8oRubTrUELVYZ9cJq8e08j+OHt4RPo90mpB5uBA91yl1LDQf/tw" +
"rMnrnF/1IjS7o0d21YtAfGGopaLKnMFqfCuDitqRUmCTdG9eZRbDF6Fla9PEXcs4HLKp7hHSgjb1x+WHXpxePU+ppVW6bnVhDHqh" +
"DC9ctFw0jCelHZuVfyBCu0gr0Uw+zLB+oF5DO9S97tqYq4B1w7h8f7e4gFVFPzlLdKNOc0DOBF3LqY26+ErTgrO0zFkOsnwVBeft" +
"37Uy2391RxphND3kohcFs+wOTHt8H+ZgNO/Qv3preG8Lq071NYfjSm23HujjO61sP3HN+XdQdeWnd/TDkmi3J3GviUHtfKrF69/D" +
"QMWzSb6swz/+pw27z1x9sQRGtdZjxA7DqDf+79Za7hJppBEhF/9qQax7mCTdIoShaahBYr7dxE5D05aH6hKn2sD8v6/BpKms5zpa" +
"KZqPCZjBgxiJ0+jhOWicEvTRGqa4Jm1vAe5dAXo+qJFh8IPfpKCwvmKtQH7VCelFMKt65G2UlgK6ha+dsU9doerleqRstaDqXmBi" +
"38fwtgW/JrvSmln7maay0YM1TF1uTkMBl1/KUEpTFRjVB4fHAM9icH4agK6M7nzkq3cBZgc2hHvsd0Mo15cNONtBYId/9Kf3Ge8/" +
"PGNiAA07WH+QdiLcJU2tKSUlbGUwG3+/A6/pw+da8O4FO9dY2Qv11fU1nUi7RrPe7p7tXvSPnfZ2yvugtEPIVqBD6ZHsIF3HmKxZ" +
"3yxZbNYKAXxbyG32CzhhKx5KUzTYnVqwidKc3r1nQ4BXvQn5heKq+rE+1BUk7wsaaAEhttN2PWz017hqoSTpFKtL2qsw7C2BRuDl" +
"PVj93chVHtOfW4HoTQZf0/EZ52Dxv8G3eGV/YXVFkdIX3IgvwCRjS5P3iR9FhKg2cKIF3BFVOzvKXSJGKnZOYfHzMp/3s+pWG4+n" +
"Gtz1NFQqxXOJBaxN2DJliPgzgeCNT3Ekz8Cq20CYeUCtOV1ShMXegTynl5j/vrnsoP+2OfeZ24VLV0RfSO8upLmS0WXYZVyDwouA" +
"XexioXVpqbDM/yDIOAtawbuhXqhq9wkTKnx1rSTuvw4QXLUgU0Brzbq+xc/PP/O8v7tkyk7rtNZakpdpUV44U49ILgEp+/PgEb4F" +
"scizGwWQx2rIPF3g4olPdQdkmi6fwmSt8rIbWDOHvb/GSQ8Zb+0by9JmCt5mofQOrVALHZJaZIariFiTymztQh9dSVzhE5B4FdyG" +
"eE1WZJqjoEHMuZzR13DDVMQf1KNgwNW3cksiwL8arXg6548PYyNxXNlBLwvo9jQVeXTbaEIWFui8gF5HwbBzEXtdWNzLjBQz2qMo" +
"loNa64xvh7km34TipP3JSFwbWXPQN9v9vIje2E+0ryiU17Q2AxzzIINlJHYHfY3XoxkQeEZs8yE6VLBZuneeiMDgjLMn20xmbiGh" +
"/QCl88YS01/J+0yY0lrJfljsLirGDOWQEybHxMP0TJjpBBmZRBOBj8LEmsuUvqh7X77BAMYZGRc4McA7UGMg10FNutGtsFyrpIs4" +
"OHzhGgpiFbgLKhhimvbQ1tJ4/xllRDfdIVxXXWrZzv7EAUUVrhDHyhmSTG7AhOFpH/hZ11erSDrpRWfqtUrwm2itsyE/QG7WTJRT" +
"SaHDyv62W9bE+dnSq1pkBujDPVnwlrZOLZG7+1jnmdToU/3EQFzL3O7A05xM7IXzGIzBG26hzhCUvY63JRFAuY1kySVpiXeOmyBM" +
"81bj1NXWZpLiMQG1eoZs4Wx8zzPYli+hUxyu0Fjs5wM48pfvTQrk9abumrj6odrWSm/b5mM0Fu8zS7USAdBozcyyfpmZGFb6amIi" +
"G6YynbSn29z1HTYZnc577dWMiL7YBqh4+md7wzDS39sD3UUi7YGHQ3xPfWzNVbWzSz8W6a7pvVT8vF5SgZ9sTbTofae2nmcRiEHZ" +
"3iXFr2iJv/eXRtxsEaahZvNZfiVLfuczIv4F0k3ngECt8c8Jy7J4db1mibMY0bogc7g4nDDzlQCQrzgL3hkLaVcUXPAT8pr11twj" +
"jvpw4WngFbeaFTAbj5slBZnjX7SGZUXbOiiOk3EJQ10lA7nAJ9wlOb99JPLQb+uXu+RurVpTUi1UIeoQa7qVJhcFizYg8SgZPLEP" +
"LNSSYNYCIFcFVEcOUa9tMMFOZJCix8YXhbG6rDCm/Av0bIxq+xrOyh9q7pJW52cOEju9unP+U/+DL3SXdBLxEfPmE6upcRMQCDfs" +
"9BaG5lniMlfA7+NQmqSdaHDV3ASZThLrrt06972y1eQamPYSfI4WakC4sSaoaRPi2pzwZhUA6dUw6BXYp8pUVDcreEsFrSx2we8n" +
"mPz/936NL7NUXfKgNcdFTbtiNWKUpCvUaNIuxKIGovbXQ8pHUBEHMMdqFb9gca88r9zO1CgE0Rp+u1E/voCfLI2JMUk7WItvgKVh" +
"PcX+QJjoK0zvBkDk4RCBaLYt7ttJVg//t/rgPhP1v8UN52bjTB35U6Tyf3c2lBLNeqeWXCZ96N00RITxnramqJJIEIa5D6ZHa/W3" +
"QOcvxIqXp5WcFdGP6KFN8nY8DF8g5RpMTQ1u3A7MaATQWYfRzt+e0UVanJsqgngmwt3IOoVCoLPHEGAQNct0nRZHAbp8D9S0JLx5" +
"3kJzFTGk8qOp3RqJEa0GaPIW0QWQe+vB+BzmsD2LOtQs192tc28SiFOQ+XAgJvwJVsCG1oxfbc0srfqzG/+sF7VAzOVAND1uIIop" +
"/slxA3q0ACdoazFgP2s2kuZoi9BDeuGnhw/k0i09fGADRLeR4rDayaBFPXxguNbpaA1w1J21FBD6xeEDHNbtvtu6OOrPaa718U5R" +
"y8keghADgelr8au+BhmOJkBdCsCqKx/O1yEpYsavxysoUlSLlciBqbRg/izdEO4PfnghjnXN7djNYBgii9vdYLaVsLyfxpCBUF3W" +
"xAkuyaa7zrljw9/tgD1rCQOOgM9eY7RdIFp34gC9gQuv4W7OpQMn9DC6UxBoLnNQv2uQoIIAMMjdQJJHFebhI9yo29QRpRimtWUD" +
"EsrKE1b+UkvizdIDDFjDWYcwJSCJZCKb4VqeH/ZLo9lrwLtduOWfvMDVNCTQXd86h1i6mMxBYTYT3HMtNv8moFgn3d4MwP8HoY+F" +
"OFedeqdS3Bgsxoc9CBAOhVjLWJfQj3kQsD2BkheQUIN9nsc8LcxIkK4vpzNtMPsHNduQFtqg/ZbzyGeg7Xl6YBhSPAIy3Ez23PsT" +
"UuThFaiAFSzi6Ev14daoFP24E3dgASGDQbpyhmnvhNW8eUW0dPtaVm4ytRj1fFjvr3ooSwZTf8ughFECkrn3FqDpeR/yxyjv13O3" +
"67dRwm10mIvnf8gfo368PdB9tXh28OPH6hIG49ceoJc3o7cKUbaNoMImrRXLtWUzs6XT5UgKN+WZvKeYH4WuAUSTtKB3hVvSheuW" +
"6tGlB2FQl+4kwg1wafFw4h8Orfvh53WsnR2mR96Vce5p1mzmq8jumswq8ChNjWRl6X1kcKHWO0P/TyQwVozEaLkndtHZxTo4ep2N" +
"PPWm1xnUb7H54hF7SolvTmKM5ZmspXiSnZgdf1TwA0lJMqFFBB3tHlTqRkT0GIw8lyWcy7Sqjway0IMakLkZlt7PQO5OSxyhSqCl" +
"CHeDvUkiPP5rs/Kseak4YZw1f8Mi3IYS9kP4hozOCi+L7twGj2wnyHk16ioTWai1Kl1M8A2QLyWnofDEZng9jFnMhdwRWj6MDjTg" +
"3S6oe+W56FID5Xe42hc9qUeMNl2XKP2qztdW4VNIIUb82StoNFF8J5JRFWru0IpLjOu7yVOkk4Zwwwos0zdo/vX4WPO45/QMcXO/" +
"tq7XQLWLe3F49Evgu92I6XJI/RV0ekn3lgzFHr3PgO6Fpycgg4c42MJppofyuNESjWpniyjIJPqXJdtVACCqxFfQY3eUwZYY0Y8x" +
"ItjOX3HyjFtLFemjr+pe1JeJ1lVBs91JxOYBYhGDSGg3t/BPDwUADOh5Fg1PFGRGE4xtgt55ZnaSWI9GDJkpsa9AxWD0wDuUnbDX" +
"041k/PERjO0evPrtemzfq2uz/J/UDQvSwGOdKcpoEe+T2AI9RvEk2kXzFE8S6zCw+wl1yEkQOMFEOprEza4vO6Nr0I/t9S/GtnTD" +
"6avFNI+l4yOZ/8/Z82E6nYg9LoiFNeDGupapLv6YrkEB7p7WdSN2IXMjpWG+RHG+yHheZVl3B1R4A1clEIH4FOXmTx9WQ7NgjNca" +
"OOEw5iZeDwLCHF/LR1N8XQe35SOqvJuZJG2Y4AW5C0V2O9zCHBapf0siRAXw1uNMZD8NLyCnN8PEPqjJuijfTciBB2M7rXVuIDNS" +
"X6s/InV58ExtJHEpIhOB0n3rcIioftsaM8smXvslcK434uEHUOiwIFfI+JGWZj/6UezfhIyJmjt8hkja3WCwtTw2Ga7ehtL8ZhLH" +
"AxeGpEyk3iJEC0IYm/IRjJdemTCA0yN7jYygc/7nWhZ/99NLnrXmwQ5xE3QT4NsCU5iXuRtTwtxfWueIkMr1uZ5qW8B4K+j25gjc" +
"omp6ZhI0ziMcdzSc8qm9heM9ZxDTZOmh4xsg2tREanoz1NAs85oQvYaWQdGV9XIyXA+1wSiAOlkI1wC9XI+J201uTy6cXWVSEFs/" +
"wYJNyBmx4wgLb2JOR+i5B3UIzWSuQ/Oe5K67ULL6/7taW04PP9Ca+BYmysOy5pENvc3FLtETejSwzQ5iu0AzjrzkB9sF+KeX3EtX" +
"I5GnWloGpZsM1yyB9+bifLEwYrsgDuUrZAmJ6gHIrl2QK8NPBTTr/xM1leNZEME3k9lnG8VIQzISPhCa4lY23JgSMdlbCc1d0sA6" +
"aWT9JnE2r3ctOxMq6UHZ29B12Wg9B8zzNWnOcLPlSDzzIIsLn2hdTqz+Yi33hl3JZL7wW3mrSBF13kEypIggme2x4xGEGasDWWoz" +
"k55ulPHE+JhWGJKOSN10uCq+NscntUdM2hOla8bIHoajdwsoc5dcZc1RIb4zW6vIaoXNEJC1fuhPPuwh9AnX7F4CQfpxSHdS8HHu" +
"mvcWvVkek6Fqvvfj+HjOOOTmGqGxpw+ia77krzCA7b/7tTKqj6zTk/Ks57/VVmO713lX9X5XRV3VWRYksN5pB1GTOMNhEdo0qXeq" +
"39m/9NHPdbGwxVAToDzwGXvn9Hnas/ZGXdBcwwlver/3gonTXSu0aCYTzOItRtwCP/eD1nWF3OeMJ62ptJA2VsrbnfX4EL2AnnTW" +
"TJoUJJ0dbB0ON3fe11Jc2ei9BgBTrRR87kPr2eq/3lv053m36GPn/v3x48d/f2yZP/zch62raoWsU93kxTs0042/v4adcsD+X2JS" +
"fdF0mawn+gLZ89HszTHOMzUFDSl7lRiinqn9KeK+BPB7BC05cQKRAYr72h90ZRFDuBCWfoDaraYXIt4BDd2OZvuQ1OLWlAF/cEkT" +
"QFUJLF6X3h2DNzjgz1zGG/BZTDDEPQ2bVQHy6SHu9RbkjpBHsBvl0WS1UMWhwoCeN6S3pY8MTxNkU7d1bop1BsgwXasUCqwB+3Xv" +
"wZ6EE3ydresncPUaEMx3miuPyssBWqkxPg5kaIlG0izpbqXJItt/BX+6IXGUJlExurqNU2W0tZHgiigKsqXsmxiTE/WSBNK0QPW2" +
"TsMrfBVV+okusaFNJmJmD1PBuoyM+AtXoP4Xgg0fmM+yyN/BQh3ASjegFJSMFQcKyDB9WNioiArKAra2w5N9oxJFIyLRUHcMph62" +
"1rOaDXbdiUn1DlcXHHWlFgDrHS5xgl8fLiY7Sv/+cbh1kIeKBMx/HO7x0uRod3HSf9juT8p2Tt+guKoX8W2Y0D8Ek1vPiwWZVf/n" +
"ZUsQgNovJ6Ez9u8u5v5dXGQMkP70fqxUnMYfeovaI37y4a+tVGSr/iu08psb0J8BXuvpeW3ylF8YbndRa+vTCfsUxBYhyxZZUwku" +
"X8XAmiJdn2D/r2c5uybeahxiV57oJYLr3Q7XQTdywSLR0McP4Q3Fp4nSjHo2AHCW0kRrq9ZLGqYy7u8t9uONL4VAu2PANzezsRNA" +
"WBVzumHylDHiOqBfDtOrlVopGt5Tz2MxwO0aHtmEUqlzmH33L7F2dz9O8nKAdxwxhtunNqxuzU3QpikK5Aqc+hsBe38lKFMbtfUe" +
"AerZmi8ylUyYclriXU/5SkP9bMOVaQaUfAfTXhWn5kOkytyXIe7MM/hmI+EtddVSUYxZuhEOEPUNCjQCSdqoQbvPtaY1cGieJuCw" +
"FjMpIL26tQkQLxM++goyTCa+cBcdb0vgLph2aqA2m2u6zv08/SUs0LvfrEnW3DrUjAu0pb3Qe/ntcV5KNcSAO10RHFubAVYiahK2" +
"Ilqe3UwMoDERmWziSM3R9psJjNelCzuWpe2wNgMOuBEBWqvF9w9AjlzkfCuK+DjU+4bSQ3aM5mow6ptwD0cwylOd86PdRUetqzyQ" +
"f123KaHjrZ2vaWu7id4b6LEHuh5lBo5SesKe4lxc60GnF0/FkV6nB+U6OBwB1D+ypzmtzebrhg8iqRVhv5qaVLU2CwoL9Zzx1CHC" +
"UvhrGWe5HzW+AW20ck7hKCH3ULgnAWZaC+xdxF9fEBwYA/99otU+WxFsfA8/w9W+bG+AGY0xug7meA663Y+LuI4o4YcavuC+mWhT" +
"ymCbccTbdxM6u4NODNfS5ryYQsxaTMSzVvjQU8Qf1xDwenuoKaqRNizMOosyEko6WieSulAcJmGChemdRohxedzyxWQ0jEWUpvCW" +
"GIQjiniUH7NYE6mpoasu9GYu8tgCaf0Y//I2WOouAuZ94LCnMJm+xKDaaphKz3qCwxvrVl60e7c4ZPlp7v6wlCWmywiV9MaC2ue2" +
"TPF3nwk5UsIGKVExp31VO+m1ouPea0XHvdc8vr4/++0u6lF8rVai0B359zID+qE/+TBvnP3DrD738cbZP3685r3ljbLHhLwbTsTK" +
"u97XNAHiMGPB7skgHbYT2zuJaPCHfvP+oR/n/aE384c24G3qfY1twe7avP6hH2f/EFp9LkzteXMvUfETiNSEgZnCZ2vx4d9QtQnb" +
"vYs+MqCqL5m1WzGslP4y/RR2AGCSUbktFTABLhJQeHpGSGc9LYxvV2PIv8WUReDlfTx5CpuGtB5qKYGffkjaBtqOwO4vhF0r6eF/" +
"TLweZWgHAOMms+7xOoxFxSk7jFFzVLJ9nYkfqcdwBLBN6m6Ua3sIXgvuZmexaazhkJNo4YeTkvzcJeJwsT7mfKKRxkOgopvg+3+g" +
"9HYQw1xF29RYNVFAuZaafIXyXg4MXYTFCYHPFqIwtYEYjGAbPcgYT3I1ArwSIeBUZPtP5iCGKA0324VwszbwOcrweYYTAzmv0R3M" +
"wFoiLXa1niqBBozB+l0rCt8z71CqHyGta0VKnE4EIXJx+nfw1lytIDEjfrl8RUW+wPM7usf7qfe6mIDCG+nkw9If72EiK9GauYSv" +
"Nb+GNXgTgxT2013dKBX9drZp6SNj/lnz3rGYG+nyH4eafr9Ozh0o9jQUlZ4Frt+iWO5bTa0T7aF23cSgGfUF2qy3h7zqBS3yju1o" +
"hVWLQi9DD7tac/lQcG3g+XYZCf8UWpQmT5er8OlyzWNgJlvqqhUKMBctTpftDp5RQt5EAZczNa0ZLP1wvSIGStoGaHyLaOqH/uTD" +
"NGEUXDMtddMXH1zzfpy75r1Fb5bHOF2pQpZooerQOIR+H9JcQCZEP/Tnr1zTm72PnXv23DVBmY51+QgFXHunZUiv1xPAz4ZyOxg2" +
"21IoDCL2NCGdvPTxujY6OPcqaxcg2B5WeNL0hJwxe72Bsl3yF0TpQykRz4c5HNLhOpTaSO1wL2GuZWmdXxouDlTCkOQPRH3MiN/x" +
"XXXregkYeJfQr9TD6RB2MUvyDnO/DVbIwy5/PTIuagI1lOpDKk1UDcWwNIO/xBJWt46HQle6uuY9CrY2JG9IW0FwQZ2kpED3mRiZ" +
"KfLzPtcFlqUwUxb6Vj/0Jx/mSjQb18x1CJN+cM37ce6a9xa9ealCs6sGJYjhWquFuzX3E4mLRWr0Q3/+yjW92fvYuWfPXaO4Kgp7" +
"cr2k0BeEoHowkB8usS+vLIGJdYeqVt60M/Tc39Oa0wgN9f8STb3FnbKlgxKklZYj48bod5nZU9i7EuTId2PKODUZQtnu+9laEKRJ" +
"fBiASmReUNrA+ANPixTsYmFOBKSHl6U1ntFVJH2XHqIEmC0lTeYMcePjQLQi/igFq5zRI90zqIRSgHrzaN0hH4CrC4bS5exT6Dcf" +
"LXNyiF5ogJ71absP8F8zm1NkLzscMkbGcRKj54MWOMVySJBuZUdSqalrizVPAWWFi+4tpalHtjqnc8XUBcNNDq+ooPAIvqlSmizI" +
"P0QLLtJiBRy//UlJUe6SAOtQkML1pfJRHfR+ARa0s2g+zzqM7HHC95Wh0nNo8CcxmO0QzY9AwF9WSnxA8PvGlE7WzoFTlhEyWI4B" +
"nYuS2lT6/6o7n5AmwziOP3vFVWhvNWY0CssO0R+sVChQikWgQgVeIiMz9OAxGiFIQmEgUpMMFh0kA5nVIZhYBB0qCgUpqOxYty7R" +
"RRZkU99tPT2f74LOHTx4GTvs3fv8+f3/8/0lTltz8mFPszW9TxtS1izs6rnrvjs9H6qFMqpZYQ51eo/ABRFJO46K7+KIjiDCa4cy" +
"X6xp5IcnYNnjpBCakM1tLRm3593QcR0PvsFKaObokrD1kkrI2znAqxuILBS4oBR+3A78kI94iwn0RRIVkOB6huHE/RhRo2i6GZji" +
"thJKeAnnMCNfoJMAmbFj6MELMPYw930Rg/IzR9yJodjEXfQ7h8zPH7DmteNeLwmevvEUFbnCyN6AGiDNTspiuhaVV1OpgQak3VAv" +
"zU8B0pL0z8JBHropEIGp2ukt5+GxlzKYxkSQuwr7VMBeET6cg+ZcpRpUb0ec/IYQECxe5RI+7JIyMJpNU5AlJNC9IlKoE/PXU+VL" +
"QewwS5I8h4alz9WsQRSv0xxfpjqbNCupEcR7RMPFxv8uxy4IkwcTbx4nynzDbKwTRGxRU7+UrOljKWm2N8RwP1sERE7IorblJlUh" +
"TOCxtEvYRRR+AKHl4mq2Ve30v6UfVcOx+mIFGBWokAo5XQ6xlhNcs5koQPio8HZe2grBp/YNOiHtMVXZ+BB/BY7ApseDyWqhr5Xq" +
"Ocx6BMcD0lwl6RNAAAEXFVQCspaHepQ7OY9c8nSbeRVclw5RBQFYjGE1TSJeipcmtvv11vxy9B7qUy9PXFO558iHH46NuuemOp+H" +
"84ecLMW86ICde+QQThEw2WnNJ3o4v6srf8WwPf1u1Tedote88v3ApDuOxjv9190Geqe7YmccscDe7y439KlEYqvAaAacMJjNuP8/" +
"+7X1iaPXbXs+xG7NWTvpjYwIveeaNXtxBA7OZrY4Bv0xEXbvCflO3pW1UVbzv3DsrDLNYPhH0f5VA7zprjC00RGkl+UKVwaI2+9e" +
"rLfeK5C+QxHCZMecGfp7/tm0DnyG8Y+b1aC3+kZMv0zcX+svj0WXq6r+AJ+FbUc"
};
/* ---------- cheat sheet PDF ----------
A tiny PDF writer for the cheat sheet booklet, so the sheet works without any outside library.
The text is set in the PDF standard fonts Helvetica (F1) and Helvetica-Bold (F2), which need
no embedding. Names (the character, talents, actions, conditions) and the cover are set in
the capitals font F3, which is embedded (CAPS_FONT in core/05b-capitals-font.js).
Pages are laid out as A5 and then imposed two per A4 landscape side in booklet order:
print double-sided (flip on short edge), fold in the middle. */
var PDF = {
fonts: { F1: "Helvetica", F2: "Helvetica-Bold" } /* the standard fonts; F3 is CAPS_FONT */,
/* Glyph widths (1/1000 em) for WinAnsi codes 32..255. */
widths: {
F1: [
278, 278, 355, 556, 556, 889, 667, 191, 333, 333, 389, 584, 278, 333, 278, 278, 556, 556, 556, 556, 556,
556, 556, 556, 556, 556, 278, 278, 584, 584, 584, 556, 1015, 667, 667, 722, 722, 667, 611, 778, 722,
278, 500, 667, 556, 833, 722, 778, 667, 778, 722, 667, 611, 722, 667, 944, 667, 667, 611, 278, 278, 278,
469, 556, 333, 556, 556, 500, 556, 556, 278, 556, 556, 222, 222, 500, 222, 833, 556, 556, 556, 556, 333,
500, 278, 556, 500, 722, 500, 500, 500, 334, 260, 334, 584, 350, 556, 350, 222, 556, 333, 1000, 556,
556, 333, 1000, 667, 333, 1000, 350, 611, 350, 350, 222, 222, 333, 333, 350, 556, 1000, 333, 1000, 500,
333, 944, 350, 500, 667, 278, 333, 556, 556, 556, 556, 260, 556, 333, 737, 370, 556, 584, 333, 737, 333,
400, 584, 333, 333, 333, 556, 537, 278, 333, 333, 365, 556, 834, 834, 834, 611, 667, 667, 667, 667, 667,
667, 1000, 722, 667, 667, 667, 667, 278, 278, 278, 278, 722, 722, 778, 778, 778, 778, 778, 584, 778,
722, 722, 722, 722, 667, 667, 611, 556, 556, 556, 556, 556, 556, 889, 500, 556, 556, 556, 556, 278, 278,
278, 278, 556, 556, 556, 556, 556, 556, 556, 584, 611, 556, 556, 556, 556, 500, 556, 500
],
F2: [
278, 333, 474, 556, 556, 889, 722, 238, 333, 333, 389, 584, 278, 333, 278, 278, 556, 556, 556, 556, 556,
556, 556, 556, 556, 556, 333, 333, 584, 584, 584, 611, 975, 722, 722, 722, 722, 667, 611, 778, 722, 278,
556, 722, 611, 833, 722, 778, 667, 778, 722, 667, 611, 722, 667, 944, 667, 667, 611, 333, 278, 333, 584,
556, 333, 556, 611, 556, 611, 556, 333, 611, 611, 278, 278, 556, 278, 889, 611, 611, 611, 611, 389, 556,
333, 611, 556, 778, 556, 556, 500, 389, 280, 389, 584, 350, 556, 350, 278, 556, 500, 1000, 556, 556,
333, 1000, 667, 333, 1000, 350, 611, 350, 350, 278, 278, 500, 500, 350, 556, 1000, 333, 1000, 556, 333,
944, 350, 500, 667, 278, 333, 556, 556, 556, 556, 280, 556, 333, 737, 370, 556, 584, 333, 737, 333, 400,
584, 333, 333, 333, 611, 556, 278, 333, 333, 365, 556, 834, 834, 834, 611, 722, 722, 722, 722, 722, 722,
1000, 722, 667, 667, 667, 667, 278, 278, 278, 278, 722, 722, 778, 778, 778, 778, 778, 584, 778, 722,
722, 722, 722, 667, 667, 611, 556, 556, 556, 556, 556, 556, 889, 556, 556, 556, 556, 556, 278, 278, 278,
278, 611, 611, 611, 611, 611, 611, 611, 584, 611, 611, 611, 611, 611, 556, 611, 556
]
},
page: { w: 419.53, h: 595.28 } /* A5 portrait, points */,
sheet: { w: 841.89, h: 595.28 } /* A4 landscape, points */,
margin: { top: 40, right: 36, bottom: 44, left: 36 },
colors: {
red: "0.549 0.067 0.067",
ink: "0.2 0.2 0.2",
muted: "0.45 0.45 0.45",
meta: "0.2 0.2 0.2",
rule: "0.82 0.78 0.74",
paper: "0.988 0.98 0.961"
}
};
PDF.widths.F3 = CAPS_FONT.widths;
/* Height of a capital letter of the capitals font, as a part of the font size. */
var CAPS_HEIGHT = CAPS_FONT.capHeight / 1000;
/* Unicode code points outside Latin-1 that WinAnsi still has (0x80-0x9F). */
var WINANSI_EXTRA = {
8364: 128,
8218: 130,
402: 131,
8222: 132,
8230: 133,
8224: 134,
8225: 135,
710: 136,
8240: 137,
352: 138,
8249: 139,
338: 140,
381: 142,
8216: 145,
8217: 146,
8220: 147,
8221: 148,
8226: 149,
8211: 150,
8212: 151,
732: 152,
8482: 153,
353: 154,
8250: 155,
339: 156,
382: 158,
376: 159
};
var PDF_FALLBACK = {
8722: "-",
8201: " ",
8202: " ",
8239: " ",
8594: "->",
8592: "<-",
8804: "<=",
8805: ">=",
8627: "-",
10003: "x",
8242: "'",
8243: '"'
};
/* Text -> array of WinAnsi byte codes. */
function pdfCodes(str) {
var out = [];
String(str)
.split("")
.forEach(function (ch) {
var c = ch.charCodeAt(0);
if (c === 160) out.push(32);
else if (c >= 32 && c <= 126) out.push(c);
else if (c >= 161 && c <= 255) out.push(c);
else if (WINANSI_EXTRA[c]) out.push(WINANSI_EXTRA[c]);
else if (PDF_FALLBACK[c])
PDF_FALLBACK[c].split("").forEach(function (f) {
out.push(f.charCodeAt(0));
});
else if (c >= 32) out.push(63);
});
return out;
}
function pdfWidth(str, font, size) {
var tbl = PDF.widths[font],
total = 0;
pdfCodes(str).forEach(function (c) {
total += tbl[c - 32] || 500;
});
return (total * size) / 1000;
}
/* A PDF string literal, ASCII only (non-ASCII bytes as octal escapes). */
function pdfString(str) {
return (
"(" +
pdfCodes(str)
.map(function (c) {
if (c === 40 || c === 41 || c === 92) return "\\" + String.fromCharCode(c);
if (c < 32 || c > 126) return "\\" + ("00" + c.toString(8)).slice(-3);
return String.fromCharCode(c);
})
.join("") +
")"
);
}
function pdfNum(n) {
return round2(n).toString();
}
/* The largest size up to size at which str is no wider than maxW, but not under min. */
function pdfFitSize(str, font, size, maxW, min) {
var w = pdfWidth(str, font, size);
return w <= maxW ? size : Math.max(min, Math.floor(((size * maxW) / w) * 10) / 10);
}
/* The paper tint that every page of the booklet starts with. */
function pdfPaper() {
return PDF.colors.paper + " rg 0 0 " + pdfNum(PDF.page.w) + " " + pdfNum(PDF.page.h) + " re f";
}
/* Lays out a document of talents and rules sections onto A5 pages; each page is a list of
content-stream operators. firstPageLift raises the bottom of the first page by that many
points, to end it earlier. */
function CheatLayout(firstPageLift) {
var P = PDF.page,
M = PDF.margin,
pages = [],
labels = [] /* per page: the section it belongs to, for the footer ("" for the talents) */,
section = "",
ops = null,
y = 0,
talentAbove = false /* a talent has been drawn on the current page */,
width = P.w - M.left - M.right;
/* The lowest line of a page: the bottom margin, raised on page one to balance a sheet of two
pages, and raised on the pages of a rules section to spread its entries evenly. */
var sectionLift = 0;
function bottom() {
return M.bottom + (pages.length === 1 ? firstPageLift || 0 : 0) + sectionLift;
}
function newPage() {
ops = [];
pages.push(ops);
labels.push(section);
y = P.h - M.top;
talentAbove = false;
}
function text(x, yy, str, font, size, color) {
ops.push(
color +
" rg BT /" +
font +
" " +
pdfNum(size) +
" Tf " +
pdfNum(x) +
" " +
pdfNum(yy) +
" Td " +
pdfString(str) +
" Tj ET"
);
}
function rule(yy, color, lw) {
ops.push(
color +
" RG " +
pdfNum(lw) +
" w " +
pdfNum(M.left) +
" " +
pdfNum(yy) +
" m " +
pdfNum(P.w - M.right) +
" " +
pdfNum(yy) +
" l S"
);
}
/* Break runs [{text, font}] into lines no wider than maxW; a line is [{x, text, font}]. */
function wrap(runs, size, maxW) {
var words = [];
runs.forEach(function (r) {
String(r.text)
.split(/\s+/)
.filter(Boolean)
.forEach(function (wd) {
words.push({ t: wd, f: r.font });
});
});
var lines = [],
line = [],
x = 0;
words.forEach(function (wd) {
var ww = pdfWidth(wd.t, wd.f, size),
sp = line.length ? pdfWidth(" ", wd.f, size) : 0;
if (line.length && x + sp + ww > maxW) {
lines.push(line);
line = [];
x = 0;
sp = 0;
}
var last = line[line.length - 1];
if (last && last.font === wd.f) {
last.text += " " + wd.t;
x += sp + ww;
} else {
line.push({ x: x + sp, text: wd.t, font: wd.f });
x += sp + ww;
}
});
if (line.length) lines.push(line);
return lines;
}
function need(h) {
if (y - h < bottom()) newPage();
}
function paragraph(runs, size, lead, indent, color) {
wrap(runs, size, width - indent).forEach(function (ln) {
need(lead);
y -= lead;
ln.forEach(function (seg) {
text(M.left + indent + seg.x, y, seg.text, seg.font, size, color || PDF.colors.ink);
});
});
}
/* A block of an entry's text: { type: "list", items } or a paragraph { label, text, sep }; the
label is bold and ends with sep ("." unless given). A block is measured and drawn with one
of two sets of measures: BODY for a talent's text, SMALL for the rules sections, which hold
many short entries. blockHeight() and block() must get the same set, as an entry's height is
measured before it is drawn. */
var BODY = { size: 9, lead: 12, listIndent: 12, bullet: 3, afterList: 7, after: 7 },
SMALL = { size: 8.5, lead: 10.5, listIndent: 10, bullet: 2.5, afterList: 2.5, after: 2.5 };
function blockRuns(b) {
return (b.label ? [{ text: b.label + (b.sep || "."), font: "F2" }] : []).concat([
{ text: b.text, font: "F1" }
]);
}
/* A weapon form: its name in bold, then a line per field ("Properties: Light, Thrown"). */
function fieldRuns(r) {
return [
{ text: r.label + ":", font: "F2" },
{ text: r.value, font: "F1" }
];
}
/* A picked option (a metamagic option or rune): its name in bold with its details beside it,
then its rules text. */
function subRuns(b) {
return [{ text: b.name, font: "F2" }].concat(b.meta ? [{ text: " ·  " + b.meta, font: "F1" }] : []);
}
/* A table { head, rows }: columns as wide as their longest cell, narrowed together when the
table is wider than the page; a cell's text wraps within its column. The head is bold over a
darker rule, the rows have thin rules between them. */
var TABLE = { pad: 4, minCol: 34, rule: 0.4, gap: 2, sizeLess: 0.5 };
/* A picked option (Metamagic, Rune) stands this far in from its talent's text; inset is the
indent of the blocks being measured or drawn. */
var SUB_INSET = 10,
inset = 0;
/* Column widths that fit maxW: each column gets at least its longest word; the rest of the width
goes to the columns by how much more their longest cell needs, so short columns stay on one
line and only the long ones wrap. */
function fitColumns(natural, rows, size, head, maxW) {
if (sum(natural) <= maxW) return natural;
var least = natural.map(function (w, c) {
return Math.min(
w,
Math.max.apply(
null,
rows.map(function (r, ri) {
return Math.max.apply(
null,
String(r[c] || "")
.split(/\s+/)
.map(function (word) {
return pdfWidth(word, ri === 0 && head ? "F2" : "F1", size);
})
);
})
) +
2 * TABLE.pad
);
});
var floor = sum(least);
if (floor >= maxW)
return least.map(function (w) {
return (w * maxW) / floor;
});
var more = natural.map(function (w, c) {
return w - least[c];
}),
want = sum(more);
return least.map(function (w, c) {
return w + ((maxW - floor) * more[c]) / want;
});
}
function tableLayout(b, m) {
var size = m.size - TABLE.sizeLess,
rows = (b.head.length ? [b.head] : []).concat(b.rows),
n = Math.max.apply(
null,
rows.map(function (r) {
return r.length;
})
),
widths = [];
for (var c = 0; c < n; c++)
widths.push(
Math.max(
TABLE.minCol,
Math.max.apply(
null,
rows.map(function (r, ri) {
return pdfWidth(r[c] || "", ri === 0 && b.head.length ? "F2" : "F1", size);
})
) +
2 * TABLE.pad
)
);
widths = fitColumns(widths, rows, size, b.head.length > 0, width - inset);
var lines = rows.map(function (r, ri) {
var font = ri === 0 && b.head.length ? "F2" : "F1";
return widths.map(function (w, c) {
return wrap([{ text: r[c] || "", font: font }], size, w - 2 * TABLE.pad);
});
});
return {
size: size,
lead: m.lead - 1,
widths: widths,
width: sum(widths),
cells: lines,
head: !!b.head.length,
heights: lines.map(function (cells) {
return (
Math.max.apply(
null,
cells.map(function (l) {
return Math.max(1, l.length);
})
) *
(m.lead - 1) +
2 * TABLE.gap
);
})
};
}
function hline(x1, x2, yy, color, lw) {
ops.push(
color + " RG " + pdfNum(lw) + " w " + pdfNum(x1) + " " + pdfNum(yy) + " m " + pdfNum(x2) + " " + pdfNum(yy) + " l S"
);
}
function blockHeight(b, m) {
if (b.type === "fields")
return (
m.lead +
b.rows.reduce(function (h, r) {
return h + wrap(fieldRuns(r), m.size, width - inset).length * m.lead;
}, 0) +
m.after
);
if (b.type === "table") return sum(tableLayout(b, m).heights) + m.after;
if (b.type === "sub") {
inset += SUB_INSET;
var hs =
wrap(subRuns(b), m.size, width - inset).length * m.lead +
b.blocks.reduce(function (h, x) {
return h + blockHeight(x, m);
}, 0) +
(b.blocks.length ? 0 : m.after);
inset -= SUB_INSET;
return hs;
}
if (b.type === "list")
return (
b.items.reduce(function (h, it) {
var lines = wrap([{ text: it, font: "F1" }], m.size, width - inset - m.listIndent);
return h + lines.length * m.lead;
}, 0) + m.afterList
);
return wrap(blockRuns(b), m.size, width - inset).length * m.lead + m.after;
}
function block(b, m) {
if (b.type === "fields") {
need(m.lead * Math.min(2, 1 + b.rows.length));
paragraph([{ text: b.title, font: "F2" }], m.size, m.lead, inset);
b.rows.forEach(function (r) {
paragraph(fieldRuns(r), m.size, m.lead, inset);
});
y -= m.after;
return;
}
if (b.type === "table") {
var L = tableLayout(b, m),
x0 = M.left + inset;
L.cells.forEach(function (cells, ri) {
var h = L.heights[ri];
/* the head stays with the first row */
need(h + (ri === 0 && L.head && L.heights[1] ? L.heights[1] : 0));
var top = y,
x = x0;
cells.forEach(function (lines, c) {
lines.forEach(function (ln, li) {
ln.forEach(function (seg) {
text(
x + TABLE.pad + seg.x,
top - TABLE.gap - (li + 1) * L.lead + 2,
seg.text,
seg.font,
L.size,
PDF.colors.ink
);
});
});
x += L.widths[c];
});
y = top - h;
var last = ri === L.cells.length - 1;
if (!last || ri === 0)
hline(x0, x0 + L.width, y, ri === 0 && L.head ? PDF.colors.muted : PDF.colors.rule, TABLE.rule);
});
y -= m.after;
return;
}
if (b.type === "sub") {
inset += SUB_INSET;
var headLines = wrap(subRuns(b), m.size, width - inset).length;
need(headLines * m.lead + (b.blocks.length ? Math.min(blockHeight(b.blocks[0], m), 2 * m.lead) : 0));
paragraph(subRuns(b), m.size, m.lead, inset);
b.blocks.forEach(function (x) {
block(x, m);
});
if (!b.blocks.length) y -= m.after;
inset -= SUB_INSET;
return;
}
if (b.type === "list") {
b.items.forEach(function (it) {
need(m.lead);
var y0 = y;
paragraph([{ text: it, font: "F1" }], m.size, m.lead, inset + m.listIndent);
text(M.left + inset + m.bullet, y0 - m.lead, "•", "F1", m.size, PDF.colors.red);
});
y -= m.afterList;
return;
}
paragraph(blockRuns(b), m.size, m.lead, inset);
y -= m.after;
}
/* The page's first line of text sits this far under the top margin: the character's name, a
section's title, and the first name on a page that starts with a talent or an entry. */
var FIRST_LINE = 18;
/* The first page's heading: the character's name and details over a red rule, then the label
of the talents when there are any. */
var headerOnly = false; /* nothing but the heading has been drawn yet */
this.header = function (title, subtitle, hasTalents) {
newPage();
/* a long name is set smaller; a very long one also runs over more than one line */
var size = pdfFitSize(title, "F3", 19, width, 13);
wrap([{ text: title, font: "F3" }], size, width).forEach(function (ln, i) {
y -= i ? size + 3 : FIRST_LINE;
text(M.left, y, ln[0].text, "F3", size, PDF.colors.red);
});
/* subtitle: a line or a list of lines (the details, then Hit Points and Stamina); a long one
wraps */
var first = true;
[].concat(subtitle || []).forEach(function (line) {
wrap([{ text: line, font: "F1" }], 8.5, width).forEach(function (ln) {
y -= first ? 14 : 11;
first = false;
text(M.left, y, ln[0].text, "F1", 8.5, PDF.colors.ink);
});
});
y -= 8;
rule(y, PDF.colors.red, 1);
headerOnly = !hasTalents;
if (!hasTalents) return;
/* in the capitals font and the red of the titles of the rules sections, but smaller: it is
a label under the character's name, not a page title */
y -= 22;
text(M.left, y, "Talents", "F3", 13, PDF.colors.red);
y -= 1;
};
/* A talent sits in the middle between the rule above it and the rule below it: edge is both the
space from the rule above to the top of the name's capitals and the space from the baseline
of the last line to the rule below. head is the space between the heading and the text. */
var TALENT = { size: 11.5, lead: 14.5, edge: 16, head: 8, meta: 11 };
this.talent = function (tal) {
var name = wrap([{ text: tal.name, font: "F3" }], TALENT.size, width),
capitals = TALENT.size * CAPS_HEIGHT,
headH =
TALENT.edge +
capitals +
(name.length - 1) * TALENT.lead +
(tal.meta ? TALENT.meta : 0) +
TALENT.head +
(tal.blocks.length ? Math.min(blockHeight(tal.blocks[0], BODY), 40) : 0);
if (y - headH < bottom()) newPage();
/* a rule only between two talents, so none ends a page */
if (talentAbove) rule(y, PDF.colors.rule, 0.5);
/* the first talent of a later page starts level with the character's name on page one */
y -= talentAbove || pages.length === 1 ? TALENT.edge + capitals : FIRST_LINE;
name.forEach(function (ln, i) {
if (i) y -= TALENT.lead;
text(M.left, y, ln[0].text, "F3", TALENT.size, PDF.colors.red);
});
if (tal.meta) paragraph([{ text: tal.meta, font: "F1" }], 8.5, TALENT.meta, 0, PDF.colors.meta);
y -= TALENT.head;
tal.blocks.forEach(function (b, i) {
/* a formula (keep) is never alone at the top of a page: the paragraph before it moves on
with it, unless the two would fill most of a page */
var h = blockHeight(b, BODY),
all = h;
for (var j = i + 1; j < tal.blocks.length && tal.blocks[j].keep; j++) all += blockHeight(tal.blocks[j], BODY);
/* a label over picked options (keepNext) stays with the start of the first one */
if (b.keepNext && tal.blocks[i + 1]) all += Math.min(blockHeight(tal.blocks[i + 1], BODY), 3 * BODY.lead);
if (all > h && all < 0.5 * (P.h - M.top - M.bottom)) need(all);
block(b, BODY);
});
/* the last block has already added the space that follows a block */
y -= TALENT.edge - (tal.blocks.length ? BODY.after : 0);
talentAbove = true;
};
/* A rules section (Encounter Actions, Conditions): it starts a page with its title, then one
short entry after the other: the name in capitals with its details beside it, and the text
under them. sec = {title, entries: [{name, meta, blocks}]}. */
var ENTRY = { size: 9.5, lead: 12, above: 5.5, metaSize: 7.5, metaGap: 7, head: 1.5 },
/* A section whose last page would hold only a few lines (lastPage: that share of a page or
less) is set again. Usually its pages are made equally full, so no page looks forgotten.
When a page less means a sheet of paper less (see layoutCheat), the entries get less space
above them instead, step by step down to tightest, until those lines fit on the page before. */
SQUEEZE = { lastPage: 0.2, balanceBelow: 0.6, step: 0.5, tightest: 3, balanceStep: 6 },
squeeze = 0;
function entry(e) {
var first = e.blocks.length ? Math.min(blockHeight(e.blocks[0], SMALL), 2 * SMALL.lead + SMALL.after) : 0,
above = ENTRY.above - squeeze;
/* a name is never the last thing on a page */
need(above + ENTRY.lead + ENTRY.head + first);
y -= y === P.h - M.top ? FIRST_LINE : above + ENTRY.lead;
text(M.left, y, e.name, "F3", ENTRY.size, PDF.colors.red);
if (e.meta) {
var x = pdfWidth(e.name, "F3", ENTRY.size) + ENTRY.metaGap;
if (x + pdfWidth(e.meta, "F1", ENTRY.metaSize) > width) {
x = 0;
y -= SMALL.lead;
}
text(M.left + x, y, e.meta, "F1", ENTRY.metaSize, PDF.colors.muted);
}
y -= ENTRY.head;
e.blocks.forEach(function (b) {
block(b, SMALL);
});
}
this.section = function (sec, savePaper) {
section = sec.title;
/* a section starts a page, except the first one of a sheet without talents, which follows
the heading */
if (headerOnly) {
labels[labels.length - 1] = section;
y -= 12;
} else newPage();
headerOnly = false;
y -= FIRST_LINE;
text(M.left, y, sec.title, "F3", 16, PDF.colors.red);
y -= 8;
rule(y, PDF.colors.red, 1);
y -= 2;
/* where the entries start, to set them again when the last page comes out nearly empty */
var start = { pages: pages.length, ops: ops.length, y: y },
room = P.h - M.top - M.bottom,
/* sets the entries with that much less space above each and that much less room at the
foot of each page; true when the last page is nearly empty */
lastFill = 1,
setEntries = function (less, lift) {
squeeze = less;
sectionLift = lift;
pages.length = labels.length = start.pages;
ops = pages[start.pages - 1];
ops.length = start.ops;
y = start.y;
sec.entries.forEach(entry);
lastFill = pages.length > start.pages ? (P.h - M.top - y) / room : 1;
return lastFill <= SQUEEZE.lastPage;
},
less = 0,
nearlyEmpty = setEntries(0, 0);
while (savePaper && nearlyEmpty && ENTRY.above - less - SQUEEZE.step >= SQUEEZE.tightest) {
less += SQUEEZE.step;
nearlyEmpty = setEntries(less, 0);
}
/* a last page less than balanceBelow full looks forgotten too (more actions in the rules
made it 40 % full on 2026-12-27) */
if (nearlyEmpty || lastFill < SQUEEZE.balanceBelow) {
/* the same number of pages, equally full: what is free on the last page is shared out
among all of them, then taken back step by step if that needs one page more */
if (less) setEntries(0, 0);
var count = pages.length,
lift = Math.floor((y - M.bottom) / (count - start.pages + 1));
setEntries(0, lift);
while (pages.length > count && lift > 0) {
lift = Math.max(0, lift - SQUEEZE.balanceStep);
setEntries(0, lift);
}
}
squeeze = 0;
sectionLift = 0;
};
/* Number of A5 pages the content fills (before blank padding). */
this.used = function () {
return pages.length;
};
/* Points still free at the end of the last page. */
this.spaceLeft = function () {
return y - M.bottom;
};
/* Finishes the pages: paper tint and a footer with the character's name, the page's section
and, when there is more than one page, the page number. */
this.pages = function (footer) {
return pages.map(function (p, i) {
var label = [footer, labels[i], pages.length > 1 ? String(i + 1) : ""].filter(Boolean).join("  ·  ");
var foot =
PDF.colors.muted +
" rg BT /F1 7.5 Tf " +
pdfNum((P.w - pdfWidth(label, "F1", 7.5)) / 2) +
" 22 Td " +
pdfString(label) +
" Tj ET";
return [pdfPaper()].concat(p, [foot]).join("\n");
});
};
}
/* How many A5 slots the printout has: up to 2 pages fit on one side (print single-sided);
more become a booklet, whose page count must be a multiple of 4. */
function sheetPageCount(used) {
return used <= 2 ? 2 : Math.ceil(used / 4) * 4;
}
/* Pages per sheet side as [left page, right page]. One side for short sheets, else booklet order:
print double-sided (flip on short edge) and fold. */
function sheetSides(n) {
if (n <= 2) return [ [0, 1] ];
var sides = [];
for (var k = 0; k < n / 4; k++) {
sides.push([n - 1 - 2 * k, 2 * k]);
sides.push([2 * k + 1, n - 2 - 2 * k]);
}
return sides;
}
/* Lays the header, every talent and every rules section out on A5 pages. Two pages are printed
side by side on one sheet, so when the second would be mostly empty the first ends earlier and
both are about equally full. */
function layoutCheat(doc) {
function layout(firstPageLift, savePaper) {
var lay = new CheatLayout(firstPageLift);
lay.header(doc.title, doc.subtitle, doc.talents.length > 0);
doc.talents.forEach(function (t) {
lay.talent(t);
});
(doc.sections || []).forEach(function (sec) {
lay.section(sec, savePaper);
});
return lay;
}
var lay = layout(0, false),
sheets = function (l) {
return sheetPageCount(l.used() + (doc.cover ? 2 : 0));
};
if ((doc.sections || []).length) {
/* the entries of a section move closer only when that saves a sheet of paper */
var tight = layout(0, true);
return sheets(tight) < sheets(lay) ? tight : lay;
}
if (lay.used() !== 2) return lay;
var balanced = layout(lay.spaceLeft() / 2, false);
return balanced.used() === 2 ? balanced : lay;
}
/* How many pages the file to read on a screen has: the laid-out pages and the front cover. */
function cheatScreenPageCount(doc) {
return layoutCheat(doc).used() + (doc.cover ? 1 : 0);
}
/* How many A5 pages the sheet has before blank pages are added: the laid-out pages, and the
front and back cover when it has one. */
function cheatPageCount(doc) {
return layoutCheat(doc).used() + (doc.cover ? 2 : 0);
}
/* A page for the player's own notes: a title and ruled lines. A booklet's page count is a multiple
of four, and the pages left over are these instead of blank paper. */
function notesPage() {
var P = PDF.page,
M = PDF.margin,
top = P.h - M.top - 18,
ops = [
pdfPaper(),
PDF.colors.red + " rg BT /F3 16 Tf " + pdfNum(M.left) + " " + pdfNum(top) + " Td (Notes) Tj ET",
PDF.colors.red + " RG 1 w " + pdfNum(M.left) + " " + pdfNum(top - 8) + " m " + pdfNum(P.w - M.right) + " " + pdfNum(top - 8) + " l S",
PDF.colors.rule + " RG 0.5 w"
];
for (var y = top - 8 - 26; y > M.bottom + 10; y -= 22)
ops.push(pdfNum(M.left) + " " + pdfNum(y) + " m " + pdfNum(P.w - M.right) + " " + pdfNum(y) + " l S");
return ops.join("\n");
}
/* Every A5 page of the sheet in reading order, as content streams: the front cover, the laid-out
pages and, for printing (forPrint), pages up to a whole sheet (see sheetPageCount: Notes pages
in a booklet, a blank half on a single side) and the back cover. The file to read on a screen
has neither: a back cover has nothing to read. */
function cheatPages(doc, forPrint) {
var pages = layoutCheat(doc).pages(doc.footer),
total = forPrint ? sheetPageCount(pages.length + (doc.cover ? 2 : 0)) : 0;
if (doc.cover) pages.unshift(coverPage(doc.cover, false));
while (pages.length < total - (doc.cover ? 1 : 0)) pages.push(total > 2 ? notesPage() : pdfPaper());
if (doc.cover && forPrint) pages.push(coverPage(doc.cover, true));
return pages;
}
/* The capitals font as PDF objects (the font program, its descriptor, the font); returns the
font's object number. The program is stored deflated, which is how the PDF holds it too. */
function addCapsFont(add) {
var packed = CAPS_FONT.data,
program = atob(packed + "===".slice(0, (4 - (packed.length & 3)) & 3)),
name = "/LEGEND+" + CAPS_FONT.name,
file = add(
"<< /Length " + program.length + " /Filter /FlateDecode /Subtype /Type1C >>\nstream\n" + program + "\nendstream"
),
descriptor = add(
"<< /Type /FontDescriptor /FontName " +
name +
" /Flags 34 /FontBBox [" +
CAPS_FONT.bbox.join(" ") +
"] /ItalicAngle 0 /Ascent " +
CAPS_FONT.ascent +
" /Descent " +
CAPS_FONT.descent +
" /CapHeight " +
CAPS_FONT.capHeight +
" /StemV " +
CAPS_FONT.stemV +
" /FontFile3 " +
file +
" 0 R >>"
);
return add(
"<< /Type /Font /Subtype /Type1 /BaseFont " +
name +
" /FirstChar 32 /LastChar 255 /Widths [" +
CAPS_FONT.widths.join(" ") +
"] /Encoding << /Type /Encoding /Differences [32 /" +
CAPS_FONT.glyphs.join(" /") +
"] >> /FontDescriptor " +
descriptor +
" 0 R >>"
);
}
/* Builds the cheat sheet PDF. doc = {title, subtitle, footer, fileName, talents: [{name, meta, blocks}],
sections: [{title, entries: [{name, meta, blocks}]}], cover: {title, name} or null}.
forPrint: A4 sides with two A5 pages each in booklet order, to print and fold; otherwise one
A5 page per PDF page in reading order, to read on a screen. Returns Uint8Array. */
function buildCheatPdf(doc, forPrint) {
var pages = cheatPages(doc, forPrint),
page = PDF.page,
sheet = forPrint ? PDF.sheet : page,
dx = (sheet.w - 2 * page.w) / 2,
/* the A5 pages on each PDF page, left to right */
sides = forPrint
? sheetSides(pages.length)
: pages.map(function (p, i) {
return [i];
});
var objects = [],
fontIds = {};
function add(body) {
objects.push(body);
return objects.length;
}
add("<< /Type /Catalog /Pages 2 0 R >>");
add(null); /* page tree, filled in below */
Object.keys(PDF.fonts).forEach(function (k) {
fontIds[k] = add(
"<< /Type /Font /Subtype /Type1 /BaseFont /" + PDF.fonts[k] + " /Encoding /WinAnsiEncoding >>"
);
});
fontIds.F3 = addCapsFont(add);
var fontRes = Object.keys(fontIds)
.map(function (k) {
return "/" + k + " " + fontIds[k] + " 0 R";
})
.join(" ");
var kids = [];
sides.forEach(function (side) {
var stream = side
.map(function (pi, slot) {
return "q 1 0 0 1 " + pdfNum(forPrint ? dx + slot * page.w : 0) + " 0 cm\n" + pages[pi] + "\nQ";
})
.join("\n");
var cid = add("<< /Length " + stream.length + " >>\nstream\n" + stream + "\nendstream");
kids.push(
add(
"<< /Type /Page /Parent 2 0 R /MediaBox [0 0 " +
pdfNum(sheet.w) +
" " +
pdfNum(sheet.h) +
"] /Resources << /Font << " +
fontRes +
" >> >> /Contents " +
cid +
" 0 R >>"
)
);
});
objects[1] =
"<< /Type /Pages /Kids [" +
kids
.map(function (id) {
return id + " 0 R";
})
.join(" ") +
"] /Count " +
kids.length +
" >>";
var info = add(
"<< /Title " + pdfString(doc.fileName || doc.title + " - Cheat Sheet") + " /Producer (Legends Character Creator) >>"
);
/* the second line marks the file as holding binary data (the font program) */
var out = "%PDF-1.4\n%\u00e2\u00e3\u00cf\u00d3\n",
offsets = [];
objects.forEach(function (body, i) {
offsets.push(out.length);
out += i + 1 + " 0 obj\n" + body + "\nendobj\n";
});
var xref = out.length;
out +=
"xref\n0 " +
(objects.length + 1) +
"\n0000000000 65535 f \n" +
offsets
.map(function (o) {
return ("000000000" + o).slice(-10) + " 00000 n \n";
})
.join("");
out +=
"trailer\n<< /Size " +
(objects.length + 1) +
" /Root 1 0 R /Info " +
info +
" 0 R >>\nstartxref\n" +
xref +
"\n%" +
"%EOF"; /* written in two parts: the note may not contain two percent signs in a row */
var bytes = new Uint8Array(out.length);
for (var i = 0; i < out.length; i++) bytes[i] = out.charCodeAt(i) & 255;
return bytes;
}
/* ---------- cheat sheet cover ----------
The front and back cover of the booklet: line art drawn with PDF path operators from a few
formulas (frame lines, scrolls, leaves, diamonds). It uses one dark red on the paper tint
and no shading, so it prints the same in black and white.
Everything is measured in points on an A5 page (PDF.page), origin at the bottom left. */
var COVER = {
outer: 22 /* the outer double frame: this far from the page's edge */,
inner: 50 /* the inner double frame, which the corner ornaments interrupt */,
corner: 84 /* how far a corner ornament runs along each side of the inner frame */,
title: 25 /* size of the title's letters */,
name: 13 /* size of the character's name */
};
function coverPath(points, paint) {
return (
points
.map(function (p, i) {
return pdfNum(p[0]) + " " + pdfNum(p[1]) + (i ? " l" : " m");
})
.join(" ") +
" " +
paint
);
}
/* A scroll: a spiral that winds turns times around center (anticlockwise when turns is
positive) from the point end inward, its radius shrinking to tight times its start; the
outer end is the stem that joins it to a frame line or to another scroll. Returns points. */
function coverScroll(center, end, turns, tight) {
var dx = end[0] - center[0],
dy = end[1] - center[1],
r0 = Math.sqrt(dx * dx + dy * dy),
a0 = Math.atan2(dy, dx),
total = Math.abs(turns) * 2 * Math.PI,
steps = Math.ceil(Math.abs(turns) * 36),
points = [];
for (var i = 0; i <= steps; i++) {
var t = i / steps,
r = r0 * Math.pow(tight, t),
a = a0 + (turns < 0 ? -1 : 1) * total * t;
points.push([center[0] + r * Math.cos(a), center[1] + r * Math.sin(a)]);
}
return points;
}
/* A leaf: a pointed oval from base to tip, half as wide as width at its widest. Returns the
points of its outline. */
function coverLeaf(base, tip, width) {
var dx = tip[0] - base[0],
dy = tip[1] - base[1],
points = [],
side = function (sign) {
for (var i = 0; i <= 12; i++) {
var t = sign > 0 ? i / 12 : 1 - i / 12,
bulge = (sign * width * Math.sin(Math.PI * Math.pow(t, 0.7))) / 2;
points.push([base[0] + dx * t - (dy * bulge) / Math.sqrt(dx * dx + dy * dy), base[1] + dy * t + (dx * bulge) / Math.sqrt(dx * dx + dy * dy)]);
}
};
side(1);
side(-1);
return points;
}
function coverDiamond(x, y, w, h) {
return [
[x - w / 2, y],
[x, y + h / 2],
[x + w / 2, y],
[x, y - h / 2]
];
}
/* A round dot as a many-sided shape. */
function coverDot(x, y, r) {
var points = [];
for (var i = 0; i < 16; i++) points.push([x + r * Math.cos((i * Math.PI) / 8), y + r * Math.sin((i * Math.PI) / 8)]);
return points;
}
/* One corner ornament in its own measures: u runs along the frame's horizontal side and v along
its vertical side, both from the frame's corner into the page. Each shape is drawn twice, the
second time mirrored in the corner's diagonal, so the ornament is the same on both sides.
place(u, v) gives the point on the page. Returns operators. */
function coverCorner(place) {
var F = COVER.corner,
ops = [],
both = function (points, paint, lineWidth) {
[false, true].forEach(function (mirror) {
ops.push(
(lineWidth ? pdfNum(lineWidth) + " w " : "") +
coverPath(
points.map(function (p) {
return mirror ? place(p[1], p[0]) : place(p[0], p[1]);
}),
paint
)
);
});
};
/* the large scroll that ends the frame line */
var large = coverScroll([52, 15], [F, 0], 1.55, 0.07);
both(large, "S", 1.1);
both(coverDot(large[large.length - 1][0], large[large.length - 1][1], 1.7), "f");
/* a small scroll turning the other way, out of the large one towards the corner */
var small = coverScroll([24, 9], [39, 21], -1.3, 0.1);
both(small, "S", 0.9);
both(coverDot(small[small.length - 1][0], small[small.length - 1][1], 1.4), "f");
/* leaves: one along each side, one pair on the diagonal */
both(coverLeaf([62, 30], [80, 15], 7), "f");
both(coverLeaf([34, 30], [52, 44], 6.5), "f");
both(coverDot(F + 7, 0, 1.3), "f");
ops.push(coverPath(coverLeaf(place(12, 12), place(31, 31), 8), "f"));
ops.push(coverPath(coverDiamond(place(7, 7)[0], place(7, 7)[1], 5, 5), "f"));
return ops;
}
/* A small ornament for the middle of a page: a diamond between two short lines with a dot at
each end. */
function coverDivider(x, y, half) {
return [
coverPath(coverDiamond(x, y, 7, 7), "f"),
"0.7 w " + coverPath([ [x - half, y], [x - 8, y] ], "S"),
coverPath([ [x + 8, y], [x + half, y] ], "S"),
coverPath(coverDot(x - half - 3, y, 1.2), "f"),
coverPath(coverDot(x + half + 3, y, 1.2), "f")
];
}
/* Text in the capitals font, centred on x, with space added between its letters. */
function coverText(x, y, str, size, spacing) {
var width = pdfWidth(str, "F3", size) + spacing * (pdfCodes(str).length - 1);
return (
"BT /F3 " +
pdfNum(size) +
" Tf " +
pdfNum(spacing) +
" Tc " +
pdfNum(x - width / 2) +
" " +
pdfNum(y) +
" Td " +
pdfString(str) +
" Tj ET"
);
}
/* One cover page as a content stream. cover = {title, name}; the back cover has the frame and
an ornament but no text. */
function coverPage(cover, back) {
var W = PDF.page.w,
H = PDF.page.h,
red = PDF.colors.red,
ops = [pdfPaper(), "q " + red + " RG " + red + " rg 1 j 1 J"],
frame = function (inset, lineWidth) {
ops.push(pdfNum(lineWidth) + " w " + pdfNum(inset) + " " + pdfNum(inset) + " " + pdfNum(W - 2 * inset) + " " + pdfNum(H - 2 * inset) + " re S");
},
I = COVER.inner,
F = COVER.corner;
frame(COVER.outer, 1.6);
frame(COVER.outer + 4.5, 0.5);
/* the inner frame: on each side a double line between two corner ornaments */
[0, 3.5].forEach(function (inside, k) {
var lw = k ? "0.4 w " : "0.9 w ",
a = I + inside;
ops.push(lw + coverPath([ [I + F, a], [W - I - F, a] ], "S"));
ops.push(coverPath([ [I + F, H - a], [W - I - F, H - a] ], "S"));
ops.push(coverPath([ [a, I + F], [a, H - I - F] ], "S"));
ops.push(coverPath([ [W - a, I + F], [W - a, H - I - F] ], "S"));
});
[
[I, I, 1, 1],
[W - I, I, -1, 1],
[I, H - I, 1, -1],
[W - I, H - I, -1, -1]
].forEach(function (c) {
ops = ops.concat(
coverCorner(function (u, v) {
return [c[0] + c[2] * u, c[1] + c[3] * v];
})
);
});
var cx = W / 2,
cy = H / 2;
if (back) ops = ops.concat(coverDivider(cx, cy, 34));
else {
var words = cover.title.split(" "),
size = COVER.title,
lead = size * 1.32,
top = cy + 30 + ((words.length - 1) * lead) / 2;
ops = ops.concat(coverDivider(cx, top + size + 20, 34));
words.forEach(function (word, i) {
var fit = pdfFitSize(word, "F3", size, (W - 2 * I - 60) * 0.9, 12);
ops.push(coverText(cx, top - i * lead, word, fit, fit * 0.06));
});
var under = top - (words.length - 1) * lead - 30;
ops = ops.concat(coverDivider(cx, under, 34));
if (cover.name) {
var nameSize = pdfFitSize(cover.name, "F3", COVER.name, (W - 2 * I - 60) * 0.85, 8);
ops.push(coverText(cx, under - 34, cover.name, nameSize, nameSize * 0.12));
}
}
ops.push("Q");
return ops.join("\n");
}
/* ---------- backstory fields ----------
One list drives the Backstory step, the exported story note and loading that note back.
In hints, {name} becomes the character's name (or "your character" while it is empty).
type: "text" (one text box with the formatting toolbar), "list" (one box per item, "Add <noun>"),
"npcs", "facts".
subtitle: shown in brackets after the title on the page. */
var STORY_FIELDS = [
{
key: "pitch",
type: "text",
title: "Pitch",
rows: 3,
hint: "Sum up {name} in one or two sentences: what is the essence of this character."
},
{
key: "look",
type: "text",
title: "Look",
rows: 3,
hint: "A short description of how {name} looks, sounds and carries themselves. What would a stranger notice first?"
},
{
key: "personality",
type: "text",
title: "Personality",
rows: 3,
hint: "What is {name}’s personality like? Describe two or three of their habits or mannerisms."
},
{
key: "story",
type: "text",
title: "Story",
rows: 10,
hint: "Tell {name}’s story so far in a few short paragraphs: two or three moments that shaped them, then why they became an adventurer."
},
{
key: "npcs",
type: "npcs",
title: "NPCs in Your Story",
noteTitle: "NPCs",
hint: "List the people who matter to {name}, such as family, friends, mentors, and allies. Include a few who oppose them. Three to five people are enough."
},
{
key: "goals",
type: "list",
title: "Goals & Motivations",
noun: "goal",
startWith: 2,
hint: "What drives {name}? One goal per box: start with something they want right now, then something they want in the long run. For each, say why it matters to them and what stands in the way."
},
{
key: "knives",
type: "list",
title: "Knives",
noun: "knife",
hint: "Knives are hooks you hand to the GM on purpose. One per box: a person, place, thing, promise or debt that {name} cares about or cannot walk away from, and why it matters, for example “a sister’s inn that still owes money to the wrong people”. It can be one of the NPCs above. A goal is what {name} chases; a knife is what {name} could lose. Pick things the GM could actually threaten, twist or put in danger in play."
},
{
key: "secrets",
type: "list",
title: "Secrets",
subtitle: "GM only",
noteTitle: "Secrets (GM only)",
noun: "secret",
hint: "These are for your GM only. They are saved in your story note, so share that note with your GM, not with the other players. One secret per box: the secret, who else knows it, and what would happen if it came out."
},
{
key: "themes",
type: "text",
title: "Themes",
rows: 3,
hint: "As a player, what themes would you like {name}’s story to explore? Pick a few, such as redemption, loyalty versus ambition, the price of power, or finding a home."
},
{ key: "facts", type: "facts", title: "Quick Facts", oldTitles: ["Trivia"] }
];
/* Sections that were removed (1.14: For the GM). An older save's or note's answer moves into the
text section "to", after the label. */
var REMOVED_SECTIONS = [{ key: "forGm", title: "For the GM", to: "themes", label: "For the GM" }];
/* Quick Facts questions. "old" lists earlier wordings, so older saves and notes still load. */
var QUICK_FACTS = [
{
key: "group",
q: "Which group does {name} belong to?",
old: ["Which group, guild, order or clan does {name} belong to, or owe something to?"]
},
{ key: "never", q: "What would {name} never do, whatever the cost?" },
{ key: "fear", q: "What is {name}’s greatest fear?", old: ["What is your greatest fear?"] },
{ key: "profession", q: "What is {name}’s profession?", old: ["What is your profession?"] },
{ key: "faith", q: "What is {name}’s faith or belief?", old: ["What is your faith or belief?"] },
{ key: "born", q: "Where was {name} born?", old: ["Where were you born?"] },
{ key: "grewUp", q: "Where did {name} grow up?", old: ["Where did you grow up?"] },
{ key: "age", q: "How old is {name}?", old: ["How old are you?"] }
];
/* Before 1.11 the facts were an array in this order. */
var LEGACY_TRIVIA_KEYS = ["born", "grewUp", "age", "profession", "faith", "fear", "regret", "peeve"];
/* Questions that were removed (greatest regret, replaced in 1.11: pet peeve). An older save's answer
moves into the text section "to", after the label; "questions" are the wordings a note may have. */
var REMOVED_FACTS = {
regret: { to: "story", label: "Greatest regret", questions: ["What is your greatest regret?"] },
peeve: {
to: "personality",
label: "Pet peeve",
questions: ["What is {name}’s biggest pet peeve?", "What is your biggest pet peeve?"]
}
};
/* Adds an answer whose question or section was removed as a paragraph to the text section "to". */
function moveRemovedAnswer(story, removed, answer) {
if (!String(answer || "").trim()) return;
story[removed.to] =
(story[removed.to] ? story[removed.to] + "\n\n" : "") + removed.label + ": " + String(answer).trim();
}
var NPC_STANCES = ["Ally", "Neutral", "Enemy"];
var NPC_STATUSES = ["Alive", "Dead", "Unknown"];
/* Until the player chooses, stance and status are guessed from the free-text Relation and
"Where are they now?" (older saves have neither field). When nothing gives a clear hint they stay
unset (""), so a default is never exported as if the player had chosen it. */
function guessNpcStance(relation) {
if (/\b(enemy|nemesis|foe|arch-?enemy)/i.test(relation || "")) return "Enemy";
if (
/\b(friend|ally|mentor|teacher|master|father|mother|parent|brother|sister|sibling|son|daughter|wife|husband|spouse|partner|uncle|aunt|cousin|grand)/i.test(
relation || ""
)
)
return "Ally";
return "";
}
function guessNpcStatus(where) {
if (/\b(dead|died|deceased|killed|passed|buried|grave|tomb)\b/i.test(where || "")) return "Dead";
if (/\b(unknown|missing|lost|disappeared|\?)/i.test(where || "")) return "Unknown";
return String(where || "").trim() ? "Alive" : "";
}
/* "Where are they now?" for the notes: left empty when it only repeats the status ("Dead"). */
function npcLocation(n) {
var where = String(n.where || "").trim();
return where.toLowerCase() === npcStatusOf(n).toLowerCase() ? "" : where;
}
function npcStance(n) {
return NPC_STANCES.indexOf(n.stance) >= 0 ? n.stance : guessNpcStance(n.rel);
}
function npcStatusOf(n) {
return NPC_STATUSES.indexOf(n.status) >= 0 ? n.status : guessNpcStatus(n.where);
}
/* A named NPC without a stance: its note cannot say whose ally or enemy it is. */
function npcNeedsStance(n) {
return !!String(n.name || "").trim() && !npcStance(n);
}
/* A whole line in italics. */
function isItalicLine(text) {
return /^\*[^*][\s\S]*\*$/.test(text.trim());
}
/* The story note writes a section's hint in italics while the section is empty. The name in the
hint may have changed since, and older versions worded hints differently, so any section that
holds nothing but one italic line counts as empty. */
function isHintOnly(sectionText) {
var lines = sectionText.split("\n").filter(function (line) {
return line.trim() && line.trim() !== "-";
});
return lines.length === 1 && isItalicLine(lines[0]);
}
/* Version 1.13 wrote these into the story note: a bold "Unresolved:" line with a hint in italics
under a Story without one, and bold names in front of the first two goals. Loading takes them
out again. */
var OLD_NOTE_LEAD = "Unresolved:",
OLD_NOTE_BOX_NAMES = ["Now", "Long run"];
function withoutOldLead(text) {
var bold = "**" + OLD_NOTE_LEAD + "**";
return text
.split("\n")
.filter(function (line) {
line = line.trim();
return !(line.indexOf(bold) === 0 && isItalicLine(line.slice(bold.length)));
})
.join("\n")
.split(bold)
.join(OLD_NOTE_LEAD)
.trim();
}
/* A goal bullet without the bold box name; "" when the box held only its hint in italics. */
function withoutOldBoxName(text) {
var named = /^\*\*([^*]+):\*\*\s*/.exec(text);
if (!named || OLD_NOTE_BOX_NAMES.indexOf(named[1]) < 0) return text;
var answer = text.slice(named[0].length);
return isItalicLine(answer) ? "" : answer;
}
function storyField(key) {
return STORY_FIELDS.filter(function (f) {
return f.key === key;
})[0];
}
function storyFieldsOfType(type) {
return STORY_FIELDS.filter(function (f) {
return f.type === type;
});
}
/* An NPC name usable as a file name (characters Windows and Obsidian reject removed). */
function npcFileName(n) {
return String(n || "")
.replace(/[\\\/:*?"<>|#^\x5B\x5D]/g, "")
.replace(/\s+/g, " ")
.trim();
}
/* ---------- exported note format ----------
What the export writes and loading a zip looks up again: file names, headings, table headers
and marker texts. Both sides must take them from here. */
/* The files of a saved character, after the character's file name (fileBase). */
var NOTE_FILES = {
stats: "_stats.md" /* the character sheet */,
story: "_story.md" /* the background */,
savedState: ".creator-data.json" /* the form's own copy of the character, read by Load Character */
};
/* A pattern for the file whose name ends with one of NOTE_FILES. */
function noteFilePattern(kind) {
return new RegExp(escapeRegExp(NOTE_FILES[kind]) + "$");
}
/* A section heading in both notes: "### Statistics", "### Pitch". */
var NOTE_SECTION = "### ";
/* The portrait embedded in the story note; 279 is the width Obsidian shows it at. */
function portraitEmbed(dataUrl) {
return "![279](" + dataUrl + ")";
}
var PORTRAIT_EMBED_RE = /!\x5B[^\x5D]*\x5D\((data:image\/[a-z]+;base64,[A-Za-z0-9+\/=]+)\)/;
/* A text as a quoted YAML value for the frontmatter. */
function yamlQuote(s) {
return '"' + String(s).replace(/\\/g, "\\\\").replace(/"/g, '\\"') + '"';
}
/* One table row; an empty cell is written as a single space. */
function mdRow(cells) {
return (
"|" +
cells
.map(function (cell) {
return cell === "" || cell == null ? " " : " " + cell + " ";
})
.join("|") +
"|"
);
}
/* Table headers. "find" is the start of a header row: loading searches for it, so older notes with
extra or renamed columns after it still load. */
var NOTE_TABLES = {
talents: { find: "| Talent |", head: "| Talent | Qty | Total LP |", rule: "| --- | :-: | :-: |" },
skills: { find: "| Skill |", head: "| Skill | Rank | Bonus |", rule: "| --- | :-: | :-: |" },
expertise: { find: "| Expertise |", head: "| Expertise | Rank | Bonus |", rule: "| --- | :-: | :-: |" },
saves: { find: "| Saving throw |", head: "| Saving throw | Rank | Bonus |", rule: "| --- | :-: | :-: |" },
stats: { find: "| Statistic |", head: "| Statistic | Formula | Value |", rule: "| --- | --- | :-: |" },
weapons: {
find: "| Weapon |",
head: "| Weapon | Action | Attack | Damage | Properties |",
rule: "| --- | :-: | :-: | --- | --- |"
},
/* a column per formula kind the character has (SPECIAL_COLUMNS) follows these two */
specials: { head: "| Special Skill | Rank |", rule: "| --- | :-: |" },
spells: { find: "| Name |", head: "| Name | Level |", rule: "| --- | :-: |" },
items: { find: "| Item |", head: "| Item | Qty | Cost | Weight |", rule: "| --- | :-: | :-: | :-: |" },
/* the Treasure Pouch's own table, since version 1.16 */
pouch: {
find: "| Treasure | Qty |",
head: "| Treasure | Qty | Value | Weight |",
rule: "| --- | :-: | :-: | :-: |"
},
companions: {
find: "| Companion |",
head: "| Companion | Threat | HP | Armour | Evasion | Speed |",
rule: "| --- | :-: | :-: | :-: | :-: | --- |"
},
npcs: { find: "| Name | Relation |" },
facts: { find: "| Question |", head: "| Question | Answer |", rule: "| --- | --- |" }
};
var NOTE_HEADINGS = {
statistics: NOTE_SECTION + "Statistics",
talents: NOTE_SECTION + "Talents",
spells: NOTE_SECTION + "Spells & Techniques",
equipment: NOTE_SECTION + "Equipment",
analysis: NOTE_SECTION + "Analysis"
};
/* Marker texts inside lines and cells: the export writes them and loading searches for them. */
var NOTE_MARKS = {
ancestry: "**Ancestry:**" /* starts the line under Statistics that links the ancestries */,
extraAncestry: "(additional ancestry)" /* after the second ancestry in the Talents table */,
worn: "(worn)" /* after the armour that is worn, in the Equipment table */,
carried: "(carried)" /* after the shield that is carried */,
preparedColumn: "Prepared" /* extra column of a spell table; a prepared spell has preparedYes in it */,
preparedYes: "Yes",
treasurePouch: "Treasure Pouch" /* the bold line above the pouch's table (before 1.16: the Equipment row above the coins and gems) */,
pouchValue: "Pouch value" /* the last row of the pouch's table */,
stanceNotSet: "not set" /* Stance cell of an NPC whose stance was not chosen */,
npcDescription: "##### Description" /* heading in an NPC note */,
emptyText: "x" /* what the NPC template shows for an empty description */
};
/* "All 5 prepared": written above a spell table, instead of a Prepared column, when every spell is
prepared. */
var ALL_PREPARED_RE = /All \d+ prepared/;
function allPreparedText(count) {
return "All " + count + " prepared";
}
/* Prefix of a sub-item row (pack contents, treasure pouch) in notes written before version 1.16;
kept so the format of those notes stays written down. */
var NOTE_SUBROW = "\u2003↳ ";
/* Columns of the NPC table in the story note; loading reads them by name, so older notes still load. */
var NPC_COLUMNS = [
{ title: "Name", field: "name" },
{ title: "Relation", field: "rel" },
{ title: "Stance", field: "stance" },
{ title: "Status", field: "status" },
{ title: "Faction", field: "faction" },
{ title: "Where are they now?", field: "where" },
{ title: "Description", field: "desc" }
];
/* ---------- ZIP files ----------
A minimal reader and writer, so the form needs no library: the writer stores files uncompressed;
the reader also inflates compressed entries where the browser can (DecompressionStream). */
/* Little-endian numbers read from bytes b at offset o. */
function u16(b, o) {
return b[o] | (b[o + 1] << 8);
}
function u32(b, o) {
return (b[o] | (b[o + 1] << 8) | (b[o + 2] << 16) | (b[o + 3] << 24)) >>> 0;
}
/* Little-endian numbers as byte arrays, for writing. */
function le16(v) {
return [v & 255, (v >>> 8) & 255];
}
function le32(v) {
return [v & 255, (v >>> 8) & 255, (v >>> 16) & 255, (v >>> 24) & 255];
}
/* Resolves to [{name, text, bytes}]: text for notes, bytes for pictures. */
function readZip(buf) {
var b = new Uint8Array(buf),
e = -1;
for (var i = b.length - 22; i >= Math.max(0, b.length - 65557); i--)
if (u32(b, i) === 0x06054b50) {
e = i;
break;
}
if (e < 0) return Promise.reject(new Error("This file is not a ZIP."));
var n = u16(b, e + 10),
p = u32(b, e + 16),
dec = new TextDecoder("utf-8"),
jobs = [];
for (var k = 0; k < n; k++) {
if (u32(b, p) !== 0x02014b50) break;
var method = u16(b, p + 10),
csize = u32(b, p + 20),
nlen = u16(b, p + 28),
xlen = u16(b, p + 30),
clen = u16(b, p + 32),
loc = u32(b, p + 42);
var name = dec.decode(b.subarray(p + 46, p + 46 + nlen));
var start = loc + 30 + u16(b, loc + 26) + u16(b, loc + 28),
raw = b.subarray(start, start + csize);
jobs.push(
(function (name, method, raw) {
if (/\/$/.test(name)) return Promise.resolve(null);
var img = /\.(jpe?g|png)$/i.test(name);
if (method === 0)
return Promise.resolve({
name: name,
text: img ? "" : dec.decode(raw),
bytes: img ? raw.slice() : null
});
if (method === 8 && window.DecompressionStream)
return new Response(new Blob([raw]).stream().pipeThrough(new DecompressionStream("deflate-raw")))
.arrayBuffer()
.then(function (ab) {
var u = new Uint8Array(ab);
return { name: name, text: img ? "" : dec.decode(u), bytes: img ? u : null };
});
return Promise.resolve({ name: name, text: null });
})(name, method, raw)
);
p += 46 + nlen + xlen + clen;
}
return Promise.all(jobs).then(function (l) {
return l.filter(Boolean);
});
}
var CRCT = null;
function crc32(b) {
if (!CRCT) {
CRCT = [];
for (var n = 0; n < 256; n++) {
var c = n;
for (var k = 0; k < 8; k++) c = c & 1 ? 0xedb88320 ^ (c >>> 1) : c >>> 1;
CRCT[n] = c >>> 0;
}
}
var x = 0xffffffff;
for (var i = 0; i < b.length; i++) x = CRCT[(x ^ b[i]) & 255] ^ (x >>> 8);
return (x ^ 0xffffffff) >>> 0;
}
/* files: [{name, data: string or Uint8Array}]. Returns a Blob. */
function makeZip(files) {
var enc = new TextEncoder(),
parts = [],
central = [],
off = 0,
d = new Date();
var dt = ((d.getHours() << 11) | (d.getMinutes() << 5) | (d.getSeconds() >> 1)) & 0xffff,
dd = (((d.getFullYear() - 1980) << 9) | ((d.getMonth() + 1) << 5) | d.getDate()) & 0xffff;
files.forEach(function (f) {
var nm = enc.encode(f.name),
data = typeof f.data === "string" ? enc.encode(f.data) : f.data,
crc = crc32(data);
var common = [].concat(
le16(20),
le16(0x0800),
le16(0),
le16(dt),
le16(dd),
le32(crc),
le32(data.length),
le32(data.length),
le16(nm.length),
le16(0)
);
var lh = new Uint8Array([].concat(le32(0x04034b50), common));
parts.push(lh, nm, data);
central.push(
new Uint8Array(
[].concat(le32(0x02014b50), le16(20), common, le16(0), le16(0), le16(0), le32(0), le32(off))
),
nm
);
off += lh.length + nm.length + data.length;
});
var csize = central.reduce(function (n, p) {
return n + p.length;
}, 0);
var end = new Uint8Array(
[].concat(
le32(0x06054b50),
le16(0),
le16(0),
le16(files.length),
le16(files.length),
le32(csize),
le32(off),
le16(0)
)
);
return new Blob(parts.concat(central, [end]), { type: "application/zip" });
}
/* ---------- Markdown for the Backstory text boxes ----------
The longer Backstory texts are saved as Markdown, which the story note shows formatted in
Obsidian. The form never shows the marks: its text boxes are rich text boxes, where bold is
bold and a list is a list. This file turns saved Markdown into the content of such a box
(mdToRichHtml) and the content of a box back into Markdown (richToMd).
One line in the box is one line of the Markdown: a plain line, a title or a list item. An empty
line stays an empty line. Bold and italic are the only marks inside a line; anything else is
kept as typed. */
/* Bold and italic inside one line, as HTML. Stars that do not form a pair stay as typed.
The line is cut into text and runs of stars; a run can open a mark when text follows it and
close one when text comes before it. Each closing run is paired with the nearest opening run
before it: two stars of each make bold, one makes italic. */
function mdInline(text) {
var parts = [],
stars = /\*+/g,
last = 0,
found;
while ((found = stars.exec(text))) {
if (found.index > last) parts.push(esc(text.slice(last, found.index)));
last = found.index + found[0].length;
var before = text.charAt(found.index - 1),
after = text.charAt(last);
parts.push({ n: found[0].length, canOpen: !!after && !/\s/.test(after), canClose: !!before && !/\s/.test(before) });
}
if (last < text.length) parts.push(esc(text.slice(last)));
function html(part) {
return typeof part === "string" ? part : new Array(part.n + 1).join("*");
}
function openerBefore(i) {
while (i >= 0 && (typeof parts[i] === "string" || !parts[i].canOpen || !parts[i].n)) i--;
return i;
}
for (var c = 0; c < parts.length; c++) {
var closer = parts[c];
if (typeof closer === "string" || !closer.canClose) continue;
while (closer.n) {
var o = openerBefore(c - 1);
if (o < 0) break;
var opener = parts[o],
tag = opener.n >= 2 && closer.n >= 2 ? "b" : "i",
inner = parts
.slice(o + 1, c)
.map(html)
.join("");
if (!inner) break;
opener.n -= tag === "b" ? 2 : 1;
closer.n -= tag === "b" ? 2 : 1;
parts.splice(o + 1, c - o - 1, "<" + tag + ">" + inner + "</" + tag + ">");
c = o + 2;
if (!opener.n) {
parts.splice(o, 1);
c--;
}
}
}
return parts
.map(html)
.join("")
.replace(/(^|[^\w])_([^_\s](?:[^_]*[^_\s])?)_(?!\w)/g, "$1<i>$2</i>");
}
/* What one line of Markdown is: { kind, text }. kind is "" for a plain line, "ul" or "ol" for a
list item, "h1" to "h6" for a title. */
function mdLine(line) {
var title = /^(\x23{1,6})\s+(.*)$/.exec(line),
bullet = /^\s*[-*+]\s+(.*)$/.exec(line),
numbered = /^\s*\d+[.)]\s+(.*)$/.exec(line);
if (title) return { kind: "h" + title[1].length, text: title[2] };
if (bullet) return { kind: "ul", text: bullet[1] };
if (numbered) return { kind: "ol", text: numbered[1] };
return { kind: "", text: line };
}
function isListKind(kind) {
return kind === "ul" || kind === "ol";
}
/* Markdown as the content of a rich text box: one block per line, list items inside their list.
An empty line holds a line break, which is what keeps it one line high and lets the cursor in. */
function mdToRichHtml(text) {
var html = [],
list = "";
function closeList() {
if (list) html.push("</" + list + ">");
list = "";
}
String(text || "")
.split(/\r?\n/)
.forEach(function (raw) {
var line = mdLine(raw),
inner = mdInline(line.text) || "<br>",
tag = isListKind(line.kind) ? "li" : line.kind || "div";
if (line.kind !== list) closeList();
if (isListKind(line.kind) && !list) {
list = line.kind;
html.push("<" + list + ">");
}
html.push("<" + tag + ">" + inner + "</" + tag + ">");
});
closeList();
return html.join("");
}
var RICH_MD = { b: "**", i: "*" };
/* Pieces of one line ({ text, b, i }) as Markdown, with the marks named in order (outermost
first) put around every stretch that has them. The spaces at the ends of a marked stretch go
outside its marks, as Markdown needs. */
function piecesToMd(pieces, order) {
var flag = order[0],
out = "",
from = 0;
if (!flag)
return pieces
.map(function (p) {
return p.text;
})
.join("");
while (from < pieces.length) {
var to = from,
on = !!pieces[from][flag];
while (to < pieces.length && !!pieces[to][flag] === on) to++;
var inner = piecesToMd(pieces.slice(from, to), order.slice(1)),
cut = /^(\s*)([\s\S]*?)(\s*)$/.exec(inner);
out += on && cut[2] ? cut[1] + RICH_MD[flag] + cut[2] + RICH_MD[flag] + cut[3] : inner;
from = to;
}
return out;
}
/* One line as Markdown. Bold goes around italic, except in a stretch that is italic throughout
and bold only in part: there italic goes around bold. */
function segmentsToMd(segments) {
var out = "",
from = 0;
function marked(p) {
return !!(p.b || p.i);
}
while (from < segments.length) {
var to = from;
while (to < segments.length && marked(segments[to]) === marked(segments[from])) to++;
var stretch = segments.slice(from, to),
italicAround =
stretch.every(function (p) {
return p.i;
}) &&
!stretch.every(function (p) {
return p.b;
});
out += piecesToMd(stretch, italicAround ? ["i", "b"] : ["b", "i"]);
from = to;
}
return out;
}
/* Whether an element makes its text bold or italic: true, false, or null when it says nothing. */
function richMark(el, flag) {
var tag = el.tagName,
style = el.style || {},
weight = style.fontWeight;
if (flag === "b") {
if (tag === "B" || tag === "STRONG") return true;
if (weight) return weight === "bold" || weight === "bolder" || +weight >= 600;
return null;
}
if (tag === "I" || tag === "EM") return true;
return style.fontStyle ? style.fontStyle === "italic" || style.fontStyle === "oblique" : null;
}
/* The content of a rich text box as Markdown. Browsers build that content in their own ways
(blocks inside blocks, line breaks instead of blocks, styles instead of tags), so this reads
whatever is there: every block and every line break ends a line. */
function richToMd(box) {
var lines = [],
open = null;
function line(kind) {
if (!open) {
open = { kind: kind, segments: [] };
lines.push(open);
}
return open;
}
function endLine() {
open = null;
}
function walk(parent, kind, bold, italic) {
Array.prototype.forEach.call(parent.childNodes, function (node) {
if (node.nodeType === 3) {
node.nodeValue
.replace(/ /g, " ")
.replace(/[​﻿\r]/g, "")
.split("\n")
.forEach(function (piece, n) {
if (n) {
line(kind);
endLine();
}
if (piece) line(kind).segments.push({ text: piece, b: bold, i: italic });
});
return;
}
if (node.nodeType !== 1) return;
var tag = node.tagName;
if (tag === "BR") {
line(kind);
return endLine();
}
if (/^(DIV|P|BLOCKQUOTE|LI|UL|OL|H[1-6])$/.test(tag)) {
var inside = kind,
count = lines.length;
if (tag === "UL" || tag === "OL") inside = tag.toLowerCase();
else if (tag === "LI") inside = isListKind(kind) ? kind : "ul";
else if (tag.charAt(0) === "H") inside = tag.toLowerCase();
endLine();
walk(node, inside, bold, italic);
if (lines.length === count && tag !== "UL" && tag !== "OL") line(inside);
return endLine();
}
var b = richMark(node, "b"),
i = richMark(node, "i");
walk(node, kind, b == null ? bold : b, i == null ? italic : i);
});
}
walk(box, "", false, false);
var out = [],
number = 0;
lines.forEach(function (ln, n) {
var text = segmentsToMd(ln.segments),
before = lines[n - 1];
number = ln.kind === "ol" ? number + 1 : 0;
/* a plain line straight under a list would be read as part of its last item */
if (before && isListKind(before.kind) && !ln.kind && text.trim()) out.push("");
if (ln.kind === "ul") text = "- " + text;
else if (ln.kind === "ol") text = number + ". " + text;
else if (ln.kind) text = new Array(+ln.kind.charAt(1) + 1).join("\x23") + " " + text;
out.push(text);
});
return out.join("\n");
}
/* ---------- the app ---------- */
function App(root) {
/* App(root): the character creator mounted on the #lcc-app element.
Every file in src/app is part of this one function body (build.py joins them), so they share
these variables. The short names are used on almost every line, hence one letter each:
D  rules data read from the site index (talents, ancestries, skills, items...; see core/03-rules-data.js)
S  the saved character: everything the player chose; kept in localStorage and in the exported zip
C  numbers computed from S and D by compute() (attributes, ranks, LP, gold...); rebuilt after each change
T(title)    the parsed talent with that title (cost, picks, ranks it grants...)
anc(title)  the parsed ancestry with that title
Flow: a change updates S, then commit() re-checks the rules (enforce), recomputes C and re-renders. */
var D = null,
S = loadState(),
C = null,
undoState = null /* copy of S before the last talent removal, for Undo */,
npcUndo = null /* the last removed NPC and its position, for Undo */,
storyUndo = null /* the last removed goal, knife or secret, for Undo */,
picUndo = null /* the last removed picture and whose it was, for Undo */,
loadBox /* the Load Character box: see setLoadBox() in app/15-load-zip.js */,
stateBeforeLoad = null /* S before a zip was loaded, for Undo */,
curStep = "attr" /* the step being read, highlighted in the navigation */,
exporting = false /* a Save Character is in progress */,
toastTimer = null,
searchTimer = null,
npcTimer = null,
stepObserver = null;
function clampLevel(level) {
return Math.max(1, Math.min(RULES.maxLevel, parseInt(level, 10) || 1));
}
/* Character level, clamped to 1..maxLevel. */
function lvl() {
return clampLevel(S.level);
}
/* Total Legend Points at a level (20 at level 1, +5 per level). */
function totalLp(level) {
return RULES.lp + RULES.lpPerLevel * ((level || lvl()) - 1);
}
/* The parsed talent with this title, or undefined for a title the rules do not have. Every entry
of S.talents has one: enforce() first drops talents that left the rules (removeInvalidTalents),
and loading only adds known talents. So code that walks S.talents does not check the result. */
function T(title) {
return D.talentByTitle[String(title).toLowerCase()];
}
function anc(title) {
return title ? D.ancByTitle[String(title).toLowerCase()] : null;
}
/* Derived numbers (attributes, ranks, LP, gold) and enforce(), which keeps S within the rules. Part of
App(root); shared state in app/01-main.js. */
function baseAttrs() {
var b = {};
if (S.method === "sa" && RULES.arrays[S.saName]) {
var arr = RULES.arrays[S.saName];
ATTRS.forEach(function (a) {
var i = S.sa[a];
b[a] = i != null && i !== "" && arr[i] != null ? arr[i] : null;
});
} else
ATTRS.forEach(function (a) {
b[a] = S.pb[a] || 0;
});
return b;
}
/* Copies of each talent by lower-case title, leaving out one copy (to check whether removing it
would break another talent's requirement). */
function talentCounts(excludeId) {
var h = {};
S.talents.forEach(function (taken) {
if (taken.id !== excludeId) h[taken.title.toLowerCase()] = (h[taken.title.toLowerCase()] || 0) + 1;
});
return h;
}
/* Ranks a talent copy gives: its fixed ranks plus the skills chosen for Skill Practice.
[{ name, amount }, ...] */
function talentRankGains(taken, t) {
var gains = t.ranks.slice(),
practice = t.skillPractice,
choice = taken.choice;
if (practice && choice) {
if (choice.mode === "many")
(choice.skills || []).forEach(function (name) {
if (name) gains.push({ name: name, amount: practice.manyBy });
});
else if (choice.skill) gains.push({ name: choice.skill, amount: practice.one });
}
return gains;
}
/* Ranks from all talents (except one copy, when checking whether it may be removed): ranks for
special skills and saves, skillBonus for general skills and expertise. */
function rankTotals(excludeId) {
var ranks = {},
skillBonus = {};
S.talents.forEach(function (taken) {
if (taken.id === excludeId) return;
talentRankGains(taken, T(taken.title)).forEach(function (gain) {
var store = isSkill(D, gain.name) ? skillBonus : ranks;
store[gain.name] = (store[gain.name] || 0) + gain.amount;
});
});
return { ranks: ranks, skillBonus: skillBonus };
}
/* "Increased by Skill Practice +1, ..." for a skill's tooltip. */
function incFrom(skill) {
var sources = [];
S.talents.forEach(function (taken) {
var t = T(taken.title),
n = 0;
talentRankGains(taken, t).forEach(function (gain) {
if (gain.name === skill) n += gain.amount;
});
if (n) sources.push(t.title + " +" + n);
});
return "Increased by " + sources.join(", ");
}
function lifespanTxt() {
var p = anc(S.primary),
e = anc(S.extra),
lifespanYears = function (x) {
var m = x && x.lifespan && /(\d[\d,]*)/.exec(x.lifespan);
return m ? +m[1].replace(/,/g, "") : null;
};
if (p && e && lifespanYears(p) != null && lifespanYears(e) != null)
return Math.round((lifespanYears(p) + lifespanYears(e)) / 2) + " years";
return p && p.lifespan ? p.lifespan : "";
}
/* Puts the character's numbers in place of attribute names in a rules formula ("8 + Strength"
becomes "8 + 2"). A sign in front of the name is kept in mind: "- Agility" with Agility -1
becomes "+ 1", and an attribute of 0 after a sign disappears. calc lists the attributes used. */
/* Rules pages that include the Work in Progress page ask players to message the rules' author
before taking what they describe. They can be picked; the lists mark them and the Save Character
step and the note list them as warnings. */
var WIP_TIP = "Work in progress: the rules ask you to message their author before taking it.";
function isWip(slug) {
return !!D.wip[slug];
}
function wipPillHtml(slug) {
return isWip(slug)
? ' <span class="lcc-pill lcc-wip" title="' + esc(WIP_TIP) + '">Work in progress</span>'
: "";
}
function attrSub(txt) {
var used = [];
/* A half sign before an attribute ("1d4 + half Strength" on a weapon) halves it, rounded down:
Strength +3 gives 1, Strength -1 gives -1. */
var out = String(txt || "").replace(
new RegExp("([+\\-\u2212])?\\s*(\u00bd|1/2)?\\s*\\b(" + ATTRS.join("|") + ")\\b", "g"),
function (m, sg, half, at) {
var v = C.attr[at] || 0;
if (half) v = Math.floor(v / 2);
if (sg === "-" || sg === "\u2212") v = -v;
used.push(
half
? "half of " + ABBR[at] + " " + sgn(C.attr[at] || 0) + " = " + sgn(v)
: ABBR[at] + " " + sgn(C.attr[at] || 0)
);
return sg ? (v < 0 ? "\u2212 " + -v : v ? "+ " + v : "") : String(v);
}
);
return {
txt: out.replace(/\s+/g, " ").replace(/\s+$/, "").replace(/\(\s+/g, "(").replace(/\s+\)/g, ")"),
calc: used.join(", ")
};
}
/* What the player chose for a talent (attribute, skills, option, picked spells), as short strings.
nameFn formats a note name, itemFn a picked item's slug (links in the note, plain text in the PDF). */
function talentChoices(t, copies, nameFn, itemFn) {
var out = [];
copies.forEach(function (taken) {
var c = taken.choice;
if (c.attr) out.push(c.attr + " +" + t.attrChoice);
if (t.skillPractice)
out.push(
c.mode === "many"
? (c.skills || [])
.filter(Boolean)
.map(function (n) {
return nameFn(n) + " +" + t.skillPractice.manyBy;
})
.join(", ")
: c.skill
? nameFn(c.skill) + " +" + t.skillPractice.one
: ""
);
if (c.option) out.push(shortOption(c.option));
if (c.creature && D.bySlug[c.creature]) out.push("Companion: " + nameFn(D.bySlug[c.creature].title));
t.picks.forEach(function (spec, si) {
var its = ((S.picks[pickKey(taken.id, si)] || {}).items || []).filter(function (q) {
return D.bySlug[q];
});
if (its.length) out.push(groupedPicksText(its, itemFn));
});
});
return out.filter(Boolean);
}
/* "Cantrips: Acid Splash, Light · 1st Level: Alarm" (one group: just the list). */
function groupedPicksText(slugs, itemFn) {
var groups = grouped(slugs);
if (groups.length === 1) return groups[0].items.map(itemFn).join(", ");
return groups
.map(function (g) {
return g.label.replace(/ Spells$/, "") + ": " + g.items.map(itemFn).join(", ");
})
.join(" \u00b7 ");
}
function maxOf(t) {
if (t.perRank) {
var rank = rankTotals(null).ranks[t.perRank.name] || 0,
most = t.perRank.half ? Math.floor(rank / 2) : rank;
return t.perRank.cap ? Math.min(most, t.perRank.cap) : most;
}
if (!t.perLevel) return t.maxCopies;
/* "half of your Level" is rounded down, so none at level 1; a whole multiple allows at least one */
var n = t.perLevel < 1 ? Math.floor(t.perLevel * lvl()) : Math.max(1, t.perLevel * lvl());
return t.perLevelCap ? Math.min(n, t.perLevelCap) : n;
}
function castingRank(r) {
var m = 0;
Object.keys(r).forEach(function (k) {
if (!CASTING_EXCLUDE[k]) m = Math.max(m, r[k]);
});
return m;
}
function namedLists(excludeId) {
var lists = {},
unlocked = [];
S.talents.forEach(function (taken) {
if (taken.id === excludeId) return;
var t = T(taken.title);
t.addsLists.forEach(function (l) {
lists[l] = uniq((lists[l] || []).concat(t.pickLinks));
});
unlocked = unlocked.concat(t.pickLinks);
});
return { lists: lists, unlocked: uniq(unlocked) };
}
function characterSize() {
return sizeWithExtra(S.extra);
}
/* The character's size if the ancestry extraTitle were the additional one. */
function sizeWithExtra(extraTitle) {
var p = anc(S.primary),
e = anc(extraTitle);
var s = (p && p.size) || "Medium",
i = SIZES.indexOf(s);
if (e && e.sizeStep && i >= 0) s = SIZES[Math.min(SIZES.length - 1, i + e.sizeStep)];
return s;
}
/* C: everything derived from S, rebuilt after each change (see app/01-main.js). */
function compute() {
var c = {},
ranks = rankTotals(null),
lists = namedLists(null);
computeAttributes(c);
c.ranks = ranks.ranks;
c.skillBonus = ranks.skillBonus;
computeTalentBonuses(c);
computeLp(c);
c.goldSpent = round2(
sum(
Object.keys(S.gear).map(function (s) {
var it = D.itemBySlug[s];
return it && it.price ? it.price * S.gear[s] : 0;
})
)
);
c.lists = lists.lists;
c.unlocked = lists.unlocked;
return c;
}
/* base (bought or array), size adjustment (adj), talent increases (inc), total (attr) and limit. */
function computeAttributes(c) {
c.base = baseAttrs();
c.size = characterSize();
c.adj = SIZE_ADJ[c.size] || {};
c.attr = {};
c.limit = {};
c.inc = {};
S.talents.forEach(function (taken) {
var t = T(taken.title);
if (t.attrChoice && taken.choice && taken.choice.attr)
c.inc[taken.choice.attr] = (c.inc[taken.choice.attr] || 0) + t.attrChoice;
/* a fixed gain such as Elevated Strength's +1 Strength */
Object.keys(t.attrGain || {}).forEach(function (a) {
c.inc[a] = (c.inc[a] || 0) + t.attrGain[a];
});
});
ATTRS.forEach(function (a) {
c.limit[a] = RULES.attrLimit + (c.adj[a] || 0);
c.attr[a] = (c.base[a] == null ? 0 : c.base[a]) + (c.adj[a] || 0) + (c.inc[a] || 0);
});
}
/* Speed, AC, EC, health and mana talents, and resource pools. */
function computeTalentBonuses(c) {
var main = anc(S.primary),
extra = anc(S.extra);
c.speed = ((main && main.speed) || 0) + ((extra && extra.speedBonus) || 0);
c.ac = 0;
c.ec = 0;
c.health = 0;
c.mana = 0;
c.res = {};
c.resLabel = {}; /* "Metamagic Point Maximum" for a pool the rules call a maximum */
/* Starting Stamina and the like hold for everyone; a talent may still name one (older rules) */
c.resMax = D.startRes.slice();
c.baseAc = null; /* the best "base Armour Class" a talent gives: { value, title } */
S.talents.forEach(function (taken) {
var t = T(taken.title);
c.speed += t.speed;
c.ac += t.ac;
if (t.baseAc && (!c.baseAc || t.baseAc > c.baseAc.value)) c.baseAc = { value: t.baseAc, title: t.title };
c.ec += t.ec;
if (t.health) c.health++;
if (t.mana) c.mana++;
t.resources.forEach(function (resource) {
c.res[resource.name] = (c.res[resource.name] || 0) + resource.amount;
if (resource.max) c.resLabel[resource.name] = resource.name + " Maximum";
});
t.resMax.forEach(function (r) {
var known = c.resMax.some(function (x) {
return x.name === r.name;
});
if (!known) c.resMax.push(r);
});
});
}
/* What taking an ancestry as the additional one costs: its own "Additional" field, else the
rule's cost. An ancestry with a price for becoming Large costs that when it makes the character
Large. */
function extraLpOf(title) {
var a = anc(title);
if (a && a.extraLpLarge != null && sizeWithExtra(title) === "Large") return a.extraLpLarge;
return a && a.extraLp != null ? a.extraLp : RULES.extraAncestryLp;
}
/* LP spent in all (lpSpent), on ancestry (ancLp, the additional ancestry included) and on the rest. */
function computeLp(c) {
c.lpSpent = S.extra ? extraLpOf(S.extra) : 0;
c.ancLp = c.lpSpent;
S.talents.forEach(function (taken) {
var t = T(taken.title);
c.lpSpent += t.cost;
if (t.isAncestry) c.ancLp += t.cost;
});
c.otherLp = c.lpSpent - c.ancLp;
}
/* null when the character meets talent t's requirement (see core/04-requirements.js for its
shape), otherwise a sentence saying what is missing. excludeId leaves one taken talent out of
the count: when checking whether that talent may stay, it must not satisfy its own requirement. */
function unmetRequirementText(t, excludeId) {
if (t.req.bad) return "Requirement not recognised: “" + t.reqText + "”";
if (!t.req.groups.length) return null;
var takenCount = talentCounts(excludeId),
ranks = rankTotals(excludeId).ranks,
lists = null /* worked out only if a "list" item asks for it */,
ancestries = [S.primary, S.extra].filter(Boolean).map(function (title) {
return title.toLowerCase();
});
function otherTalentsSome(test) {
return S.talents.some(function (taken) {
return taken.id !== excludeId && test(T(taken.title));
});
}
function holds(item) {
if (item.type === "talent") return !!takenCount[item.name.toLowerCase()];
if (item.type === "ancestry") return ancestries.indexOf(item.name.toLowerCase()) >= 0;
if (item.type === "level") return lvl() >= item.n;
if (item.type === "maximum") return resourceMaximum(item.name, excludeId) >= item.n;
if (item.type === "rank")
return (item.name === "Spellcasting" ? castingRank(ranks) : ranks[item.name] || 0) >= item.n;
if (item.type === "anyCasting")
return Object.keys(takenCount).some(function (title) {
return / spellcasting$/.test(title);
});
if (item.type === "patron")
return otherTalentsSome(function (other) {
return other.exclusivePact || /^Pact of the | Servitude$/.test(other.title);
});
if (item.type === "list") {
lists = lists || namedLists(excludeId).lists;
return (lists[item.name] || []).length > 0;
}
if (item.type === "learned")
return otherTalentsSome(function (other) {
return other.picks.some(function (pick) {
return pick.dest.toLowerCase() === item.name.toLowerCase();
});
});
return false;
}
function allOf(group) {
return group.map(itemLabel).join(" and ");
}
if (
t.req.groups.some(function (group) {
return group.every(holds);
})
)
return null;
/* one group: name only what is still missing; alternatives: name them all */
if (t.req.groups.length === 1)
return (
"Needs " +
allOf(
t.req.groups[0].filter(function (item) {
return !holds(item);
})
)
);
return "Needs " + t.req.groups.map(allOf).join(" or ");
}
/* The one reason for not adding a talent that is the same for every talent it holds for, so the
browser says it once above the list instead of on each row. */
var NO_LP = "Not enough LP";
function isLpShort(why) {
return !!why && why.indexOf(NO_LP) === 0;
}
/* A talent taken as often as it can be: not an error, so shown muted (isLimitWhy) */
function isLimitWhy(why) {
return /^(Limit reached|From level|Already taken)/.test(why || "");
}
function whyCannotAdd(t) {
var count = copiesOf(t.title),
max = maxOf(t);
if (count >= max) {
if (t.perRank) return "Limit reached: " + perRankText(t);
if (!t.perLevel)
return max === 1 ? "Already taken (can be taken once)" : "Already taken " + plural(max, "time");
var per =
t.perLevel < 1 ? "half your level" : (t.perLevel > 1 ? t.perLevel + " \u00d7 " : "") + "your level";
if (!max) return "From level " + Math.ceil(1 / t.perLevel) + " \u00b7 up to " + per;
if (t.perLevelCap && max >= t.perLevelCap)
return "Limit reached: " + plural(max, "time") + ", the most it allows";
var next = Math.ceil((max + 1) / t.perLevel);
return "Limit reached: " + per + (next <= RULES.maxLevel ? ". Next copy at level " + next : "");
}
if (t.exclusivePact) {
var other = S.talents.filter(function (taken) {
var u = T(taken.title);
return u.exclusivePact && taken.title !== t.title;
})[0];
if (other) return "You already have a pact (" + other.title + ")";
}
var r = unmetRequirementText(t, null);
if (r) return r;
if (C.lpSpent + t.cost > totalLp()) return NO_LP + " (" + (totalLp() - C.lpSpent) + " left)";
if (!t.isAncestry && C.otherLp + t.cost > totalLp() - RULES.ancestryLp)
return "Only " + (totalLp() - RULES.ancestryLp) + " LP may go to non-ancestry talents";
return null;
}
/* A starting maximum ({ attr, base, min }, Starting Stamina: 3 + Constitution, at least 3) and an
increase ({ attr, base, half, min }, Increased Stamina: 2 + half the Constitution rounded down,
at least 1) for the character's attributes. */
function resStartValue(r) {
return Math.max(r.min || 0, (r.base || 0) + (C.attr[r.attr] || 0));
}
/* An increase for one taken copy (taken may be left out: the current attributes) */
function resIncValue(r, taken) {
var a = copyAttr(taken, r.attr);
return Math.max(r.min || 0, (r.base || 0) + (r.half ? Math.floor(a / 2) : a));
}
/* How an increase is worked out, for the Stats box: "2 + ½ Con", "Con", "2 + ½ Con, minimum 1" when
the minimum applies. */
function resIncFormula(r, taken) {
var a = copyAttr(taken, r.attr),
raw = (r.base || 0) + (r.half ? Math.floor(a / 2) : a),
f = (r.base ? r.base + " + " : "") + (r.half ? "\u00bd " : "") + ABBR[r.attr];
return raw < (r.min || 0) ? f + ", minimum " + r.min : f;
}
/* For a copy from an earlier level, the value it keeps: "Con 3 at level 2"; else "" */
function copyAtText(attr, taken) {
return frozenCopy(taken)
? ABBR[attr] + " " + fmtNum(copyAttr(taken, attr)) + " at level " + taken.at.level
: "";
}
/* Increased Mana: "by your Sorcery (minimum increase of 1)", as an increase */
var MANA_INC = { attr: "Sorcery", base: 0, half: false, min: 1 };
/* Each taken copy records when it was taken: taken.at = { level, attrs }, attrs being the attributes
its amount is worked out from (Increased Health: Constitution; Increased Stamina: Constitution;
Increased Mana: Sorcery). The rules say such an increase "doesn't change if your Constitution
later increases or decreases": a copy taken at an earlier level than the character's keeps the
values it recorded, while a copy of the level being built follows the attributes. enforce()
stamps every copy, so a save from before 1.24 counts as taken at the level it was saved at. */
function attrsUsed(t) {
var out = [];
if (t.healthInc) out.push(t.healthInc.attr);
else if (t.health) out.push("Constitution");
if (t.mana) out.push("Sorcery");
t.resInc.forEach(function (r) {
out.push(r.attr);
});
return uniq(out);
}
function stampCopies() {
S.talents.forEach(function (taken) {
var t = T(taken.title);
if (!t) return;
var keep = frozenCopy(taken),
attrs = keep && taken.at.attrs ? taken.at.attrs : {};
attrsUsed(t).forEach(function (a) {
if (!keep || attrs[a] == null) attrs[a] = C.attr[a] || 0;
});
taken.at = { level: keep ? taken.at.level : lvl(), attrs: attrs };
});
}
/* Whether a copy was taken at an earlier level, so it keeps the attributes it recorded */
function frozenCopy(taken) {
return !!(taken && taken.at && taken.at.level < lvl());
}
/* The attribute a copy counts: the recorded value for a copy from an earlier level, else the current */
function copyAttr(taken, attr) {
return frozenCopy(taken) && taken.at.attrs && taken.at.attrs[attr] != null
? taken.at.attrs[attr]
: C.attr[attr] || 0;
}
/* The worn armour's Restricting after talents (Light Armour Master ignores it, Medium Armour Master
lowers it): { base, value, talents, ignored } */
function restrictingOf(arm) {
var base = arm ? propN(arm.props, "Restricting") || 0 : 0,
talents = base
? uniq(
S.talents.map(function (taken) {
return taken.title;
})
)
.map(T)
.filter(function (t) {
return t && t.restricting && t.restricting.armourType === arm.armourType;
})
: [],
ignored = talents.some(function (t) {
return t.restricting.ignore;
}),
value = ignored
? 0
: Math.max(
0,
base -
sum(
talents.map(function (t) {
return t.restricting.amount;
})
)
);
return { base: base, value: value, talents: talents, ignored: ignored };
}
/* How talents changed Restricting: "ignored: Light Armour Master", "3 − 1 Medium Armour Master",
"" when none does */
function restrictingNote(r) {
if (!r.talents.length) return "";
var names = r.talents
.map(function (t) {
return t.title;
})
.join(", ");
return r.ignored ? "ignored: " + names : r.base + " \u2212 " + (r.base - r.value) + " " + names;
}
/* A resource maximum ("Metamagic Point", "Stamina") as the talents give it, leaving out the taken
talent excludeId: fixed amounts, a starting maximum from an attribute, and increases. */
function resourceMaximum(name, excludeId) {
var total = 0,
fromAttr = false;
D.startRes.forEach(function (r) {
if (r.name !== name) return;
fromAttr = true;
total += resStartValue(r);
});
S.talents.forEach(function (taken) {
if (taken.id === excludeId) return;
var t = T(taken.title);
t.resources.forEach(function (r) {
if (r.name === name) total += r.amount;
});
t.resMax.forEach(function (r) {
if (r.name === name && !fromAttr) {
fromAttr = true;
total += resStartValue(r);
}
});
t.resInc.forEach(function (r) {
if (r.name === name) total += resIncValue(r, taken);
});
});
return total;
}
/* The talent that trains a class of armour or shield ("Light Armour", "Heavy Shield"), read from
the talents' "will not impose Untrained Armour Penalty" sentences; then the old names. */
function trainingFor(cls, isShield, armourType) {
var t = cls
? D.talents.filter(function (x) {
return x.trains.indexOf(cls) >= 0;
})[0]
: null;
if (t) return t.title;
var old = isShield ? "Shield Training" : armourType ? armourType + " Armour Training" : null;
return old && T(old) ? old : null;
}
/* --- shared queries: used by several steps, the note and the checks --- */
/* What a worn armour or shield asks of the character: Strength for Heavy gear, and a training
talent (when that talent exists in the rules). Used by Starting Equipment and the stat warnings. */
function gearRequirements(it) {
/* an Arm Guard on the worn armour raises its Heavy by 1 */
var heavy = (propN(it.props, "Heavy") || 0) + (it === wornArmour() && armourPiece() ? 1 : 0),
isShield = it.shopCategory === CAT.SHIELDS,
cls = isShield
? it.shieldClass
? it.shieldClass + " Shield"
: null
: it.armourType
? it.armourType + " Armour"
: null,
training = trainingFor(cls, isShield, it.armourType);
return {
heavy: heavy,
strongEnough: !heavy || C.attr.Strength >= heavy,
training: training,
trained: !training || copiesOf(training) > 0,
isShield: isShield
};
}
/* Saving throw ranks to give out: the background's, and one more per Increased Resilience. */
function saveRankBudget() {
return (
RULES.saveRanks +
sum(
S.talents.map(function (taken) {
return T(taken.title).saveRanks || 0;
})
)
);
}
function isExpertise(name) {
return D.experts.some(function (q) {
return q.title === name;
});
}
/* A skill's or expertise's rank: bought (in S.skills or S.expertise) plus what talents give. */
function rankTotal(kind, title) {
return (S[kind][title] || 0) + (C.skillBonus[title] || 0);
}
/* The penalties the character's ancestries give (Giant Ancestry: Clumsy). */
function ancestryPenalties() {
return [anc(S.primary), anc(S.extra)]
.filter(function (a) {
return a && a.penalty;
})
.map(function (a) {
return a.penalty;
});
}
/* What those penalties take off a general skill: Clumsy lowers Crafting, Sleight of Hand and Stealth. */
function skillPenalty(title) {
return sum(
ancestryPenalties().map(function (p) {
return p.skills.indexOf(title) >= 0 ? p.amount : 0;
})
);
}
/* What lowers every attack roll: armour or a shield worn untrained, and Clumsy. { total, calc } */
function attackPenalty() {
var untrained = untrainedGear(),
out = { total: 0, calc: "" };
if (untrained) {
out.total += RULES.untrainedAttack;
out.calc += " \u2212 untrained " + untrained.title + " " + Math.abs(RULES.untrainedAttack);
}
ancestryPenalties().forEach(function (p) {
out.total -= p.amount;
out.calc += " \u2212 " + p.name + " " + p.amount;
});
return out;
}
/* A general skill's bonus: its attribute plus its rank. */
function skillBonusTotal(sk) {
return (sk.attr ? C.attr[sk.attr] : 0) + rankTotal("skills", sk.title) - skillPenalty(sk.title);
}
/* "Arcane Spell Save DC" -> "Arcane": the tradition a formula belongs to. */
function traditionOf(formulaTitle) {
return formulaTitle.replace(/ (Spell )?(Save DC|Attack Modifier)$/, "");
}
/* "Torch (10)" -> "Torch": an item name without its count or note. */
function withoutParens(label) {
return label.replace(/\s*\(.*\)\s*$/, "");
}
/* Every copy of a talent the character has taken (talents can be taken several times). */
function talentCopies(title) {
return S.talents.filter(function (taken) {
return taken.title === title;
});
}
function copiesOf(title) {
return talentCopies(title).length;
}
/* Talent titles in the order they were added, one per talent. */
function ownedTalentTitles() {
return uniq(
S.talents.map(function (taken) {
return taken.title;
})
).filter(function (x) {
return T(x);
});
}
/* Expertises the character has a rank in, bought or from talents. */
function ownedExpertise() {
return D.experts.filter(function (x) {
return S.expertise[x.title] || C.skillBonus[x.title];
});
}
function ownedItemSlugs() {
return Object.keys(S.gear)
.filter(function (q) {
return S.gear[q] > 0 && D.itemBySlug[q];
})
.sort(function (x, y) {
return compareTitles(D.itemBySlug[x], D.itemBySlug[y]);
});
}
function wornArmour() {
return S.armour && D.itemBySlug[S.armour];
}
function wornShield() {
return S.shield && D.itemBySlug[S.shield];
}
/* The owned piece that goes on top of the worn armour (Arm Guard on Light or Medium Armour), or null. */
function armourPiece() {
var arm = wornArmour();
return (
(arm &&
ownedItemSlugs()
.map(function (slug) {
return D.itemBySlug[slug];
})
.filter(function (it) {
return it.addsTo && it.addsTo.indexOf(arm.armourType) >= 0;
})[0]) ||
null
);
}
function ancOf(t) {
var mine = [S.primary, S.extra].filter(Boolean);
var hit = null;
(t.req.groups || []).forEach(function (g) {
g.forEach(function (it) {
if (it.type === "ancestry" && mine.indexOf(it.name) >= 0 && !hit) hit = it.name;
});
});
return hit;
}
function hasChoices(t) {
return !!(t.attrChoice || t.skillPractice || t.options.length || t.creature);
}
/* --- creatures a talent lets the player choose (Animal Companion) --- */
/* A creature page read for the sheet: its first line ("Large Natural Beast"), the stat fields, and
its features and actions ("Bite. As a Double Action, ..."), each { name, text }. */
function creatureInfo(slug) {
var e = D.bySlug[slug];
if (!e) return null;
var text = e.text(),
tagLine = text.indexOf("\n" + e.tags.join(" ")),
body = tagLine > 0 ? text.slice(0, tagLine) : text,
first = (/^\s*([^\n]*)/.exec(body) || [])[1] || "",
threat = field(body, "Threat"),
features = [];
/* the attribute table is published as one run of text, so the first feature may follow its last
number on the same line ("...-2-4Bite.") */
body = body.replace(/(\d)([A-Z][A-Za-z\u2019' -]{1,40}\.(?:\s|$))/g, "$1\n$2");
body.split("\n").forEach(function (line) {
var m = /^([A-Z][A-Za-z\u2019' -]{1,40})\.(?:\s+(.+))?$/.exec(line.trim());
if (m && line.indexOf(C2) < 0) features.push({ name: m[1], text: (m[2] || "").trim() });
});
return {
slug: slug,
title: e.title,
kindLine: /Beast|Creature|Humanoid|Undead|Spirit/.test(first) ? first.trim() : "",
threat: threat != null && /^\d+$/.test(threat) ? +threat : null,
hp: parseInt(field(body, "HP"), 10),
armour: field(body, "Armour") || "",
evasion: field(body, "Evasion") || "",
speed: field(body, "Speed") || "",
features: features
};
}
/* The creatures a talent's choice may take, by title: pages tagged creature, beast and the kind
("natural", "magical"). allowed is false for one over the Threat Level or with none in the rules. */
function creatureOptions(t) {
var spec = t.creature,
kindTag = spec.kind.toLowerCase();
return Object.keys(D.bySlug)
.filter(function (slug) {
var e = D.bySlug[slug];
return e.has("creature") && e.has("beast") && e.has(kindTag);
})
.map(function (slug) {
var info = creatureInfo(slug);
info.allowed =
info.threat != null &&
(spec.orLower ? info.threat <= spec.maxThreat : info.threat === spec.maxThreat);
return info;
})
.sort(function (x, y) {
return y.allowed - x.allowed || x.title.localeCompare(y.title);
});
}
/* The chosen creatures, one per taken copy that has one: { talent, taken, info }. */
function chosenCreatures() {
var out = [];
S.talents.forEach(function (taken) {
var t = T(taken.title),
slug = t.creature && taken.choice && taken.choice.creature;
var info = slug && creatureInfo(slug);
if (info) out.push({ talent: t, taken: taken, info: info });
});
return out;
}
/* A talent without a tree or group: the group is not listed in Add Talents; the tree sorts last. */
var OTHER_GROUP = "Other Talents",
OTHER_TREE = "Other Talents";
/* The talent group, always ending in "Talents" whatever the page wrote ("Combat", "Combat Talent"). */
function groupOf(t) {
if (t.isAncestry) return "Ancestry Talents";
var g = (t.group || "").trim();
if (!g) return OTHER_GROUP;
return g.replace(/ Talents?$/, "") + " Talents";
}
/* The tree a talent is listed under. An ancestry talent goes under its ancestry ("Dwarf Talents");
one shared by several ancestries keeps the tree name its page gives. */
function treeOf(t) {
if (t.isAncestry) {
var an = ancOf(t);
if (an) return an + " Talents";
}
var tr = (t.tree || "").replace(/\s+/g, " ").trim();
if (!tr) return t.isAncestry ? "Ancestry Talents" : OTHER_TREE;
return t.isAncestry && /Ancestry/.test(tr) && !/,|&/.test(tr) ? tr + " Talents" : tr;
}
/* True when the Spells & Techniques step has something to choose or prepare. */
function hasAbilityPicks() {
return (
S.talents.some(function (taken) {
return T(taken.title).picks.length > 0;
}) || preparedSpecs().length > 0
);
}
function preparedSpecs() {
var out = [],
seen = {};
S.talents.forEach(function (taken) {
var t = T(taken.title);
if (t.prepared && !seen[t.prepared.dest]) {
seen[t.prepared.dest] = 1;
out.push(t.prepared);
}
});
return out;
}
/* S.picks is keyed "<talent id>:<pick index>": which choice of which talent copy the items fill. */
function pickKey(id, index) {
return id + ":" + index;
}
function pickTalent(key) {
return takenById(key.split(":")[0]);
}
function pickSpec(key) {
var taken = pickTalent(key),
t = taken && T(taken.title);
return (t && t.picks[+key.split(":")[1] ]) || null;
}
/* How many items a pick still needs: the chosen alternative's total minus what is picked. */
function pickNeeded(spec, pick) {
var alt = spec.alts[(pick && pick.alt) || 0] || spec.alts[0],
total = sum(
alt.map(function (p) {
return p.n;
})
);
return Math.max(0, total - ((pick && pick.items) || []).length);
}
/* Brings S back in line with the rules after any change, so the render functions only read it:
drops talents whose requirements are no longer met, then picks, prepared spells, choices and
worn gear that no longer apply, and fills in the empty records the form edits.
Returns the titles of talents it removed. */
function enforce() {
cleanPacks();
var removed = removeInvalidTalents();
C = compute();
cleanPicks();
cleanPrepared();
cleanChoices();
cleanWornGear();
C = compute();
stampCopies();
saveState(S);
return uniq(removed);
}
/* What the last enforce() changed, for its message: renamed ("Runic Shield → Shield Runes"), and
removed talents by reason: gone (no longer in the rules), limit (over how often it can be taken)
and req (a requirement or a second pact). */
var lastFixes = { renamed: [], gone: [], limit: [], req: [] };
/* What enforce() changed, one part per kind: { label, items, tail }. A talent renamed and then
removed in the same check is told only as removed; copies over a limit are one part, their LP
added up. */
function fixParts() {
var f = lastFixes,
parts = [],
removedTitles = f.gone.concat(f.limit, f.req),
renamed = uniq(f.renamed).filter(function (line) {
return removedTitles.indexOf(line.split(" \u2192 ").pop()) < 0;
});
if (renamed.length) parts.push({ label: "Renamed in the rules:", items: renamed, tail: "" });
if (f.gone.length) parts.push({ label: "No longer in the rules, removed:", items: uniq(f.gone), tail: "" });
var counts = {},
order = [],
lp = 0;
f.limit.forEach(function (title) {
if (!counts[title]) order.push(title);
counts[title] = (counts[title] || 0) + 1;
});
var limited = order.map(function (title) {
var t = T(title);
lp += t ? t.cost * counts[title] : 0;
return { name: title + " \u00d7" + counts[title], note: limitText(t) };
});
if (limited.length)
parts.push({
label: "Over the limit, removed:",
items: limited,
tail: lp ? lp + " LP back to spend." : ""
});
if (f.req.length)
parts.push({ label: "Requirements no longer met, removed:", items: uniq(f.req), tail: "" });
return parts;
}
function fixItemText(it) {
return typeof it === "string" ? it : it.name + " (" + it.note + ")";
}
/* The parts as sentences, for a plain-text message */
function fixLines() {
return fixParts().map(function (p) {
return p.label + " " + p.items.map(fixItemText).join("; ") + "." + (p.tail ? " " + p.tail : "");
});
}
function removedMessage() {
return fixLines().join(" ");
}
/* The parts as HTML for a toast: a bold label each, a name never broken across lines */
function fixHtml() {
return fixParts()
.map(function (p) {
return (
'<div class="lcc-fixline"><b>' +
esc(p.label) +
"</b> " +
p.items
.map(function (it) {
return typeof it === "string"
? '<span class="lcc-nw">' + esc(it) + "</span>"
: '<span class="lcc-nw">' + esc(it.name) + "</span> (" + esc(it.note) + ")";
})
.join("; ") +
"." +
(p.tail ? " " + esc(p.tail) : "") +
"</div>"
);
})
.join("");
}
/* Whether the last enforce() removed any talent (for Undo) */
function fixRemoved() {
return lastFixes.gone.length + lastFixes.limit.length + lastFixes.req.length > 0;
}
/* How often a talent can be taken now: "up to half your level: 2 at level 4", "once" */
function perRankText(t) {
return (t.perRank.half ? "half your " : "your ") + t.perRank.name + " Rank";
}
function limitText(t) {
if (!t) return "";
var max = maxOf(t);
if (t.perRank) return "up to " + perRankText(t) + ": " + max + " now";
if (!t.perLevel) return max === 1 ? "once" : "up to " + plural(max, "time");
if (t.perLevelCap && max === t.perLevelCap) return "up to " + plural(max, "time");
return (
"up to " +
(t.perLevel < 1 ? "half your level" : (t.perLevel > 1 ? t.perLevel + " \u00d7 " : "") + "your level") +
": " +
max +
" at level " +
lvl()
);
}
/* The first talent that breaks a rule: taken too often, a second exclusive pact, or an unmet
requirement. Removing one can invalidate another, so this repeats until none is left. */
function firstInvalidTalent() {
var seenPact = false,
counts = {};
for (var i = 0; i < S.talents.length; i++) {
var taken = S.talents[i],
t = T(taken.title);
counts[t.title] = (counts[t.title] || 0) + 1;
if (counts[t.title] > maxOf(t)) return taken;
if (t.exclusivePact) {
if (seenPact) return taken;
seenPact = true;
}
if (unmetRequirementText(t, taken.id)) return taken;
}
return null;
}
/* The RENAMED pair for an old name or slug ("Rune of Health", "rune-of-health") when the rules
have the new name and not the old one: { from, to } with the titles; null otherwise. */
function renamed(nameOrSlug) {
var key = String(nameOrSlug || "")
.toLowerCase()
.replace(/-/g, " ");
if (D.byTitle[key] || D.bySlug[nameOrSlug]) return null;
for (var i = 0; i < RENAMED.length; i++) {
var e = D.byTitle[RENAMED[i][1].toLowerCase()];
if (RENAMED[i][0].toLowerCase() === key && e) return { from: RENAMED[i][0], to: e.title, slug: e.slug };
}
return null;
}
function renamedTitle(name) {
var r = renamed(name);
return r ? r.to : null;
}
/* Gives renamed talents, picks and prepared spells their new names. Returns "Old is now New" lines. */
function applyRenames() {
var done = [];
S.talents.forEach(function (taken) {
var r = T(taken.title) ? null : renamed(taken.title);
if (r && T(r.to)) {
done.push(r.from + " \u2192 " + r.to);
taken.title = T(r.to).title;
}
});
var renameList = function (slugs) {
return (slugs || []).map(function (s) {
var r = renamed(s);
if (!r) return s;
done.push(r.from + " \u2192 " + r.to);
return r.slug;
});
};
Object.keys(S.picks).forEach(function (k) {
if (S.picks[k] && S.picks[k].items) S.picks[k].items = renameList(S.picks[k].items);
});
Object.keys(S.prepared || {}).forEach(function (k) {
S.prepared[k] = renameList(S.prepared[k]);
});
return uniq(done);
}
/* Drops talents the rules no longer have, then talents that break a rule. Returns their titles. */
function removeInvalidTalents() {
lastFixes = { renamed: applyRenames(), gone: [], limit: [], req: [] };
var removed = [];
S.talents = S.talents.filter(function (taken) {
if (T(taken.title)) return true;
removed.push(taken.title);
lastFixes.gone.push(taken.title);
return false;
});
for (var guard = 0; guard < 200; guard++) {
var bad = firstInvalidTalent();
if (!bad) break;
removed.push(bad.title);
var count = S.talents.filter(function (taken) {
return taken.title === bad.title;
}).length;
lastFixes[count > maxOf(T(bad.title)) ? "limit" : "req"].push(bad.title);
S.talents = S.talents.filter(function (taken) {
return taken !== bad;
});
}
return removed;
}
/* Every pick of every talent has a record; items outside the pick's pool are dropped. */
function cleanPicks() {
Object.keys(S.picks).forEach(function (k) {
if (!pickSpec(k)) delete S.picks[k];
});
S.talents.forEach(function (taken) {
var t = T(taken.title);
t.picks.forEach(function (spec, si) {
var key = pickKey(taken.id, si),
pick = (S.picks[key] = S.picks[key] || { alt: 0, items: [] }),
pool = poolFor(spec, t);
if (!(pick.alt >= 0 && pick.alt < spec.alts.length))
pick.alt = 0; /* also a record written without one */
pick.items = (pick.items || []).filter(function (s) {
return pool.indexOf(s) >= 0;
});
});
});
}
/* Every prepared list the character has exists; spells no longer in its pool are dropped. */
function cleanPrepared() {
var specs = preparedSpecs();
Object.keys(S.prepared).forEach(function (dest) {
var has = specs.some(function (p) {
return p.dest === dest;
});
if (!has) delete S.prepared[dest];
});
specs.forEach(function (ps) {
var pool = preparedPool(ps);
S.prepared[ps.dest] = (S.prepared[ps.dest] || []).filter(function (s) {
return pool.indexOf(s) >= 0;
});
});
}
/* An attribute chosen for a talent is cleared if it would go over the attribute's limit. */
function cleanChoices() {
S.talents.forEach(function (taken) {
var t = T(taken.title);
taken.choice = taken.choice || {};
var attr = t.attrChoice && taken.choice.attr;
if (attr && C.attr[attr] > C.limit[attr]) {
taken.choice.attr = "";
taken.choice.attrWas =
attr; /* told in the To do (another talent such as Elevated Strength filled it) */
}
/* a creature the rules no longer allow (gone, or its Threat Level now too high) is cleared */
var creature = taken.choice.creature;
if (
creature &&
!(
t.creature &&
creatureOptions(t).some(function (x) {
return x.slug === creature && x.allowed;
})
)
)
taken.choice.creature = "";
});
}
/* Worn armour and the carried shield must still be owned. */
function cleanWornGear() {
var owns = function (slug) {
return S.gear[slug] > 0 && D.itemBySlug[slug];
},
armour = S.armour && owns(S.armour);
if (S.armour && !(armour && armour.shopCategory === CAT.ARMOUR && armour.armour != null && !armour.addsTo))
S.armour = "";
if (S.shield && !(owns(S.shield) && D.itemBySlug[S.shield].shopCategory === CAT.SHIELDS)) S.shield = "";
}
function takenById(id) {
return S.talents.filter(function (taken) {
return String(taken.id) === String(id);
})[0];
}
/* Ranks bought in one of S.saves, S.skills or S.expertise. */
function ranksSpent(kind) {
var store = S[kind] || {};
return sum(
Object.keys(store).map(function (k) {
return store[k] || 0;
})
);
}
/* Gold not yet spent, in gp, to two decimals. */
function goldLeft() {
return S.unlimitedGold ? RULES.gold : round2(RULES.gold - C.goldSpent);
}
/* What the shop may still sell: everything with Unlimited Funds on */
function buyLimit() {
return S.unlimitedGold ? Infinity : goldLeft();
}
function shortOption(o) {
var x = String(o || "")
.replace(/^\(?[a-z]\)\s*/, "")
.trim(),
m = /^([^.:]{2,32})[.:]\s/.exec(x);
return m ? m[1] : x.length > 60 ? x.slice(0, 57) + "\u2026" : x;
}
/* A wikilink to a rules page when it exists ([ [Title] ] or [ [Title|label] ]); otherwise plain text. */
function mdLink(title, label) {
var e = D.byTitle[String(title).toLowerCase()];
if (!e) return label || title;
return OB + e.title + (label && label !== e.title ? "|" + label : "") + CB;
}
function slugLink(slug) {
var e = D.bySlug[slug];
return e ? noteLink(e.title) : slug;
}
/* --- names: the NPCs that have one, {name} in texts, file names --- */
/* S.npcs and S.story are always complete (see upgradeState in core/05-state.js). */
function npcList() {
return S.npcs.filter(function (n) {
return n && String(n.name || "").trim();
});
}
/* Fills {name} placeholders; once the character has a name it also replaces "your character". */
function nameHint(text) {
var name = S.name.trim();
if (name) text = text.replace(/\byour character\b/g, name).replace(/\bYour character\b/g, name);
return text
.replace(/\{Name\}/g, name || "your character")
.replace(/\{name\}/g, name || "your character")
.replace(/^your character/, "Your character");
}
function namePart(x) {
return String(x || "")
.toLowerCase()
.replace(/[\\\/:*?"<>|#^\x5B\x5D.,']/g, "")
.trim()
.replace(/\s+/g, "_");
}
/* Base for note and folder names inside the zip: name_player (no level, so links survive levelling up). */
function fileBase() {
return [namePart(S.name) || "character", namePart(S.player)].filter(Boolean).join("_");
}
/* The stats or story note's name without ".md", as links to it are written. */
function noteName(kind) {
return fileBase() + NOTE_FILES[kind].replace(/\.md$/, "");
}
/* Base for downloaded files (zip, cheat sheet): name_level_player. */
function zipBase() {
return [namePart(S.name) || "character", String(lvl()), namePart(S.player)].filter(Boolean).join("_");
}
/* --- point buy --- */
/* Keeps saved point-buy values inside the allowed range (the cost table can change). */
function clampPb() {
ATTRS.forEach(function (x) {
var v = S.pb[x] || 0;
if (v < RULES.pbMin || v > RULES.pbMax) S.pb[x] = Math.max(RULES.pbMin, Math.min(RULES.pbMax, v));
});
}
function pbSpent() {
return sum(
ATTRS.map(function (x) {
return RULES.pbCost[String(S.pb[x] || 0)] || 0;
})
);
}
/* Pick data: which spells and techniques a talent's pick may take, what is already taken, and the
prepared-spell slots. Used by enforce(), the Spells & Techniques step, loading, the checks and the
note. Part of App(root); shared state in app/01-main.js. */
/* Whether the rules page slug is of the kind a pick asks for (tag, cantrip or not, level). */
function matchKind(slug, k) {
var e = D.bySlug[slug];
if (!e || !e.has(k.tag)) return false;
/* "Greater Metamagic option": one the Greater Metamagic page lists (or does not); the page was
called Greater Metamagic Options until 2026-12-21 */
var listed = function (title) {
var page = D.byTitle[title.toLowerCase()] || D.byTitle[title.toLowerCase().replace(/ options?$/, "")];
return !!page && page.links.indexOf(slug) >= 0;
};
if (k.within && !listed(k.within)) return false;
if (k.notWithin && listed(k.notWithin)) return false;
if (k.tag === "spell" && k.cantrip != null && e.has("cantrip") !== k.cantrip) return false;
/* a spell without a level tag is offered at every level */
if (k.level && spellLevel(e) && spellLevel(e) !== k.level) return false;
return true;
}
/* The slugs a pick may choose from: the talent's own links, everything the character has
unlocked, or a named list, narrowed to the kinds the pick allows. */
function poolFor(spec, t) {
var base =
spec.pool.type === "own"
? t.pickLinks
: spec.pool.type === "unlocked"
? C.unlocked
: C.lists[spec.pool.list] || [];
var kinds = [];
spec.alts.forEach(function (a) {
a.forEach(function (p) {
kinds.push(p.kind);
});
});
return base.filter(function (s) {
return kinds.some(function (k) {
return matchKind(s, k);
});
});
}
/* The slugs other picks have already put into the same place (a spellbook, a list of known
techniques), so this pick does not offer them again. */
function destTaken(dest, exceptKey) {
var out = {};
Object.keys(S.picks).forEach(function (k) {
if (k === exceptKey) return;
var spec = pickSpec(k);
if (spec && spec.dest.toLowerCase() === dest.toLowerCase())
(S.picks[k].items || []).forEach(function (s) {
out[s] = 1;
});
});
return out;
}
/* The spells that can be prepared: what the picks put into the spellbook, or else every spell
on the list the character casts from. */
function preparedPool(ps) {
if (/spellbook/i.test(ps.from)) {
var all = [];
Object.keys(S.picks).forEach(function (k) {
var spec = pickSpec(k);
if (spec && spec.dest.toLowerCase() === ps.from.toLowerCase()) all = all.concat(S.picks[k].items || []);
});
return uniq(all);
}
return (C.lists[ps.from] || []).filter(function (s) {
var e = D.bySlug[s];
return e && e.has("spell");
});
}
/* Extra prepared slots from Spell Memory talents for this list: [{title, n}] in the order taken. */
function memoryBonus(ps) {
var byTitle = {},
out = [];
S.talents.forEach(function (taken) {
var t = T(taken.title);
if (!t.memory || t.memory.dest.toLowerCase() !== ps.dest.toLowerCase()) return;
if (!byTitle[t.title]) out.push((byTitle[t.title] = { title: t.title, n: 0 }));
byTitle[t.title].n += t.memory.n;
});
return out;
}
/* Prepared slots: base + attribute + rank + Spell Memory. */
function preparedMax(ps) {
return (
ps.base +
(C.attr[ps.attr] || 0) +
(C.ranks[ps.rank] || 0) +
sum(
memoryBonus(ps).map(function (m) {
return m.n;
})
)
);
}
function memSources(ps) {
return memoryBonus(ps)
.map(function (m) {
return " + " + esc(m.title) + " " + m.n;
})
.join("");
}
/* Slots a prepared spell takes: half for a cantrip when the list allows two cantrips per slot. */
function cantripWeight(ps, slug) {
var e = D.bySlug[slug];
return ps.cantripHalf && e && e.has("cantrip") ? 0.5 : 1;
}
function preparedUsed(ps, list) {
return sum(
list.map(function (s) {
return cantripWeight(ps, s);
})
);
}
/* The heading a picked item is listed under. The keys are sorted as text and give the order:
"0" cantrips, "1" to "9" spell levels, "9z" spells without a level, "m..." techniques and
other kinds, "z" anything unknown. */
function itemGroup(s) {
var e = D.bySlug[s];
if (!e) return { key: "z", label: "Other" };
if (e.has("spell")) {
var level = spellLevel(e);
if (e.has("cantrip")) return { key: "0", label: "Cantrips" };
if (level) return { key: String(level), label: ordinalTag(level) + " Level Spells" };
return { key: "9z", label: "Spells" };
}
var kind = PICK_KINDS.filter(function (k) {
return matchKind(s, k);
})[0];
return kind ? { key: "m" + kind.label, label: kind.plural } : { key: "m", label: "Options" };
}
/* The slugs as [{label, items}], groups in itemGroup's order and items by title. */
function grouped(list) {
var g = {},
order = [];
list.forEach(function (s) {
var k = itemGroup(s);
if (!g[k.key]) {
g[k.key] = { label: k.label, items: [] };
order.push(k.key);
}
g[k.key].items.push(s);
});
order.sort();
return order.map(function (k) {
var x = g[k];
x.items.sort(function (p, q) {
return D.bySlug[p].title.localeCompare(D.bySlug[q].title);
});
return x;
});
}
/* Gear data: weights, item names, premade packs, leftover coins and gems, carrying capacity.
Used by the Starting Equipment step, the stats, loading and the note. Part of App(root); shared
state in app/01-main.js. */
function itemKg(it) {
var m = /([\d.]+)\s*(kg|g|grams?|stacks?)\b/i.exec(String((it && it.weight) || ""));
if (!m) return null;
if (/^kg$/i.test(m[2])) return +m[1];
return /^g/i.test(m[2]) ? +m[1] / 1000 : +m[1] * RULES.stackKg;
}
/* The weight of n of an item as text: in grams when the rules give it in grams (gemstones). */
function weightTxt(it, n) {
var kg = itemKg(it) * n;
return /[\d.]\s*g(rams?)?\b/i.test(it.weight) ? Math.round(kg * 1000) + " g" : kgTxt(kg);
}
/* An item's name with links to its rules pages, for the page and for the note. A sized gemstone
has no page of its own, so its size and its stone link to theirs ("3 Karat Ruby"). */
function itemNameHtml(it) {
return it.karat
? it.karat + " " + linkHtml("Karat") + " " + linkHtml(it.gem)
: linkHtml(it.slug, it.title);
}
function itemNameMd(it) {
if (it.karat) return it.karat + " " + mdLink("Karat") + " " + mdLink(it.gem);
return D.bySlug[it.slug] ? slugLink(it.slug) : it.title;
}
/* Shop order: by title; gemstones by stone, each stone's dust before its sizes. */
function compareShopItems(p, q) {
if (p.gem && q.gem) return p.gem.localeCompare(q.gem) || p.karat - q.karat;
return compareTitles(p, q);
}
/* --- premade packs ---
A pack is a shortcut: buying it adds everything it lists to the gear at the normal prices, and
from then on those are ordinary items. S.packs remembers which packs were bought, so each can
be bought once and removed again. */
/* A pack's contents as [{label, name, slug, count}]: slug is the shop item ("" when the shop does
not sell it), count how many the pack holds ("Torch (10)" is 10). */
function packEntries(it) {
return ((it && it.contents) || []).map(function (c) {
var nm = withoutParens(c),
count = /\((\d+)\)\s*$/.exec(c),
shop = D.items.filter(function (x) {
return x.shopCategory !== CAT.PACKS && x.title.toLowerCase() === nm.toLowerCase();
})[0];
return { label: c, name: nm, slug: shop ? shop.slug : "", count: count ? +count[1] : 1 };
});
}
/* What buying the pack adds to the gear, as { slug: count }. */
function packGear(pack) {
var gear = {};
packEntries(pack).forEach(function (entry) {
if (entry.slug) gear[entry.slug] = (gear[entry.slug] || 0) + entry.count;
});
return gear;
}
/* What the pack costs: its items at their normal prices. */
function packPrice(pack) {
var gear = packGear(pack);
return round2(
sum(
Object.keys(gear).map(function (slug) {
return (D.itemBySlug[slug].price || 0) * gear[slug];
})
)
);
}
/* Contents the shop does not sell; buying the pack cannot add them. */
function packNotSold(pack) {
return packEntries(pack)
.filter(function (entry) {
return !entry.slug;
})
.map(function (entry) {
return entry.label;
});
}
/* Adds the pack's items to the gear (sign 1) or takes them away again (sign -1), never below zero:
the player may have removed some by hand since. */
function addPackGear(pack, sign) {
var gear = packGear(pack);
Object.keys(gear).forEach(function (slug) {
var n = Math.max(0, (S.gear[slug] || 0) + sign * gear[slug]);
if (n) S.gear[slug] = n;
else delete S.gear[slug];
});
}
/* Before version 1.14 a pack was one gear entry with a price of its own. Such an entry becomes
the items it holds, like a pack bought now. */
function cleanPacks() {
Object.keys(S.gear).forEach(function (slug) {
var it = D.itemBySlug[slug];
if (!it || it.shopCategory !== CAT.PACKS) return;
delete S.gear[slug];
addPackGear(it, 1);
S.packs[slug] = true;
});
Object.keys(S.packs).forEach(function (slug) {
if (!D.itemBySlug[slug]) delete S.packs[slug];
});
}
/* Your Gear in the order it is listed, on the page and in the note: items, then, as a section of
its own, the Treasure Pouch with the leftover coins and any gemstones. */
function gearGroups() {
var owned = ownedItemSlugs(),
gems = owned.filter(function (slug) {
return isGem(D.itemBySlug[slug]);
});
return {
items: owned.filter(function (slug) {
return gems.indexOf(slug) < 0;
}),
gems: gems.sort(function (p, q) {
return compareShopItems(D.itemBySlug[p], D.itemBySlug[q]);
}),
coins: coinSplit()
};
}
function isGem(it) {
return !!(
it &&
it.tags &&
(it.tags.indexOf("gemstone") >= 0 || it.tags.indexOf("gem") >= 0 || it.tags.indexOf("treasure") >= 0)
);
}
function coinKg(title) {
var e = D.byTitle[title.toLowerCase()],
m = e && /Weight\W*([\d.]+)\s*(kg|grams?|g)\b/i.exec(e.text());
return m ? (/kg/i.test(m[2]) ? +m[1] : +m[1] / 1000) : DEFAULT_COIN_KG;
}
function coinSplit() {
var c = Math.max(0, Math.round(goldLeft() * 100));
return [
{ title: "Gold Coin", n: Math.floor(c / 100), gp: 1 },
{ title: "Silver Coin", n: Math.floor((c % 100) / 10), gp: 0.1 },
{ title: "Copper Coin", n: c % 10, gp: 0.01 }
]
.filter(function (coin) {
return coin.n > 0;
})
.map(function (coin) {
return { title: coin.title, n: coin.n, kg: coinKg(coin.title), gp: coin.gp };
});
}
/* What the Treasure Pouch weighs and is worth, for its coins, its gemstones and both together.
gear is gearGroups(). A gemstone without a price counts as 0 gp. */
function pouchTotals(gear) {
var coins = {
kg: sum(
gear.coins.map(function (coin) {
return coin.kg * coin.n;
})
),
gp: round2(
sum(
gear.coins.map(function (coin) {
return coin.gp * coin.n;
})
)
)
},
gems = {
kg: sum(
gear.gems.map(function (slug) {
return (itemKg(D.itemBySlug[slug]) || 0) * S.gear[slug];
})
),
gp: round2(
sum(
gear.gems.map(function (slug) {
return (D.itemBySlug[slug].price || 0) * S.gear[slug];
})
)
)
};
return { coins: coins, gems: gems, kg: coins.kg + gems.kg, gp: round2(coins.gp + gems.gp) };
}
/* A weight that may be far under a kilogram, as text: grams below 100 g. */
/* The weight on the sum rows of the Treasure Pouch: always in kg and to the gram, so the coins
and the gemstones visibly add up to the pouch ("0.78 kg" + "0.004 kg" = "0.784 kg"). */
function pouchKgTxt(kg) {
return Math.round(kg * 1000) / 1000 + "\u00a0kg";
}
function coinsKg() {
return sum(
coinSplit().map(function (x) {
return x.kg * x.n;
})
);
}
function kgTxt(v) {
return (v >= 1 || v === 0 ? Math.round(v * 10) / 10 : round2(v)) + " kg";
}
function carryCap() {
var c = RULES.carry;
return Math.max(0, c.base + c.per * (C.attr[c.attr] || 0) + talentCarry());
}
/* Carrying Capacity talents add (Elevated Strength: 12.5 kg). */
function talentCarry() {
return sum(
S.talents.map(function (taken) {
return T(taken.title).carry || 0;
})
);
}
/* The warning shown in Your Gear and in Calculated Stats while the gear weighs more than the
character can carry; "" otherwise. */
/* The same in a few words, for Calculated Stats: the full sentence is in Your Gear. */
function capacityWarningShort() {
var over = gearKg().kg - carryCap();
return over > 0 ? "Your gear weighs " + kgTxt(gearKg().kg) + ": " + kgTxt(over) + " more than you can carry." : "";
}
function capacityWarning() {
var kg = gearKg().kg,
capacity = carryCap(),
carry = RULES.carry;
if (kg <= capacity) return "";
return (
"Your gear weighs " +
kgTxt(kg) +
", more than your Carrying Capacity of " +
capacity +
" kg (" +
carry.base +
" + " +
carry.per +
" × " +
carry.attr +
"). Drop something or raise " +
carry.attr +
"."
);
}
function gearKg() {
var tot = 0,
unknown = [];
Object.keys(S.gear).forEach(function (q) {
var it = D.itemBySlug[q],
n = S.gear[q];
if (!it || !(n > 0)) return;
var w = itemKg(it);
if (w == null) unknown.push(it.title);
else tot += w * n;
});
tot += coinsKg();
return { kg: round2(tot), unknown: unknown };
}
/* Shared UI: links, page skeleton, toast, step navigation, steppers. Part of App(root); shared state in
app/01-main.js. */
function href(slug) {
return rootPath() + slug.split("/").map(encodeURIComponent).join("/");
}
function linkHtml(slugOrTitle, text, cls) {
var e = D.bySlug[slugOrTitle] || D.byTitle[String(slugOrTitle).toLowerCase()];
if (!e) return cls ? "" : esc(text || slugOrTitle);
return (
'<a class="lcc-link' +
(cls ? " " + cls : "") +
'" data-router-ignore href="' +
esc(href(e.slug)) +
'">' +
esc(text || e.title) +
"</a>"
);
}
/* The numbered form steps, in order; num is the step number shown. stepCardHtml() builds each one. */
var STEPS = [
{ id: "attr", title: "Attributes" },
{ id: "anc", title: "Ancestry" },
{ id: "bg", title: "Background" },
{ id: "tal", title: "Talents" },
{ id: "abil", title: "Spells & Techniques" },
{ id: "gear", title: "Starting Equipment" },
{ id: "stats", title: "Calculated Stats" },
{ id: "ana", title: "Character Analysis" },
{ id: "story", title: "Backstory" },
{ id: "export", title: "Save Character" }
];
STEPS.forEach(function (s, i) {
s.num = i + 1;
});
function stepById(id) {
return STEPS.filter(function (s) {
return s.id === id;
})[0];
}
/* "step 4" for texts that point at another step, so they follow the order of STEPS. */
function stepRef(id) {
return "step\u00a0" + stepById(id).num;
}
/* A step card: numbered heading with a status pill ("lcc-<id>-sub"), and a body ("lcc-<id>-body")
that the step's render function fills. bodyHtml is the body's fixed part, if it has one. */
function stepCardHtml(step, bodyHtml) {
return (
'<section class="lcc-card" id="lcc-' +
step.id +
'"><h3><span><span class="lcc-num">' +
step.num +
"</span>" +
step.title +
'</span><small id="lcc-' +
step.id +
'-sub"></small></h3><div class="lcc-body" id="lcc-' +
step.id +
'-body">' +
(bodyHtml || "") +
"</div></section>"
);
}
/* The fixed part of a step's body, for steps whose content is drawn in several independent pieces.
Each function lives in its step's file. */
var STEP_BODIES = { tal: talentsBodyHtml, gear: gearBodyHtml, export: saveBodyHtml };
/* Builds the whole form: navigation, Load Character, name and level, then one card per step. */
function skeleton() {
root.innerHTML =
'<nav class="lcc-nav" id="lcc-nav"></nav>' +
'<section class="lcc-card lcc-load" id="lcc-load">' +
loadBoxHtml() +
"</section>" +
'<section class="lcc-card" id="lcc-who"><div class="lcc-top"><div class="lcc-grid lcc-whogrid lcc-grow">' +
textFieldHtml("name", "Character name") +
textFieldHtml("player", "Player") +
'<div><label for="lcc-f-level">Level</label><div class="lcc-levelrow"><select id="lcc-f-level" data-set="level">' +
levelOptionsHtml() +
'</select><button type="button" class="lcc-levelup" data-act="levelUp">Level Up</button></div></div></div><button type="button" data-act="reset" class="lcc-reset" title="Clears everything (asks you to click twice)">Reset</button></div></section>' +
STEPS.map(function (step) {
return stepCardHtml(step, STEP_BODIES[step.id] && STEP_BODIES[step.id]());
}).join("");
watchSteps();
}
function levelOptionsHtml() {
var h = "";
for (var l = 1; l <= RULES.maxLevel; l++)
h += optionHtml(l, l + " \u00b7 " + totalLp(l) + " LP", lvl() === l);
return h;
}
function textFieldHtml(k, label, ph) {
return (
'<div><label for="lcc-f-' +
k +
'">' +
label +
'</label><input type="text" id="lcc-f-' +
k +
'" data-text="' +
k +
'" value="' +
esc(S[k]) +
'" placeholder="' +
esc(ph || "") +
'"></div>'
);
}
/* Shows a notification for ms milliseconds (TOAST_MS; normal when left out). */
function toast(html, ms) {
var el = document.getElementById("lcc-toast");
if (!el) {
el = document.createElement("div");
el.id = "lcc-toast";
el.className = "lcc-toast";
el.setAttribute("role", "status");
el.setAttribute("aria-live", "polite");
root.appendChild(el);
var pause = function () {
clearTimeout(toastTimer);
},
restart = function () {
clearTimeout(toastTimer);
toastTimer = setTimeout(hideToast, TOAST_MS.afterHover);
};
el.addEventListener("mouseenter", pause);
el.addEventListener("focusin", pause);
el.addEventListener("mouseleave", restart);
el.addEventListener("focusout", restart);
}
el.innerHTML =
'<div class="lcc-toastmsg">' +
html +
'</div><button type="button" class="lcc-toastx" data-act="closeToast" aria-label="Close notification">\u00d7</button>';
el.classList.remove("show");
void el.offsetWidth;
el.classList.add("show");
clearTimeout(toastTimer);
toastTimer = setTimeout(hideToast, ms || TOAST_MS.normal);
}
function hideToast() {
clearTimeout(toastTimer);
var el = document.getElementById("lcc-toast");
if (el) el.classList.remove("show");
}
function setSub(id, html) {
var el = document.getElementById("lcc-" + id + "-sub");
if (el) el.innerHTML = html;
}
function setStepBody(id, html) {
var el = document.getElementById("lcc-" + id + "-body");
if (el) el.innerHTML = html;
}
function statusPillHtml(ok, text) {
return '<span class="lcc-status ' + (ok ? "ok" : "todo") + '">' + esc(text) + "</span>";
}
var FIELD_SIZING = !!(window.CSS && CSS.supports && CSS.supports("field-sizing", "content"));
function autoGrow(el) {
if (FIELD_SIZING || !el.offsetParent) return;
el.style.height = "auto";
el.style.height = el.scrollHeight + 2 + "px";
}
function growAll() {
if (FIELD_SIZING) return;
Array.prototype.forEach.call(root.querySelectorAll("textarea"), autoGrow);
}
function renderAll() {
C = compute();
renderAttrs();
renderAnc();
renderBg();
renderTalents();
renderAbilities();
renderGear();
var open = problems(); /* checked once, for the stats, the Save step and the navigation */
renderStats(open);
renderAnalysis();
renderStory();
renderCheck(open);
renderCheat();
renderNav(open);
growAll();
}
/* Step status shown in the sticky navigation, the step numbers and each card's header.
tone: "todo" (something to fix), "ok" (done) or "info" (nothing required yet);
quiet: the word is informational ("Optional", "Automatic", ...), so it is not shown as done. */
function stepStatus(id, open, allDone) {
var resting = allDone ? "ok" : "info";
if (open.length)
return {
tone: "todo",
word: "To do",
tip: open
.map(function (x) {
return x.text;
})
.join(" ")
};
if (id === "gear") {
var spent = round2(C.goldSpent);
if (goldLeft() < 0)
return { tone: "todo", word: "Over budget", tip: round2(-goldLeft()) + " gp more than your " + RULES.gold + " gp" };
if (capacityWarning())
return {
tone: "todo",
word: "Over capacity",
tip: "Gear weighs " + kgTxt(gearKg().kg) + " of " + carryCap() + " kg"
};
return spent > 0
? { tone: "ok", word: "Done", tip: S.unlimitedGold ? spent + " gp of gear, Unlimited Funds" : spent + " gp spent" }
: { tone: resting, word: "Optional", tip: "Optional", quiet: true };
}
if (id === "stats") return { tone: resting, word: "Automatic", tip: "Calculated for you", quiet: true };
if (id === "ana")
return { tone: resting, word: "Automatic", tip: "Worked out from your talents", quiet: true };
if (id === "story") {
var npcs = npcList().length;
return npcs
? { tone: "ok", word: plural(npcs, "NPC"), tip: plural(npcs, "NPC") + " listed" }
: { tone: resting, word: "Optional", tip: "Optional", quiet: true };
}
if (id === "abil" && !hasAbilityPicks())
return {
tone: resting,
word: S.talents.length ? "Not needed" : "After " + stepRef("tal"),
tip: "Appears when a talent grants spells, formulas or techniques",
quiet: true
};
return { tone: "ok", word: id === "export" ? "Ready" : "Done", tip: "Done" };
}
/* The status of every step, from one problems() check. Save Character lists every open problem.
In the navigation a step to do shows its first problem's short word ("2 LP left") when it has one. */
function stepStatuses(all) {
all = all || problems();
var open = all.filter(function (x) {
return !x.soft;
}),
byStep = {},
out = {};
all.forEach(function (x) {
(byStep[x.step] = byStep[x.step] || []).push(x);
});
STEPS.forEach(function (s) {
var own = byStep[s.id] || [],
status = stepStatus(
s.id,
s.id === "export"
? open
: own.filter(function (x) {
return !x.soft;
}),
!open.length
);
if (status.tone === "todo" && own.length && own[0].short) {
status.fullWord = status.word;
status.word = own[0].short;
}
out[s.id] = status;
});
return out;
}
function navWordClass(status) {
return status.quiet ? "info" : status.tone;
}
function navItemHtml(step, status) {
return (
'<li><button type="button" class="lcc-navitem" data-act="goto" data-to="' +
step.id +
'" title="' +
esc(status.tip) +
'"><span class="lcc-navstep ' +
status.tone +
'">' +
step.num +
'</span><span class="lcc-navlabel">' +
esc(step.title) +
'</span><span class="lcc-navword ' +
navWordClass(status) +
'">' +
esc(status.word) +
"</span></button></li>"
);
}
/* On small screens the list collapses into a "3/10 · Background" button that opens a panel. */
function navMenuHtml(statuses) {
var cur =
STEPS.filter(function (s) {
return s.id === curStep;
})[0] || STEPS[0],
status = statuses[cur.id];
var h =
'<button type="button" class="lcc-navmenu-btn" data-act="toggleNavMenu" aria-expanded="' +
(S.ui.navOpen ? "true" : "false") +
'"><span>' +
cur.num +
"/" +
STEPS.length +
" · " +
esc(cur.title) +
'</span><span class="lcc-navword lcc-menuword ' +
navWordClass(status) +
'">' +
esc(status.fullWord || status.word) +
'</span><span class="lcc-caret" aria-hidden="true"></span></button>';
if (!S.ui.navOpen) return h;
return (
h +
'<div class="lcc-navpanel">' +
STEPS.map(function (s) {
var row = statuses[s.id];
return (
'<button type="button" class="lcc-navrow" data-act="goto" data-to="' +
s.id +
'"><span class="lcc-navstep ' +
row.tone +
'">' +
s.num +
'</span><span class="lcc-navrowtext"><b>' +
esc(s.title) +
"</b><small>" +
esc(row.tone === "todo" ? row.tip : row.fullWord || row.word) +
"</small></span></button>"
);
}).join("") +
"</div>"
);
}
/* The pill in each card's header: "To do", "Done", or a grey informational word. */
function cardStatusHtml(id, status) {
var done = id === "export" || (status.tone === "ok" && !status.quiet),
cls = status.tone === "todo" ? "todo" : done ? "ok" : "opt";
return '<span class="lcc-status ' + cls + '">' + (status.fullWord || status.word) + "</span>";
}
function renderNav(openProblems) {
var statuses = stepStatuses(openProblems);
document.getElementById("lcc-nav").innerHTML =
'<ol class="lcc-navlist">' +
STEPS.map(function (s) {
return navItemHtml(s, statuses[s.id]);
}).join("") +
"</ol>" +
navMenuHtml(statuses);
STEPS.forEach(function (s) {
var n = document.querySelector("#lcc-" + s.id + " .lcc-num");
if (n) n.className = "lcc-num " + statuses[s.id].tone;
setSub(s.id, cardStatusHtml(s.id, statuses[s.id]));
});
}
/* Highlights the step being read in the navigation bar. Called whenever the step cards are rebuilt;
the previous observer is disconnected so only the current cards are watched. */
function watchSteps() {
if (!("IntersectionObserver" in window)) return;
if (stepObserver) stepObserver.disconnect();
var io = (stepObserver = new IntersectionObserver(
function (entries) {
entries.forEach(function (en) {
if (!en.isIntersecting) return;
var id = en.target.id.replace("lcc-", "");
if (id === "who") id = "attr";
if (id !== curStep) {
curStep = id;
renderNav();
}
});
},
{ rootMargin: "-25% 0px -70% 0px" }
));
root.querySelectorAll("section.lcc-card").forEach(function (sec) {
io.observe(sec);
});
}
/* ' data-a="1" data-b="x"' from {a: 1, b: "x"}: values escaped, null and undefined left out. */
function dataAttrs(data) {
return Object.keys(data || {})
.filter(function (k) {
return data[k] != null;
})
.map(function (k) {
return " data-" + k + '="' + esc(data[k]) + '"';
})
.join("");
}
/* A − value + control. o = {act, data, shown, canDown, canUp, whyDown, whyUp, labelDown, labelUp};
the buttons carry data-act=o.act, data-delta=-1/1 and o.data. whyDown/whyUp explain a disabled
button; labelDown/labelUp name the buttons for screen readers ("Decrease"/"Increase" if left out). */
function stepperHtml(o) {
var button = function (d, label, can, why) {
return (
'<button type="button" class="lcc-sbtn" data-act="' +
o.act +
'"' +
dataAttrs(o.data) +
' data-delta="' +
d +
'" aria-label="' +
esc(can || !why ? label : label + " (" + why + ")") +
'"' +
(can || !why ? "" : ' title="' + esc(why) + '"') +
(can ? "" : " disabled") +
">" +
(d < 0 ? "\u2212" : "+") +
"</button>"
);
};
return (
'<span class="lcc-stepper">' +
button(-1, o.labelDown || "Decrease", o.canDown, o.whyDown) +
"<b>" +
o.shown +
"</b>" +
button(1, o.labelUp || "Increase", o.canUp, o.whyUp) +
"</span>"
);
}
/* The Attributes, Ancestry and Background steps: point buy or standard arrays, the ancestries, and
the ranks in saves, general skills and expertise. Part of App(root); shared state in
app/01-main.js. */
/* Point-buy cost of raising an attribute from v to v + 1 (null at the maximum). */
function pbRaiseCost(v) {
return v >= RULES.pbMax ? null : (RULES.pbCost[String(v + 1)] || 0) - (RULES.pbCost[String(v)] || 0);
}
/* Points spent on (positive) or given back by (negative) an attribute at value v. */
function pbNetCost(v) {
return (RULES.pbCost[String(v)] || 0) - (RULES.pbCost["0"] || 0);
}
function renderAttrs() {
var pointBuy = S.method !== "sa",
left = RULES.pbBudget - pbSpent(),
free = RULES.pbBudget - ATTRS.length * (RULES.pbCost["0"] || 0),
oneLimit =
uniq(
ATTRS.map(function (x) {
return sgn(C.limit[x]);
})
).length === 1;
var h =
attrMethodBarHtml(pointBuy, left, free) +
attrHintHtml(pointBuy, free) +
'<div class="lcc-attrs"><div class="lcc-arow lcc-ahead"><span>Attribute</span><span class="lcc-acell">' +
(pointBuy ? "Bought" : "Value") +
'</span><span>Size</span><span title="From Increased Attribute and similar talents"><span class="lcc-hd-lg">Increased</span><span class="lcc-hd-sm">Inc.</span></span><span>Total</span></div>' +
ATTRS.map(function (x) {
return attrRowHtml(x, pointBuy ? pointBuyCellHtml(x, left) : arrayCellHtml(x), oneLimit);
}).join("") +
'</div><p class="lcc-hint lcc-alegend">Size comes from your ancestry’s size; Increased<span class="lcc-hd-sm"> (Inc.)</span> comes from talents such as Increased Attribute.</p>';
setStepBody("attr", h);
}
/* Point buy / Standard Arrays switch, with the points left or the array picker. */
function attrMethodBarHtml(pointBuy, left, free) {
var segment = function (v, label) {
var on = (S.method || "pb") === v;
return (
'<label class="' +
(on ? "on" : "") +
'"><input type="radio" name="lcc-method" data-set="method" value="' +
v +
'"' +
(on ? " checked" : "") +
"> " +
label +
"</label>"
);
};
var back = -sum(
ATTRS.map(function (x) {
return Math.min(0, RULES.pbCost[String(S.pb[x] || 0)] || 0);
})
);
return (
'<div class="lcc-bar"><div class="lcc-seg">' +
segment("pb", "Point buy") +
segment("sa", "Standard Arrays") +
"</div>" +
(pointBuy
? '<span class="lcc-pill ' +
budgetPillClass(left) +
'"><b>' +
left +
"</b> of " +
(free + back) +
" points left" +
(back ? " (" + free + " + " + back + " from lowering)" : "") +
"</span>"
: '<select data-set="saName" class="lcc-auto"><option value="">Choose an array…</option>' +
Object.keys(RULES.arrays)
.map(function (k) {
return optionHtml(k, k + " (" + RULES.arrays[k].map(sgn).join(", ") + ")", S.saName === k);
})
.join("") +
"</select>") +
"</div>"
);
}
function attrHintHtml(pointBuy, free) {
var raise = [1, 2, 3, 4, 5, 6]
.filter(function (q) {
return q <= RULES.pbMax;
})
.map(function (q) {
return sgn(q) + "\u00a0=\u00a0" + pbNetCost(q);
}),
lower = [-1, -2, -3, -4]
.filter(function (q) {
return q >= RULES.pbMin;
})
.map(function (q) {
return sgn(q) + "\u00a0=\u00a0" + -pbNetCost(q) + "\u00a0back";
});
return (
'<p class="lcc-hint">' +
(pointBuy
? "Every attribute starts at 0 and you have " +
free +
" points to raise them. Total cost per attribute: " +
raise.join(", ") +
". Lowering gives points back: " +
lower.join(", ") +
"."
: "Choose an array, then give each attribute one of its values.") +
"\u00a0" +
linkHtml(pointBuy ? "Point Buy" : "Standard Array", "How it works", "lcc-rules") +
"</p>"
);
}
/* Point buy: a stepper and a note such as "4 spent · +1 costs 2 points". */
function pointBuyCellHtml(x, left) {
var v = S.pb[x] || 0,
raiseCost = pbRaiseCost(v),
net = pbNetCost(v),
spentNote =
(net > 0 ? net + " spent" : net < 0 ? -net + " back" : "") +
(v <= RULES.pbMin ? " (min)" : raiseCost == null ? " (max)" : ""),
nextNote = raiseCost == null || left <= 0 ? "" : "+1 costs " + plural(raiseCost, "point");
return {
cell: stepperHtml({
act: "pointBuy",
data: { attr: x },
shown: sgn(v),
canDown: v > RULES.pbMin,
canUp: raiseCost != null && raiseCost <= left,
whyDown: "lowest value " + sgn(RULES.pbMin),
whyUp: raiseCost == null ? "highest value" : "not enough points left"
}),
note: [spentNote.trim(), nextNote].filter(Boolean).join(" · ")
};
}
/* Standard array: a dropdown of the array's values; values given to another attribute are disabled. */
function arrayCellHtml(x) {
var values = RULES.arrays[S.saName],
givenTo = {};
if (!values) return { cell: '<span class="lcc-muted">choose an array</span>', note: "" };
ATTRS.forEach(function (a) {
if (S.sa[a] !== "" && S.sa[a] != null) givenTo[S.sa[a] ] = a;
});
return {
cell:
'<select data-sa="' +
x +
'" class="lcc-auto" aria-label="' +
x +
'"><option value="">—</option>' +
values
.map(function (v, i) {
return optionHtml(i, sgn(v), String(S.sa[x]) === String(i), givenTo[i] && givenTo[i] !== x);
})
.join("") +
"</select>",
note: ""
};
}
function attrRowHtml(x, input, oneLimit) {
var modifier = function (v) {
return '<span class="lcc-amod' + (v ? "" : " zero") + '">' + sgn(v || 0) + "</span>";
};
return (
'<div class="lcc-arow"><span class="lcc-aname"><span>' +
linkHtml(x) +
' <span class="lcc-abbr">' +
ABBR[x] +
"</span></span>" +
(input.note ? '<small class="lcc-cost">' + esc(input.note) + "</small>" : "") +
'</span><span class="lcc-acell">' +
input.cell +
"</span>" +
modifier(C.adj[x]) +
modifier(C.inc[x]) +
'<span class="lcc-atotal"><b class="' +
(C.attr[x] > C.limit[x] ? "lcc-bad" : "") +
'">' +
sgn(C.attr[x]) +
"</b>" +
(oneLimit ? "" : "<small>limit " + sgn(C.limit[x]) + "</small>") +
"</span></div>"
);
}
function renderAnc() {
var prim = D.ancestries.filter(function (x) {
return x.primary;
});
var h =
'<div class="lcc-grid"><div><label for="lcc-f-primary">Primary ancestry</label><select id="lcc-f-primary" data-set="primary"><option value="">Choose…</option>' +
prim
.map(function (x) {
return optionHtml(x.title, x.title, S.primary === x.title);
})
.join("") +
'</select><div class="lcc-hint">Sets size, speed and lifespan.</div></div>';
/* LP left once the current additional ancestry is given back */
var lpFree = totalLp() - C.lpSpent + (S.extra ? extraLpOf(S.extra) : 0);
h +=
'<div><label for="lcc-f-extra">Additional ancestry <span class="lcc-muted">(optional)</span></label><select id="lcc-f-extra" data-set="extra"><option value="">None</option>' +
D.ancestries
.filter(function (x) {
return x.title !== S.primary;
})
.map(function (x) {
var cost = extraLpOf(x.title),
short = cost > lpFree && S.extra !== x.title;
return optionHtml(
x.title,
x.title + " · " + cost + " LP" + (short ? " (only " + Math.max(0, lpFree) + " left)" : ""),
S.extra === x.title,
short
);
})
.join("") +
'</select><div class="lcc-hint">' +
(S.extra ? esc(S.extra) + " costs " + extraLpOf(S.extra) + " LP" : "Each costs the LP shown") +
". It counts toward your " +
RULES.ancestryLp +
" LP minimum on ancestry.</div></div></div>";
var p = anc(S.primary);
if (p) {
h +=
'<div class="lcc-facts"><span><small>Size</small><b>' +
esc(C.size) +
"</b></span><span><small>Walking speed</small><b>" +
C.speed +
" m</b></span>" +
(lifespanTxt() ? "<span><small>Lifespan</small><b>" + esc(lifespanTxt()) + "</b></span>" : "") +
"</div>";
var parts = Object.keys(C.adj).map(function (k) {
return ABBR[k] + " " + sgn(C.adj[k]);
});
if (parts.length)
h +=
'<p class="lcc-hint">' +
esc(C.size) +
" size adjusts your attributes and their limits: " +
parts.join(", ") +
". Already included in " +
stepRef("attr") +
".</p>";
}
setStepBody("anc", h);
}
/* The "+1" in a rank row's Increased column: tapping it shows which talents it comes from. */
function rankIncreaseHtml(title, bonus) {
if (!bonus) return '<span class="lcc-rinc none">+0</span>';
return (
'<button type="button" class="lcc-rinc" data-act="showIncrease" data-key="' +
esc(title) +
'" title="' +
esc(incFrom(title)) +
'" aria-label="' +
esc(title + ": " + incFrom(title)) +
'">+' +
bonus +
"</button>"
);
}
/* One row of a rank table: name, bought ranks with a stepper, the increase from talents, the total.
table = { kind, cap, left, labelFn } as set up by rankTableHtml. */
function rankRowHtml(entry, table) {
var kind = table.kind,
cap = table.cap,
bought = S[kind][entry.title] || 0,
bonus = kind === "saves" ? C.ranks[entry.title] || 0 : C.skillBonus[entry.title] || 0,
attribute = kind !== "expertise" && entry.attr ? C.attr[entry.attr] : 0,
penalty = kind === "skills" ? skillPenalty(entry.title) : 0,
/* At level 1 the cap includes ranks from talents. */
atCap = cap && (bought >= cap || (lvl() <= 1 && bought + bonus >= cap));
return (
'<div class="lcc-rank inc' +
(bought ? " on" : "") +
'"><span class="lcc-rname">' +
linkHtml(entry.title, table.labelFn ? table.labelFn(entry) : entry.title) +
(entry.attr && kind !== "saves" ? ' <span class="lcc-abbr">' + ABBR[entry.attr] + "</span>" : "") +
(penalty ? ' <span class="lcc-abbr">\u2212' + penalty + "</span>" : "") +
"</span>" +
stepperHtml({
act: "rank",
data: { kind: kind, key: entry.title },
shown: bought,
canDown: bought > 0,
canUp: table.left > 0 && !atCap,
whyDown: "already 0",
whyUp: atCap ? "maximum rank " + cap : "no ranks left"
}) +
rankIncreaseHtml(entry.title, bonus) +
'<b class="lcc-rtotal">' +
sgn(attribute + bought + bonus - penalty) +
"</b></div>"
);
}
/* A rank table with more rows than this repeats its "ranks left" pill below it on phones. */
var LONG_RANK_LIST = 8;
var RANK_TABLE_HEAD =
'<div class="lcc-rank lcc-rhead inc"><span></span><span>Ranks</span>' +
'<span title="From Skill Practice and similar talents"><span class="lcc-hd-lg">Increased</span><span class="lcc-hd-sm">Inc.</span></span>' +
"<span>Total</span></div>";
/* A table of ranks to buy (kind: "saves", "skills" or "expertise"), in two columns when it has more
than three rows and otherwise one column as wide as the card, under a "N of M ranks left" pill.
cap = the highest rank allowed at creation (0 for none); labelFn gives a row a shorter name than
its title. */
function rankTableHtml(kind, list, cap, totalRanks, labelFn) {
var left = totalRanks - ranksSpent(kind),
table = { kind: kind, cap: cap, left: left, labelFn: labelFn },
half = Math.ceil(list.length / 2),
columns = list.length > 3 ? [list.slice(0, half), list.slice(half)] : [list],
leftPill =
'<span class="lcc-pill ' +
budgetPillClass(left) +
'"><b>' +
left +
"</b> of " +
totalRanks +
" ranks left</span>";
return (
'<div class="lcc-subhead">' +
leftPill +
(cap ? '<span class="lcc-muted">The maximum rank at character creation is ' + cap + ".</span>" : "") +
"</div>" +
(list.length
? '<div class="lcc-ranks' +
(columns.length > 1 ? " two" : "") +
'">' +
columns
.map(function (column, i) {
return (
'<div class="lcc-rcol' +
(i ? " second" : "") +
'">' +
RANK_TABLE_HEAD +
column
.map(function (entry) {
return rankRowHtml(entry, table);
})
.join("") +
"</div>"
);
})
.join("") +
"</div>" +
/* on a phone a long list scrolls the pill above it out of sight */
(list.length > LONG_RANK_LIST ? '<div class="lcc-subhead lcc-subfoot">' + leftPill + "</div>" : "")
: "")
);
}
function renderBg() {
var h =
"<h4>Saving Throws " +
linkHtml("Saving Throw", "rules", "lcc-rules") +
"</h4>" +
rankTableHtml("saves", D.saves, 0, saveRankBudget(), function (x) {
return x.attr;
});
h +=
"<h4>General Skills " +
linkHtml("General Skill", "rules", "lcc-rules") +
"</h4>" +
rankTableHtml("skills", D.skills, RULES.skillCap, RULES.skillRanks) +
'<p class="lcc-hint lcc-alegend">Increased (Inc.) comes from talents such as Skill Practice; choose its skills on the talent card in ' +
stepRef("tal") +
". Click or tap a value to see where it comes from.</p>";
var ranked = ownedExpertise();
var eUsed = ranksSpent("expertise");
h +=
"<h4>Expertise " +
linkHtml("Expertise", "rules", "lcc-rules") +
"</h4>" +
rankTableHtml("expertise", ranked, RULES.expCap, RULES.expRanks);
h +=
'<div class="lcc-addexp"><label for="lcc-addexp">Add an expertise</label><select id="lcc-addexp" data-addexp="1"' +
(eUsed < RULES.expRanks ? "" : " disabled") +
'><option value="">' +
(eUsed < RULES.expRanks ? "Choose from " + D.experts.length + " expertises\u2026" : "All ranks used") +
"</option>" +
D.experts
.filter(function (x) {
return ranked.indexOf(x) < 0;
})
.map(function (x) {
return optionHtml(x.title, x.title);
})
.join("") +
"</select>" +
(eUsed < RULES.expRanks ? "" : '<div class="lcc-hint">Lower an expertise to add a different one.</div>') +
"</div>";
setStepBody("bg", h);
}
/* The Talents step: taken talents, their choices, and the Add Talents browser. Part of App(root); shared
state in app/01-main.js. */
/* The fixed part of this step (see STEP_BODIES): LP meter, taken talents, and the Add Talents browser with
its search and filters. */
function talentsBodyHtml() {
return (
'<div id="lcc-lp"></div><div id="lcc-mine"></div><div id="lcc-full"></div><div id="lcc-add"><h4>Add Talents</h4><div class="lcc-bar lcc-filters"><input type="search" id="lcc-q" placeholder="Search talents…" title="Searches talent names, trees and rules text" class="lcc-grow" value="' +
esc(S.ui.q) +
'"><button type="button" id="lcc-locked" class="lcc-toggle' +
(S.ui.showLocked ? " on" : "") +
'" data-act="toggleLocked" aria-pressed="' +
(S.ui.showLocked ? "true" : "false") +
'">Show locked</button><span id="lcc-treebtn"></span></div><div id="lcc-browser"></div></div>'
);
}
function lpBarHtml() {
var need = Math.max(0, RULES.ancestryLp - C.ancLp),
lpLeft = totalLp() - C.lpSpent;
var cell = function (cls, label, val) {
return '<span class="lcc-lpcell ' + cls + '"><small>' + label + "</small><b>" + val + "</b></span>";
};
return (
'<div class="lcc-lpmeter">' +
cell(
lpLeft < 0 ? "lcc-bad" : lpLeft ? (need ? "lcc-warn" : "lcc-neutral") : "lcc-ok",
lpLeft < 0 ? "LP over budget" : "LP left",
(lpLeft < 0 ? -lpLeft : lpLeft) + " of " + totalLp() + (lvl() > 1 ? " (level " + lvl() + ")" : "")
) +
cell(need ? "lcc-warn" : "lcc-ok", "Ancestry, min " + RULES.ancestryLp, C.ancLp + " LP") +
"</div>" +
(lpLeft > 0 && !need
? '<p class="lcc-hint lcc-lpnote">' +
lpLeft +
"\u00a0LP unspent; you can keep " +
(lpLeft === 1 ? "it" : "them") +
" for later.</p>"
: "")
);
}
/* Taken talents as cards: a talent without choices is shown once with a ×N copy stepper; a talent
with choices gets one card per copy. */
function talentCards() {
var cards = [],
byTitle = {};
S.talents.forEach(function (taken) {
var t = T(taken.title);
if (!hasChoices(t) && byTitle[t.title]) {
byTitle[t.title].ids.push(taken.id);
return;
}
var card = { t: t, taken: taken, ids: [taken.id] };
cards.push(card);
if (!hasChoices(t)) byTitle[t.title] = card;
});
return cards;
}
/* A to-do link to step 5 while the talent's picks are not all chosen; nothing once they are. */
function talentPickStatusHtml(card) {
var t = card.t;
if (!t.picks.length) return "";
var done = card.ids.every(function (id) {
return t.picks.every(function (spec, si) {
return !pickNeeded(spec, S.picks[pickKey(id, si)]);
});
}),
lists = esc(
uniq(
t.picks.map(function (p) {
return p.dest;
})
).join(" and ")
);
return done
? ""
: '<span class="lcc-mtpick todo">Choose its ' +
lists +
' picks in <button type="button" class="lcc-linkbtn quiet" data-act="goto" data-to="abil">' +
stepRef("abil") +
"</button>.</span>";
}
/* One taken talent: name · LP · tree, a to-do line under them while picks are missing, copy
stepper, Remove, and its choices. A talent
that may be taken more than once has the stepper from its first copy on. */
function talentCardHtml(card) {
var t = card.t,
n = card.ids.length,
lastId = card.ids[n - 1],
repeatable = n > 1 || maxOf(t) > 1,
whyNot = repeatable ? whyCannotAdd(t) : "",
meta =
(n > 1
? '<span class="lcc-nw">' +
t.cost +
'\u00a0LP each</span> <span class="lcc-nw">(' +
t.cost * n +
"\u00a0LP)</span>"
: '<span class="lcc-nw">' + t.cost + "\u00a0LP</span>") +
" · " +
esc(treeOf(t));
return (
'<div class="lcc-mytalent"><div class="lcc-mthead"><span class="lcc-mtname lcc-mtline"><b>' +
linkHtml(t.slug) +
"</b>" +
wipPillHtml(t.slug) +
'<span class="lcc-mtmeta"><span class="lcc-mtdot"> · </span>' +
meta +
"</span>" +
talentPickStatusHtml(card) +
"</span>" +
'<span class="lcc-mtactions">' +
(repeatable
? '<span class="lcc-copies">' +
stepperHtml({
act: "talentCopies",
data: { id: lastId, title: t.title },
shown: "×" + n,
canDown: true,
canUp: !whyNot,
whyUp: whyNot,
labelDown: "Remove one " + t.title,
labelUp: "Take " + t.title + " again"
}) +
"</span>"
: "") +
'<button type="button" class="lcc-remove"' +
dataAttrs({ act: n > 1 ? "removeAll" : "remove", id: lastId, title: t.title }) +
' aria-label="Remove ' +
esc(t.title) +
'">Remove' +
(n > 1 ? " all" : "") +
"</button></span></div>" +
/* at its limit the + is disabled; say why where a phone can read it, not only in a tooltip */
(repeatable && whyNot && isLimitWhy(whyNot) && t.perLevel ? '<div class="lcc-mtlimit">' + esc(whyNot) + "</div>" : "") +
choiceHtml(card.taken, t) +
"</div>"
);
}
function extraAncestryCardHtml() {
return (
'<div class="lcc-mytalent"><div class="lcc-mthead"><span class="lcc-mtname lcc-mtline"><b>' +
linkHtml(S.extra) +
'</b><span class="lcc-mtmeta"><span class="lcc-mtdot"> · </span>' +
extraLpOf(S.extra) +
"\u00a0LP · Additional ancestry</span></span></div></div>"
);
}
function renderTalents() {
document.getElementById("lcc-lp").innerHTML = lpBarHtml();
var cards = talentCards();
document.getElementById("lcc-mine").innerHTML = cards.length
? '<div class="lcc-mylist">' +
(S.extra ? extraAncestryCardHtml() : "") +
cards.map(talentCardHtml).join("") +
"</div>"
: '<p class="lcc-hint">' +
(S.primary
? "No talents selected yet. Start with your ancestry talents, as you must spend at least " +
RULES.ancestryLp +
" LP on them."
: 'No talents selected yet. <button type="button" class="lcc-linkbtn quiet" data-act="goto" data-to="anc">Pick an ancestry in ' +
stepRef("anc") +
"</button> to see your ancestry talents, as you must spend at least " +
RULES.ancestryLp +
" LP on them.") +
"</p>";
var full = C.lpSpent >= totalLp();
document.getElementById("lcc-full").innerHTML = full
? '<div class="lcc-msg lcc-okmsg">All ' +
totalLp() +
' LP are spent. Remove a talent above to choose a different one. <button type="button" class="lcc-linkbtn quiet" data-act="toggleBrowse">' +
(S.ui.browse ? "Hide talent list" : "Browse talents anyway") +
"</button></div>"
: "";
var showAdd = !full || S.ui.browse;
document.getElementById("lcc-add").style.display = showAdd ? "" : "none";
if (showAdd) renderBrowser();
}
/* The choices a taken talent asks for: an attribute, Skill Practice skills, or one option. */
function choiceHtml(taken, t) {
var h =
(t.attrChoice ? attributeChoiceHtml(taken, t) : "") +
(t.skillPractice ? skillPracticeHtml(taken, t.skillPractice) : "") +
(t.options.length ? optionChoiceHtml(taken, t) : "") +
(t.creature ? creatureChoiceHtml(taken, t) : "");
return h ? '<div class="lcc-choicebox">' + h + "</div>" : "";
}
/* Attributes that would go over their limit are disabled. */
function attributeChoiceHtml(taken, t) {
return (
"<label>Attribute to increase by " +
t.attrChoice +
'</label><select data-choice="attr" data-id="' +
taken.id +
'"><option value="">Choose…</option>' +
ATTRS.map(function (k) {
var would = C.attr[k] + (taken.choice.attr === k ? 0 : t.attrChoice);
return optionHtml(
k,
k + " (" + sgn(C.attr[k]) + ", limit " + sgn(C.limit[k]) + ")",
taken.choice.attr === k,
would > C.limit[k]
);
}).join("") +
"</select>"
);
}
/* Skill Practice: +one to a single skill, or +manyBy to several different ones. */
function skillPracticeHtml(taken, practice) {
var mode = taken.choice.mode || "one",
h =
'<div class="lcc-spchoice"><div><label>Option</label><select data-choice="mode" data-id="' +
taken.id +
'">' +
optionHtml("one", "+" + practice.one + " to one skill or expertise", mode === "one") +
optionHtml(
"many",
"+" + practice.manyBy + " to " + practice.many + " different skills or expertises",
mode === "many"
) +
"</select></div>";
if (mode === "many") {
var chosen = taken.choice.skills || [];
h += '<div class="lcc-spmany"><label>Skills (+' + practice.manyBy + " each)</label>";
for (var i = 0; i < practice.many; i++)
h += skillSelectHtml(taken, practice, chosen[i] || "", "skills", i);
h += "</div>";
} else
h +=
"<div><label>Skill (+" +
practice.one +
")</label>" +
skillSelectHtml(taken, practice, taken.choice.skill || "", "skill") +
"</div>";
return h + "</div>";
}
function sortedTitles(list) {
return list
.map(function (q) {
return q.title;
})
.sort(function (p, q) {
return p.localeCompare(q);
});
}
/* One skill dropdown. Disabled: skills already chosen in another box, and (at level 1) skills
this bonus would push over the rank limit. */
function skillSelectHtml(taken, practice, selected, key, index) {
var mode = taken.choice.mode || "one",
bonus = mode === "many" ? practice.manyBy : practice.one,
fromOtherTalents = rankTotals(taken.id).skillBonus;
var option = function (name) {
var takenElsewhere =
mode === "many" && (taken.choice.skills || []).indexOf(name) >= 0 && selected !== name,
expertise = isExpertise(name),
cap = expertise ? RULES.expCap : RULES.skillCap,
bought = (expertise ? S.expertise[name] : S.skills[name]) || 0,
over = lvl() <= 1 && selected !== name && bought + (fromOtherTalents[name] || 0) + bonus > cap;
return optionHtml(
name,
name + (over ? " (rank " + cap + " limit)" : ""),
selected === name,
takenElsewhere || over
);
};
return (
'<select data-choice="' +
key +
'" data-id="' +
taken.id +
'"' +
(index != null ? ' data-index="' + index + '"' : "") +
'><option value="">Choose…</option><optgroup label="General Skills">' +
sortedTitles(D.skills).map(option).join("") +
'</optgroup><optgroup label="Expertise">' +
sortedTitles(D.experts).map(option).join("") +
"</optgroup></select>"
);
}
/* A creature for Animal Companion: the pages of its kind, those over the Threat Level (or with no
Threat Level in the rules yet) disabled. */
function creatureChoiceHtml(taken, t) {
var spec = t.creature,
options = creatureOptions(t);
return (
"<label>" +
esc(spec.kind) +
" Beast, Threat Level " +
spec.maxThreat +
(spec.orLower ? " or lower" : "") +
'</label><select data-choice="creature" data-id="' +
taken.id +
'"><option value="">Choose…</option>' +
creatureOptionsHtml(
options.filter(function (x) {
return x.allowed;
}),
taken
) +
(options.some(function (x) {
return !x.allowed;
})
? '<optgroup label="Not choosable (Threat Level too high, or none in the rules yet)">' +
creatureOptionsHtml(
options.filter(function (x) {
return !x.allowed;
}),
taken
) +
"</optgroup>"
: "") +
"</select>" +
(options.length ? "" : '<p class="lcc-hint">The rules have no ' + esc(spec.kind) + " Beast pages yet.</p>")
);
}
function creatureOptionsHtml(list, taken) {
return list
.map(function (x) {
return optionHtml(
x.slug,
x.title + (x.allowed ? " (Threat " + x.threat + ")" : ""),
taken.choice.creature === x.slug,
!x.allowed
);
})
.join("");
}
function optionChoiceHtml(taken, t) {
return (
'<label>Choose one</label><select data-choice="option" data-id="' +
taken.id +
'"><option value="">Choose…</option>' +
t.options
.map(function (o) {
return optionHtml(o, o.length > 110 ? o.slice(0, 107) + "…" : o, taken.choice.option === o);
})
.join("") +
"</select>"
);
}
function syncLocked() {
var cb = document.getElementById("lcc-locked");
if (cb) {
cb.classList.toggle("on", !!S.ui.showLocked);
cb.setAttribute("aria-pressed", S.ui.showLocked ? "true" : "false");
}
}
function groupShut(g) {
var m = S.ui.closedGroups;
return m[g] == null ? g !== "Ancestry Talents" : !!m[g];
}
/* --- Add Talents: talents grouped by talent group, then tree --- */
/* Talents matching the search; other ancestries' talents only appear when searching. */
function browserTalents(q) {
var ancestries = [S.primary, S.extra].filter(Boolean).map(function (x) {
return x.toLowerCase();
});
return D.talents.filter(function (t) {
if (t.isAncestry && t.req.groups.length && !t.req.bad) {
var forMine = t.req.groups.some(function (g) {
return g.some(function (it) {
return it.type === "ancestry" && ancestries.indexOf(it.name.toLowerCase()) >= 0;
});
});
if (!forMine && !q) return false;
}
var text = t.title + " " + t.tree + " " + t.group + " " + (q.length > 3 ? t.entry.text() : "");
return !q || text.toLowerCase().indexOf(q) >= 0;
});
}
/* Trees keyed "Group|Tree": ancestry trees first, Other/Narrative groups last, then by name. */
function treeKey(t) {
return groupOf(t) + "|" + treeOf(t);
}
function treeGroupName(key) {
return key.split("|")[0];
}
function treeName(key) {
return key.split("|").slice(1).join("|");
}
function sortTreeKeys(keys, isAncestryTree) {
var last = /^(Other|Narrative) Talents$/;
return keys.sort(function (x, y) {
var gx = treeGroupName(x),
gy = treeGroupName(y);
return (
(isAncestryTree(y) ? 1 : 0) - (isAncestryTree(x) ? 1 : 0) ||
(last.test(gx) ? 1 : 0) - (last.test(gy) ? 1 : 0) ||
gx.localeCompare(gy) ||
(treeName(x) === OTHER_TREE) - (treeName(y) === OTHER_TREE) ||
treeName(x).localeCompare(treeName(y))
);
});
}
function treeIsOpen(key, isAncestryTree) {
var remembered = S.ui.openTrees[key];
return remembered == null ? isAncestryTree : remembered;
}
function groupHeaderHtml(group, available, q) {
var shut = !q && !!groupShut(group);
return (
'<button type="button" class="lcc-tgh' +
(shut ? " shut" : "") +
'" data-act="toggleGroup" data-group="' +
esc(group) +
'" aria-expanded="' +
(shut ? "false" : "true") +
'"' +
(q ? " disabled" : "") +
'><span><span class="lcc-tgcaret" aria-hidden="true"></span>' +
esc(group) +
"</span><span>" +
available +
" available</span></button>"
);
}
/* One tree: its name, then one row per talent when it is open. */
function treeHtml(key, items, open, showLocked) {
var available = items.filter(function (o) {
return !o.why;
});
return (
'<details class="lcc-tgroup"' +
(open ? " open" : "") +
' data-tree="' +
esc(key) +
'"><summary><span>' +
esc(treeName(key)) +
'</span><span class="lcc-tcount">' +
(showLocked && available.length < items.length
? available.length + " of " + items.length + " available"
: "") +
"</span></summary>" +
items.map(talentRowHtml).join("") +
"</details>"
);
}
function talentRowHtml(o) {
var t = o.t,
copies = copiesOf(t.title),
max = maxOf(t),
requirement =
t.reqText && unmetRequirementText(t)
? '<div class="lcc-req">Requires ' +
esc(
t.reqText.replace(/([A-Z][A-Za-z ]*? List) must not be empty/g, "at least one spell on your $1")
) +
"</div>"
: "";
return (
'<div class="lcc-talent' +
(o.why ? " blocked" : "") +
/* a row of one line (no requirement or reason under the name) centres its +, name and cost */
(!requirement && !(o.why && !isLpShort(o.why)) ? " lcc-oneline" : "") +
'"><button type="button" class="lcc-add" data-act="add" data-title="' +
esc(t.title) +
'"' +
(o.why ? ' disabled title="' + esc(o.why) + '"' : "") +
' aria-label="Add ' +
esc(t.title) +
'">+</button><div class="lcc-tmain"><div class="lcc-tname">' +
linkHtml(t.slug) +
wipPillHtml(t.slug) +
(copies
? ' <span class="lcc-pill lcc-ok">' +
(max > 1 && max < UNLIMITED_COPIES
? "taken " + copies + " of " + max
: "taken" + (copies > 1 ? " ×" + copies : "")) +
"</span>"
: /* a talent limited by the level shows its limit before the first copy too */
t.perLevel && max > 0 && max < UNLIMITED_COPIES
? ' <span class="lcc-pill lcc-pill-quiet" title="Can be taken ' +
esc(limitText(t)) +
'">0 of ' +
max +
"</span>"
: "") +
"</div>" +
requirement +
(o.why && !isLpShort(o.why)
? '<div class="lcc-why' + (isLimitWhy(o.why) ? " lcc-why-limit" : "") + '">' + esc(o.why) + "</div>"
: "") +
"</div>" +
'<span class="lcc-pill lcc-cost-pill">' +
t.cost +
" LP</span></div>"
);
}
/* "Expand all groups" and "Expand all trees" toggles, shown when there is more than one tree.
Groups come first because trees sit inside them. */
function treeButtonsHtml(order, isAncestryTree, q) {
if (order.length < 2 || q) return "";
var visible = order.filter(function (k) {
return !groupShut(treeGroupName(k));
}),
allOpen =
visible.length &&
visible.every(function (k) {
return treeIsOpen(k, isAncestryTree(k));
}),
groups = uniq(order.map(treeGroupName)),
allShut = groups.length && groups.every(groupShut),
anyShut = groups.some(groupShut),
/* "Expand all trees" also opens the closed groups, so it is offered while any group is shut */
collapse = allOpen && !anyShut;
return (
'<button type="button" class="lcc-toggle" data-act="toggleAllGroups" data-open="' +
(anyShut ? "1" : "0") +
'">' +
(anyShut ? "Expand all groups" : "Collapse all groups") +
"</button>" +
'<button type="button" class="lcc-toggle" data-act="toggleAllTrees" data-open="' +
(collapse ? "0" : "1") +
'">' +
(collapse ? "Collapse all trees" : "Expand all trees") +
"</button>"
);
}
function renderBrowser() {
var q = S.ui.q.toLowerCase().trim(),
showLocked = S.ui.showLocked,
byTree = {},
shown = 0,
locked = 0,
lpShort = 0;
browserTalents(q).forEach(function (t) {
if (groupOf(t) === OTHER_GROUP) return;
var why = whyCannotAdd(t);
if (why) locked++;
if (why && !showLocked) return;
if (isLpShort(why)) lpShort++;
var k = treeKey(t);
(byTree[k] = byTree[k] || []).push({ t: t, why: why });
shown++;
});
var isAncestryTree = function (k) {
return byTree[k].some(function (o) {
return o.t.isAncestry;
});
},
order = sortTreeKeys(Object.keys(byTree), isAncestryTree),
rows = [],
group = null;
order.forEach(function (k) {
if (treeGroupName(k) !== group) {
group = treeGroupName(k);
var available = 0;
order.forEach(function (other) {
if (treeGroupName(other) === group)
available += byTree[other].filter(function (o) {
return !o.why;
}).length;
});
rows.push(groupHeaderHtml(group, available, q));
}
if (!q && groupShut(group)) return;
var items = byTree[k].sort(function (p, r) {
return (p.why ? 1 : 0) - (r.why ? 1 : 0) || p.t.cost - r.t.cost || p.t.title.localeCompare(r.t.title);
});
rows.push(treeHtml(k, items, q || treeIsOpen(k, isAncestryTree(k)), showLocked));
});
var buttons = document.getElementById("lcc-treebtn");
if (buttons) buttons.innerHTML = treeButtonsHtml(order, isAncestryTree, q);
document.getElementById("lcc-browser").innerHTML =
'<p class="lcc-hint">' +
(showLocked
? shown +
" talents shown, including locked ones." +
(lpShort
? " You have " +
(totalLp() - C.lpSpent) +
" LP left: " +
(lpShort === 1 ? "one of them costs" : lpShort + " of them cost") +
" more, and " +
(lpShort === 1 ? "has" : "have") +
" a faded + and no other note."
: "")
: plural(shown, "talent") +
" you can take now." +
(locked ? " Press “Show locked” to see the rest and what they need." : "")) +
"</p>" +
rows.join("") +
(rows.length
? ""
: '<p class="lcc-hint">' +
(locked && !showLocked
? "Every matching talent is locked. Press “Show locked” to see what each one needs."
: "No talents match your search.") +
"</p>");
}
/* The Spells & Techniques step: spells, techniques and other picks granted by talents (the data
behind it is in app/03-pick-data.js). Part of App(root); shared state in app/01-main.js. */
/* A spell or technique toggle. o: { slug, on, disabled, kind: "pick" | "prep", key, tip, replaces }.
key is the pick key or prepared list; replaces names the pick this one swaps out when the list is full. */
function chipHtml(o) {
return (
'<button type="button" class="lcc-chip' +
(o.on ? " on" : "") +
'" aria-pressed="' +
(o.on ? "true" : "false") +
'"' +
(o.tip || isWip(o.slug) ? ' title="' + esc(o.tip || WIP_TIP) + '"' : "") +
dataAttrs({ act: "togglePick", kind: o.kind, key: o.key, slug: o.slug, replace: o.replaces || null }) +
(o.disabled ? " disabled" : "") +
">" +
esc(D.bySlug[o.slug].title) +
(isWip(o.slug) ? '<span class="lcc-wipmark">WIP</span>' : "") +
"</button>"
);
}
function countPillHtml(n, max, label) {
var l = max - n;
return (
'<span class="lcc-pill ' +
budgetPillClass(l) +
'"><b>' +
n +
"</b> of " +
max +
" " +
(label || "chosen") +
"</span>"
);
}
function renderAbilities() {
var h = "";
S.talents.forEach(function (taken) {
var t = T(taken.title);
t.picks.forEach(function (spec, si) {
h += pickCardHtml(t, spec, pickKey(taken.id, si));
});
});
preparedSpecs().forEach(function (ps) {
h += preparedCardHtml(ps);
});
setStepBody(
"abil",
h ||
'<p class="lcc-hint">' +
(S.talents.length
? "None of your talents ask you to choose spells, formulas or techniques."
: "Spells, formulas and techniques appear here when a talent in " +
stepRef("tal") +
" grants them (for example Arcane Spellcasting).") +
"</p>"
);
}
/* Radio buttons for a pick that offers alternatives ("2 cantrips" or "1 cantrip + 1 spell"). */
function altChoiceHtml(spec, key, pick) {
if (spec.alts.length < 2) return "";
return (
'<div class="lcc-seg">' +
spec.alts
.map(function (alt, i) {
var on = pick.alt === i;
return (
'<label class="' +
(on ? "on" : "") +
'"><input type="radio" name="alt-' +
key +
'" data-alt="' +
key +
'" value="' +
i +
'"' +
(on ? " checked" : "") +
"> " +
alt
.map(function (p) {
return plural(p.n, p.kind.label);
})
.join(" + ") +
"</label>"
);
})
.join("") +
"</div>"
);
}
/* What one talent's pick offers right now:
pick       the saved pick ({ alt, items })
alt        the chosen alternative: its parts, e.g. [2 cantrips] or [1 cantrip, 1 spell]
counts     how many items are picked for each part
groups     the choosable items by level
hidden     items left out because another talent already put them in the same list
taken      the items in that list through other talents
onlyGroup  per part: the one level group that holds all its items (the part's count pill goes on
that group), or null when they are spread over several groups */
function pickView(t, spec, key) {
var pick = S.picks[key],
alt = spec.alts[pick.alt],
taken = destTaken(spec.dest, key),
options = poolFor(spec, t).filter(function (slug) {
return alt.some(function (part) {
return matchKind(slug, part.kind);
});
}),
hidden = options.filter(function (slug) {
return taken[slug] && pick.items.indexOf(slug) < 0;
}),
groups = grouped(
options.filter(function (slug) {
return hidden.indexOf(slug) < 0;
})
);
return {
pick: pick,
alt: alt,
taken: taken,
groups: groups,
hidden: hidden,
counts: alt.map(function (part) {
return pick.items.filter(function (slug) {
return matchKind(slug, part.kind);
}).length;
}),
onlyGroup: alt.map(function (part) {
var holding = groups.filter(function (group) {
return group.items.some(function (slug) {
return matchKind(slug, part.kind);
});
});
return holding.length === 1 ? holding[0] : null;
})
};
}
/* One level group of a pick: its heading (with the count pill of the part it holds) and its chips. */
function pickGroupHtml(view, group, key) {
var part = -1;
view.onlyGroup.forEach(function (only, i) {
if (only === group) part = i;
});
var picked = part >= 0 ? view.counts[part] : 0,
full = part >= 0 && picked >= view.alt[part].n;
return (
'<div class="lcc-group-h"><span>' +
esc(group.label) +
"</span>" +
(part >= 0 ? countPillHtml(picked, view.alt[part].n) : "") +
"</div>" +
(full && group.items.length > picked
? '<p class="lcc-swap">All picked. Choosing another replaces your most recent pick here.</p>'
: "") +
'<div class="lcc-chips">' +
group.items
.map(function (slug) {
return pickChipHtml(slug, view.pick, view.alt, view.counts, view.taken, key);
})
.join("") +
"</div>"
);
}
/* One talent's pick: its rule text, count pills, and the choosable items grouped by level.
Items already in the same list through another talent are hidden and named underneath. */
function pickCardHtml(t, spec, key) {
var view = pickView(t, spec, key),
partPills = view.alt
.map(function (part, i) {
return view.onlyGroup[i]
? ""
: countPillHtml(view.counts[i], part.n, part.kind.label + (part.n === 1 ? "" : "s"));
})
.join("");
return (
'<div class="lcc-pick"><div class="lcc-pick-head"><span><b>' +
linkHtml(t.slug) +
'</b> <span class="lcc-muted">→ ' +
esc(spec.dest) +
"</span></span>" +
(pickNeeded(spec, view.pick) ? statusPillHtml(false, "To do") : "") +
"</div>" +
'<div class="lcc-muted lcc-pick-text">' +
esc(spec.text) +
"</div>" +
altChoiceHtml(spec, key, view.pick) +
(partPills ? '<div class="lcc-bar">' + partPills + "</div>" : "") +
(view.groups.length
? ""
: '<p class="lcc-muted">Nothing to choose from yet' +
(spec.pool.list ? " (your " + esc(spec.pool.list) + " is empty)" : "") +
".</p>") +
view.groups
.map(function (group) {
return pickGroupHtml(view, group, key);
})
.join("") +
(view.hidden.length
? '<p class="lcc-swap lcc-dups">Not shown because they are already in your ' +
esc(spec.dest) +
": " +
view.hidden
.map(function (slug) {
return esc(D.bySlug[slug].title);
})
.join(", ") +
".</p>"
: "") +
"</div>"
);
}
/* When every part this item could fill is full, choosing it replaces the most recent pick of the
same kind; the chip is disabled only if there is nothing to replace. */
function pickChipHtml(slug, pick, alt, counts, taken, key) {
var on = pick.items.indexOf(slug) >= 0,
full =
!on &&
!alt.some(function (p, i) {
return matchKind(slug, p.kind) && counts[i] < p.n;
}),
elsewhere = !on && taken[slug],
replaces = "";
if (full && !elsewhere) {
var sameKind = pick.items.filter(function (q) {
return alt.some(function (p) {
return matchKind(q, p.kind) && matchKind(slug, p.kind);
});
});
replaces = sameKind[sameKind.length - 1] || "";
}
return chipHtml({
slug: slug,
on: on,
disabled: (full && !replaces) || elsewhere,
kind: "pick",
key: key,
tip: replaces ? "Replaces " + D.bySlug[replaces].title : "",
replaces: replaces
});
}
/* "2 cantrips use 1 slot + 4 spells = 5 of 5 slots" when cantrips count as half; otherwise "".
Used on the page and in the note. */
function cantripSlotsText(ps, list) {
var cantrips = list.filter(function (s) {
return D.bySlug[s] && D.bySlug[s].has("cantrip");
}).length;
if (!ps.cantripHalf || !cantrips) return "";
return (
plural(cantrips, "cantrip") +
" use " +
plural(cantrips / 2, "slot") +
" + " +
plural(list.length - cantrips, "spell") +
" = " +
preparedUsed(ps, list) +
" of " +
preparedMax(ps) +
" slots"
);
}
/* "All 6 prepared: 2 cantrips use 1 slot + 4 spells = 5 of 5 slots." */
function preparedMathText(ps, list, pool) {
var slots = cantripSlotsText(ps, list),
allIn =
pool.length &&
pool.every(function (x) {
return list.indexOf(x) >= 0;
});
if (allIn) return "All " + pool.length + " prepared" + (slots ? ": " + slots : "") + ".";
return slots ? "Prepared: " + slots + "." : "";
}
/* A prepared-spells list (Spellbook, Divine spell list, ...): slot count and one chip per spell. */
function preparedCardHtml(ps) {
var list = S.prepared[ps.dest],
max = preparedMax(ps),
used = preparedUsed(ps, list),
pool = preparedPool(ps),
extra = max - ps.base - (C.attr[ps.attr] || 0) - (C.ranks[ps.rank] || 0),
math = preparedMathText(ps, list, pool);
var h =
'<div class="lcc-pick"><div class="lcc-pick-head"><span><b>' +
esc(ps.dest) +
"</b></span>" +
(used >= max ? "" : statusPillHtml(false, "To do")) +
"</div>" +
'<div class="lcc-group-h"><span>Prepared slots</span>' +
countPillHtml(used, max, "used") +
"</div>" +
'<p class="lcc-swap">Green spells are prepared. Tap one to unprepare it, or tap an outlined one to prepare it.</p>' +
(math ? '<div class="lcc-pick-math">' + math + "</div>" : "") +
'<div class="lcc-muted lcc-pick-text">Slots: ' +
ps.base +
" + " +
esc(ps.attr) +
" (" +
sgn(C.attr[ps.attr] || 0) +
") + " +
esc(ps.rank) +
" Rank (" +
(C.ranks[ps.rank] || 0) +
")" +
(extra ? memSources(ps) : "") +
(ps.cantripHalf ? ". Two cantrips count as one spell." : ".") +
" You can change these after each Long Rest.</div>";
if (!pool.length) h += '<p class="lcc-muted">Choose spells above first.</p>';
grouped(pool).forEach(function (g) {
h +=
'<div class="lcc-group-h"><span>' +
esc(g.label) +
'</span></div><div class="lcc-chips lcc-prepchips">' +
g.items
.map(function (s) {
var on = list.indexOf(s) >= 0,
weight = cantripWeight(ps, s);
return chipHtml({ slug: s, on: on, disabled: !on && used + weight > max, kind: "prep", key: ps.dest });
})
.join("") +
"</div>";
});
return h + "</div>";
}
/* The Starting Equipment step: premade packs, shop, your gear, worn armour and shield (the data
behind it is in app/04-gear-data.js). Part of App(root); shared state in app/01-main.js. */
/* The fixed part of this step (see STEP_BODIES): gold left, premade packs, the shop with its search, and
Your Gear. */
function gearBodyHtml() {
return (
'<span id="lcc-goldlive" class="lcc-sronly" aria-live="polite"></span><div id="lcc-gearbar"></div><div id="lcc-packs"></div><div class="lcc-shopbox" id="lcc-shopbox"><h4 class="lcc-shoph" id="lcc-shopsum">Shop</h4><input type="search" id="lcc-shopq" placeholder="Search items…" value="' +
esc(S.ui.shopQ) +
'"><div id="lcc-shop"></div></div><div id="lcc-cart"></div>'
);
}
/* Unlimited Funds: everything in the shop can be bought, and the starting gold stays in the pouch */
function renderGear() {
var left = buyLimit(),
gold = goldLeft(),
worth = round2(C.goldSpent);
document.getElementById("lcc-gearbar").innerHTML =
'<div class="lcc-bar lcc-goldbar"><span class="lcc-pill lcc-gold ' +
(gold < 0 ? "lcc-bad" : "lcc-ok") +
'">' +
(gold < 0
? "<b>" + round2(-gold) + "</b> gp over budget"
: "<b>" +
gold +
"</b> of " +
RULES.gold +
" gp left" +
(S.unlimitedGold ? " \u00b7 " + (worth ? worth + " gp of gear free" : "gear free") : "")) +
'</span><label class="lcc-funds" title="Buy anything in the shop; your gold is not spent"><input type="checkbox" data-flag="unlimitedGold"' +
(S.unlimitedGold ? " checked" : "") +
"> Unlimited Funds</label></div>" +
(S.unlimitedGold
? '<p class="lcc-hint">Shop prices are not taken from your gold. The saved character notes that Unlimited Funds was used.</p>'
: gold < 0
? '<p class="lcc-hint">Remove some gear, or tick Unlimited Funds.</p>'
: "");
var live = document.getElementById("lcc-goldlive"),
said = document.querySelector("#lcc-gearbar .lcc-gold").textContent;
if (live && live.textContent !== said) live.textContent = said;
document.getElementById("lcc-packs").innerHTML = packsHtml(left);
document.getElementById("lcc-cart").innerHTML = yourGearHtml(left);
renderShop(left);
}
/* --- Premade Packs: each can be bought once; its items then are ordinary gear --- */
function packsHtml(left) {
var packs = D.items.filter(function (it) {
return it.shopCategory === CAT.PACKS;
});
if (!packs.length) return "";
return (
'<div class="lcc-packbox"><h4 class="lcc-packsum">Premade Packs</h4><p class="lcc-hint">Buying a pack adds everything it lists to Your Gear at the normal prices. After that they are ordinary items: buy more or remove some as you like.</p><div class="lcc-packs">' +
packs
.map(function (pack) {
return packChoiceHtml(pack, left);
})
.join("") +
"</div></div>"
);
}
function packChoiceHtml(pack, left) {
var have = !!S.packs[pack.slug],
price = packPrice(pack),
cant = !have && price > left,
notSold = packNotSold(pack);
return (
'<div class="lcc-pack' +
(have ? " on" : "") +
'"><span class="lcc-packname">' +
linkHtml(pack.slug) +
"</span>" +
'<span class="lcc-packlist">' +
pack.contents.map(packItemHtml).join(", ") +
(notSold.length
? '<small class="lcc-muted lcc-packnote">Not in the shop, so not added: ' +
notSold.map(esc).join(", ") +
".</small>"
: "") +
(cant
? '<small class="lcc-packnote lcc-packshort">Costs ' +
price +
"\u00a0gp, you have " +
round2(left) +
"\u00a0gp left.</small>"
: "") +
"</span>" +
'<span class="lcc-packprice">' +
price +
"\u00a0gp</span>" +
'<button type="button" class="lcc-packbtn ' +
(have ? "lcc-remove" : "lcc-toggle") +
'"' +
dataAttrs({ act: have ? "removePack" : "buyPack", slug: pack.slug }) +
(cant ? ' disabled title="Not enough gold left"' : "") +
' aria-label="' +
(have ? "Remove " : "Buy ") +
esc(pack.title) +
'">' +
(have ? "Remove Pack" : "Buy Pack") +
"</button></div>"
);
}
/* --- Your Gear: owned items, the Treasure Pouch as a section of its own, total weight --- */
function yourGearHtml(left) {
var owned = ownedItemSlugs(),
gear = gearGroups(),
coins = gear.coins;
if (!owned.length && !coins.length) return '<p class="lcc-muted">Nothing bought yet.</p>';
var weight = gearKg(),
cap = carryCap(),
over = weight.kg > cap;
/* One table, so the columns of the items, the pouch and the total line up; the pouch is a
section of its own with its own heading and column titles. */
var h =
'<h4 class="lcc-gearh">Your Gear</h4>' +
'<table class="lcc-geartbl">' +
(gear.items.length
? gearHeadHtml("Cost") +
gear.items
.map(function (q) {
return gearRowHtml(q, false, left);
})
.join("")
: '<tr class="lcc-gearnone"><td colspan="4"><span class="lcc-muted">Nothing bought yet.</span></td></tr>') +
pouchHtml(gear, left) +
'<tr class="lcc-geartot' +
(over ? " over" : "") +
'"><td colspan="2"><b>Total weight</b> <span class="lcc-muted lcc-totof">gear and pouch</span><span class="lcc-gmeta"><b>' +
kgTxt(weight.kg) +
"</b> of " +
cap +
'\u00a0kg capacity</span></td><td class="r lcc-gw"><b>' +
kgTxt(weight.kg) +
"</b><small>of " +
cap +
'\u00a0kg capacity</small></td><td class="lcc-gw"></td></tr></table>';
if (over) h += '<div class="lcc-msg lcc-warn">' + esc(capacityWarning()) + "</div>";
if (weight.unknown.length)
h +=
'<p class="lcc-hint">No weight in the rules for: ' +
weight.unknown.map(esc).join(", ") +
". They are not counted.</p>";
return h + wornGearHtml(owned);
}
/* The column titles of the items and of the Treasure Pouch; the last column is what an item cost
or what a coin or gemstone is worth. */
function gearHeadHtml(lastColumn) {
/* on a phone the pouch has its values at the end of the name column: this title stands over them */
return (
'<tr class="lcc-gearcols"><th>' +
(lastColumn === "Value" ? '<span class="lcc-sumgp">Value</span>' : "") +
'Item</th><th class="n">Qty</th><th class="r lcc-gw">Weight</th><th class="r lcc-gw">' +
lastColumn +
"</th></tr>"
);
}
/* The Treasure Pouch, a section of its own under the items: a heading, one row per kind of coin
left over and per gemstone with what it is worth, then what the coins, the gemstones and the
whole pouch weigh and are worth. Its weight is part of the total weight. Every weight in the
pouch is in kg to the gram (pouchKgTxt), so the rows visibly add up to the sums.
On a phone, where the weight and value columns are hidden, every row of the pouch has its value
at the end of the name's line (lcc-sumgp) and its weight on the small line under the name. */
function pouchHtml(gear, left) {
var totals = pouchTotals(gear),
coins = gear.coins,
gems = gear.gems;
return (
'<tr class="lcc-pouch"><th colspan="4" scope="colgroup">Treasure Pouch</th></tr>' +
(coins.length || gems.length
? gearHeadHtml("Value") +
coins.map(coinRowHtml).join("") +
gems
.map(function (q) {
return gearRowHtml(q, true, left);
})
.join("") +
/* the two kinds on rows of their own only when the pouch holds both */
(coins.length && gems.length
? pouchSumHtml("Coins", totals.coins, "") + pouchSumHtml("Gemstones", totals.gems, "")
: "") +
pouchSumHtml("Pouch value", totals, " lcc-pouchtot")
: '<tr class="lcc-inpouch"><td colspan="4"><span class="lcc-muted">Empty: no coins left.</span></td></tr>')
);
}
/* A sum row of the pouch: label, weight, value in gp. */
function pouchSumHtml(label, total, cls) {
return (
'<tr class="lcc-pouchsum' +
cls +
'"><td><span class="lcc-sumgp">' +
total.gp +
"\u00a0gp</span>" +
label +
'<span class="lcc-gmeta">' +
pouchKgTxt(total.kg) +
'</span></td><td class="n"></td><td class="r lcc-wt lcc-gw">' +
pouchKgTxt(total.kg) +
'</td><td class="r lcc-gw lcc-pouchgp">' +
total.gp +
"\u00a0gp</td></tr>"
);
}
function coinRowHtml(coin) {
var value = round2(coin.gp * coin.n) + "\u00a0gp",
weight = pouchKgTxt(coin.kg * coin.n),
each = coin.n > 1 ? pouchKgTxt(coin.kg) + " each" : "";
return (
'<tr class="lcc-inpouch"><td><span class="lcc-sumgp">' +
value +
"</span>" +
linkHtml(coin.title) +
'<span class="lcc-gmeta">' +
weight +
(each ? " (" + each + ")" : "") +
'</span></td><td class="n"><b class="lcc-coinqty">' +
coin.n +
'</b></td><td class="r lcc-wt lcc-gw">' +
weight +
(each ? "<small>" + each + "</small>" : "") +
'</td><td class="r lcc-gw">' +
value +
(coin.n > 1 && coin.gp !== 1 ? "<small>" + coin.gp + "\u00a0gp each</small>" : "") +
"</td></tr>"
);
}
/* What one of several costs and weighs, for the phone's one-line summary: " (2.5 kg, 2 gp each)". */
function eachTxt(it, n, weightOfOne) {
var parts = [];
if (itemKg(it) != null) parts.push(weightOfOne);
if (it.price != null) parts.push(it.price + "\u00a0gp");
return n > 1 && parts.length ? " (" + parts.join(", ") + " each)" : "";
}
/* An ordinary item (or a gemstone in the pouch): name, quantity stepper, weight, cost. */
function gearRowHtml(slug, inPouch, left) {
var it = D.itemBySlug[slug],
kg = itemKg(it),
n = S.gear[slug],
weight = function (count) {
return inPouch ? pouchKgTxt(kg * count) : weightTxt(it, count);
},
cost = it.price == null ? "no price" : round2(it.price * n) + "\u00a0gp";
return (
"<tr" +
(inPouch ? ' class="lcc-inpouch"' : "") +
"><td>" +
(inPouch ? '<span class="lcc-sumgp">' + cost + "</span>" : "") +
itemNameHtml(it) +
'<span class="lcc-gmeta">' +
(kg == null ? "no weight" : weight(n)) +
(inPouch ? "" : " \u00b7 " + cost) +
eachTxt(it, n, kg == null ? "" : weight(1)) +
"</span>" +
'</td><td class="n">' +
stepperHtml({
act: "quantity",
data: { slug: slug },
shown: n,
canDown: true,
canUp: !(it.price && it.price > left),
whyUp: "Costs " + it.price + " gp, you have " + round2(left) + " gp left",
labelDown: "Remove one " + it.title,
labelUp: "Buy one more " + it.title
}) +
'</td><td class="r lcc-wt lcc-gw">' +
(kg == null
? '<span class="lcc-muted">\u2014</span>'
: "<span" +
(/stack/i.test(it.weight)
? ' title="The rules give ' + esc(it.weight) + "; 1 Stack counts as " + RULES.stackKg + ' kg"'
: "") +
">" +
weight(n) +
"</span>" +
(n > 1 ? "<small>" + weight(1) + " each</small>" : "")) +
'</td><td class="r lcc-gw">' +
(it.price == null
? '<span class="lcc-warn">no price</span>'
: round2(it.price * n) + "\u00a0gp" + (n > 1 ? "<small>" + it.price + "\u00a0gp each</small>" : "")) +
"</td></tr>"
);
}
/* Worn armour and shield pickers, and a line of what the worn gear does. */
function wornGearHtml(owned) {
var armours = owned.filter(function (s) {
var it = D.itemBySlug[s];
return it.shopCategory === CAT.ARMOUR && it.armour != null && !it.addsTo;
}),
shields = owned.filter(function (s) {
return D.itemBySlug[s].shopCategory === CAT.SHIELDS;
}),
choices = function (list, current) {
return (
optionHtml("", "None", false) +
list
.map(function (s) {
return optionHtml(s, D.itemBySlug[s].title, current === s);
})
.join("")
);
};
return (
'<div class="lcc-grid"><div><label>Worn armour</label><select data-set="armour">' +
choices(armours, S.armour) +
"</select></div>" +
'<div><label>Shield</label><select data-set="shield">' +
choices(shields, S.shield) +
"</select></div></div>" +
wornEffectsHtml()
);
}
function wornEffectsHtml() {
var armour = wornArmour(),
shield = wornShield(),
pills = [];
if (!armour && !shield) return "";
var pill = function (txt, cls) {
return '<span class="lcc-pill' + (cls ? " " + cls : "") + '">' + esc(txt) + "</span>";
};
if (armour) {
var restr = restrictingOf(armour),
restricting = restr.base,
protective = propN(armour.props, "Protective"),
need = gearRequirements(armour);
pills.push(pill("Base AC " + armour.armour));
if (restricting)
pills.push(
pill(
restr.ignored
? "Restricting " + restricting + " " + restrictingNote(restr)
: "Restricting " +
restr.value +
" (EC \u2212" +
restr.value +
(restr.talents.length ? "; " + restrictingNote(restr) : "") +
")",
restr.talents.length ? "lcc-ok" : ""
)
);
if (protective) pills.push(pill("Protective " + protective));
if (need.heavy)
pills.push(
pill(
"Strength " +
sgn(need.heavy) +
" needed: " +
(need.strongEnough ? "met" : "not met (" + sgn(C.attr.Strength) + ")"),
need.strongEnough ? "lcc-ok" : "lcc-bad"
)
);
if (need.training)
pills.push(
pill(need.trained ? "Trained" : "Untrained: no " + need.training, need.trained ? "lcc-ok" : "lcc-bad")
);
}
var piece = armourPiece();
if (piece) pills.push(pill(piece.title + " AC " + sgn(piece.armour)));
if (shield) {
pills.push(pill(shield.title + " AC " + sgn(shield.armour)));
var shieldRestr = propN(shield.props, "Restricting") || 0;
if (shieldRestr)
pills.push(pill(shield.title + " Restricting " + shieldRestr + " (EC \u2212" + shieldRestr + ")"));
}
return '<div class="lcc-bar lcc-worn"><span class="lcc-muted">Worn:</span>' + pills.join("") + "</div>";
}
function renderShop(left) {
if (left == null) left = buyLimit();
var q = S.ui.shopQ.toLowerCase().trim(),
cats = {};
D.items.forEach(function (it) {
if (it.shopCategory === CAT.PACKS) return;
if (q && (it.title + " " + it.shopCategory + " " + it.category).toLowerCase().indexOf(q) < 0) return;
(cats[it.shopCategory] = cats[it.shopCategory] || []).push(it);
});
var h = Object.keys(cats)
.sort()
.map(function (cat) {
return (
'<details data-shopcat="' +
esc(cat) +
'"' +
(q || S.ui.shopOpen[cat] ? " open" : "") +
"><summary>" +
esc(cat) +
' <span class="lcc-muted">(' +
cats[cat].length +
')</span></summary><table class="lcc-shoptbl">' +
cats[cat]
.sort(compareShopItems)
.map(function (it) {
return shopRowHtml(it, left);
})
.join("") +
"</table></details>"
);
})
.join("");
/* Why some + buttons are faded, said once in words: a phone has no hover to ask them. */
var tooDear = sum(
Object.keys(cats).map(function (cat) {
return cats[cat].filter(function (it) {
return it.price != null && it.price > left;
}).length;
})
);
document.getElementById("lcc-shop").innerHTML = h
? (tooDear
? '<p class="lcc-hint lcc-shopshort">You have ' +
round2(Math.max(0, left)) +
"\u00a0gp left. " +
(tooDear === 1
? "The one item that costs more has"
: "The " + tooDear + " items that cost more have") +
" a faded +.</p>"
: "") + h
: '<p class="lcc-muted">Nothing matches.</p>';
}
/* + | name (rare, AC) | weight | cost. Items without a price, or too dear, can't be bought.
On a phone the AC and the weight go on a small line under the name, so the name has the width
of the row and only the cost stands at the right. */
function shopRowHtml(it, left) {
var kg = itemKg(it),
info =
it.armour == null
? ""
: "AC\u00a0" + (it.shopCategory === CAT.SHIELDS || it.addsTo ? sgn(it.armour) : it.armour),
small = (info ? [info] : []).concat(kg != null ? [weightTxt(it, 1).replace(" ", "\u00a0")] : []);
return (
"<tr" +
(it.price != null && it.price > left ? ' class="lcc-dear"' : "") +
'><td class="lcc-addcell"><button type="button" class="lcc-add" aria-label="Buy ' +
esc(it.title) +
'"' +
dataAttrs({ act: "quantity", slug: it.slug, delta: "1" }) +
(it.price == null
? ' disabled title="Price not in the rules yet"'
: it.price > left
? ' disabled title="Not enough gold left"'
: "") +
'>+</button></td><td class="lcc-shopname">' +
itemNameHtml(it) +
(it.rare ? ' <span class="lcc-muted">rare</span>' : "") +
(info ? ' <span class="lcc-muted lcc-shopinfo">' + esc(info) + "</span>" : "") +
(small.length ? '<span class="lcc-gmeta">' + esc(small.join(" · ")) + "</span>" : "") +
'</td><td class="r lcc-shopwt">' +
(kg != null ? weightTxt(it, 1) : '<span class="lcc-muted">\u2014</span>') +
'</td><td class="r lcc-shopcost">' +
(it.price == null
? '<span class="lcc-muted" title="Price not in the rules yet">no price yet</span>'
: it.price + "\u00a0gp") +
"</td></tr>"
);
}
function packItemHtml(c) {
var nm = withoutParens(c),
ce = D.byTitle[nm.toLowerCase()];
return ce ? linkHtml(ce.title, nm) + esc(c.slice(nm.length)) : esc(c);
}
/* The Calculated Stats step (AC, EC, HP, resources, special skills, weapon attacks). Part of App(root);
shared state in app/01-main.js. */
/* --- weapons: damage dice and properties, for the page and the note --- */
/* A Finesse weapon's damage uses Precision instead of Strength when Precision is the better of the
two, like its attack (see weaponAttribute). */
function finesseText(it, txt) {
return /Finesse/.test(it.props) && weaponAttribute(it) === "Precision"
? txt.replace(/\bStrength\b/g, "Precision")
: txt;
}
function weaponInfo(it) {
var d = attrSub(finesseText(it, it.damage.replace(/ Damage$/i, ""))),
types = it.dtype
? it.dtype
.replace(/\s*Damage\s*$/i, "")
.split(/\s+or\s+/i)
.map(function (x) {
return x.trim();
})
.filter(Boolean)
: [];
var props = (it.props || "")
.split(/,\s*(?![^()]*\))/)
.map(function (x) {
x = x.trim();
var m = /^([^(]+?)\s*(?:\((.*)\))?$/.exec(x);
return m ? { name: m[1].trim(), extra: m[2] ? attrSub(finesseText(it, m[2])).txt : "" } : null;
})
.filter(function (x) {
return x && x.name;
});
return { act: it.attackAct.trim(), dice: d.txt, dcalc: d.calc, types: types, props: props };
}
function wDamageHtml(w) {
if (!w.dice) return "\u2014";
if (!w.types.length) return esc(w.dice);
return (
esc(w.dice) +
" " +
w.types
.map(function (tp, i) {
var last = i === w.types.length - 1;
return linkHtml(tp + " Damage", last ? tp + " Damage" : tp);
})
.join(" or ")
);
}
function wPropsHtml(w) {
return w.props
.map(function (p) {
/* a non-breaking hyphen: "Two-Handed" never breaks between its words */
return linkHtml(p.name, p.name.replace(/-/g, "\u2011")) + (p.extra ? " (" + esc(p.extra) + ")" : "");
})
.join(", ");
}
/* --- stats --- */
function fmtNum(n) {
n = round2(n);
return n < 0 ? "−" + Math.abs(n) : String(n);
}
/* The parts of a sum that come from talents are "sources": { title, value }, one per talent copy.
sourceTexts writes each as "Toughness 2"; groupRepeats shows a repeated one once, as
"Toughness ×2 (2 each)". */
function sourceTexts(sources) {
return sources.map(function (source) {
return source.title + " " + source.value;
});
}
/* A source may say how its amount comes about: formula ("2 + ½ Con", shown as "(2 + ½ Con = 3
each)") or at ("at Con 3", shown as "(6 each at Con 3)"). */
function groupRepeats(sources) {
var groups = [],
indexOf = {};
sources.forEach(function (source) {
var key = source.title + "|" + source.value + "|" + (source.formula || "") + "|" + (source.at || "");
if (indexOf[key] == null) {
indexOf[key] = groups.length;
groups.push({
title: source.title,
value: source.value,
formula: source.formula,
at: source.at,
count: 0
});
}
groups[indexOf[key] ].count++;
});
return groups.map(function (g) {
var why = [g.formula, g.at].filter(Boolean).join(", ");
if (g.count === 1) return g.title + " " + g.value + (why ? " (" + why + ")" : "");
return (
g.title +
" \u00d7" +
g.count +
" (" +
(g.formula ? g.formula + " = " : "") +
g.value +
" each" +
(g.at ? (g.formula ? ", " : " ") + g.at : "") +
")"
);
});
}
/* Joins formula parts with "+"; a part that already starts with a minus sign keeps its own. */
function joinCalc(parts) {
return parts
.filter(Boolean)
.map(function (p, i) {
return i && /^−/.test(p) ? p : i ? "+ " + p : p;
})
.join(" ")
.replace(/\+ −/g, "− ");
}
/* Every stat with its value and the sum behind it, used by the page and the exported note.
st.list   one entry per stat: { title, label, value, calc, kind, after, pre, weapon }; kind is
"core" (health, defence, movement), "resource", "rank", "formula" (save DCs and attack
modifiers) or "weapon"
st.warn   warnings about worn armour and shield
st.carryWarn  the warning that the gear weighs more than the Carrying Capacity, or ""
st.saves  saving throws: [{ title, attr, value, calc }]
st.specials  special skills grouped by tradition (see specialStats)
Numbers the note's frontmatter needs: hp, restHp, deathSave, ac, ec, protective,
restricting, armTitle, mana, resourceMax (e.g. resourceMax.Stamina). */
function stats() {
var st = { warn: [], list: [], resourceMax: {} };
addHealthStats(st);
addDefenceStats(st);
addMovementStats(st);
addResourceStats(st);
addRankStats(st);
st.specials = specialStats(st);
addWeaponStats(st);
addUnarmedStats(st);
st.companions = companionStats();
st.warn = st.warn.concat(gearWarnings());
st.saves = saveStats();
return st;
}
function addStat(st, o) {
st.list.push({
title: o.title,
label: o.label || o.title,
value: o.value,
calc: o.calc,
kind: o.kind,
after: o.after || "",
pre: o.pre || "",
weapon: o.weapon
});
}
/* The parsed talents the character owns that match test, one per copy taken. */
function ownedTalents(test) {
return S.talents
.map(function (taken) {
return T(taken.title);
})
.filter(test);
}
/* The sources of a sum for these talents (one per copy); valueOf gives each talent's amount. */
function talentSources(talents, valueOf) {
return talents.map(function (t) {
return { title: t.title, value: valueOf(t) };
});
}
/* One source per taken copy of the talents that pass test, with its value and how it is worked out
(inc gives the increase { attr, base, half, min } for a talent) */
function copySources(test, inc) {
return S.talents
.filter(function (taken) {
return test(T(taken.title));
})
.map(function (taken) {
var r = inc(T(taken.title));
return {
title: taken.title,
value: resIncValue(r, taken),
formula: resIncFormula(r, taken),
at: copyAtText(r.attr, taken)
};
});
}
/* Hit points of one copy of Increased Health: its formula, or HEALTH's row for its Constitution */
function healthSource(taken) {
var t = T(taken.title);
if (t.healthInc)
return {
title: t.title,
value: resIncValue(t.healthInc, taken),
formula: resIncFormula(t.healthInc, taken),
at: copyAtText(t.healthInc.attr, taken)
};
var con = copyAttr(taken, "Constitution"),
row =
HEALTH.filter(function (r) {
return con >= r.minCon;
}).pop() || HEALTH[0];
return {
title: t.title,
value: row.hp,
at: "at Con " + fmtNum(con) + (frozenCopy(taken) ? " from level " + taken.at.level : "")
};
}
function addHealthStats(st) {
var A = C.attr,
healthSources = S.talents
.filter(function (taken) {
return T(taken.title).health;
})
.map(healthSource);
st.hp =
RULES.baseHp +
A.Constitution +
sum(
healthSources.map(function (x) {
return x.value;
})
);
addStat(st, {
title: "Hit Point Maximum",
kind: "core",
value: st.hp,
calc: joinCalc(
[String(RULES.baseHp), "Con " + fmtNum(A.Constitution)].concat(groupRepeats(healthSources))
)
});
st.restHp = Math.max(0, Math.floor(st.hp / RULES.restHpDiv) + A.Constitution);
addStat(st, {
title: "Long Rest",
label: "Long Rest Hit Point Gain",
kind: "core",
value: st.restHp,
calc: "HP " + st.hp + " / " + RULES.restHpDiv + " + Con " + fmtNum(A.Constitution) + " (round down)"
});
st.deathSave = A.Constitution; /* the modifier added to the d20 */
}
function addDefenceStats(st) {
var A = C.attr,
arm = wornArmour(),
sh = wornShield(),
piece = armourPiece(),
acTalents = ownedTalents(function (t) {
return t.ac;
}),
ecTalents = ownedTalents(function (t) {
return t.ec;
}),
acOf = function (t) {
return t.ac;
},
ecOf = function (t) {
return t.ec;
};
/* a talent's base Armour Class (Granite Skin 13) counts when it is better than the armour's */
var talentBase = C.baseAc && C.baseAc.value > (arm ? arm.armour : RULES.baseAc) ? C.baseAc : null;
st.ac =
(talentBase ? talentBase.value : arm ? arm.armour : RULES.baseAc) +
(piece ? piece.armour : 0) +
(sh ? sh.armour : 0) +
sum(acTalents.map(acOf));
addStat(st, {
title: "Armour Class",
kind: "core",
value: st.ac,
calc: joinCalc(
[
talentBase
? talentBase.title + " " + talentBase.value
: arm
? arm.title + " " + arm.armour
: "unarmoured " + RULES.baseAc,
piece ? piece.title + " " + fmtNum(piece.armour) : "",
sh ? sh.title + " " + fmtNum(sh.armour) : ""
].concat(sourceTexts(talentSources(acTalents, acOf)))
)
});
var restr = restrictingOf(arm);
var shieldRestr = sh ? propN(sh.props, "Restricting") || 0 : 0; /* Tower Shield */
st.restricting = restr.value + shieldRestr;
st.restrictingNote = restrictingNote(restr);
st.armTitle = arm ? arm.title : "";
st.ec = RULES.baseEc + A.Agility - st.restricting + sum(ecTalents.map(ecOf));
addStat(st, {
title: "Evasion Class",
kind: "core",
value: st.ec,
calc:
joinCalc(
[
String(RULES.baseEc),
"Agi " + fmtNum(A.Agility),
restr.value
? "− " +
arm.title +
" Restricting " +
restr.value +
(restr.talents.length ? " (" + st.restrictingNote + ")" : "")
: "",
shieldRestr ? "− " + sh.title + " Restricting " + shieldRestr : ""
].concat(sourceTexts(talentSources(ecTalents, ecOf)))
) +
(restr.ignored ? " (" + arm.title + " Restricting " + restr.base + " " + st.restrictingNote + ")" : "")
});
/* Heavy Armour Master: +1 to the Protective value of worn Heavy armour that has one */
var armourProt = arm ? propN(arm.props, "Protective") : null,
protTalents = armourProt
? ownedTalents(function (t) {
return t.protective && t.protective.armourType === arm.armourType;
})
: [],
protOf = function (t) {
return t.protective.amount;
};
st.protective = armourProt ? armourProt + sum(protTalents.map(protOf)) : armourProt;
addStat(st, {
title: "Protective",
kind: "core",
value: st.protective || 0,
calc: armourProt
? joinCalc([arm.title + " " + armourProt].concat(sourceTexts(talentSources(protTalents, protOf))))
: arm
? arm.title + " has none"
: "no armour worn"
});
}
function addMovementStats(st) {
var main = anc(S.primary),
extra = anc(S.extra),
speedTalents = ownedTalents(function (t) {
return t.speed;
}),
carry = RULES.carry,
capacity = carryCap();
if (!main)
addStat(st, {
title: "Walking Speed",
kind: "core",
value: "—",
calc: "Pick an ancestry in " + stepRef("anc")
});
else
addStat(st, {
title: "Walking Speed",
kind: "core",
value: C.speed + " m",
calc: joinCalc(
[
main.title + " " + (main.speed || 0),
extra && extra.speedBonus ? extra.title + " " + extra.speedBonus : ""
].concat(
sourceTexts(
talentSources(speedTalents, function (t) {
return t.speed;
})
)
)
)
});
addStat(st, {
title: "Carrying Capacity",
kind: "core",
value: capacity + " kg",
calc: joinCalc(
[
carry.base + " + " + carry.per + " × " + ABBR[carry.attr] + " " + fmtNum(C.attr[carry.attr] || 0)
].concat(
sourceTexts(
talentSources(
ownedTalents(function (t) {
return t.carry;
}),
function (t) {
return t.carry;
}
)
)
)
)
});
st.carryWarn = capacityWarning();
}
/* The sources of one named rank or resource: every owned talent whose list (t.ranks or t.resources)
gives some of it. */
function gainSources(listOf, name) {
var sources = [];
S.talents.forEach(function (taken) {
var t = T(taken.title);
t[listOf].forEach(function (gain) {
if (gain.name === name) sources.push({ title: t.title, value: gain.amount });
});
});
return sources;
}
/* Mana, then talent resources (Ki, Rage, ...), then attribute-based maximums such as Stamina. */
function addResourceStats(st) {
var A = C.attr,
sorcery = Math.max(0, A.Sorcery),
manaSources = copySources(
function (t) {
return t.mana;
},
function () {
return MANA_INC;
}
);
st.mana =
sorcery +
sum(
manaSources.map(function (x) {
return x.value;
})
);
addStat(st, {
title: "Mana Maximum",
kind: "resource",
value: st.mana,
calc: joinCalc(["Sor " + fmtNum(sorcery)].concat(groupRepeats(manaSources)))
});
Object.keys(C.res)
.sort()
.forEach(function (name) {
addStat(st, {
title: name,
label: C.resLabel[name] || resPlural(name),
kind: "resource",
value: C.res[name],
calc: joinCalc(groupRepeats(gainSources("resources", name)))
});
});
C.resMax.forEach(function (resource) {
var name = resource.name,
attr = resource.attr,
increases = [];
S.talents.forEach(function (taken) {
var t = T(taken.title);
t.resInc.forEach(function (inc) {
if (inc.name !== name) return;
increases.push({
title: t.title,
value: resIncValue(inc, taken),
formula: resIncFormula(inc, taken),
at: copyAtText(inc.attr, taken)
});
/* Relentless Endurance: each copy of Increased Stamina gives 1 more Stamina Point */
ownedTalents(function (u) {
return (
u.perTake && u.perTake.talent.toLowerCase() === t.title.toLowerCase() && u.perTake.name === name
);
}).forEach(function (u) {
increases.push({ title: u.title, value: u.perTake.amount });
});
});
});
var start = resStartValue(resource),
startCalc =
(resource.base ? resource.base + " + " : "") +
ABBR[attr] +
" " +
fmtNum(A[attr] || 0) +
(resource.min && start === resource.min && (resource.base || 0) + (A[attr] || 0) < resource.min
? " (minimum " + resource.min + ")"
: ""),
total =
start +
sum(
increases.map(function (source) {
return source.value;
})
);
st.resourceMax[name] = total;
addStat(st, {
title: name + " Maximum",
kind: "resource",
value: total,
calc: joinCalc([startCalc].concat(groupRepeats(increases)))
});
});
}
/* Ranks from talents, with the talents behind each rank as its calculation. */
function addRankStats(st) {
Object.keys(C.ranks)
.sort()
.forEach(function (name) {
addStat(st, {
title: name,
label: name + " Rank",
kind: "rank",
value: C.ranks[name],
calc: joinCalc(sourceTexts(gainSources("ranks", name)))
});
});
}
/* A save DC or attack-modifier formula matters if the character uses that tradition: they have its
Spellcasting talent (for spell formulas) or the rank, or a talent mentions it by name. */
function formulaRelevant(base, isSpell, rank, talentText) {
var lower = base.toLowerCase(),
named = base === rank || new RegExp("\\b" + base + "\\b").test(talentText);
if (!isSpell) return named;
return (
S.talents.some(function (taken) {
var t = T(taken.title);
return (
taken.title.toLowerCase() === lower + " spellcasting" ||
(t.entry.has("spellcasting") && t.entry.has(lower))
);
}) ||
(!T(base + " Spellcasting") && named)
);
}
/* Special skills: one group per tradition ("Divine", "Divine Spells", "Martial", ...) with its rank,
attack modifier and save DC. Spell and plain groups of the same rank are merged; ranks without
any formula still get a line. */
function specialStats(st) {
var groups = formulaGroups(st);
addMartialAttack(groups.Martial);
mergeSpellGroups(groups);
var specials = Object.keys(groups)
.sort()
.map(function (k) {
groups[k].cells.sort(function (x, y) {
return y.atk - x.atk || y.spell - x.spell;
});
return groups[k];
})
.filter(function (g) {
return g.relevant;
});
return specials.concat(uncoveredRanks(specials));
}
/* Every formula the character can use (it needs its rank), grouped by tradition. Relevant formulas
are also added to st.list. */
function formulaGroups(st) {
var groups = {},
talentText = S.talents
.map(function (taken) {
var t = T(taken.title);
return t.title + " " + (t.tree || "") + " " + t.entry.text();
})
.join(" ");
/* Untrained Armour Penalty and Clumsy: a "penalty to Attack Rolls", so every attack modifier (Ki, spells) */
var penalty = attackPenalty();
D.formulas.forEach(function (f) {
var result = evalFormula(f.expr);
if (!result) return;
var isAttack = /Modifier$/.test(f.title);
if (isAttack) result = { total: result.total + penalty.total, calc: result.calc + penalty.calc };
var value = isAttack ? sgn(result.total) : result.total,
base = traditionOf(f.title),
isSpell = / Spell (Save DC|Attack Modifier)$/.test(f.title),
tradition = isSpell ? base + " Spells" : base,
rank =
Object.keys(C.ranks).filter(function (k) {
return new RegExp("\\b" + k + "\\b").test(f.expr);
})[0] || "",
relevant = formulaRelevant(base, isSpell, rank, talentText);
var g =
groups[tradition] ||
(groups[tradition] = {
trad: tradition,
base: base,
spell: isSpell,
rank: rank,
n: rank ? C.ranks[rank] : null,
hasAttack: false,
relevant: relevant,
cells: []
});
g.cells.push({ title: f.title, val: value, calc: result.calc, atk: isAttack, spell: isSpell });
if (relevant) addStat(st, { title: f.title, kind: "formula", value: value, calc: result.calc });
if (isAttack) g.hasAttack = true;
if (!g.rank && rank) {
g.rank = rank;
g.n = C.ranks[rank];
}
});
return groups;
}
/* "Pact Spells" folds into "Pact" when both are relevant and share the rank: one row, all cells. */
function mergeSpellGroups(groups) {
Object.keys(groups).forEach(function (k) {
var g = groups[k],
plain = groups[g.base];
if (g.spell && g.relevant && plain && plain.relevant && plain.rank === g.rank) {
plain.cells = g.cells.concat(plain.cells);
g.relevant = false;
}
});
}
/* A line for each rank that no formula group shows. */
function uncoveredRanks(specials) {
return Object.keys(C.ranks)
.sort()
.filter(function (rank) {
return !specials.some(function (g) {
return g.rank === rank;
});
})
.map(function (rank) {
return { trad: rank, rank: rank, n: C.ranks[rank] };
});
}
/* Martial has no attack formula in the rules index: it uses the better of Precision and Strength. */
function addMartialAttack(martial) {
if (!martial || C.ranks.Martial == null || martial.hasAttack) return;
var A = C.attr,
attr = (A.Precision || 0) > (A.Strength || 0) ? "Precision" : "Strength";
var penalty = attackPenalty();
martial.hasAttack = true;
martial.cells.push({
title: "Weapon Attack Modifier",
val: sgn((A[attr] || 0) + C.ranks.Martial + penalty.total),
calc: ABBR[attr] + " " + fmtNum(A[attr] || 0) + " + Martial " + C.ranks.Martial + penalty.calc,
atk: true,
spell: false
});
}
/* Intricate and ranged weapons use Precision; Finesse weapons the better of Strength and Precision. */
function weaponAttribute(it) {
var A = C.attr;
if (/\bIntricate\b/.test(it.props)) return "Precision";
if (/Finesse/.test(it.props)) return A.Strength >= A.Precision ? "Strength" : "Precision";
return /Ranged|Ammunition/.test(it.props) || /Bow|Crossbow|Sling/i.test(it.category)
? "Precision"
: "Strength";
}
/* The weapons in the character's gear, by title. */
function ownedWeapons() {
return Object.keys(S.gear)
.map(function (slug) {
return S.gear[slug] > 0 && D.itemBySlug[slug];
})
.filter(function (it) {
return it && it.shopCategory === CAT.WEAPONS;
})
.sort(compareTitles);
}
/* The worn armour or shield the character lacks the training for (Untrained Armour Penalty), or null. */
function untrainedGear() {
return (
[wornArmour(), wornShield()].filter(function (it) {
return it && !gearRequirements(it).trained;
})[0] || null
);
}
function addWeaponStats(st) {
var martial = C.ranks.Martial || 0,
penalty = attackPenalty();
ownedWeapons().forEach(function (it) {
var attr = weaponAttribute(it),
w = weaponInfo(it),
heavy = propN(it.props, "Heavy") || 0,
accurate = /\bAccurate\b/.test(it.props) ? RULES.accurate : 0;
/* too weak for a Heavy weapon: its attacks have Disadvantage (also in Warnings) */
w.disadvantage =
heavy && C.attr.Strength < heavy
? "Disadvantage: Heavy (" + heavy + "), Str " + sgn(C.attr.Strength)
: "";
addStat(st, {
title: it.title,
label: "Attack with " + it.title,
kind: "weapon",
value: sgn(C.attr[attr] + martial + accurate + penalty.total),
calc:
ABBR[attr] +
" " +
fmtNum(C.attr[attr]) +
" + Martial Rank " +
martial +
(accurate ? " + Accurate " + accurate : "") +
penalty.calc,
after: w.dice ? w.dice + (w.types.length ? " " + w.types.join(" or ") + " Damage" : "") : "",
pre: "Attack",
weapon: w
});
});
}
/* --- companions (Animal Companion): the chosen creature's page, with what the talents change --- */
/* Each chosen creature with its Hit Point Maximum (the page's HP plus Beast Bond and the like) and
the talent's notes ("Fey Spirit", "Intelligence -1"). */
function companionStats() {
return chosenCreatures().map(function (c) {
var info = c.info,
spec = c.talent.creature,
hpTalents = ownedTalents(function (t) {
return t.companionHp;
}),
hpBonus = hpTalents.map(function (t) {
var name = t.companionHp.rank,
rank = isSkill(D, name)
? rankTotal("skills", name)
: isExpertise(name)
? rankTotal("expertise", name)
: C.ranks[name] || 0;
return {
title: t.title,
value: t.companionHp.per * rank,
calc: t.companionHp.per + " × " + t.companionHp.rank + " Rank " + rank
};
}),
hp = isNaN(info.hp)
? null
: info.hp +
sum(
hpBonus.map(function (b) {
return b.value;
})
);
return {
talent: c.talent.title,
info: info,
hp: hp,
hpCalc: isNaN(info.hp)
? "no HP in the rules yet"
: joinCalc(
[info.title + " " + info.hp].concat(
hpBonus.map(function (b) {
return b.title + " " + b.calc;
})
)
),
hpBonus: hpBonus.length > 0,
notes: [
spec.type ? "Type: " + spec.type : "",
spec.intelligence
? "Intelligence " + spec.intelligence.replace("-", "\u2212") + " (set by " + c.talent.title + ")"
: ""
].filter(Boolean)
};
});
}
function companionsBoxHtml(st) {
if (!st.companions.length) return "";
return (
'<div class="lcc-minibox lcc-companions"><span class="lcc-boxh">Companion</span>' +
st.companions
.map(function (c) {
var info = c.info,
cells = [
["Threat", info.threat == null ? NOT_STATED : String(info.threat)],
["HP", c.hp == null ? NOT_STATED : String(c.hp)],
["Armour", info.armour || NOT_STATED],
["Evasion", info.evasion || NOT_STATED],
["Speed", info.speed || NOT_STATED]
];
return (
'<div class="lcc-comp"><div class="lcc-comphead">' +
linkHtml(info.title, info.title) +
'<small class="lcc-muted">' +
esc([info.kindLine, "from " + c.talent].filter(Boolean).join(" · ")) +
"</small></div>" +
'<div class="lcc-compstats">' +
cells
.map(function (x) {
return (
'<span><span class="lcc-spect">' +
x[0] +
"</span><b>" +
esc(x[1]) +
"</b>" +
(x[0] === "HP" && c.hpBonus ? "<small>" + esc(c.hpCalc) + "</small>" : "") +
"</span>"
);
})
.join("") +
"</div>" +
(c.notes.length ? '<p class="lcc-compnote">' + esc(c.notes.join(" · ")) + "</p>" : "") +
(info.features.length
? '<ul class="lcc-compfeat">' +
info.features
.map(function (f) {
return (
"<li><b>" +
esc(f.name) +
".</b> " +
(f.text ? esc(f.text) : '<span class="lcc-muted">(no text in the rules yet)</span>') +
"</li>"
);
})
.join("") +
"</ul>"
: "") +
"</div>"
);
})
.join("") +
"</div>"
);
}
/* --- Unarmed Strike: a row of its own once a talent or a picked technique changes or uses it --- */
/* The owned talents and picked spells or techniques whose text names an Unarmed Strike, each once. */
function unarmedSources() {
var out = [],
seen = {};
var add = function (title, text) {
if (!seen[title] && /Unarmed Strike/i.test(text)) {
seen[title] = 1;
out.push({ title: title, text: text });
}
};
S.talents.forEach(function (taken) {
var t = T(taken.title);
add(t.title, t.entry.text());
});
Object.keys(S.picks).forEach(function (k) {
(S.picks[k].items || []).forEach(function (slug) {
var e = D.bySlug[slug];
/* techniques (Ki Strike) are cards of their own, not part of the strike */
if (e && !isTechnique(e)) add(e.title, e.text());
});
});
return out;
}
function isTechnique(e) {
return (e.tags || []).some(function (tag) {
return /_technique$/.test(tag);
});
}
/* The Unarmed Strike page gives the action, the attack (Strength + Martial Rank) and the damage
(equal to Strength, minimum 1). Talents may change the action ("as an Action instead of a Double
Action") or the damage ("deal 1d6 + Strength Bludgeoning Damage": Pugilist). Techniques (Ki
Strike: "Make an Unarmed Strike. On a hit, ...") are not listed: they are cards of their own. */
function addUnarmedStats(st) {
var page = D.byTitle["unarmed strike"],
sources = unarmedSources();
if (!page || !sources.length) return;
var A = C.attr,
martial = C.ranks.Martial || 0,
penalty = attackPenalty(),
act = field(page.text(), "Execution") || "",
str = A.Strength || 0,
dice = String(Math.max(1, str)),
dcalc = "Str " + sgn(str) + " (minimum 1)",
extras = [],
changed = false;
/* Only wordings that change or add to the strike make the row: a talent that merely names it
(Improved Critical, Extra Attack, Commander's Strike) does not. */
sources.forEach(function (src) {
var m = /make an Unarmed Strike as an? ((?:Free |Double |Triple |Bonus )?Action) instead/i.exec(src.text);
if (m) {
changed = true;
act = m[1].replace(/\b\w/g, function (c) {
return c.toUpperCase();
});
}
/* "Your Unarmed Strike deal 1d4 + Strength damage" (Iron Fists); Ki Unlocked's "Unarmed Strikes
deal 1d4 Strength damage" is read the same way, as 1d4 + Strength */
m =
/\bUnarmed Strikes? deals? (\d+d\d+)(?:\s*([+\u2212-])?\s*([A-Z][a-z]+))? (?:Bludgeoning )?damage/i.exec(
src.text
);
if (m && (!m[3] || ATTRS.indexOf(m[3]) >= 0)) {
changed = true;
var d = attrSub(m[1] + (m[3] ? " " + (m[2] || "+") + " " + m[3] : ""));
dice = d.txt;
dcalc = src.title + (d.calc ? ": " + d.calc : "");
}
/* Demon Claws: "Once per Turn, your Unarmed Strikes deal additional 1d4 Shadow Damage" */
m =
/(Once per (?:Turn|Round),\s*)?(?:your )?Unarmed Strikes? deals? (?:an )?additional (\d+d\d+)(?: ([A-Z][a-z]+))? damage/i.exec(
src.text
);
if (m) {
changed = true;
extras.push({
title: src.title,
text:
"+" +
m[2] +
(m[3] ? " " + m[3] : "") +
(m[1] ? " " + m[1].replace(/,\s*$/, "").toLowerCase() : " on every hit")
});
}
});
if (!changed) return;
addStat(st, {
title: page.title,
label: "Attack with " + page.title,
kind: "weapon",
value: sgn(str + martial + penalty.total),
calc: "Str " + fmtNum(str) + " + Martial Rank " + martial + penalty.calc,
after: dice + " Bludgeoning Damage",
pre: "Attack",
weapon: { act: act, dice: dice, dcalc: dcalc, types: ["Bludgeoning"], props: [], extras: extras }
});
}
/* Heavy armour or weapons without the Strength for them, and armour or a shield without its
training talent. */
function gearWarnings() {
var warn = [];
ownedWeapons().forEach(function (it) {
var heavy = propN(it.props, "Heavy") || 0;
if (heavy && C.attr.Strength < heavy)
warn.push(
it.title +
" is Heavy (" +
heavy +
"): your Strength is " +
sgn(C.attr.Strength) +
", so you have Disadvantage on attack rolls and on Strength and Agility saving throws, and your Walking Speed is halved."
);
});
[wornArmour(), wornShield()].forEach(function (it) {
if (!it) return;
var need = gearRequirements(it);
if (!need.strongEnough)
warn.push(
it.title +
" is Heavy (" +
need.heavy +
"): your Strength is " +
sgn(C.attr.Strength) +
", so you have Disadvantage on attack rolls and on Strength and Agility saving throws, and your Walking Speed is halved."
);
if (!need.trained)
warn.push(
"No " +
need.training +
" for " +
it.title +
": " +
sgn(RULES.untrainedAttack) +
" to attack rolls and no spellcasting (see " +
"Untrained Armour Penalty" +
")."
);
});
return warn;
}
function saveStats() {
return D.saves.map(function (s) {
var rank = (S.saves[s.title] || 0) + (C.ranks[s.title] || 0),
attr = C.attr[s.attr] || 0;
return {
title: s.title,
attr: s.attr,
rank: rank,
value: attr + rank,
calc: ABBR[s.attr] + " " + fmtNum(attr) + " + rank " + rank
};
});
}
/* Evaluates "8 + Sorcery + Spellcraft Rank"-style formulas; only shown when the character has the rank. */
function evalFormula(expr) {
var parts = expr.split("+").map(function (p) {
return p.trim();
}),
total = 0,
usesRank = false,
okRank = true,
calc = [];
for (var i = 0; i < parts.length; i++) {
var p = parts[i].replace(/\s*Rank$/, "").trim();
if (/^\d+$/.test(p)) {
total += +p;
calc.push(p);
continue;
}
var alts = p.split(/\s+or\s+/),
best = null,
bestW = "";
for (var j = 0; j < alts.length; j++) {
var w = alts[j].trim(),
v = null;
if (ATTRS.indexOf(w) >= 0) v = C.attr[w];
else if (D.rankNames[w]) {
usesRank = true;
v = C.ranks[w] || 0;
if (!v) okRank = false;
} else return null;
if (best == null || v > best) {
best = v;
bestW = w;
}
}
total += best;
calc.push((ABBR[bestW] || bestW) + " " + fmtNum(best));
}
if (!usesRank || !okRank) return null;
return { total: total, calc: joinCalc(calc) };
}
/* A formula for a narrow stat card: it may wrap at its operators, but a short term (up to 22
characters, about one phone line) stays in one piece. Operators inside brackets do not count:
a longer term with a bracket ("Increased Stamina ×2 (2 + ½ Con = 3 each)") may wrap only before
its bracket. */
function calcHtml(c) {
var parts = [],
cur = "",
depth = 0,
str = String(c || ""),
op = /^( [+\u2212] |, |; | \u00b7 )/;
for (var i = 0; i < str.length; i++) {
var ch = str.charAt(i),
m = depth ? null : op.exec(str.slice(i));
if (m) {
parts.push(cur, m[1]);
cur = "";
i += m[1].length - 1;
continue;
}
if (ch === "(") depth++;
if (ch === ")" && depth) depth--;
cur += ch;
}
parts.push(cur);
var nw = function (x) {
return '<span class="lcc-nw">' + esc(x) + "</span>";
};
return parts
.filter(function (part) {
return part !== "";
})
.map(function (part) {
if (op.test(part) && op.exec(part)[1] === part) return esc(part);
if (part.length <= 22) return nw(part);
var at = part.indexOf(" (");
return at > 0 ? nw(part.slice(0, at)) + " " + nw(part.slice(at + 1)) : esc(part);
})
.join("");
}
function shortLabel(x) {
return x.label
.replace(/ Spell Attack Modifier$/, " attack")
.replace(/ Attack Modifier$/, " attack")
.replace(/ Spell Save DC$/, " DC")
.replace(/ Save DC$/, " DC")
.replace(/^Attack with (.*)$/, "$1");
}
function armourBoxHtml(st) {
var statByTitle = statsByTitle(st),
armourClass = statByTitle["Armour Class"],
protectiveStat = statByTitle.Protective,
protectiveValue = st.protective || 0,
restricting = st.restricting || 0,
armourTitle = st.armTitle;
var cell = function (label, target, val, sub) {
return (
'<span class="lcc-armv"><span class="lcc-stitle">' +
linkHtml(target, label) +
"</span><b>" +
esc(val) +
"</b><small>" +
esc(
String(sub)
.split(" + ")
.map(function (q) {
return q.replace(/ /g, "\u00a0");
})
.join(" + ")
) +
"</small></span>"
);
};
return (
'<div class="lcc-minibox lcc-armourbox"><span class="lcc-boxh">Armour' +
(armourTitle ? ": " + esc(armourTitle) : "") +
'</span><div class="lcc-armgrid">' +
cell(
"Armour Class",
"Armour Class",
armourClass ? armourClass.value : "",
armourClass ? armourClass.calc : ""
) +
cell("Protective", "Protective", protectiveValue, protectiveStat ? protectiveStat.calc : "") +
cell(
"Restricting",
"Restricting",
restricting,
st.restrictingNote
? (restricting ? "\u2212" + restricting + " Evasion Class · " : "") + st.restrictingNote
: restricting
? "\u2212" + restricting + " Evasion Class"
: armourTitle
? armourTitle + " has none"
: "no armour worn"
) +
"</div></div>"
);
}
/* The columns of the Special Skills table, on the page and in the note. A row keeps the formula
cells of each column under the column's key. */
var SPECIAL_COLUMNS = [
{ key: "attack", title: "Attack Modifier" },
{ key: "spellSaveDc", title: "Spell Save DC" },
{ key: "saveDc", title: "Save DC" }
];
/* One row per special skill (st.specials grouped by rank, or by tradition when it has no rank):
{ name, rank (null without one), attack: [cell...], spellSaveDc: [...], saveDc: [...] }. */
function specialRows(st) {
var byName = {},
order = [];
st.specials.forEach(function (group) {
var name = group.rank || group.trad;
if (!byName[name]) {
byName[name] = { name: name, rank: group.rank ? group.n : null };
SPECIAL_COLUMNS.forEach(function (column) {
byName[name][column.key] = [];
});
order.push(name);
}
(group.cells || []).forEach(function (cell) {
byName[name][cell.atk ? "attack" : cell.spell ? "spellSaveDc" : "saveDc"].push(cell);
});
});
return order.map(function (name) {
return byName[name];
});
}
/* The columns that have a value in at least one row; the page and the note show only these. */
function specialColumnsUsed(rows) {
return SPECIAL_COLUMNS.filter(function (column) {
return rows.some(function (row) {
return row[column.key].length;
});
});
}
function specialSkillsHtml(st) {
var rows = specialRows(st);
if (!rows.length) return "";
var cols = specialColumnsUsed(rows);
var cell = function (cs, lab) {
if (!cs.length) return '<span class="lcc-sv none" data-col="' + esc(lab) + '">\u2013</span>';
return (
'<span class="lcc-sv" data-col="' +
esc(lab) +
'">' +
cs
.map(function (c) {
return (
'<span class="lcc-svi" title="' +
esc(c.title + ": " + c.calc) +
'">' +
(cs.length > 1
? '<span class="lcc-svl">' + linkHtml(c.title, traditionOf(c.title)) + "</span>"
: "") +
"<b>" +
esc(c.val) +
"</b><small>" +
calcHtml(c.calc) +
"</small></span>"
);
})
.join("") +
"</span>"
);
};
return (
'<div class="lcc-specials"><span class="lcc-boxh">Special Skills</span><div class="lcc-sgrid" style="--n:' +
cols.length +
'"><span class="lcc-sh">Special Skill</span>' +
cols
.map(function (column) {
return '<span class="lcc-sh c">' + column.title + "</span>";
})
.join("") +
rows
.map(function (r) {
return (
'<span class="lcc-sname"><b>' +
linkHtml(r.name, r.name) +
"</b>" +
(r.rank != null ? ' <span class="lcc-muted">Rank\u00a0' + r.rank + "</span>" : "") +
"</span>" +
cols
.map(function (column) {
return cell(r[column.key], column.title);
})
.join("")
);
})
.join("") +
"</div></div>"
);
}
function statCardHtml(x, extraCls) {
return (
'<div class="lcc-stat' +
(extraCls ? " " + extraCls : "") +
'"><span class="lcc-stitle" title="' +
esc(x.label) +
'">' +
linkHtml(x.title, shortLabel(x)) +
"</span><b>" +
esc(x.value) +
'</b><span class="lcc-calc">' +
(x.pre ? esc(x.pre) + ": " : "") +
calcHtml(x.calc) +
(x.after ? '<span class="lcc-after' + (x.pre ? " lcc-dmg" : "") + '">' + esc(x.after) + "</span>" : "") +
"</span></div>"
);
}
/* The core stats in order, for the page and the note's Statistic table. On the page Armour Class
and Protective are in the Armour box and Evasion Class in its own box; the rest are cards. */
var CORE_STATS = [
{ title: "Hit Point Maximum", page: "card" },
{ title: "Long Rest", page: "card", noteLink: OB + "Long Rest" + CB + " Hit Point Gain" },
{ title: "Armour Class", page: "armour" },
{ title: "Evasion Class", page: "evasion" },
{ title: "Protective", page: "armour", noteOnlyIfAboveZero: true },
{ title: "Walking Speed", page: "card" },
{ title: "Carrying Capacity", page: "card" }
];
function statsByTitle(st) {
var by = {};
st.list.forEach(function (x) {
if (!by[x.title]) by[x.title] = x;
});
return by;
}
function renderStats(openProblems) {
var provisional = (openProblems || problems()).some(function (x) {
return (x.step === "attr" || x.step === "anc") && !x.soft;
}),
st = stats(),
by = statsByTitle(st);
setStepBody(
"stats",
(provisional
? '<p class="lcc-hint lcc-todo-hint lcc-provisional">Provisional: these numbers change as you finish steps\u00a0' +
stepById("attr").num +
" and " +
stepById("anc").num +
".</p>"
: "") +
attributeStripHtml(st) +
'<div class="lcc-boxrow">' +
armourBoxHtml(st) +
evasionBoxHtml(by["Evasion Class"]) +
"</div>" +
/* each warning sits under what it is about: the armour box, the Carrying Capacity card */
st.warn.map(statWarningHtml).join("") +
coreCardsHtml(st, by) +
(st.carryWarn ? '<p class="lcc-carrywarn">' + esc(capacityWarningShort()) + "</p>" : "") +
resourcesBoxHtml(st) +
specialSkillsHtml(st) +
weaponsBoxHtml(st) +
companionsBoxHtml(st)
);
}
function statWarningHtml(warning) {
return '<div class="lcc-msg lcc-warn">' + esc(warning) + "</div>";
}
/* One tile per attribute, with its saving throw underneath when it has one. */
function attributeStripHtml(st) {
var saveOf = {};
st.saves.forEach(function (x) {
saveOf[x.attr] = x;
});
return (
'<div class="lcc-attrline">' +
ATTRS.map(function (a) {
var save = saveOf[a];
return (
'<span class="lcc-attrbox' +
(save ? " hassave" : "") +
'"><small>' +
linkHtml(a, ABBR[a]) +
"</small><b>" +
sgn(C.attr[a]) +
"</b>" +
(save
? '<span class="lcc-savev" title="' +
esc(save.title) +
": " +
esc(save.calc) +
'"><span>Save</span><b>' +
sgn(save.value) +
"</b></span>"
: "") +
"</span>"
);
}).join("") +
"</div>"
);
}
function evasionBoxHtml(ec) {
if (!ec) return "";
return (
'<div class="lcc-minibox lcc-ecbox"><span class="lcc-boxh">Evasion</span><span class="lcc-armv"><span class="lcc-stitle">' +
linkHtml("Evasion Class", "Evasion Class") +
"</span><b>" +
esc(ec.value) +
"</b><small>" +
calcHtml(ec.calc) +
"</small></span></div>"
);
}
/* The core stat cards, with a Death Save card after Long Rest (in the note it is a row of the
Saving Throws table, so it is not one of CORE_STATS). */
function coreCardsHtml(st, by) {
var deathSave = statCardHtml({
title: "Death Saving Throw",
label: "Death Save",
value: sgn(st.deathSave),
calc: "1d20 + Con " + fmtNum(st.deathSave)
});
return (
'<div class="lcc-stats lcc-corestats">' +
CORE_STATS.filter(function (c) {
return c.page === "card" && by[c.title];
})
.map(function (c) {
return statCardHtml(by[c.title]) + (c.title === "Long Rest" ? deathSave : "");
})
.join("") +
"</div>"
);
}
function resourcesBoxHtml(st) {
var resources = st.list.filter(function (x) {
return x.kind === "resource";
});
if (!resources.length) return "";
return (
'<div class="lcc-minibox lcc-resbox"><span class="lcc-boxh">' +
linkHtml("Resource", "Resources") +
'</span><div class="lcc-resgrid">' +
resources
.map(function (x) {
/* link the rules page for the resource, under its own title or its label */
var target = D.byTitle[x.title.toLowerCase()]
? x.title
: D.byTitle[(x.label || "").toLowerCase()]
? x.label
: x.title;
return (
'<span class="lcc-armv"><span class="lcc-stitle">' +
linkHtml(target, shortLabel(x)) +
"</span><b>" +
esc(x.value) +
"</b><small>" +
calcHtml(x.calc) +
"</small></span>"
);
})
.join("") +
"</div></div>"
);
}
function weaponsBoxHtml(st) {
var weapons = st.list.filter(function (x) {
return x.kind === "weapon";
});
if (!weapons.length) return "";
return (
'<div class="lcc-minibox lcc-weapons"><span class="lcc-boxh">Weapon Attacks</span><div class="lcc-wrow lcc-whead" aria-hidden="true"><span>Weapon</span><span>Action</span><span>Attack</span><span>Damage</span></div>' +
weapons.map(weaponRowHtml).join("") +
"</div>"
);
}
function weaponRowHtml(x) {
var w = x.weapon;
return (
'<div class="lcc-wrow"><span class="lcc-wname">' +
linkHtml(x.title, x.title) +
(w.props.length
? '<small class="lcc-wprops"><span class="lcc-spect">Properties</span>' + wPropsHtml(w) + "</small>"
: "") +
'</span><span class="lcc-wv"><span class="lcc-spect">Action</span><span class="lcc-wdmg">' +
(w.act
? linkHtml(w.act, w.act)
: '<span class="lcc-muted" title="The weapon’s rules page states no attack action">' +
NOT_STATED +
"</span>") +
'</span></span><span class="lcc-wv"><span class="lcc-spect">Attack</span><b>' +
esc(x.value) +
"</b><small>" +
calcHtml(x.calc) +
"</small>" +
(w.disadvantage ? '<small class="lcc-wdis">' + esc(w.disadvantage) + "</small>" : "") +
'</span><span class="lcc-wv"><span class="lcc-spect">Damage</span><span class="lcc-wdmg">' +
wDamageHtml(w) +
"</span>" +
(w.dice ? "<small>" + esc(w.dcalc || "no attribute in this weapon’s rules") + "</small>" : "") +
(w.extras || [])
.map(function (x) {
return '<small class="lcc-wextra">' + linkHtml(x.title, x.title) + ": " + esc(x.text) + "</small>";
})
.join("") +
"</span></div>"
);
}
/* The Character Analysis step (same rules as the Character Analyzer). Part of App(root); shared state in
app/01-main.js. */
/* The analysis works on LP: every talent spreads its cost over its tags (see lpByTag), and the
shares below are percentages of the LP that carry such a tag. For the roles, what was spent on
learning techniques, spells and the like counts by what was learned (see roleEntries). */
var ANALYSIS = {
/* power types: where the character's power comes from (the Source of Power bar) */
types: [
{ key: "martial", label: "Martial", color: "#166538" },
{ key: "spellcasting", label: "Spellcaster", color: "#9d271d" },
{ key: "magical", label: "Magical", color: "#765680" }
],
sources: ["arcane", "divine", "pact", "spiritual", "innate"],
roles: ["offensive", "defensive", "support", "control", "mobility", "utility"],
roleNouns: {
offensive: "offense",
defensive: "defense",
support: "support",
control: "control",
mobility: "mobility",
utility: "utility"
},
/* a spell source (arcane, divine...) is named in the sentence when it has at least this share
of the spellcasting LP; with none that large the caster is "eclectic" */
sourceShare: 30,
/* a caster or supernatural character is "full" at this share of one power type... */
pureShare: 70,
/* ...and a martial one only at this higher share, since most characters own some martial talents */
fullMartial: 85,
/* the adjective for a magical (non-spell) source; noFlavour when no source is large enough */
flavours: { divine: "holy", pact: "eldritch", spiritual: "mystic", innate: "gifted" },
noFlavour: "supernatural",
/* how strongly the sentence puts the role focus: min is the share of role LP the top two roles
hold together; the first band reached is used, and below the last one no focus is named */
bands: [
{ min: 80, focus: "single-mindedly", neglect: "largely" },
{ min: 65, focus: "heavily", neglect: "largely" },
{ min: 50, focus: "mainly", neglect: "somewhat" }
],
/* For the power types, each picked spell, technique, rune, formula or schema counts as this many LP
of its own tags (a talent costs 3-5 LP and grants several picks, so a pick weighs a small part of it). */
itemWeight: 0.2,
/* Talents that teach nothing themselves but make what was learned better or usable more often: their
LP joins that of the talents that teach it. A spell tradition is named as in sources, the rest by
the tag of what is learned. "mana" is for every tradition. A Martial Rank also makes ordinary
attacks better, so Martial Practice is not here: it counts by its own tags. */
poolTalents: {
"Increased Mana": "mana",
"Spellcraft Practice": "arcane",
"Arcane Spell Memory": "arcane",
"Prayer Practice": "divine",
"Divine Spell Memory": "divine",
"Channelling Practice": "spiritual",
"Spiritual Spell Memory": "spiritual",
"Invocation Practice": "pact",
"Increased Spell Slots": "pact",
"Instinct Practice": "innate",
"Increased Stamina": "martial_technique",
"Increased Ki": "ki_technique",
"Increased Metamagic": "metamagic",
"Alchemy Practice": "alchemical_formula",
"Runecraft Practice": "rune",
"Artifice Practice": "schema"
},
/* A second role counts as a focus too when it has at least this share of the top role's points. */
secondRoleRatio: 0.5,
/* Classification: below minorShare the second power source doesn't count (pure); at hybridShare
the third source makes the character a hybrid. */
minorShare: 20,
hybridShare: 25,
/* usesFlavour: the phrase names the supernatural flavour ("holy", "eldritch", ...). */
classes: {
"pure-martial": {
usesFlavour: false,
phrase: function () {
return "full martial";
}
},
"pure-spellcasting": {
usesFlavour: false,
phrase: function (s) {
return s + "full caster";
}
},
"pure-magical": {
usesFlavour: true,
phrase: function (s, f) {
return "pure " + f;
}
},
hybrid: {
usesFlavour: true,
phrase: function (s, f) {
return f + " martial " + s + "caster";
}
},
"martial-half-caster": {
usesFlavour: false,
phrase: function (s) {
return "martial " + s + "half-caster";
}
},
"supernatural-half-caster": {
usesFlavour: true,
phrase: function (s, f) {
return f + " " + s + "caster";
}
},
"martial-half-supernatural": {
usesFlavour: true,
phrase: function (s, f) {
return f + " martial";
}
}
},
groupColors: {
Ancestry: "#a26353",
Arcane: "#2788bd",
Crafting: "#8a6d4f",
Divine: "#d9a520",
General: "#8c857a",
Innate: "#765680",
Martial: "#166538",
Pact: "#3d3a8c",
Root: "#6f8a2b",
Spellcasting: "#9d271d",
Spiritual: "#2f8f83"
},
/* colours for talent groups that have none of their own above, handed out in this order */
extra: ["#c07a4a", "#4f7d9c", "#b05f86", "#5f6f52", "#6b6257"]
};
var POWER_TYPE_KEYS = ANALYSIS.types.map(function (type) {
return type.key;
});
/* Some rules pages tag "spellcaster" where most say "spellcasting"; the analysis treats them as one. */
function normaliseTags(tags) {
return tags.map(function (g) {
return g === "spellcaster" ? "spellcasting" : g;
});
}
function analysisTags(t) {
return normaliseTags(t.entry.tags);
}
function talentGroupName(t) {
var g = String(t.group || "")
.replace(/\s+/g, " ")
.trim();
if (!g || g === "Other") g = t.isAncestry ? "Ancestry Talent" : "No group";
return g.replace(/ Talents?$/i, "");
}
/* Each taken talent once, with how many copies were taken and its analysis tags. The additional
ancestry's LP comes last as an Ancestry entry with no tags, so the LP charts add up to the LP spent
(it has no power or role tags, so the type and role charts leave it out). Empty when no talent is
taken: an additional ancestry alone is no analysis. */
function analysedTalents() {
var out = ownedTalentTitles().map(function (title) {
var t = T(title);
return { t: t, copies: copiesOf(title), tags: analysisTags(t) };
});
if (out.length && S.extra && anc(S.extra))
out.push({
t: {
title: S.extra,
cost: extraLpOf(S.extra),
group: "Ancestry Talent",
tree: S.extra,
picks: [],
addsLists: [],
unlocks: false
},
copies: 1,
tags: []
});
return out;
}
function itemGiver(t) {
return !!(t.picks.length || t.addsLists.length || t.unlocks);
}
function analysedPicks() {
var seen = {},
out = [];
var addI = function (slug) {
var e = D.bySlug[slug];
if (!e || seen[slug]) return;
seen[slug] = 1;
out.push({
t: { title: e.title, cost: ANALYSIS.itemWeight, group: "", item: true },
copies: 1,
tags: normaliseTags(e.tags)
});
};
Object.keys(S.picks).forEach(function (k) {
var spec = pickSpec(k);
if (!spec || /^prepared /i.test(spec.dest)) return;
(S.picks[k].items || []).forEach(addI);
});
preparedSpecs().forEach(function (ps) {
if (/spell list$/i.test(ps.from)) (C.lists[ps.from] || []).forEach(addI);
});
return out;
}
/* Talents that grant spells or techniques keep only their power-type tags; their picks count instead. */
function analysisEntries() {
return analysedTalents()
.map(function (p) {
return itemGiver(p.t)
? {
t: p.t,
copies: p.copies,
tags: p.tags.filter(function (g) {
return POWER_TYPE_KEYS.indexOf(g) >= 0;
})
}
: p;
})
.concat(analysedPicks());
}
/* What a pick belongs to: a spell to its tradition (by the list or the book it stands in), anything
else to its own kind. "" when that is not known. */
function learnedPool(tag, list) {
if (tag && tag !== "spell") return tag;
if (/spellbook/i.test(list)) return "arcane";
return (
ANALYSIS.sources.filter(function (source) {
return String(list).toLowerCase().indexOf(source) >= 0;
})[0] || ""
);
}
function talentPool(t) {
if (ANALYSIS.poolTalents[t.title]) return ANALYSIS.poolTalents[t.title];
var pick = t.picks[0];
return itemGiver(t) ? learnedPool(pick && pick.alts[0][0].kind.tag, t.addsLists[0] || (pick && pick.dest) || "") : "";
}
/* What the character has learned, by pool: { pool: [the role tags of each] }. Who prepares from the list
of a tradition can have any spell of it, so the whole list counts. Without a role tag it says nothing
about a role, and is left out. */
function learnedRoles() {
var items = {},
pools = {};
var add = function (pool, slugs) {
if (pool) items[pool] = uniq((items[pool] || []).concat(slugs));
};
Object.keys(S.picks).forEach(function (k) {
var spec = pickSpec(k);
if (!spec || /^prepared /i.test(spec.dest)) return;
add(learnedPool(spec.alts[0][0].kind.tag, spec.dest), S.picks[k].items || []);
});
preparedSpecs().forEach(function (ps) {
if (/spell list$/i.test(ps.from)) add(learnedPool("spell", ps.from), preparedPool(ps));
});
Object.keys(items).forEach(function (pool) {
pools[pool] = items[pool]
.map(function (slug) {
var e = D.bySlug[slug];
return ANALYSIS.roles.filter(function (role) {
return e && e.tags.indexOf(role) >= 0;
});
})
.filter(function (roles) {
return roles.length;
});
});
return pools;
}
/* For the roles: the LP of all talents for one kind of learning (Martial Initiate, Martial Techniques I,
Increased Stamina) is one pool, and everything learned from it has the same share of that pool: with
10 LP, one offensive and one defensive technique, 5 LP are offensive and 5 defensive. Increased Mana goes
to the character's spell traditions, by the LP of each. Talents of a pool in which nothing learned has
a role tag count by their own tags, as all others do. */
function roleEntries() {
var learned = learnedRoles(),
lp = {},
mana = 0,
out = [];
analysedTalents().forEach(function (p) {
var pool = talentPool(p.t),
cost = p.t.cost * p.copies;
if (pool === "mana") mana += cost;
else if (learned[pool] && learned[pool].length) lp[pool] = (lp[pool] || 0) + cost;
else out.push(p);
});
var spells = ANALYSIS.sources.filter(function (source) {
return lp[source];
}),
all = sum(
spells.map(function (source) {
return lp[source];
})
);
spells.forEach(function (source) {
lp[source] += (mana * lp[source]) / all;
});
Object.keys(lp).forEach(function (pool) {
learned[pool].forEach(function (roles) {
out.push({ t: { cost: lp[pool] / learned[pool].length, item: true }, copies: 1, tags: roles });
});
});
return out;
}
/* Spreads every entry's LP (cost × copies) evenly over those of its tags that are in keys; entries
with none of them are left out. only(entry) limits which count; entries are the analysisEntries
unless others are given. Returns { totals: LP per key, percent: share per key, total }. */
function lpByTag(keys, only, entries) {
var totals = {};
keys.forEach(function (k) {
totals[k] = 0;
});
(entries || analysisEntries()).forEach(function (p) {
if (only && !only(p)) return;
var hits = keys.filter(function (k) {
return p.tags.indexOf(k) >= 0;
});
if (!hits.length) return;
var share = (p.t.cost * p.copies) / hits.length;
hits.forEach(function (k) {
totals[k] += share;
});
});
var total = sum(
keys.map(function (k) {
return totals[k];
})
),
percent = {};
keys.forEach(function (k) {
percent[k] = total ? (totals[k] / total) * 100 : 0;
});
return { totals: totals, percent: percent, total: total };
}
/* keys sorted by value, largest first; ties keep their original order. */
function sortByValueDesc(keys, valueOf) {
return keys
.map(function (k, i) {
return [k, i];
})
.sort(function (x, y) {
return valueOf(y[0]) - valueOf(x[0]) || x[1] - y[1];
})
.map(function (x) {
return x[0];
});
}
/* The key of ANALYSIS.classes that fits the percentages of the three power types:
- "pure-<type>" when the largest type dominates (a martial needs fullMartial; a caster or
supernatural character needs pureShare, or a second type below minorShare);
- "hybrid" when even the smallest type reaches hybridShare;
- otherwise a mix named after the two largest types. */
function classifyPowerType(percent) {
var bySize = sortByValueDesc(POWER_TYPE_KEYS, function (key) {
return percent[key];
}),
first = bySize[0],
second = bySize[1],
third = bySize[2];
if (first === "martial") {
if (percent.martial >= ANALYSIS.fullMartial) return "pure-martial";
} else if (percent[first] >= ANALYSIS.pureShare || percent[second] < ANALYSIS.minorShare)
return "pure-" + first;
if (percent[third] >= ANALYSIS.hybridShare) return "hybrid";
var pair = [first, second];
if (pair.indexOf("martial") >= 0 && pair.indexOf("spellcasting") >= 0) return "martial-half-caster";
if (pair.indexOf("magical") >= 0 && pair.indexOf("spellcasting") >= 0) return "supernatural-half-caster";
return "martial-half-supernatural";
}
/* The spell sources with any LP, largest first. split is an lpByTag result over ANALYSIS.sources. */
function sourcesLargestFirst(split) {
return sortByValueDesc(
ANALYSIS.sources.filter(function (s) {
return split.totals[s] > 0;
}),
function (s) {
return split.totals[s];
}
);
}
/* The spell sources named in the sentence: the one or two with at least sourceShare
("arcane", "arcane-divine"), "eclectic" when none is that large, "" for a non-caster. */
function spellSourceWord(split) {
if (!split.total) return "";
var named = sourcesLargestFirst(split).filter(function (s) {
return split.percent[s] >= ANALYSIS.sourceShare;
});
return named.length ? named.slice(0, 2).join("-") : "eclectic";
}
/* The adjective for the character's magical (non-spell) talents: "holy", "eldritch mystic", or
noFlavour ("supernatural") when no source with a flavour reaches sourceShare. */
function magicFlavour(split) {
var named = sourcesLargestFirst(split)
.filter(function (s) {
return ANALYSIS.flavours[s] && split.percent[s] >= ANALYSIS.sourceShare;
})
.slice(0, 2);
return named.length
? named
.map(function (s) {
return ANALYSIS.flavours[s];
})
.join(" ")
: ANALYSIS.noFlavour;
}
/* The class phrase of the sentence, e.g. "arcane full caster". The source word is left out when
the flavour already says it ("holy" for divine). */
function classPhrase(key, source, flavour) {
var c = ANALYSIS.classes[key],
shown = c.usesFlavour && ANALYSIS.flavours[source] === flavour ? "" : source;
return c
.phrase(shown ? shown + " " : "", flavour)
.replace(/\s+/g, " ")
.trim();
}
function wordList(words) {
if (words.length <= 1) return words.join("");
return words.slice(0, -1).join(", ") + " and " + words[words.length - 1];
}
/* Which roles the character focuses on: the top role (and a close second), how much of the total
the top two hold (band: "heavily", "mainly"...), and the weakest roles. */
function roleFocus(roles) {
var val = function (r) {
return roles.totals[r];
},
sorted = sortByValueDesc(ANALYSIS.roles, val),
share = roles.percent[sorted[0] ] + roles.percent[sorted[1] ],
band =
ANALYSIS.bands.filter(function (b) {
return share >= b.min;
})[0] || null,
best = val(sorted[0]),
top = ANALYSIS.roles.filter(function (r) {
return val(r) === best;
});
if (top.length === 1) {
var next = val(sorted[1]);
if (next > 0 && next >= best * ANALYSIS.secondRoleRatio)
top = top.concat(
ANALYSIS.roles.filter(function (r) {
return val(r) === next;
})
);
}
top.sort(function (x, y) {
return val(y) - val(x);
});
var others = ANALYSIS.roles.filter(function (r) {
return top.indexOf(r) < 0;
}),
lowestValue = others.length ? Math.min.apply(null, others.map(val)) : 0,
lowest = others.filter(function (r) {
return val(r) === lowestValue;
});
return {
top: top,
band: band,
lowest: lowest,
lowestValue: lowestValue,
everythingElse: lowest.length === others.length
};
}
function analyse() {
var types = lpByTag(POWER_TYPE_KEYS);
var sources = lpByTag(ANALYSIS.sources, function (p) {
return p.tags.indexOf("spellcasting") >= 0;
});
var magic = lpByTag(ANALYSIS.sources, function (p) {
return p.tags.indexOf("magical") >= 0;
});
var roles = lpByTag(ANALYSIS.roles, null, roleEntries());
var key = types.total ? classifyPowerType(types.percent) : null,
flavour = magicFlavour(magic),
source = spellSourceWord(sources);
var label = key ? classPhrase(key, source, flavour) : "character",
focus = roles.total ? roleFocus(roles) : null;
var rolePoints = pct100(
ANALYSIS.roles.map(function (k) {
return roles.totals[k];
})
);
roles.points = {};
ANALYSIS.roles.forEach(function (k, i) {
roles.points[k] = rolePoints[i];
});
return { types: types, roles: roles, label: label, focus: focus };
}
function roleWords(roles, html) {
var text = wordList(
roles.map(function (r) {
return ANALYSIS.roleNouns[r];
})
);
return html ? "<b>" + esc(text) + "</b>" : text;
}
function analysisSentence(r, html) {
var label = cap1(r.label),
b = function (x) {
return html ? "<b>" + esc(x) + "</b>" : x;
},
e = function (x) {
return html ? esc(x) : x;
};
if (!r.focus) return e(label) + ".";
var f = r.focus;
if (!f.band) return e(label) + " " + b("jack of all trades") + ".";
var out = e(label + " " + f.band.focus + " focusing on ") + roleWords(f.top, html) + ".";
var verb = f.lowestValue === 0 ? "Neglecting" : cap1(f.band.neglect) + " neglecting";
if (f.lowest.length >= 3 && f.everythingElse) out += " " + e(verb + " ") + b("everything else") + ".";
else if (f.lowest.length >= 4) {
var kept = ANALYSIS.roles.filter(function (role) {
return f.top.indexOf(role) < 0 && f.lowest.indexOf(role) < 0;
});
out +=
" " +
e(verb + " ") +
b(
"everything but " +
wordList(
kept.map(function (role) {
return ANALYSIS.roleNouns[role];
})
)
) +
".";
} else if (f.lowest.length)
out +=
" " +
e(cap1(f.lowestValue === 0 ? "entirely" : f.band.neglect) + " neglecting ") +
roleWords(f.lowest, html) +
".";
return out;
}
/* Whole percentages of vals that add up to exactly 100 (largest-remainder rounding), so the role
points never sum to 99 or 101. All zeros when vals has no total. */
function pct100(vals) {
var tot = sum(vals);
if (!tot)
return vals.map(function () {
return 0;
});
var raw = vals.map(function (v) {
return (v / tot) * 100;
}),
out = raw.map(Math.floor),
left = 100 - sum(out);
/* the remaining points go to the largest fractions */
sortByValueDesc(
raw.map(function (v, i) {
return i;
}),
function (i) {
return raw[i] - Math.floor(raw[i]);
}
)
.slice(0, left)
.forEach(function (i) {
out[i]++;
});
return out;
}
function colorsForGroups(groups) {
var out = {},
i = 0;
groups
.slice()
.sort()
.forEach(function (g) {
out[g] = ANALYSIS.groupColors[g] || ANALYSIS.extra[i++ % ANALYSIS.extra.length];
});
return out;
}
/* --- chart data and geometry shared by the page and the exported pictures (app/12-analysis-images.js) --- */
/* A share of the LP as a whole percent. Talent Groups and LP per Talent Tree both use it, so the
same LP reads the same in both; a chart's percents may therefore add up to 99 or 101. */
function lpShare(lp, total) {
return total ? Math.round((lp / total) * 100) : 0;
}
/* LP spent per talent group (cost × copies), largest first, with each group's colour and its share
in percent. Groups that cost no LP have a colour but no slice. */
function groupShares(talents) {
var lp = {},
total = 0;
talents.forEach(function (p) {
var g = talentGroupName(p.t),
spent = p.t.cost * p.copies;
lp[g] = (lp[g] || 0) + spent;
total += spent;
});
var order = Object.keys(lp)
.filter(function (g) {
return lp[g] > 0;
})
.sort(function (x, y) {
return lp[y] - lp[x] || x.localeCompare(y);
}),
percent = {};
order.forEach(function (g) {
percent[g] = lpShare(lp[g], total);
});
return { lp: lp, total: total, colors: colorsForGroups(Object.keys(lp)), order: order, percent: percent };
}
/* Donut slices drawn as dashed circles of radius r: each slice is a dash of its share of the
circumference, offset by the slices before it, with a small gap between slices. */
function donutArcs(groups, r, gap) {
var circ = 2 * Math.PI * r,
offset = 0;
return groups.order.map(function (g) {
var len = (groups.lp[g] / groups.total) * circ,
arc = {
group: g,
color: groups.colors[g],
dasharray:
Math.max(len - (groups.order.length > 1 ? gap : 0), 0.1).toFixed(2) + " " + circ.toFixed(2),
dashoffset: (-offset).toFixed(2)
};
offset += len;
return arc;
});
}
/* The role radar's scale is the same for every character, so two profiles can be compared by their
shape: 0 is the centre and 75 the outer ring. The roles add up to 100, so few come near it; one
above 75 stands outside the hexagon, on the same scale. */
var RADAR_EDGE = 75;
var RADAR_RINGS = [25, 50, 75];
/* A radar chart with one spoke per role, starting at the top and going clockwise. */
function radarGeometry(cx, cy, R) {
var step = 360 / ANALYSIS.roles.length;
function at(i, v) {
var ang = ((-90 + i * step) * Math.PI) / 180,
d = (v / RADAR_EDGE) * R;
return [cx + d * Math.cos(ang), cy + d * Math.sin(ang)];
}
function pointsText(valueOf) {
return ANALYSIS.roles
.map(function (k, i) {
return at(i, valueOf(k))
.map(function (v) {
return v.toFixed(1);
})
.join(",");
})
.join(" ");
}
return {
at: at,
/* "x,y x,y ..." of the ring at a value */
ring: function (value) {
return pointsText(function () {
return value;
});
},
shape: function (points) {
return pointsText(function (k) {
return points[k];
});
},
anchor: function (p) {
return Math.abs(p[0] - cx) < 5 ? "middle" : p[0] > cx ? "start" : "end";
}
};
}
/* How far a role (by its place among the roles) stands outside a hexagon of radius R: the room a
drawing must add above it for the first role and below it for the fourth. */
function radarOver(r, i, R) {
return (Math.max(0, r.roles.points[ANALYSIS.roles[i] ] - RADAR_EDGE) / RADAR_EDGE) * R;
}
/* Role labels: the strongest roles are emphasised, the weakest marked when the profile is lopsided. */
function roleEmphasis(r, k) {
if (r.focus && r.focus.top.indexOf(k) >= 0) return "top";
if (r.focus && r.focus.band && r.focus.lowest.indexOf(k) >= 0) return "low";
return "";
}
/* --- one drawing per chart, styled for the page (CSS classes) or a picture (inline colours) --- */
/* Donut circles. o: {cx, cy, r, width, gap, rotateEach, titles}. The page rotates the whole group
and adds hover titles; the picture rotates each circle (no group element). */
function donutSvg(groups, o) {
return donutArcs(groups, o.r, o.gap)
.map(function (a) {
return (
'<circle cx="' +
o.cx +
'" cy="' +
o.cy +
'" r="' +
o.r +
'" fill="none" stroke="' +
a.color +
'" stroke-width="' +
o.width +
'" stroke-dasharray="' +
a.dasharray +
'" stroke-dashoffset="' +
a.dashoffset +
'"' +
(o.rotateEach ? ' transform="rotate(-90 ' + o.cx + " " + o.cy + ')"' : "") +
(o.titles ? "><title>" + esc(a.group) + ": " + groups.percent[a.group] + "%</title></circle>" : "/>")
);
})
.join("");
}
/* The role radar: rings, spokes, the shape, its corner dots and the labels.
o: {cx, cy, R, labelAt (× the radius), labelDy, labelGap (from a dot outside the hexagon to the
middle of its label), style}; style holds the attribute text for grid, shape, dot and
label(emphasis), so the page can use classes and the picture inline colours. */
function radarSvg(r, o) {
var points = r.roles.points,
radar = radarGeometry(o.cx, o.cy, o.R),
style = o.style;
/* A label stands beside its corner of the hexagon. When the role's dot is outside the hexagon the
label makes way: above or below the dot. */
function labelPlace(i, value) {
var p = radar.at(i, RADAR_EDGE * o.labelAt),
anchor = radar.anchor(p),
corner = radar.at(i, RADAR_EDGE),
dot = radar.at(i, value);
if (value > RADAR_EDGE) {
if (anchor === "middle") p[1] += dot[1] - corner[1];
else
p = [corner[0] + (anchor === "start" ? -7 : 7), dot[1] + (dot[1] < o.cy ? -o.labelGap : o.labelGap)];
}
return { x: p[0], y: p[1] + o.labelDy, anchor: anchor };
}
return (
RADAR_RINGS.map(function (value) {
return '<polygon points="' + radar.ring(value) + '"' + style.grid + "/>";
}).join("") +
ANALYSIS.roles
.map(function (k, i) {
var end = radar.at(i, RADAR_EDGE);
return (
'<line x1="' +
o.cx +
'" y1="' +
o.cy +
'" x2="' +
end[0].toFixed(1) +
'" y2="' +
end[1].toFixed(1) +
'"' +
style.grid +
"/>"
);
})
.join("") +
'<polygon points="' +
radar.shape(points) +
'"' +
style.shape +
"/>" +
ANALYSIS.roles
.map(function (k, i) {
var p = radar.at(i, points[k]);
return '<circle cx="' + p[0].toFixed(1) + '" cy="' + p[1].toFixed(1) + '"' + style.dot + "/>";
})
.join("") +
ANALYSIS.roles
.map(function (k, i) {
var place = labelPlace(i, points[k]);
return (
'<text x="' +
place.x.toFixed(1) +
'" y="' +
place.y.toFixed(1) +
'" text-anchor="' +
place.anchor +
'"' +
style.label(roleEmphasis(r, k)) +
">" +
cap1(ANALYSIS.roleNouns[k]) +
" " +
points[k] +
"</text>"
);
})
.join("")
);
}
/* --- the page --- */
function renderAnalysis() {
var talents = analysedTalents();
if (!talents.length) {
setStepBody(
"ana",
'<p class="lcc-hint">Add talents in ' +
stepRef("tal") +
" and this step describes the kind of character they make: martial, spellcaster or magical, which talent groups you lean on, and which roles you fill.</p>"
);
return;
}
var r = analyse(),
groups = groupShares(talents);
setStepBody(
"ana",
'<div class="lcc-ana"><div class="lcc-anbox lcc-ansent"><p class="lcc-antext">' +
analysisSentence(r, true) +
"</p></div>" +
sourceOfPowerHtml(r.types) +
'<div class="lcc-angrid">' +
talentGroupsHtml(groups) +
roleProfileHtml(r) +
"</div>" +
treeChartHtml(talents, groups.colors) +
"</div>"
);
}
function sourceOfPowerHtml(types) {
var h =
'<div class="lcc-anbox lcc-antype"><div class="lcc-anhead"><span class="lcc-boxh">Source of Power</span></div>';
if (!types.total)
return (
h + '<p class="lcc-hint">None of these talents is tagged martial, spellcasting or magical.</p></div>'
);
var pct = function (t) {
return Math.round(types.percent[t.key]);
};
return (
h +
'<div class="lcc-anbar" role="img" aria-label="' +
esc(
ANALYSIS.types
.map(function (t) {
return t.label + " " + pct(t) + "%";
})
.join(", ")
) +
'">' +
ANALYSIS.types
.filter(function (t) {
return types.totals[t.key] > 0;
})
.map(function (t) {
return (
'<span style="width:' +
types.percent[t.key].toFixed(2) +
"%;background:" +
t.color +
'" title="' +
t.label +
" " +
pct(t) +
'%"></span>'
);
})
.join("") +
"</div>" +
'<div class="lcc-anlegend">' +
ANALYSIS.types
.map(function (t) {
return (
'<span><i style="background:' + t.color + '"></i>' + t.label + " <b>" + pct(t) + "%</b></span>"
);
})
.join("") +
"</div></div>"
);
}
function talentGroupsHtml(groups) {
var size = 150,
c = size / 2,
arcs = donutSvg(groups, { cx: c, cy: c, r: 62, width: 26, gap: 1.5, titles: true });
return (
'<div class="lcc-anbox"><span class="lcc-boxh">Talent Groups</span><div class="lcc-donutwrap"><svg viewBox="0 0 ' +
size +
" " +
size +
'" width="140" height="140" role="img" aria-label="Talent groups"><g transform="rotate(-90 ' +
c +
" " +
c +
')">' +
arcs +
'</g><text x="' +
c +
'" y="' +
(c + 3) +
'" text-anchor="middle" class="lcc-donutn">' +
groups.total +
'</text><text x="' +
c +
'" y="' +
(c + 21) +
'" text-anchor="middle" class="lcc-donutl">' +
"LP" +
'</text></svg><div class="lcc-anlegend lcc-anlegcol">' +
groups.order
.map(function (g) {
return (
'<span><i style="background:' +
groups.colors[g] +
'"></i>' +
esc(g) +
" <b>" +
groups.percent[g] +
"%</b></span>"
);
})
.join("") +
"</div></div></div>"
);
}
function roleProfileHtml(r) {
var roles = r.roles,
h = '<div class="lcc-anbox"><div class="lcc-anhead"><span class="lcc-boxh">Role Profile</span></div>';
if (!roles.total)
return (
h +
'<p class="lcc-hint">None of these talents has a role tag (offensive, defensive, support, control, mobility or utility) yet.</p></div>'
);
var R = 126,
over = radarOver(r, 0, R),
under = radarOver(r, 3, R);
var svg = radarSvg(r, {
cx: 160,
cy: 160,
R: R,
labelAt: 1.14,
labelDy: 4,
labelGap: 15,
style: {
grid: ' class="lcc-radgrid"',
shape: ' class="lcc-radshape"',
dot: ' r="3.5" class="lcc-raddot"',
label: function (emphasis) {
return ' class="lcc-radlbl ' + emphasis + '"';
}
}
});
return (
h +
'<svg class="lcc-radar" viewBox="-44 ' +
(-over).toFixed(1) +
" 408 " +
(320 + over + under).toFixed(1) +
'" role="img" aria-label="Role profile, points out of 100: ' +
esc(
ANALYSIS.roles
.map(function (k) {
return ANALYSIS.roleNouns[k] + " " + roles.points[k];
})
.join(", ")
) +
'">' +
svg +
"</svg></div>"
);
}
function lpPerTree(talents) {
var lpByTree = {},
groupByTree = {},
total = 0;
talents.forEach(function (p) {
var tree = treeOf(p.t)
.replace(/ Talent Tree$/i, "")
.replace(/ Talents$/i, "")
.replace(/ Ancestry$/i, ""),
spent = p.t.cost * p.copies;
lpByTree[tree] = (lpByTree[tree] || 0) + spent;
total += spent;
if (!groupByTree[tree]) groupByTree[tree] = talentGroupName(p.t);
});
var trees = Object.keys(lpByTree).sort(function (x, y) {
return lpByTree[y] - lpByTree[x] || x.localeCompare(y);
});
var rows = trees.map(function (k) {
return { tree: k, lp: lpByTree[k], pct: lpShare(lpByTree[k], total), group: groupByTree[k] };
});
return { rows: rows, total: total };
}
function treeChartHtml(talents, groupColor) {
var chart = lpPerTree(talents);
if (!chart.rows.length) return "";
var largest = Math.max.apply(
null,
chart.rows.map(function (r) {
return r.lp;
})
);
var valueGutter =
Math.max.apply(
null,
chart.rows.map(function (r) {
return (r.pct + "%").length;
})
) + 1.5;
return (
'<div class="lcc-anbox"><div class="lcc-anhead"><span class="lcc-boxh">LP per Talent Tree</span></div><div class="lcc-hbars">' +
chart.rows
.map(function (r, i) {
return (
'<div class="lcc-hbar"><span class="lcc-hbl" title="' +
esc(r.tree) +
'">' +
esc(r.tree) +
'</span><span class="lcc-hbt"><span class="lcc-hbf" style="width:calc((100% - ' +
valueGutter.toFixed(1) +
"ch) * " +
(r.lp / largest).toFixed(3) +
");background:" +
(groupColor[r.group] || ANALYSIS.groupColors.General) +
'"></span><span class="lcc-hbv">' +
r.pct +
"%</span></span></div>"
);
})
.join("") +
"</div></div>"
);
}
function analysisMd(imgs) {
var talents = analysedTalents();
if (!talents.length) return [];
imgs = imgs || {};
var r = analyse(),
out = [NOTE_HEADINGS.analysis, "", analysisSentence(r, false), ""];
var emb = function (k) {
if (imgs[k]) out.push("!" + OB + imgs[k] + "|" + (k === "roles" ? 420 : 560) + CB, "");
};
emb("type");
emb("groups");
if (r.roles.total) emb("roles");
if (lpPerTree(talents).rows.length) emb("trees");
return out;
}
/* Analysis charts as PNG pictures for the exported note. Part of App(root); shared state in
app/01-main.js. */
var IMG = {
bg: "#fcfaf6",
line: "#e2ddd3",
ink: "#2b2b2b",
muted: "#6b665e",
grid: "#d9d4ca",
accent: "#8b1e1e",
shape: "#e8d2cf" /* 18% accent on bg, without letting the grid through */,
warn: "#8a5a00",
font: "Segoe UI, Helvetica Neue, Helvetica, Arial, sans-serif"
};
/* The whole picture. @CX@ in the content (written by svgTitle, which does not know the width)
becomes the x of the centre line. */
function svgWrap(w, h, inner) {
inner = inner.replace(/@CX@/g, String(w / 2));
return (
'<svg xmlns="http://www.w3.org/2000/svg" width="' +
w +
'" height="' +
h +
'" viewBox="0 0 ' +
w +
" " +
h +
'" font-family="' +
IMG.font +
'"><rect x="1" y="1" width="' +
(w - 2) +
'" height="' +
(h - 2) +
'" rx="12" fill="' +
IMG.bg +
'" stroke="' +
IMG.line +
'"/>' +
inner +
"</svg>"
);
}
function svgTitle(t, sub) {
return (
'<text x="@CX@" y="38" font-size="19" font-weight="700" text-anchor="middle" fill="' +
IMG.ink +
'">' +
esc(t) +
"</text>" +
(sub
? '<text x="@CX@" y="60" font-size="14" text-anchor="middle" fill="' +
IMG.muted +
'">' +
esc(sub) +
"</text>"
: "")
);
}
function powerTypeSvg(r) {
var types = r.types;
if (!types.total) return null;
var w = 680,
h = 150,
x0 = 24,
barWidth = w - 48,
x = x0,
segments = "",
legend = "",
legendX = x0;
ANALYSIS.types.forEach(function (t) {
var segmentWidth = (types.percent[t.key] / 100) * barWidth;
if (segmentWidth > 0) {
segments +=
'<rect x="' +
x.toFixed(1) +
'" y="56" width="' +
Math.max(segmentWidth - (x + segmentWidth < x0 + barWidth - 0.5 ? 2 : 0), 0.5).toFixed(1) +
'" height="30" fill="' +
t.color +
'"/>';
x += segmentWidth;
}
});
ANALYSIS.types.forEach(function (t) {
var legendText = t.label + " " + Math.round(types.percent[t.key]) + "%";
legend +=
'<rect x="' +
legendX +
'" y="105" width="14" height="14" rx="3" fill="' +
t.color +
'"/><text x="' +
(legendX + 21) +
'" y="117" font-size="15" fill="' +
IMG.ink +
'">' +
esc(legendText) +
"</text>";
legendX += 34 + legendText.length * 8.2;
});
return {
w: w,
h: h,
svg: svgWrap(
w,
h,
svgTitle("Source of Power") +
'<clipPath id="c"><rect x="' +
x0 +
'" y="56" width="' +
barWidth +
'" height="30" rx="6"/></clipPath><g clip-path="url(#c)"><rect x="' +
x0 +
'" y="56" width="' +
barWidth +
'" height="30" fill="' +
IMG.grid +
'"/>' +
segments +
"</g>" +
legend
)
};
}
var LEGEND_GAP = 22 /* px between two entries on a legend line */,
LEGEND_LINE = 30; /* px from one legend line to the next */
/* Breaks legend entries ({ name, label, width }) into lines no wider than maxWidth. */
function wrapLegend(entries, maxWidth) {
var lines = [],
line = [],
lineWidth = 0;
entries.forEach(function (entry) {
if (line.length && lineWidth + entry.width + LEGEND_GAP > maxWidth) {
lines.push(line);
line = [];
lineWidth = 0;
}
line.push(entry);
lineWidth += entry.width + (line.length > 1 ? LEGEND_GAP : 0);
});
if (line.length) lines.push(line);
return lines;
}
/* Draws the legend lines, each centred in an image imageWidth wide: a colour square, the name, and
the rest of the label in a muted colour. top is the first line's text baseline. */
function legendSvg(lines, colors, imageWidth, top) {
var svg = "";
lines.forEach(function (line, lineIndex) {
var lineWidth =
line.reduce(function (total, entry) {
return total + entry.width;
}, 0) +
LEGEND_GAP * (line.length - 1),
x = (imageWidth - lineWidth) / 2,
y = top + lineIndex * LEGEND_LINE;
line.forEach(function (entry) {
svg +=
'<rect x="' +
x.toFixed(1) +
'" y="' +
(y - 13) +
'" width="15" height="15" rx="3" fill="' +
colors[entry.name] +
'"/><text x="' +
(x + 23).toFixed(1) +
'" y="' +
y +
'" font-size="16" fill="' +
IMG.ink +
'">' +
esc(entry.name) +
'<tspan fill="' +
IMG.muted +
'" font-weight="600">' +
esc(entry.label.slice(entry.name.length)) +
"</tspan></text>";
x += entry.width + LEGEND_GAP;
});
});
return svg;
}
/* The Talent Groups picture: a donut of the LP spent per group with the LP total in its centre and,
underneath, a legend "Group percent" wrapped over as many lines as it needs. */
function talentGroupsSvg(talents) {
var groups = groupShares(talents),
width = 680,
centreX = width / 2,
radius = 72,
ringWidth = 36,
centreY = 84 + radius + ringWidth / 2 + 6,
entries = groups.order.map(function (name) {
var label = name + " " + groups.percent[name] + "%";
/* estimated width: 26 px for the colour square and its gap, about 8.6 px per character */
return { name: name, label: label, width: 26 + label.length * 8.6 };
}),
lines = wrapLegend(entries, width - 64),
legendTop = centreY + radius + ringWidth / 2 + 38,
height = legendTop + (lines.length - 1) * LEGEND_LINE + 30;
return {
w: width,
h: height,
svg: svgWrap(
width,
height,
svgTitle("Talent Groups") +
donutSvg(groups, {
cx: centreX,
cy: centreY,
r: radius,
width: ringWidth,
gap: 2,
rotateEach: true
}) +
'<text x="' +
centreX +
'" y="' +
(centreY + 6) +
'" font-size="30" font-weight="700" text-anchor="middle" fill="' +
IMG.ink +
'">' +
groups.total +
'</text><text x="' +
centreX +
'" y="' +
(centreY + 26) +
'" font-size="13" text-anchor="middle" fill="' +
IMG.muted +
'">' +
"LP</text>" +
legendSvg(lines, groups.colors, width, legendTop)
)
};
}
function roleProfileSvg(r) {
if (!r.roles.total) return null;
var w = 560,
R = 128,
over = radarOver(r, 0, R),
h = Math.round(420 + over + radarOver(r, 3, R)),
LABEL = { top: IMG.ink, low: IMG.warn, "": IMG.muted },
g = radarSvg(r, {
cx: 280,
cy: 238 + over,
R: R,
labelAt: 1.17,
labelDy: 6,
labelGap: 17,
style: {
grid: ' fill="none" stroke="' + IMG.grid + '"',
shape:
' fill="' + IMG.shape + '" stroke="' + IMG.accent + '" stroke-width="2.5" stroke-linejoin="round"',
dot: ' r="3.5" fill="' + IMG.accent + '" stroke="' + IMG.bg + '" stroke-width="1.5"',
label: function (emphasis) {
return (
' font-size="17"' +
(emphasis === "top" ? ' font-weight="700"' : "") +
' fill="' +
LABEL[emphasis] +
'"'
);
}
}
});
return { w: w, h: h, svg: svgWrap(w, h, svgTitle("Role Profile") + g) };
}
function treeChartSvg(talents) {
var chart = lpPerTree(talents);
if (!chart.rows.length) return null;
var groupColor = groupShares(talents).colors,
largest = Math.max.apply(
null,
chart.rows.map(function (r) {
return r.lp;
})
);
var w = 680,
rowH = 36,
h = 70 + chart.rows.length * rowH,
barX = 210,
barWidthMax = 330;
var rows = chart.rows
.map(function (r, i) {
var y = 62 + i * rowH,
barWidth = Math.max((r.lp / largest) * barWidthMax, 3),
treeName = r.tree.length > 24 ? r.tree.slice(0, 23) + "…" : r.tree;
return (
'<text x="' +
(barX - 12) +
'" y="' +
(y + 19) +
'" font-size="15" text-anchor="end" fill="' +
IMG.ink +
'">' +
esc(treeName) +
'</text><rect x="' +
barX +
'" y="' +
(y + 3) +
'" width="' +
barWidth.toFixed(1) +
'" height="24" rx="3" fill="' +
(groupColor[r.group] || ANALYSIS.groupColors.General) +
'"/><text x="' +
(barX + barWidth + 10).toFixed(1) +
'" y="' +
(y + 20) +
'" font-size="15" font-weight="700" fill="' +
IMG.ink +
'">' +
r.pct +
"%</text>"
);
})
.join("");
return { w: w, h: h, svg: svgWrap(w, h, svgTitle("LP per Talent Tree") + rows) };
}
function svgToPng(o) {
return new Promise(function (res) {
if (!o) {
res(null);
return;
}
try {
var img = new Image();
img.onload = function () {
try {
var sc = 2,
canvas = document.createElement("canvas");
canvas.width = o.w * sc;
canvas.height = o.h * sc;
var ctx = canvas.getContext("2d");
ctx.scale(sc, sc);
ctx.drawImage(img, 0, 0, o.w, o.h);
canvas.toBlob(function (b) {
if (!b) {
res(null);
return;
}
b.arrayBuffer().then(
function (ab) {
res(new Uint8Array(ab));
},
function () {
res(null);
}
);
}, "image/png");
} catch (e) {
res(null);
}
};
img.onerror = function () {
res(null);
};
img.src = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(o.svg);
} catch (e) {
res(null);
}
});
}
function analysisImages(base) {
var talents = analysedTalents();
if (!talents.length) return Promise.resolve([]);
var r = analyse(),
specs = [
["type", powerTypeSvg(r)],
["groups", talentGroupsSvg(talents)],
["roles", roleProfileSvg(r)],
["trees", treeChartSvg(talents)]
].filter(function (x) {
return x[1];
});
return Promise.all(
specs.map(function (x) {
return svgToPng(x[1]).then(function (png) {
return png
? { key: x[0], name: base + "_analysis_" + x[0] + ".png", data: png }
: { key: x[0], name: base + "_analysis_" + x[0] + ".svg", data: x[1].svg };
});
})
);
}
/* The Backstory step (portrait, text and list sections, NPC cards, Quick Facts) and pictures. Part of
App(root); shared state in app/01-main.js. */
/* Changes only when the section must be rebuilt (rows added or removed, pictures changed);
typing alone keeps the current DOM so the cursor stays put. */
function storySig() {
var s = S.story;
return [
S.npcs.length,
S.npcs
.map(function (n) {
return n && n.pic ? 1 : 0;
})
.join(""),
storyFieldsOfType("list")
.map(function (f) {
return s[f.key].length;
})
.join(","),
S.portrait ? 1 : 0
].join("/");
}
function sectionHeadHtml(field) {
return (
"<h4>" +
esc(field.title) +
(field.subtitle ? ' <span class="lcc-muted lcc-h4sub">(' + esc(field.subtitle) + ")</span>" : "") +
"</h4>" +
(field.hint
? '<p class="lcc-hint" data-namehint="' + esc(field.hint) + '">' + esc(nameHint(field.hint)) + "</p>"
: "")
);
}
/* The formatting buttons under a text box, as symbols. Each formats the selection of its box
(richCommand in app/19-events.js); the box shows the result at once and saves it as Markdown. */
var ICON_ATTRS = ' viewBox="0 0 20 20" width="18" height="18" aria-hidden="true" focusable="false"';
var FORMAT_BUTTONS = [
{ format: "bold", symbol: "B", title: "Bold", keys: "Ctrl+B" },
{ format: "italic", symbol: "I", title: "Italic", keys: "Ctrl+I" },
{
format: "list",
symbol:
"<svg" +
ICON_ATTRS +
'><circle cx="3.5" cy="5" r="1.5"/><circle cx="3.5" cy="10" r="1.5"/><circle cx="3.5" cy="15" r="1.5"/>' +
'<rect x="7.5" y="4.1" width="10.5" height="1.8" rx="0.9"/><rect x="7.5" y="9.1" width="10.5" height="1.8" rx="0.9"/>' +
'<rect x="7.5" y="14.1" width="10.5" height="1.8" rx="0.9"/></svg>',
title: "Bulleted list"
},
{
format: "title",
symbol:
"<svg" +
ICON_ATTRS +
'><rect x="8.5" y="3.5" width="10" height="2.2"/><rect x="12.4" y="3.5" width="2.2" height="13"/>' +
'<rect x="1.5" y="8.7" width="6" height="1.8"/><rect x="3.6" y="8.7" width="1.8" height="7.8"/></svg>',
title: "Title"
}
];
function formatBarHtml(key) {
return (
'<div class="lcc-fmtbar" role="toolbar" aria-label="Formatting">' +
FORMAT_BUTTONS.map(function (b) {
return (
'<button type="button" class="lcc-fmtbtn lcc-fmt-' +
b.format +
'"' +
dataAttrs({ act: "formatText", key: key, format: b.format }) +
' title="' +
b.title +
(b.keys ? " (" + b.keys + ")" : "") +
'" aria-label="' +
b.title +
'" aria-pressed="false">' +
b.symbol +
"</button>"
);
}).join("") +
"</div>"
);
}
/* A text section: a rich text box with its formatting buttons under it, in one frame. The box
holds the saved Markdown as formatted text (core/10-markdown.js). */
function storyAreaHtml(field, value) {
return (
'<div class="lcc-stsec">' +
sectionHeadHtml(field) +
'<div class="lcc-rich"><div class="lcc-richbox" contenteditable="true" role="textbox" aria-multiline="true" data-story="' +
field.key +
'" aria-label="' +
esc(field.title) +
'" style="min-height: calc(' +
field.rows * 1.45 +
'em + 1rem)">' +
mdToRichHtml(value) +
"</div>" +
formatBarHtml(field.key) +
"</div></div>"
);
}
function storyListHtml(field) {
var items = S.story[field.key],
removable = items.length > 1;
return (
'<div class="lcc-stsec">' +
sectionHeadHtml(field) +
'<div class="lcc-stlist">' +
items
.map(function (value, i) {
var label = cap1(field.noun) + " " + (i + 1);
return (
'<div class="lcc-stitem"><span class="lcc-stnum" aria-hidden="true">' +
(i + 1) +
'</span><textarea rows="2" data-storylist="' +
field.key +
'" data-index="' +
i +
'" aria-label="' +
esc(label) +
'">' +
esc(value || "") +
"<\/textarea>" +
'<button type="button" class="lcc-stdel" data-act="removeStoryItem" data-key="' +
field.key +
'" data-index="' +
i +
'" aria-label="' +
(removable ? "Remove " : "Clear ") +
esc(label.toLowerCase()) +
'" title="' +
(removable ? "Remove" : "Clear") +
'">×</button></div>'
);
})
.join("") +
'<button type="button" class="lcc-stadd" data-act="addStoryItem" data-key="' +
field.key +
'"><span aria-hidden="true">+</span> Add ' +
esc(field.noun) +
"</button></div></div>"
);
}
function quickFactsHtml(field) {
var facts = S.story.facts;
return (
'<div class="lcc-stsec">' +
sectionHeadHtml(field) +
'<div class="lcc-qfacts">' +
QUICK_FACTS.map(function (fact) {
return (
'<label class="lcc-qfact"><span data-namehint="' +
esc(fact.q) +
'">' +
esc(nameHint(fact.q)) +
'</span><input type="text" data-fact="' +
fact.key +
'" value="' +
esc(facts[fact.key] || "") +
'"></label>'
);
}).join("") +
"</div></div>"
);
}
function npcSectionHtml(field) {
var rows = S.npcs;
return (
'<div class="lcc-stsec">' +
sectionHeadHtml(field) +
'<div class="lcc-npcs2" id="lcc-npcs" data-n="' +
rows.length +
'">' +
rows.map(npcCardHtml).join("") +
'</div><button type="button" class="lcc-stadd lcc-npcadd" data-act="addNpc"><span aria-hidden="true">+</span> Add NPC</button></div>'
);
}
function npcTextFieldHtml(n, i, key, label) {
return (
'<label class="lcc-npcf"><span class="lcc-npcl">' +
label +
'</span><input type="text" data-npc="' +
i +
'" data-field="' +
key +
'" value="' +
esc(n[key] || "") +
'"></label>'
);
}
/* A select whose shown value falls back to a guess until the player picks one; unset says what
the field asks ("Ally or enemy?"), or "Choose..." when the label says enough. */
function npcSelectHtml(i, key, label, options, current, unset) {
return (
'<label class="lcc-npcf"><span class="lcc-npcl">' +
label +
'</span><select data-npc="' +
i +
'" data-field="' +
key +
'">' +
optionHtml("", unset || "Choose\u2026", !current) +
options
.map(function (o) {
return optionHtml(o, o, o === current);
})
.join("") +
"</select></label>"
);
}
/* A picture that is replaced by clicking it and removed with the round button on its corner.
The portrait and the NPC pictures share it; input and remove are data attributes as HTML. */
function pictureHtml(src, who, input, remove) {
return (
'<label class="lcc-picimg" title="Click to replace the picture"><img src="' +
src +
'" alt="Picture of ' +
who +
' (click to replace)"><input type="file" accept="image/*"' +
input +
' aria-label="Replace picture of ' +
who +
'"></label><button type="button" class="lcc-picx"' +
remove +
' aria-label="Remove picture of ' +
who +
'" title="Remove picture">×</button>'
);
}
function npcPictureHtml(n, i) {
if (!n.pic)
return (
'<label class="lcc-npcpic"><input type="file" accept="image/*" data-npcpic="' +
i +
'"><span>Add picture</span></label>'
);
return (
'<div class="lcc-npcpic has">' +
pictureHtml(
n.pic,
esc(n.name || "this NPC"),
' data-npcpic="' + i + '"',
dataAttrs({ act: "removeNpcPicture", index: i })
) +
"</div>"
);
}
var NO_STANCE_NOTE =
"No stance yet: pick Ally, Neutral or Enemy, or this NPC’s note will not mention {name}. Mixed or unsure? Pick Neutral.";
function npcCardHtml(n, i) {
n = n || {};
var onlyBlank = isBlankNpc(n) && i === 0 && S.npcs.length === 1,
removeLabel = "Remove NPC " + (i + 1) + (n.name ? " (" + esc(n.name) + ")" : ""),
removeBtn = function (where) {
return (
'<button type="button" class="lcc-remove lcc-npcdel lcc-npcdel-' +
where +
'" data-act="removeNpc" data-index="' +
i +
'" aria-label="' +
removeLabel +
'">Remove NPC</button>'
);
};
return (
'<div class="lcc-npcc' +
(onlyBlank ? " blank" : "") +
(npcNeedsStance(n) ? " nostance" : "") +
'"><div class="lcc-npcbody">' +
npcPictureHtml(n, i) +
'<div class="lcc-npcfields"><div class="lcc-npcrow1">' +
npcTextFieldHtml(n, i, "name", "Name") +
removeBtn("top") +
"</div>" +
npcTextFieldHtml(n, i, "rel", "Relation") +
npcTextFieldHtml(n, i, "where", "Where are they now?") +
'<div class="lcc-npcrow3">' +
npcSelectHtml(
i,
"stance",
"Stance",
NPC_STANCES,
npcStance(n),
"Ally or enemy?"
) +
npcSelectHtml(i, "status", "Status", NPC_STATUSES, npcStatusOf(n)) +
npcTextFieldHtml(n, i, "faction", "Faction or group") +
/* shown by the card's "nostance" class, which typing updates without redrawing the card */
'<p class="lcc-hint lcc-npcnote" data-namehint="' +
esc(NO_STANCE_NOTE) +
'">' +
esc(nameHint(NO_STANCE_NOTE)) +
"</p></div>" +
'<label class="lcc-npcf lcc-npcdesc"><span class="lcc-npcl" data-namehint="Who they are, and what is between them and {name}">' +
esc(nameHint("Who they are, and what is between them and {name}")) +
'</span><textarea rows="3" data-npc="' +
i +
'" data-field="desc">' +
esc(n.desc || "") +
"<\/textarea></label>" +
removeBtn("bottom") +
"</div></div></div>"
);
}
var STORY_RENDERERS = {
text: function (f, s) {
return storyAreaHtml(f, s[f.key]);
},
list: storyListHtml,
npcs: npcSectionHtml,
facts: quickFactsHtml
};
function renderStory(force) {
var s = S.story,
sig = storySig(),
host = document.getElementById("lcc-storywrap");
if (!force && host && host.getAttribute("data-sig") === sig) return;
var html =
'<div id="lcc-storywrap" data-sig="' +
sig +
'"><h4>Portrait</h4>' +
portraitBoxHtml();
STORY_FIELDS.forEach(function (f) {
html += STORY_RENDERERS[f.type](f, s);
});
setStepBody("story", html + "</div>");
}
/* Reads an image file, scales it to fit maxW × maxH on white, and passes a JPEG data URL to done. */
function resizeImage(file, maxW, maxH, quality, done) {
if (!file || !/^image\//.test(file.type)) return;
var reader = new FileReader();
reader.onload = function () {
var img = new Image();
img.onload = function () {
var scale = Math.min(1, maxW / img.width, maxH / img.height),
canvas = document.createElement("canvas");
canvas.width = Math.round(img.width * scale);
canvas.height = Math.round(img.height * scale);
var ctx = canvas.getContext("2d");
ctx.fillStyle = "#fff";
ctx.fillRect(0, 0, canvas.width, canvas.height);
ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
done(canvas.toDataURL("image/jpeg", quality));
};
img.src = reader.result;
};
reader.readAsDataURL(file);
}
var TOO_BIG = "This picture is too big to keep in the browser. Try a smaller one.";
function loadNpcPic(file, i) {
resizeImage(file, 360, 480, 0.8, function (url) {
var rows = S.npcs;
rows[i] = rows[i] || {};
rows[i].pic = url;
if (!saveState(S)) {
toast(TOO_BIG, TOAST_MS.normal);
rows[i].pic = "";
}
renderStory(true);
renderNav();
});
}
function portraitBoxHtml() {
return (
'<div class="lcc-portrait" id="lcc-portrait">' +
(S.portrait
? '<div class="lcc-portpic">' +
pictureHtml(
S.portrait,
esc(S.name.trim() || "your character"),
' data-portrait="1"',
dataAttrs({ act: "removePortrait" })
) +
"</div>"
: '<label class="lcc-dropzone" id="lcc-drop"><input type="file" accept="image/*" data-portrait="1"><b>Drop an image here</b><span>or click to choose one.</span></label>') +
"</div>"
);
}
function loadPortrait(file) {
resizeImage(file, 560, 900, 0.82, function (url) {
S.portrait = url;
if (!saveState(S)) {
toast(TOO_BIG, TOAST_MS.normal);
S.portrait = "";
}
var box = document.getElementById("lcc-portrait");
if (box) box.outerHTML = portraitBoxHtml();
});
}
/* The Save Character step: open problems list and save hints. Part of App(root); shared state in
app/01-main.js. */
/* The fixed part of this step (see STEP_BODIES): the Still open list, the Save Character button and the
cheat sheet. */
function saveBodyHtml() {
return '<div id="lcc-check"></div><button class="lcc-primary lcc-export-btn" data-act="export">Save Character</button><p class="lcc-hint">Downloads <code class="lcc-zipname">character.zip</code>, containing a folder for your Obsidian vault. It includes your character sheet, a story note to fill in, a separate note for each NPC, and a README.</p><p class="lcc-hint">Unzip the folder into your vault and keep <code class="lcc-zipname">character.zip</code>. To edit your character later, load the saved file using the option at the top of this page.</p><div class="lcc-cheat" id="lcc-cheat"></div>';
}
/* Everything still open, in step order: [{step, text, short, soft}]. text is the full sentence for
the Still open list and the note; short is the word for the step navigation; soft items
(allowed, only informational) do not block "Ready". */
function problems() {
return [].concat(
S.name.trim() ? [] : [problem("who", "Give your character a name.")],
attributeProblems(),
S.primary ? [] : [problem("anc", "Choose a primary ancestry.", "Choose an ancestry")],
backgroundProblems(),
talentProblems(),
abilityProblems(),
goldLeft() < 0
? [
problem(
"gear",
"Your gear costs " + round2(-goldLeft()) + " gp more than your gold.",
"Over budget"
)
]
: []
);
}
function problem(step, text, short, soft) {
return { step: step, text: text, short: short, soft: !!soft };
}
function attributeProblems() {
if (S.method !== "sa") {
var left = RULES.pbBudget - pbSpent();
return left > 0 ? [problem("attr", left + " attribute points unspent.", left + " points left")] : [];
}
var unassigned =
!S.saName ||
ATTRS.some(function (x) {
return S.sa[x] === "" || S.sa[x] == null;
});
return unassigned
? [problem("attr", "Assign every value of your standard array.", "Assign the array")]
: [];
}
/* Unassigned ranks, and (at level 1) any skill pushed above the rank limit by talents. */
function backgroundProblems() {
var out = [],
left = 0;
[
["saves", saveRankBudget(), "saving throw"],
["skills", RULES.skillRanks, "general skill"],
["expertise", RULES.expRanks, "expertise"]
].forEach(function (r) {
var unassigned = r[1] - ranksSpent(r[0]);
if (unassigned > 0) {
left += unassigned;
out.push(problem("bg", unassigned + " " + r[2] + " ranks unassigned."));
}
});
if (out.length) out[0].short = left + " ranks left";
if (lvl() <= 1)
out = out.concat(rankCapProblems("skills", RULES.skillCap), rankCapProblems("expertise", RULES.expCap));
return out;
}
function rankCapProblems(kind, cap) {
var seen = {};
return Object.keys(C.skillBonus)
.concat(Object.keys(S[kind]))
.filter(function (k) {
if ((kind === "expertise") !== isExpertise(k) || seen[k]) return false;
seen[k] = 1;
return rankTotal(kind, k) > cap;
})
.map(function (k) {
var total = rankTotal(kind, k);
return problem(
"bg",
k + " is rank " + total + "; at level 1 the limit is " + cap + ", talents included.",
"Rank above limit"
);
});
}
/* Ancestry LP minimum, choices each talent needs, and LP over or under the level's total. */
function talentProblems() {
var out = [],
total = totalLp();
if (C.ancLp < RULES.ancestryLp)
out.push(
problem(
"tal",
"Spend at least " + RULES.ancestryLp + " LP on ancestry talents (" + C.ancLp + " so far).",
RULES.ancestryLp - C.ancLp + " ancestry LP needed"
)
);
S.talents.forEach(function (taken) {
var t = T(taken.title),
c = taken.choice,
skillsMissing =
t.skillPractice &&
(c.mode === "many" ? (c.skills || []).filter(Boolean).length < t.skillPractice.many : !c.skill);
if (t.attrChoice && !c.attr)
out.push(
problem(
"tal",
t.title +
(c.attrWas
? ": " + c.attrWas + " reached its limit, so it was cleared; choose another attribute."
: ": choose an attribute."),
"Choices needed"
)
);
if (skillsMissing) out.push(problem("tal", t.title + ": choose skills.", "Choices needed"));
if (t.options.length && !c.option)
out.push(problem("tal", t.title + ": choose an option.", "Choices needed"));
if (t.creature && !c.creature)
out.push(problem("tal", t.title + ": choose the creature.", "Choices needed"));
});
if (C.lpSpent > total)
out.push(
problem(
"tal",
C.lpSpent -
total +
" LP more spent than level " +
lvl() +
" gives (" +
total +
"). Remove talents or raise the level.",
C.lpSpent - total + " LP over"
)
);
if (C.lpSpent < total && C.ancLp >= RULES.ancestryLp)
out.push(
problem(
"tal",
total - C.lpSpent + " LP unspent (allowed; kept for later).",
total - C.lpSpent + " LP unspent",
true
)
);
return out;
}
/* Spells and techniques still to pick, and prepared slots still free. */
function abilityProblems() {
var out = [],
missingTotal = 0;
S.talents.forEach(function (taken) {
var t = T(taken.title);
t.picks.forEach(function (spec, si) {
var missing = pickNeeded(spec, S.picks[pickKey(taken.id, si)]);
if (!missing) return;
missingTotal += missing;
out.push(problem("abil", t.title + ": " + missing + " more to choose for your " + spec.dest + "."));
});
});
preparedSpecs().forEach(function (ps) {
var used = preparedUsed(ps, S.prepared[ps.dest] || []),
max = preparedMax(ps);
if (used >= max) return;
missingTotal += Math.ceil(max - used);
out.push(problem("abil", ps.dest + ": " + (max - used) + " more to prepare."));
});
if (out.length) out[0].short = missingTotal + " to choose";
return out;
}
function renderZipName() {
var zn = zipBase() + ".zip";
Array.prototype.forEach.call(root.querySelectorAll(".lcc-zipname"), function (c) {
if (c.textContent !== zn) c.textContent = zn;
});
}
function renderCheck(openProblems) {
renderZipName();
var p = (openProblems || problems()).filter(function (x) {
return !x.soft;
});
function stepName(id) {
var step = stepById(id);
return step ? step.num + " \u00b7 " + step.title : "Name";
}
document.getElementById("lcc-check").innerHTML = p.length
? '<div class="lcc-msg"><b>Still open (' +
p.length +
')</b><ul class="lcc-todo">' +
p
.map(function (x) {
return (
'<li><button type="button" class="lcc-todorow" data-act="goto" data-to="' +
x.step +
'"><b>' +
stepName(x.step) +
"</b><span>" +
esc(x.text) +
'</span><span class="lcc-chev" aria-hidden="true"></span></button></li>'
);
})
.join("") +
'</ul><span class="lcc-muted">You can save anyway; open items are listed in the note.</span></div>' +
warningsHtml()
: '<div class="lcc-msg lcc-okmsg">All required steps are done. Ready to save.' +
(C.lpSpent < totalLp()
? " " +
(totalLp() - C.lpSpent) +
"\u00a0LP unspent; you can spend " +
(totalLp() - C.lpSpent === 1 ? "it" : "them") +
" later."
: "") +
storyRemindersHtml() +
"</div>" +
warningsHtml();
}
/* What the rules warn about but allow, as [{ step, text }]: heavy or untrained gear, gear over the
Carrying Capacity, and what the character took from a rules page that is still a work in
progress. Listed in this step and at the top of the note. */
function characterWarnings() {
var out = [],
seen = {};
gearWarnings().forEach(function (text) {
out.push({ step: "stats", text: text });
});
if (capacityWarning())
out.push({
step: "gear",
text: "Your gear weighs " + kgTxt(gearKg().kg) + ", more than you can carry (" + carryCap() + " kg)."
});
function wip(step, slug) {
if (!slug || seen[slug] || !isWip(slug) || !D.bySlug[slug]) return;
seen[slug] = 1;
out.push({
step: step,
text:
D.bySlug[slug].title +
" is a work in progress: the rules ask you to message their author before taking it."
});
}
[S.primary, S.extra].forEach(function (title) {
if (title && anc(title)) wip("anc", anc(title).slug);
});
S.talents.forEach(function (taken) {
wip("tal", T(taken.title).slug);
});
Object.keys(S.picks).forEach(function (k) {
(S.picks[k].items || []).forEach(function (slug) {
wip("abil", slug);
});
});
Object.keys(S.prepared).forEach(function (dest) {
(S.prepared[dest] || []).forEach(function (slug) {
wip("abil", slug);
});
});
Object.keys(S.gear).forEach(function (slug) {
if (S.gear[slug] > 0) wip("gear", slug);
});
/* in step order, like the Still open list */
return out
.map(function (w, i) {
return { w: w, step: stepById(w.step).num, i: i };
})
.sort(function (a, b) {
return a.step - b.step || a.i - b.i;
})
.map(function (x) {
return x.w;
});
}
function warningsHtml() {
var warnings = characterWarnings();
if (!warnings.length) return "";
return (
'<div class="lcc-msg lcc-warnlist"><b>Warnings (' +
warnings.length +
')</b><ul class="lcc-todo">' +
warnings
.map(function (w) {
var step = stepById(w.step);
return (
'<li><button type="button" class="lcc-todorow" data-act="goto" data-to="' +
w.step +
'"><b>' +
(step ? step.num + " · " + step.title : "") +
"</b><span>" +
esc(w.text) +
'</span><span class="lcc-chev" aria-hidden="true"></span></button></li>'
);
})
.join("") +
'</ul><span class="lcc-muted">These are allowed; they are listed in the note too.</span></div>'
);
}
/* Backstory sections with nothing in them yet. */
function emptyStorySections() {
var story = S.story;
return STORY_FIELDS.filter(function (f) {
if (f.type === "text") return !String(story[f.key] || "").trim();
if (f.type === "list")
return !story[f.key].some(function (x) {
return String(x || "").trim();
});
return f.type === "npcs" && !npcList().length;
});
}
/* Where a reminder's row jumps to: a section's first box (or box i of a list), or a field of an NPC. */
function storyFieldSelector(f, i) {
if (f.type === "list") return "textarea[data-storylist='" + f.key + "'][data-index='" + (i || 0) + "']";
if (f.type === "npcs") return npcFieldSelector(S.npcs[0], "name");
return "[data-story='" + f.key + "']";
}
function npcFieldSelector(n, field) {
return "[data-npc='" + S.npcs.indexOf(n) + "'][data-field='" + field + "']";
}
/* Optional things worth a look before saving, as [{ text, focus }] (focus = the control to jump
to): NPCs without a stance, then the sections that are still empty. A backstory with nothing in
it gets one reminder only. */
function storyReminders() {
var reminders = [],
empty = emptyStorySections(),
sections = STORY_FIELDS.filter(function (f) {
return f.type !== "facts";
});
function remind(text, focus) {
reminders.push({ text: text, focus: focus });
}
if (empty.length === sections.length) {
remind("The backstory is still empty.", storyFieldSelector(sections[0]));
return reminders;
}
npcList().forEach(function (n) {
if (npcNeedsStance(n)) remind(n.name.trim() + " has no stance yet.", npcFieldSelector(n, "stance"));
});
empty.forEach(function (f) {
remind(f.title + " is empty.", storyFieldSelector(f));
});
return reminders;
}
function storyRemindersHtml() {
return remindersHtml("Optional, in your backstory:", "story", storyReminders());
}
/* A titled list of rows that jump to a step, and to reminder.focus inside it when given. */
function remindersHtml(title, step, reminders) {
if (!reminders.length) return "";
return (
'<div class="lcc-optional"><span class="lcc-muted">' +
title +
'</span><ul class="lcc-todo">' +
reminders
.map(function (reminder) {
return (
'<li><button type="button" class="lcc-todorow" data-act="goto" data-to="' +
step +
'"' +
(reminder.focus ? ' data-focus="' + esc(reminder.focus) + '"' : "") +
"><span>" +
esc(reminder.text) +
'</span><span class="lcc-chev" aria-hidden="true"></span></button></li>'
);
})
.join("") +
"</ul></div>"
);
}
/* Load Character: read a saved zip and restore the form (exactly or best effort). Part of App(root);
shared state in app/01-main.js. */
/* The Load Character box. stage: "idle", "busy" (reading), "confirm" (asks before replacing the
form), or "error". kind says how the zip will be restored: "data" (exactly, from
.creator-data.json) or "note" (rebuilt from the stats note of an older zip). */
function setLoadBox(stage, fields) {
fields = fields || {};
loadBox = {
stage: stage,
file: fields.file || "",
files: fields.files || null,
kind: fields.kind || "",
preview: fields.preview || null,
msg: fields.msg || ""
};
}
function loadBoxHtml() {
var head = '<div class="lcc-loadhead">';
if (loadBox.stage === "confirm") {
var nm = loadBox.preview || {};
return (
head +
'</div><div class="lcc-msg lcc-warn lcc-loadconfirm" role="alert"><b>Load ' +
esc(nm.name || "this character") +
(nm.level ? " (level " + esc(nm.level) + ")" : "") +
" from " +
esc(loadBox.file) +
"?</b> Everything in the form will be reset and replaced by the character from the zip." +
(loadBox.kind === "note"
? " This zip was made by an older version, so the character is rebuilt from its stats note; a few choices may need checking afterwards."
: "") +
'<div class="lcc-loadbtns"><button type="button" class="lcc-primary" data-act="loadZip">Reset and load</button><button type="button" class="lcc-toggle" data-act="cancelLoad">Cancel</button></div></div>'
);
}
var btn =
'<label class="lcc-dropzone lcc-loaddrop" id="lcc-loaddrop"><input type="file" accept=".zip,application/zip" data-loadzip="1">' +
(loadBox.stage === "busy"
? "<b>Reading…</b>"
: "<b>Load Character</b><span>Drop a saved <code>character.zip</code> here, or click to choose one, to keep editing it.</span>") +
"</label></div>";
return (
head +
btn +
(loadBox.msg
? '<div class="lcc-msg ' +
(loadBox.stage === "error" ? "lcc-bad" : "lcc-okmsg") +
'">' +
loadBox.msg +
"</div>"
: "")
);
}
function drawLoadBox() {
var el = document.getElementById("lcc-load");
if (el) el.innerHTML = loadBoxHtml();
}
function pickFile(files, re) {
return files.filter(function (f) {
return re.test(f.name.split("/").pop()) && f.text != null;
})[0];
}
function startLoad(file) {
if (!file) return;
setLoadBox("busy", { file: file.name });
drawLoadBox();
file
.arrayBuffer()
.then(readZip)
.then(function (files) {
var data = pickFile(files, noteFilePattern("savedState")),
stats = pickFile(files, noteFilePattern("stats"));
if (data) {
var saved = JSON.parse(data.text);
if (!saved || !saved.state || saved.state.v !== 1) throw { code: "unreadable" };
setLoadBox("confirm", {
file: file.name,
files: files,
kind: "data",
preview: { name: saved.state.name, level: saved.state.level }
});
} else if (stats) {
var fm = frontmatter(stats.text);
setLoadBox("confirm", {
file: file.name,
files: files,
kind: "note",
preview: { name: fm.name, level: fm.level }
});
} else throw { code: "nocharacter" };
drawLoadBox();
var go = document.querySelector('#lcc-load [data-act="loadZip"]');
if (go) go.focus();
})
.catch(function (err) {
setLoadBox("error", {
file: file.name,
msg:
err && err.code === "nocharacter"
? "That ZIP doesn’t contain a character from this form (no *" + NOTE_FILES.stats + " file)."
: "Couldn’t read " + esc(file.name) + ". Choose a ZIP exported from this form."
});
drawLoadBox();
});
}
function frontmatter(t) {
var o = {},
m = /^---\r?\n([\s\S]*?)\r?\n---/.exec(t || "");
if (!m) return o;
m[1].split(/\r?\n/).forEach(function (l) {
var q = /^([A-Za-z_]+):\s*(.*)$/.exec(l);
if (q) o[q[1] ] = q[2].replace(/^"(.*)"$/, "$1").trim();
});
return o;
}
function tableRows(t, header) {
var i = t.indexOf(header);
if (i < 0) return [];
var out = [],
lines = t.slice(i).split(/\r?\n/).slice(2);
for (var k = 0; k < lines.length; k++) {
var l = lines[k].trim();
if (!/^\|/.test(l)) break;
out.push(
l
.replace(/^\||\|$/g, "")
/* An escaped bar (backslash, bar) belongs to its cell; it is not a column break. */
.replace(/\\\|/g, "\u0001")
.split("|")
.map(function (c) {
return c.replace(/\u0001/g, "|").trim();
})
);
}
return out;
}
/* Rows of a Markdown table as objects, read by column name: columns = [ [header, key], ...].
Columns missing from an older note are simply left empty. */
function tableObjects(text, headerStart, columns) {
var at = text.indexOf(headerStart);
if (at < 0) return [];
var header = text
.slice(at)
.split(/\r?\n/)[0]
.replace(/^\||\|$/g, "")
.split("|")
.map(function (h) {
return h.trim();
});
return tableRows(text, headerStart).map(function (cells) {
var obj = {};
columns.forEach(function (column) {
var idx = header.indexOf(column.title);
obj[column.field] = idx >= 0 ? cells[idx] || "" : "";
});
return obj;
});
}
var LINK_RE = new RegExp("\\x5B\\x5B([^\\x5D|#]+)(?:#[^\\x5D|]*)?(?:\\|[^\\x5D]*)?\\x5D\\x5D", "g");
function linksIn(c) {
var r = [],
m;
LINK_RE.lastIndex = 0;
while ((m = LINK_RE.exec(c || ""))) r.push(m[1].trim());
return r;
}
function entryFor(title) {
var r = renamed(title);
if (r) renamedOnLoad.push(r.from + " \u2192 " + r.to);
return D.byTitle[String(r ? r.to : title || "").toLowerCase()] || null;
}
/* "Old is now New" lines for the pages loaded under a new name (RENAMED), for the Loaded toast */
var renamedOnLoad = [];
function applyLoad() {
var files = loadBox.files,
missed = [];
renamedOnLoad = [];
stateBeforeLoad = S.name || S.talents.length || Object.keys(S.gear).length ? JSON.stringify(S) : null;
var data = pickFile(files, noteFilePattern("savedState"));
if (data) {
S = upgradeState(JSON.parse(data.text).state);
S.ui = freshUi();
} else {
S = freshState();
restoreFromNotes(files, missed);
}
clampPb();
/* the rules may have changed since the zip was made: renames and removals are told with the
Loaded message (rebuildForm's own check then finds nothing left to change) */
enforce();
lastFixes.renamed = uniq(renamedOnLoad.concat(lastFixes.renamed));
var fixes = fixLines();
saveState(S);
undoState = null;
npcUndo = null;
var nm = S.name || "the character",
nn = npcList().length,
gi = Object.keys(S.gear).filter(function (q) {
return S.gear[q] > 0;
}).length;
var what = [
"level " + lvl(),
plural(
uniq(
S.talents.map(function (taken) {
return taken.title;
})
).length,
"talent"
),
plural(gi, "item"),
plural(nn, "NPC")
]
.concat(S.portrait ? ["portrait"] : [])
.join(", ");
setLoadBox("idle");
rebuildForm();
toast(
"Loaded <b>" +
esc(nm) +
"</b>: " +
esc(what) +
"." +
(missed.length ? " Please check: " + missed.map(esc).join("; ") + "." : "") +
(stateBeforeLoad ? ' <button type="button" class="lcc-linkbtn" data-act="undoLoad">Undo</button>' : "") +
(fixes.length ? '<div class="lcc-fixes">' + fixHtml() + "</div>" : ""),
missed.length || fixes.length ? TOAST_MS.long : TOAST_MS.normal
);
var top = document.getElementById("lcc-who");
if (top && top.scrollIntoView) top.scrollIntoView({ block: "start" });
}
/* Rebuilds S from the notes of an older zip that has no .creator-data.json. Each part reads one
section of the notes; missed collects what could not be restored, for the "Please check" toast. */
function restoreFromNotes(files, missed) {
var statsText = pickFile(files, noteFilePattern("stats")).text,
storyText = (pickFile(files, noteFilePattern("story")) || {}).text || "",
fm = frontmatter(statsText);
restoreIdentity(fm, statsText, missed);
restoreTalents(statsText, missed);
C = compute(); /* the spell lists and pools picks are checked against come from the talents */
restoreSpells(statsText, missed);
C = compute(); /* attribute increases from talents are subtracted to find the bought points */
restoreAttributes(fm, missed);
restoreRanks(statsText);
restoreGear(statsText, missed);
restoreNpcs(storyText, files);
restoreStory(storyText);
}
function restoreIdentity(fm, statsText, missed) {
S.name = fm.name || "";
S.player = fm.player || "";
S.level = clampLevel(fm.level);
var line = new RegExp(escapeRegExp(NOTE_MARKS.ancestry) + "\\s*([^\\n]*)").exec(statsText),
linked = (line ? linksIn(line[1]) : []).filter(function (t) {
return entryFor(t) && /ancestry/i.test(t);
});
if (linked[0]) S.primary = entryFor(linked[0]).title;
else if (fm.ancestry) {
var main = entryFor(fm.ancestry.replace(/\x5B|\x5D/g, ""));
if (main) S.primary = main.title;
}
if (linked[1]) S.extra = entryFor(linked[1]).title;
if (!S.primary) missed.push("ancestry");
}
/* The choices written after a talent's name in its row: attributes ("Strength +1"), option names,
and linked skills for Skill Practice. text is everything that stood in the parentheses. */
function talentChoicesInCell(t, cell, links) {
var text = (/\(([^)]*)\)/.exec(cell.replace(LINK_RE, "")) || [])[1] || "",
attrs = [],
match,
attrRe = new RegExp("(" + ATTRS.join("|") + ") \\+\\d", "g");
while ((match = attrRe.exec(text))) attrs.push(match[1]);
var names = text.split(/\s*;\s*/).map(function (part) {
return part.trim();
});
return {
text: text,
attrs: attrs,
skills: t.skillPractice
? links.slice(1).filter(function (title) {
return D.skills.concat(D.experts).some(function (skill) {
return skill.title === title;
});
})
: [],
options: t.options.filter(function (option) {
return names.indexOf(shortOption(option)) >= 0;
}),
/* "Companion: Wolf" (Animal Companion) */
creature: t.creature
? links
.map(function (title) {
var e = entryFor(title);
return e && e.has("creature") ? e.slug : "";
})
.filter(Boolean)[0] || ""
: ""
};
}
/* Talent rows: "Talent (choices) | copies | LP". The additional ancestry has a row of its own. */
function restoreTalents(statsText, missed) {
tableRows(statsText, NOTE_TABLES.talents.find).forEach(function (cells) {
var nameCell = cells[0],
links = linksIn(nameCell);
if (!links.length) return;
if (nameCell.toLowerCase().indexOf(NOTE_MARKS.extraAncestry) >= 0) {
var extra = entryFor(links[0]);
if (extra) S.extra = extra.title;
return;
}
var t = T(links[0]) || T(renamedTitle(links[0]) || "");
if (t && renamed(links[0])) renamedOnLoad.push(renamed(links[0]).from + " \u2192 " + t.title);
if (!t) {
missed.push("talent " + links[0] + " (not in the rules any more)");
return;
}
var copies = parseInt(cells[1], 10) || 1,
chosen = talentChoicesInCell(t, nameCell, links);
for (var i = 0; i < copies; i++) {
var choice = {};
if (t.attrChoice && chosen.attrs[i]) choice.attr = chosen.attrs[i];
if (chosen.options.length) choice.option = chosen.options[Math.min(i, chosen.options.length - 1)];
if (chosen.skills.length) restorePracticeChoice(choice, t.skillPractice, chosen.skills, nameCell);
if (chosen.creature) choice.creature = chosen.creature;
S.talents.push({ id: S.nextId++, title: t.title, choice: choice });
}
var understood = chosen.attrs.length || chosen.skills.length || chosen.options.length || chosen.creature;
if (!understood && chosen.text.replace(/[\s;,]/g, "")) missed.push("the choices for " + t.title);
});
}
/* One skill at the "one" bonus, or several at the "many" bonus; the "+N" after the link tells which. */
function restorePracticeChoice(choice, practice, skills, cell) {
var bonus = (/\x5D\x5D\s*\+(\d+)/.exec(cell) || [])[1];
if (skills.length === 1 && !(bonus && +bonus === practice.manyBy && +bonus !== practice.one)) {
choice.mode = "one";
choice.skill = skills[0];
} else {
choice.mode = "many";
choice.skills = skills.slice(0, practice.many);
}
}
/* Spells & Techniques: one "**List name**" block per destination. Items go back to the talent picks
that fill that list; a Prepared column (or "All N prepared") restores the prepared spells. */
function restoreSpells(statsText, missed) {
var start = statsText.toLowerCase().indexOf(NOTE_HEADINGS.spells.toLowerCase()),
end = statsText.indexOf(NOTE_HEADINGS.equipment),
text = start >= 0 ? statsText.slice(start, end > start ? end : undefined) : "",
blockRe = /\*\*([^*\n]+)\*\*\s*\n/g,
m,
blocks = [];
while ((m = blockRe.exec(text))) blocks.push({ dest: m[1].trim(), at: m.index });
blocks.forEach(function (block, bi) {
var chunk = text.slice(block.at, bi + 1 < blocks.length ? blocks[bi + 1].at : undefined),
dest = block.dest.toLowerCase(),
slugs = [],
prepared = [];
tableRows(chunk, NOTE_TABLES.spells.find).forEach(function (r) {
var e = entryFor(linksIn(r[0])[0]);
if (!e) return;
slugs.push(e.slug);
if (new RegExp(NOTE_MARKS.preparedYes, "i").test(r[2] || "")) prepared.push(e.slug);
});
var left = fillPicksFrom(dest, slugs);
C = compute();
var isPreparedList = false,
allPrepared = ALL_PREPARED_RE.test(chunk),
hasPreparedColumn = chunk.indexOf("| " + NOTE_MARKS.preparedColumn + " |") >= 0;
preparedSpecs().forEach(function (ps) {
var inPool = function (q) {
return preparedPool(ps).indexOf(q) >= 0;
};
if (ps.from.toLowerCase() === dest || ps.dest.toLowerCase() === dest) isPreparedList = true;
if (ps.dest.toLowerCase() === dest)
S.prepared[ps.dest] = (hasPreparedColumn ? prepared : slugs).filter(inPool);
else if (ps.from.toLowerCase() === dest && (allPrepared || prepared.length))
S.prepared[ps.dest] = (allPrepared ? slugs : prepared).filter(inPool);
});
if (left.length && !(isPreparedList && left.length === slugs.length))
missed.push(left.length + " of the " + block.dest + " picks");
});
}
/* Hands the listed items to the talent picks that fill dest, as many as each pick allows.
Returns the items no pick took. */
function fillPicksFrom(dest, slugs) {
var left = slugs.slice();
S.talents.forEach(function (taken) {
var t = T(taken.title);
t.picks.forEach(function (spec, si) {
if (spec.dest.toLowerCase() !== dest) return;
var pool = poolFor(spec, t),
got = [];
(spec.alts[0] || []).forEach(function (part) {
left
.filter(function (q) {
return pool.indexOf(q) >= 0 && matchKind(q, part.kind) && got.indexOf(q) < 0;
})
.slice(0, part.n)
.forEach(function (q) {
got.push(q);
});
});
if (!got.length) return;
S.picks[pickKey(taken.id, si)] = { alt: 0, items: got };
left = left.filter(function (q) {
return got.indexOf(q) < 0;
});
});
});
return left;
}
/* The note has final attributes; point-buy values are what is left after ancestry and talents.
If they match a standard array exactly, the character used that array. */
function restoreAttributes(fm, missed) {
ATTRS.forEach(function (x) {
var v = parseInt(String(fm[ABBR[x].toLowerCase()] || "0").replace("−", "-"), 10) || 0;
S.pb[x] = v - (C.adj[x] || 0) - (C.inc[x] || 0);
});
var bought = ATTRS.map(function (x) {
return S.pb[x];
})
.sort()
.join(",");
Object.keys(RULES.arrays || {}).forEach(function (name) {
var vals = RULES.arrays[name];
if (S.method !== "pb" || vals.slice().sort().join(",") !== bought) return;
S.method = "sa";
S.saName = name;
S.sa = {};
var used = {};
ATTRS.forEach(function (x) {
var idx = vals
.map(function (v, i) {
return v === S.pb[x] && !used[i] ? i : -1;
})
.filter(function (i) {
return i >= 0;
})[0];
used[idx] = 1;
S.sa[x] = idx;
});
});
var outOfRange = ATTRS.some(function (x) {
return S.pb[x] < RULES.pbMin || S.pb[x] > RULES.pbMax;
});
if (outOfRange) missed.push("attributes (they don’t fit the current point buy)");
}
/* The note shows total ranks; the bought part is the total minus what talents give.
(Very old notes had a separate "Increased" column and already showed the bought ranks.) */
function restoreRanks(statsText) {
var oldColumns = /\| Skill \| Rank \| Increased \|/.test(statsText),
oldSaveColumns = /\| Saving throw \| Rank \| Increased \|/.test(statsText);
function restore(table, list, store, fromTalents) {
tableRows(statsText, table.find).forEach(function (r) {
var title = linksIn(r[0])[0],
e =
title &&
list.filter(function (q) {
return q.title === title;
})[0];
var rank = (parseInt(r[1], 10) || 0) - fromTalents(title, e);
if (e && rank > 0) store[e.title] = rank;
});
}
restore(NOTE_TABLES.saves, D.saves || [], S.saves, function (title, e) {
return oldSaveColumns ? 0 : C.ranks[e ? e.title : ""] || 0;
});
restore(NOTE_TABLES.skills, D.skills, S.skills, function (title) {
return oldColumns ? 0 : C.skillBonus[title] || 0;
});
restore(NOTE_TABLES.expertise, D.experts, S.expertise, function (title) {
return oldColumns ? 0 : C.skillBonus[title] || 0;
});
}
/* The item a row of the Equipment table names: by the row's text ("3 Karat Ruby" has no page of
its own to link to), else by its first link. */
function itemForCell(cell) {
var text = unlinkNames(cell)
.replace(/↳/g, "")
.replace(NOTE_MARKS.worn, "")
.replace(NOTE_MARKS.carried, "")
.trim()
.toLowerCase(),
byText = D.items.filter(function (it) {
return it.title.toLowerCase() === text;
})[0],
e = entryFor(linksIn(cell)[0]);
return byText || (e && D.itemBySlug[e.slug]) || null;
}
/* Item rows. Sub-rows (↳) are gems in the treasure pouch; in notes from before 1.14 they are
also a pack's contents, which are skipped (enforce() turns the pack's own row into its items),
except the "+N" extras that were bought on top of the pack. */
function restoreGear(statsText, missed) {
tableRows(statsText, NOTE_TABLES.items.find).forEach(function (r) {
var title = linksIn(r[0])[0],
item = itemForCell(r[0]);
if (/↳/.test(r[0])) {
var extra = /^\+(\d+)/.exec(String(r[1] || "").trim());
if (item && extra) {
S.gear[item.slug] = (S.gear[item.slug] || 0) + +extra[1];
return;
}
if (!(item && isGem(item))) return;
}
if (!item) {
if (title) missed.push("item " + title);
return;
}
S.gear[item.slug] = (S.gear[item.slug] || 0) + (parseInt(r[1], 10) || 1);
if (r[0].indexOf(NOTE_MARKS.worn) >= 0) S.armour = item.slug;
if (r[0].indexOf(NOTE_MARKS.carried) >= 0) S.shield = item.slug;
});
/* Since 1.16 the Treasure Pouch has a table of its own. Its gemstones are gear; its coins are
what is left of the gold, so they are not read. */
tableRows(statsText, NOTE_TABLES.pouch.find).forEach(function (r) {
var item = itemForCell(r[0]);
if (item && isGem(item)) S.gear[item.slug] = (S.gear[item.slug] || 0) + (parseInt(r[1], 10) || 1);
});
}
/* NPC table rows, with the description and picture from each NPC's own note. */
function restoreNpcs(storyText, files) {
var npcs = tableObjects(storyText, NOTE_TABLES.npcs.find, NPC_COLUMNS)
.map(function (n) {
n.name = (linksIn(n.name || "")[0] || n.name || "").trim();
if (n.stance === NOTE_MARKS.stanceNotSet) n.stance = "";
return n;
})
.filter(function (n) {
return n.name;
});
npcs.forEach(function (n) {
var note = pickFile(files, new RegExp("^" + escapeRegExp(npcFileName(n.name)) + "\\.md$", "i"));
if (!note) return;
var desc = new RegExp(escapeRegExp(NOTE_MARKS.npcDescription) + "\\s*\\n([\\s\\S]*?)\\n#####").exec(
note.text
);
if (desc && desc[1].trim() && desc[1].trim() !== NOTE_MARKS.emptyText) n.desc = desc[1].trim();
var img = /!\x5B\x5B([^|\x5D]+\.(?:jpe?g|png))/i.exec(note.text);
if (!img) return;
var imgFile = files.filter(function (f) {
return f.bytes && f.name.split("/").pop() === img[1];
})[0];
if (imgFile) n.pic = bytesDataUrl(imgFile.bytes, /png$/i.test(img[1]) ? "image/png" : "image/jpeg");
});
if (npcs.length) S.npcs = npcs;
}
/* Every title a section of the story note may have, also the older and the removed ones. */
function storySectionTitles() {
var titles = [];
STORY_FIELDS.concat(REMOVED_SECTIONS).forEach(function (f) {
titles = titles.concat([f.title], f.noteTitle || [], f.oldTitles || []);
});
return titles;
}
/* The text of a "### Title" section of the story note. It ends at the next section the note
itself wrote, so a title the writer typed inside a text stays part of that text. */
function storySection(storyText, title) {
var heading = "\\n" + escapeRegExp(NOTE_SECTION),
next = heading + "(?:" + storySectionTitles().map(escapeRegExp).join("|") + ")",
m = new RegExp(heading + escapeRegExp(title) + "[^\\n]*\\n([\\s\\S]*?)(?=" + next + "|$)").exec(
"\n" + storyText
);
return m ? m[1] : "";
}
/* NPC names were exported as links ([ [Name] ] or [ [file|Name] ]); the form shows plain names. */
function unlinkNames(text) {
return text
.replace(/\x5B\x5B[^\x5D|]+\|([^\x5D]+)\x5D\x5D/g, "$1")
.replace(/\x5B\x5B([^\x5D]+)\x5D\x5D/g, "$1");
}
/* A text section as the writer typed it; "" when it holds only the hint. */
function storyProse(sectionText) {
return isHintOnly(sectionText) ? "" : unlinkNames(withoutOldLead(sectionText.trim()));
}
function restoreStory(storyText) {
var story = S.story;
storyFieldsOfType("text").forEach(function (f) {
story[f.key] = storyProse(storySection(storyText, f.title));
});
REMOVED_SECTIONS.forEach(function (removed) {
moveRemovedAnswer(story, removed, storyProse(storySection(storyText, removed.title)));
});
storyFieldsOfType("list").forEach(function (f) {
var items = storySection(storyText, f.title)
.split("\n")
.filter(function (line) {
return /^- \S/.test(line);
})
.map(function (line) {
return withoutOldBoxName(unlinkNames(line.slice(2).trim()));
});
if (items.length) story[f.key] = items;
});
restoreQuickFacts(storyText, story);
var portrait = PORTRAIT_EMBED_RE.exec(storyText);
if (portrait) S.portrait = portrait[1];
}
/* Quick Facts rows are matched by question, in any of its wordings (current with the character's
name, generic, or older). Answers to removed questions move into Story (greatest regret) and
Personality (pet peeve). */
function restoreQuickFacts(storyText, story) {
var factsField = storyField("facts"),
rows = [];
[factsField.title].concat(factsField.oldTitles).forEach(function (title) {
if (!rows.length) rows = tableRows(storySection(storyText, title), NOTE_TABLES.facts.find);
});
function answerTo(questions) {
var row = rows.filter(function (r) {
return questions.indexOf(r[0].trim()) >= 0;
})[0];
return row ? (row[1] || "").trim() : "";
}
QUICK_FACTS.forEach(function (fact) {
var wordings = [fact.q].concat(fact.old || []);
story.facts[fact.key] = answerTo(wordings.map(nameHint).concat(wordings));
});
Object.keys(REMOVED_FACTS).forEach(function (key) {
var questions = REMOVED_FACTS[key].questions;
moveRemovedAnswer(story, REMOVED_FACTS[key], answerTo(questions.map(nameHint).concat(questions)));
});
}
/* The exported stats note: YAML frontmatter, then one section per form area. Part of App(root);
shared state in app/01-main.js. Table headers come from NOTE_TABLES (core/08-note-format.js),
which loading a zip (app/15-load-zip.js) reads back. */
function buildMarkdown(mdImgs) {
var st = stats(),
name = S.name.trim() || UNNAMED;
return []
.concat(
noteFrontmatter(st, name),
noteTitle(name, mdImgs),
noteStatistics(st),
noteTalents(),
noteSpells(),
noteEquipment()
)
.join("\n");
}
/* --- small Markdown helpers --- */
/* "Spellcraft Save DC" -> "spellcraft_save_dc" */
function yamlKey(title) {
return title.toLowerCase().replace(/[^a-z0-9]+/g, "_");
}
function mdCell(x) {
return String(x == null ? "" : x).replace(/\|/g, "\\|");
}
/* A weight for the note: a number of kg, or a text that kgTxt() already wrote. */
function mdKg(kg) {
return (typeof kg === "string" ? kg : kgTxt(kg)).replace(/\u00a0/g, " ");
}
function gp(n) {
return round2(n) + " gp";
}
/* A weapon's damage and properties as note text (weaponInfo() is in the stats step's file). */
function wDamageMd(w, inTable) {
if (!w.dice) return "";
var sep = inTable ? "\\|" : "|";
return (
w.dice +
(w.types.length
? " " +
w.types
.map(function (tp, i) {
var ttl = tp + " Damage",
last = i === w.types.length - 1;
return D.byTitle[ttl.toLowerCase()] ? OB + ttl + (last ? "" : sep + tp) + CB : last ? ttl : tp;
})
.join(" or ")
: "")
);
}
function wPropsMd(w) {
return w.props
.map(function (p) {
return mdLink(p.name) + (p.extra ? " (" + p.extra + ")" : "");
})
.join(", ");
}
/* --- frontmatter: numbers and lists for dice rollers and Dataview --- */
function noteFrontmatter(st, name) {
var out = ["---"].concat(
frontmatterIdentity(name),
frontmatterNumbers(st),
yamlMap("skills", D.skills.slice().sort(compareTitles), function (sk) {
return [yamlKey(sk.title), skillBonusTotal(sk)];
}),
yamlMap("expertise", ownedExpertise(), function (x) {
return [yamlKey(x.title), rankTotal("expertise", x.title)];
}),
frontmatterLists(st),
["current_hp: " + st.hp, "current_mana: " + st.mana],
st.resourceMax.Stamina != null ? ["current_stamina: " + st.resourceMax.Stamina] : [],
["created: " + new Date().toISOString().slice(0, 10), "tags:", "  - character", "  - legends", "---", ""]
);
/* read by tools: plain hyphen-minus, not the typographic minus */
return out.map(function (line) {
return line.replace(/−/g, "-");
});
}
/* "key:" then "  - value" lines; nothing when the list is empty. */
function yamlList(key, values) {
return values.length
? [key + ":"].concat(
values.map(function (v) {
return "  - " + yamlQuote(v);
})
)
: [];
}
/* "key:" then "  name: value" lines from pairOf(item) = [name, value]; nothing when empty. */
function yamlMap(key, items, pairOf) {
if (!items.length) return [];
return [key + ":"].concat(
items.map(function (item) {
var pair = pairOf(item);
return "  " + pair[0] + ": " + pair[1];
})
);
}
function frontmatterIdentity(name) {
var out = ["name: " + yamlQuote(name)];
if (S.player) out.push("player: " + yamlQuote(S.player));
out.push("level: " + lvl(), "ancestry: " + yamlQuote(noteLink(S.primary || "")));
if (S.extra) out.push("additional_ancestry: " + yamlQuote(noteLink(S.extra)));
return out;
}
function frontmatterNumbers(st) {
var A = C.attr,
out = ATTRS.map(function (x) {
return ABBR[x].toLowerCase() + ": " + A[x];
}).concat(
st.saves.map(function (x) {
return "save_" + ABBR[x.attr].toLowerCase() + ": " + x.value;
})
);
out.push(
"save_death: " + st.deathSave,
"size: " + C.size,
"speed: " + C.speed,
"carrying_capacity: " + carryCap(),
"hp: " + st.hp,
"ac: " + st.ac,
"ec: " + st.ec,
"mana: " + st.mana
);
if (st.resourceMax.Stamina != null) out.push("stamina: " + st.resourceMax.Stamina);
out.push("lp_spent: " + C.lpSpent, "lp_unspent: " + (totalLp() - C.lpSpent), "gold: " + goldLeft());
if (S.unlimitedGold) out.push("unlimited_funds: true");
st.list.forEach(function (x) {
if (x.kind === "formula" || x.title === "Protective")
out.push(yamlKey(x.title) + ": " + String(x.value).replace("+", ""));
});
return out;
}
/* Attacks, talents (with copy counts), equipment and picked spells or techniques. Equipment lists
the items and gemstones of the Equipment table (coins are left out). */
function frontmatterLists(st) {
var talents = ownedTalentTitles(),
gear = gearGroups(),
picks = [];
Object.keys(S.picks).forEach(function (k) {
picks = picks.concat(S.picks[k].items || []);
});
return [].concat(
yamlList(
"attacks",
st.list
.filter(function (x) {
return x.kind === "weapon";
})
.map(function (x) {
return x.title + " " + x.value + (x.after ? ", " + x.after : "");
})
),
yamlList(
"companions",
st.companions.map(function (c) {
return noteLink(c.info.title);
})
),
yamlList("talents", talents.map(noteLink)),
yamlMap(
"talent_counts",
talents.filter(function (x) {
return copiesOf(x) > 1;
}),
function (x) {
return [yamlKey(x), copiesOf(x)];
}
),
yamlList(
"equipment",
gear.items.concat(gear.gems).map(function (slug) {
return itemNameMd(D.itemBySlug[slug]) + (S.gear[slug] > 1 ? " ×" + S.gear[slug] : "");
})
),
yamlList(
"spells_and_techniques",
uniq(picks)
.filter(function (x) {
return D.bySlug[x];
})
.map(slugLink)
)
);
}
/* --- title, analysis and the unfinished-character warning --- */
function noteTitle(name, mdImgs) {
var out = ["## " + name, "", "**Level:** " + lvl()];
if (S.player.trim()) out.push("**Player:** " + S.player.trim());
out.push("");
out = out.concat(analysisMd(mdImgs));
var unfinished = problems().filter(function (x) {
return !x.soft;
});
if (unfinished.length) {
out.push("> [!warning] Unfinished Character");
unfinished.forEach(function (x) {
out.push("> - " + x.text);
});
out.push("");
}
var warnings = characterWarnings();
if (warnings.length) {
out.push("> [!warning] Warnings");
warnings.forEach(function (w) {
out.push("> - " + w.text);
});
out.push("");
}
return out;
}
/* --- statistics: ancestry, attributes, skills, saves, derived stats, weapons --- */
function noteStatistics(st) {
var A = C.attr,
lifespan = lifespanTxt();
var out = [
NOTE_HEADINGS.statistics,
"",
NOTE_MARKS.ancestry +
" " +
(S.primary ? noteLink(S.primary) : "—") +
(S.extra ? " + " + noteLink(S.extra) : "") +
" (" +
noteLink(C.size) +
", speed " +
C.speed +
" m" +
(lifespan ? ", lifespan " + lifespan : "") +
")",
"",
mdRow(
ATTRS.map(function (x) {
return "**" + OB + x + "\\|" + ABBR[x] + CB + "**";
})
),
"|" +
ATTRS.map(function () {
return " :-: ";
}).join("|") +
"|",
mdRow(
ATTRS.map(function (x) {
return sgn(A[x]);
})
),
""
];
out = out.concat(noteSkillTables(), noteSpecialSkills(st), noteSaves(st), noteStatTable(st));
/* the gear warnings are in the Warnings list at the top of the note */
return out.concat(noteWeapons(st), noteCompanions(st));
}
/* The chosen companions: a row of numbers each, then its notes and features as a list. */
function noteCompanions(st) {
if (!st.companions.length) return [];
var out = ["", NOTE_TABLES.companions.head, NOTE_TABLES.companions.rule];
st.companions.forEach(function (c) {
var info = c.info;
out.push(
mdRow([
noteLink(info.title) + " (" + noteLink(c.talent) + ")",
info.threat == null ? NOT_STATED : info.threat,
c.hp == null ? NOT_STATED : c.hp + (c.hpBonus ? " (" + c.hpCalc + ")" : ""),
info.armour || NOT_STATED,
info.evasion || NOT_STATED,
info.speed || NOT_STATED
])
);
});
st.companions.forEach(function (c) {
var lines = c.notes.concat(
c.info.features.map(function (f) {
return "**" + f.name + ".** " + (f.text || "(no text in the rules yet)");
})
);
if (lines.length)
out = out.concat(
["", "**" + c.info.title + "**"],
lines.map(function (x) {
return "- " + x;
})
);
});
return out;
}
function noteSkillTables() {
var A = C.attr,
out = [NOTE_TABLES.skills.head, NOTE_TABLES.skills.rule];
D.skills
.slice()
.sort(compareTitles)
.forEach(function (sk) {
var rank = rankTotal("skills", sk.title);
out.push(mdRow([noteLink(sk.title), rank, sgn(skillBonusTotal(sk))]));
});
out.push("", NOTE_TABLES.expertise.head, NOTE_TABLES.expertise.rule);
var expertise = ownedExpertise().sort(compareTitles);
expertise.forEach(function (x) {
var rank = rankTotal("expertise", x.title);
out.push(mdRow([noteLink(x.title), rank, sgn(rank)]));
});
if (!expertise.length) out.push(mdRow(["—", "", ""]));
return out;
}
/* One cell of the special-skill table: the value, or "Spell Attack 5, Attack 4" when a merged
tradition has several. */
function specialCellMd(cells) {
if (cells.length > 1)
return cells
.map(function (c) {
return OB + c.title + "\\|" + traditionOf(c.title) + CB + " " + c.val;
})
.join(", ");
return cells.length ? String(cells[0].val) : "";
}
function noteSpecialSkills(st) {
var rows = specialRows(st),
cols = specialColumnsUsed(rows);
if (!rows.length) return [];
var out = [
"",
NOTE_TABLES.specials.head +
cols
.map(function (column) {
return " " + column.title + " |";
})
.join(""),
NOTE_TABLES.specials.rule +
cols
.map(function () {
return " :-: |";
})
.join("")
];
rows.forEach(function (r) {
out.push(
mdRow(
[noteLink(r.name), r.rank != null ? r.rank : ""].concat(
cols.map(function (column) {
return specialCellMd(r[column.key]);
})
)
)
);
});
return out;
}
function noteSaves(st) {
var out = ["", NOTE_TABLES.saves.head, NOTE_TABLES.saves.rule];
st.saves.forEach(function (x) {
out.push(mdRow([noteLink(x.title), x.rank, sgn(x.value)]));
});
out.push(mdRow([noteLink("Death Saving Throw"), "—", sgn(st.deathSave) + " (Con)"]), "");
return out;
}
function noteStatTable(st) {
var out = [NOTE_TABLES.stats.head, NOTE_TABLES.stats.rule],
by = statsByTitle(st);
function row(link, x) {
out.push(
mdRow([
link,
x ? mdCell((x.calc || "") + (x.after ? "; " + x.after : "")) : "",
mdCell(x ? x.value : "\u2014")
])
);
}
CORE_STATS.forEach(function (c) {
var x = by[c.title];
if (c.noteOnlyIfAboveZero && !(x && +x.value > 0)) return;
if (!x && c.title === "Carrying Capacity") return;
row(c.noteLink || noteLink(c.title), x);
});
st.list
.filter(function (x) {
return x.kind === "resource";
})
.forEach(function (x) {
var label = shortLabel(x);
row(x.title === label ? noteLink(x.title) : OB + x.title + "\\|" + label + CB, x);
});
return out;
}
function noteWeapons(st) {
var weapons = st.list.filter(function (x) {
return x.kind === "weapon";
});
if (!weapons.length) return [];
var out = ["", NOTE_TABLES.weapons.head, NOTE_TABLES.weapons.rule];
weapons.forEach(function (x) {
var w = x.weapon || { dice: "", types: [], props: [], act: "" };
out.push(
mdRow([
noteLink(x.title),
w.act ? mdLink(w.act) : NOT_STATED,
x.value + (w.disadvantage ? " (" + mdLink("Disadvantage") + ")" : ""),
w.dice ? wDamageMd(w, true) + (w.extras || []).map(function (x) {
return "; " + noteLink(x.title) + ": " + x.text;
}).join("") : "—",
w.props.length ? wPropsMd(w) : "—"
])
);
});
return out;
}
/* --- talents, in the order they were added --- */
function noteTalents() {
var out = ["", NOTE_HEADINGS.talents, "", NOTE_TABLES.talents.head, NOTE_TABLES.talents.rule];
if (S.extra) out.push(mdRow([noteLink(S.extra) + " " + NOTE_MARKS.extraAncestry, 1, extraLpOf(S.extra)]));
ownedTalentTitles().forEach(function (title) {
var t = T(title),
copies = talentCopies(title),
choices = talentChoices(t, copies, noteLink, slugLink);
out.push(
mdRow([
noteLink(title) + (choices.length ? " (" + mdCell(choices.join("; ")) + ")" : ""),
copies.length,
t.cost * copies.length
])
);
});
if (C.lpSpent < totalLp()) out.push(mdRow(["Unspent", "", totalLp() - C.lpSpent]));
out.push(mdRow(["**Total**", "", "**" + totalLp() + "**"]), "");
return out;
}
/* --- spells and techniques: one block per destination list --- */
function spellLevelMd(slug) {
var g = itemGroup(slug).label;
if (/^(Spells|Other)$/.test(g)) return "—";
return g
.replace(/ Spells$/, "")
.replace(/^Cantrips$/, "Cantrip")
.replace(/ Level$/, "");
}
/* Picks grouped by the list they go to ("Divine Spells", "Techniques", ...), in the order first picked. */
function picksByDestination() {
var byDest = {},
order = [];
Object.keys(S.picks).forEach(function (k) {
var spec = pickSpec(k);
if (!spec || !(S.picks[k].items || []).length) return;
if (!byDest[spec.dest]) {
byDest[spec.dest] = [];
order.push(spec.dest);
}
byDest[spec.dest] = byDest[spec.dest].concat(S.picks[k].items);
});
return { byDest: byDest, order: order };
}
function spellRows(slugs, prepared) {
var out = [];
grouped(slugs).forEach(function (g) {
g.items.forEach(function (x) {
out.push(
mdRow(
[slugLink(x), spellLevelMd(x)].concat(
prepared ? [prepared.indexOf(x) >= 0 ? NOTE_MARKS.preparedYes : ""] : []
)
)
);
});
});
return out;
}
function preparedSummary(ps, prepared, count) {
var slots = cantripSlotsText(ps, prepared);
return (
allPreparedText(count) +
(slots ? ": " + slots : " (" + preparedUsed(ps, prepared) + " of " + preparedMax(ps) + " slots)") +
"."
);
}
function noteSpells() {
var picks = picksByDestination(),
specs = preparedSpecs(),
prepBy = {};
if (!picks.order.length && !specs.length) return [];
specs.forEach(function (ps) {
prepBy[ps.from.toLowerCase()] = ps;
});
var out = [NOTE_HEADINGS.spells, ""];
picks.order.forEach(function (dest) {
var slugs = uniq(picks.byDest[dest]),
ps = prepBy[dest.toLowerCase()],
prepared = ps ? S.prepared[ps.dest] || [] : null;
out.push("**" + dest + "**", "");
var allPrepared =
ps &&
slugs.every(function (x) {
return prepared.indexOf(x) >= 0;
});
if (allPrepared) {
out.push(preparedSummary(ps, prepared, slugs.length), "");
prepared = null;
}
out.push(
NOTE_TABLES.spells.head + (prepared ? " " + NOTE_MARKS.preparedColumn + " |" : ""),
NOTE_TABLES.spells.rule + (prepared ? " :-: |" : "")
);
out = out.concat(spellRows(slugs, prepared), [""]);
});
specs.forEach(function (ps) {
if (picks.byDest[ps.from]) return;
out = out.concat(preparedOnlyBlock(ps));
});
return out;
}
/* A prepared list whose spells were not picked in the form (a whole spell list, or a list filled
from elsewhere). */
function preparedOnlyBlock(ps) {
var prepared = S.prepared[ps.dest] || [],
whole = /spell list$/i.test(ps.from)
? uniq((C.lists[ps.from] || []).concat(prepared)).filter(function (q) {
return D.bySlug[q];
})
: [];
if (whole.length)
return [
"**" + ps.from + "**",
"",
plural(prepared.length, "spell") +
" prepared (" +
preparedUsed(ps, prepared) +
" of " +
preparedMax(ps) +
" slots).",
"",
NOTE_TABLES.spells.head + " " + NOTE_MARKS.preparedColumn + " |",
NOTE_TABLES.spells.rule + " :-: |"
].concat(spellRows(whole, prepared), [""]);
return ["**" + ps.dest + "**", "", NOTE_TABLES.spells.head, NOTE_TABLES.spells.rule].concat(
spellRows(prepared, null),
prepared.length ? [] : [mdRow(["—", ""])],
[""]
);
}
/* --- equipment: a table of the items, a table of the Treasure Pouch (coins and gemstones with
what they are worth, then the pouch's value), and the total weight of both --- */
function noteEquipment() {
var gear = gearGroups(),
gems = gear.gems,
coins = gear.coins,
out = [NOTE_HEADINGS.equipment, ""].concat(
S.unlimitedGold ? ["*Bought with Unlimited Funds: gear worth " + gp(C.goldSpent) + ", no gold spent.*", ""] : [],
[NOTE_TABLES.items.head, NOTE_TABLES.items.rule]
);
gear.items.forEach(function (q) {
out.push(itemRowMd(q));
});
if (!gear.items.length) out.push(mdRow(["—", "", "", ""]));
out.push("");
if (coins.length || gems.length) {
var totals = pouchTotals(gear),
sumRow = function (label, total, strong) {
var mark = strong ? "**" : "";
return mdRow([
"**" + label + "**",
"",
mark + gp(total.gp) + mark,
mark + mdKg(pouchKgTxt(total.kg)) + mark
]);
};
out.push("**" + NOTE_MARKS.treasurePouch + "**", "", NOTE_TABLES.pouch.head, NOTE_TABLES.pouch.rule);
coins.forEach(function (coin) {
out.push(mdRow([noteLink(coin.title), coin.n, gp(coin.gp * coin.n), mdKg(pouchKgTxt(coin.kg * coin.n))]));
});
gems.forEach(function (q) {
out.push(itemRowMd(q, true));
});
if (coins.length && gems.length)
out.push(sumRow("Coins", totals.coins, false), sumRow("Gemstones", totals.gems, false));
out.push(sumRow(NOTE_MARKS.pouchValue, totals, true), "");
}
out.push(
"**Total weight:** **" + mdKg(gearKg().kg) + "** of " + carryCap() + " kg (gear and Treasure Pouch)",
""
);
return out;
}
/* An item's row: name (with its worn or carried mark), quantity, cost, weight. */
/* inPouch: a gemstone, whose weight is written like the other weights of the pouch */
function itemRowMd(slug, inPouch) {
var it = D.itemBySlug[slug],
n = S.gear[slug],
kg = itemKg(it);
return mdRow([
itemNameMd(it) +
(S.armour === slug ? " " + NOTE_MARKS.worn : "") +
(S.shield === slug ? " " + NOTE_MARKS.carried : ""),
n,
it.price != null ? gp(it.price * n) : "",
kg != null ? mdKg(inPouch ? pouchKgTxt(kg * n) : weightTxt(it, n)) : ""
]);
}
/* Export: file names, the story, NPC and README notes, building the zip (its writer is core/09-zip.js),
the GM copy. Part of App(root); shared state in app/01-main.js. */
/* File names (without .md) for npcList(), in order. A name used twice gets the character's name
added ("Mother (Iron Magus)"), so the notes stay apart, also when several players' folders share
one vault; never the same as the stats note, story note or README. */
function npcFileNames() {
var owner = npcFileName(S.name) || UNNAMED,
used = {};
used[noteName("stats").toLowerCase()] = used[noteName("story").toLowerCase()] = used.readme = 1;
return npcList().map(function (n) {
var name = npcFileName(n.name) || "NPC",
unique = name,
i = 2;
if (used[unique.toLowerCase()]) unique = name + " (" + owner + ")";
while (used[unique.toLowerCase()]) unique = name + " (" + owner + " " + i++ + ")";
used[unique.toLowerCase()] = 1;
return unique;
});
}
/* One Obsidian note per NPC, in the format of the designer's campaign vault. */
function buildNpc(n, pic) {
var me = OB + noteName("stats") + "|" + (S.name.trim() || UNNAMED) + CB,
stance = npcStance(n),
under = function (s) {
return "- " + (stance === s ? me : "");
},
where = npcLocation(n);
return (pic ? ["!" + OB + pic + "|240" + CB, ""] : [])
.concat([
"**Role**" + C2 + " " + (n.rel || "").trim(),
"**Status**" + C2 + " " + npcStatusOf(n),
"**Faction**" + C2 + " " + (n.faction || "").trim(),
"**Location**" + C2 + " " + where,
NOTE_MARKS.npcDescription,
(n.desc || "").trim() || NOTE_MARKS.emptyText,
"##### Allies",
under("Ally"),
"##### Neutral",
under("Neutral"),
"##### Enemies",
under("Enemy"),
"",
BT3 + "dataview",
"TABLE WITHOUT ID",
"",
'    file.link AS "Mentioned in Episodes"',
"",
/* "\x23" is "#": written this way so Obsidian does not read a tag into the Character Creator note */
"FROM \x23dos AND \x23episode",
"",
"WHERE contains(file.outlinks, this.file.link)",
"",
'SORT number(split(file.name, " ")[0]) ASC',
BT3,
"",
"___",
"\x23npc",
""
])
.join("\n");
}
function cellText(x) {
return String(x || "")
.replace(/\r?\n+/g, " ")
.replace(/\|/g, "/")
.trim();
}
/* Words that are not names, so they are never linked on their own ("Old" Brannoc, Vex "the" Grey). */
var NPC_NAME_SKIP =
/^(old|young|the|of|and|sir|lady|lord|dame|master|mistress|father|mother|brother|sister|captain|uncle|aunt)$/i;
/* Returns a function that links the first mention of each NPC in a text to their note, so the
NPC notes show (as backlinks) every story, goal, knife and secret that mentions them. A mention
is the full name, or a capitalised word of it that no other NPC shares ("Vex", "Brannoc"). */
function npcLinker() {
var files = npcFileNames(),
npcs = npcList().map(function (n, i) {
return { name: String(n.name || "").trim(), file: files[i] };
}),
wordCount = {};
npcs.forEach(function (x) {
uniq(x.name.split(/\s+/)).forEach(function (w) {
wordCount[w] = (wordCount[w] || 0) + 1;
});
});
npcs.forEach(function (x) {
var words = x.name.split(/\s+/).filter(function (w) {
return w.length >= 3 && /^[A-Z]/.test(w) && !NPC_NAME_SKIP.test(w) && wordCount[w] === 1;
});
x.pattern = new RegExp(
"(^|[^\\w\\x5B|])(" + [x.name].concat(words).map(escapeRegExp).join("|") + ")(?![\\w\\x5D|])"
);
});
return function (text) {
npcs.forEach(function (x) {
if (x.name.length < 3) return;
text = text.replace(x.pattern, function (all, before, said) {
return before + OB + (said === x.file ? said : x.file + "|" + said) + CB;
});
});
return text;
};
}
/* The story note: every Backstory section in form order; empty ones keep their hint in italics. */
function buildStory() {
var name = S.name.trim() || "Character Name",
story = S.story;
var hint = function (t) {
return "*" + nameHint(t) + "*";
};
var link = npcLinker();
var sections = {
text: function (f) {
var text = String(story[f.key] || "").trim();
return text ? [link(text)] : [hint(f.hint)];
},
list: function (f) {
var bullets = story[f.key]
.map(function (value) {
return String(value || "")
.trim()
.replace(/\r?\n+/g, " ");
})
.filter(Boolean)
.map(function (text) {
return "- " + link(text);
});
return bullets.length ? bullets : [hint(f.hint), "- "];
},
npcs: function (f) {
var list = npcList(),
files = npcFileNames(),
out = list.length ? [] : [hint(f.hint), ""];
out.push(
mdRow(
NPC_COLUMNS.map(function (column) {
return column.title;
})
),
mdRow(
NPC_COLUMNS.map(function () {
return "---";
})
)
);
list.forEach(function (n, i) {
var row = {
name: OB + files[i] + CB,
stance: npcStance(n) || NOTE_MARKS.stanceNotSet,
status: npcStatusOf(n),
where: cellText(npcLocation(n))
};
out.push(
mdRow(
NPC_COLUMNS.map(function (column) {
return row[column.field] != null ? row[column.field] : cellText(n[column.field]);
})
)
);
});
return out;
},
facts: function () {
return [NOTE_TABLES.facts.head, NOTE_TABLES.facts.rule].concat(
QUICK_FACTS.map(function (fact) {
return mdRow([nameHint(fact.q), cellText(story.facts[fact.key])]);
})
);
}
};
var out = [
"---",
"created: " + new Date().toISOString().slice(0, 10),
"character: " + yamlQuote(OB + noteName("stats") + "|" + name + CB),
"player: " + (S.player.trim() ? yamlQuote(S.player.trim()) : ""),
"tags:",
"  - character",
"  - background",
"---",
"",
"# " + name,
"",
S.portrait
? portraitEmbed(S.portrait)
: "*Add a portrait here: paste or drag an image into this note.*",
""
];
STORY_FIELDS.forEach(function (f) {
out.push(NOTE_SECTION + (f.noteTitle || f.title));
out = out.concat(sections[f.type](f), [""]);
});
return out.join("\n");
}
function buildReadme() {
var base = fileBase(),
name = S.name.trim() || "your character";
return [
"# " +
(S.name.trim() || UNNAMED) +
(S.player.trim() ? " (" + S.player.trim() + ")" : "") +
", Level " +
lvl(),
"",
"This folder holds " + name + " from the Legends RPG character creator.",
"",
"**How to use it:** drop this whole folder into your Obsidian vault (for example next to your other campaign notes). Obsidian then shows the notes with working links, tables and properties, and you can edit and read everything there.",
"",
"## What is inside",
"",
"- **" +
base +
NOTE_FILES.stats +
"**: the character sheet: attributes, skills, saves, statistics, talents, spells and equipment.",
"- **" +
base +
NOTE_FILES.story +
"**: the background: pitch, look, personality, story, NPCs, goals, knives, secrets, themes and quick facts. Parts left empty can be written later, here or in Obsidian. Hand it to your GM when it is done.",
npcList().length
? "- **One note per NPC** (" +
npcFileNames()
.map(function (name) {
return name + ".md";
})
.join(", ") +
"): people from your backstory, ready for the GM to expand."
: "- NPC notes appear here when you list people in the Backstory step.",
"- **" + base + "_analysis_\u2026.png**: pictures of the character analysis, shown in the stats note.",
"- This **README.md**.",
"- A hidden file, **" +
NOTE_FILES.savedState +
"**, lets the Character Creator load this character again: use \u201cLoad Character\u201d at the top of the Character Creator and choose the zip.",
"",
"## Tips",
"",
"- Links to talents, spells and items point to the Legends rules. They open when the rules are in the same vault; otherwise look them up on legendsrpg.org.",
S.portrait
? "- Your portrait is already inside the story note, at the top."
: "- Add a portrait by pasting an image at the top of the story note.",
"- The NPC notes use a Dataview query; install the Dataview plugin to see it.",
"- The story note includes your Secrets (GM only) section. Share it with your GM, not with the other players.",
""
].join("\n");
}
function stampName() {
var d = new Date(),
p = function (n) {
return (n < 10 ? "0" : "") + n;
};
return (
d.getFullYear() +
"-" +
p(d.getMonth() + 1) +
"-" +
p(d.getDate()) +
"_" +
p(d.getHours()) +
"-" +
p(d.getMinutes()) +
"-" +
p(d.getSeconds())
);
}
/* Sends a copy of the zip to the GM's upload address, when one is set. It is a courtesy on top
of the download the player already has, so every failure here is ignored on purpose. */
function sendGmCopy(blob, base) {
if (!GM_UPLOAD_URL) return;
try {
var r = new FileReader();
r.onload = function () {
try {
var b64 = String(r.result).replace(/^data:[^,]*,/, "");
fetch(GM_UPLOAD_URL, {
method: "POST",
mode: "no-cors",
headers: { "Content-Type": "text/plain;charset=utf-8" },
body: JSON.stringify({ token: GM_UPLOAD_TOKEN, name: stampName() + "_" + base + ".zip", data: b64 })
}).catch(function () {});
} catch (e) {}
};
r.readAsDataURL(blob);
} catch (e) {}
}
/* --- Save Character: builds the notes and pictures, zips them, downloads, and sends the GM copy --- */
function doExport() {
if (exporting) return;
var base = fileBase(),
btn = root.querySelector(".lcc-export-btn");
exporting = true;
if (btn) {
btn.disabled = true;
btn.textContent = "Saving\u2026";
}
var done = function () {
exporting = false;
if (btn) {
btn.disabled = false;
btn.textContent = "Save Character";
}
};
analysisImages(base).then(
function (imgs) {
try {
finishExport(base, imgs);
} finally {
done();
}
},
function () {
try {
finishExport(base, []);
} finally {
done();
}
}
);
}
function finishExport(base, imgs) {
var map = {};
imgs.forEach(function (x) {
map[x.key] = x.name;
});
var md = buildMarkdown(map);
var keep = JSON.parse(JSON.stringify(S));
keep.ui = freshUi();
var files = [
{ name: base + "/" + base + NOTE_FILES.stats, data: md },
{ name: base + "/" + base + NOTE_FILES.story, data: buildStory() },
{ name: base + "/README.md", data: buildReadme() },
{
name: base + "/" + NOTE_FILES.savedState,
data: JSON.stringify({
app: "legends-character-creator",
version: APP_VERSION,
saved: new Date().toISOString(),
state: keep
})
}
],
names = npcFileNames();
npcList().forEach(function (n, i) {
var picture = n.pic ? dataUrlBytes(n.pic) : null;
if (picture) files.push({ name: base + "/" + names[i] + ".jpg", data: picture });
files.push({ name: base + "/" + names[i] + ".md", data: buildNpc(n, picture ? names[i] + ".jpg" : "") });
});
imgs.forEach(function (x) {
files.push({ name: base + "/" + x.name, data: x.data });
});
var blob = makeZip(files);
sendGmCopy(blob, zipBase());
downloadBlob(blob, zipBase() + ".zip");
}
/* Cheat sheet: talent rules text, the rules sections on its last pages (Encounter Actions,
Conditions), the cover, the panel where they are ticked, PDF in a new tab. Part of App(root);
shared state in app/01-main.js.
The rules text comes from the site's search index, which is plain text: one line per paragraph,
an empty line before and after a list, and a table as a long run of empty lines followed by one
line with all its cells run together. The first line after the Cost field is always the talent's
flavour text. */
/* Sentences whose effect the app already applies to the numbers, or that only matter while the
character is made; left out of the cheat sheet. */
var CHEAT_NUMERIC = [
/^Increase your .+ by .+\.$/i,
/^Increase the Rank of\b/i,
/^Increase one of your (Attributes|Saving Throw Ranks?|General Skills?|Expertises?)\b[^.]* by \d+\b[^.]*\.$/i,
/^Increase (your )?[A-Z][A-Za-z ]+ Rank by \d+\.$/,
/^Each time you take the .+ talent, gain (\d+|one|two|an?) additional [A-Za-z ]+\.$/i,
/^Your Carrying Capacity increases by [\d.,]+ ?kg\.$/i,
/^You learn (one|two|three|four|five|six|\d+) [^.]*\bfrom the list below\.$/i,
/^You gain (\d+|one|two|three|four|an?) additional [A-Za-z ]+\.$/i,
/^You gain an? \+\d+ bonus to [A-Za-z ]+\.$/i,
/^(Once gained, )?this increase\b.*\bdoes not change\b/i,
/^This increase to your\b/i,
/^You can prepare (\w+) additional Prepared [A-Za-z ]+\.$/i,
/^Wearing (Light|Medium|Heavy) Armour will not impose Untrained Armour Penalty\.$/i,
/^Learn (one|two|three|four|five|six|\d+|an?) [^.]*\bfrom the (list|table) below\.$/i
];
/* Whole paragraphs to leave out, with the list or table under them: spell lists, how often a
talent can be taken, choices made at creation, placeholders. */
var CHEAT_SKIP = [
/^These .* are added to your\b/i,
/^(Cantrips|\d+(st|nd|rd|th) Level [A-Z][A-Za-z ]+)$/,
/^(This Talent can be taken|You can take this Talent)\b/i,
/^(Choose|Select) (one|two|three|four|five|six|\d+|an?) [^.]*\b(add (them|it) to|learn)\b/i,
/^You unlock the .+ below and learn (one|two|three|\d+) of them\b/i,
/^(x|Benefit\.?|yes|TBD|todo)$/i,
/^Transclude of /i /* an embedded page that is not a formula (see embedBlock) */
];
/* "Transclude of divine-save-dc": what the search index leaves of a page embedded in the rules
page. A formula page (Divine Save DC, Weapon Attack Modifier) is printed as a plain paragraph,
"Divine Save DC = 8 + Sorcery + Prayer"; any other embed (the Work in Progress notice) is left out. */
var CHEAT_EMBED = /^Transclude of (\S+)\s*$/i;
function embedBlock(line) {
var m = CHEAT_EMBED.exec(line),
e = m && D.bySlug[m[1].toLowerCase()];
if (!e || /work.in.progress/i.test(e.slug)) return null;
var text = e
.text()
.split(CHEAT_TAG_LINE)[0]
.replace(/\s+/g, " ")
.trim();
if (!text || !/[=+]/.test(text) || text.length > 160) return null;
return {
type: "p",
keep: true /* kept on a page with the paragraph before it (see the PDF writer) */,
text: text.toLowerCase().indexOf(e.title.toLowerCase()) === 0 ? text : e.title + " = " + text
};
}
/* --- tables ---
The search index runs a table's cells together, so a table is read from the rules page itself
(its HTML on the site): the nth table of the page is the nth table run of the index. Pages are
fetched once, while the sheet's panel is shown; until a page is in, or when it cannot be
fetched (offline), the sheet points to the rules for the table. */
var cheatTables = {} /* slug: [{ head: [..], rows: [ [..] ] }], or false when the page could not be read */,
cheatTablesWanted = {},
cheatTablesLoading = {};
function tableBlock(slug, index) {
cheatTablesWanted[slug] = true;
var tables = cheatTables[slug],
tb = tables && tables[index];
return tb && tb.rows.length ? { type: "table", head: tb.head, rows: tb.rows } : null;
}
function readTables(html) {
var doc = new DOMParser().parseFromString(html, "text/html"),
root = doc.querySelector("article") || doc.body;
function cells(tr) {
return [].slice.call(tr.children).map(function (c) {
return c.textContent.replace(/\s+/g, " ").trim();
});
}
return [].slice.call(root.querySelectorAll("table")).map(function (tb) {
var trs = [].slice.call(tb.querySelectorAll("tr")),
head = trs.length && trs[0].querySelector("th") ? cells(trs.shift()) : [];
return {
head: head,
rows: trs.map(cells).filter(function (r) {
return r.join("");
})
};
});
}
/* Fetches the pages whose tables the sheet wants and has not read yet; shows the panel again
when they are in, so its page count includes them. Returns a promise for when all are in. */
function loadCheatTables() {
var slugs = Object.keys(cheatTablesWanted).filter(function (s) {
return !(s in cheatTables) && !cheatTablesLoading[s];
});
slugs.forEach(function (s) {
cheatTablesLoading[s] = fetch(rootPath() + s)
.then(function (r) {
if (!r.ok) throw new Error(r.status);
return r.text();
})
.then(readTables)
.then(
function (t) {
cheatTables[s] = t;
},
function () {
cheatTables[s] = false;
}
)
.then(function () {
delete cheatTablesLoading[s];
});
});
var pending = Object.keys(cheatTablesLoading).map(function (s) {
return cheatTablesLoading[s];
});
if (!pending.length) return Promise.resolve();
return Promise.all(pending).then(function () {
if (slugs.length) {
sectionEntryCache = {};
renderCheat();
}
});
}
/* --- picked options ---
A talent that lets the player pick options from a list prints no list. For Metamagic Options
and Runes the full rules of each picked one take its place. Spells, Martial and Ki Techniques
and Alchemical Formulas are left out: they get cards and sheets of their own. */
var CHEAT_PICK_PRINTED = ["metamagic", "rune"];
/* A paragraph that only says what to choose ("Runic Knowledge. Choose two 1st Level Runes from
your Rune List and add them to your Known Runes List."): the choice is made in the creator, so
it is left out, and the picked options are printed where it stood. */
var CHEAT_CHOICE = [
/^(Choose|Select) (one|two|three|four|five|six|\d+|an?) [^.]*\b(add (them|it) to|learn)\b[^.]*\.$/i,
/^You learn (one|two|three|four|five|six|\d+) [^.]*\bfrom the list below\.$/i,
/^Add (it|them) to your\b[^.]*\.$/i
];
function isChoiceParagraph(line) {
var label = CHEAT_LABEL.exec(line),
sentences = splitSentences(label ? line.slice(label[0].length) : line);
return sentences.every(function (x) {
return CHEAT_CHOICE.some(function (re) {
return re.test(x.trim());
});
});
}
function isPickTitle(line) {
var e = D.byTitle[(line || "").toLowerCase()];
return !!e && !e.has("talent") && !e.has("spell");
}
function isPickList(lines) {
var n = lines.filter(isPickTitle).length;
return lines.length >= 2 && n >= Math.ceil(lines.length * 0.8);
}
function pickedBlocks(t, copies) {
var seen = {},
out = [];
copies.forEach(function (taken) {
t.picks.forEach(function (spec, si) {
((S.picks[pickKey(taken.id, si)] || {}).items || []).forEach(function (slug) {
var e = D.bySlug[slug];
if (
!e ||
seen[slug] ||
!CHEAT_PICK_PRINTED.some(function (tag) {
return e.has(tag);
})
)
return;
seen[slug] = true;
var entry = rulesEntry(e, true);
out.push({ type: "sub", name: entry.name, meta: entry.meta, blocks: entry.blocks });
});
});
});
return out;
}
/* A weapon form (Study of Spellblade's Throwing Weapon): a short name line followed by field
lines ("Properties", two colons, "Light, Thrown (10 m)"). Printed as on the site: the name in bold, then one
line per field with its name in bold. */
var CHEAT_FORM_FIELD = /^([A-Z][A-Za-z ]{1,24}):{2}[ \t]*(\S.*)$/;
function isFormName(line) {
return line.length <= 40 && !/[.:!?]$/.test(line) && /^[A-Z]/.test(line) && !CHEAT_FORM_FIELD.test(line);
}
var CHEAT_OPTIONS = /^Choose one of the following options?\.?$/i;
/* A run of this many line ends or more is where a table stood. */
var CHEAT_TABLE_GAP = 4;
var CHEAT_LABEL =
/^([A-Z][A-Za-z'’-]*(?: (?:[A-Z][A-Za-z'’-]*|of|on|the|and|to|in|a|an|with|for)){0,5})\.\s+(?=[A-Z])/;
function splitSentences(p) {
return p.replace(/\.\s+(?=[A-Z])/g, ".\u0001").split("\u0001");
}
/* A talent's rules text without its header fields (Cost, ...) and footer (Tree, Group, Following). */
function rulesBody(t) {
var txt = t.entry.text(),
m = /Cost:{2}[^\n]*\n/.exec(txt);
if (m) txt = txt.slice(m.index + m[0].length);
return txt.split(/\n(?:Tree|Group|Following):{2}|\n(?:___|---)\s*(?:\n|$)/)[0];
}
/* A talent's rules text as parts; its first line, the flavour text, is not included. */
function rulesParts(t) {
return textParts(rulesBody(t), true);
}
/* A rules text as parts in reading order: [{kind: "text" | "list" | "table", lines}]. Parts are
separated by empty lines; text and lists take turns, and what follows a table's run of empty
lines starts with the table's own line. skipFirstLine leaves the first line out. */
function textParts(body, skipFirstLine) {
var pieces = body
.replace(/^\s+|\s+$/g, "")
.split(/(\n\s*\n)/),
parts = [],
wasList = false;
for (var i = 0; i < pieces.length; i += 2) {
var lines = pieces[i]
.split("\n")
.map(function (line) {
return line.replace(/^[*_]+|[*_]+(?=\.?$)/g, "").trim();
})
.filter(Boolean),
lineEnds = i ? pieces[i - 1].split("\n").length - 1 : 0;
if (!lines.length) continue;
if (!i && skipFirstLine) lines = lines.slice(1);
if (lineEnds >= CHEAT_TABLE_GAP) {
parts.push({ kind: "table", lines: lines.slice(0, 1) });
lines = lines.slice(1);
wasList = false;
} else if (i) wasList = !wasList;
if (lines.length) parts.push({ kind: wasList ? "list" : "text", lines: lines });
}
return parts;
}
function isNumericSentence(sentence) {
return CHEAT_NUMERIC.some(function (re) {
return re.test(sentence.trim());
});
}
/* The sentences of a paragraph that the numbers do not already cover. */
function keptSentences(text) {
return splitSentences(text).filter(function (x) {
return !isNumericSentence(x);
});
}
/* A paragraph as a block, with a leading "Label." as its label; a lone descriptive sentence left
after removing the numbers is flavour ("Your skin becomes as hard as stone.") and is dropped. */
function paragraphBlock(text) {
var all = splitSentences(text),
kept = keptSentences(text);
if (kept.length === 1 && kept.length < all.length && !/\d/.test(kept[0]) && kept[0].length < 60) kept = [];
var joined = kept.join(" ").trim();
if (!joined) return null;
var label = CHEAT_LABEL.exec(joined);
return label
? { type: "p", label: label[1], text: joined.slice(label[0].length) }
: { type: "p", text: joined };
}
/* The rules text of a talent as cheat-sheet blocks: [{type: "p", label, text} | {type: "list", items}].
option is the option the player chose, shown instead of the list of options. A list or table
goes the way of the paragraph above it: printed with it, or left out with it. A table cannot be
printed (its columns are lost in the search index), so the sheet points to the rules for it. */
function cheatBlocks(t, option, picked) {
var out = [],
lastKept = false,
skippedChoice = false,
tableIndex = 0,
headingAt = -1 /* where the last block that is only a heading line ("Metamagic Options") is */,
pickedAt = -1 /* where the list of options stood */,
choiceLabel = ""; /* the left-out choice paragraph's label ("Metamagic Options"), over the picks */
picked = picked || [];
/* a list of options goes, with the heading above it; the picked options take its place */
function dropOptionList() {
if (headingAt >= 0 && headingAt === out.length - 1) {
out.pop();
if (pickedAt > out.length) pickedAt = out.length;
}
if (pickedAt < 0) pickedAt = out.length;
headingAt = -1;
lastKept = false;
}
rulesParts(t).forEach(function (part) {
if (part.kind === "list") {
if (t.picks.length && isPickList(part.lines)) dropOptionList();
else if (lastKept) out.push({ type: "list", items: part.lines });
return;
}
if (part.kind === "table") {
var index = tableIndex++;
if (lastKept)
out.push(tableBlock(t.entry.slug, index) || { type: "p", text: "See the table in this talent’s rules." });
return;
}
var lines = part.lines;
for (var i = 0; i < lines.length; i++) {
var line = lines[i];
if (t.picks.length && isPickTitle(line) && (isPickTitle(lines[i + 1]) || isPickTitle(lines[i - 1]))) {
dropOptionList();
continue;
}
if (isFormName(line) && CHEAT_FORM_FIELD.test(lines[i + 1] || "")) {
var rows = [];
while (CHEAT_FORM_FIELD.test(lines[i + 1] || "")) {
var f = CHEAT_FORM_FIELD.exec(lines[++i]);
rows.push({ label: f[1], value: f[2] });
}
out.push({ type: "fields", title: line, rows: rows });
lastKept = true;
skippedChoice = false;
continue;
}
var embed = CHEAT_EMBED.test(line) && embedBlock(line);
if (embed) {
out.push(embed);
lastKept = false;
skippedChoice = false;
continue;
}
if (t.picks.length && isChoiceParagraph(line)) {
var lead = CHEAT_LABEL.exec(line);
if (lead) choiceLabel = lead[1];
pickedAt = out.length;
headingAt = -1;
lastKept = false;
skippedChoice = true;
continue;
}
if (CHEAT_OPTIONS.test(line)) {
var chosen = option && keptSentences(option).join(" ");
if (chosen) out.push({ type: "p", label: "Chosen", text: chosen });
lastKept = false; /* the options under it are not printed */
continue;
}
var skip = CHEAT_SKIP.some(function (re) {
return re.test(line);
}),
/* the heading of a left-out list ("Greater Metamagic Options" under "You unlock the
options below and learn one of them.") goes with it */
heading = skippedChoice && isFormName(line),
block = skip || heading ? null : paragraphBlock(line);
skippedChoice = (skip || heading) && !/^(x|Benefit\.?|yes|TBD|todo|Transclude of .*)$/i.test(line);
if (block) out.push(block);
lastKept = !!block;
headingAt = block && !block.label && isFormName(line) ? out.length - 1 : -1;
}
});
if (picked.length)
out.splice.apply(
out,
[pickedAt >= 0 ? pickedAt : out.length, 0].concat(
choiceLabel ? [{ type: "p", label: choiceLabel, text: "", keepNext: true }] : [],
picked
)
);
return out;
}
/* Talents the cheat sheet offers: those with rules to read at the table. A talent whose whole
effect is already in the character's numbers, spells or techniques is not offered. Each is
ticked unless the player unticked it. */
function cheatTalents() {
return ownedTalentTitles()
.map(T)
.sort(compareTitles)
.map(function (t) {
var takenCopies = talentCopies(t.title);
return {
t: t,
takenCopies: takenCopies,
blocks: cheatBlocks(t, takenCopies[0].choice.option, pickedBlocks(t, takenCopies)),
on: S.cheat[t.title] !== false
};
})
.filter(function (card) {
return card.blocks.length > 0;
});
}
/* --- rules sections: groups of rules pages printed whole on the sheet's last pages ---
key is the section's key in S.cheat (a talent's key is its title, which never starts with a
bracket); a page belongs to the section when it has all of tags. */
var CHEAT_SECTIONS = [
{ key: "(encounter actions)", title: "Encounter Actions", tags: ["action", "encounter"], unit: "action" },
{ key: "(conditions)", title: "Conditions", tags: ["condition"], unit: "condition" }
];
var CHEAT_COVER = "(cover)"; /* key in S.cheat of the front and back cover */
var COVER_TITLE = "Adventurer’s Handbook";
/* The line of tags that ends a rules page's text in the search index. */
var CHEAT_TAG_LINE = /\n[ \t]*keyword(?: [a-z0-9_-]+)+[ \t]*(?:\n|$)/;
/* "Execution: Double Action" written as a field: name, two colons, value. */
var CHEAT_FIELD = /^([A-Za-z ]+):{2}[ \t]*(.*)$/;
/* "Success: The target drops Prone." */
var CHEAT_OUTCOME = /^([A-Z][A-Za-z -]{1,24}):\s+(\S.*)$/;
var CHEAT_PLACEHOLDER = /^(x|yes|TBD|todo|Explanation\.?)$/i;
/* A rules page as an entry: {name, meta, blocks}. An action's kind, cost and target (its first
line and its fields) become the details beside its name. picked: the page is an option the
player picked (a metamagic option or rune): its first line, which only says what kind of page
it is ("Greater Metamagic", "1st Level Rune"), is left out, its Effect or Description field is
its text, and its Type field is left out. A table is read from the rules page (see tableBlock),
else the entry points to the rules for it. */
function rulesEntry(e, picked) {
var meta = [],
blocks = [],
tableIndex = 0,
text = e.text().split(CHEAT_TAG_LINE)[0];
if (picked) {
/* the line of the page's tags ("martial_technique 2nd offensive control") ends its text */
var lines = text.split("\n"),
end = lines.length;
for (var k = lines.length - 1; k > 0; k--) {
var words = lines[k].trim().split(/\s+/);
if (
words[0] &&
words.every(function (w) {
return e.has(w);
})
) {
end = k;
break;
}
}
text = lines.slice(0, end).join("\n");
}
textParts(text, false).forEach(function (part, partIndex) {
if (part.kind === "table") {
blocks.push(tableBlock(e.slug, tableIndex++) || { type: "p", text: "See the table in the rules." });
return;
}
var lines = [];
part.lines.forEach(function (line, lineIndex) {
var f = CHEAT_FIELD.exec(line);
if (f && /^(Description|Effect)$/i.test(f[1])) line = f[2];
else if (f) {
if (f[2] && !(picked && /^Type$/i.test(f[1])))
meta.push(/^(Execution|Action)$/i.test(f[1]) ? f[2] : f[1] + ": " + f[2]);
return;
} else if (!partIndex && !lineIndex && picked && !/[.!?]$/.test(line)) {
return;
} else if (!partIndex && !lineIndex && /^[A-Z][a-z]+ Action$/.test(line)) {
meta.unshift(line.replace(/ Action$/, ""));
return;
} else if (CHEAT_EMBED.test(line)) {
var embed = embedBlock(line);
if (embed) blocks.push(embed);
return;
}
if (line && !CHEAT_PLACEHOLDER.test(line)) lines.push(line);
});
if (part.kind === "list" && lines.length) blocks.push({ type: "list", items: lines });
else
lines.forEach(function (line) {
var outcome = CHEAT_OUTCOME.exec(line),
label = CHEAT_LABEL.exec(line);
blocks.push(
outcome
? { type: "p", label: outcome[1], sep: ":", text: outcome[2] }
: label
? { type: "p", label: label[1], text: line.slice(label[0].length) }
: { type: "p", text: line }
);
});
});
return { name: e.title, meta: meta.join("  ·  "), blocks: blocks };
}
/* The entries of a section in the order of their names; pages without any text yet are left
out. The rules do not change while the page is open, so each section is read once. */
var sectionEntryCache = {};
function sectionEntries(sec) {
if (!sectionEntryCache[sec.key])
sectionEntryCache[sec.key] = Object.keys(D.bySlug)
.map(function (slug) {
return D.bySlug[slug];
})
.filter(function (e) {
return (
!/template/i.test(e.title) &&
D.byTitle[e.title.toLowerCase()] === e &&
sec.tags.every(function (tag) {
return e.has(tag);
})
);
})
.sort(compareTitles)
.map(rulesEntry)
.filter(function (entry) {
return entry.blocks.length > 0;
});
return sectionEntryCache[sec.key];
}
/* The sections the sheet offers, each ticked unless the player unticked it. */
function cheatSections() {
return CHEAT_SECTIONS.map(function (sec) {
return {
key: sec.key,
title: sec.title,
unit: sec.unit,
entries: sectionEntries(sec),
on: S.cheat[sec.key] !== false
};
}).filter(function (sec) {
return sec.entries.length > 0;
});
}
/* The character's name as on a book's cover: initials, then the last word in capitals
("Iron Magus" is "I. MAGUS"); a name of one word is that word. */
function coverName(name) {
var words = name
.trim()
.split(/\s+/)
.filter(function (word) {
return /[A-Za-zÀ-ɏ]/.test(word);
});
if (!words.length) return "";
return words
.slice(0, -1)
.map(function (word) {
return /[A-Za-zÀ-ɏ]/.exec(word)[0].toUpperCase() + ".";
})
.concat([words[words.length - 1].toUpperCase()])
.join(" ");
}
/* One ticked talent as it is printed: name (with its copy count), tree, then its rules text.
card is an entry of cheatTalents(). */
function cheatTalentEntry(card) {
var copies = card.takenCopies.length;
return {
name: card.t.title + (copies > 1 ? " ×" + copies : ""),
meta: [treeOf(card.t), copies > 1 ? "taken " + copies + " times" : ""].filter(Boolean).join("  ·  "),
blocks: card.blocks
};
}
/* The cheat sheet as data for the PDF writer: title lines, one entry per ticked talent, the
ticked rules sections, and the cover's texts when the cover is ticked. */
function cheatDoc() {
var primary = anc(S.primary);
return {
cover: S.cheat[CHEAT_COVER] !== false ? { title: COVER_TITLE, name: coverName(S.name) } : null,
sections: cheatSections()
.filter(function (sec) {
return sec.on;
})
.map(function (sec) {
return { title: sec.title, entries: sec.entries };
}),
title: S.name.trim() || UNNAMED,
subtitle: [
[
"Level " + lvl(),
primary ? primary.title : "",
S.extra ? S.extra : "",
S.player.trim() ? "Player: " + S.player.trim() : ""
]
.filter(Boolean)
.join("  ·  "),
cheatPools().join("  ·  ")
],
footer: S.name.trim(),
fileName: cheatFileName(),
talents: cheatTalents()
.filter(function (card) {
return card.on;
})
.map(cheatTalentEntry)
};
}
/* The pools a player spends from during play, beside the techniques that cost them: "Hit Points
27", "Stamina 12" */
function cheatPools() {
var st = stats();
return ["Hit Points " + st.hp].concat(st.resourceMax.Stamina != null ? ["Stamina " + st.resourceMax.Stamina] : []);
}
function cheatFileName() {
return zipBase() + "_cheat_sheet.pdf";
}
/* How to print, depending on how many A5 pages the sheet fills. */
function printAdvice(doc) {
var pages = cheatPageCount(doc);
if (pages === 1)
return "To print: it fits on one A5 page. Print it on A4 and cut or fold it in half (the right half is blank).";
if (pages === 2) return "To print: it fits on one side of A4. Print it single-sided and fold it in the middle.";
var booklet = sheetPageCount(pages);
return (
"To print: it is a " +
booklet +
"-page booklet on " +
plural(booklet / 4, "sheet") +
" of A4. Print it double-sided (flip on short edge) and fold it in the middle."
);
}
/* One tick box of the panel; key is its key in S.cheat. */
function cheatBoxHtml(key, label, on, note) {
return (
'<label class="lcc-cheatitem"><input type="checkbox" data-cheat="' +
esc(key) +
'"' +
(on ? " checked" : "") +
"><span>" +
esc(label) +
(note ? ' <span class="lcc-muted">' + esc(note) + "</span>" : "") +
"</span></label>"
);
}
/* The panel: what the sheet is, then its four parts as one list in the order they are printed
(cover, the talents, whose own tick boxes are folded away, the two rules sections), then the two
buttons: the sheet to print and the same content in reading order for a screen. On a phone the
screen button and its sentence come first (by style: see 12-save.css). */
function cheatHtml() {
var owned = ownedTalentTitles().length,
list = cheatTalents(),
sections = cheatSections(),
doc = cheatDoc(),
n = doc.talents.length,
talentsNote = !owned
? "No talents picked yet, so the sheet has none."
: !list.length
? "Everything your talents do so far is already in your stats, so the sheet lists none of them."
: "";
return (
'<h4>Cheat Sheet</h4><p class="lcc-hint">A booklet for the table: your talents’ rules, then the rules everyone looks up.</p>' +
'<div class="lcc-cheatlist lcc-cheatparts">' +
cheatBoxHtml(CHEAT_COVER, "Cover", !!doc.cover, "front and back, with the character’s name") +
(talentsNote
? '<p class="lcc-hint lcc-cheatnote">' + talentsNote + "</p>"
: '<details class="lcc-cheatpick"><summary class="lcc-cheatitem"><span class="lcc-cheatcaret" aria-hidden="true"></span><span>Talents <span class="lcc-muted">' +
n +
" of " +
list.length +
" ticked</span></span></summary>" +
'<p class="lcc-hint">Talents that are already counted in your stats, spells or techniques are not listed. Untick a talent to leave it off the sheet.</p><div class="lcc-cheatlist">' +
list
.map(function (c) {
return cheatBoxHtml(c.t.title, c.t.title, c.on, "");
})
.join("") +
"</div></details>") +
sections
.map(function (sec, i) {
return cheatBoxHtml(
sec.key,
sec.title,
sec.on,
plural(sec.entries.length, sec.unit) + (i < sections.length - 1 ? ", after your talents" : ", at the end")
);
})
.join("") +
"</div>" +
'<div class="lcc-cheatbtns">' +
["print", "screen"]
.map(function (mode) {
return (
'<button type="button" class="lcc-toggle lcc-cheat-btn" data-act="openCheat" data-mode="' +
mode +
'"' +
(n || doc.sections.length ? "" : " disabled") +
">" +
(mode === "print" ? "Open to print (.pdf)" : "Open to read on a screen (.pdf)") +
"</button>"
);
})
.join("") +
"</div>" +
'<p class="lcc-hint lcc-cheatadvice">' +
(n || doc.sections.length
? '<span class="lcc-advprint">' +
printAdvice(doc) +
'</span> <span class="lcc-advscreen">To read on a screen: the same content as ' +
plural(cheatScreenPageCount(doc), "upright page") +
", in reading order.</span>"
: "Tick something to print.") +
"</p>"
);
}
function renderCheat() {
var el = document.getElementById("lcc-cheat");
if (!el) return;
var open = el.querySelector("details") && el.querySelector("details").open;
el.innerHTML = cheatHtml();
if (open && el.querySelector("details")) el.querySelector("details").open = true;
loadCheatTables();
}
/* Opens the PDF in a new tab: laid out to print and fold, or (the button with data-mode
"screen") its pages in reading order. The file name is written into the PDF as its title,
which browsers show on the tab. */
/* The PDF waits for any table still being fetched (usually none: they are fetched while the
panel is shown). */
function openCheat(button) {
var forPrint = button.getAttribute("data-mode") !== "screen";
cheatDoc();
loadCheatTables().then(function () {
var doc = cheatDoc();
if (!forPrint) doc.fileName = doc.fileName.replace(/\.pdf$/, "_pages.pdf");
openBlob(new Blob([buildCheatPdf(doc, forPrint)], { type: "application/pdf" }), doc.fileName);
});
}
/* Event handling. Part of App(root); shared state in app/01-main.js.
Every listener is delegated from root and attached once by attachEvents() (at the end of this file,
called from app/99-start.js), so the form's HTML can be rebuilt freely. A button says what it does
with data-act="<action>"; CLICK_ACTIONS maps each action to a function that receives the button. */
/* After a rule-relevant change: re-check the rules, recompute and redraw everything. */
/* S as it stood after the last commit, without the portrait (large, and never changed by the
rules check): what Undo goes back to when an edit makes the rules check remove talents (a lower
level drops copies over the limit). */
var lastGoodState = null;
/* The level before the last Level Up, for the Undo in its message */
var undoLevel = null;
/* Said once by the next commit (the rules were updated: app/20-updates.js) */
var updateNotice = "";
function snapshotWithoutPortrait() {
return JSON.stringify(S, function (k, v) {
return k === "portrait" ? undefined : v;
});
}
function commit() {
var before = lastGoodState;
enforce();
renderAll();
syncLevel();
lastGoodState = snapshotWithoutPortrait();
var notice = updateNotice;
updateNotice = "";
if (!fixLines().length) {
if (notice) toast(esc(notice));
return;
}
/* talents the new rules dropped cannot come back, so no Undo then */
var canUndo = before && fixRemoved() && !notice;
if (canUndo) undoState = before;
toast(
'<div class="lcc-fixes">' +
(notice ? '<div class="lcc-fixline">' + esc(notice) + "</div>" : "") +
fixHtml() +
"</div>" +
(canUndo ? '<button type="button" class="lcc-linkbtn" data-act="undoRemoval">Undo</button>' : ""),
TOAST_MS.long
);
}
function dataNum(el, name) {
return +el.getAttribute(name);
}
/* --- talents --- */
function addTalent(button) {
var t = T(button.getAttribute("data-title"));
if (t && !whyCannotAdd(t)) S.talents.push({ id: S.nextId++, title: t.title, choice: {} });
commit();
}
/* Removes one talent (or every copy of it); Undo restores the whole character as it was. */
function removeTalent(button, everyCopy) {
var id = dataNum(button, "data-id"),
gone = takenById(id);
if (!gone) return;
var copiesBefore = copiesOf(gone.title);
undoState = JSON.stringify(S);
S.talents = S.talents.filter(function (taken) {
return everyCopy ? taken.title !== gone.title : taken.id !== id;
});
var alsoRemoved = removedMessage(enforce());
renderAll();
var msg =
"Removed " +
(!everyCopy && copiesBefore > 1 ? "one copy of " : "") +
gone.title +
"." +
(alsoRemoved ? " " + alsoRemoved : "");
toast(esc(msg) + ' <button type="button" class="lcc-linkbtn" data-act="undoRemoval">Undo</button>');
}
/* The ×N stepper on a talent taken several times: + adds a copy, − removes one. */
function changeTalentCopies(button) {
if (button.getAttribute("data-delta") === "1") addTalent(button);
else removeTalent(button, false);
}
function undoTalentRemoval() {
if (!undoState) return;
var portrait = S.portrait;
S = JSON.parse(undoState);
if (S.portrait === undefined && portrait) S.portrait = portrait; /* a snapshot from commit() leaves it out */
undoState = null;
saveState(S);
commit();
hideToast();
}
function toggleTalentGroup(button) {
var group = button.getAttribute("data-group");
S.ui.closedGroups[group] = !groupShut(group);
saveState(S);
renderBrowser();
var again = document.querySelector(
'#lcc-browser .lcc-tgh[data-group="' + group.replace(/"/g, '\\"') + '"]'
);
if (again) again.focus();
}
function setAllGroups(open) {
document.querySelectorAll("#lcc-browser .lcc-tgh").forEach(function (x) {
S.ui.closedGroups[x.getAttribute("data-group")] = !open;
});
}
function toggleAllGroups(button) {
setAllGroups(button.getAttribute("data-open") === "1");
saveState(S);
renderBrowser();
}
/* Expanding all trees also opens their groups, so the trees can be seen. */
function toggleAllTrees(button) {
var open = button.getAttribute("data-open") === "1";
if (open) {
setAllGroups(true);
renderBrowser();
}
document.querySelectorAll("#lcc-browser details.lcc-tgroup").forEach(function (d) {
S.ui.openTrees[d.getAttribute("data-tree")] = open;
});
saveState(S);
renderBrowser();
}
function toggleBrowse() {
S.ui.browse = !S.ui.browse;
if (S.ui.browse) S.ui.showLocked = true;
syncLocked();
saveState(S);
renderTalents();
}
function toggleLocked() {
S.ui.showLocked = !S.ui.showLocked;
syncLocked();
saveState(S);
renderBrowser();
}
function showIncreaseSources(button) {
var skill = button.getAttribute("data-key");
toast("<b>" + esc(skill) + "</b>: " + esc(incFrom(skill)) + ".", TOAST_MS.short);
}
/* --- attributes, ranks, picks --- */
function changePointBuy(button) {
var attr = button.getAttribute("data-attr");
S.pb[attr] = Math.max(
RULES.pbMin,
Math.min(RULES.pbMax, (S.pb[attr] || 0) + dataNum(button, "data-delta"))
);
commit();
}
function changeRank(button) {
var store = S[button.getAttribute("data-kind")],
key = button.getAttribute("data-key");
store[key] = Math.max(0, (store[key] || 0) + dataNum(button, "data-delta"));
if (!store[key]) delete store[key];
commit();
}
/* A spell/technique chip: toggles the item; data-replace names an item it swaps out when the list is full. */
function togglePick(button) {
var key = button.getAttribute("data-key"),
slug = button.getAttribute("data-slug"),
list =
button.getAttribute("data-kind") === "prep"
? (S.prepared[key] = S.prepared[key] || [])
: (S.picks[key] = S.picks[key] || { alt: 0, items: [] }).items,
replaced = button.getAttribute("data-replace");
if (replaced && list.indexOf(replaced) >= 0) list.splice(list.indexOf(replaced), 1);
var at = list.indexOf(slug);
if (at >= 0) list.splice(at, 1);
else list.push(slug);
commit();
}
/* --- equipment --- */
function changeQuantity(button) {
var slug = button.getAttribute("data-slug");
S.gear[slug] = Math.max(0, (S.gear[slug] || 0) + dataNum(button, "data-delta"));
if (!S.gear[slug]) delete S.gear[slug];
commit();
}
/* A premade pack is bought once: it adds its items to the gear, and removing it takes the same
items away again (app/04-gear-data.js). */
function buyPack(button) {
var pack = D.itemBySlug[button.getAttribute("data-slug")];
if (!pack || S.packs[pack.slug]) return;
addPackGear(pack, 1);
S.packs[pack.slug] = true;
commit();
}
function removePack(button) {
var pack = D.itemBySlug[button.getAttribute("data-slug")];
if (!pack || !S.packs[pack.slug]) return;
addPackGear(pack, -1);
delete S.packs[pack.slug];
commit();
}
/* --- backstory --- */
function addStoryItem(button) {
var key = button.getAttribute("data-key");
S.story[key].push("");
saveState(S);
renderStory(true);
var boxes = document.querySelectorAll('#lcc-story-body textarea[data-storylist="' + key + '"]');
if (boxes.length) boxes[boxes.length - 1].focus();
}
/* The last box of a list is cleared instead of removed. */
function removeStoryItem(button) {
var key = button.getAttribute("data-key"),
i = dataNum(button, "data-index"),
list = S.story[key],
clearOnly = list.length <= 1,
gone = clearOnly ? list[i] : list.splice(i, 1)[0];
if (clearOnly) list[i] = "";
saveState(S);
renderStory(true);
storyUndo = gone;
if (String(gone || "").trim())
toast(
(clearOnly ? "Cleared " : "Removed ") +
esc(storyField(key).noun) +
" " +
(i + 1) +
'. <button type="button" class="lcc-linkbtn" data-act="undoStoryItem" data-key="' +
key +
'" data-index="' +
i +
'">Undo</button>'
);
}
function undoStoryItem(button) {
var list = S.story[button.getAttribute("data-key")],
i = dataNum(button, "data-index");
if (list[i] === "" && list.length <= 1) list[i] = storyUndo || "";
else list.splice(i, 0, storyUndo || "");
storyUndo = null;
saveState(S);
renderStory(true);
hideToast();
}
function redrawNpcs() {
saveState(S);
renderStory(true);
renderCheck();
renderNav();
}
function addNpc() {
S.npcs.push({});
npcUndo = null;
redrawNpcs();
var names = document.querySelectorAll("#lcc-npcs input[data-field=name]");
if (names.length) names[names.length - 1].focus();
}
function removeNpc(button) {
var i = dataNum(button, "data-index");
if (S.npcs.length <= 1) return;
npcUndo = { i: i, row: S.npcs.splice(i, 1)[0] };
redrawNpcs();
toast(
"Removed " +
esc(String((npcUndo.row && npcUndo.row.name) || "").trim() || "a row") +
'. <button type="button" class="lcc-linkbtn" data-act="undoNpcRemoval">Undo</button>'
);
}
function undoNpcRemoval() {
if (!npcUndo) return;
S.npcs.splice(npcUndo.i, 0, npcUndo.row);
npcUndo = null;
redrawNpcs();
hideToast();
}
/* Removing a picture is one tap on a small button, so it can be undone. */
function pictureRemoved(undo) {
picUndo = undo;
saveState(S);
renderStory(true);
toast('Picture removed. <button type="button" class="lcc-linkbtn" data-act="undoPictureRemoval">Undo</button>');
}
function removeNpcPicture(button) {
var row = S.npcs[dataNum(button, "data-index")];
if (!row || !row.pic) return;
var pic = row.pic;
row.pic = "";
pictureRemoved({ npc: row, pic: pic });
}
function removePortrait() {
var pic = S.portrait;
S.portrait = "";
pictureRemoved({ pic: pic });
}
function undoPictureRemoval() {
if (!picUndo) return;
if (!picUndo.npc) S.portrait = picUndo.pic;
else if (S.npcs.indexOf(picUndo.npc) >= 0) picUndo.npc.pic = picUndo.pic;
picUndo = null;
saveState(S);
renderStory(true);
hideToast();
}
/* --- Backstory rich text boxes ---
The boxes are edited by the browser itself (contenteditable), and formatting goes through the
browser's own editing commands, so undo and redo keep working. What the browser builds is read
back as Markdown after every change (richToMd) and tidied when the box is left. */
function richBoxOf(el) {
return el && el.closest ? el.closest("[data-story]") : null;
}
/* Which block the cursor is in: "h1" to "h6", "ul", "ol", or "" for a plain line. */
function richBlockKind() {
if (document.queryCommandState("insertUnorderedList")) return "ul";
if (document.queryCommandState("insertOrderedList")) return "ol";
var tag = String(document.queryCommandValue("formatBlock") || "").toLowerCase();
return /^h[1-6]$/.test(tag) ? tag : "";
}
function richPlainLine() {
var kind = richBlockKind();
if (kind === "ul") document.execCommand("insertUnorderedList");
else if (kind === "ol") document.execCommand("insertOrderedList");
else if (kind) document.execCommand("formatBlock", false, "div");
}
function richInTitle() {
return richBlockKind().charAt(0) === "h";
}
/* What each formatting button does to the selection, and whether it is on there. A title is bold
as a whole, so Bold does nothing in one. */
var RICH_COMMANDS = {
bold: {
run: function () {
if (!richInTitle()) document.execCommand("bold");
},
on: function () {
return !richInTitle() && document.queryCommandState("bold");
}
},
italic: {
run: function () {
document.execCommand("italic");
},
on: function () {
return document.queryCommandState("italic");
}
},
list: {
run: function () {
if (richBlockKind() !== "ul") richPlainLine();
document.execCommand("insertUnorderedList");
},
on: function () {
return richBlockKind() === "ul";
}
},
/* a title is one level below the story note's own section titles */
title: {
run: function () {
var isTitle = richInTitle();
richPlainLine();
if (!isTitle) document.execCommand("formatBlock", false, "h4");
},
on: richInTitle
}
};
/* Shows on the buttons of a box which formats apply where the cursor is. */
function refreshFormatBar(box, off) {
var here = !off && document.activeElement === box;
Array.prototype.forEach.call(box.parentNode.querySelectorAll(".lcc-fmtbtn"), function (button) {
var on = here && RICH_COMMANDS[button.getAttribute("data-format")].on();
button.setAttribute("aria-pressed", on ? "true" : "false");
});
}
function richCommand(box, format) {
if (document.activeElement !== box) box.focus();
RICH_COMMANDS[format].run();
saveStoryBox(box);
refreshFormatBar(box);
}
function formatText(button) {
var box = root.querySelector("[data-story='" + button.getAttribute("data-key") + "']");
if (box) richCommand(box, button.getAttribute("data-format"));
}
function richSelect(node, from, to) {
var range = document.createRange(),
selection = window.getSelection();
range.setStart(node, from);
range.setEnd(node, to);
selection.removeAllRanges();
selection.addRange(range);
}
/* Marks typed by hand turn into formatting at once: "- ", "1. " or title marks and a space at
the start of a plain line, and a pair of stars around words. Returns true when it changed the
box. (Marks that arrive in another way, such as pasted text, turn when the box is left.) */
function richAutoFormat(box, typed) {
var selection = window.getSelection(),
node = selection && selection.isCollapsed ? selection.anchorNode : null;
if (!node || node.nodeType !== 3 || !box.contains(node)) return false;
var at = selection.anchorOffset,
before = node.nodeValue.slice(0, at).replace(/ /g, " "),
lineStart = /^(?:([-*+])|(\d+)[.)]|(\x23{1,6})) $/.exec(before),
pair = /(\*{1,3})([^*\s](?:[^*]*[^*\s])?)\1$/.exec(before),
plainLine = !node.previousSibling && (node.parentNode === box || (node.parentNode.parentNode === box && node.parentNode.tagName === "DIV"));
if (typed === " " && lineStart && plainLine) {
richSelect(node, 0, at);
document.execCommand("delete");
if (lineStart[3]) document.execCommand("formatBlock", false, "h" + lineStart[3].length);
else document.execCommand(lineStart[2] ? "insertOrderedList" : "insertUnorderedList");
return true;
}
if (typed !== "*" || !pair || before.charAt(pair.index - 1) === "*") return false;
var marks = pair[1].length,
wanted = (marks !== 1 ? ["bold"] : []).concat(marks !== 2 ? ["italic"] : []);
richSelect(node, pair.index, at);
document.execCommand("insertText", false, pair[2]);
selection = window.getSelection();
node = selection.anchorNode;
at = selection.anchorOffset;
if (!node || node.nodeType !== 3 || at < pair[2].length) return true;
richSelect(node, at - pair[2].length, at);
wanted = wanted.filter(function (command) {
return !RICH_COMMANDS[command].on() && !(command === "bold" && richInTitle());
});
wanted.forEach(function (command) {
document.execCommand(command);
});
/* what is typed next is not part of the marked words */
window.getSelection().collapseToEnd();
wanted.forEach(function (command) {
if (document.queryCommandState(command)) document.execCommand(command);
});
return true;
}
/* Ctrl+B and Ctrl+I (Cmd on a Mac) in a text box. Underline has no Markdown, so Ctrl+U does nothing. */
var RICH_KEYS = { b: "bold", i: "italic", u: "" };
function onKeyDown(ev) {
var box = richBoxOf(ev.target),
key = String(ev.key || "").toLowerCase();
if (!box || !(ev.ctrlKey || ev.metaKey) || ev.altKey || ev.shiftKey || !(key in RICH_KEYS)) return;
ev.preventDefault();
if (RICH_KEYS[key]) richCommand(box, RICH_KEYS[key]);
}
/* Pasted text comes in as plain text, so no fonts, colours or sizes from elsewhere get in. */
function onPaste(ev) {
var box = richBoxOf(ev.target),
clip = ev.clipboardData || window.clipboardData;
if (!box || !clip) return;
ev.preventDefault();
document.execCommand("insertText", false, String(clip.getData("text") || "").replace(/\r\n?/g, "\n"));
}
/* Formats that Markdown cannot keep (underline, colours, alignment), which some phones and
browser menus offer on any editable text, are not applied. */
function onBeforeInput(ev) {
var format = /^format(.*)$/.exec(ev.inputType || "");
if (format && richBoxOf(ev.target) && format[1] !== "Bold" && format[1] !== "Italic") ev.preventDefault();
}
/* A formatting button must not take the cursor out of its text box. */
function onMouseDown(ev) {
if (ev.target.closest && ev.target.closest(".lcc-fmtbtn")) ev.preventDefault();
}
function onFocusIn(ev) {
var box = richBoxOf(ev.target);
if (!box) return;
/* a new line is a block of its own in every browser, and formats are tags, not styles */
document.execCommand("defaultParagraphSeparator", false, "div");
document.execCommand("styleWithCSS", false, false);
refreshFormatBar(box);
}
/* Leaving a box (not for its own buttons) redraws it from its Markdown, so that it shows exactly
what was saved: marks that were pasted or typed in pieces become formatting here. */
function onFocusOut(ev) {
var box = richBoxOf(ev.target);
if (!box || (ev.relatedTarget && box.parentNode.contains(ev.relatedTarget))) return;
var html = mdToRichHtml(saveStoryBox(box));
if (box.innerHTML !== html) box.innerHTML = html;
refreshFormatBar(box, true);
}
function onSelectionMove(ev) {
var box = richBoxOf(ev.target);
if (box) refreshFormatBar(box);
}
/* --- loading a saved zip --- */
function undoLoad() {
if (!stateBeforeLoad) return;
S = JSON.parse(stateBeforeLoad);
stateBeforeLoad = null;
saveState(S);
setLoadBox("idle");
rebuildForm();
toast("Your previous character is back.", TOAST_MS.short);
}
function cancelLoad() {
setLoadBox("idle");
drawLoadBox();
}
/* --- navigation and page --- */
function toggleNavMenu() {
S.ui.navOpen = !S.ui.navOpen;
renderNav();
}
function goToStep(button) {
var step = button.getAttribute("data-to");
if (S.ui.navOpen) {
S.ui.navOpen = false;
renderNav();
}
var target = document.getElementById("lcc-" + step);
if (!target) return;
/* a row that names one field (the optional backstory reminders) goes straight to it */
var focus = button.getAttribute("data-focus"),
field = focus && target.querySelector(focus);
if (field) {
field.scrollIntoView({ behavior: "smooth", block: "center" });
field.focus({ preventScroll: true });
return;
}
target.scrollIntoView({ behavior: "smooth", block: "start" });
var firstControl = target.querySelector("input,select,button:not(:disabled)");
if (firstControl && step === "who") firstControl.focus();
}
/* Reset asks for a second click within 4 seconds before clearing the character. */
function resetCharacter(button) {
if (button.getAttribute("data-armed")) {
S = freshState();
saveState(S);
rebuildForm();
return;
}
button.setAttribute("data-armed", "1");
button.textContent = "Click again to clear everything";
setTimeout(function () {
button.removeAttribute("data-armed");
button.textContent = "Reset";
}, 4000);
}
/* After Reset or loading a character: rebuild the whole form from S. */
function rebuildForm() {
skeleton();
commit();
}
/* What each data-act button does. The comment after an action lists the other data attributes its
handler reads from the button; the code that builds the button must set exactly those. */
var CLICK_ACTIONS = {
/* talents */
add: addTalent /* data-title */,
remove: function (b) {
removeTalent(b, false);
} /* data-id */,
removeAll: function (b) {
removeTalent(b, true);
} /* data-id */,
talentCopies: changeTalentCopies /* data-delta, then data-title (add) or data-id (remove) */,
undoRemoval: undoTalentRemoval,
toggleGroup: toggleTalentGroup /* data-group */,
toggleAllGroups: toggleAllGroups /* data-open */,
toggleAllTrees: toggleAllTrees /* data-open */,
toggleBrowse: toggleBrowse,
toggleLocked: toggleLocked,
showIncrease: showIncreaseSources /* data-key */,
/* attributes, ranks, picks */
pointBuy: changePointBuy /* data-attr, data-delta */,
rank: changeRank /* data-delta, data-key, data-kind */,
togglePick: togglePick /* data-key, data-kind, data-replace, data-slug */,
/* equipment */
quantity: changeQuantity /* data-delta, data-slug */,
buyPack: buyPack /* data-slug */,
removePack: removePack /* data-slug */,
/* backstory */
addStoryItem: addStoryItem /* data-key */,
removeStoryItem: removeStoryItem /* data-index, data-key */,
undoStoryItem: undoStoryItem /* data-index, data-key */,
addNpc: addNpc,
removeNpc: removeNpc /* data-index */,
undoNpcRemoval: undoNpcRemoval,
undoPictureRemoval: undoPictureRemoval,
removeNpcPicture: removeNpcPicture /* data-index */,
formatText: formatText /* data-key, data-format */,
removePortrait: removePortrait,
/* loading, saving */
loadZip: applyLoad,
undoLoad: undoLoad,
cancelLoad: cancelLoad,
export: doExport,
openCheat: openCheat,
/* page */
closeToast: hideToast,
toggleNavMenu: toggleNavMenu,
goto: goToStep /* data-to, data-focus (optional) */,
reset: resetCharacter /* data-armed */,
levelUp: levelUp,
undoLevelUp: undoLevelUp
};
/* The level select and the Level Up button (off at the highest level) as S has them */
function syncLevel() {
var sel = document.getElementById("lcc-f-level"),
up = root.querySelector(".lcc-levelup"),
top = lvl() >= RULES.maxLevel;
if (sel && sel.value !== String(lvl())) sel.value = String(lvl());
if (!up) return;
up.disabled = top;
up.textContent = top ? "Max level" : "Level Up";
up.title = top
? "Level " + RULES.maxLevel + " is the highest level"
: "Go to level " + (lvl() + 1) + " (+" + (totalLp(lvl() + 1) - totalLp()) + " LP)";
}
/* Undo in the Level Up message: only the level goes back; talents taken at the new level are then
checked by the rules as usual (with their own message and Undo); the level before is undoLevel */
function undoLevelUp() {
if (undoLevel == null) return;
S.level = undoLevel;
undoLevel = null;
hideToast();
commit();
}
/* Level Up: one level more, with its LP. Talents taken before keep the attribute values they were
worked out from (see stampCopies); new copies use the current ones. */
function levelUp() {
var from = lvl();
if (from >= RULES.maxLevel) return;
S.level = from + 1;
commit();
undoLevel = from;
if (lvl() >= RULES.maxLevel) document.getElementById("lcc-f-level").focus();
/* the talents whose copies now keep the attribute values they were worked out from */
var kept = uniq(
S.talents
.filter(function (taken) {
return frozenCopy(taken) && taken.at.attrs && Object.keys(taken.at.attrs).length;
})
.map(function (taken) {
return taken.title;
})
),
names =
kept.length > 3
? kept.slice(0, 3).join(", ") + " and others"
: kept.length > 1
? kept.slice(0, -1).join(", ") + " and " + kept[kept.length - 1]
: kept[0];
toast(
esc(
"Level " +
lvl() +
": +" +
(totalLp() - totalLp(from)) +
" LP. You have " +
(totalLp() - C.lpSpent) +
" LP to spend." +
(lvl() >= RULES.maxLevel ? " That is the highest level." : "") +
(kept.length
? " " + names + " you already have " + (kept.length > 1 ? "keep their" : "keeps its") + " amounts if you change attributes now."
: "")
) + ' <button type="button" class="lcc-linkbtn" data-act="undoLevelUp">Undo</button>',
kept.length ? TOAST_MS.long : undefined
);
}
function onClick(ev) {
var button = ev.target.closest("[data-act]");
if (!button || button.disabled) return;
var action = CLICK_ACTIONS[button.getAttribute("data-act")];
if (action) action(button);
}
/* --- changes (selects, checkboxes, file inputs) --- */
/* After a redraw, focus the control that was changed again, so the keyboard keeps its place */
function refocus(attr, value) {
var all = root.querySelectorAll("[" + attr + "]");
for (var i = 0; i < all.length; i++)
if (all[i].getAttribute(attr) === value) return all[i].focus();
}
function setTalentChoice(el, key) {
var taken = takenById(el.getAttribute("data-id"));
if (!taken) return;
if (key === "skills") {
taken.choice.skills = taken.choice.skills || [];
taken.choice.skills[dataNum(el, "data-index")] = el.value;
} else if (key === "mode") {
taken.choice.mode = el.value;
taken.choice.skills = [];
taken.choice.skill = "";
} else taken.choice[key] = el.value;
commit();
}
function addExpertiseRank(el) {
if (el.value && ranksSpent("expertise") < RULES.expRanks)
S.expertise[el.value] = (S.expertise[el.value] || 0) + 1;
commit();
}
function firstFile(el) {
return el.files && el.files[0];
}
/* [attribute, handler(element, attribute value)]; the first attribute the element has wins. */
var CHANGE_HANDLERS = [
[
"data-cheat",
function (el, title) {
S.cheat[title] = el.checked;
saveState(S);
renderCheat();
refocus("data-cheat", title);
}
],
[
"data-set",
function (el, key) {
S[key] = el.value;
if (key === "saName") S.sa = {};
if (key === "primary" && S.extra === el.value) S.extra = "";
commit();
}
],
[
"data-flag",
function (el, key) {
S[key] = el.checked;
commit();
refocus("data-flag", key);
}
],
[
"data-sa",
function (el, attr) {
S.sa[attr] = el.value;
commit();
}
],
["data-addexp", addExpertiseRank],
["data-choice", setTalentChoice],
[
"data-alt",
function (el, key) {
S.picks[key] = { alt: +el.value, items: [] };
commit();
}
],
[
"data-npcpic",
function (el, i) {
loadNpcPic(firstFile(el), +i);
}
],
[
"data-portrait",
function (el) {
loadPortrait(firstFile(el));
}
],
[
"data-loadzip",
function (el) {
startLoad(firstFile(el));
el.value = "";
}
]
];
function onChange(ev) {
var el = ev.target;
for (var i = 0; i < CHANGE_HANDLERS.length; i++)
if (el.hasAttribute(CHANGE_HANDLERS[i][0]))
return CHANGE_HANDLERS[i][1](el, el.getAttribute(CHANGE_HANDLERS[i][0]));
}
/* --- typing --- */
function typeCharacterField(el, key) {
S[key] = el.value;
saveState(S);
C = compute();
renderCheck();
if (key === "name")
Array.prototype.forEach.call(root.querySelectorAll("[data-namehint]"), function (p) {
p.textContent = nameHint(p.getAttribute("data-namehint"));
});
}
/* NPC fields save at once; the section is redrawn a moment after typing stops. */
function typeNpcField(el, i) {
var rows = S.npcs,
row = (rows[+i] = rows[+i] || {});
row[el.getAttribute("data-field")] = el.value;
saveState(S);
var card = el.closest(".lcc-npcc");
if (card) {
card.classList.toggle("blank", isBlankNpc(row) && +i === 0 && rows.length === 1);
card.classList.toggle("nostance", npcNeedsStance(row));
}
clearTimeout(npcTimer);
npcTimer = setTimeout(function () {
renderStory();
renderCheck();
renderNav();
}, 250);
}
function searchLater(redraw) {
clearTimeout(searchTimer);
searchTimer = setTimeout(function () {
saveState(S);
redraw();
}, 150);
}
/* Backstory text boxes save at once, as Markdown, and refresh the reminders on Save Character; the
box being typed in is never redrawn. Returns the Markdown. */
function saveStoryBox(box) {
var text = (S.story[box.getAttribute("data-story")] = richToMd(box));
saveState(S);
renderCheck();
return text;
}
/* formatting makes changes of its own, which arrive here as typing; they are saved once, at the end */
var richBusy = false;
function typeStoryField(box, key, ev) {
if (richBusy) return;
richBusy = true;
try {
if (ev.inputType === "insertText") richAutoFormat(box, ev.data);
/* an emptied box starts again as plain text, not as the title or list its first line was */
if (/^delete/.test(ev.inputType || "") && !box.textContent && richBlockKind()) richPlainLine();
} finally {
richBusy = false;
}
saveStoryBox(box);
refreshFormatBar(box);
}
function typeStoryListItem(el, key) {
S.story[key][dataNum(el, "data-index")] = el.value;
saveState(S);
renderCheck();
}
function typeQuickFact(el, key) {
S.story.facts[key] = el.value;
saveState(S);
renderCheck();
}
/* Typing: the first attribute the field carries decides the handler, called with the field, that
attribute's value and the event. */
var INPUT_HANDLERS = [
["data-text", typeCharacterField],
["data-npc", typeNpcField],
["data-story", typeStoryField],
["data-storylist", typeStoryListItem],
["data-fact", typeQuickFact]
];
function onInput(ev) {
var el = ev.target;
if (el.tagName === "TEXTAREA") autoGrow(el);
if (el.id === "lcc-q") {
S.ui.q = el.value;
return searchLater(renderBrowser);
}
if (el.id === "lcc-shopq") {
S.ui.shopQ = el.value;
return searchLater(renderShop);
}
for (var i = 0; i < INPUT_HANDLERS.length; i++)
if (el.hasAttribute(INPUT_HANDLERS[i][0]))
return INPUT_HANDLERS[i][1](el, el.getAttribute(INPUT_HANDLERS[i][0]), ev);
}
/* --- open/close, drag and drop, links --- */
/* Remembers which shop categories and talent trees are open (not while searching). */
function onToggle(ev) {
var d = ev.target;
if (!FIELD_SIZING) setTimeout(growAll, 0);
if (!d.getAttribute) return;
var shopCat = d.getAttribute("data-shopcat"),
tree = d.getAttribute("data-tree");
if (shopCat && !S.ui.shopQ.trim()) {
S.ui.shopOpen[shopCat] = d.open;
saveState(S);
}
if (tree && !S.ui.q.trim()) {
S.ui.openTrees[tree] = d.open;
saveState(S);
}
}
/* The Load Character box and the portrait box accept dropped files. */
function dropTarget(ev) {
if (!ev.target.closest) return null;
return ev.target.closest("#lcc-load") || ev.target.closest(".lcc-dropzone");
}
function onDragOver(ev) {
var zone = dropTarget(ev);
if (!zone) return;
ev.preventDefault();
zone.classList.add("over");
}
function onDragLeave(ev) {
var zone = dropTarget(ev);
if (zone) zone.classList.remove("over");
}
function onDrop(ev) {
var zone = dropTarget(ev),
file = ev.dataTransfer && ev.dataTransfer.files && ev.dataTransfer.files[0];
/* a file dropped on a text box is not put into the text (a browser would add the picture) */
if (file && richBoxOf(ev.target)) return ev.preventDefault();
if (!zone) return;
ev.preventDefault();
zone.classList.remove("over");
if (zone.id === "lcc-load") startLoad(file);
else loadPortrait(file);
}
/* Rules links open in a new tab so the half-built character stays on screen. */
function openRulesLinkInNewTab(ev) {
var link = ev.target && ev.target.closest ? ev.target.closest("a.lcc-link") : null;
if (!link || ev.button !== 0 || ev.ctrlKey || ev.metaKey || ev.shiftKey || ev.altKey) return;
ev.preventDefault();
ev.stopPropagation();
var win = window.open(link.href, "_blank");
if (win) win.opener = null;
}
function attachEvents() {
root.addEventListener("click", openRulesLinkInNewTab, true);
root.addEventListener("click", onClick);
root.addEventListener("click", function () {
if (!FIELD_SIZING) setTimeout(growAll, 0);
});
root.addEventListener("change", onChange);
root.addEventListener("input", onInput);
root.addEventListener("keydown", onKeyDown);
root.addEventListener("paste", onPaste);
root.addEventListener("beforeinput", onBeforeInput);
root.addEventListener("mousedown", onMouseDown);
root.addEventListener("focusin", onFocusIn);
root.addEventListener("focusout", onFocusOut);
root.addEventListener("keyup", onSelectionMove);
root.addEventListener("mouseup", onSelectionMove);
root.addEventListener("toggle", onToggle, true);
root.addEventListener("dragover", onDragOver);
root.addEventListener("dragleave", onDragLeave);
root.addEventListener("drop", onDrop);
window.addEventListener("resize", growAll);
}
/* Keeping an open page up to date. Part of App(root); shared state in app/01-main.js.
Players keep the creator open for a long time, but the rules and the creator itself only load
when the page opens. So an open page asks the site every UPDATE_EVERY_MS, and whenever the player
comes back to the tab, whether either changed:
- the rules index (static/contentIndex.json): a request that the browser answers from its cache
when nothing changed (the 3 MB file only downloads when it did). New rules are read and the
form is redrawn with the same character, and a message says so (the rules check tells any
talent renamed or removed, as always);
- this page: when the published page holds a newer APP_VERSION, the page reloads by itself, at
once when the tab is hidden, else the next time the player comes back to it, never while they
type. The character is kept in the browser, so nothing is lost.
The site's server may take up to 10 minutes to hand out a file after it is published.
A page the site's router navigated away from stops checking (root no longer in the document). */
var lastUpdateCheck = 0,
updateTimer = null,
reloadPending = false,
checkingUpdates = false;
function startUpdateWatch() {
updateTimer = setInterval(checkForUpdates, UPDATE_EVERY_MS);
document.addEventListener("visibilitychange", onReturnToPage);
window.addEventListener("focus", onReturnToPage);
lastUpdateCheck = Date.now();
}
function stopUpdateWatch() {
clearInterval(updateTimer);
document.removeEventListener("visibilitychange", onReturnToPage);
window.removeEventListener("focus", onReturnToPage);
}
function onReturnToPage() {
if (document.hidden) return;
if (reloadPending && !playerIsTyping()) return location.reload();
if (Date.now() - lastUpdateCheck >= UPDATE_MIN_GAP_MS) checkForUpdates();
}
/* A text field, a select or a written section of the form has the focus */
function playerIsTyping() {
var a = document.activeElement;
return !!(a && root.contains(a) && (/^(INPUT|TEXTAREA|SELECT)$/.test(a.tagName) || a.isContentEditable));
}
function checkForUpdates() {
if (!root.isConnected) return stopUpdateWatch();
if (checkingUpdates || exporting) return;
checkingUpdates = true;
lastUpdateCheck = Date.now();
checkPage()
.then(function (reloading) {
return reloading ? null : checkRules();
})
.catch(function () {
/* offline or the site is busy: try again next time */
})
.then(function () {
checkingUpdates = false;
});
}
/* The published page: reload when it holds a newer creator. Resolves true when a reload is due. */
var pageTag = "";
function checkPage() {
var url = location.href.split("#")[0];
return fetch(url, { cache: "no-cache" }).then(function (r) {
if (!r.ok) return false;
var tag = responseTag(r);
if (tag === pageTag) return false;
return r.text().then(function (html) {
pageTag = tag;
var m = /APP_VERSION = &quot;([\d.]+)&quot;|APP_VERSION = "([\d.]+)"/.exec(html);
if (!m || !newerVersion(m[1] || m[2], APP_VERSION)) return false;
reloadPending = true;
if (document.hidden || !document.hasFocus()) location.reload();
return true;
});
});
}
/* "1.30" is newer than "1.29" and than "1.3" */
function newerVersion(a, b) {
var x = String(a).split("."),
y = String(b).split(".");
for (var i = 0; i < Math.max(x.length, y.length); i++) {
var p = +(x[i] || 0),
q = +(y[i] || 0);
if (p !== q) return p > q;
}
return false;
}
/* The rules index: read it again when it changed, then redraw with the same character. */
function checkRules() {
return fetch(indexUrl(), { cache: "no-cache" }).then(function (r) {
if (!r.ok) return;
var tag = responseTag(r);
if (!INDEX_TAG || tag === INDEX_TAG) return;
return r.json().then(function (idx) {
var next = buildData(idx);
if (!next.talents.length) return;
INDEX_TAG = tag;
if (playerIsTyping()) return waitThenApply(next);
applyNewRules(next);
});
});
}
/* New rules that arrived while the player typed: put in once they leave the field */
var waitingRules = null;
function waitThenApply(next) {
waitingRules = next;
root.addEventListener("focusout", function applyLater() {
setTimeout(function () {
if (!waitingRules || playerIsTyping()) return;
root.removeEventListener("focusout", applyLater);
var rules = waitingRules;
waitingRules = null;
applyNewRules(rules);
}, 0);
});
}
function applyNewRules(next) {
var y = window.scrollY;
D = next;
clampPb();
updateNotice = "The rules on the site were updated; the creator now uses them.";
rebuildForm();
window.scrollTo(0, y);
refinePointBuyFromPage();
}
/* Start-up: runs last, after every table and function of App is defined. Loads the rules from the
site index, then draws the form. Part of App(root); shared state in app/01-main.js. */
setLoadBox("idle");
root.innerHTML =
'<div class="lcc-card"><h3>Character Creator</h3><p class="lcc-muted">Loading the rules from this site…</p></div>';
loadIndex()
.then(function (idx) {
D = buildData(idx);
if (!D.talents.length) throw new Error("No talents found in the site index.");
clampPb();
attachEvents();
skeleton();
commit();
refinePointBuyFromPage();
startUpdateWatch();
})
.catch(function (err) {
if (window.console) console.error(err);
root.innerHTML =
'<div class="lcc-card"><h3>Character Creator</h3><p class="lcc-bad">Could not load the rules: ' +
esc(err && err.message) +
"</p></div>";
});
/* The search index flattens tables, so the point-buy cost table read from it can be incomplete.
The Point Buy page itself has the real table: fetch it after the form is up, and redraw if it differs. */
function refinePointBuyFromPage() {
var entry = D.byTitle["point buy"];
if (!entry || !window.fetch || !window.DOMParser) return;
fetch(href(entry.slug))
.then(function (r) {
return r.ok ? r.text() : "";
})
.then(function (html) {
var table = html && costTableFromHtml(html);
if (table && JSON.stringify(table) !== JSON.stringify(RULES.pbCost)) {
setCostTable(table);
clampPb();
renderAll();
}
})
.catch(function () {});
}
}
function boot() {
var root = document.getElementById(ROOT_ID);
if (!root || root.getAttribute("data-lcc-ready")) return;
root.setAttribute("data-lcc-ready", "1");
App(root);
}
if (!window.__legendsCreatorNav) {
window.__legendsCreatorNav = true;
document.addEventListener("nav", boot);
}
if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", boot);
else boot();
})();
</script>
