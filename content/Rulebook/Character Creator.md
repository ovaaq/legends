---
publish: true
title: Character Creator
---

Use this form to create your character. See [[2 Character Creation|Character Creation]] for detailed guidance.

<div id="lcc-app"><p><em>Loading the character creator… If nothing appears, reload the page. (Inside Obsidian you only see this note’s source; the form runs on the published site.)</em></p></div>

<style>
#lcc-app{--lcc-muted:color-mix(in srgb,var(--darkgray) 80%,var(--light));--lcc-ok:#2e6b34;--lcc-bad:#a3231b;--lcc-warn:#8a5a00;--lcc-line:color-mix(in srgb,var(--darkgray) 14%,transparent);--lcc-soft:color-mix(in srgb,var(--secondary) 6%,var(--light));--lcc-r:10px;font-size:.95rem;line-height:1.45;margin:1rem 0;color:var(--darkgray);accent-color:var(--secondary)}
#lcc-app *{box-sizing:border-box}
#lcc-app :focus-visible{outline:2px solid var(--secondary);outline-offset:2px}
#lcc-app .lcc-card{border:1px solid var(--lcc-line);border-radius:var(--lcc-r);padding:1.1rem 1.2rem 1.2rem;margin:0 0 1rem 0;background:var(--light);scroll-margin-top:4.2rem}
#lcc-app .lcc-card>h3{margin:0 0 .8rem 0;display:flex;justify-content:space-between;align-items:center;gap:.5rem;flex-wrap:wrap;font-size:1.15rem}
#lcc-app .lcc-card>h3>span{display:inline-flex;align-items:center;gap:.55rem}
#lcc-app .lcc-num{display:inline-flex;align-items:center;justify-content:center;width:1.6rem;height:1.6rem;border-radius:50%;background:var(--secondary);color:var(--light);font-size:.85rem;font-weight:700}
#lcc-app .lcc-status{font-size:.8rem;font-weight:600;padding:.15rem .6rem;border-radius:999px;white-space:nowrap}
#lcc-app .lcc-status.ok{color:var(--lcc-ok);background:color-mix(in srgb,var(--lcc-ok) 10%,transparent)}
#lcc-app .lcc-status.opt{color:var(--lcc-muted);background:color-mix(in srgb,var(--darkgray) 7%,transparent)}
#lcc-app .lcc-status.todo{color:var(--lcc-warn);background:color-mix(in srgb,var(--lcc-warn) 11%,transparent)}
#lcc-app h4{margin:1.2rem 0 .5rem 0;font-size:1rem}
#lcc-app h4:first-child{margin-top:0}
#lcc-app label{display:block;font-size:.82rem;font-weight:600;color:var(--darkgray);margin:.5rem 0 .25rem 0}
#lcc-app input[type=text],#lcc-app input[type=search],#lcc-app select{width:100%;min-height:2.4rem;padding:.4rem .6rem;border:1px solid color-mix(in srgb,var(--darkgray) 25%,transparent);border-radius:7px;background:var(--light);color:var(--darkgray);font:inherit}
#lcc-app input:focus,#lcc-app select:focus{outline:none;border-color:var(--secondary);box-shadow:0 0 0 3px color-mix(in srgb,var(--secondary) 18%,transparent)}
#lcc-app select.lcc-auto,#lcc-app .lcc-auto{width:auto;max-width:100%}
#lcc-app .lcc-grow{flex:1 1 220px}
#lcc-app .lcc-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:.2rem 1rem}
#lcc-app .lcc-grid label{margin-top:0}
#lcc-app .lcc-top{display:flex;gap:1rem;align-items:flex-end;flex-wrap:wrap}
#lcc-app button{font:inherit;cursor:pointer;border:1px solid color-mix(in srgb,var(--darkgray) 25%,transparent);background:var(--light);color:var(--darkgray);border-radius:7px;padding:.3rem .7rem;margin:0}
#lcc-app button:hover:not(:disabled){border-color:var(--secondary);color:var(--secondary)}
#lcc-app button:disabled{opacity:.5;cursor:not-allowed}
#lcc-app .lcc-reset{min-height:2.4rem}
#lcc-app button.lcc-primary{background:var(--secondary);color:var(--light);border-color:var(--secondary);padding:.65rem 1.2rem;font-weight:700}
#lcc-app button.lcc-primary:hover{filter:brightness(1.1);color:var(--light)}
#lcc-app .lcc-linkbtn{border:0;background:none;padding:0;color:var(--secondary);font-weight:normal;text-decoration:underline;text-underline-offset:2px;font-size:inherit}
#lcc-app a.lcc-link{color:inherit;text-decoration:none}
#lcc-app a.lcc-link.lcc-rules{font-size:.78rem;font-weight:normal;color:var(--lcc-muted);text-decoration:underline;text-underline-offset:2px;margin-left:.3rem}
#lcc-app a.lcc-link:hover{color:var(--secondary);text-decoration:underline;text-underline-offset:3px}
#lcc-app .lcc-pill{display:inline-block;line-height:1.5;padding:.12rem .6rem;border-radius:999px;border:1px solid var(--lcc-line);font-size:.8rem;white-space:nowrap;background:var(--light)}
#lcc-app .lcc-pill.lcc-ok{color:var(--lcc-ok);border-color:color-mix(in srgb,var(--lcc-ok) 35%,transparent)}
#lcc-app .lcc-pill.lcc-warn{color:var(--lcc-warn);border-color:color-mix(in srgb,var(--lcc-warn) 35%,transparent)}
#lcc-app .lcc-pill.lcc-bad{color:var(--lcc-bad);border-color:var(--lcc-bad)}
#lcc-app .lcc-ok{color:var(--lcc-ok)}
#lcc-app .lcc-bad{color:var(--lcc-bad)}
#lcc-app .lcc-warn{color:var(--lcc-warn)}
#lcc-app .lcc-muted{color:var(--lcc-muted);font-weight:normal}
#lcc-app .lcc-hint{color:var(--lcc-muted);font-size:.84rem;margin:.35rem 0 .2rem 0;line-height:1.4}
#lcc-app .lcc-bar{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center;margin:.2rem 0 .6rem 0}
#lcc-app .lcc-subhead{display:flex;flex-wrap:wrap;gap:.6rem;align-items:center;margin:0 0 .4rem 0}
#lcc-app .lcc-check{display:inline-flex;align-items:center;gap:.35rem;margin:0;font-weight:normal;font-size:.88rem;white-space:nowrap}
#lcc-app .lcc-msg{border-radius:8px;padding:.6rem .85rem;margin:.5rem 0;background:color-mix(in srgb,#c98a00 7%,var(--light));border:1px solid color-mix(in srgb,#c98a00 30%,transparent);font-size:.88rem}
#lcc-app .lcc-msg.lcc-warn{color:var(--lcc-warn);background:color-mix(in srgb,var(--lcc-warn) 8%,var(--light));border-color:color-mix(in srgb,var(--lcc-warn) 25%,transparent)}
#lcc-app .lcc-okmsg{color:var(--lcc-ok);background:color-mix(in srgb,var(--lcc-ok) 7%,var(--light));border-color:color-mix(in srgb,var(--lcc-ok) 25%,transparent)}
#lcc-app ul.lcc-list,#lcc-app ul.lcc-todo{margin:.3rem 0 .4rem 0;padding-left:1.1rem}
#lcc-app ul.lcc-todo li{margin:.15rem 0}
#lcc-app .lcc-notes{margin-top:.6rem;font-size:.82rem;color:var(--lcc-muted)}
#lcc-app .lcc-notes summary{cursor:pointer}
/* sticky progress */
/* segmented control */
#lcc-app .lcc-seg{display:inline-flex;border:1px solid color-mix(in srgb,var(--darkgray) 25%,transparent);border-radius:8px;overflow:hidden}
#lcc-app .lcc-seg label{margin:0;padding:.4rem .9rem;font-size:.86rem;font-weight:600;color:var(--lcc-muted);cursor:pointer}
#lcc-app .lcc-seg label+label{border-left:1px solid color-mix(in srgb,var(--darkgray) 25%,transparent)}
#lcc-app .lcc-seg label.on{background:var(--secondary);color:var(--light)}
#lcc-app .lcc-seg input{position:absolute;opacity:0;pointer-events:none}
/* steppers */
#lcc-app .lcc-stepper{display:inline-flex;align-items:center;gap:.15rem}
#lcc-app .lcc-stepper b{min-width:2.1rem;text-align:center;font-variant-numeric:tabular-nums}
#lcc-app .lcc-sbtn{width:2.1rem;height:2.1rem;padding:0;border-radius:50%;font-size:1.05rem;line-height:1;display:inline-flex;align-items:center;justify-content:center}
/* attributes */
#lcc-app .lcc-attrs{display:grid;gap:0}
#lcc-app .lcc-arow{display:grid;grid-template-columns:minmax(8rem,1fr) 9.5rem 3.6rem 4.6rem 3.6rem;gap:.5rem;align-items:center;padding:.35rem 0;border-bottom:1px solid var(--lcc-line)}
#lcc-app .lcc-ahead{font-size:.75rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--lcc-muted);padding-top:0}
#lcc-app .lcc-acell{display:flex;flex-direction:column;align-items:center}
#lcc-app .lcc-ahead span:not(:first-child),#lcc-app .lcc-atotal,#lcc-app .lcc-alimit{text-align:center}
#lcc-app .lcc-atotal b{font-size:1.1rem}
#lcc-app .lcc-atotal small,#lcc-app .lcc-cost{display:block;font-size:.76rem;color:var(--lcc-muted);line-height:1.2}
#lcc-app .lcc-alimit{color:var(--lcc-muted)}
/* ancestry facts */
#lcc-app .lcc-facts{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:.6rem;margin:.8rem 0 .2rem 0}
#lcc-app .lcc-facts span{border:1px solid var(--lcc-line);border-radius:8px;padding:.35rem .7rem;min-width:0}
#lcc-app .lcc-facts small{display:block;font-size:.76rem;color:var(--lcc-muted);text-transform:uppercase;letter-spacing:.04em}
/* rank lists */
#lcc-app .lcc-ranks{display:grid;grid-template-columns:1fr;gap:0 1.6rem}
#lcc-app .lcc-ranks.two{grid-template-columns:1fr 1fr}
#lcc-app .lcc-rank{display:grid;grid-template-columns:minmax(0,1fr) 6.6rem 3rem;gap:.4rem;align-items:center;padding:.2rem 0;border-bottom:1px solid var(--lcc-line);min-height:2.6rem}
#lcc-app .lcc-rtotal{text-align:center;font-variant-numeric:tabular-nums}
#lcc-app .lcc-rank>.lcc-stepper{justify-self:center}
/* talents */
#lcc-app .lcc-mylist{display:grid;gap:.5rem;margin:.4rem 0 .8rem 0}
#lcc-app .lcc-mytalent{border:1px solid var(--lcc-line);border-radius:8px;padding:.55rem .75rem;background:var(--light)}
#lcc-app .lcc-mthead{display:flex;justify-content:space-between;align-items:center;gap:.5rem;flex-wrap:wrap}
#lcc-app .lcc-mtright{display:inline-flex;gap:.5rem;align-items:center}
#lcc-app .lcc-times{font-size:.78rem;font-weight:700;color:var(--darkgray);background:color-mix(in srgb,var(--darkgray) 9%,transparent);border-radius:999px;padding:.05rem .45rem;margin-left:.2rem;vertical-align:1px}
#lcc-app .lcc-tgroup{border-top:1px solid var(--lcc-line);padding:.2rem 0}
#lcc-app .lcc-tgroup>summary{cursor:pointer;font-weight:700;padding:.45rem 0}
#lcc-app .lcc-talent{display:grid;grid-template-columns:2.2rem 1fr auto;gap:.6rem;align-items:start;padding:.5rem 0;border-top:1px dashed var(--lcc-line)}
#lcc-app .lcc-talent.blocked .lcc-tname{opacity:.7}
#lcc-app .lcc-add{width:2.2rem;height:2.2rem;padding:0;border-radius:50%;font-size:1.1rem;font-weight:700;color:var(--secondary);border-color:color-mix(in srgb,var(--secondary) 45%,transparent)}
#lcc-app .lcc-tname{font-weight:600}
#lcc-app .lcc-req{font-size:.8rem;color:var(--lcc-muted)}
#lcc-app .lcc-why{font-size:.8rem;color:var(--lcc-bad)}
#lcc-app .lcc-more summary{cursor:pointer;font-size:.8rem;color:var(--lcc-muted);margin-top:.1rem}
#lcc-app .lcc-desc{white-space:pre-wrap;font-size:.83rem;background:var(--lcc-soft);border-radius:6px;padding:.5rem .7rem;margin:.3rem 0}
/* picks */
#lcc-app .lcc-pick{border:1px solid var(--lcc-line);border-radius:8px;padding:.8rem .95rem .9rem;margin:.7rem 0}
#lcc-app .lcc-pick:first-child{margin-top:0}
#lcc-app .lcc-pick-head{display:flex;justify-content:space-between;align-items:center;gap:.5rem;flex-wrap:wrap}
#lcc-app .lcc-pick-text{color:var(--lcc-muted);font-size:.84rem;margin:.2rem 0 .3rem 0}
#lcc-app .lcc-pick-math{font-size:.84rem;margin:.2rem 0}
#lcc-app .lcc-group-h{display:flex;justify-content:space-between;align-items:center;font-size:.76rem;font-weight:700;text-transform:uppercase;letter-spacing:.05em;color:var(--lcc-muted);margin:.8rem 0 .45rem 0;padding-bottom:.2rem;border-bottom:1px solid var(--lcc-line)}
#lcc-app .lcc-group-h .lcc-pill{text-transform:none;letter-spacing:0}
#lcc-app .lcc-chips{display:flex;flex-wrap:wrap;gap:.45rem}
#lcc-app button.lcc-chip{border:1px solid color-mix(in srgb,var(--darkgray) 30%,transparent);border-radius:999px;background:var(--light);color:var(--darkgray);padding:.35rem .85rem;font-size:.88rem;line-height:1.2;min-height:2.1rem}
#lcc-app button.lcc-chip:hover:not(:disabled){border-color:var(--secondary);color:var(--secondary)}
#lcc-app button.lcc-chip.on,#lcc-app button.lcc-chip.on:hover{background:color-mix(in srgb,var(--lcc-ok) 12%,var(--light));border-color:var(--lcc-ok);color:var(--lcc-ok);font-weight:700;box-shadow:inset 0 0 0 1px var(--lcc-ok)}
#lcc-app button.lcc-chip:disabled{opacity:1;color:color-mix(in srgb,var(--darkgray) 72%,var(--light));border-style:dashed;border-color:color-mix(in srgb,var(--darkgray) 25%,transparent);background:transparent}
#lcc-app button.lcc-chip.dup:disabled{border-style:solid;background:var(--lcc-soft)}
#lcc-app .lcc-swap{font-size:.76rem;font-weight:600;text-transform:none;letter-spacing:0;color:var(--lcc-muted);margin-right:.3rem}
#lcc-app .lcc-nw{white-space:nowrap}
#lcc-app .lcc-mlimit{display:none}
#lcc-app .lcc-more-btn{margin-top:.6rem;font-size:.85rem}
#lcc-app td.lcc-addcell{width:2.8rem}
#lcc-app button.lcc-chip small{font-size:.75rem;color:var(--lcc-muted)}
/* equipment */
#lcc-app table{width:100%;border-collapse:collapse;margin:.3rem 0}
#lcc-app th,#lcc-app td{padding:.35rem .4rem;border-bottom:1px solid var(--lcc-line);text-align:left;vertical-align:middle}
#lcc-app td.n,#lcc-app th.n{text-align:center;white-space:nowrap}
#lcc-app details{margin:.2rem 0}
#lcc-app details>summary{cursor:pointer;font-weight:600;padding:.25rem 0}
/* stats */
#lcc-app .lcc-stats{display:grid;grid-template-columns:repeat(auto-fill,minmax(170px,1fr));gap:.55rem}
#lcc-app .lcc-stat{border:1px solid var(--lcc-line);border-radius:8px;padding:.5rem .7rem}
#lcc-app .lcc-stitle{display:block;font-size:.76rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--lcc-muted);white-space:normal;overflow-wrap:anywhere;line-height:1.25}
#lcc-app .lcc-stat b{display:block;font-size:1.3rem;line-height:1.3}
#lcc-app .lcc-calc{display:block;margin-top:.1rem;font-size:.76rem;line-height:1.35;color:var(--lcc-muted)}
#lcc-app .lcc-saves{grid-template-columns:repeat(auto-fill,minmax(130px,1fr))}
#lcc-app .lcc-nav{position:static;z-index:5;display:flex;flex-direction:column;align-items:stretch;gap:.3rem;padding:.55rem .7rem;margin:0 0 1rem 0;background:color-mix(in srgb,var(--light) 94%,transparent);backdrop-filter:blur(6px);border:1px solid var(--lcc-line);border-radius:var(--lcc-r)}
#lcc-app .lcc-navsteps{display:flex;gap:.3rem;flex:none}
#lcc-app .lcc-navstep{width:1.85rem;height:1.85rem;padding:0;border-radius:50%;font-size:.8rem;font-weight:700;display:inline-flex;align-items:center;justify-content:center;border:2px solid var(--lcc-line);background:var(--light);color:var(--lcc-muted)}
#lcc-app .lcc-navstep.ok{background:var(--lcc-ok);border-color:var(--lcc-ok);color:#fff}
#lcc-app .lcc-navstep.todo{border-color:#c98a00;color:#8a5a00;background:color-mix(in srgb,#c98a00 10%,var(--light))}
#lcc-app .lcc-navstep.cur{box-shadow:0 0 0 2px var(--light),0 0 0 4px var(--secondary)}
#lcc-app .lcc-navstep:hover:not(:disabled){border-color:var(--secondary)}
#lcc-app .lcc-navcur{flex:1;min-width:0;font-weight:700;font-size:.9rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#lcc-app .lcc-navsum{display:flex;gap:.7rem;font-size:.82rem;white-space:nowrap;color:var(--lcc-muted)}
#lcc-app .lcc-navsum b{color:var(--darkgray)}
#lcc-app .lcc-rhead{min-height:0;border-bottom:0;font-size:.76rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--lcc-muted);padding:0}
#lcc-app .lcc-rhead span:nth-child(2){text-align:center}
#lcc-app .lcc-rhead span:last-child{text-align:center}
#lcc-app p.lcc-swap{margin:-.15rem 0 .45rem 0;font-size:.8rem;color:var(--lcc-muted)}
#lcc-app .lcc-card>h3>span:first-child{flex:1 1 auto;min-width:0}
#lcc-app .lcc-card>h3{flex-wrap:nowrap}
#lcc-app .lcc-card>h3 small{flex:none}
#lcc-app .lcc-reset{font-size:.85rem;color:var(--lcc-muted);border-color:transparent;background:transparent;text-decoration:underline;text-underline-offset:2px;min-height:2.4rem}
#lcc-app .lcc-reset:hover:not(:disabled){color:var(--lcc-bad);border-color:transparent}
#lcc-app .lcc-reset[data-armed]{color:var(--lcc-bad);border-color:var(--lcc-bad);text-decoration:none;font-weight:600}
#lcc-app .lcc-stat{min-height:5.4rem}
#lcc-app .lcc-stat{min-width:0;overflow-wrap:anywhere}
#lcc-app .lcc-num{flex:none}
#lcc-app .lcc-pick-head{flex-wrap:nowrap;align-items:flex-start}
#lcc-app .lcc-pick-head>span:first-child{flex:1 1 auto;min-width:0}
#lcc-app .lcc-pick-head>.lcc-status{flex:none}
#lcc-app .lcc-mtname{flex:1 1 auto;min-width:0}
#lcc-app .lcc-mtname small{display:block;font-size:.78rem;color:var(--lcc-muted);font-weight:normal}
#lcc-app .lcc-mthead{flex-wrap:nowrap}
#lcc-app .lcc-mytalent label:first-of-type{margin-top:.4rem}
#lcc-app .lcc-mylist{gap:.4rem}
#lcc-app th{font-size:.76rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--lcc-muted)}
#lcc-app th:first-child,#lcc-app td:first-child{padding-left:0}
#lcc-app th:last-child,#lcc-app td:last-child{padding-right:0}
#lcc-app #lcc-cart table+.lcc-grid{margin-top:1rem}
#lcc-app .lcc-exp .lcc-rank{grid-template-columns:minmax(0,1fr) 6.6rem 3rem}
#lcc-app .lcc-addexp{max-width:320px;margin-top:.6rem}
#lcc-app>.lcc-notes{margin:.2rem .3rem 0;font-size:.78rem}
#lcc-app .lcc-abbr{font-size:.8rem;color:var(--lcc-muted)}
#lcc-app .lcc-num.ok{background:var(--lcc-ok)}
#lcc-app .lcc-num.todo{background:#b07a00}
#lcc-app .lcc-num.info{background:color-mix(in srgb,var(--darkgray) 45%,var(--light))}
#lcc-app .lcc-navmenu-btn{display:none}
#lcc-app .lcc-caret{display:inline-block;width:0;height:0;border-left:5px solid transparent;border-right:5px solid transparent;border-top:6px solid currentColor;margin-left:.5rem;vertical-align:middle}
#lcc-app .lcc-navpanel{flex-basis:100%;display:grid;gap:.15rem;padding:.3rem 0 .1rem;border-top:1px solid var(--lcc-line);margin-top:.2rem}
#lcc-app .lcc-navrow{display:flex;align-items:center;gap:.6rem;border:0;background:transparent;text-align:left;padding:.45rem .3rem;min-height:2.75rem;border-radius:6px}
#lcc-app .lcc-navrow:hover{background:var(--lcc-soft)}
#lcc-app .lcc-navrow .lcc-navstep{flex:none}
#lcc-app .lcc-navrowtext{display:flex;flex-direction:column;min-width:0}
#lcc-app .lcc-navrowtext small{font-size:.78rem;color:var(--lcc-muted);font-weight:normal}
#lcc-app .lcc-mysect{margin-bottom:.4rem}
#lcc-app .lcc-mysect .lcc-group-h{margin-top:.4rem}
#lcc-app .lcc-mytalent{border:0;border-bottom:1px solid var(--lcc-line);border-radius:0;padding:.45rem 0}
#lcc-app .lcc-addexp{max-width:none}
#lcc-app .lcc-preplist{display:grid;gap:.2rem;font-size:.88rem;margin:.3rem 0}
#lcc-app .lcc-pick.collapsed .lcc-group-h{margin-top:.5rem}
#lcc-app .lcc-pick.collapsed button.lcc-chip:disabled{opacity:1}
#lcc-app .lcc-undo{color:var(--darkgray)}
#lcc-app .lcc-tag{display:inline-flex;align-items:center;border-radius:999px;padding:.3rem .8rem;font-size:.88rem;line-height:1.2;background:var(--lcc-soft);border:1px solid color-mix(in srgb,var(--secondary) 35%,transparent);color:var(--secondary);font-weight:600}
#lcc-app .lcc-todo-hint{color:var(--lcc-warn)}
#lcc-app .lcc-linkbtn.quiet{color:inherit;font-weight:normal}
#lcc-app .lcc-check{border:1px solid color-mix(in srgb,var(--darkgray) 25%,transparent);border-radius:999px;padding:.35rem .8rem;min-height:2.4rem;cursor:pointer}
#lcc-app .lcc-after{display:block;margin-top:.1rem}
#lcc-app .lcc-after.lcc-dmg{margin-top:.15rem;color:var(--darkgray);font-size:.88rem}
#lcc-app .lcc-navstep.todo{border-style:dashed}
#lcc-app .lcc-navstep.info{border-style:dotted}
#lcc-app .lcc-alltotals{margin-top:.8rem;border:1px solid var(--lcc-line);border-radius:8px;padding:.55rem .75rem}
#lcc-app .lcc-alltotals-h{font-size:.76rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--lcc-muted);margin-bottom:.3rem}
#lcc-app .lcc-alltotals-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:.1rem 1.2rem;font-size:.85rem}
#lcc-app .lcc-alltotals-grid>span{display:flex;justify-content:space-between;gap:.5rem;padding:.1rem 0;border-bottom:1px dotted var(--lcc-line)}
#lcc-app .lcc-alltotals-grid>span.on{font-weight:700}
#lcc-app .lcc-alltotals-grid b{font-variant-numeric:tabular-nums}
#lcc-app .lcc-effect{font-size:.84rem;color:var(--darkgray);margin-top:.15rem;line-height:1.4}
#lcc-app .lcc-pre{display:block;font-weight:700;color:var(--darkgray);font-size:.82rem}
#lcc-app th.r,#lcc-app td.r{text-align:right;white-space:nowrap;font-variant-numeric:tabular-nums}
#lcc-app td.r small{display:block;font-size:.76rem;color:var(--lcc-muted)}
#lcc-app .lcc-badhint{color:var(--lcc-bad)}
#lcc-app .lcc-opencount{flex:none;font-size:.78rem;font-weight:700;color:#7a4f00;background:color-mix(in srgb,#c98a00 13%,var(--light));border:1px solid color-mix(in srgb,#c98a00 35%,transparent);border-radius:999px;padding:.15rem .6rem;min-height:1.9rem}
#lcc-app .lcc-opencount.done{color:var(--lcc-ok);background:color-mix(in srgb,var(--lcc-ok) 10%,var(--light));border-color:color-mix(in srgb,var(--lcc-ok) 35%,transparent)}
#lcc-app .lcc-mthead{align-items:flex-start}
#lcc-app .lcc-ahead span:nth-child(2){text-align:center}
#lcc-app .lcc-effect.clamp{display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
#lcc-app .lcc-effect.clamp.open{display:block}
#lcc-app .lcc-morebtn{border:0;background:none;padding:.15rem 0;min-height:1.8rem;color:var(--secondary);text-decoration:underline;text-underline-offset:2px;font-size:.82rem}
#lcc-app .lcc-saveline{display:flex;flex-wrap:wrap;gap:.3rem 1rem;align-items:baseline;margin-top:.8rem;padding:.55rem .7rem;border:1px solid var(--lcc-line);border-radius:8px;font-size:.9rem}
#lcc-app .lcc-saveline .lcc-stitle{display:inline;margin-right:.2rem}
#lcc-app #lcc-add>h4{margin-top:1.3rem}
#lcc-app .lcc-navstep.info{border:2px solid transparent;background:color-mix(in srgb,var(--darkgray) 10%,var(--light));color:var(--lcc-muted)}
#lcc-app ul.lcc-todo{list-style:none;padding:0;margin:.4rem 0}
#lcc-app ul.lcc-todo li{margin:0;border-top:1px solid color-mix(in srgb,#c98a00 22%,transparent)}
#lcc-app .lcc-todorow{display:flex;align-items:center;gap:.6rem;width:100%;text-align:left;border:0;background:transparent;border-radius:0;padding:.55rem .1rem;min-height:2.75rem}
#lcc-app .lcc-todorow b{flex:none;font-size:.82rem;color:#7a4f00;min-width:7.2rem}
#lcc-app .lcc-todorow span:not(.lcc-chev){flex:1;min-width:0}
#lcc-app .lcc-chev{flex:none;width:.5rem;height:.5rem;border-right:2px solid currentColor;border-bottom:2px solid currentColor;transform:rotate(-45deg);opacity:.55;margin-right:.3rem}
#lcc-app .lcc-todorow:hover:not(:disabled){color:var(--secondary);border-color:transparent}
#lcc-app .lcc-card.folded{padding-bottom:.8rem}
#lcc-app .lcc-card.folded>h3{margin-bottom:.35rem}
#lcc-app .lcc-card.folded .lcc-body{display:none}
#lcc-app .lcc-foldrow{display:flex;align-items:center;justify-content:space-between;gap:.8rem;font-size:.88rem;color:var(--lcc-muted)}
#lcc-app .lcc-foldrow>span{min-width:0}
#lcc-app .lcc-editbtn{flex:none;min-height:2.4rem;padding:.25rem .9rem;font-weight:600}
#lcc-app .lcc-pick.collapsed .lcc-chips{display:block}
#lcc-app .lcc-detail{display:flex;justify-content:space-between;gap:.8rem;padding:.35rem 0;border-bottom:1px solid var(--lcc-line);font-size:.9rem;font-weight:600}
#lcc-app .lcc-detail .lcc-muted{font-weight:normal;font-size:.82rem;text-align:right}
#lcc-app .lcc-worn{margin-top:.6rem}
#lcc-app .lcc-lpbar .lcc-pill{font-size:.78rem}
#lcc-app .lcc-alltotals>summary{cursor:pointer;margin:0}
#lcc-app .lcc-alltotals[open]>summary{margin-bottom:.3rem}
#lcc-app .lcc-lpmeter{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));border:1px solid var(--lcc-line);border-radius:8px;overflow:hidden;margin:.2rem 0 .8rem 0}
#lcc-app .lcc-lpcell{padding:.45rem .7rem;border-right:1px solid var(--lcc-line);min-width:0}
#lcc-app .lcc-lpcell:last-child{border-right:0}
#lcc-app .lcc-lpcell small{display:block;font-size:.76rem;color:var(--lcc-muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#lcc-app .lcc-lpcell b{font-size:1rem}
#lcc-app .lcc-lpcell.lcc-warn{background:color-mix(in srgb,#c98a00 8%,var(--light))}
#lcc-app .lcc-lpcell.lcc-warn b{color:var(--lcc-warn)}
#lcc-app .lcc-lpcell.lcc-ok b{color:var(--lcc-ok)}
#lcc-app .lcc-copies{flex:none;margin-top:-.4rem}
#lcc-app .lcc-copies .lcc-stepper b{min-width:2.4rem}
#lcc-app .lcc-foot:not(:empty){margin-top:.9rem;display:flex;justify-content:flex-end}
#lcc-app .lcc-shopbox{margin-top:1.2rem}
#lcc-app .lcc-shopbox>summary{font-size:1rem;font-weight:700;padding:.3rem 0;cursor:pointer}
#lcc-app .lcc-shopbox[open]>summary{margin-bottom:.5rem}
#lcc-app .lcc-fline{display:block}
#lcc-app .lcc-fline b{color:var(--darkgray);font-weight:600}
#lcc-app .lcc-saveh{flex-basis:100%}
#lcc-app h4.lcc-gearh{margin-top:.6rem}
#lcc-app .lcc-shopbox{border-top:1px solid var(--lcc-line);padding-top:.6rem}
#lcc-app .lcc-legend{display:flex;flex-wrap:wrap;align-items:center;gap:.3rem;margin:.6rem 0 0 0;font-size:.78rem;color:var(--lcc-muted)}
#lcc-app .lcc-lg{display:inline-block;width:.8rem;height:.8rem;border-radius:50%;border:2px solid var(--lcc-line);margin-left:.5rem}
#lcc-app .lcc-lg:first-child{margin-left:0}
#lcc-app .lcc-lg.todo{border:2px dashed #c98a00;background:color-mix(in srgb,#c98a00 10%,var(--light))}
#lcc-app .lcc-lg.info{border-color:transparent;background:color-mix(in srgb,var(--darkgray) 14%,var(--light))}
#lcc-app .lcc-lg.ok{border-color:var(--lcc-ok);background:var(--lcc-ok)}
#lcc-app .lcc-navlist{list-style:none;margin:0;padding:0;display:grid;grid-template-columns:1fr 1fr;grid-template-rows:repeat(5,auto);grid-auto-flow:column;column-gap:1.2rem;row-gap:.1rem}
#lcc-app .lcc-navlist li{margin:0;padding:0}
#lcc-app .lcc-navlist li::before{content:none}
#lcc-app button.lcc-navitem{display:flex;align-items:center;gap:.6rem;width:100%;border:0;background:transparent;text-align:left;padding:.3rem .4rem;min-height:2.5rem;border-radius:6px;font-weight:normal}
#lcc-app button.lcc-navitem:hover:not(:disabled){background:var(--lcc-soft)}
#lcc-app .lcc-navitem .lcc-navstep{flex:none}
#lcc-app .lcc-navlabel{flex:1;min-width:0;font-weight:700;font-size:.92rem;color:var(--darkgray);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#lcc-app .lcc-navword{font-size:.8rem;color:var(--lcc-muted);white-space:nowrap}
#lcc-app .lcc-navword.todo{color:var(--lcc-warn);font-weight:700}
#lcc-app .lcc-navword.ok{color:var(--lcc-ok)}
#lcc-app .lcc-navword.info{color:var(--lcc-muted)}
#lcc-app .lcc-navfoot{display:flex;align-items:center;justify-content:space-between;gap:.6rem;border-top:1px solid var(--lcc-line);padding:.45rem .4rem 0;margin-top:.15rem}
#lcc-app .lcc-arow>.lcc-amod,#lcc-app .lcc-arow>.lcc-atotal{text-align:center;font-variant-numeric:tabular-nums}
#lcc-app .lcc-arow>.lcc-acell{justify-self:center}
#lcc-app .lcc-attrs{margin-top:.7rem}
#lcc-app .lcc-amod.zero{color:var(--lcc-muted)}
#lcc-app .lcc-ahead>span:not(:first-child){text-align:center;justify-self:center}
#lcc-app .lcc-attrline{display:grid;grid-template-columns:repeat(8,minmax(0,1fr));gap:.4rem;margin:0 0 .8rem 0}
#lcc-app .lcc-attrbox{display:flex;flex-direction:column;align-items:center;border:1px solid var(--lcc-line);border-radius:8px;padding:.35rem .2rem;background:var(--light)}
#lcc-app .lcc-attrbox small{font-size:.74rem;text-transform:uppercase;letter-spacing:.04em}
#lcc-app .lcc-attrbox small a.lcc-link{color:var(--lcc-muted);font-weight:700}
#lcc-app .lcc-attrbox b{font-size:1.15rem;font-variant-numeric:tabular-nums}
#lcc-app .lcc-tgroup>summary{display:flex;justify-content:space-between;align-items:center;gap:.6rem;list-style:none}
#lcc-app .lcc-tgroup>summary::-webkit-details-marker{display:none}
#lcc-app .lcc-tgroup>summary>span:first-child::before{content:"\25B8";display:inline-block;width:1.1rem;color:var(--lcc-muted);transition:transform .15s;line-height:1;text-align:center;transform-origin:50% 50%;margin-right:.1rem}
#lcc-app .lcc-tgroup[open]>summary>span:first-child::before{transform:rotate(90deg)}
#lcc-app .lcc-tcount{font-weight:normal;font-size:.85rem;color:var(--lcc-muted);white-space:nowrap}
#lcc-app .lcc-tcount .lcc-pill{font-size:.75rem}
#lcc-app .lcc-hd-sm{display:none}
#lcc-app button.lcc-remove{flex:none;min-width:6.6rem;border:1px solid color-mix(in srgb,var(--darkgray) 22%,transparent);background:transparent;color:var(--lcc-muted);font-size:.84rem;font-weight:600;padding:.3rem .8rem;min-height:2.5rem;border-radius:7px;text-decoration:none}
#lcc-app button.lcc-remove:hover:not(:disabled),#lcc-app button.lcc-remove:focus-visible{border-color:color-mix(in srgb,var(--lcc-bad) 50%,transparent);color:var(--lcc-bad)}
#lcc-app .lcc-mtactions{display:flex;align-items:center;gap:.5rem;flex:none}
#lcc-app p.lcc-swap.lcc-dups{margin:.6rem 0 .2rem 0;font-weight:normal}
#lcc-app .lcc-tprev{flex:1;min-width:0;font-weight:normal;font-size:.84rem;color:var(--lcc-muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;margin:0 .4rem 0 .6rem}
#lcc-app .lcc-tgroup>summary>span:first-child{flex:none}
#lcc-app .lcc-treebar{display:flex;justify-content:flex-end;margin:-.2rem 0 .2rem 0}
#lcc-app .lcc-arow{padding-bottom:1.15rem;position:relative}
#lcc-app .lcc-arow.lcc-ahead{padding-bottom:.35rem}
#lcc-app .lcc-acell{position:relative}
#lcc-app .lcc-acell .lcc-cost{position:absolute;left:-1rem;right:-1rem;top:100%;text-align:center;white-space:nowrap;margin-top:.05rem}
#lcc-app table.lcc-ladder{border-collapse:collapse;margin:.1rem 0 .3rem 0;font-size:.8rem;width:auto}
#lcc-app table.lcc-ladder th,#lcc-app table.lcc-ladder td{border:1px solid var(--lcc-line);padding:.15rem .5rem;text-align:center;font-variant-numeric:tabular-nums}
#lcc-app table.lcc-ladder th[scope=row]{text-align:left;color:var(--lcc-muted);font-weight:600;background:var(--lcc-soft)}
#lcc-app table.lcc-ladder tr:first-child th:not([scope]){font-weight:700}
#lcc-app>.lcc-notes{margin:.4rem 0 0 0;padding:.5rem .8rem;border:1px dashed var(--lcc-line);border-radius:8px;font-size:.78rem}
#lcc-app .lcc-aname .lcc-abbr{white-space:nowrap}
#lcc-app .lcc-rname .lcc-abbr{white-space:nowrap}
#lcc-app .lcc-whogrid{grid-template-columns:minmax(0,1fr) minmax(0,1fr) 9.5rem}
#lcc-app .lcc-lpcell.lcc-bad{background:color-mix(in srgb,var(--lcc-bad) 8%,var(--light))}
#lcc-app .lcc-lpcell.lcc-bad b{color:var(--lcc-bad)}
#lcc-app .lcc-ladders{display:flex;flex-wrap:wrap;gap:.5rem 1rem;margin:.1rem 0 .3rem 0}
#lcc-app .lcc-ladders table.lcc-ladder{margin:0}
#lcc-app button.lcc-sbtn:not(:disabled){border-color:color-mix(in srgb,var(--darkgray) 55%,transparent);color:var(--darkgray)}
#lcc-app button.lcc-sbtn:disabled{opacity:1;border-color:color-mix(in srgb,var(--darkgray) 12%,transparent);border-style:solid;color:color-mix(in srgb,var(--darkgray) 28%,transparent);background:transparent}
#lcc-app .lcc-alegend{margin-top:.4rem}
#lcc-app .lcc-prepchips button.lcc-chip.on,#lcc-app .lcc-prepchips button.lcc-chip.on:hover{background:color-mix(in srgb,var(--lcc-ok) 12%,var(--light));color:var(--lcc-ok);border-color:var(--lcc-ok);box-shadow:inset 0 0 0 1px var(--lcc-ok)}
#lcc-app button.lcc-toggle{border:1px solid color-mix(in srgb,var(--darkgray) 25%,transparent);border-radius:999px;padding:.35rem .9rem;min-height:2.4rem;background:transparent;color:var(--darkgray);font-weight:600}
#lcc-app button.lcc-toggle.on{background:color-mix(in srgb,var(--secondary) 13%,var(--light));border-color:var(--secondary);color:var(--secondary);box-shadow:inset 0 0 0 1px var(--secondary)}
#lcc-app button.lcc-tgh{width:100%;background:transparent;border:0;border-bottom:2px solid var(--lcc-line);border-radius:0;cursor:pointer;text-align:left;font-family:inherit;min-height:2.4rem;padding-left:0;padding-right:0}
#lcc-app button.lcc-tgh:hover:not(:disabled){color:var(--dark)}
#lcc-app button.lcc-tgh:disabled{cursor:default;opacity:1}
#lcc-app .lcc-tgcaret{display:inline-block;width:0;height:0;border-left:.32rem solid transparent;border-right:.32rem solid transparent;border-top:.42rem solid currentColor;margin-right:.45rem;vertical-align:.1em;transition:transform .15s}
#lcc-app .lcc-tgh.shut .lcc-tgcaret{transform:rotate(-90deg)}
#lcc-app button.lcc-tgh:disabled .lcc-tgcaret{display:none}
#lcc-app .lcc-tgh{display:flex;justify-content:space-between;align-items:baseline;gap:.6rem;margin:1.1rem 0 .1rem 0;padding-bottom:.3rem;border-bottom:2px solid var(--lcc-line);font-size:.78rem;font-weight:700;text-transform:uppercase;letter-spacing:.05em;color:var(--lcc-muted)}
#lcc-app .lcc-tgh>span:last-child{font-weight:600;text-transform:none;letter-spacing:0;font-size:.8rem}
#lcc-app .lcc-tgh+.lcc-tgroup{border-top:0}
#lcc-app #lcc-treebtn:empty{display:none}
#lcc-app .lcc-tgroup>summary{padding-left:.2rem}
#lcc-app .lcc-talent>.lcc-add{align-self:start}
#lcc-app .lcc-talent .lcc-tname{display:flex;flex-wrap:wrap;align-items:center;column-gap:.4rem;min-height:2.2rem}
#lcc-app .lcc-talent>.lcc-cost-pill{align-self:start;margin-top:.45rem}
#lcc-app .lcc-menuword{font-size:.78rem;margin-left:.1rem}
#lcc-app .lcc-navmenu-btn{gap:.45rem}
#lcc-app .lcc-req.met{color:var(--lcc-ok)}
#lcc-app .lcc-npcs{display:flex;flex-direction:column;gap:0;margin:.6rem 0 .8rem 0}
#lcc-app .lcc-npc{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,.85fr) minmax(0,.95fr) minmax(0,1.45fr) 5.6rem;gap:.5rem;align-items:center;padding:.35rem 0;border-bottom:1px solid var(--lcc-line)}
#lcc-app .lcc-npchead{font-size:.76rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--lcc-muted);padding:0 0 .25rem 0}
#lcc-app .lcc-npcf{display:block;margin:0}
#lcc-app .lcc-npcf input{width:100%;margin:0;font-weight:normal}
#lcc-app .lcc-npchead{align-items:end}
#lcc-app .lcc-npchead>span{text-align:center;white-space:normal;line-height:1.2;letter-spacing:.02em;font-size:.72rem}
#lcc-app .lcc-npcl{display:none}
#lcc-app .lcc-npc .lcc-npcdel{justify-self:end;min-width:5.6rem}
#lcc-app .lcc-npc.blank .lcc-npcdel{display:none}
#lcc-app .lcc-saveline{margin:0 0 .8rem 0}
#lcc-app .lcc-specials{margin-top:.8rem;border:1px solid var(--lcc-line);border-radius:8px;padding:.55rem .8rem .3rem .8rem;background:var(--light)}
#lcc-app .lcc-spec{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1fr) minmax(0,1fr);gap:.4rem 1rem;align-items:baseline;padding:.4rem 0;border-top:1px solid var(--lcc-line)}
#lcc-app .lcc-specials>.lcc-stitle+.lcc-spec{border-top:0}
#lcc-app .lcc-specn b{font-size:1rem}
#lcc-app .lcc-specn .lcc-muted{font-size:.82rem;margin-left:.3rem}
#lcc-app .lcc-specv{font-size:.9rem}
#lcc-app .lcc-specv b{font-size:1.1rem;margin-left:.2rem;font-variant-numeric:tabular-nums}
#lcc-app .lcc-specv small{display:block;font-size:.76rem;color:var(--lcc-muted)}
#lcc-app .lcc-portrait{display:flex;gap:1rem;align-items:center;margin:.3rem 0 1rem 0}
#lcc-app .lcc-portrait img{width:140px;height:auto;border-radius:8px;border:1px solid var(--lcc-line);display:block}
#lcc-app .lcc-portact{display:flex;flex-direction:column;align-items:flex-start;gap:.5rem}
#lcc-app .lcc-dropzone{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:.25rem;width:100%;min-height:7rem;padding:1rem;border:2px dashed color-mix(in srgb,var(--darkgray) 25%,transparent);border-radius:10px;text-align:center;cursor:pointer;background:var(--light)}
#lcc-app .lcc-dropzone.over,#lcc-app .lcc-dropzone:hover{border-color:var(--secondary);background:color-mix(in srgb,var(--secondary) 5%,var(--light))}
#lcc-app .lcc-dropzone span{font-size:.85rem;color:var(--lcc-muted)}
#lcc-app .lcc-dropzone input,#lcc-app .lcc-filebtn input{position:absolute;width:1px;height:1px;opacity:0;overflow:hidden}
#lcc-app .lcc-filebtn{position:relative;display:inline-flex;align-items:center;justify-content:center;cursor:pointer;min-width:6.6rem;min-height:2.5rem;padding:.3rem .8rem;border:1px solid color-mix(in srgb,var(--darkgray) 30%,transparent);border-radius:7px;font-size:.84rem;font-weight:600;color:var(--darkgray);background:var(--light)}
#lcc-app .lcc-filebtn:hover{border-color:var(--secondary);color:var(--secondary)}
#lcc-app .lcc-portbtns{display:flex;gap:.5rem;flex-wrap:wrap;align-items:stretch}
#lcc-app .lcc-portbtns>*{height:2.75rem;min-height:2.75rem;box-sizing:border-box;margin:0}
#lcc-app .lcc-dropzone:focus-within,#lcc-app .lcc-filebtn:focus-within{outline:2px solid var(--secondary);outline-offset:2px}
#lcc-app .lcc-specsrc{display:block;font-size:.76rem;color:var(--lcc-muted)}
#lcc-app .lcc-attrbox .lcc-savev{display:block;margin-top:.25rem;padding-top:.25rem;border-top:1px solid var(--lcc-line);font-size:.78rem;color:var(--lcc-muted);width:100%;text-align:center}
#lcc-app .lcc-attrbox .lcc-savev b{font-size:.92rem;color:var(--darkgray);margin-left:.15rem}
#lcc-app .lcc-attrbox:not(.hassave){justify-content:flex-start}
#lcc-app .lcc-boxrow{display:grid;grid-template-columns:minmax(9rem,auto) 1fr;gap:.5rem;margin:0 0 .8rem 0;align-items:stretch}
#lcc-app .lcc-minibox{border:1px solid var(--lcc-line);border-radius:8px;padding:.5rem .8rem;background:var(--light);display:flex;flex-direction:column;gap:.1rem}
#lcc-app .lcc-minibox>b{font-size:1.4rem;line-height:1.2}
#lcc-app .lcc-minibox small{font-size:.76rem;color:var(--lcc-muted)}
#lcc-app .lcc-armgrid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:.3rem 1rem;margin-top:.2rem}
#lcc-app .lcc-armv{display:flex;flex-direction:column;min-width:0}
#lcc-app .lcc-armv>b{font-size:1.4rem;line-height:1.2}
#lcc-app .lcc-armv .lcc-stitle a.lcc-link,#lcc-app .lcc-minibox .lcc-stitle a.lcc-link{color:var(--lcc-muted)}
#lcc-app .lcc-boxh{display:block;margin-bottom:.35rem;font-weight:700;font-size:.95rem;color:var(--darkgray)}
#lcc-app .lcc-resume{padding-top:.8rem;padding-bottom:.8rem}
#lcc-app .lcc-resumehead{display:block}
#lcc-app .lcc-resumedrop{min-height:4.6rem;margin-top:.55rem;position:relative}
#lcc-app h3.lcc-resumeh{margin:0 0 .15rem 0;font-size:1.05rem}
#lcc-app .lcc-resumehead .lcc-hint{margin:0}
#lcc-app .lcc-resume.over .lcc-resumedrop{border-color:var(--secondary);background:color-mix(in srgb,var(--secondary) 5%,var(--light))}
#lcc-app .lcc-resumeconfirm{margin-top:.6rem}
#lcc-app .lcc-resumebtns{display:flex;gap:.5rem;flex-wrap:wrap;margin-top:.6rem}
#lcc-app .lcc-resume .lcc-msg{margin-top:.6rem;margin-bottom:0}
@media (hover:none){
#lcc-app a.lcc-link:hover{color:inherit;text-decoration-color:color-mix(in srgb,var(--darkgray) 40%,transparent)}
#lcc-app button:hover:not(:disabled){border-color:color-mix(in srgb,var(--darkgray) 25%,transparent);color:inherit}
#lcc-app button.lcc-chip:hover:not(:disabled){border-color:color-mix(in srgb,var(--darkgray) 30%,transparent);color:var(--darkgray)}
#lcc-app button.lcc-chip.on:hover{color:var(--lcc-ok);border-color:var(--lcc-ok)}
}
@media (max-width:480px){
#lcc-app .lcc-navlist{display:none}
#lcc-app .lcc-nav{position:sticky;top:0;flex-direction:row;align-items:center}
#lcc-app .lcc-navfoot{border:0;padding:0;margin:0;gap:.5rem}
#lcc-app .lcc-navleft{display:none}
#lcc-app .lcc-navmenu-btn{display:inline-flex;align-items:center;justify-content:flex-start;gap:.2rem;font-weight:700;font-size:.9rem;border:0;background:transparent;padding:.35rem .1rem;min-height:2.6rem;flex:1 1 auto;min-width:0}
#lcc-app .lcc-navmenu-btn>span:first-child{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#lcc-app .lcc-nav{flex-wrap:wrap;padding:.3rem .6rem;gap:.4rem}
#lcc-app .lcc-navsum{gap:.5rem;margin-left:0}
}
@media (max-width:600px){
#lcc-app .lcc-armgrid .lcc-armv>.lcc-stitle{min-height:2.5em;display:flex;align-items:flex-start}
#lcc-app .lcc-top .lcc-reset{min-height:2rem;margin-top:-.3rem;padding:0}
#lcc-app #lcc-who{padding-bottom:.4rem}
#lcc-app .lcc-top{gap:0}
#lcc-app .lcc-boxrow{grid-template-columns:1fr}
#lcc-app .lcc-armgrid{grid-template-columns:repeat(3,minmax(0,1fr));column-gap:.5rem}
#lcc-app .lcc-stat>.lcc-stitle{min-height:2.5em;display:flex;align-items:flex-start}
#lcc-app .lcc-spec{grid-template-columns:1fr 1fr}
#lcc-app .lcc-specn{grid-column:1/-1}
#lcc-app .lcc-portrait{flex-direction:column;align-items:flex-start}
#lcc-app .lcc-npchead{display:none}
#lcc-app .lcc-npc{grid-template-columns:1fr 1fr;row-gap:.35rem;column-gap:.5rem;padding:.55rem 0}
#lcc-app .lcc-npcl{display:block;font-size:.76rem;font-weight:600;color:var(--lcc-muted);margin-bottom:.1rem}
#lcc-app .lcc-npc{grid-template-areas:"n r" "w w" "s s" "d d"}
#lcc-app .lcc-npc>.lcc-npcf:nth-child(1){grid-area:n}
#lcc-app .lcc-npc>.lcc-npcf:nth-child(2){grid-area:r}
#lcc-app .lcc-npc>.lcc-npcf:nth-child(3){grid-area:w}
#lcc-app .lcc-npc>.lcc-npcf:nth-child(4){grid-area:s}
#lcc-app .lcc-npc .lcc-npcdel{grid-area:d;justify-self:end}
#lcc-app .lcc-npc.blank .lcc-npcdel{display:none}
#lcc-app .lcc-npc.blank>.lcc-npcf:nth-child(4){grid-area:s}
#lcc-app .lcc-npc.blank{grid-template-areas:"n r" "w w" "s s"}
#lcc-app .lcc-tgroup>summary{padding-top:.15rem;padding-bottom:.15rem;min-height:2.75rem}
#lcc-app .lcc-tgroup{padding:0}
#lcc-app .lcc-tgh{margin-top:.8rem}
#lcc-app .lcc-mytalent:has(.lcc-copies) .lcc-mtactions{flex-basis:100%;justify-content:space-between;margin-left:0}
#lcc-app .lcc-sbtn,#lcc-app .lcc-arow .lcc-sbtn{width:2.75rem;height:2.75rem}
#lcc-app #lcc-cart .lcc-grid{row-gap:.8rem}
#lcc-app .lcc-rname{font-size:.92rem}
#lcc-app .lcc-rname .lcc-abbr{display:block;font-size:.72rem;line-height:1.1}
#lcc-app .lcc-whogrid{grid-template-columns:minmax(0,1fr) 8.5rem}
#lcc-app .lcc-whogrid>div:first-child{grid-column:1/-1}
#lcc-app #lcc-who .lcc-grid{row-gap:.8rem}
#lcc-app button.lcc-remove{min-height:2.75rem}
#lcc-app .lcc-tgroup>summary{flex-wrap:wrap;row-gap:0}
#lcc-app .lcc-tgroup>summary>span:first-child{flex:1 1 auto}
#lcc-app .lcc-tprev{order:3;flex-basis:100%;white-space:normal;margin:0 0 0 1.1rem;font-size:.8rem}
#lcc-app .lcc-mthead{flex-wrap:wrap}
#lcc-app .lcc-mtactions{margin-left:auto}
#lcc-app .lcc-mytalent:has(.lcc-copies) .lcc-mtname{flex-basis:100%}
#lcc-app .lcc-rank{min-height:2.9rem;padding:.1rem 0;grid-template-columns:minmax(0,1fr) 7.9rem 2.8rem}
#lcc-app .lcc-exp .lcc-rank{grid-template-columns:minmax(0,1fr) 7.9rem 2.8rem}
#lcc-app .lcc-lpcell{padding:.4rem .5rem}
#lcc-app .lcc-lpcell small{white-space:normal;line-height:1.2}
#lcc-app .lcc-top{position:relative}
#lcc-app .lcc-top .lcc-reset{position:static;min-height:2.6rem;padding:.2rem 0;margin-top:.1rem}
#lcc-app .lcc-detail{flex-direction:column;gap:0}
#lcc-app .lcc-detail .lcc-muted{text-align:left}
#lcc-app .lcc-lpbar{gap:.3rem}
#lcc-app .lcc-todorow{flex-wrap:wrap;row-gap:.1rem}
#lcc-app .lcc-todorow b{min-width:0;flex-basis:100%}
#lcc-app .lcc-todorow span:not(.lcc-chev){flex:1 1 0}
#lcc-app .lcc-alltotals-grid{grid-template-columns:1fr 1fr;font-size:.82rem}
#lcc-app .lcc-ranks.two{grid-template-columns:1fr}
#lcc-app .lcc-rcol.second .lcc-rhead{display:none}
#lcc-app .lcc-top>.lcc-grow{flex-basis:100%}
#lcc-app .lcc-top{justify-content:flex-end;gap:.2rem}
#lcc-app .lcc-nav{flex-wrap:wrap;row-gap:.35rem;padding:.4rem .5rem}
#lcc-app .lcc-navsteps{gap:.2rem;flex-wrap:wrap}
#lcc-app .lcc-navstep{width:1.75rem;height:1.75rem;font-size:.75rem}
#lcc-app .lcc-navcur{order:3;flex:1 1 auto}
#lcc-app .lcc-navsum{order:4;margin-left:auto}
#lcc-app .lcc-rhead2{display:none}
#lcc-app .lcc-export-btn{width:100%}
#lcc-app{font-size:1rem}
#lcc-app .lcc-card{padding:.9rem .85rem 1rem}
#lcc-app .lcc-arow{grid-template-columns:minmax(0,1fr) 7.9rem 1.9rem 2.1rem 2.1rem;column-gap:.25rem;row-gap:0}
#lcc-app .lcc-arow .lcc-aname{font-size:.86rem;overflow-wrap:anywhere;min-width:0}
#lcc-app .lcc-arow .lcc-stepper{gap:.15rem}
#lcc-app .lcc-ahead>span{font-size:.66rem}
#lcc-app .lcc-hd-lg{display:none}
#lcc-app .lcc-hd-sm{display:inline}
#lcc-app .lcc-aname .lcc-abbr{display:block;font-size:.72rem;line-height:1.1}
#lcc-app .lcc-attrline{grid-template-columns:repeat(4,minmax(0,1fr))}
#lcc-app .lcc-navlist{grid-template-columns:1fr;grid-auto-flow:row;grid-template-rows:none}
#lcc-app .lcc-facts{grid-template-columns:1fr;gap:0;border:1px solid var(--lcc-line);border-radius:8px;max-width:none}
#lcc-app .lcc-facts span{display:flex;justify-content:space-between;align-items:baseline;border:0;border-bottom:1px solid var(--lcc-line);border-radius:0;padding:.45rem .7rem}
#lcc-app .lcc-facts span:last-child{border-bottom:0}
#lcc-app .lcc-filters{display:grid;grid-template-columns:1fr 1fr;gap:.5rem}
#lcc-app .lcc-filters #lcc-q{grid-column:1/-1}
#lcc-app .lcc-filters .lcc-toggle{width:100%}
#lcc-app .lcc-tgroup>summary{padding-top:.35rem;padding-bottom:.35rem}
#lcc-app .lcc-arow .lcc-alimit{display:none}
#lcc-app .lcc-ranks{grid-template-columns:1fr}
#lcc-app .lcc-sbtn{width:2.75rem;height:2.75rem}
#lcc-app .lcc-add{width:2.5rem;height:2.5rem}
#lcc-app .lcc-talent .lcc-tname{min-height:2.5rem}
#lcc-app .lcc-stats{grid-template-columns:repeat(2,minmax(0,1fr))}
#lcc-app .lcc-saves{grid-template-columns:repeat(2,minmax(0,1fr))}
#lcc-app .lcc-mlimit{display:block}
#lcc-app .lcc-talent{grid-template-columns:2.5rem 1fr}
#lcc-app .lcc-cost-pill{grid-column:2;justify-self:start}
#lcc-app button.lcc-chip{min-height:2.5rem;font-size:.92rem}
#lcc-app .lcc-reset{align-self:flex-end;min-height:2.2rem}
}
@media (max-width:600px){
#lcc-app .lcc-top{position:relative;padding-top:0}
#lcc-app .lcc-top .lcc-reset{position:absolute;top:-.45rem;right:0;min-height:2.2rem;margin:0;padding:.2rem 0;align-self:auto}
}
#lcc-app .lcc-attrbox{padding:.45rem .25rem .5rem .25rem}
#lcc-app .lcc-attrbox>b{font-size:1.25rem;line-height:1.25}
#lcc-app .lcc-attrbox .lcc-savev{display:flex;flex-direction:column;align-items:center;gap:.05rem;margin-top:.4rem;padding:.4rem 0 0 0;font-size:.7rem;text-transform:uppercase;letter-spacing:.05em}
#lcc-app .lcc-attrbox .lcc-savev b{font-size:1.1rem;margin:0;text-transform:none;letter-spacing:0;line-height:1.2;font-variant-numeric:tabular-nums}
#lcc-app .lcc-boxrow{grid-template-columns:minmax(0,3fr) minmax(0,1fr)}
#lcc-app .lcc-corestats{grid-template-columns:repeat(4,minmax(0,1fr));margin:0 0 .8rem 0}
#lcc-app .lcc-resbox{margin:0 0 .8rem 0}
#lcc-app .lcc-resbox .lcc-boxh a.lcc-link{color:var(--darkgray)}
#lcc-app .lcc-resgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(9.5rem,1fr));gap:.5rem 1rem;margin-top:.2rem}
#lcc-app .lcc-weapons{margin:0 0 .8rem 0}
#lcc-app .lcc-specials{margin-top:0}
#lcc-app .lcc-specials>.lcc-boxh{margin-bottom:.1rem}
#lcc-app .lcc-specv{display:flex;flex-direction:column;min-width:0}
#lcc-app .lcc-spect{font-size:.76rem;color:var(--lcc-muted);line-height:1.25}
#lcc-app .lcc-spect a.lcc-link{color:var(--lcc-muted)}
#lcc-app .lcc-specv b{font-size:1.25rem;margin-left:0;line-height:1.25}
@media (max-width:760px){
#lcc-app .lcc-corestats{grid-template-columns:repeat(2,minmax(0,1fr))}
}
@media (max-width:600px){
#lcc-app .lcc-boxrow{grid-template-columns:1fr}
#lcc-app .lcc-resgrid{grid-template-columns:repeat(2,minmax(0,1fr))}
#lcc-app .lcc-attrbox .lcc-savev{flex-direction:row;justify-content:center;gap:.35rem;align-items:baseline}
}
#lcc-app .lcc-ana{display:flex;flex-direction:column;gap:.7rem}
#lcc-app .lcc-anbox{border:1px solid var(--lcc-line);border-radius:8px;padding:.6rem .9rem .7rem .9rem;background:var(--light);min-width:0}
#lcc-app .lcc-ansent{border-left:4px solid var(--secondary)}
#lcc-app .lcc-antext{font-size:1.15rem;line-height:1.45;margin:.05rem 0 0 0}
#lcc-app .lcc-antext b{color:var(--secondary);font-weight:700}
#lcc-app .lcc-anhead{display:flex;justify-content:space-between;align-items:baseline;gap:.3rem .8rem;flex-wrap:wrap}
#lcc-app .lcc-anhead .lcc-boxh{margin-bottom:.2rem}
#lcc-app .lcc-anbar{display:flex;height:1.5rem;border-radius:6px;overflow:hidden;margin:.45rem 0 .55rem 0;background:color-mix(in srgb,var(--darkgray) 8%,transparent)}
#lcc-app .lcc-anbar>span{display:block;height:100%}
#lcc-app .lcc-anbar>span+span{border-left:2px solid var(--light)}
#lcc-app .lcc-anlegend{display:flex;flex-wrap:wrap;gap:.3rem 1.1rem;font-size:.9rem}
#lcc-app .lcc-anlegend>span{white-space:nowrap}
#lcc-app .lcc-anlegend i{display:inline-block;width:.8rem;height:.8rem;border-radius:3px;margin-right:.4rem;vertical-align:-.08em}
#lcc-app .lcc-anlegend b{font-weight:600;color:var(--lcc-muted);margin-left:.15rem;font-variant-numeric:tabular-nums}
#lcc-app .lcc-anlegcol{flex-direction:column;gap:.3rem}
#lcc-app .lcc-anfoot{font-size:.8rem;color:var(--lcc-muted);margin:.5rem 0 0 0;line-height:1.4}
#lcc-app .lcc-anskip{margin-top:.25rem}
#lcc-app .lcc-anskip summary{font-size:.8rem;color:var(--lcc-warn);cursor:pointer;min-height:1.8rem;display:list-item}
#lcc-app .lcc-anskip p{font-size:.8rem;margin:.15rem 0 0 0;color:var(--lcc-muted)}
#lcc-app .lcc-angrid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.25fr);gap:.7rem}
#lcc-app .lcc-donutwrap{display:flex;align-items:center;gap:1rem;flex-wrap:wrap;margin-top:.4rem}
#lcc-app .lcc-donutwrap svg{flex:none}
#lcc-app .lcc-donutn{font-size:26px;font-weight:700;fill:var(--darkgray)}
#lcc-app .lcc-donutl{font-size:12px;fill:var(--lcc-muted)}
#lcc-app .lcc-radar{width:100%;max-width:420px;display:block;margin:.1rem auto 0 auto;overflow:visible}
#lcc-app .lcc-radgrid{fill:none;stroke:color-mix(in srgb,var(--darkgray) 20%,transparent);stroke-width:.9}
#lcc-app .lcc-radshape{fill:var(--secondary);fill-opacity:.18;stroke:var(--secondary);stroke-width:2;stroke-linejoin:round}
#lcc-app .lcc-raddot{fill:var(--secondary);stroke:var(--light);stroke-width:1.5}
#lcc-app .lcc-radlbl{font-size:14px;fill:var(--lcc-muted)}
#lcc-app .lcc-radlbl.top{fill:var(--darkgray);font-weight:700}
#lcc-app .lcc-radlbl.low{fill:var(--lcc-warn)}
@media (max-width:760px){
#lcc-app .lcc-angrid{grid-template-columns:1fr}
}
@media (max-width:600px){
#lcc-app .lcc-antext{font-size:1.05rem}
#lcc-app .lcc-radlbl{font-size:17px}
}
#lcc-app .lcc-ecbox .lcc-armv{margin-top:.2rem}
#lcc-app .lcc-specials .lcc-boxh{margin-bottom:.15rem}
#lcc-app .lcc-ancover{font-size:.82rem;color:var(--lcc-warn);margin:.35rem 0 0 0}
#lcc-app .lcc-weapons{display:block;margin:0 0 .8rem 0}
#lcc-app .lcc-wrow{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1fr) minmax(0,1fr);gap:.3rem 1rem;align-items:start;padding:.4rem 0;border-top:1px solid var(--lcc-line)}
#lcc-app .lcc-weapons>.lcc-boxh+.lcc-wrow{border-top:0}
#lcc-app .lcc-wname{font-weight:700;padding-top:.85rem}
#lcc-app .lcc-wname a.lcc-link{color:var(--darkgray)}
#lcc-app .lcc-wv{display:flex;flex-direction:column;min-width:0}
#lcc-app .lcc-wv>b{font-size:1.25rem;line-height:1.25}
#lcc-app .lcc-wv small{font-size:.76rem;color:var(--lcc-muted)}
#lcc-app .lcc-wdmg{font-size:.95rem;line-height:1.3;padding-top:.15rem}
#lcc-app .lcc-stat{display:flex;flex-direction:column;justify-content:flex-start}
#lcc-app .lcc-resgrid{grid-template-columns:repeat(auto-fit,minmax(9.5rem,1fr))}
#lcc-app .lcc-filters .lcc-toggle{white-space:nowrap}
#lcc-app #lcc-treebtn{display:inline-flex;gap:.5rem;flex-wrap:wrap}
@media (min-width:601px){
#lcc-app .lcc-npc{grid-template-columns:minmax(0,1.25fr) minmax(0,.8fr) minmax(0,1.1fr) minmax(0,1.4fr) 5.6rem}
#lcc-app .lcc-npchead>span{white-space:nowrap;font-size:.7rem;letter-spacing:.01em}
}
#lcc-app .lcc-angrid{grid-template-columns:minmax(0,.9fr) minmax(0,1.1fr)}
#lcc-app .lcc-donutwrap{flex-wrap:nowrap;gap:.9rem}
#lcc-app .lcc-anlegcol{font-size:.86rem}
#lcc-app .lcc-radar{max-width:460px}
@media (max-width:600px){
#lcc-app .lcc-wrow{grid-template-columns:1fr 1fr}
#lcc-app .lcc-wname{grid-column:1/-1;padding-top:0}
#lcc-app .lcc-talent{grid-template-columns:2.5rem minmax(0,1fr) auto}
#lcc-app .lcc-talent>.lcc-cost-pill{grid-column:3;justify-self:end;align-self:start;margin-top:.45rem}
#lcc-app .lcc-filters{grid-template-columns:1fr 1fr 1fr}
#lcc-app #lcc-treebtn{display:contents}
#lcc-app .lcc-filters .lcc-toggle{padding-left:.3rem;padding-right:.3rem;font-size:.86rem}
#lcc-app .lcc-subhead .lcc-muted{font-size:.82rem}
#lcc-app .lcc-radlbl{font-size:15px}
#lcc-app .lcc-donutwrap{flex-wrap:wrap}
}
#lcc-app .lcc-angrid{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}
#lcc-app .lcc-angrid>.lcc-anbox:first-child{display:flex;flex-direction:column}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap{flex:none;justify-content:flex-start;margin-top:.6rem}
#lcc-app .lcc-angrid{align-items:start}
#lcc-app .lcc-radlbl{font-size:15px}
@media (max-width:760px){#lcc-app .lcc-angrid{grid-template-columns:1fr}}
@media (max-width:600px){#lcc-app .lcc-radlbl{font-size:16px}#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap{justify-content:flex-start}}
#lcc-app .lcc-radlbl{font-size:17px}
#lcc-app .lcc-wname{padding-top:0;align-self:start}
#lcc-app .lcc-wrow{grid-template-columns:minmax(0,1fr) minmax(0,1fr) minmax(0,1.4fr)}
@media (max-width:600px){
#lcc-app .lcc-radlbl{font-size:17px}
#lcc-app .lcc-wrow{grid-template-columns:1fr 1fr}
#lcc-app .lcc-filters{grid-template-columns:1fr 1fr}
#lcc-app .lcc-filters .lcc-toggle{padding-left:.75rem;padding-right:.75rem;font-size:.9rem}
}
#lcc-app .lcc-tgroup[open]>summary .lcc-tprev{display:none}
#lcc-app .lcc-rname a.lcc-link{font-weight:400}
#lcc-app .lcc-rank.inc{grid-template-columns:minmax(0,1fr) 6.6rem 2.6rem 2.6rem;gap:.3rem}
#lcc-app .lcc-ranks.two .lcc-rank.inc .lcc-rname .lcc-abbr{display:block;font-size:.72rem;line-height:1.1}
#lcc-app .lcc-rinc{text-align:center;font-variant-numeric:tabular-nums;color:var(--lcc-ok);font-weight:600}
#lcc-app .lcc-rinc.none{color:var(--lcc-muted);font-weight:400;opacity:.6}
#lcc-app .lcc-rhead.inc span:nth-child(3){text-align:center}
#lcc-app .lcc-ranks.two .lcc-rhead.inc .lcc-hd-lg{display:none}
#lcc-app .lcc-ranks.two .lcc-rhead.inc .lcc-hd-sm{display:inline}
@media (max-width:600px){
#lcc-app .lcc-rank.inc{grid-template-columns:minmax(0,1fr) 7.9rem 2.3rem 2.5rem;gap:.25rem}
}
#lcc-app .lcc-angrid{align-items:stretch}
#lcc-app .lcc-angrid>.lcc-anbox{display:flex;flex-direction:column}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap{flex:1 1 auto;justify-content:center;align-items:center;margin-top:.4rem}
#lcc-app .lcc-angrid>.lcc-anbox .lcc-radar{flex:1 1 auto}
#lcc-app .lcc-hbars{display:flex;flex-direction:column;gap:.45rem;margin-top:.55rem}
#lcc-app .lcc-hbar{display:grid;grid-template-columns:minmax(6rem,11rem) minmax(0,1fr);gap:.8rem;align-items:center}
#lcc-app .lcc-hbl{text-align:right;font-size:.92rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#lcc-app .lcc-hbt{display:flex;align-items:center;gap:.5rem;min-width:0}
#lcc-app .lcc-hbf{display:block;height:1.55rem;border-radius:3px;min-width:4px;flex:none}
#lcc-app .lcc-hbv{font-weight:700;font-size:.9rem;white-space:nowrap;font-variant-numeric:tabular-nums}
#lcc-app .lcc-hbv small{font-weight:400;color:var(--lcc-muted);margin-left:.15rem}
#lcc-app .lcc-hbt{position:relative}
@media (max-width:600px){
#lcc-app .lcc-hbar{grid-template-columns:minmax(0,7.5rem) minmax(0,1fr);gap:.5rem}
#lcc-app .lcc-hbl{font-size:.85rem}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap{justify-content:flex-start}
}
#lcc-app .lcc-toast{position:fixed;left:50%;bottom:1.2rem;z-index:1000;transform:translate(-50%,1.5rem);opacity:0;visibility:hidden;pointer-events:none;display:flex;align-items:flex-start;gap:.6rem;max-width:min(36rem,calc(100vw - 1.5rem));width:max-content;padding:.7rem .55rem .7rem 1rem;border-radius:10px;background:var(--dark);color:var(--light);box-shadow:0 6px 24px rgba(0,0,0,.22);font-size:.95rem;line-height:1.4;transition:opacity .2s,transform .2s,visibility 0s linear .2s}
#lcc-app .lcc-toast.show{opacity:1;visibility:visible;pointer-events:auto;transform:translate(-50%,0);transition:opacity .2s,transform .2s}
#lcc-app .lcc-toastmsg{flex:1 1 auto;padding-top:.2rem;min-width:0}
#lcc-app .lcc-toastmsg b{color:inherit}
#lcc-app .lcc-toast .lcc-linkbtn{color:var(--light);font-weight:700;text-decoration:underline;text-underline-offset:2px;margin-left:.2rem}
#lcc-app .lcc-toastwarn{display:inline}
#lcc-app .lcc-toastx{flex:none;width:2.2rem;height:2.2rem;border:0;border-radius:6px;background:transparent;color:var(--light);font-size:1.4rem;line-height:1;cursor:pointer;opacity:.85}
#lcc-app .lcc-toastx:hover,#lcc-app .lcc-toastx:focus-visible{opacity:1;background:color-mix(in srgb,var(--light) 18%,transparent)}
@media (prefers-reduced-motion:reduce){#lcc-app .lcc-toast,#lcc-app .lcc-toast.show{transition:none}}
@media (max-width:600px){#lcc-app .lcc-toast{bottom:.75rem;width:calc(100vw - 1.5rem);font-size:.9rem}}
#lcc-app #lcc-check:not(:empty){margin-bottom:1rem}
#lcc-app .lcc-export-btn{margin-top:.25rem}
#lcc-app .lcc-spec{grid-template-columns:minmax(0,1fr) minmax(0,2.1fr);align-items:start}
#lcc-app .lcc-speccells{display:grid;grid-template-columns:repeat(auto-fill,minmax(9.5rem,1fr));gap:.4rem 1rem}
@media (max-width:600px){#lcc-app .lcc-spec{grid-template-columns:1fr}#lcc-app .lcc-speccells{grid-template-columns:1fr 1fr}}
#lcc-app .lcc-ranks:not(.two) .lcc-rank.inc{grid-template-columns:minmax(0,1fr) 6.6rem 5.2rem 3rem}
@media (max-width:600px){#lcc-app .lcc-ranks:not(.two) .lcc-rank.inc{grid-template-columns:minmax(0,1fr) 7.9rem 2.3rem 2.5rem}#lcc-app .lcc-ranks:not(.two) .lcc-rhead.inc .lcc-hd-lg{display:none}#lcc-app .lcc-ranks:not(.two) .lcc-rhead.inc .lcc-hd-sm{display:inline}}
#lcc-app .lcc-packbox{margin:.4rem 0 1rem 0;border:1px solid var(--lcc-line);border-radius:8px;background:var(--light)}
#lcc-app .lcc-packbox>summary{cursor:pointer;padding:.6rem .9rem;min-height:2.75rem;display:list-item}
#lcc-app .lcc-packsum{font-weight:700}
#lcc-app .lcc-packok{font-size:.88rem;color:var(--lcc-ok);font-weight:600}
#lcc-app .lcc-packbox>.lcc-hint{margin:0 .9rem .4rem .9rem}
#lcc-app .lcc-packs{display:flex;flex-direction:column;margin:0 .9rem .6rem .9rem}
#lcc-app .lcc-pack{display:grid;grid-template-columns:minmax(0,1fr) auto auto;gap:.3rem .9rem;align-items:center;padding:.55rem 0;border-top:1px solid var(--lcc-line)}
#lcc-app .lcc-packmain{display:flex;flex-direction:column;min-width:0}
#lcc-app .lcc-packname{font-weight:600}
#lcc-app .lcc-packname a.lcc-link{color:var(--darkgray)}
#lcc-app .lcc-packname .lcc-pill{margin-left:.35rem;font-size:.75rem}
#lcc-app .lcc-packlist{font-size:.83rem;color:var(--lcc-muted);line-height:1.4}
#lcc-app .lcc-packprice{font-variant-numeric:tabular-nums;white-space:nowrap}
#lcc-app .lcc-packbtn{min-width:5.2rem}
@media (max-width:600px){#lcc-app .lcc-pack{grid-template-columns:minmax(0,1fr) auto}#lcc-app .lcc-packmain{grid-column:1/-1}}
#lcc-app button.lcc-rinc{border:0;background:transparent;padding:0;font:inherit;font-weight:700;color:var(--lcc-ok);cursor:pointer;text-decoration:underline dotted;text-underline-offset:3px;min-height:2.2rem;justify-self:center}
#lcc-app .lcc-rinc.none{color:var(--lcc-muted);font-weight:400;opacity:1}
#lcc-app .lcc-specn .lcc-muted{white-space:nowrap}
#lcc-app .lcc-specials>.lcc-boxh{border-bottom:0}
#lcc-app .lcc-npc.blank .lcc-npcdel{display:block;visibility:hidden}
@media (max-width:600px){#lcc-app .lcc-npc.blank .lcc-npcdel{display:none}}
#lcc-app .lcc-toast{background:var(--light);color:var(--darkgray);border:1px solid var(--lcc-line);border-left:4px solid var(--secondary);box-shadow:0 10px 30px rgba(0,0,0,.2),0 2px 6px rgba(0,0,0,.08)}
#lcc-app .lcc-toast .lcc-linkbtn{color:var(--secondary)}
#lcc-app .lcc-toastmsg b{color:var(--dark)}
#lcc-app .lcc-toastx{color:var(--darkgray)}
#lcc-app .lcc-toastx:hover,#lcc-app .lcc-toastx:focus-visible{background:color-mix(in srgb,var(--darkgray) 12%,transparent)}
#lcc-app .lcc-radar{max-width:none}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap svg{width:160px;height:160px}
#lcc-app .lcc-specials>.lcc-boxh+.lcc-spec{border-top:0}
@media (min-width:601px){#lcc-app .lcc-npc.blank>.lcc-npcf:nth-child(4){grid-column:4/6}#lcc-app .lcc-npcs.allblank .lcc-npchead>span:nth-child(4){grid-column:4/6}}
#lcc-app .lcc-npc.blank .lcc-npcdel{display:none}
#lcc-app .lcc-specn .lcc-muted{margin-left:0}
#lcc-app .lcc-pack{grid-template-columns:minmax(0,1fr) auto auto;grid-template-areas:"n p b" "l p b";gap:.15rem .9rem}
#lcc-app .lcc-packname{grid-area:n}
#lcc-app .lcc-packlist{grid-area:l}
#lcc-app .lcc-packprice{grid-area:p}
#lcc-app .lcc-packbtn{grid-area:b}
@media (max-width:600px){#lcc-app .lcc-pack{grid-template-columns:minmax(0,1fr) auto auto;grid-template-areas:"n p b" "l l l"}#lcc-app .lcc-packbtn{min-width:4.4rem}}
#lcc-app .lcc-spchoice{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.5fr);gap:.5rem .8rem;max-width:calc(100% - 7.5rem);margin-top:.35rem}
#lcc-app .lcc-spchoice label{margin-top:0}
#lcc-app .lcc-spmany{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:.4rem}
#lcc-app .lcc-spmany>label{grid-column:1/-1}
@media (max-width:600px){#lcc-app .lcc-spchoice{grid-template-columns:1fr;max-width:none}#lcc-app .lcc-spmany{grid-template-columns:1fr}}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap{flex:none;justify-content:flex-start;margin-top:.9rem}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap svg{width:170px;height:170px}
#lcc-app .lcc-packbox>summary .lcc-packok{margin-left:.7rem}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap svg{width:148px;height:148px}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap{gap:.8rem}
@media (max-width:600px){
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap{justify-content:center;flex-wrap:nowrap}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap svg{width:128px;height:128px}
#lcc-app .lcc-hbar{grid-template-columns:1fr;gap:.1rem}
#lcc-app .lcc-hbl{text-align:left}
#lcc-app .lcc-hbars{gap:.55rem}
}
#lcc-app .lcc-packbox>summary .lcc-packok{white-space:nowrap;display:inline-block}
@media (max-width:600px){#lcc-app .lcc-speccells .lcc-spect{min-height:2.5em;display:flex;align-items:flex-end}}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap{flex-direction:column;align-items:center;justify-content:flex-start;flex-wrap:nowrap;gap:.9rem;margin-top:.7rem}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap svg{width:170px;height:170px}
#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-anlegcol{flex-direction:row;flex-wrap:wrap;justify-content:center;gap:.35rem 1.1rem}
@media (max-width:600px){#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap{flex-direction:column;justify-content:flex-start}#lcc-app .lcc-angrid>.lcc-anbox:first-child .lcc-donutwrap svg{width:150px;height:150px}}
#lcc-app .lcc-spec{align-items:center}
#lcc-app .lcc-mtline{line-height:1.5}
#lcc-app .lcc-mtline>b{font-weight:700}
#lcc-app .lcc-mtmeta,#lcc-app .lcc-mtpick{font-style:italic;color:var(--lcc-muted);font-size:.9rem}
#lcc-app .lcc-mtpick.todo{color:var(--lcc-warn)}
#lcc-app .lcc-mtpick .lcc-linkbtn{font-style:italic}
#lcc-app .lcc-mthead{align-items:center}
#lcc-app .lcc-packitems{margin:.25rem 0 .1rem 0;padding-left:1.1rem;font-size:.84rem;color:var(--lcc-muted);columns:2;column-gap:1.2rem}
#lcc-app .lcc-packitems li{margin:0;break-inside:avoid}
#lcc-app .lcc-geartbl td.lcc-wt small,#lcc-app .lcc-geartbl td.r small{display:block;font-size:.75rem;color:var(--lcc-muted)}
#lcc-app .lcc-geartot td{border-top:2px solid var(--lcc-line)}
#lcc-app .lcc-geartot.over td b{color:var(--lcc-bad)}
@media (max-width:600px){#lcc-app .lcc-packitems{columns:1}}
#lcc-app .lcc-stsec{margin:1.1rem 0 0 0}
#lcc-app .lcc-stsec>h4{margin:0 0 .15rem 0}
#lcc-app .lcc-stsec>.lcc-hint{margin:0 0 .45rem 0}
#lcc-app #lcc-storywrap textarea{width:100%;box-sizing:border-box;font:inherit;font-size:.95rem;line-height:1.45;padding:.5rem .65rem;border:1px solid var(--lcc-line);border-radius:6px;background:var(--light);color:var(--darkgray);resize:none;overflow:hidden;field-sizing:content;min-height:2.75rem}
#lcc-app #lcc-storywrap textarea:focus{outline:2px solid color-mix(in srgb,var(--secondary) 55%,transparent);outline-offset:1px}
#lcc-app .lcc-trivia{display:grid;grid-template-columns:1fr 1fr;gap:.5rem 1rem}
#lcc-app .lcc-trow{display:flex;flex-direction:column;gap:.2rem;margin:0;font-size:.88rem;font-weight:600;color:var(--darkgray)}
#lcc-app .lcc-trow input{width:100%;margin:0;font-weight:400}
#lcc-app .lcc-stlist{display:flex;flex-direction:column;gap:.45rem}
#lcc-app .lcc-stitem{display:grid;grid-template-columns:1.6rem minmax(0,1fr) 2.4rem;gap:.4rem;align-items:start}
#lcc-app .lcc-stnum{font-weight:700;color:var(--lcc-muted);text-align:right;padding-top:.55rem;font-variant-numeric:tabular-nums}
#lcc-app .lcc-stdel{width:2.4rem;height:2.4rem;border:1px solid var(--lcc-line);border-radius:6px;background:transparent;color:var(--lcc-muted);font-size:1.25rem;line-height:1;cursor:pointer}
#lcc-app .lcc-stdel:hover{color:var(--lcc-bad);border-color:var(--lcc-bad)}
#lcc-app .lcc-stdel.ph{border:0;cursor:default}
#lcc-app .lcc-stadd{margin-top:.55rem}
#lcc-app .lcc-npcs2{display:flex;flex-direction:column;gap:.7rem;margin:.3rem 0 .7rem 0}
#lcc-app .lcc-npcc{border:1px solid var(--lcc-line);border-radius:8px;padding:.6rem .8rem .75rem .8rem;background:var(--light)}
#lcc-app .lcc-npchd{display:flex;justify-content:space-between;align-items:center;margin-bottom:.4rem}
#lcc-app .lcc-npcno{font-size:.76rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--lcc-muted)}
#lcc-app .lcc-npcc .lcc-npcdel{min-width:0;min-height:2.2rem;padding:.2rem .8rem}
#lcc-app .lcc-npcc.blank .lcc-npcdel{visibility:hidden}
#lcc-app .lcc-npcbody{display:grid;grid-template-columns:7.5rem minmax(0,1fr);gap:.8rem;align-items:start}
#lcc-app .lcc-npcfields{display:grid;grid-template-columns:1.2fr .9fr 1.1fr;gap:.45rem .6rem}
#lcc-app .lcc-npcfields .lcc-npcdesc{grid-column:1/-1}
#lcc-app .lcc-npcc .lcc-npcl{display:block;font-size:.78rem;font-weight:600;color:var(--lcc-muted);margin-bottom:.15rem}
#lcc-app .lcc-npcc .lcc-npcf{display:block;margin:0}
#lcc-app .lcc-npcc input[type=text]{width:100%;margin:0}
#lcc-app .lcc-npcpic{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:.15rem;width:7.5rem;height:9rem;border:1.5px dashed var(--lcc-line);border-radius:8px;cursor:pointer;color:var(--lcc-muted);font-size:.85rem;text-align:center;margin:0;position:relative;overflow:hidden}
#lcc-app .lcc-npcpic:hover{border-color:var(--secondary);color:var(--darkgray)}
#lcc-app .lcc-npcpic input{position:absolute;opacity:0;width:1px;height:1px}
#lcc-app .lcc-npcpic small{font-size:.75rem}
#lcc-app .lcc-npcpic.has{border:0;height:auto;cursor:default;gap:.25rem}
#lcc-app .lcc-npcpic.has img{width:7.5rem;height:9rem;object-fit:cover;border-radius:8px;border:1px solid var(--lcc-line)}
#lcc-app .lcc-npcpicbtns{display:flex;gap:.6rem;font-size:.82rem}
#lcc-app .lcc-npcpicbtns label{cursor:pointer;margin:0}
#lcc-app .lcc-npcpicbtns input{position:absolute;opacity:0;width:1px;height:1px}
@media (max-width:600px){
#lcc-app .lcc-trivia{grid-template-columns:1fr}
#lcc-app .lcc-npcbody{grid-template-columns:5.5rem minmax(0,1fr);gap:.6rem}
#lcc-app .lcc-npcpic,#lcc-app .lcc-npcpic.has img{width:5.5rem;height:6.6rem}
#lcc-app .lcc-npcfields{grid-template-columns:1fr}
#lcc-app .lcc-npcfields .lcc-npcdesc{grid-column:1/-1}
#lcc-app .lcc-stitem{grid-template-columns:1.2rem minmax(0,1fr) 2.4rem}
}
#lcc-app #lcc-storywrap textarea,#lcc-app #lcc-storywrap input[type=text]{font-weight:400}
#lcc-app .lcc-gmeta{display:none}
#lcc-app .lcc-geartbl{width:100%;table-layout:auto}
#lcc-app .lcc-geartbl td:first-child{overflow-wrap:anywhere;min-width:0}
@media (max-width:600px){
#lcc-app .lcc-geartbl .lcc-gw{display:none}
#lcc-app .lcc-gmeta{display:block;font-size:.8rem;color:var(--lcc-muted);margin-top:.1rem}
#lcc-app .lcc-geartot .lcc-gmeta{font-size:.88rem;color:var(--darkgray)}
#lcc-app .lcc-geartot.over .lcc-gmeta b{color:var(--lcc-bad)}
#lcc-app .lcc-npcbody{grid-template-columns:1fr}
#lcc-app .lcc-npcpic{width:100%;height:auto;min-height:3.4rem;flex-direction:row;gap:.5rem;justify-content:flex-start;padding:.5rem .7rem;box-sizing:border-box}
#lcc-app .lcc-npcpic.has{flex-direction:row;align-items:center;gap:.8rem;padding:0}
#lcc-app .lcc-npcpic.has img{width:4.5rem;height:5.4rem}
#lcc-app .lcc-npcpicbtns{flex-direction:column;gap:.35rem;align-items:flex-start}
#lcc-app .lcc-mthead{flex-wrap:nowrap;align-items:flex-start}
#lcc-app .lcc-mytalent:has(.lcc-copies) .lcc-mtname{flex-basis:auto}
#lcc-app .lcc-mtactions{flex:none}
#lcc-app .lcc-mytalent .lcc-remove{min-width:0;padding:.35rem .7rem;min-height:2.75rem}
}
#lcc-app .lcc-stdel.ph{display:none}
#lcc-app #lcc-storywrap textarea,#lcc-app #lcc-storywrap input[type=text]{font-size:.95rem}
#lcc-app #lcc-storywrap textarea::placeholder,#lcc-app #lcc-storywrap input::placeholder{color:color-mix(in srgb,var(--lcc-muted) 70%,transparent);font-style:italic}
#lcc-app .lcc-spec{grid-template-columns:30% minmax(0,1fr);align-items:start}
#lcc-app .lcc-speccells{grid-template-columns:repeat(2,minmax(0,1fr))}
#lcc-app .lcc-wrow{grid-template-columns:30% minmax(0,1fr) minmax(0,1fr)}
#lcc-app .lcc-wname{padding-top:0}
#lcc-app .lcc-boxsub{display:block;font-weight:400;font-size:.8rem;margin:.1rem 0 0 0}
#lcc-app .lcc-radring{font-size:11px;fill:var(--lcc-muted)}
#lcc-app .lcc-corestats{grid-template-columns:repeat(5,minmax(0,1fr))}
@media (max-width:760px){#lcc-app .lcc-corestats{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media (max-width:600px){#lcc-app .lcc-spec{grid-template-columns:1fr}#lcc-app .lcc-wrow{grid-template-columns:1fr 1fr}}
#lcc-app .lcc-anbox .lcc-anhead{justify-content:center;text-align:center}
#lcc-app .lcc-anbox>.lcc-boxh,#lcc-app .lcc-ansent>.lcc-boxh{display:block;text-align:center}
#lcc-app .lcc-sgrid{display:grid;grid-template-columns:minmax(0,1.1fr) repeat(var(--n),minmax(0,1fr));column-gap:1rem;align-items:start}
#lcc-app .lcc-sgrid>*{padding:.5rem 0;border-top:1px solid var(--lcc-line);min-width:0}
#lcc-app .lcc-sgrid>.lcc-sh{font-size:.72rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--lcc-muted);border-top:0;padding:.2rem 0 .3rem 0}
#lcc-app .lcc-sh.c,#lcc-app .lcc-sv{text-align:center}
#lcc-app .lcc-sname{padding-top:.75rem}
#lcc-app .lcc-sname b a.lcc-link,#lcc-app .lcc-sname b{color:var(--darkgray)}
#lcc-app .lcc-sv{display:flex;flex-direction:column;gap:.35rem;align-items:center}
#lcc-app .lcc-sv.none{color:var(--lcc-muted);padding-top:.75rem}
#lcc-app .lcc-svi{display:flex;flex-direction:column;align-items:center}
#lcc-app .lcc-svi>b{font-size:1.25rem;line-height:1.25}
#lcc-app .lcc-svi>small{font-size:.74rem;color:var(--lcc-muted)}
#lcc-app .lcc-svl{font-size:.74rem;color:var(--lcc-muted)}
#lcc-app .lcc-svl a.lcc-link{color:var(--lcc-muted)}
@media (max-width:600px){
#lcc-app .lcc-sgrid{grid-template-columns:repeat(var(--n),minmax(0,1fr));column-gap:.5rem}
#lcc-app .lcc-sgrid>.lcc-sh:first-child{display:none}
#lcc-app .lcc-sname{grid-column:1/-1;padding:.6rem 0 0 0}
#lcc-app .lcc-sname+.lcc-sv,#lcc-app .lcc-sname~.lcc-sv{border-top:0}
#lcc-app .lcc-sh.c{font-size:.66rem}
}
#lcc-app #lcc-storywrap textarea[rows="2"]{min-height:calc(2.9em + 1rem + 2px)}
#lcc-app #lcc-storywrap textarea[rows="3"]{min-height:calc(4.35em + 1rem + 2px)}
#lcc-app #lcc-storywrap textarea[rows="10"]{min-height:calc(14.5em + 1rem + 2px)}
#lcc-app .lcc-hint code,#lcc-app .lcc-dropzone code{font-family:var(--codeFont,ui-monospace,monospace);font-size:.88em;padding:.05rem .32rem;border-radius:4px;background:color-mix(in srgb,var(--darkgray) 10%,transparent);color:var(--darkgray);white-space:nowrap}
#lcc-app .lcc-lpcell.lcc-neutral b{color:var(--darkgray)}
#lcc-app .lcc-stat{min-width:0}
#lcc-app .lcc-stat .lcc-calc{overflow-wrap:break-word}
#lcc-app .lcc-npcpicbtns .lcc-smallbtn{min-width:0;min-height:2.2rem;height:auto;padding:.2rem .6rem;font-size:.8rem}
@media (min-width:601px){#lcc-app .lcc-npcpicbtns{flex-direction:column;gap:.3rem;width:7.5rem}#lcc-app .lcc-npcpicbtns .lcc-smallbtn{width:100%}}
@media (max-width:600px){
#lcc-app .lcc-npcfields{grid-template-columns:1fr 1fr}
#lcc-app .lcc-npcfields>.lcc-npcf:first-child{grid-column:1/-1}
#lcc-app #lcc-storywrap .lcc-npcdesc textarea[rows="3"]{min-height:calc(2.9em + 1rem + 2px)}
#lcc-app .lcc-mtline .lcc-mtmeta{display:block;font-size:.85rem}
#lcc-app .lcc-mtline .lcc-mtdot{display:none}
#lcc-app .lcc-mtline .lcc-mtpick{display:block;font-size:.85rem}
}
#lcc-app .lcc-mytalent .lcc-remove{min-width:0;padding:.2rem .8rem;min-height:2.2rem;font-weight:500}
#lcc-app .lcc-npcpicbtns .lcc-smallbtn{white-space:nowrap;box-sizing:border-box}
#lcc-app button.lcc-remove,#lcc-app .lcc-filebtn,#lcc-app .lcc-stdel{border-radius:999px}
#lcc-app .lcc-dropzone b{font-size:1rem;letter-spacing:normal;line-height:1.35}
#lcc-app .lcc-dropzone span{font-weight:400;line-height:1.35}
@media (max-width:600px){#lcc-app .lcc-mytalent .lcc-remove{min-height:2.75rem}}
#lcc-app .lcc-choicebox{margin:.45rem 0 .1rem 0;padding:.55rem .75rem .7rem .75rem;border-radius:8px;background:color-mix(in srgb,var(--darkgray) 4%,var(--light));border:1px solid var(--lcc-line)}
#lcc-app .lcc-choicebox label:first-of-type{margin-top:0}
#lcc-app .lcc-choicebox select{max-width:100%}
#lcc-app .lcc-sgrid{column-gap:0}
#lcc-app .lcc-sgrid>*{padding-left:.5rem;padding-right:.5rem}
#lcc-app .lcc-sgrid>.lcc-sh:first-child,#lcc-app .lcc-sgrid>.lcc-sname{padding-left:0}
#lcc-app .lcc-npcpic:not(.has){border:2px dashed color-mix(in srgb,var(--darkgray) 25%,transparent);color:var(--darkgray)}
#lcc-app .lcc-npcpic:not(.has) small{color:var(--lcc-muted)}
#lcc-app .lcc-geartbl td{vertical-align:top}
#lcc-app .lcc-geartbl td.n{vertical-align:top}
#lcc-app button.lcc-tgh.lcc-tgh-locked{color:var(--lcc-muted)}
#lcc-app button.lcc-tgh.lcc-tgh-locked>span:last-child{font-weight:500}
#lcc-app .lcc-choicebox .lcc-spchoice{max-width:none;grid-template-columns:minmax(0,1fr) minmax(0,1fr);margin-top:0}
#lcc-app .lcc-choicebox .lcc-spchoice select{width:100%}
@media (max-width:600px){#lcc-app .lcc-choicebox .lcc-spchoice{grid-template-columns:1fr}}
#lcc-app .lcc-wrow{grid-template-columns:minmax(0,1.1fr) repeat(3,minmax(0,1fr));column-gap:0}
#lcc-app .lcc-wrow>*{padding-left:.5rem;padding-right:.5rem}
#lcc-app .lcc-wrow>.lcc-wname{padding-left:0}
#lcc-app .lcc-wrow>.lcc-wv{align-items:center;text-align:center}
#lcc-app .lcc-wprops{display:block;font-weight:400;font-size:.78rem;color:var(--lcc-muted);margin-top:.25rem;line-height:1.35}
#lcc-app .lcc-wprops .lcc-spect{display:block}
#lcc-app .lcc-wprops a.lcc-link{color:var(--lcc-muted)}
@media (max-width:600px){#lcc-app .lcc-wrow{grid-template-columns:repeat(3,minmax(0,1fr))}#lcc-app .lcc-wrow>.lcc-wname{grid-column:1/-1;padding-right:0}#lcc-app .lcc-wrow>.lcc-wv{padding-left:.2rem;padding-right:.2rem}}
#lcc-app .lcc-npcrow1{grid-column:1/-1;display:flex;align-items:flex-end;gap:.6rem}
#lcc-app .lcc-npcrow1>.lcc-npcf{flex:1 1 auto;min-width:0}
#lcc-app .lcc-npcrow1>.lcc-npcdel{flex:none;min-height:2.6rem}
#lcc-app .lcc-npcfields{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}
#lcc-app .lcc-npcpic.has{position:relative;display:block;width:7.5rem;height:9rem;padding:0}
#lcc-app .lcc-npcimg{display:block;cursor:pointer;margin:0;position:relative}
#lcc-app .lcc-npcimg img{display:block}
#lcc-app .lcc-npcimg:hover img,#lcc-app .lcc-npcimg:focus-within img{outline:2px solid var(--secondary);outline-offset:1px}
#lcc-app .lcc-npcimg input{position:absolute;opacity:0;width:1px;height:1px}
#lcc-app button.lcc-npcx{position:absolute;top:.3rem;right:.3rem;width:1.9rem;height:1.9rem;min-width:0;min-height:0;padding:0;border-radius:999px;border:1px solid color-mix(in srgb,var(--darkgray) 25%,transparent);background:color-mix(in srgb,var(--light) 88%,transparent);color:var(--darkgray);font-size:1.15rem;line-height:1;cursor:pointer;display:flex;align-items:center;justify-content:center}
#lcc-app button.lcc-npcx:hover{background:var(--light);border-color:var(--darkgray)}
@media (max-width:600px){
#lcc-app .lcc-npcpic.has{width:5.5rem;height:6.6rem}
#lcc-app .lcc-npcpic.has img{width:5.5rem;height:6.6rem}
#lcc-app .lcc-npcfields{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}
#lcc-app .lcc-npcrow1>.lcc-npcdel{min-height:2.75rem;padding:.2rem .7rem}
#lcc-app button.lcc-npcx{width:2.2rem;height:2.2rem}
#lcc-app .lcc-npcpic:not(.has){justify-content:center}
}
#lcc-app .lcc-arow,#lcc-app .lcc-arow.lcc-ahead{padding-bottom:.35rem}
#lcc-app .lcc-arow .lcc-aname{display:flex;align-items:center;justify-content:space-between;gap:.6rem;min-width:0}
#lcc-app .lcc-arow .lcc-aname .lcc-cost{position:static;display:inline;text-align:right;white-space:nowrap;margin:0}
@media (max-width:600px){#lcc-app .lcc-arow .lcc-aname{flex-direction:column;align-items:flex-start;justify-content:center;gap:.05rem}#lcc-app .lcc-arow .lcc-aname .lcc-cost{text-align:left;white-space:normal;font-size:.72rem}}
#lcc-app .lcc-packbox>h4.lcc-packsum{margin:0;padding:.75rem .9rem .25rem .9rem;font-size:1rem}
#lcc-app .lcc-lpnote{margin:.35rem 0 0 0}
@media (min-width:601px){#lcc-app .lcc-wrow{grid-template-columns:minmax(0,1.1fr) minmax(0,.8fr) minmax(0,1.4fr) minmax(0,.8fr)}}
@media (max-width:500px){
#lcc-app .lcc-wrow{display:block}
#lcc-app .lcc-wrow>.lcc-wname{display:block;margin-bottom:.25rem}
#lcc-app .lcc-wrow>.lcc-wv{display:grid;grid-template-columns:5rem minmax(0,1fr);align-items:baseline;text-align:left;padding:.15rem 0;column-gap:.5rem}
#lcc-app .lcc-wrow>.lcc-wv>.lcc-spect{grid-row:1/span 2}
#lcc-app .lcc-wrow>.lcc-wv>b{font-size:1.1rem}
#lcc-app .lcc-wrow>.lcc-wv>small{grid-column:2}
}
#lcc-app .lcc-npcc.blank .lcc-npcdel{display:none}
#lcc-app .lcc-npcpic.has{overflow:visible}
#lcc-app button.lcc-npcx{top:-.55rem;right:-.55rem;width:1.6rem;height:1.6rem;font-size:1rem;box-shadow:0 1px 3px rgba(0,0,0,.15);background:var(--light)}
@media (max-width:600px){
#lcc-app .lcc-npcpic:not(.has){width:5.5rem;height:6.6rem;min-height:0;flex-direction:column;justify-content:center;padding:0;text-align:center}
#lcc-app button.lcc-npcx{width:2rem;height:2rem;top:-.6rem;right:-.6rem}
#lcc-app .lcc-rank .lcc-rname{overflow-wrap:anywhere;min-width:0;padding-right:.35rem}
#lcc-app .lcc-filters{grid-template-columns:1fr 1fr}
#lcc-app .lcc-filters>.lcc-toggle[data-act="locked"]{grid-column:1/-1}
#lcc-app .lcc-filters #lcc-treebtn .lcc-toggle{font-size:.84rem;padding-left:.3rem;padding-right:.3rem}
}
@media (max-width:600px){#lcc-app #lcc-treebtn{display:contents}}
#lcc-app .lcc-shopbox{margin-top:1rem;border-top:0;padding-top:0}
#lcc-app h4.lcc-shoph{margin:0 0 .5rem 0;font-size:1rem}
#lcc-app #lcc-cart{margin-top:1.1rem}
#lcc-app .lcc-shoptbl{width:100%;border-collapse:collapse}
#lcc-app .lcc-shoptbl td{padding:.3rem .4rem;vertical-align:middle;border-bottom:1px solid var(--lcc-line)}
#lcc-app .lcc-shoptbl td.lcc-addcell{width:2.75rem;padding-left:0}
#lcc-app .lcc-shoptbl .lcc-shopwt{width:5.5rem;white-space:nowrap;color:var(--lcc-muted);font-size:.9rem}
#lcc-app .lcc-shoptbl .lcc-shopcost{width:5rem;white-space:nowrap}
#lcc-app .lcc-shopinfo{font-size:.82rem}
#lcc-app .lcc-shoptbl td.r{text-align:right}
@media (max-width:600px){#lcc-app .lcc-shoptbl .lcc-shopwt{width:4.4rem;font-size:.82rem}#lcc-app .lcc-shoptbl .lcc-shopcost{width:3.8rem}#lcc-app .lcc-shoptbl td{padding:.3rem .25rem}}
@media (min-width:601px){#lcc-app .lcc-wrow{grid-template-columns:minmax(0,1.1fr) minmax(0,.8fr) minmax(0,.8fr) minmax(0,1.4fr)}}
#lcc-app .lcc-rname .lcc-abbr,#lcc-app .lcc-ranks.two .lcc-rank.inc .lcc-rname .lcc-abbr{display:inline;font-size:.78rem;line-height:inherit;white-space:nowrap;margin-left:.15rem}
#lcc-app .lcc-weapons{margin-top:.75rem}
#lcc-app .lcc-whead{font-size:.72rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--lcc-muted);padding:.2rem 0 .3rem 0;border-top:0}
#lcc-app .lcc-whead>span:not(:first-child){text-align:center}
#lcc-app .lcc-weapons>.lcc-whead+.lcc-wrow{border-top:1px solid var(--lcc-line)}
@media (min-width:501px){#lcc-app .lcc-wrow:not(.lcc-whead) .lcc-wv>.lcc-spect{display:none}#lcc-app .lcc-wrow:not(.lcc-whead)>.lcc-wname{padding-top:.2rem}}
@media (max-width:500px){#lcc-app .lcc-whead{display:none}}
#lcc-app .lcc-packqty{display:inline-flex;align-items:center;gap:.6rem}
#lcc-app button.lcc-remove{color:var(--darkgray)}
#lcc-app #lcc-shop details>summary{list-style:none;display:flex;justify-content:space-between;align-items:center;font-size:.76rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--darkgray);padding:.55rem 0;border-bottom:2px solid var(--lcc-line);cursor:pointer;min-height:2.4rem;box-sizing:border-box}
#lcc-app #lcc-shop details>summary::-webkit-details-marker{display:none}
#lcc-app #lcc-shop details>summary::before{content:"";display:inline-block;width:0;height:0;border-left:5px solid currentColor;border-top:4px solid transparent;border-bottom:4px solid transparent;margin-right:.55rem;transition:transform .15s}
#lcc-app #lcc-shop details[open]>summary::before{transform:rotate(90deg)}
#lcc-app #lcc-shop details>summary>.lcc-muted{margin-left:auto;text-transform:none;letter-spacing:0;font-weight:500}
@media (max-width:600px){
#lcc-app .lcc-npcbody{grid-template-columns:4.4rem minmax(0,1fr);gap:.6rem}
#lcc-app .lcc-npcpic:not(.has),#lcc-app .lcc-npcpic.has,#lcc-app .lcc-npcpic.has img{width:4.4rem;height:5.3rem}
#lcc-app .lcc-npcpic:not(.has){padding:.4rem;box-sizing:border-box}
#lcc-app .lcc-npcpic:not(.has) span{font-size:.78rem;line-height:1.15}
#lcc-app .lcc-npcfields{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}
#lcc-app .lcc-npcrow1>.lcc-npcdel{min-height:0;height:2.75rem;align-self:flex-end}
#lcc-app .lcc-npcrow1 input[type=text]{height:2.75rem;box-sizing:border-box}
#lcc-app .lcc-rname .lcc-abbr,#lcc-app .lcc-ranks.two .lcc-rank.inc .lcc-rname .lcc-abbr{display:block;margin-left:0;font-size:.72rem;line-height:1.1}
}
@media (max-width:600px){
#lcc-app .lcc-npcbody{display:block;position:relative}
#lcc-app .lcc-npcbody>.lcc-npcpic{position:absolute;top:0;left:0}
#lcc-app .lcc-npcrow1{padding-left:5.1rem;min-height:5.3rem;box-sizing:border-box}
#lcc-app .lcc-npcrow1>.lcc-npcdel{padding:.2rem .6rem;font-size:.8rem}
#lcc-app .lcc-npcfields>.lcc-npcf .lcc-npcl{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
}
@media (max-width:600px){#lcc-app .lcc-hidesm{display:none}#lcc-app .lcc-npcrow1>.lcc-npcdel{min-width:0}}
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
  var OB = "\x5B\x5B", CB = "\x5D\x5D";
  var ATTRS = ["Strength", "Precision", "Agility", "Constitution", "Awareness", "Charisma", "Intelligence", "Sorcery"];
  var ABBR = { Strength: "Str", Precision: "Pre", Agility: "Agi", Constitution: "Con", Awareness: "Awa", Charisma: "Cha", Intelligence: "Int", Sorcery: "Sor" };
  var SIZES = ["Tiny", "Small", "Medium", "Large", "Huge"];
  /* 2.3 Choose an Ancestry, size table (Agi, Str, Pre, Con). */
  var SIZE_ADJ = {
    Small: { Agility: 2, Strength: -2, Precision: 1, Constitution: -1 },
    Medium: {},
    Large: { Agility: -2, Strength: 2, Precision: -1, Constitution: 1 }
  };
  /* Fallbacks; the live rule pages override these where they can be read. */
  var RULES = {
    lp: 20, ancestryLp: 5, extraAncestryLp: 1, gold: 200,
    pbBudget: 5, pbMin: -2, pbMax: 4,
    lpPerLevel: 5, maxLevel: 30,
    pbCost: { "-2": -2, "-1": -1, "0": 0, "1": 1, "2": 2, "3": 4, "4": 6 },
    arrays: { Balanced: [3, 2, 2, 1, 0, -1, -1, -2], Focused: [4, 2, 1, 0, 0, -1, -1, -2], Generalist: [2, 1, 1, 1, 0, 0, 0, 0] },
    carry: { base: 30, per: 5, attr: "Strength" }, stackKg: 2.5, saveRanks: 4, skillRanks: 10, skillCap: 4, expRanks: 4, expCap: 2, baseHp: 12, baseAc: 8, baseEc: 10, attrLimit: 5
  };
  /* Increased Health table (Con -> hit die, hit points). */
  var HEALTH = [ [0, "d4", 2], [1, "d4", 3], [2, "d6", 4], [3, "d8", 5], [4, "d10", 6], [5, "d12", 7], [6, "d12", 8] ];
  var NUMW = { one: 1, two: 2, three: 3, four: 4, five: 5, six: 6, seven: 7, eight: 8, nine: 9, ten: 10, eleven: 11, twelve: 12, a: 1, an: 1 };
  var PICK_TAGS = ["spell", "alchemical_formula", "rune", "schema", "martial_technique", "ki_technique", "fighting_stance"];
  var CASTING_EXCLUDE = { Martial: 1, Alchemy: 1, Runecraft: 1, Artifice: 1 };
  /* ---------- small helpers ---------- */
  function esc(s) { return String(s == null ? "" : s).replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;"); }
  var decoder = null;
  function decode(s) {
    if (!s) return "";
    if (s.indexOf("&") < 0) return s;
    if (!decoder) decoder = document.createElement("textarea");
    decoder.innerHTML = s;
    return decoder.value;
  }
  function num(w) { if (w == null) return NaN; w = String(w).toLowerCase(); return NUMW[w] != null ? NUMW[w] : parseInt(w, 10); }
  function sgn(n) { n = Math.round(n * 100) / 100; return (n >= 0 ? "+" : "−") + Math.abs(n); }
  function field(text, name) {
    var re = new RegExp("(?:^|\\n)[ \\t]*" + name + ":" + ":[ \\t]*([^\\n]*)", "i");
    var m = re.exec(text);
    return m ? m[1].trim() : null;
  }
  function plural(n, w) { return n + " " + w + (n === 1 ? "" : "s"); }
  function link(t) { return OB + t + CB; }
  function uniq(a) { var s = {}, out = []; a.forEach(function (x) { if (!s[x]) { s[x] = 1; out.push(x); } }); return out; }
  function sum(a) { return a.reduce(function (x, y) { return x + y; }, 0); }
  function ordinalTag(n) { return n === 1 ? "1st" : n === 2 ? "2nd" : n === 3 ? "3rd" : n + "th"; }
  function rootPath() {
    var slug = document.body && document.body.getAttribute("data-slug");
    if (!slug) return "/";
    var depth = slug.split("/").length - 1;
    var p = "./";
    for (var i = 0; i < depth; i++) p += "../";
    return p;
  }
  function loadIndex() {
    try { if (typeof fetchData !== "undefined" && fetchData && fetchData.then) return fetchData; } catch (e) { /* not on Quartz */ }
    return fetch(rootPath() + "static/contentIndex.json").then(function (r) { return r.json(); });
  }
  /* ---------- rules data from the index ---------- */
  function Entry(e) {
    this.slug = e.slug;
    this.title = decode(e.title || "") || e.slug.split("/").pop().replace(/-/g, " ");
    this.tags = (e.tags || []).map(function (t) { return String(t).toLowerCase(); });
    this.links = e.links || [];
    this._raw = e.content || "";
    this._text = null;
  }
  Entry.prototype.text = function () { if (this._text == null) this._text = decode(this._raw); return this._text; };
  Entry.prototype.has = function (t) { return this.tags.indexOf(t) >= 0; };
  function buildData(index) {
    var D = { bySlug: {}, byTitle: {}, talents: [], talentByTitle: {}, ancestries: [], ancByTitle: {}, skills: [], experts: [], saves: [], items: [], itemBySlug: {}, formulas: [], languages: [], issues: [], rankNames: {} };
    Object.keys(index).forEach(function (k) {
      var e = new Entry(index[k]);
      if (!e.slug) e.slug = k;
      D.bySlug[e.slug] = e;
      var lt = e.title.toLowerCase();
      if (!D.byTitle[lt] || e.slug.split("/").length < D.byTitle[lt].slug.split("/").length) D.byTitle[lt] = e;
    });
    var all = Object.keys(D.bySlug).map(function (k) { return D.bySlug[k]; });
    readRules(D);
    all.forEach(function (e) {
      if (/^\s*</.test(e.text()) || e.has("template")) return;
      if (e.has("talent")) { var t = parseTalent(e, D); if (t) { D.talents.push(t); D.talentByTitle[t.title.toLowerCase()] = t; } }
      else if (e.has("ancestry") && !e.has("keyword") && (e.has("common") || e.has("rare"))) {
        var a = parseAncestry(e); D.ancestries.push(a); D.ancByTitle[a.title.toLowerCase()] = a;
      }
      if (e.has("general_skill") && !/^(general skills?|expertises?|expert skills?)$/i.test(e.title) && !/template/i.test(e.title)) {
        var mod = field(e.text(), "Modifier") || "";
        var attr = ATTRS.filter(function (a) { return mod.indexOf(a) >= 0; })[0] || null;
        D.skills.push({ title: e.title, attr: attr });
      }
      if (e.has("expert_skill") && !/^(general skills?|expertises?|expert skills?)$/i.test(e.title) && !/template/i.test(e.title)) D.experts.push({ title: e.title });
      if (/ Saving Throw$/.test(e.title) && !/^Death /.test(e.title) && e.has("keyword")) {
        D.saves.push({ title: e.title, attr: e.title.split(" ")[0] });
      }
      var it = parseItem(e); if (it) { D.items.push(it); D.itemBySlug[it.slug] = it; }
      if (/(Save DC|Attack Modifier)$/.test(e.title)) { var f = parseFormula(e); if (f) D.formulas.push(f); }
      if (/(Save DC|Attack Modifier)$/.test(e.title) && /\S Spell (Save DC|Attack Modifier)$/.test(e.title)) D.spellFormula = (D.spellFormula || {}), D.spellFormula[e.title.replace(" Spell ", " ")] = e.title;
    });
    var sf = D.spellFormula || {};
    var sortT = function (a, b) { return a.title.localeCompare(b.title); };
    D.talents.sort(sortT); D.ancestries.sort(sortT); D.skills.sort(sortT); D.experts.sort(sortT); D.saves.sort(function (p, q) { return ATTRS.indexOf(p.attr) - ATTRS.indexOf(q.attr); }); D.items.sort(sortT);
    D.talents.forEach(function (t) { t.ranks.forEach(function (r) { var rn = r[0]; if (!isSkill(D, rn)) D.rankNames[rn] = 1; }); });
    var titles = [];
    D.talents.forEach(function (t) { titles.push({ name: t.title, type: "talent" }); });
    D.ancestries.forEach(function (a) { titles.push({ name: a.title, type: "ancestry" }); });
    titles.push({ name: "Spellcasting", type: "anyCasting" });
    titles.sort(function (a, b) { return b.name.length - a.name.length; });
    D.reqNames = titles;
    D.talents.forEach(function (t) {
      t.req = parseReq(t.reqText, D);
      if (t.req.bad) D.issues.push(t.title + ": requirement not recognised (“" + t.reqText + "”)");
    });
    var lang = D.byTitle["language"];
    if (lang) D.languages = lang.links.map(function (s) { return D.bySlug[s]; }).filter(function (x) { return x && !x.has("damage_type") && !/damage/i.test(x.title); }).map(function (x) { return x.title; });
    return D;
  }
  function isSkill(D, name) {
    var n = name.toLowerCase();
    return D.skills.some(function (s) { return s.title.toLowerCase() === n; }) || D.experts.some(function (s) { return s.title.toLowerCase() === n; });
  }
  function page(D, title) { return D.byTitle[title.toLowerCase()] || null; }
  function parseCostTable(t) {
    var out = {}, n = 0, m, re = /(?:^|\n)[ \t|]*([+\u2212\-]?\d+)[ \t|]+([+\u2212\-]?\d+)[ \t|]*(?=\n|$)/g;
    while ((m = re.exec(t))) { out[String(parseInt(m[1].replace("\u2212", "-"), 10))] = parseInt(m[2].replace("\u2212", "-"), 10); n++; }
    return n >= 3 && out["0"] != null ? out : null;
  }
  function setCostTable(tbl) {
    var keys = Object.keys(tbl).map(Number);
    RULES.pbCost = tbl; RULES.pbMin = Math.min.apply(null, keys); RULES.pbMax = Math.max.apply(null, keys);
  }
  function readRules(D) {
    var p, m, t;
    if ((p = page(D, "2.5 Select Talents"))) {
      t = p.text();
      if ((m = /starts with (\d+)/i.exec(t))) RULES.lp = +m[1];
      if ((m = /spend (\d+) of them on Ancestry/i.exec(t))) RULES.ancestryLp = +m[1];
    }
    if ((p = page(D, "Level Up")) && (m = /level up grants you (\d+)/i.exec(p.text()))) RULES.lpPerLevel = +m[1];
    if ((p = page(D, "2.3 Choose an Ancestry")) && (m = /For (\d+) LP, you may select an additional/i.exec(p.text()))) RULES.extraAncestryLp = +m[1];
    if ((p = page(D, "2.6 Buy Starting Equipment")) && (m = /starting fund of (\d+)/i.exec(p.text()))) RULES.gold = +m[1];
    if ((p = page(D, "2.4 Build a Background"))) {
      t = p.text();
      if ((m = /Distribute (\d+) Ranks? among your Saving Throws/i.exec(t))) RULES.saveRanks = +m[1];
      if ((m = /Distribute (\d+) Ranks? among your General Skills[\s\S]*?cannot exceed Rank (\d+)/i.exec(t))) { RULES.skillRanks = +m[1]; RULES.skillCap = +m[2]; }
      if ((m = /Distribute (\d+) Ranks? among your Expertis[\s\S]*?cannot exceed Rank (\d+)/i.exec(t))) { RULES.expRanks = +m[1]; RULES.expCap = +m[2]; }
    }
    if ((p = page(D, "Carrying Capacity")) && (m = /Carrying Capacity\s*=\s*(\d+(?:\.\d+)?)\s*\+\s*(\d+(?:\.\d+)?)\s*[×x*]\s*(Strength|Precision|Agility|Constitution|Awareness|Charisma|Intelligence|Sorcery)\s*(kg)?/i.exec(p.text()))) RULES.carry = { base: +m[1], per: +m[2], attr: m[3].charAt(0).toUpperCase() + m[3].slice(1).toLowerCase() };
    if ((p = page(D, "Point Buy"))) {
      t = p.text();
      if ((m = /You have (\d+) points/i.exec(t))) RULES.pbBudget = +m[1];
      if ((m = /highest .*? start with is \+?(\d+)/i.exec(t))) RULES.pbMax = +m[1];
      if ((m = /reduced below [−\-](\d+)/i.exec(t))) RULES.pbMin = -m[1];
      var tbl = parseCostTable(t.slice(Math.max(0, t.search(/Cost/))));
      if (tbl) setCostTable(tbl);
    }
    if ((p = page(D, "Standard Array"))) {
      var arr = {}, re = /([A-Z][a-z]+)\.\s*((?:[+−\-]?\d\s*,\s*){7}[+−\-]?\d)/g;
      while ((m = re.exec(p.text()))) arr[m[1] ] = m[2].split(",").map(function (x) { return parseInt(x.replace("−", "-").trim(), 10); });
      if (Object.keys(arr).length) RULES.arrays = arr;
    }
    if ((p = page(D, "Starting Hit Points")) && (m = /equals? (\d+) \+ Constitution/i.exec(p.text()))) RULES.baseHp = +m[1];
    if ((p = page(D, "Armour Class")) && (m = /Armour Class is (\d+)/i.exec(p.text()))) RULES.baseAc = +m[1];
    if ((p = page(D, "Evasion Class")) && (m = /= (\d+) \+ Agility/i.exec(p.text()))) RULES.baseEc = +m[1];
    if ((p = page(D, "Attribute Limit")) && (m = /base Attribute Limit of \+?(\d+)/i.exec(p.text()))) RULES.attrLimit = +m[1];
  }
  function parseAncestry(e) {
    var t = e.text();
    var size = (field(t, "Size") || "").replace(/[^A-Za-z]/g, "") || null;
    var speed = parseInt(field(t, "Speed") || "", 10);
    var a = { slug: e.slug, title: e.title, primary: e.has("common"), size: size, speed: isNaN(speed) ? null : speed, lifespan: field(t, "Lifespan"), sizeStep: 0, speedBonus: 0 };
    if (/Creature Size increases by one category/i.test(t)) a.sizeStep = 1;
    var m = /Walking Speed increases by (\d+) metre/i.exec(t);
    if (m) a.speedBonus = +m[1];
    return a;
  }
  function resName(n, D) { n = String(n).trim(); if (/ Points$/.test(n)) return n.slice(0, -1); if (/ Dice$/.test(n) && !(D && D.byTitle[n.toLowerCase()])) return n.replace(/ Dice$/, " Die"); return n; }
  function resPlural(n) { return / Point$/.test(n) ? n + "s" : / Die$/.test(n) ? n.replace(/ Die$/, " Dice") : n; }
  function parseTalent(e, D) {
    var t = e.text();
    var costS = field(t, "Cost");
    var m = costS && /(\d+)\s*LP/i.exec(costS);
    if (!m) { D.issues.push(e.title + ": no LP cost found"); return null; }
    var T = {
      slug: e.slug, title: e.title, entry: e, cost: +m[1],
      reqText: field(t, "Requirements") || field(t, "Requirement") || "",
      tree: field(t, "Tree") || "", group: field(t, "Group") || "", following: field(t, "Following") || field(t, "Following Talents") || "",
      ranks: [], ec: 0, speed: 0, ac: 0, resources: [], resMax: [], resInc: [], health: false, mana: false, attrChoice: 0,
      skillPractice: null, options: [], picks: [], prepared: null, memory: null, addsLists: [], maxCopies: 1, exclusivePact: false
    };
    T.isAncestry = /Ancestry Talent/i.test(T.group) || e.has("ancestry");
    if (!T.group) T.group = T.isAncestry ? "Ancestry Talent" : "Other";
    if ((m = /can be taken (once|twice|thrice|(\d+|[a-z]+) times)/i.exec(t))) T.maxCopies = m[1] === "once" ? 1 : m[1] === "twice" ? 2 : m[1] === "thrice" ? 3 : (num(m[2]) || 1);
    else if ((m = /(?:can take|may take|can be taken)[^.]*?a number of times equal to (?:(twice|two times|three times|thrice) )?your Level/i.exec(t))) { T.perLevel = !m[1] ? 1 : /three|thrice/i.test(m[1]) ? 3 : 2; T.maxCopies = 99; }
    else if (/can be taken (?:any number of times|multiple times|more than once|several times|repeatedly)|(?:you can|you may) take this \S*\s?talent (?:again|more than once|multiple times)|each time you take this talent/i.test(t)) T.maxCopies = 99;
    if (/can't form a pact with any other entity|can’t form a pact with any other entity/i.test(t)) T.exclusivePact = true;
    var re = /Increase (?:your )?([A-Z][A-Za-z]+) Rank by (\d+)/g;
    while ((m = re.exec(t))) T.ranks.push([ m[1], +m[2] ]);
    if ((m = /Increase your Evasion Class by (\d+)/i.exec(t))) T.ec = +m[1];
    if ((m = /Increase your Walking Speed by (\d+) metre/i.exec(t))) T.speed = +m[1];
    if ((m = /\+(\d+) bonus to (?:your )?Armour Class/i.exec(t)) || (m = /Increase your Armour Class by (\d+)/i.exec(t))) T.ac = +m[1];
    re = /You (?:have|gain) (\d+|[a-z]+)(?: additional)? ([A-Z][A-Za-z]*(?: [A-Z][A-Za-z]*)* (?:Points?|Dice|Die))\b/g;
    while ((m = re.exec(t))) { var rn = num(m[1]); if (rn > 0) T.resources.push([ resName(m[2], D), rn ]); }
    re = /Your ([A-Z][a-z]+(?: Point)?) Maximum equals your ([A-Z][a-z]+)/g;
    while ((m = re.exec(t))) T.resMax.push([ m[1], m[2] ]);
    re = /Increase your (?!Mana )([A-Z][a-z]+(?: Point)?) Maximum by your ([A-Z][a-z]+) \(minimum (?:increase of )?(\d+)\)/g;
    while ((m = re.exec(t))) T.resInc.push([ m[1], m[2], +m[3] ]);
    if (/Increase your Hit Point Maximum/i.test(t) && /Hit Die/i.test(t)) T.health = true;
    if (/Increase your Mana Maximum by your Sorcery/i.test(t)) T.mana = true;
    if ((m = /Increase one of your Attributes by (\d+)/i.exec(t))) T.attrChoice = +m[1];
    if (/Increase the Rank of one of your General Skills or Expertises by (\d+)/i.test(t)) {
      var a2 = /Increase the Rank of one of your General Skills or Expertises by (\d+)/i.exec(t);
      var a3 = /Increase the Rank of (\w+) different General Skills or Expertises by (\d+)/i.exec(t);
      T.skillPractice = { one: +a2[1], many: a3 ? num(a3[1]) : 3, manyBy: a3 ? +a3[2] : 1 };
    }
    if (!T.skillPractice && /(?:Select|Choose) one of the following/i.test(t)) {
      var opts = [];
      re = /(?:^|\n)\s*\(?([a-z])\)\s*([^\n]+)/g;
      while ((m = re.exec(t))) opts.push(m[1] + ") " + m[2].trim());
      if (opts.length > 1) T.options = opts;
    }
    re = /(?:These|The following) [^.\n]*? (?:are|is) added to your ([A-Z][A-Za-z ]*? List)/g;
    while ((m = re.exec(t))) T.addsLists.push(m[1]);
    T.unlocks = /are unlocked/i.test(t);
    T.picks = parsePicks(t);
    var pm = /choose a number of spells from your ([A-Z][A-Za-z ]*?) equal to (\d+) \+ ([A-Z][a-z]+) \+ ([A-Z][a-z]+) Rank and add them to your ([A-Z][A-Za-z ]*?)(?: list)?\./i.exec(t);
    if (pm) T.prepared = { from: pm[1], base: +pm[2], attr: pm[3], rank: pm[4], dest: pm[5], cantripHalf: /prepare two Cantrips? in place of one/i.test(t) };
    if ((m = /You can prepare (\w+) additional (Prepared [A-Za-z ]+? Spells)/i.exec(t))) {
      var dest = m[2], nm = /^(\w+) Spell Memory$/.exec(e.title);
      if (nm) dest = "Prepared " + nm[1] + " Spells";
      T.memory = { n: num(m[1]), dest: dest };
    }
    T.pickLinks = e.links.filter(function (s) { var x = D.bySlug[s]; return x && PICK_TAGS.some(function (pt) { return x.has(pt); }); });
    return T;
  }
  function nounKind(noun) {
    var n = (noun || "").toLowerCase(), k = null, lv = null, m;
    if ((m = /(\d)(?:st|nd|rd|th) level/.exec(n))) lv = +m[1];
    if (/cantrip/.test(n)) k = { tag: "spell", cantrip: true, label: "Cantrip" };
    else if (/formula/.test(n)) k = { tag: "alchemical_formula", label: "Alchemical Formula" };
    else if (/rune/.test(n)) k = { tag: "rune", label: "Rune" };
    else if (/schema/.test(n)) k = { tag: "schema", label: "Schema" };
    else if (/ki technique/.test(n)) k = { tag: "ki_technique", label: "Ki Technique" };
    else if (/technique/.test(n)) k = { tag: "martial_technique", label: "Martial Technique" };
    else if (/stance/.test(n)) k = { tag: "fighting_stance", label: "Fighting Stance" };
    else if (/spell/.test(n)) k = { tag: "spell", cantrip: false, label: "Spell" };
    if (k) { k.level = lv; if (lv) k.label = ordinalTag(lv) + " Level " + k.label; }
    return k;
  }
  function parsePart(s, fallbackNoun) {
    s = s.replace(/^(?:either|unlocked)\s+/i, "").trim();
    var m = /^(one|two|three|four|five|six|seven|eight|a|an|\d+)\b\s*(?:unlocked\s+)?(.*)$/i.exec(s);
    if (!m) return null;
    var k = nounKind(m[2] || fallbackNoun) || nounKind(fallbackNoun);
    if (!k) return null;
    return { n: num(m[1]), kind: k };
  }
  function parsePicks(t) {
    var out = [];
    var sentences = t.split(/\n|(?<=\.)\s+/);
    sentences.forEach(function (s) {
      s = s.trim();
      if (!/\b(?:choose|select|learn)\b/i.test(s) || /a number of/i.test(s) || /:\s*$/.test(s) || /:{2}/.test(s)) return;
      var vm = /\b(?:Choose|Select|Learn)\s+(.*)$/i.exec(s);
      if (!vm) return;
      var rest = vm[1];
      var dm = /add (?:them|it) to your ([A-Z][A-Za-z ]*?)(?: list)?\.?$/i.exec(rest);
      var pool = null, qty = null;
      var lm = /^(.*?)\s+from (?:your |the )?(this list|the following list|following list|the list below|list below|[A-Z][A-Za-z ]*? List)\b/i.exec(rest);
      if (lm) {
        qty = lm[1];
        var src = lm[2].toLowerCase();
        pool = /this list|following|below/.test(src) ? { type: "own" } : { type: "list", list: lm[2] };
      } else if ((lm = /^(.*?)\s+and add (?:them|it) to/i.exec(rest))) {
        qty = lm[1];
        pool = /unlocked/i.test(qty) ? { type: "unlocked" } : { type: "own" };
      }
      if (!pool || !qty) return;
      if (/unlocked/i.test(qty) && pool.type === "own") pool = { type: "unlocked" };
      var dest = dm ? dm[1].trim() : null;
      var fallbackNoun = dest || "";
      if (!dest) {
        var k0 = nounKind(qty);
        dest = k0 ? "Known " + k0.label.replace(/^\d\w\w Level /, "") + "s" : "Choices";
      }
      if (/^Learned Spells?(?: List)?$/i.test(dest) && pool.list) {
        var tr = /^(\w+) Spell List$/i.exec(pool.list);
        if (tr) dest = "Learned " + tr[1] + " Spells";
      }
      var alts = qty.split(/\s+or\s+/i).map(function (alt) {
        return alt.split(/\s+and\s+|,\s*/i).map(function (p) { return parsePart(p, fallbackNoun); });
      }).filter(function (parts) { return parts.length && parts.every(Boolean); });
      if (!alts.length) return;
      out.push({ alts: alts, pool: pool, dest: dest, text: s });
    });
    return out;
  }
  function parseItem(e) {
    var groups = ["equipment", "alchemical_item", "potion", "adventuring_item", "kit", "pack"];
    if (!groups.some(function (g) { return e.has(g); })) return null;
    if (e.has("keyword") || e.has("group") || e.has("item_group") || e.has("talent")) return null;
    var t = e.text();
    var priceS = field(t, "Cost") || field(t, "Price");
    var price = null, m;
    if (priceS && (m = /(\d+(?:\.\d+)?)\s*(gp|sp|cp)/i.exec(priceS))) price = +m[1] * ({ gp: 1, sp: 0.1, cp: 0.01 })[m[2].toLowerCase()];
    var cat = e.has("shield") ? "Shields" : e.has("armour") ? "Armour" : e.has("weapon") ? "Weapons" : e.has("pack") ? "Packs" : e.has("kit") ? "Kits & Tools" : e.has("potion") ? "Potions" : e.has("alchemical_item") ? "Alchemical Items" : "Adventuring Gear";
    var it = { slug: e.slug, title: e.title, price: price, cat: cat, tags: e.tags, armour: null, props: field(t, "Properties") || "", damage: field(t, "Damage") || "", category: field(t, "Category") || "", rare: e.has("rare") };
    var a = field(t, "Armour");
    if (a && (m = /([+\-]?\d+)/.exec(a))) it.armour = +m[1];
    it.weight = field(t, "Weight") || "";
    it.attackAct = field(t, "Attack") || ""; it.dtype = field(t, "Type") || "";
    if (cat === "Packs") { var pm = /includes:\s*\n([\s\S]*?)(?:\n\s*\n|\n-{3}|$)/i.exec(t); it.contents = pm ? pm[1].split("\n").map(function (x) { return x.replace(/^\s*[-*]\s*/, "").trim(); }).filter(Boolean) : []; }
    it.armourType = e.has("light") ? "Light" : e.has("medium") ? "Medium" : e.has("heavy") ? "Heavy" : null;
    return it;
  }
  function propN(props, name) { var m = new RegExp(name + "\\s*\\((\\d+)").exec(props || ""); return m ? +m[1] : (new RegExp("\\b" + name + "\\b").test(props || "") ? 0 : null); }
  function parseFormula(e) {
    var t = e.text();
    var m = new RegExp(e.title.replace(/[.*+?^${}()|\\]/g, "\\$&") + "\\s*=\\s*([^\\n]+)").exec(t);
    if (!m) return null;
    return { title: e.title, expr: m[1].trim() };
  }
  /* ---------- requirements ---------- */
  function parseReq(text, D) {
    var s = (text || "").replace(/\s+/g, " ").trim();
    if (!s || s === "-" || /^none$/i.test(s)) return { groups: [] };
    var items = [], conns = [], pos = 0, m;
    while (pos < s.length) {
      var r = s.slice(pos);
      if ((m = /^\s+/.exec(r))) { pos += m[0].length; continue; }
      if (r[0] === "," || r[0] === ";") { conns.push(","); pos++; continue; }
      if ((m = /^(and|or)\b/i.exec(r))) { conns.push(m[1].toLowerCase()); pos += m[0].length; continue; }
      if ((m = /^(?:Any )?([A-Z][A-Za-z]+) Rank (\d+)\+?/.exec(r))) { items.push({ type: "rank", name: m[1], n: +m[2] }); pos += m[0].length; continue; }
      if ((m = /^(?:Has )?Patron\b/i.exec(r))) { items.push({ type: "patron" }); pos += m[0].length; continue; }
      if ((m = /^([A-Z][A-Za-z ]*? List) must not be empty/.exec(r))) { items.push({ type: "list", name: m[1] }); pos += m[0].length; continue; }
      if ((m = /^(Learned [A-Za-z ]+?) has Spells?/.exec(r))) { items.push({ type: "learned", name: m[1] }); pos += m[0].length; continue; }
      var hit = null, low = r.toLowerCase();
      for (var i = 0; i < D.reqNames.length; i++) {
        var nm = D.reqNames[i], L = nm.name.length;
        if (low.substr(0, L) === nm.name.toLowerCase() && !/[A-Za-z0-9]/.test(r.charAt(L))) { hit = nm; break; }
      }
      if (hit) { items.push({ type: hit.type, name: hit.name }); pos += hit.name.length; continue; }
      return { bad: true, groups: [] };
    }
    if (!items.length) return { bad: true, groups: [] };
    var hasOr = conns.indexOf("or") >= 0, hasAnd = conns.indexOf("and") >= 0;
    var allAnc = items.every(function (x) { return x.type === "ancestry"; });
    var commaAs = (hasOr && !hasAnd) || (!hasOr && !hasAnd && allAnc) ? "or" : "and";
    var groups = [ [ items[0] ] ];
    for (var j = 1; j < items.length; j++) {
      var c = conns[j - 1] === "," ? commaAs : (conns[j - 1] || "and");
      if (c === "or") groups.push([ items[j] ]); else groups[groups.length - 1].push(items[j]);
    }
    return { groups: groups };
  }
  function itemLabel(x) {
    if (x.type === "rank") return x.name + " Rank " + x.n + "+";
    if (x.type === "patron") return "a patron (a Servitude talent)";
    if (x.type === "list") return "something on your " + x.name;
    if (x.type === "learned") return "spells on your " + x.name;
    if (x.type === "anyCasting") return "a Spellcasting talent";
    return x.name;
  }
  /* ---------- state ---------- */
  var APP_VERSION = "1.10";
  /* GM copy: every export is also POSTed to this endpoint (Apps Script web app) so a copy lands in the GM's Drive. Empty string = off. */
  var GM_UPLOAD_URL = (typeof window !== "undefined" && window.LCC_GM_UPLOAD) ? window.LCC_GM_UPLOAD : "https://script.google.com/macros/s/AKfycbwDFN5UZQjX1zsIEhNFZ4EPl1CDtiux2X41dXvm8T68PD1uheeFVMhqjXIOaIk437m9iw/exec";
  var GM_UPLOAD_TOKEN = (typeof window !== "undefined" && window.LCC_GM_TOKEN) ? window.LCC_GM_TOKEN : "lgnds-7f3a9c2e";
  function freshState() {
    var pb = {}; ATTRS.forEach(function (a) { pb[a] = 0; });
    return {
      v: 1, name: "", player: "", level: 1, npcs: [ {}, {}, {}, {} ], concept: "", appearance: "", personality: "", history: "",
      method: "pb", pb: pb, saName: "", sa: {}, primary: "", extra: "",
      culture: "", lang1: "", langX: [], saves: {}, skills: {}, expertise: {},
      talents: [], nextId: 1, picks: {}, prepared: {}, gear: {}, armour: "", shield: "",
      ui: { q: "", group: "", showBlocked: false, shopQ: "" }
    };
  }
  function loadState() {
    try { var s = JSON.parse(localStorage.getItem(STORE) || "null"); if (s && s.v === 1) { var f = freshState(); Object.keys(f).forEach(function (k) { if (s[k] == null) s[k] = f[k]; }); return s; } } catch (e) { /* storage unavailable */ }
    return freshState();
  }
  function saveState(S) { try { localStorage.setItem(STORE, JSON.stringify(S)); } catch (e) { /* storage unavailable */ } }
  /* ---------- the app ---------- */
  function App(root) {
    var D = null, S = loadState(), C = null, notice = "", noticeHtml = "", undoState = null;
    function lvl() { return Math.max(1, Math.min(RULES.maxLevel, parseInt(S.level, 10) || 1)); }
    function LPT(l) { return RULES.lp + RULES.lpPerLevel * ((l || lvl()) - 1); }
    root.innerHTML = '<div class="lcc-card"><h3>Character Creator</h3><p class="lcc-muted">Loading the rules from this site…</p></div>';
    loadIndex().then(function (idx) {
      D = buildData(idx);
      if (!D.talents.length) throw new Error("No talents found in the site index.");
      clampPb(); skeleton(); enforce(); renderAll();
      var pbp = D.byTitle["point buy"];
      if (pbp && window.fetch && window.DOMParser) fetch(href(pbp.slug)).then(function (r) { return r.ok ? r.text() : ""; }).then(function (html) {
        if (!html) return;
        var doc = new DOMParser().parseFromString(html, "text/html"), tbl = {}, n = 0;
        doc.querySelectorAll("article table tr, table tr").forEach(function (tr) { var c = tr.querySelectorAll("td"); if (c.length >= 2) { var k = parseInt(c[0].textContent.replace("\u2212", "-"), 10), v = parseInt(c[1].textContent.replace("\u2212", "-"), 10); if (!isNaN(k) && !isNaN(v)) { tbl[String(k)] = v; n++; } } });
        if (n >= 3 && tbl["0"] != null && JSON.stringify(tbl) !== JSON.stringify(RULES.pbCost)) { setCostTable(tbl); clampPb(); renderAll(); }
      }).catch(function () {});
    }).catch(function (err) {
      if (window.console) console.error(err);
      root.innerHTML = '<div class="lcc-card"><h3>Character Creator</h3><p class="lcc-bad">Could not load the rules: ' + esc(err && err.message) + "</p></div>";
    });
    function T(title) { return D.talentByTitle[String(title).toLowerCase()]; }
    function anc(title) { return title ? D.ancByTitle[String(title).toLowerCase()] : null; }
    /* --- derived numbers --- */
    function baseAttrs() {
      var b = {};
      if (S.method === "sa" && RULES.arrays[S.saName]) {
        var arr = RULES.arrays[S.saName];
        ATTRS.forEach(function (a) { var i = S.sa[a]; b[a] = (i != null && i !== "" && arr[i] != null) ? arr[i] : null; });
      } else ATTRS.forEach(function (a) { b[a] = S.pb[a] || 0; });
      return b;
    }
    function have(excludeId) {
      var h = {};
      S.talents.forEach(function (x) { if (x.id !== excludeId) h[x.title.toLowerCase()] = (h[x.title.toLowerCase()] || 0) + 1; });
      return h;
    }
    function rankTotals(excludeId) {
      var r = {}, sk = {};
      S.talents.forEach(function (x) {
        if (x.id === excludeId) return;
        var t = T(x.title); if (!t) return;
        t.ranks.forEach(function (g) {
          var gn = g[0];
          if (isSkill(D, gn)) sk[gn] = (sk[gn] || 0) + g[1];
          else r[gn] = (r[gn] || 0) + g[1];
        });
        if (t.skillPractice && x.choice) {
          if (x.choice.mode === "many") (x.choice.skills || []).forEach(function (n) { if (n) sk[n] = (sk[n] || 0) + t.skillPractice.manyBy; });
          else if (x.choice.skill) sk[x.choice.skill] = (sk[x.choice.skill] || 0) + t.skillPractice.one;
        }
      });
      return { r: r, sk: sk };
    }
    function incFrom(sk) {
      var src = [];
      S.talents.forEach(function (x) { var t = T(x.title); if (!t) return; var n = 0;
        t.ranks.forEach(function (g) { if (g[0] === sk) n += g[1]; });
        if (t.skillPractice && x.choice) { if (x.choice.mode === "many") (x.choice.skills || []).forEach(function (q) { if (q === sk) n += t.skillPractice.manyBy; }); else if (x.choice.skill === sk) n += t.skillPractice.one; }
        if (n) src.push(t.title + " +" + n); });
      return "Increased by " + src.join(", ");
    }
    function itemKg(it) { var m = /([\d.]+)\s*(kg|stacks?)\b/i.exec(String(it && it.weight || "")); if (!m) return null; return /kg/i.test(m[2]) ? +m[1] : +m[1] * RULES.stackKg; }
    function lifespanTxt() {
      var p = anc(S.primary), e = anc(S.extra), num = function (x) { var m = x && x.lifespan && /(\d[\d,]*)/.exec(x.lifespan); return m ? +m[1].replace(/,/g, "") : null; };
      if (p && e && num(p) != null && num(e) != null) return Math.round((num(p) + num(e)) / 2) + " years";
      return p && p.lifespan ? p.lifespan : "";
    }
    function attrSub(txt) {
      var used = [];
      var out = String(txt || "").replace(new RegExp("([+\\-\u2212])?\\s*\\b(" + ATTRS.join("|") + ")\\b", "g"), function (m, sg, at) { var v = C.attr[at] || 0; if (sg === "-" || sg === "\u2212") v = -v; used.push(ABBR[at] + " " + sgn(C.attr[at] || 0)); return sg ? (v < 0 ? "\u2212 " + (-v) : v ? "+ " + v : "") : String(v); });
      return { txt: out.replace(/\s+/g, " ").replace(/\s+$/, "").replace(/\(\s+/g, "(").replace(/\s+\)/g, ")"), calc: used.join(", ") };
    }
    function weaponInfo(it) {
      var d = attrSub(it.damage.replace(/ Damage$/i, "")), types = it.dtype ? it.dtype.replace(/\s*Damage\s*$/i, "").split(/\s+or\s+/i).map(function (x) { return x.trim(); }).filter(Boolean) : [];
      var props = (it.props || "").split(/,\s*(?![^()]*\))/).map(function (x) { x = x.trim(); var m = /^([^(]+?)\s*(?:\((.*)\))?$/.exec(x); return m ? { name: m[1].trim(), extra: m[2] ? attrSub(m[2]).txt : "" } : null; }).filter(function (x) { return x && x.name; });
      return { act: it.attackAct.trim(), dice: d.txt, dcalc: d.calc, types: types, props: props };
    }
    function wDamageHtml(w) {
      if (!w.dice) return "\u2014";
      if (!w.types.length) return esc(w.dice);
      return esc(w.dice) + " " + w.types.map(function (tp, i) { var last = i === w.types.length - 1; return a(tp + " Damage", last ? tp + " Damage" : tp); }).join(" or ");
    }
    function wDamageMd(w, inTable) {
      if (!w.dice) return "";
      var sep = inTable ? "\\|" : "|";
      return w.dice + (w.types.length ? " " + w.types.map(function (tp, i) { var ttl = tp + " Damage", last = i === w.types.length - 1; return D.byTitle[ttl.toLowerCase()] ? OB + ttl + (last ? "" : sep + tp) + CB : (last ? ttl : tp); }).join(" or ") : "");
    }
    function wPropsHtml(w) { return w.props.map(function (p) { return (D.byTitle[p.name.toLowerCase()] ? a(p.name, p.name) : esc(p.name)) + (p.extra ? " (" + esc(p.extra) + ")" : ""); }).join(", "); }
    function wPropsMd(w) { return w.props.map(function (p) { return (D.byTitle[p.name.toLowerCase()] ? OB + p.name + CB : p.name) + (p.extra ? " (" + p.extra + ")" : ""); }).join(", "); }
    function packItemHtml(c) { var nm = c.replace(/\s*\(.*\)\s*$/, ""), ce = D.byTitle[nm.toLowerCase()]; return ce ? a(ce.title, nm) + esc(c.slice(nm.length)) : esc(c); }
    function isGem(it) { return !!(it && it.tags && (it.tags.indexOf("gemstone") >= 0 || it.tags.indexOf("gem") >= 0 || it.tags.indexOf("treasure") >= 0)); }
    function coinKg(title) { var e = D.byTitle[title.toLowerCase()], m = e && /Weight\W*([\d.]+)\s*(kg|grams?|g)\b/i.exec(e.text()); return m ? (/kg/i.test(m[2]) ? +m[1] : +m[1] / 1000) : 0.03; }
    function coinSplit() { var c = Math.max(0, Math.round((RULES.gold - C.gold) * 100)); return [ ["Gold Coin", Math.floor(c / 100), 1], ["Silver Coin", Math.floor((c % 100) / 10), 0.1], ["Copper Coin", c % 10, 0.01] ].filter(function (x) { return x[1] > 0; }).map(function (x) { return { title: x[0], n: x[1], gp: x[2], kg: coinKg(x[0]) }; }); }
    function coinsKg() { return sum(coinSplit().map(function (x) { return x.kg * x.n; })); }
    function kgTxt(v) { return (v >= 1 || v === 0 ? Math.round(v * 10) / 10 : Math.round(v * 100) / 100) + "\u00a0kg"; }
    function carryCap() { var c = RULES.carry; return Math.max(0, c.base + c.per * (C.attr[c.attr] || 0)); }
    function gearKg() { var tot = 0, unknown = []; Object.keys(S.gear).forEach(function (q) { var it = D.itemBySlug[q], n = S.gear[q]; if (!it || !(n > 0)) return; var w = itemKg(it); if (w == null) unknown.push(it.title); else tot += w * n; }); tot += coinsKg(); return { kg: Math.round(tot * 100) / 100, unknown: unknown }; }
    function maxOf(t) { return t.perLevel ? Math.max(1, t.perLevel * (S.level || 1)) : t.maxCopies; }
    function castingRank(r) { var m = 0; Object.keys(r).forEach(function (k) { if (!CASTING_EXCLUDE[k]) m = Math.max(m, r[k]); }); return m; }
    function namedLists(excludeId) {
      var lists = {}, unlocked = [];
      S.talents.forEach(function (x) {
        if (x.id === excludeId) return;
        var t = T(x.title); if (!t) return;
        t.addsLists.forEach(function (l) { lists[l] = uniq((lists[l] || []).concat(t.pickLinks)); });
        unlocked = unlocked.concat(t.pickLinks);
      });
      return { lists: lists, unlocked: uniq(unlocked) };
    }
    function size() {
      var p = anc(S.primary), e = anc(S.extra);
      var s = (p && p.size) || "Medium", i = SIZES.indexOf(s);
      if (e && e.sizeStep && i >= 0) s = SIZES[Math.min(SIZES.length - 1, i + e.sizeStep)];
      return s;
    }
    function compute() {
      var c = {};
      c.base = baseAttrs();
      c.size = size();
      var adj = SIZE_ADJ[c.size] || {};
      c.attr = {}; c.limit = {}; c.inc = {};
      S.talents.forEach(function (x) { var t = T(x.title); if (t && t.attrChoice && x.choice && x.choice.attr) c.inc[x.choice.attr] = (c.inc[x.choice.attr] || 0) + t.attrChoice; });
      ATTRS.forEach(function (a) {
        c.limit[a] = RULES.attrLimit + (adj[a] || 0);
        c.attr[a] = (c.base[a] == null ? 0 : c.base[a]) + (adj[a] || 0) + (c.inc[a] || 0);
      });
      c.adj = adj;
      var rt = rankTotals(null); c.ranks = rt.r; c.skillBonus = rt.sk;
      var p = anc(S.primary), e = anc(S.extra);
      c.speed = ((p && p.speed) || 0) + ((e && e.speedBonus) || 0);
      c.ac = 0; c.ec = 0; c.health = 0; c.mana = 0; c.res = {}; c.resMax = [];
      S.talents.forEach(function (x) {
        var t = T(x.title); if (!t) return;
        c.speed += t.speed; c.ac += t.ac; c.ec += t.ec;
        if (t.health) c.health++;
        if (t.mana) c.mana++;
        t.resources.forEach(function (r) { c.res[r[0] ] = (c.res[r[0] ] || 0) + r[1]; });
        t.resMax.forEach(function (r) { c.resMax.push(r); });
      });
      var lp = 0, ancLp = 0;
      S.talents.forEach(function (x) { var t = T(x.title); if (!t) return; lp += t.cost; if (t.isAncestry) ancLp += t.cost; });
      if (S.extra) { lp += RULES.extraAncestryLp; ancLp += RULES.extraAncestryLp; }
      c.lp = lp; c.ancLp = ancLp; c.otherLp = lp - ancLp;
      c.gold = 0;
      Object.keys(S.gear).forEach(function (s) { var it = D.itemBySlug[s]; if (it && it.price) c.gold += it.price * S.gear[s]; });
      c.gold = Math.round(c.gold * 100) / 100;
      var L = namedLists(null); c.lists = L.lists; c.unlocked = L.unlocked;
      return c;
    }
    function reqCheck(t, excludeId) {
      if (t.req.bad) return "Requirement not recognised: “" + t.reqText + "”";
      if (!t.req.groups.length) return null;
      var h = have(excludeId), rr = rankTotals(excludeId).r, L = null;
      var ancs = [S.primary, S.extra].filter(Boolean).map(function (x) { return x.toLowerCase(); });
      function ok(x) {
        if (x.type === "talent") return !!h[x.name.toLowerCase()];
        if (x.type === "ancestry") return ancs.indexOf(x.name.toLowerCase()) >= 0;
        if (x.type === "rank") return (x.name === "Spellcasting" ? castingRank(rr) : (rr[x.name] || 0)) >= x.n;
        if (x.type === "anyCasting") return Object.keys(h).some(function (k) { return / spellcasting$/.test(k); });
        if (x.type === "patron") return S.talents.some(function (y) { var u = T(y.title); return y.id !== excludeId && u && (u.exclusivePact || / Servitude$/.test(u.title)); });
        if (x.type === "list") { L = L || namedLists(excludeId); return (L.lists[x.name] || []).length > 0; }
        if (x.type === "learned") return S.talents.some(function (y) { var u = T(y.title); return y.id !== excludeId && u && u.picks.some(function (p) { return p.dest.toLowerCase() === x.name.toLowerCase(); }); });
        return false;
      }
      var pass = t.req.groups.some(function (g) { return g.every(ok); });
      if (pass) return null;
      var g0 = t.req.groups.length === 1 ? t.req.groups[0].filter(function (x) { return !ok(x); }) : null;
      return "Needs " + (g0 ? g0.map(itemLabel).join(" and ") : t.req.groups.map(function (g) { return g.map(itemLabel).join(" and "); }).join(" or "));
    }
    function addBlock(t) {
      var count = S.talents.filter(function (x) { return x.title === t.title; }).length;
      if (count >= maxOf(t)) return t.perLevel ? "Already taken " + plural(maxOf(t), "time") + " (limit " + (t.perLevel > 1 ? t.perLevel + " × " : "") + "your level)" : maxOf(t) === 1 ? "Already taken (can be taken once)" : "Already taken " + plural(maxOf(t), "time");
      if (t.exclusivePact) {
        var other = S.talents.filter(function (x) { var u = T(x.title); return u && u.exclusivePact && x.title !== t.title; })[0];
        if (other) return "You already have a pact (" + other.title + ")";
      }
      var r = reqCheck(t, null); if (r) return r;
      if (C.lp + t.cost > LPT()) return "Not enough LP (" + (LPT() - C.lp) + " left)";
      if (!t.isAncestry && C.otherLp + t.cost > LPT() - RULES.ancestryLp) return "Only " + (LPT() - RULES.ancestryLp) + " LP may go to non-ancestry talents";
      return null;
    }
    /* Removes talents whose requirements are no longer met and choices that no longer apply. */
    function enforce() {
      var removed = [];
      for (var guard = 0; guard < 200; guard++) {
        var bad = null;
        var seenPact = false, counts = {};
        for (var i = 0; i < S.talents.length && !bad; i++) {
          var x = S.talents[i], t = T(x.title);
          if (!t) { bad = x; break; }
          counts[t.title] = (counts[t.title] || 0) + 1;
          if (counts[t.title] > maxOf(t)) { bad = x; break; }
          if (t.exclusivePact) { if (seenPact) { bad = x; break; } seenPact = true; }
          if (reqCheck(t, x.id)) bad = x;
        }
        if (!bad) break;
        removed.push(bad.title);
        S.talents = S.talents.filter(function (y) { return y !== bad; });
      }
      var ids = {}; S.talents.forEach(function (x) { ids[x.id] = 1; });
      Object.keys(S.picks).forEach(function (k) { if (!ids[k.split(":")[0] ]) delete S.picks[k]; });
      C = compute();
      Object.keys(S.picks).forEach(function (k) {
        var inst = S.talents.filter(function (x) { return String(x.id) === k.split(":")[0]; })[0];
        var spec = inst && T(inst.title).picks[+k.split(":")[1] ];
        if (!spec) { delete S.picks[k]; return; }
        var pool = poolFor(spec, T(inst.title));
        S.picks[k].items = (S.picks[k].items || []).filter(function (s) { return pool.indexOf(s) >= 0; });
      });
      Object.keys(S.prepared).forEach(function (dest) {
        var ps = preparedSpecs().filter(function (p) { return p.dest === dest; })[0];
        if (!ps) { delete S.prepared[dest]; return; }
        var pool = preparedPool(ps);
        S.prepared[dest] = S.prepared[dest].filter(function (s) { return pool.indexOf(s) >= 0; });
      });
      S.talents.forEach(function (x) {
        var t = T(x.title);
        if (t && t.attrChoice && x.choice && x.choice.attr && C.attr[x.choice.attr] > C.limit[x.choice.attr]) x.choice.attr = "";
      });
      C = compute();
      if (removed.length) notice = "Removed because their requirements are no longer met: " + uniq(removed).join(", ") + ".";
      saveState(S);
    }
    function matchKind(slug, k) {
      var e = D.bySlug[slug]; if (!e || !e.has(k.tag)) return false;
      if (k.tag === "spell" && k.cantrip != null && (e.has("cantrip") !== k.cantrip)) return false;
      if (k.level) { var lv = ["1st", "2nd", "3rd", "4th", "5th", "6th", "7th", "8th", "9th"].filter(function (x) { return e.has(x); })[0]; if (lv && lv !== ordinalTag(k.level)) return false; }
      return true;
    }
    function poolFor(spec, t) {
      var base = spec.pool.type === "own" ? t.pickLinks : spec.pool.type === "unlocked" ? C.unlocked : (C.lists[spec.pool.list] || []);
      var kinds = []; spec.alts.forEach(function (a) { a.forEach(function (p) { kinds.push(p.kind); }); });
      return base.filter(function (s) { return kinds.some(function (k) { return matchKind(s, k); }); });
    }
    function preparedSpecs() {
      var out = [], seen = {};
      S.talents.forEach(function (x) { var t = T(x.title); if (t && t.prepared && !seen[t.prepared.dest]) { seen[t.prepared.dest] = 1; out.push(t.prepared); } });
      return out;
    }
    function preparedPool(ps) {
      if (/spellbook/i.test(ps.from)) {
        var all = [];
        Object.keys(S.picks).forEach(function (k) { var inst = instById(k.split(":")[0]); var spec = inst && T(inst.title).picks[+k.split(":")[1] ]; if (spec && spec.dest.toLowerCase() === ps.from.toLowerCase()) all = all.concat(S.picks[k].items || []); });
        return uniq(all);
      }
      return (C.lists[ps.from] || []).filter(function (s) { var e = D.bySlug[s]; return e && e.has("spell"); });
    }
    function preparedMax(ps) {
      var mem = 0;
      S.talents.forEach(function (x) { var t = T(x.title); if (t && t.memory && t.memory.dest.toLowerCase() === ps.dest.toLowerCase()) mem += t.memory.n; });
      return ps.base + (C.attr[ps.attr] || 0) + (C.ranks[ps.rank] || 0) + mem;
    }
    function memSources(ps) {
      var by = {}, ord = [];
      S.talents.forEach(function (x) { var t = T(x.title); if (t && t.memory && t.memory.dest.toLowerCase() === ps.dest.toLowerCase()) { if (!by[t.title]) { by[t.title] = 0; ord.push(t.title); } by[t.title] += t.memory.n; } });
      return ord.map(function (n) { return " + " + esc(n) + " " + by[n]; }).join("");
    }
    function preparedUsed(ps, list) { return sum(list.map(function (s) { var e = D.bySlug[s]; return ps.cantripHalf && e && e.has("cantrip") ? 0.5 : 1; })); }
    function instById(id) { return S.talents.filter(function (x) { return String(x.id) === String(id); })[0]; }
    function destTaken(dest, exceptKey) {
      var out = {};
      Object.keys(S.picks).forEach(function (k) {
        if (k === exceptKey) return;
        var inst = instById(k.split(":")[0]); var spec = inst && T(inst.title).picks[+k.split(":")[1] ];
        if (spec && spec.dest.toLowerCase() === dest.toLowerCase()) (S.picks[k].items || []).forEach(function (s) { out[s] = 1; });
      });
      return out;
    }
    /* --- rendering --- */
    function href(slug) { return rootPath() + slug.split("/").map(encodeURIComponent).join("/"); }
    function a(slugOrTitle, text, cls) {
      var e = D.bySlug[slugOrTitle] || D.byTitle[String(slugOrTitle).toLowerCase()];
      if (!e) return cls ? "" : esc(text || slugOrTitle);
      return '<a class="lcc-link' + (cls ? " " + cls : "") + '" data-router-ignore href="' + esc(href(e.slug)) + '">' + esc(text || e.title) + "</a>";
    }
    var STEPS = [ ["attr", "Attributes"], ["anc", "Ancestry"], ["bg", "Background"], ["tal", "Talents"], ["abil", "Spells & Techniques"], ["gear", "Starting Equipment"], ["stats", "Calculated Stats"], ["ana", "Character Analysis"], ["story", "Backstory"], ["export", "Save Character"] ];
    function card(id, n, title) { return '<section class="lcc-card" id="lcc-' + id + '"><h3><span><span class="lcc-num">' + n + "</span>" + title + '</span><small id="lcc-' + id + '-sub"></small></h3><div class="lcc-body" id="lcc-' + id + '-body"></div></section>'; }
    var activeStep = null;
    function applyFolds() {}
    function skeleton() {
      root.innerHTML =
        '<nav class="lcc-nav" id="lcc-nav"></nav>' +
        '<section class="lcc-card lcc-resume" id="lcc-resume">' + resumeHtml() + "</section>" +
        '<section class="lcc-card" id="lcc-who"><div class="lcc-top"><div class="lcc-grid lcc-whogrid lcc-grow">' + txt("name", "Character name") + txt("player", "Player") + '<div><label for="lcc-f-level">Level</label><select id="lcc-f-level" data-set="level">' + (function () { var o = ""; for (var l = 1; l <= RULES.maxLevel; l++) o += '<option value="' + l + '"' + (lvl() === l ? " selected" : "") + ">" + l + " \u00b7 " + LPT(l) + " LP</option>"; return o; })() + '</select></div></div><button type="button" data-act="reset" class="lcc-reset" title="Clears everything (asks you to click twice)">Reset</button></div><div id="lcc-notice"></div></section>' +
        card("attr", 1, "Attributes") + card("anc", 2, "Ancestry") + card("bg", 3, "Background") +
        card("tal", 4, "Talents") + card("abil", 5, "Spells & Techniques") + card("gear", 6, "Starting Equipment") +
        card("stats", 7, "Calculated Stats") + card("ana", 8, "Character Analysis") + card("story", 9, "Backstory") +
        '<section class="lcc-card" id="lcc-export"><h3><span><span class="lcc-num">10</span>Save Character</span><small id="lcc-export-sub"></small></h3><div id="lcc-check"></div><button class="lcc-primary lcc-export-btn" data-act="export">Save Character</button><p class="lcc-hint">Downloads <code class="lcc-zipname">character.zip</code>, containing a folder for your Obsidian vault. It includes your character sheet, a story note to fill in, a separate note for each NPC, and a README.</p><p class="lcc-hint">Unzip the folder into your vault and keep <code class="lcc-zipname">character.zip</code>. To edit your character later, load the saved file using the option at the top of this page.</p>' +
        "</section>" + "";
      var tb = document.getElementById("lcc-tal-body");
      tb.innerHTML = '<div id="lcc-lp"></div><div id="lcc-tal-notice"></div><div id="lcc-mine"></div><div id="lcc-full"></div><div id="lcc-add"><h4>Add Talents</h4><div class="lcc-bar lcc-filters"><input type="search" id="lcc-q" placeholder="Search talents…" title="Searches talent names, trees and rules text" class="lcc-grow" value="' + esc(S.ui.q) + '"><button type="button" id="lcc-blocked" class="lcc-toggle' + (S.ui.showBlocked ? " on" : "") + '" data-act="locked" aria-pressed="' + (S.ui.showBlocked ? "true" : "false") + '">Show locked</button><span id="lcc-treebtn"></span></div><div id="lcc-browser"></div></div>';
      var gb = document.getElementById("lcc-gear-body");
      gb.innerHTML = '<div id="lcc-gearbar"></div><div id="lcc-packs"></div><div class="lcc-shopbox" id="lcc-shopbox"><h4 class="lcc-shoph" id="lcc-shopsum">Shop</h4><input type="search" id="lcc-shopq" placeholder="Search items…" value="' + esc(S.ui.shopQ) + '"><div id="lcc-shop"></div></div><div id="lcc-cart"></div>';
      root.addEventListener("click", onClick);
      root.addEventListener("change", onChange);
      root.addEventListener("click", function (ev) {
        var l = ev.target && ev.target.closest ? ev.target.closest("a.lcc-link") : null;
        if (!l || ev.button !== 0 || ev.ctrlKey || ev.metaKey || ev.shiftKey || ev.altKey) return;
        ev.preventDefault(); ev.stopPropagation();
        var w = window.open(l.href, "_blank"); if (w) w.opener = null;
      }, true);
      root.addEventListener("input", onInput);
      root.addEventListener("click", function () { if (!FIELD_SIZING) setTimeout(growAll, 0); });
      root.addEventListener("toggle", function () { if (!FIELD_SIZING) setTimeout(growAll, 0); }, true);
      root.addEventListener("toggle", function (ev) { var d = ev.target, c = d.getAttribute && d.getAttribute("data-shopcat"); if (!c || (S.ui.shopQ || "").trim()) return; S.ui.shopOpen = S.ui.shopOpen || {}; S.ui.shopOpen[c] = d.open; saveState(S); }, true);
      window.addEventListener("resize", function () { growAll(); });
      root.addEventListener("change", function (ev) { if (ev.target && ev.target.getAttribute && ev.target.hasAttribute("data-npcpic")) loadNpcPic(ev.target.files && ev.target.files[0], +ev.target.getAttribute("data-npcpic")); if (ev.target && ev.target.getAttribute && ev.target.getAttribute("data-portrait")) loadPortrait(ev.target.files && ev.target.files[0]); if (ev.target && ev.target.getAttribute && ev.target.getAttribute("data-resume")) { startResume(ev.target.files && ev.target.files[0]); ev.target.value = ""; } });
      root.addEventListener("dragover", function (ev) { var rz = ev.target.closest && ev.target.closest("#lcc-resume"); if (rz) { ev.preventDefault(); rz.classList.add("over"); return; } var dz = ev.target.closest && ev.target.closest(".lcc-dropzone"); if (dz) { ev.preventDefault(); dz.classList.add("over"); } });
      root.addEventListener("dragleave", function (ev) { var dz = ev.target.closest && ev.target.closest(".lcc-dropzone"); if (dz) dz.classList.remove("over"); });
      root.addEventListener("drop", function (ev) { var rz = ev.target.closest && ev.target.closest("#lcc-resume"); if (rz) { ev.preventDefault(); rz.classList.remove("over"); startResume(ev.dataTransfer && ev.dataTransfer.files && ev.dataTransfer.files[0]); return; } var dz = ev.target.closest && ev.target.closest(".lcc-dropzone"); if (!dz) return; ev.preventDefault(); dz.classList.remove("over"); loadPortrait(ev.dataTransfer && ev.dataTransfer.files && ev.dataTransfer.files[0]); });
      root.addEventListener("toggle", function (ev) { var d = ev.target; if (!d.getAttribute || !d.getAttribute("data-tree") || (S.ui.q || "").trim()) return; S.ui.openTrees = S.ui.openTrees || {}; S.ui.openTrees[d.getAttribute("data-tree")] = d.open; saveState(S); }, true);
      watchSteps();
    }
    function txt(k, label, ph) { return "<div><label for=\"lcc-f-" + k + "\">" + label + '</label><input type="text" id="lcc-f-' + k + '" data-text="' + k + '" value="' + esc(S[k]) + '" placeholder="' + esc(ph || "") + '"></div>'; }
    var toastTimer = null;
    function toast(html, ms) {
      var host = document.getElementById("lcc-app"), el = document.getElementById("lcc-toast");
      if (!host) return;
      if (!el) {
        el = document.createElement("div"); el.id = "lcc-toast"; el.className = "lcc-toast"; el.setAttribute("role", "status"); el.setAttribute("aria-live", "polite"); host.appendChild(el);
        var pause = function () { clearTimeout(toastTimer); }, resume2 = function () { clearTimeout(toastTimer); toastTimer = setTimeout(hideToast, 4000); };
        el.addEventListener("mouseenter", pause); el.addEventListener("focusin", pause); el.addEventListener("mouseleave", resume2); el.addEventListener("focusout", resume2);
      }
      el.innerHTML = '<div class="lcc-toastmsg">' + html + '</div><button type="button" class="lcc-toastx" data-act="toastx" aria-label="Close notification">\u00d7</button>';
      el.classList.remove("show"); void el.offsetWidth; el.classList.add("show");
      clearTimeout(toastTimer); toastTimer = setTimeout(hideToast, ms || 10000);
    }
    function hideToast() { clearTimeout(toastTimer); var el = document.getElementById("lcc-toast"); if (el) el.classList.remove("show"); }
    function setSub(id, html) { var el = document.getElementById("lcc-" + id + "-sub"); if (el) el.innerHTML = html; }
    function body(id, html) { var el = document.getElementById("lcc-" + id + "-body"); if (el) el.innerHTML = html; }
    function status(ok, text) { return '<span class="lcc-status ' + (ok ? "ok" : "todo") + '">' + esc(text) + "</span>"; }
    var FIELD_SIZING = !!(window.CSS && CSS.supports && CSS.supports("field-sizing", "content"));
    function autoGrow(el) { if (FIELD_SIZING || !el.offsetParent) return; el.style.height = "auto"; el.style.height = (el.scrollHeight + 2) + "px"; }
    function growAll() { if (FIELD_SIZING) return; Array.prototype.forEach.call(document.querySelectorAll("#lcc-app textarea"), autoGrow); }
    function renderAll() {
      C = compute();
      if (notice) { toast('<span class="lcc-toastwarn">' + esc(notice) + "</span>", 15000); notice = ""; }
      renderAttrs(); renderAnc(); renderBg(); renderTalents(); renderAbilities(); renderGear(); renderStats(); renderAnalysis(); renderStory(); renderCheck(); renderNav(); growAll();
    }
    function stepState() {
      var p = problems(), by = {};
      p.forEach(function (x) { (by[x.step] = by[x.step] || []).push(x); });
      return by;
    }
    var curStep = "attr";
    function stepClass(id, by, allDone) {
      var open = id === "export" ? problems().filter(function (x) { return !x.soft; }) : (by[id] || []).filter(function (x) { return !x.soft; });
      var none = id === "abil" && !document.querySelector("#lcc-abil-body .lcc-pick");
      if (open.length) return { cls: "todo", word: "To do", tip: open.map(function (x) { return x.text; }).join(" ") };
      if (id === "gear") { var spentG = Math.round(C.gold * 100) / 100; return spentG > 0 ? { cls: "ok", word: "Done", tip: spentG + " gp spent" } : { cls: allDone ? "ok" : "info", word: "Optional", tip: "Optional" }; }
      if (id === "stats") return { cls: allDone ? "ok" : "info", word: "Automatic", tip: "Calculated for you" };
      if (id === "ana") return { cls: allDone ? "ok" : "info", word: "Automatic", tip: "Worked out from your talents" };
      if (id === "story") { var nn = npcList().length; return nn ? { cls: "ok", word: plural(nn, "NPC"), tip: plural(nn, "NPC") + " listed" } : { cls: allDone ? "ok" : "info", word: "Optional", tip: "Optional" }; }
      if (none) return { cls: allDone ? "ok" : "info", word: S.talents.length ? "Not needed" : "After step 4", tip: "Appears when a talent grants spells, formulas or techniques" };
      return { cls: "ok", word: id === "export" ? "Ready" : "Done", tip: "Done" };
    }
    function renderNav() {
      var by = stepState(), left = Math.round((RULES.gold - C.gold) * 100) / 100;
      var allDone = !problems().filter(function (x) { return !x.soft; }).length;
      var cur = STEPS.filter(function (s) { return s[0] === curStep; })[0] || STEPS[0];
      var h = '<ol class="lcc-navlist">' + STEPS.map(function (s, i) {
        var st = stepClass(s[0], by, allDone);
        return '<li><button type="button" class="lcc-navitem" data-act="goto" data-to="' + s[0] + '" title="' + esc(st.tip) + '"><span class="lcc-navstep ' + st.cls + '">' + (i + 1) + '</span><span class="lcc-navlabel">' + esc(s[1]) + '</span><span class="lcc-navword ' + (/^(Automatic|Optional|Not needed|After)/.test(st.word) ? "info" : st.cls) + '">' + esc(st.cls === "todo" && by[s[0] ] && by[s[0] ][0].short ? by[s[0] ][0].short : st.word) + "</span></button></li>";
      }).join("") + '</ol><button type="button" class="lcc-navmenu-btn" data-act="navmenu" aria-expanded="' + (S.ui.navOpen ? "true" : "false") + '"><span>' + (STEPS.indexOf(cur) + 1) + "/" + STEPS.length + " \u00b7 " + esc(cur[1]) + '</span>' + (function () { var cs = stepClass(cur[0], by, allDone); return '<span class="lcc-navword lcc-menuword ' + (/^(Automatic|Optional|Not needed|After)/.test(cs.word) ? "info" : cs.cls) + '">' + esc(cs.word) + "</span>"; })() + '<span class="lcc-caret" aria-hidden="true"></span></button>';
      if (S.ui.navOpen) h += '<div class="lcc-navpanel">' + STEPS.map(function (s, i) {
        var st = stepClass(s[0], by, allDone);
        return '<button type="button" class="lcc-navrow" data-act="goto" data-to="' + s[0] + '"><span class="lcc-navstep ' + st.cls + '">' + (i + 1) + '</span><span class="lcc-navrowtext"><b>' + esc(s[1]) + '</b><small>' + esc(st.cls === "todo" ? st.tip : st.word) + "</small></span></button>";
      }).join("") + "</div>";
      document.getElementById("lcc-nav").innerHTML = h;
      STEPS.forEach(function (s) { var n = document.querySelector("#lcc-" + s[0] + " .lcc-num"); if (n) n.className = "lcc-num " + stepClass(s[0], by, allDone).cls; });
      applyFolds(by, allDone);
      STEPS.forEach(function (s) {
        if (s[0] === "export") return;
        var st = stepClass(s[0], by, allDone);
        setSub(s[0], '<span class="lcc-status ' + (st.cls === "todo" ? "todo" : st.cls === "ok" && !/^(Automatic|Optional|Not needed|After)/.test(st.word) ? "ok" : "opt") + '">' + st.word + "</span>");
      });
      var ex = stepClass("export", by, allDone);
      var es = document.getElementById("lcc-export-sub"); if (es) es.innerHTML = '<span class="lcc-status ' + (ex.cls === "todo" ? "todo" : "ok") + '">' + ex.word + "</span>";
    }
    function watchSteps() {
      if (!("IntersectionObserver" in window)) return;
      var io = new IntersectionObserver(function (entries) {
        entries.forEach(function (en) {
          if (!en.isIntersecting) return;
          var id = en.target.id.replace("lcc-", "");
          if (id === "who") id = "attr";
          if (id !== curStep) { curStep = id; renderNav(); }
        });
      }, { rootMargin: "-25% 0px -70% 0px" });
      root.querySelectorAll("section.lcc-card").forEach(function (sec) { io.observe(sec); });
    }
    function clampPb() { ATTRS.forEach(function (x) { var v = S.pb[x] || 0; if (v < RULES.pbMin || v > RULES.pbMax) S.pb[x] = Math.max(RULES.pbMin, Math.min(RULES.pbMax, v)); }); }
    function pbSpent() { return sum(ATTRS.map(function (x) { return RULES.pbCost[String(S.pb[x] || 0)] || 0; })); }
    function stepper(act, extra, v, canDown, canUp, shown, whyDown, whyUp) {
      var dl = canDown || !whyDown ? "Decrease" : "Decrease (" + whyDown + ")", ul = canUp || !whyUp ? "Increase" : "Increase (" + whyUp + ")";
      return '<span class="lcc-stepper"><button type="button" class="lcc-sbtn" data-act="' + act + '" ' + extra + ' data-d="-1" aria-label="' + esc(dl) + '"' + (canDown || !whyDown ? "" : ' title="' + esc(whyDown) + '"') + (canDown ? "" : " disabled") + '>−</button><b>' + shown + '</b><button type="button" class="lcc-sbtn" data-act="' + act + '" ' + extra + ' data-d="1" aria-label="' + esc(ul) + '"' + (canUp || !whyUp ? "" : ' title="' + esc(whyUp) + '"') + (canUp ? "" : " disabled") + ">+</button></span>";
    }
    function renderAttrs() {
      var pb = S.method !== "sa", spent = pbSpent(), left = RULES.pbBudget - spent, cc = {};
      ATTRS.forEach(function (x) { var v = S.pb[x] || 0; if (v < RULES.pbMax) { var c = (RULES.pbCost[String(v + 1)] || 0) - (RULES.pbCost[String(v)] || 0); cc[c] = (cc[c] || 0) + 1; } });
      var commonCost = +(Object.keys(cc).sort(function (p, q) { return cc[q] - cc[p]; })[0] || 0);
      var seg = function (v, label) { var on = (S.method || "pb") === v; return '<label class="' + (on ? "on" : "") + '"><input type="radio" name="lcc-method" data-set="method" value="' + v + '"' + (on ? " checked" : "") + "> " + label + "</label>"; };
      var h = '<div class="lcc-bar"><div class="lcc-seg">' + seg("pb", "Point buy") + seg("sa", "Standard Arrays") + "</div>";
      var free = RULES.pbBudget - ATTRS.length * (RULES.pbCost["0"] || 0);
      var back = -sum(ATTRS.map(function (x) { var c = RULES.pbCost[String(S.pb[x] || 0)] || 0; return c < 0 ? c : 0; }));
      if (pb) h += '<span class="lcc-pill ' + (left === 0 ? "lcc-ok" : left < 0 ? "lcc-bad" : "lcc-warn") + '"><b>' + left + "</b> of " + (free + back) + " points left" + (back ? " (" + free + " + " + back + " from lowering)" : "") + "</span>";
      else h += '<select data-set="saName" class="lcc-auto"><option value="">Choose an array…</option>' + Object.keys(RULES.arrays).map(function (k) { return "<option" + (S.saName === k ? " selected" : "") + ' value="' + esc(k) + '">' + esc(k) + " (" + RULES.arrays[k].map(sgn).join(", ") + ")</option>"; }).join("") + "</select>";
      h += "</div>";
      var limits = uniq(ATTRS.map(function (x) { return sgn(C.limit[x]); })), oneLimit = limits.length === 1;
      h += '<p class="lcc-hint">' + (pb ? "Every attribute starts at 0 and you have " + free + " points to raise them. Total cost per attribute: " + [1, 2, 3, 4, 5, 6].filter(function (q) { return q <= RULES.pbMax; }).map(function (q) { return sgn(q) + "\u00a0=\u00a0" + (RULES.pbCost[String(q)] - (RULES.pbCost["0"] || 0)); }).join(", ") + ". Lowering gives points back: " + [-1, -2, -3, -4].filter(function (q) { return q >= RULES.pbMin; }).map(function (q) { return sgn(q) + "\u00a0=\u00a0" + ((RULES.pbCost["0"] || 0) - RULES.pbCost[String(q)]) + "\u00a0back"; }).join(", ") + "." : "Choose an array, then give each attribute one of its values.") + "\u00a0" + a(pb ? "Point Buy" : "Standard Array", "How it works", "lcc-rules") + "</p>";
      var arr = RULES.arrays[S.saName], used = {};
      if (!pb) ATTRS.forEach(function (x) { if (S.sa[x] !== "" && S.sa[x] != null) used[S.sa[x] ] = x; });
      var mod = function (v) { return '<span class="lcc-amod' + (v ? "" : " zero") + '">' + sgn(v || 0) + "</span>"; };
      h += '<div class="lcc-attrs"><div class="lcc-arow lcc-ahead"><span>Attribute</span><span class="lcc-acell">' + (pb ? "Bought" : "Value") + '</span><span>Size</span><span title="From Increased Attribute and similar talents"><span class="lcc-hd-lg">Increased</span><span class="lcc-hd-sm">Inc.</span></span><span>Total</span></div>';
      ATTRS.forEach(function (x) {
        var cell, costTxt = "";
        if (!pb) {
          cell = arr ? '<select data-sa="' + x + '" class="lcc-auto" aria-label="' + x + '"><option value="">—</option>' + arr.map(function (v, i) { var taken = used[i] && used[i] !== x; return '<option value="' + i + '"' + (String(S.sa[x]) === String(i) ? " selected" : "") + (taken ? " disabled" : "") + ">" + sgn(v) + "</option>"; }).join("") + "</select>" : '<span class="lcc-muted">choose an array</span>';
        } else {
          var v = S.pb[x] || 0;
          var upCost = v >= RULES.pbMax ? null : (RULES.pbCost[String(v + 1)] || 0) - (RULES.pbCost[String(v)] || 0);
          cell = stepper("pb", 'data-attr="' + x + '"', v, v > RULES.pbMin, upCost != null && upCost <= left, sgn(v), "lowest value " + sgn(RULES.pbMin), upCost == null ? "highest value" : "not enough points left"); costTxt = (function () { var net = (RULES.pbCost[String(v)] || 0) - (RULES.pbCost["0"] || 0); var a1 = (net > 0 ? net + " spent" : net < 0 ? -net + " back" : "") + (v <= RULES.pbMin ? " (min)" : upCost == null ? " (max)" : ""), b1 = upCost == null || left <= 0 ? "" : "+1 costs " + upCost; return [a1.trim(), b1].filter(Boolean).join(" \u00b7 "); })();
        }
        var over = C.attr[x] > C.limit[x];
        h += '<div class="lcc-arow"><span class="lcc-aname"><span>' + a(x) + ' <span class="lcc-abbr">' + ABBR[x] + "</span></span>" + (costTxt ? '<small class="lcc-cost">' + esc(costTxt) + "</small>" : "") + '</span><span class="lcc-acell">' + cell + "</span>" + mod(C.adj[x]) + mod(C.inc[x]) + '<span class="lcc-atotal"><b class="' + (over ? "lcc-bad" : "") + '">' + sgn(C.attr[x]) + "</b>" + (oneLimit ? "" : "<small>limit " + sgn(C.limit[x]) + "</small>") + "</span></div>";
      });
      h += '</div><p class="lcc-hint lcc-alegend">Size comes from your ancestry\u2019s size; Increased<span class="lcc-hd-sm"> (Inc.)</span> comes from talents such as Increased Attribute.</p>';
      body("attr", h);
    }
    function renderAnc() {
      var prim = D.ancestries.filter(function (x) { return x.primary; });
      var h = '<div class="lcc-grid"><div><label for="lcc-f-primary">Primary ancestry</label><select id="lcc-f-primary" data-set="primary"><option value="">Choose…</option>' +
        prim.map(function (x) { return '<option value="' + esc(x.title) + '"' + (S.primary === x.title ? " selected" : "") + ">" + esc(x.title) + "</option>"; }).join("") + '</select><div class="lcc-hint">Sets size, speed and lifespan.</div></div>';
      var canExtra = C.lp - (S.extra ? RULES.extraAncestryLp : 0) + RULES.extraAncestryLp <= LPT();
      h += '<div><label for="lcc-f-extra">Additional ancestry <span class="lcc-muted">(optional)</span></label><select id="lcc-f-extra" data-set="extra"><option value="">None</option>' +
        D.ancestries.filter(function (x) { return x.title !== S.primary; }).map(function (x) { return '<option value="' + esc(x.title) + '"' + (S.extra === x.title ? " selected" : "") + (!canExtra && S.extra !== x.title ? " disabled" : "") + ">" + esc(x.title) + "</option>"; }).join("") + '</select><div class="lcc-hint">Costs ' + RULES.extraAncestryLp + " LP, which counts toward the " + RULES.ancestryLp + " ancestry LP.</div></div></div>";
      var p = anc(S.primary);
      if (p) {
        h += '<div class="lcc-facts"><span><small>Size</small><b>' + esc(C.size) + "</b></span><span><small>Walking speed</small><b>" + C.speed + " m</b></span>" + (lifespanTxt() ? "<span><small>Lifespan</small><b>" + esc(lifespanTxt()) + "</b></span>" : "") + "</div>";
        var parts = Object.keys(C.adj).map(function (k) { return ABBR[k] + " " + sgn(C.adj[k]); });
        if (parts.length) h += '<p class="lcc-hint">' + esc(C.size) + " size adjusts your attributes and their limits: " + parts.join(", ") + ". Already included in step 1.</p>";
      }
      body("anc", h);
    }
    function rankTable(kind, list, cap, total, labelFn) {
      var store = S[kind], used = sum(Object.keys(store).map(function (k) { return store[k] || 0; })), left = total - used, isExp = kind === "expertise";
      var key = "show_" + kind, collapsible = false, incCol = true, lvl1 = (parseInt(S.level, 10) || 1) <= 1;
      var full = list;
      if (collapsible) list = list.filter(function (x) { return store[x.title] || C.skillBonus[x.title]; });
      var h = '<div class="lcc-subhead"><span class="lcc-pill ' + (left === 0 ? "lcc-ok" : left < 0 ? "lcc-bad" : "lcc-warn") + '"><b>' + left + "</b> of " + total + " ranks left</span>" + (cap ? '<span class="lcc-muted">The maximum rank at character creation is ' + cap + ".</span>" : "") + "</div>";
      var row = function (x) {
        var v = store[x.title] || 0;
        var bonus = kind === "saves" ? (C.ranks[x.title] || 0) : (C.skillBonus[x.title] || 0);
        var mod = isExp ? (v + bonus) : ((x.attr ? C.attr[x.attr] : 0) + v + bonus);
        return '<div class="lcc-rank' + (v ? " on" : "") + (incCol ? " inc" : "") + '"><span class="lcc-rname">' + a(x.title, labelFn ? labelFn(x) : x.title) + (x.attr && kind !== "saves" ? ' <span class="lcc-abbr">' + ABBR[x.attr] + "</span>" : "") + "</span>" +
          stepper("rank", 'data-kind="' + kind + '" data-k="' + esc(x.title) + '"', v, v > 0, left > 0 && !(cap && (v >= cap || (lvl1 && v + bonus >= cap))), v, "already 0", cap && (v >= cap || (lvl1 && v + bonus >= cap)) ? "maximum rank " + cap : "no ranks left") +
          (incCol ? (bonus ? '<button type="button" class="lcc-rinc" data-act="incinfo" data-k="' + esc(x.title) + '" title="' + esc(incFrom(x.title)) + '" aria-label="' + esc(x.title + ": " + incFrom(x.title)) + '">+' + bonus + "</button>" : '<span class="lcc-rinc none">+0</span>') : "") +
          '<b class="lcc-rtotal">' + sgn(mod) + "</b></div>";
      };
      var head = '<div class="lcc-rank lcc-rhead' + (incCol ? " inc" : "") + '"><span></span><span>Ranks</span>' + (incCol ? '<span title="From Skill Practice and similar talents"><span class="lcc-hd-lg">Increased</span><span class="lcc-hd-sm">Inc.</span></span>' : "") + "<span>Total</span></div>";
      if (list.length) {
        var half = Math.ceil(list.length / 2), cols = list.length > 3 ? [list.slice(0, half), list.slice(half)] : [list];
        h += '<div class="lcc-ranks two">' + cols.map(function (col, i) { return '<div class="lcc-rcol' + (i ? " second" : "") + '">' + head + col.map(row).join("") + "</div>"; }).join("") + "</div>";
      }
      return h;
    }
    function renderBg() {
      var h = "<h4>Saving Throws " + a("Saving Throw", "rules", "lcc-rules") + "</h4>" + rankTable("saves", D.saves, 0, RULES.saveRanks, function (x) { return x.attr; });
      h += "<h4>General Skills " + a("General Skill", "rules", "lcc-rules") + "</h4>" + rankTable("skills", D.skills, RULES.skillCap, RULES.skillRanks) + '<p class="lcc-hint lcc-alegend">Increased (Inc.) comes from talents such as Skill Practice; choose its skills on the talent card in step\u00a04. Click or tap a value to see where it comes from.</p>';
      var ranked = D.experts.filter(function (x) { return S.expertise[x.title] || C.skillBonus[x.title] || S.ui.expOpen === x.title; });
      var eUsed = sum(Object.keys(S.expertise).map(function (k) { return S.expertise[k] || 0; }));
      h += "<h4>Expertise " + a("Expertise", "rules", "lcc-rules") + "</h4>" + rankTable("expertise", ranked, RULES.expCap, RULES.expRanks);
      h += '<div class="lcc-addexp"><label for="lcc-addexp">Add an expertise</label><select id="lcc-addexp" data-addexp="1"' + (eUsed < RULES.expRanks ? "" : " disabled") + '><option value="">' + (eUsed < RULES.expRanks ? "Choose from " + D.experts.length + " expertises\u2026" : "All ranks used") + "</option>" + D.experts.filter(function (x) { return ranked.indexOf(x) < 0; }).map(function (x) { return '<option value="' + esc(x.title) + '">' + esc(x.title) + "</option>"; }).join("") + "</select>" + (eUsed < RULES.expRanks ? "" : '<div class="lcc-hint">Lower an expertise to add a different one.</div>') + "</div>";
      body("bg", h);
    }
    function lpBar() {
      var need = Math.max(0, RULES.ancestryLp - C.ancLp), lpLeft = LPT() - C.lp;
      var cell = function (cls, label, val) { return '<span class="lcc-lpcell ' + cls + '"><small>' + label + "</small><b>" + val + "</b></span>"; };
      return '<div class="lcc-lpmeter">' + cell(lpLeft < 0 ? "lcc-bad" : lpLeft ? (need ? "lcc-warn" : "lcc-neutral") : "lcc-ok", lpLeft < 0 ? "LP over budget" : "LP left", (lpLeft < 0 ? -lpLeft : lpLeft) + " of " + LPT() + (lvl() > 1 ? " (level " + lvl() + ")" : "")) + cell(need ? "lcc-warn" : "lcc-ok", "Ancestry, min " + RULES.ancestryLp, C.ancLp + " LP") + "</div>" + (lpLeft > 0 && !need ? '<p class="lcc-hint lcc-lpnote">' + plural(lpLeft, "LP") + " unspent; you can keep " + (lpLeft === 1 ? "it" : "them") + " for later.</p>" : "");
    }
    function ancOf(t) { var mine = [S.primary, S.extra].filter(Boolean); var hit = null; (t.req.groups || []).forEach(function (g) { g.forEach(function (it) { if (it.type === "ancestry" && mine.indexOf(it.name) >= 0 && !hit) hit = it.name; }); }); return hit; }
    function hasChoices(t) { return !!(t.attrChoice || t.skillPractice || t.options.length); }
    function renderTalents() {
      document.getElementById("lcc-lp").innerHTML = lpBar();
      var groups = [], byTitle = {};
      S.talents.forEach(function (x) {
        var t = T(x.title); if (!t) return;
        if (!hasChoices(t) && byTitle[t.title]) { byTitle[t.title].ids.push(x.id); return; }
        var g = { t: t, x: x, ids: [x.id] }; groups.push(g); if (!hasChoices(t)) byTitle[t.title] = g;
      });
      var renderMine = function (g) {
        var t = g.t, n = g.ids.length, pick = "";
        if (t.picks.length) {
          var pdone = g.ids.every(function (id) { return t.picks.every(function (spec, si) { var st = S.picks[id + ":" + si]; var al = st && spec.alts[st.alt || 0]; return st && al && (st.items || []).length >= sum(al.map(function (q) { return q.n; })); }); });
          var dn = esc(uniq(t.picks.map(function (p) { return p.dest; })).join(" and "));
          pick = pdone ? '<span class="lcc-mtpick"><span class="lcc-mtdot"> \u00b7 </span>' + dn + ' picks chosen in <button type="button" class="lcc-linkbtn quiet" data-act="goto" data-to="abil">step\u00a05</button>.</span>' : '<span class="lcc-mtpick todo"><span class="lcc-mtdot"> \u00b7 </span>Choose its ' + dn + ' picks in <button type="button" class="lcc-linkbtn" data-act="goto" data-to="abil">step\u00a05</button>.</span>';
        }
        var meta = (n > 1 ? '<span class="lcc-nw">' + t.cost + "\u00a0LP each</span> " + '<span class="lcc-nw">(' + t.cost * n + "\u00a0LP)</span>" : '<span class="lcc-nw">' + t.cost + "\u00a0LP</span>") + " \u00b7 " + (t.isAncestry ? esc(ancOf(t) || "Ancestry") : esc(t.tree || t.group));
        var h = '<div class="lcc-mytalent"><div class="lcc-mthead"><span class="lcc-mtname lcc-mtline"><b>' + a(t.slug) + '</b><span class="lcc-mtmeta"><span class="lcc-mtdot"> \u00b7 </span>' + meta + "</span>" + pick + "</span>" +
          '<span class="lcc-mtactions">' + (n > 1 ? '<span class="lcc-copies">' + stepper("tcopy", 'data-id="' + g.ids[g.ids.length - 1] + '" data-t="' + esc(t.title) + '"', n, true, !addBlock(t), "\u00d7" + n) + "</span>" : "") + '<button type="button" class="lcc-remove" data-act="' + (n > 1 ? "delall" : "del") + '" data-id="' + g.ids[g.ids.length - 1] + '" data-t="' + esc(t.title) + '" aria-label="Remove ' + esc(t.title) + '">Remove' + (n > 1 ? " all" : "") + "</button></span></div>";
        h += choiceUI(g.x, t);
        return h + "</div>";
      }, mine;
      var rows = groups.map(function (g) { return { k: g.t.title, h: renderMine(g) }; });
      if (S.extra && groups.length) rows.push({ k: String(S.extra), h: '<div class="lcc-mytalent"><div class="lcc-mthead"><span class="lcc-mtname lcc-mtline"><b>' + a(S.extra) + '</b><span class="lcc-mtmeta"><span class="lcc-mtdot"> \u00b7 </span>' + RULES.extraAncestryLp + '\u00a0LP \u00b7 Additional ancestry</span></span></div></div>' });
      rows.sort(function (p, q) { return p.k.toLowerCase().localeCompare(q.k.toLowerCase()); });
      mine = groups.length ? rows.map(function (r) { return r.h; }).join("") : "";
      document.getElementById("lcc-mine").innerHTML = mine ? '<div class="lcc-mylist">' + mine + "</div>" : '<p class="lcc-hint">' + (S.primary ? "No talents yet. Start with your ancestry talents (first group below): at least " + RULES.ancestryLp + " LP must go to them." : 'No talents yet. <button type="button" class="lcc-linkbtn" data-act="goto" data-to="anc">Pick an ancestry in step 2</button> to see your ancestry talents; at least ' + RULES.ancestryLp + " LP must go to them.") + "</p>";
      var full = C.lp >= LPT();
      document.getElementById("lcc-full").innerHTML = full ? '<div class="lcc-msg lcc-okmsg">All ' + LPT() + ' LP are spent. Remove a talent above to choose a different one. <button type="button" class="lcc-linkbtn quiet" data-act="browse">' + (S.ui.browse ? "Hide talent list" : "Browse talents anyway") + "</button></div>" : "";
      var showAdd = !full || S.ui.browse;
      document.getElementById("lcc-add").style.display = showAdd ? "" : "none";
      if (showAdd) renderBrowser();
    }
    function choiceUI(x, t) {
      var h = "";
      x.choice = x.choice || {};
      if (t.attrChoice) {
        h += '<label>Attribute to increase by ' + t.attrChoice + '</label><select data-choice="attr" data-id="' + x.id + '"><option value="">Choose…</option>' + ATTRS.map(function (k) {
          var would = C.attr[k] + (x.choice.attr === k ? 0 : t.attrChoice);
          return '<option value="' + k + '"' + (x.choice.attr === k ? " selected" : "") + (would > C.limit[k] ? " disabled" : "") + ">" + k + " (" + sgn(C.attr[k]) + ", limit " + sgn(C.limit[k]) + ")</option>";
        }).join("") + "</select>";
      }
      if (t.skillPractice) {
        var names = D.skills.concat(D.experts).map(function (s) { return s.title; });
        var sp = t.skillPractice, mode = x.choice.mode || "one";
        h += '<div class="lcc-spchoice"><div><label>Option</label><select data-choice="mode" data-id="' + x.id + '"><option value="one"' + (mode === "one" ? " selected" : "") + ">+" + sp.one + " to one skill or expertise</option><option value=\"many\"" + (mode === "many" ? " selected" : "") + ">+" + sp.manyBy + " to " + sp.many + " different skills or expertises</option></select>";
        var lv1 = (parseInt(S.level, 10) || 1) <= 1, other = rankTotals(x.id).sk, by = mode === "many" ? sp.manyBy : sp.one;
        var optOf = function (sel, n) { var dup = mode === "many" && (x.choice.skills || []).indexOf(n) >= 0 && sel !== n, isE = D.experts.some(function (q) { return q.title === n; }), capN = isE ? RULES.expCap : RULES.skillCap, cur = (isE ? S.expertise[n] : S.skills[n]) || 0, over = lv1 && sel !== n && cur + (other[n] || 0) + by > capN; return "<option" + (sel === n ? " selected" : "") + (dup || over ? " disabled" : "") + ">" + esc(n) + (over ? " (rank " + capN + " limit)" : "") + "</option>"; };
        var srt = function (l) { return l.map(function (q) { return q.title; }).sort(function (p, q) { return p.localeCompare(q); }); };
        var opt = function (sel, k, idx) { return '<select data-choice="' + k + '" data-id="' + x.id + '"' + (idx != null ? ' data-i="' + idx + '"' : "") + '><option value="">Choose…</option><optgroup label="General Skills">' + srt(D.skills).map(function (n) { return optOf(sel, n); }).join("") + '</optgroup><optgroup label="Expertise">' + srt(D.experts).map(function (n) { return optOf(sel, n); }).join("") + "</optgroup></select>"; };
        h += "</div>";
        if (mode === "many") { x.choice.skills = x.choice.skills || []; h += '<div class="lcc-spmany"><label>Skills (+' + sp.manyBy + " each)</label>"; for (var i = 0; i < sp.many; i++) h += opt(x.choice.skills[i] || "", "skills", i); h += "</div>"; }
        else h += "<div><label>Skill (+" + sp.one + ")</label>" + opt(x.choice.skill || "", "skill") + "</div>";
        h += "</div>";
      }
      if (t.options.length) {
        h += '<label>Choose one</label><select data-choice="option" data-id="' + x.id + '"><option value="">Choose…</option>' + t.options.map(function (o) { return "<option" + (x.choice.option === o ? " selected" : "") + ' value="' + esc(o) + '">' + esc(o.length > 110 ? o.slice(0, 107) + "…" : o) + "</option>"; }).join("") + "</select>";
      }
      return h ? '<div class="lcc-choicebox">' + h + "</div>" : "";
    }
    function syncLocked() { var cb = document.getElementById("lcc-blocked"); if (cb) { cb.classList.toggle("on", !!S.ui.showBlocked); cb.setAttribute("aria-pressed", S.ui.showBlocked ? "true" : "false"); } }
    function groupShut(g) { var m = S.ui.closedGroups || {}; return m[g] == null ? g !== "Ancestry Talents" : !!m[g]; }
    function groupOf(t) { if (t.isAncestry) return "Ancestry Talents"; var g = (t.group || "").replace(/&amp;/g, "&").trim(); if (!g) return "Other Talents"; return g.replace(/ Talents?$/, "") + " Talents"; }
    var OTHER_TREE = "Other Talents";
    function treeOf(t) {
      if (t.isAncestry) { var an = ancOf(t); if (an) return an + " Talents"; }
      var tr = (t.tree || "").replace(/&amp;/g, "&").replace(/\s+/g, " ").trim();
      if (!tr) return t.isAncestry ? "Ancestry Talents" : OTHER_TREE;
      return t.isAncestry && /Ancestry/.test(tr) && !/,|&/.test(tr) ? tr + " Talents" : tr;
    }
    function renderBrowser() {
      var q = (S.ui.q || "").toLowerCase().trim(), show = S.ui.showBlocked;
      var ancs = [S.primary, S.extra].filter(Boolean).map(function (x) { return x.toLowerCase(); });
      var rows = [], shown = 0, locked = 0;
      var list = D.talents.filter(function (t) {
        if (t.isAncestry && t.req.groups.length && !t.req.bad) {
          var forMine = t.req.groups.some(function (g) { return g.some(function (it) { return it.type === "ancestry" && ancs.indexOf(it.name.toLowerCase()) >= 0; }); });
          if (!forMine && !q) return false;
        }
        if (q && (t.title + " " + t.tree + " " + t.group + " " + (q.length > 3 ? t.entry.text() : "")).toLowerCase().indexOf(q) < 0) return false;
        return true;
      });
      var byGroup = {}, mineT = {};
      S.talents.forEach(function (x) { var tt = T(x.title); if (tt) mineT[groupOf(tt) + "|" + treeOf(tt)] = 1; });
      var lockedG = {};
      list.forEach(function (t) { if (groupOf(t) === "Other Talents") return; var why = addBlock(t); if (why) { locked++; lockedG[groupOf(t)] = (lockedG[groupOf(t)] || 0) + 1; } if (why && !show) return; var k = groupOf(t) + "|" + treeOf(t); (byGroup[k] = byGroup[k] || []).push({ t: t, why: why }); shown++; });
      var isAncT = function (k) { return byGroup[k].some(function (o) { return o.t.isAncestry; }); };
      var gName = function (k) { return k.split("|")[0]; }, tName = function (k) { return k.split("|").slice(1).join("|"); };
      var lastG = /^(Other|Narrative) Talents$/;
      var order = Object.keys(byGroup).sort(function (x, y) { var gx = gName(x), gy = gName(y); return (isAncT(y) ? 1 : 0) - (isAncT(x) ? 1 : 0) || (lastG.test(gx) ? 1 : 0) - (lastG.test(gy) ? 1 : 0) || gx.localeCompare(gy) || (tName(x) === OTHER_TREE) - (tName(y) === OTHER_TREE) || tName(x).localeCompare(tName(y)); });
      var curG = null;
      order.forEach(function (g) {
        if (gName(g) !== curG) { curG = gName(g); var gc = order.filter(function (k) { return gName(k) === curG; }).reduce(function (n, k) { return n + byGroup[k].filter(function (o) { return !o.why; }).length; }, 0), gShut = !q && !!groupShut(curG); rows.push('<button type="button" class="lcc-tgh' + (gShut ? " shut" : "") + '" data-act="tgroup" data-g="' + esc(curG) + '" aria-expanded="' + (gShut ? "false" : "true") + '"' + (q ? " disabled" : "") + '><span><span class="lcc-tgcaret" aria-hidden="true"></span>' + esc(curG) + '</span><span>' + gc + " available</span></button>"); }
        if (!q && groupShut(curG)) return;
        var items = byGroup[g];
        items.sort(function (p, r) { return (p.why ? 1 : 0) - (r.why ? 1 : 0) || p.t.cost - r.t.cost || p.t.title.localeCompare(r.t.title); });
        var ot = (S.ui.openTrees || {})[g], open = q || (ot == null ? isAncT(g) : ot) ? " open" : "";
        var avail = items.filter(function (o) { return !o.why; }).length;
        var prev = items.filter(function (o) { return !o.why; }).map(function (o) { return o.t.title + " " + o.t.cost + "\u00a0LP"; }).join(", ");
        rows.push('<details class="lcc-tgroup"' + open + ' data-tree="' + esc(g) + '"><summary><span>' + esc(tName(g)) + '</span><span class="lcc-tprev">' + esc(prev) + '</span><span class="lcc-tcount">' + (mineT[g] ? '<span class="lcc-pill lcc-ok">taken</span> ' : "") + (show && avail < items.length ? avail + " of " + items.length + " available" : "") + "</span></summary>");
        items.forEach(function (o) {
          var t = o.t, cnt = S.talents.filter(function (x) { return x.title === t.title; }).length;
          rows.push('<div class="lcc-talent' + (o.why ? " blocked" : "") + '"><button type="button" class="lcc-add" data-act="add" data-t="' + esc(t.title) + '"' + (o.why ? " disabled" : "") + ' aria-label="Add ' + esc(t.title) + '">+</button><div class="lcc-tmain"><div class="lcc-tname">' + a(t.slug) + (cnt ? ' <span class="lcc-pill lcc-ok">' + (maxOf(t) > 1 && maxOf(t) < 99 ? "taken " + cnt + " of " + maxOf(t) : "taken" + (cnt > 1 ? " ×" + cnt : "")) + "</span>" : "") +
            "</div>" +
            (t.reqText ? (function () { var rt = t.reqText.replace(/([A-Z][A-Za-z ]*? List) must not be empty/g, "at least one spell on your $1"), met = !reqCheck(t); return '<div class="lcc-req' + (met ? " met" : "") + '">' + (met ? "Requirement met: " : "Requires ") + esc(rt) + "</div>"; })() : "") + (o.why ? '<div class="lcc-why">' + esc(o.why) + "</div>" : "") +
            "</div>" +
            '<span class="lcc-pill lcc-cost-pill">' + t.cost + " LP</span></div>");
        });
        rows.push("</details>");
      });
      var empty = !rows.length ? '<p class="lcc-hint">' + (locked && !show ? "Every matching talent is locked. Press “Show locked” to see what each one needs." : "No talents match your search.") + "</p>" : "";
      var visT = order.filter(function (g) { return !groupShut(gName(g)); });
      var allOpen = visT.length && visT.every(function (g) { var ot = (S.ui.openTrees || {})[g]; return ot == null ? byGroup[g].some(function (o) { return o.t.isAncestry; }) : ot; });
      var gNames = uniq(order.map(gName)), allShut = gNames.length && gNames.every(function (x) { return groupShut(x); }), anyShut = gNames.some(function (x) { return groupShut(x); });
      var treeBtn = order.length > 1 && !q ? ('<button type="button" class="lcc-toggle" data-act="trees" data-open="' + (allOpen && !allShut ? "0" : "1") + '">' + (allOpen && !allShut ? "Collapse all trees" : "Expand all trees") + "</button>") + '<button type="button" class="lcc-toggle" data-act="tgroups" data-open="' + (anyShut ? "1" : "0") + '">' + (anyShut ? "Expand all groups" : "Collapse all groups") + "</button>" : "";
      var tbs = document.getElementById("lcc-treebtn"); if (tbs) tbs.innerHTML = treeBtn;
      document.getElementById("lcc-browser").innerHTML = '<p class="lcc-hint">' + (show ? shown + " talents shown, including locked ones." : plural(shown, "talent") + " you can take now." + (locked ? " Press \u201cShow locked\u201d to see the rest and what they need." : "")) + "</p>" + rows.join("") + empty;
    }
    function itemGroup(s) {
      var e = D.bySlug[s]; if (!e) return { key: "z", label: "Other" };
      if (e.has("spell")) {
        if (e.has("cantrip")) return { key: "0", label: "Cantrips" };
        for (var lv = 1; lv <= 9; lv++) if (e.has(ordinalTag(lv))) return { key: String(lv), label: ordinalTag(lv) + " Level Spells" };
        return { key: "9z", label: "Spells" };
      }
      var lab = e.tags.filter(function (t) { return PICK_TAGS.indexOf(t) >= 0; })[0] || "";
      var names = { alchemical_formula: "Alchemical Formulas", rune: "Runes", schema: "Schemas", martial_technique: "Martial Techniques", ki_technique: "Ki Techniques", fighting_stance: "Fighting Stances" };
      return { key: "m" + lab, label: names[lab] || "Options" };
    }
    function grouped(list) {
      var g = {}, order = [];
      list.forEach(function (s) { var k = itemGroup(s); if (!g[k.key]) { g[k.key] = { label: k.label, items: [] }; order.push(k.key); } g[k.key].items.push(s); });
      order.sort();
      return order.map(function (k) { var x = g[k]; x.items.sort(function (p, q) { return D.bySlug[p].title.localeCompare(D.bySlug[q].title); }); return x; });
    }
    function chip(s, on, disabled, kind, key, tip, note) {
      var e = D.bySlug[s];
      return '<button type="button" class="lcc-chip' + (on ? " on" : "") + (note ? " dup" : "") + '" aria-pressed="' + (on ? "true" : "false") + '"' + (tip ? ' title="' + esc(tip) + '"' : "") + ' data-act="chip" data-kind="' + kind + '" data-key="' + esc(key) + '" data-s="' + esc(s) + '"' + (disabled ? " disabled" : "") + ">" + esc(e.title) + (note ? '<small> \u00b7 ' + esc(note) + "</small>" : "") + "</button>";
    }
    function countPill(n, max, label) { var l = max - n; return '<span class="lcc-pill ' + (l === 0 ? "lcc-ok" : l < 0 ? "lcc-bad" : "lcc-warn") + '"><b>' + n + "</b> of " + max + " " + (label || "chosen") + "</span>"; }
    function renderAbilities() {
      var h = "";
      S.talents.forEach(function (x) {
        var t = T(x.title); if (!t) return;
        t.picks.forEach(function (spec, si) {
          var key = x.id + ":" + si;
          var st = S.picks[key] = S.picks[key] || { alt: 0, items: [] };
          if (st.alt >= spec.alts.length) st.alt = 0;
          var alt = spec.alts[st.alt];
          var pool = poolFor(spec, t);
          var taken = destTaken(spec.dest, key);
          var counts = alt.map(function (p) { return st.items.filter(function (s) { return matchKind(s, p.kind); }).length; });
          var done = counts.every(function (n, i) { return n === alt[i].n; }) && st.items.length === sum(alt.map(function (p) { return p.n; }));
          var opts = pool.filter(function (s) { return alt.some(function (p) { return matchKind(s, p.kind); }); });
          var dups = opts.filter(function (s) { return taken[s] && st.items.indexOf(s) < 0; });
          opts = opts.filter(function (s) { return dups.indexOf(s) < 0; });
          var collapsed = false;
          var groups = grouped(opts);
          var partGroups = alt.map(function (p) { return groups.filter(function (g) { return g.items.some(function (s) { return matchKind(s, p.kind); }); }).length; });
          h += '<div class="lcc-pick' + (collapsed ? " collapsed" : "") + '"><div class="lcc-pick-head"><span><b>' + a(t.slug) + '</b> <span class="lcc-muted">\u2192 ' + esc(spec.dest) + "</span></span>" + (done ? "" : status(false, "To do")) + "</div>";
          if (!collapsed) h += '<div class="lcc-muted lcc-pick-text">' + esc(spec.text) + "</div>";
          if (spec.alts.length > 1 && !collapsed) h += '<div class="lcc-seg">' + spec.alts.map(function (al, i) { return '<label class="' + (st.alt === i ? "on" : "") + '"><input type="radio" name="alt-' + key + '" data-alt="' + key + '" value="' + i + '"' + (st.alt === i ? " checked" : "") + "> " + al.map(function (p) { return plural(p.n, p.kind.label); }).join(" + ") + "</label>"; }).join("") + "</div>";
          var loose = alt.map(function (p, i) { return partGroups[i] === 1 ? "" : countPill(counts[i], p.n, p.kind.label + (p.n === 1 ? "" : "s")); }).join("");
          if (loose && !collapsed) h += '<div class="lcc-bar">' + loose + "</div>";
          if (!opts.length) h += '<p class="lcc-muted">Nothing to choose from yet' + (spec.pool.list ? " (your " + esc(spec.pool.list) + " is empty)" : "") + ".</p>";
          groups.forEach(function (g) {
            var pi = -1;
            alt.forEach(function (p, i) { if (partGroups[i] === 1 && g.items.some(function (s) { return matchKind(s, p.kind); })) pi = i; });
            var gfull = pi >= 0 && counts[pi] >= alt[pi].n;
            h += '<div class="lcc-group-h"><span>' + esc(g.label) + "</span>" + (pi >= 0 ? countPill(counts[pi], alt[pi].n) : "") + "</div>" + (gfull && !collapsed && g.items.length > counts[pi] ? '<p class="lcc-swap">All picked. Choosing another replaces your most recent pick here.</p>' : "") + '<div class="lcc-chips">' + g.items.map(function (s) {
              var on = st.items.indexOf(s) >= 0;
              var full = !on && !alt.some(function (p, i) { return matchKind(s, p.kind) && counts[i] < p.n; });
              var dup = !on && taken[s];
              var repl = "";
              if (full && !dup) { var mine = st.items.filter(function (q) { return alt.some(function (p) { return matchKind(q, p.kind) && matchKind(s, p.kind); }); }); repl = mine[mine.length - 1] || ""; }
              return chip(s, on, (full && !repl) || dup, "pick", key, repl ? "Replaces " + D.bySlug[repl].title : "", "").replace("<button ", repl ? '<button data-replace="' + esc(repl) + '" ' : "<button ");
            }).join("") + "</div>";
          });
          if (dups.length && !collapsed) h += '<p class="lcc-swap lcc-dups">Not shown because they are already in your ' + esc(spec.dest) + ": " + dups.map(function (s) { return esc(D.bySlug[s].title); }).join(", ") + ".</p>";
          h += "</div>";
        });
      });
      preparedSpecs().forEach(function (ps) {
        var list = S.prepared[ps.dest] = S.prepared[ps.dest] || [];
        var max = preparedMax(ps), used = preparedUsed(ps, list), pool = preparedPool(ps);
        var extra = max - ps.base - (C.attr[ps.attr] || 0) - (C.ranks[ps.rank] || 0);
        var nc = list.filter(function (s) { return D.bySlug[s] && D.bySlug[s].has("cantrip"); }).length, ns = list.length - nc;
        var math = ps.cantripHalf && nc ? "Prepared: " + plural(nc, "cantrip") + " (count as " + (nc / 2) + ") + " + plural(ns, "spell") + " = " + used + " of " + max + "." : "";
        var allIn = pool.length && pool.every(function (x) { return list.indexOf(x) >= 0; });
        var slotTxt = ps.cantripHalf && nc ? plural(nc, "cantrip") + " use " + plural(nc / 2, "slot") + " + " + plural(ns, "spell") + " = " + used + " of " + max + " slots" : "";
        if (allIn) math = "All " + pool.length + " prepared" + (slotTxt ? ": " + slotTxt : "") + ".";
        else math = slotTxt ? "Prepared: " + slotTxt + "." : "";
        h += '<div class="lcc-pick"><div class="lcc-pick-head"><span><b>' + esc(ps.dest) + "</b></span>" + (used >= max ? "" : status(false, "To do")) + "</div>" + '<div class="lcc-group-h"><span>Prepared slots</span>' + countPill(used, max, "used") + "</div>" + '<p class="lcc-swap">Green spells are prepared. Tap one to unprepare it, or tap an outlined one to prepare it.</p>' + (math ? '<div class="lcc-pick-math">' + math + "</div>" : "") +
          '<div class="lcc-muted lcc-pick-text">Slots: ' + ps.base + " + " + esc(ps.attr) + " (" + sgn(C.attr[ps.attr] || 0) + ") + " + esc(ps.rank) + " Rank (" + (C.ranks[ps.rank] || 0) + ")" + (extra ? memSources(ps) : "") + (ps.cantripHalf ? ". Two cantrips count as one spell." : ".") + " You can change these after each Long Rest.</div>";
        if (!pool.length) h += '<p class="lcc-muted">Choose spells above first.</p>';
        var pcol = false;
        if (pcol) h += '<p class="lcc-preplist">' + grouped(list).map(function (g) { return "<span><b>" + esc(g.label) + ":</b> " + g.items.map(function (s) { return esc(D.bySlug[s].title); }).join(", ") + "</span>"; }).join("") + "</p>";
        else grouped(pool).forEach(function (g) {
          h += '<div class="lcc-group-h"><span>' + esc(g.label) + '</span></div><div class="lcc-chips lcc-prepchips">' + g.items.map(function (s) {
            var on = list.indexOf(s) >= 0, w = ps.cantripHalf && D.bySlug[s].has("cantrip") ? 0.5 : 1;
            return chip(s, on, !on && used + w > max, "prep", ps.dest, "");
          }).join("") + "</div>";
        });
        h += "</div>";
      });
      body("abil", h || '<p class="lcc-hint">' + (S.talents.length ? "None of your talents ask you to choose spells, formulas or techniques." : "Spells, formulas and techniques appear here when a talent in step 4 grants them (for example Arcane Spellcasting).") + "</p>");
    }
    function renderGear() {
      var left = Math.round((RULES.gold - C.gold) * 100) / 100;
      var owned = Object.keys(S.gear).filter(function (s) { return S.gear[s] > 0 && D.itemBySlug[s]; });
      var armours = owned.filter(function (s) { var it = D.itemBySlug[s]; return it.cat === "Armour" && it.armour != null; });
      var shields = owned.filter(function (s) { return D.itemBySlug[s].cat === "Shields"; });
      if (S.armour && armours.indexOf(S.armour) < 0) S.armour = "";
      if (S.shield && shields.indexOf(S.shield) < 0) S.shield = "";
      document.getElementById("lcc-gearbar").innerHTML = '<div class="lcc-bar"><span class="lcc-pill ' + (left < 0 ? "lcc-bad" : "lcc-ok") + '"><b>' + left + "</b> of " + RULES.gold + ' gp left</span></div>';
      var packs = D.items.filter(function (it) { return it.cat === "Packs"; });
      var ownPack = packs.filter(function (it) { return (S.gear[it.slug] || 0) > 0; });
      var pbox = document.getElementById("lcc-packs"), refund = sum(ownPack.map(function (it) { return (it.price || 0) * (S.gear[it.slug] || 0); }));
      pbox.innerHTML = packs.length ? '<div class="lcc-packbox"><h4 class="lcc-packsum">Premade Packs</h4><p class="lcc-hint">A pack bundles essential adventuring gear into a single purchase. You can buy additional items from the shop below.</p><div class="lcc-packs">' + packs.map(function (it) {
        var have = (S.gear[it.slug] || 0) > 0, swap = !have && ownPack.length > 0, cant = !have && it.price != null && it.price > left + (swap ? refund : 0);
        return '<div class="lcc-pack' + (have ? " on" : "") + '"><span class="lcc-packname">' + a(it.slug) + (have ? ' <span class="lcc-pill lcc-ok">in your gear</span>' : "") + "</span>" +
          (it.contents && it.contents.length ? '<span class="lcc-packlist">' + it.contents.map(packItemHtml).join(", ") + "</span>" : "") + '<span class="lcc-packprice">' + (it.price == null ? "no price" : it.price + "\u00a0gp") + "</span>" +
          '<button type="button" class="lcc-toggle lcc-packbtn" data-act="' + (swap ? "packswap" : "qty") + '" data-s="' + esc(it.slug) + '" data-d="' + (have ? "-1" : "1") + '"' + (cant ? " disabled" : "") + ' aria-label="' + (have ? "Remove " : swap ? "Swap to " : "Buy ") + esc(it.title) + '">' + (have ? "Remove" : swap ? "Swap" : "Buy") + "</button></div>";
      }).join("") + "</div></div>" : "";
      var h = "", coins = coinSplit();
      if (owned.length || coins.length) {
        var gk = gearKg(), cap = carryCap(), over = gk.kg > cap;
        owned.sort(function (x, y) { return D.itemBySlug[x].title.localeCompare(D.itemBySlug[y].title); });
        var gems = owned.filter(function (q) { return isGem(D.itemBySlug[q]); }), ckg = coinsKg();
        var pouch = '<tr class="lcc-pouch"><td><b>Treasure Pouch</b><span class="lcc-gmeta">' + kgTxt(ckg) + '</span><ul class="lcc-packitems">' + coins.map(function (x) { return "<li>" + a(x.title) + " \u00d7" + x.n + "</li>"; }).join("") + (coins.length ? "" : "<li>No coins left</li>") + '</ul></td><td class="n"></td><td class="r lcc-wt lcc-gw">' + kgTxt(ckg) + '<small>' + Math.round(coinKg("Gold Coin") * 1000) + '\u00a0g per coin</small></td><td class="r lcc-gw"><span class="lcc-muted">\u2014</span></td></tr>';
        var gearRow = function (s, inPouch) {
          var it = D.itemBySlug[s], w = itemKg(it), n = S.gear[s];
          var gm = (w == null ? "no weight" : kgTxt(w * n)) + " \u00b7 " + (it.price == null ? "no price" : Math.round(it.price * n * 100) / 100 + "\u00a0gp");
          return "<tr" + (inPouch ? ' class="lcc-inpouch"' : "") + "><td>" + (inPouch ? '<span class="lcc-pin" aria-hidden="true">\u21b3</span> ' : "") + a(s) + '<span class="lcc-gmeta">' + gm + "</span>" + (it.contents && it.contents.length ? '<ul class="lcc-packitems">' + it.contents.map(function (c) { return "<li>" + packItemHtml(c) + "</li>"; }).join("") + "</ul>" : "") + '</td><td class="n">' + (it.cat === "Packs" ? '<span class="lcc-packqty"><b>1</b><button type="button" class="lcc-remove lcc-smallbtn" data-act="qty" data-s="' + esc(s) + '" data-d="-1" aria-label="Remove ' + esc(it.title) + '">Remove</button></span>' : stepper("qty", 'data-s="' + esc(s) + '"', n, true, !(it.price && it.price > left), n)) + '</td><td class="r lcc-wt lcc-gw">' + (w == null ? '<span class="lcc-muted">\u2014</span>' : kgTxt(w * n) + (n > 1 ? "<small>" + kgTxt(w) + " each</small>" : "") + (/stack/i.test(it.weight) ? '<small title="1 Stack counts as ' + RULES.stackKg + ' kg">' + esc(it.weight) + "</small>" : "")) + '</td><td class="r lcc-gw">' + (it.price == null ? '<span class="lcc-warn">no price</span>' : Math.round(it.price * n * 100) / 100 + " gp" + (n > 1 ? "<small>" + it.price + " gp each</small>" : "")) + "</td></tr>";
        };
        h += '<h4 class="lcc-gearh">Your Gear</h4>' + '<table class="lcc-geartbl"><tr><th>Item</th><th class="n">Qty</th><th class="r lcc-gw">Weight</th><th class="r lcc-gw">Cost</th></tr>' + owned.filter(function (q) { return gems.indexOf(q) < 0; }).map(function (q) { return gearRow(q, false); }).join("") + pouch + gems.map(function (q) { return gearRow(q, true); }).join("") + '<tr class="lcc-geartot' + (over ? " over" : "") + '"><td><b>Total weight</b><span class="lcc-gmeta"><b>' + kgTxt(gk.kg) + "</b> of " + cap + '\u00a0kg capacity</span></td><td></td><td class="r lcc-gw"><b>' + kgTxt(gk.kg) + '</b><small>of ' + cap + '\u00a0kg capacity</small></td><td class="lcc-gw"></td></tr></table>';
        if (over) h += '<div class="lcc-msg lcc-warn">Your gear weighs ' + kgTxt(gk.kg) + ", more than your Carrying Capacity of " + cap + "\u00a0kg (" + RULES.carry.base + " + " + RULES.carry.per + " \u00d7 " + RULES.carry.attr + "). Drop something or raise " + RULES.carry.attr + ".</div>";
        if (gk.unknown.length) h += '<p class="lcc-hint">No weight in the rules for: ' + gk.unknown.map(esc).join(", ") + ". They are not counted.</p>";
        h += '<div class="lcc-grid"><div><label>Worn armour</label><select data-set="armour"><option value="">None</option>' + armours.map(function (s) { return '<option value="' + esc(s) + '"' + (S.armour === s ? " selected" : "") + ">" + esc(D.itemBySlug[s].title) + "</option>"; }).join("") + "</select></div>" +
          '<div><label>Shield</label><select data-set="shield"><option value="">None</option>' + shields.map(function (s) { return '<option value="' + esc(s) + '"' + (S.shield === s ? " selected" : "") + ">" + esc(D.itemBySlug[s].title) + "</option>"; }).join("") + "</select></div></div>";
        if (S.armour || S.shield) {
          var aw = S.armour && D.itemBySlug[S.armour], swd = S.shield && D.itemBySlug[S.shield], fx = [];
          var pill = function (txt, cls) { return '<span class="lcc-pill' + (cls ? " " + cls : "") + '">' + esc(txt) + "</span>"; };
          if (aw) {
            fx.push(pill("Base AC " + aw.armour));
            var rs = propN(aw.props, "Restricting"); if (rs) fx.push(pill("Restricting " + rs + " (EC \u2212" + rs + ")"));
            var pt = propN(aw.props, "Protective"); if (pt) fx.push(pill("Protective " + pt));
            var hv = propN(aw.props, "Heavy"); if (hv) fx.push(pill("Strength " + sgn(hv) + " needed: " + (C.attr.Strength >= hv ? "met" : "not met (" + sgn(C.attr.Strength) + ")"), C.attr.Strength >= hv ? "lcc-ok" : "lcc-bad"));
            var tr = aw.armourType ? aw.armourType + " Armour Training" : null;
            if (tr && T(tr)) { var has = S.talents.some(function (x) { return x.title === tr; }); fx.push(pill(has ? "Trained" : "Untrained: no " + tr, has ? "lcc-ok" : "lcc-bad")); }
          }
          if (swd) fx.push(pill(swd.title + " AC " + sgn(swd.armour)));
          h += '<div class="lcc-bar lcc-worn"><span class="lcc-muted">Worn:</span>' + fx.join("") + "</div>";
        }
      } else h += '<p class="lcc-muted">Nothing bought yet.</p>';
      document.getElementById("lcc-cart").innerHTML = h;
      renderShop(left);
      setSub("gear", left + " gp left");
    }
    function renderShop(left) {
      if (left == null) left = Math.round((RULES.gold - C.gold) * 100) / 100;
      var q = (S.ui.shopQ || "").toLowerCase().trim(), cats = {};
      D.items.forEach(function (it) {
        if (it.cat === "Packs") return;
        if (q && (it.title + " " + it.cat + " " + it.category).toLowerCase().indexOf(q) < 0) return;
        (cats[it.cat] = cats[it.cat] || []).push(it);
      });
      Object.keys(cats).forEach(function (c) { cats[c].sort(function (x, y) { return x.title.localeCompare(y.title); }); });
      var h = Object.keys(cats).sort(function (x, y) { return x.localeCompare(y); }).map(function (c) {
        var oc = (S.ui.shopOpen || {})[c];
        return '<details data-shopcat="' + esc(c) + '"' + (q || oc ? " open" : "") + "><summary>" + esc(c) + ' <span class="lcc-muted">(' + cats[c].length + ')</span></summary><table class="lcc-shoptbl">' + cats[c].map(function (it) {
          var wk = itemKg(it), info = [it.armour != null ? (it.cat === "Shields" ? "AC " + sgn(it.armour) : "AC " + it.armour) : ""].filter(Boolean).join(" · ");
          return '<tr><td class="lcc-addcell"><button type="button" class="lcc-add" aria-label="Buy ' + esc(it.title) + '" data-act="qty" data-s="' + esc(it.slug) + '" data-d="1"' + (it.price == null ? ' disabled title="Price not in the rules yet"' : it.price > left ? ' disabled title="Not enough gold left"' : "") + ">+</button></td><td class=\"lcc-shopname\">" + a(it.slug) + (it.rare ? ' <span class="lcc-muted">rare</span>' : "") + (info ? ' <span class="lcc-muted lcc-shopinfo">' + esc(info) + "</span>" : "") + '</td><td class="r lcc-shopwt">' + (wk != null ? kgTxt(wk) : '<span class="lcc-muted">\u2014</span>') + '</td><td class="r lcc-shopcost">' + (it.price == null ? '<span class="lcc-muted" title="Price not in the rules yet">no price yet</span>' : it.price + "\u00a0gp") + "</td></tr>";
        }).join("") + "</table></details>";
      }).join("");
      document.getElementById("lcc-shop").innerHTML = h || '<p class="lcc-muted">Nothing matches.</p>';
    }
    /* --- stats --- */
    function cv(n) { n = Math.round(n * 100) / 100; return n < 0 ? "−" + Math.abs(n) : String(n); }
    function agg(parts) {
      var out = [], idx = {};
      parts.forEach(function (p) {
        var m = /^(.*\D) (\u2212?\d+)$/.exec(p);
        if (!m) { out.push({ raw: p }); return; }
        var k = m[1] + "|" + m[2];
        if (idx[k] != null) { out[idx[k] ].n++; return; }
        idx[k] = out.length; out.push({ name: m[1], v: m[2], n: 1 });
      });
      return out.map(function (o) { if (o.raw) return o.raw; if (o.n === 1) return o.name + " " + o.v; var tot = parseInt(o.v.replace("\u2212", "-"), 10) * o.n; return o.name + " \u00d7" + o.n + " (" + o.v + " each)"; });
    }
    function joinCalc(parts) { return parts.filter(Boolean).map(function (p, i) { return i && /^−/.test(p) ? p : (i ? "+ " + p : p); }).join(" ").replace(/\+ −/g, "− "); }
    /* Every stat with its value and the sum behind it, used by the page and the exported note. */
    function stats() {
      var A = C.attr, st = { warn: [], list: [] };
      function add(title, label, value, calc, after, pre) { st.list.push({ title: title, label: label || title, value: value, calc: calc, after: after || "", pre: pre || "" }); }
      var copies = function (pred) { return S.talents.map(function (x) { return T(x.title); }).filter(function (t) { return t && pred(t); }); };
      var hrow = HEALTH.filter(function (r) { return A.Constitution >= r[0]; }).pop() || HEALTH[0];
      var ih = copies(function (t) { return t.health; });
      st.hp = RULES.baseHp + A.Constitution + hrow[2] * ih.length;
      add("Hit Point Maximum", "Hit Point Maximum", st.hp, joinCalc([String(RULES.baseHp), "Con " + cv(A.Constitution)].concat(agg(ih.map(function (t) { return t.title + " " + hrow[2]; })))));
      st.hitDice = (1 + ih.length) + hrow[1];
      add("Hit Die", "Hit Die", st.hitDice, plural(1 + ih.length, "die").replace("dies", "dice") + ": 1 base" + (ih.length ? " + " + ih[0].title + "\u00a0" + ih.length : ""), "die size " + hrow[1] + " (Con\u00a0" + sgn(A.Constitution) + ")");
      var arm = S.armour && D.itemBySlug[S.armour], sh = S.shield && D.itemBySlug[S.shield];
      var acT = copies(function (t) { return t.ac; });
      st.ac = (arm ? arm.armour : RULES.baseAc) + (sh ? sh.armour : 0) + sum(acT.map(function (t) { return t.ac; }));
      add("Armour Class", null, st.ac, joinCalc([arm ? arm.title + " " + arm.armour : "unarmoured " + RULES.baseAc, sh ? sh.title + " " + cv(sh.armour) : ""].concat(acT.map(function (t) { return t.title + " " + t.ac; }))));
      var restr = arm ? (propN(arm.props, "Restricting") || 0) : 0; st.restricting = restr; st.armTitle = arm ? arm.title : "";
      var ecT = copies(function (t) { return t.ec; });
      st.ec = RULES.baseEc + A.Agility - restr + sum(ecT.map(function (t) { return t.ec; }));
      add("Evasion Class", null, st.ec, joinCalc([String(RULES.baseEc), "Agi " + cv(A.Agility), restr ? "− " + arm.title + " Restricting " + restr : ""].concat(ecT.map(function (t) { return t.title + " " + t.ec; }))).replace("+ − Restricting", "− Restricting"));
      st.protective = arm ? propN(arm.props, "Protective") : null;
      add("Protective", null, st.protective || 0, st.protective ? arm.title : arm ? arm.title + " has none" : "no armour worn");
      st.init = A.Agility;
      var p = anc(S.primary), e = anc(S.extra), spT = copies(function (t) { return t.speed; });
      if (!p) add("Walking Speed", null, "\u2014", "Pick an ancestry in step\u00a02"); else add("Walking Speed", null, C.speed + " m", joinCalc([p ? p.title + " " + (p.speed || 0) : "no ancestry 0", e && e.speedBonus ? e.title + " " + e.speedBonus : ""].concat(spT.map(function (t) { return t.title + " " + t.speed; }))));
      var cc0 = RULES.carry, ccv = carryCap(), gk = gearKg(); add("Carrying Capacity", null, ccv + " kg", cc0.base + " + " + cc0.per + " \u00d7 " + ABBR[cc0.attr] + " " + cv(C.attr[cc0.attr] || 0));
      if (gk.kg > ccv) st.warn.push("Your gear weighs " + kgTxt(gk.kg) + ", more than your Carrying Capacity of " + ccv + " kg.");
      var mT = copies(function (t) { return t.mana; });
      st.mana = Math.max(0, A.Sorcery) + mT.length * Math.max(1, A.Sorcery);
      add("Mana Maximum", "Mana", st.mana, joinCalc(["Sor " + cv(Math.max(0, A.Sorcery))].concat(agg(mT.map(function (t) { return t.title + " " + Math.max(1, A.Sorcery); }))))); st.list[st.list.length - 1].res = true;
      Object.keys(C.res).sort().forEach(function (k) {
        var src = []; S.talents.forEach(function (x) { var t = T(x.title); if (t) t.resources.forEach(function (r) { if (r[0] === k) src.push(t.title + " " + r[1]); }); });
        add(k, resPlural(k), C.res[k], joinCalc(agg(src))); st.list[st.list.length - 1].res = true;
      });
      C.resMax.forEach(function (r) {
        var inc = []; S.talents.forEach(function (x) { var t = T(x.title); if (t) t.resInc.forEach(function (q) { if (q[0] === r[0]) inc.push([t.title, Math.max(q[2], A[q[1] ] || 0)]); }); });
        var base = Math.max(0, A[r[1] ] || 0), tot = base + sum(inc.map(function (q) { return q[1]; }));
        st[r[0].toLowerCase()] = tot;
        add(r[0] + " Maximum", r[0] + " Maximum", tot, joinCalc([ABBR[r[1] ] + " " + cv(A[r[1] ] || 0)].concat(agg(inc.map(function (q) { return q[0] + " " + q[1]; }))))); st.list[st.list.length - 1].res = true;
      });
      var rankSrc = {}; st.rankSrc = rankSrc;
      Object.keys(C.ranks).sort().forEach(function (k) {
        var src = []; S.talents.forEach(function (x) { var t = T(x.title); if (t) t.ranks.forEach(function (g) { if (g[0] === k) src.push(t.title + " " + g[1]); }); });
        add(k, k + " Rank", C.ranks[k], joinCalc(src));
        rankSrc[k] = src.map(function (q) { return q.replace(/ \d+$/, ""); });
      });
      st.specials = []; var spBy = {};
      var talTxt = S.talents.map(function (x) { var t = T(x.title); return t ? t.title + " " + (t.tree || "") + " " + t.entry.text() : ""; }).join(" ");
      D.formulas.forEach(function (f) {
        var v = evalFormula(f.expr); if (!v) return;
        var val = f.title.indexOf("Modifier") > 0 ? sgn(v.total) : v.total;
        var base = f.title.replace(/ (Spell )?(Save DC|Attack Modifier)$/, ""), isSpell = / Spell (Save DC|Attack Modifier)$/.test(f.title), trad = isSpell ? base + " Spells" : base, rk = Object.keys(C.ranks).filter(function (k) { return new RegExp("\\b" + k + "\\b").test(f.expr); })[0] || "";
        var bl = base.toLowerCase();
        var rel = isSpell ? (S.talents.some(function (x) { var t = T(x.title); return x.title.toLowerCase() === bl + " spellcasting" || (t && t.entry.has("spellcasting") && t.entry.has(bl)); }) || (!T(base + " Spellcasting") && (base === rk || new RegExp("\\b" + base + "\\b").test(talTxt)))) : (base === rk || new RegExp("\\b" + base + "\\b").test(talTxt));
        f.relevant = rel;
        var o = spBy[trad] || (spBy[trad] = { trad: trad, base: base, spell: isSpell, rank: rk, n: rk ? C.ranks[rk] : null, atk: null, dc: null, atkCalc: "", dcCalc: "", relevant: rel, cells: [] });
        o.cells.push({ title: f.title, val: val, calc: v.calc, atk: /Modifier$/.test(f.title), spell: isSpell });
        if (rel) add(f.title, null, val, v.calc);
        if (/Modifier$/.test(f.title)) { o.atk = val; o.atkCalc = v.calc; o.atkTitle = f.title; } else { o.dc = val; o.dcCalc = v.calc; o.dcTitle = f.title; }
        if (!o.rank && rk) { o.rank = rk; o.n = C.ranks[rk]; }
      });
      if (spBy.Martial && C.ranks.Martial != null && spBy.Martial.atk == null) {
        var mAttr = (A.Precision || 0) > (A.Strength || 0) ? "Precision" : "Strength", mv = (A[mAttr] || 0) + C.ranks.Martial;
        spBy.Martial.atk = sgn(mv); spBy.Martial.atkCalc = ABBR[mAttr] + " " + cv(A[mAttr] || 0) + " + Martial " + C.ranks.Martial; spBy.Martial.atkTitle = "Weapon Attack Modifier";
        spBy.Martial.cells.push({ title: "Weapon Attack Modifier", val: sgn(mv), calc: spBy.Martial.atkCalc, atk: true, spell: false });
      }
      Object.keys(spBy).forEach(function (k) {
        var o = spBy[k]; if (!o.spell || !o.relevant) return;
        var plain = spBy[o.base];
        if (plain && plain.relevant && plain.rank === o.rank) { plain.cells = o.cells.concat(plain.cells); plain.merged = true; o.relevant = false; }
      });
      Object.keys(spBy).forEach(function (k) { spBy[k].cells.sort(function (x, y) { return (y.atk - x.atk) || (y.spell - x.spell); }); });
      Object.keys(spBy).sort().forEach(function (k) { var o = spBy[k]; if (o.relevant) st.specials.push(o); });
      Object.keys(C.ranks).sort().forEach(function (rk) { if (!st.specials.some(function (o) { return o.rank === rk; })) st.specials.push({ trad: rk, rank: rk, n: C.ranks[rk], atk: null, dc: null }); });
      Object.keys(S.gear).filter(function (s) { var it = D.itemBySlug[s]; return it && it.cat === "Weapons" && S.gear[s] > 0; }).forEach(function (s) {
        var it = D.itemBySlug[s], pr = it.props, an;
        if (/Finesse/.test(pr)) an = A.Strength >= A.Precision ? "Strength" : "Precision";
        else an = (/Ranged|Ammunition/.test(pr) || /Bow|Crossbow|Sling/i.test(it.category)) ? "Precision" : "Strength";
        var m = C.ranks.Martial || 0;
        var w = weaponInfo(it);
        add(it.title, "Attack with " + it.title, sgn(A[an] + m), ABBR[an] + " " + cv(A[an]) + " + Martial Rank " + m, w.dice ? w.dice + (w.types.length ? " " + w.types.join(" or ") + " Damage" : "") : "", "Attack");
        st.list[st.list.length - 1].weapon = w;
      });
      [arm, sh].forEach(function (it) {
        if (!it) return;
        var hv = propN(it.props, "Heavy");
        if (hv && A.Strength < hv) st.warn.push(it.title + " is Heavy (" + hv + "): your Strength is " + sgn(A.Strength) + ".");
        var need = it.cat === "Shields" ? "Shield Training" : it.armourType ? it.armourType + " Armour Training" : null;
        if (need && T(need) && !S.talents.some(function (x) { return x.title === need; })) st.warn.push("No " + need + " for " + it.title + ": untrained armour stops spellcasting (see " + (it.cat === "Shields" ? "Shield Training" : "Untrained Armour Penalty") + ").");
      });
      st.saves = D.saves.map(function (s) { var r = (S.saves[s.title] || 0) + (C.ranks[s.title] || 0), at = C.attr[s.attr] || 0; return { title: s.title, attr: s.attr, value: at + r, calc: ABBR[s.attr] + " " + cv(at) + " + rank " + r }; });
      return st;
    }
    /* Evaluates "8 + Sorcery + Spellcraft Rank"-style formulas; only shown when the character has the rank. */
    function evalFormula(expr) {
      var parts = expr.split("+").map(function (p) { return p.trim(); }), total = 0, usesRank = false, okRank = true, calc = [];
      for (var i = 0; i < parts.length; i++) {
        var p = parts[i].replace(/\s*Rank$/, "").trim();
        if (/^\d+$/.test(p)) { total += +p; calc.push(p); continue; }
        var alts = p.split(/\s+or\s+/), best = null, bestW = "";
        for (var j = 0; j < alts.length; j++) {
          var w = alts[j].trim(), v = null;
          if (ATTRS.indexOf(w) >= 0) v = C.attr[w];
          else if (D.rankNames[w]) { usesRank = true; v = C.ranks[w] || 0; if (!v) okRank = false; }
          else return null;
          if (best == null || v > best) { best = v; bestW = w; }
        }
        total += best; calc.push((ABBR[bestW] || bestW) + " " + cv(best));
      }
      if (!usesRank || !okRank) return null;
      return { total: total, calc: joinCalc(calc) };
    }
    function calcHtml(c) { return String(c || "").split(/( [+\u2212] |, |; | \u00b7 )/).map(function (part) { return /^( [+\u2212] |, |; | \u00b7 )$/.test(part) || part.length > 22 ? esc(part) : '<span class="lcc-nw">' + esc(part) + "</span>"; }).join(""); }
    function shortLabel(x) {
      return x.label.replace(/ Spell Attack Modifier$/, " attack").replace(/ Attack Modifier$/, " attack").replace(/ Spell Save DC$/, " DC").replace(/ Save DC$/, " DC").replace(/^Attack with (.*)$/, "$1").replace(/^Mana$/, "Mana Maximum");
    }
    function rankFrom(rk) {
      var src = []; S.talents.forEach(function (x) { var t = T(x.title); if (t) t.ranks.forEach(function (g) { if (g[0] === rk) src.push(t.title); }); });
      return uniq(src).join(", ");
    }
    function armourBox(st) {
      var ac = st.list.filter(function (x) { return x.title === "Armour Class"; })[0], pr = st.protective || 0, rs = st.restricting || 0, at = st.armTitle;
      var cell = function (lbl, link, val, sub) { return '<span class="lcc-armv"><span class="lcc-stitle">' + a(link, lbl) + "</span><b>" + esc(val) + "</b><small>" + esc(String(sub).split(" + ").map(function (q) { return q.replace(/ /g, "\u00a0"); }).join(" + ")) + "</small></span>"; };
      return '<div class="lcc-minibox lcc-armourbox"><span class="lcc-boxh">Armour' + (at ? ": " + esc(at) : "") + "</span><div class=\"lcc-armgrid\">" + cell("Armour Class", "Armour Class", ac ? ac.value : "", ac ? ac.calc : "") + cell("Protective", "Protective", pr, pr ? at : at ? at + " has none" : "no armour worn") + cell("Restricting", "Restricting", rs, rs ? "\u2212" + rs + " Evasion Class" : at ? at + " has none" : "no armour worn") + "</div></div>";
    }
    function saveLine(st) {
      return '<div class="lcc-saveline"><span class="lcc-stitle lcc-saveh">Saving throws</span>' + st.saves.map(function (x) { return '<span class="lcc-nw">' + esc(ABBR[x.attr]) + " <b>" + sgn(x.value) + "</b></span>"; }).join("") + '<span class="lcc-nw" title="Death Saving Throw: 1d20 + Constitution">Death <b>' + sgn(C.attr.Constitution) + "</b> (Con)</span></div>";
    }
    function specRows(st) {
      var by = {}, ord = [];
      st.specials.forEach(function (o) {
        var k = o.rank || o.trad;
        if (!by[k]) { by[k] = { name: o.rank || o.trad, n: o.rank ? o.n : null, atk: [], sdc: [], dc: [] }; ord.push(k); }
        (o.cells || []).forEach(function (c) { (c.atk ? by[k].atk : c.spell ? by[k].sdc : by[k].dc).push(c); });
      });
      return ord.map(function (k) { return by[k]; });
    }
    var SPEC_COLS = [ ["atk", "Attack Modifier"], ["sdc", "Spell Save DC"], ["dc", "Save DC"] ];
    function specShort(c) { return c.title.replace(/ (Spell )?(Save DC|Attack Modifier)$/, ""); }
    function specialLines(st) {
      var rows = specRows(st); if (!rows.length) return "";
      var cols = SPEC_COLS.filter(function (c) { return rows.some(function (r) { return r[c[0] ].length; }); });
      var cell = function (cs, lab) { if (!cs.length) return '<span class="lcc-sv none" data-col="' + esc(lab) + '">\u2013</span>'; return '<span class="lcc-sv" data-col="' + esc(lab) + '">' + cs.map(function (c) { return '<span class="lcc-svi" title="' + esc(c.title + ": " + c.calc) + '">' + (cs.length > 1 ? '<span class="lcc-svl">' + a(c.title, specShort(c)) + "</span>" : "") + "<b>" + esc(c.val) + "</b><small>" + calcHtml(c.calc) + "</small></span>"; }).join("") + "</span>"; };
      return '<div class="lcc-specials lcc-spect' + cols.length + '"><span class="lcc-boxh">Special Skills</span><div class="lcc-sgrid" style="--n:' + cols.length + '"><span class="lcc-sh">Special Skill</span>' + cols.map(function (c) { return '<span class="lcc-sh c">' + c[1] + "</span>"; }).join("") +
        rows.map(function (r) { return '<span class="lcc-sname"><b>' + a(r.name, r.name) + "</b>" + (r.n != null ? ' <span class="lcc-muted">Rank\u00a0' + r.n + "</span>" : "") + "</span>" + cols.map(function (c) { return cell(r[c[0] ], c[1]); }).join(""); }).join("") + "</div></div>";
    }
    function statCard(x, extraCls) { return '<div class="lcc-stat' + (extraCls ? " " + extraCls : "") + '"><span class="lcc-stitle" title="' + esc(x.label) + '">' + (D.byTitle[x.title.toLowerCase()] ? a(x.title, shortLabel(x)) : esc(shortLabel(x))) + "</span><b>" + esc(x.value) + '</b><span class="lcc-calc">' + (x.pre ? esc(x.pre) + ": " : "") + calcHtml(x.calc) + (x.after ? '<span class="lcc-after' + (x.pre ? " lcc-dmg" : "") + '">' + esc(x.after) + "</span>" : "") + "</span></div>"; }
    function renderStats() {
      var prov = problems().some(function (x) { return (x.step === "attr" || x.step === "anc") && !x.soft; });
      var st = stats(), svBy = {}; st.saves.forEach(function (x) { svBy[x.attr] = x; });
      var by = {}; st.list.forEach(function (x) { by[x.title] = x; });
      var h = (prov ? '<p class="lcc-hint lcc-todo-hint">Provisional: these numbers change as you finish steps 1 and 2.</p>' : "") + '<div class="lcc-attrline">' + ATTRS.map(function (x) { var sv = svBy[x]; return '<span class="lcc-attrbox' + (sv ? " hassave" : "") + '"><small>' + a(x, ABBR[x]) + "</small><b>" + sgn(C.attr[x]) + "</b>" + (sv ? '<span class="lcc-savev" title="' + esc(sv.title) + ": " + esc(sv.calc) + '"><span>Save</span><b>' + sgn(sv.value) + "</b></span>" : "") + "</span>"; }).join("") + "</div>";
      var ecx = by["Evasion Class"];
      h += '<div class="lcc-boxrow">' + armourBox(st) + (ecx ? '<div class="lcc-minibox lcc-ecbox"><span class="lcc-boxh">Evasion</span><span class="lcc-armv"><span class="lcc-stitle">' + a("Evasion Class", "Evasion Class") + "</span><b>" + esc(ecx.value) + "</b><small>" + calcHtml(ecx.calc) + "</small></span></div>" : "") + "</div>";
      var core = ["Hit Point Maximum", "Hit Die"].map(function (k) { return by[k]; }).filter(Boolean);
      h += '<div class="lcc-stats lcc-corestats">' + core.map(function (x) { return statCard(x); }).join("") +
        '<div class="lcc-stat"><span class="lcc-stitle">' + a("Death Saving Throw", "Death Save") + "</span><b>" + sgn(C.attr.Constitution) + '</b><span class="lcc-calc">1d20 + Con ' + cv(C.attr.Constitution) + "</span></div>" +
        (by["Walking Speed"] ? statCard(by["Walking Speed"]) : "") + (by["Carrying Capacity"] ? statCard(by["Carrying Capacity"]) : "") + "</div>";
      var res = st.list.filter(function (x) { return x.res; });
      if (res.length) h += '<div class="lcc-minibox lcc-resbox"><span class="lcc-boxh">' + a("Resource", "Resources") + '</span><div class="lcc-resgrid">' + res.map(function (x) { var lk = D.byTitle[x.title.toLowerCase()] ? x.title : D.byTitle[(x.label || "").toLowerCase()] ? x.label : x.title; return '<span class="lcc-armv"><span class="lcc-stitle">' + a(lk, shortLabel(x)) + "</span><b>" + esc(x.value) + "</b><small>" + calcHtml(x.calc) + "</small></span>"; }).join("") + "</div></div>";
      var rest = st.list.filter(function (x) { return !x.res && !/(Save DC|Attack Modifier)$/.test(x.title) && !(/ Rank$/.test(x.label || "") && C.ranks[x.title] != null) && ["Armour Class", "Protective", "Evasion Class", "Hit Point Maximum", "Hit Die", "Walking Speed", "Carrying Capacity"].indexOf(x.title) < 0; });
      h += specialLines(st);
      if (rest.length) h += '<div class="lcc-minibox lcc-weapons"><span class="lcc-boxh">Weapon Attacks</span><div class="lcc-wrow lcc-whead" aria-hidden="true"><span>Weapon</span><span>Action</span><span>Attack</span><span>Damage</span></div>' + rest.map(function (x) {
        var w = x.weapon, pr = w && w.props.length ? '<small class="lcc-wprops"><span class="lcc-spect">Properties</span>' + wPropsHtml(w) + "</small>" : "";
        return '<div class="lcc-wrow"><span class="lcc-wname">' + (D.byTitle[x.title.toLowerCase()] ? a(x.title, x.title) : esc(x.title)) + pr + '</span><span class="lcc-wv"><span class="lcc-spect">Action</span><span class="lcc-wdmg">' + (w && w.act ? (D.byTitle[w.act.toLowerCase()] ? a(w.act, w.act) : esc(w.act)) : "\u2014") + '</span></span><span class="lcc-wv"><span class="lcc-spect">Attack</span><b>' + esc(x.value) + '</b><small>' + calcHtml(x.calc) + '</small></span><span class="lcc-wv"><span class="lcc-spect">Damage</span><span class="lcc-wdmg">' + (w ? wDamageHtml(w) : esc(String(x.after || "\u2014"))) + "</span>" + (w && w.dice ? "<small>" + esc(w.dcalc || "no attribute bonus") + "</small>" : "") + "</span></div>"; }).join("") + "</div>";
      if (st.warn.length) h += st.warn.map(function (w) { return '<div class="lcc-msg lcc-warn">' + esc(w) + "</div>"; }).join("");
      body("stats", h);
    }
    /* --- character analysis (same rules as the Character Analyzer) --- */
    var AN = {
      types: [ { key: "martial", label: "Martial", color: "#166538" }, { key: "spellcasting", label: "Spellcaster", color: "#9d271d" }, { key: "magical", label: "Magical", color: "#765680" } ],
      sources: [ "arcane", "divine", "pact", "spiritual", "innate" ],
      roles: [ "offensive", "defensive", "support", "control", "mobility", "utility" ],
      roleNouns: { offensive: "offense", defensive: "defense", support: "support", control: "control", mobility: "mobility", utility: "utility" },
      sourceShare: 30, pureShare: 70, fullMartial: 85,
      flavours: { divine: "holy", pact: "eldritch", spiritual: "mystic", innate: "gifted" }, noFlavour: "supernatural",
      bands: [ { min: 80, focus: "single-mindedly", neglect: "largely" }, { min: 65, focus: "heavily", neglect: "largely" }, { min: 50, focus: "mainly", neglect: "somewhat" } ],
      second: 0.5,
      classes: {
        "pure-martial": { badge: "Full martial", f: false, phrase: function () { return "full martial"; } },
        "pure-spellcasting": { badge: "Full caster", f: false, phrase: function (s) { return s + "full caster"; } },
        "pure-magical": { badge: "Full supernatural", f: true, phrase: function (s, f) { return "pure " + f; } },
        "hybrid": { badge: "Pure hybrid", f: true, phrase: function (s, f) { return f + " martial " + s + "caster"; } },
        "martial-half-caster": { badge: "Martial half-caster", f: false, phrase: function (s) { return "martial " + s + "half-caster"; } },
        "supernatural-half-caster": { badge: "Supernatural caster", f: true, phrase: function (s, f) { return f + " " + s + "caster"; } },
        "martial-half-supernatural": { badge: "Supernatural martial", f: true, phrase: function (s, f) { return f + " martial"; } }
      },
      groupColors: { "Ancestry": "#a26353", "Arcane": "#2788bd", "Crafting": "#8a6d4f", "Divine": "#d9a520", "General": "#8c857a", "Innate": "#765680", "Martial": "#166538", "Pact": "#3d3a8c", "Root": "#6f8a2b", "Spellcasting": "#9d271d", "Spiritual": "#2f8f83" },
      extra: [ "#c07a4a", "#4f7d9c", "#b05f86", "#5f6f52", "#6b6257" ]
    };
    function anTags(t) { return t.entry.tags.map(function (g) { return g === "spellcaster" ? "spellcasting" : g; }); }
    function anGroup(t) { var g = String(t.group || "").replace(/&amp;/g, "&").replace(/\s+/g, " ").trim(); if (!g || g === "Other") g = t.isAncestry ? "Ancestry Talent" : "No group"; return g.replace(/ Talents?$/i, ""); }
    function anPicks() {
      var by = {}, ord = [];
      S.talents.forEach(function (x) { var t = T(x.title); if (!t) return; if (!by[t.title]) { by[t.title] = { t: t, copies: 0, tags: anTags(t) }; ord.push(t.title); } by[t.title].copies++; });
      return ord.map(function (k) { return by[k]; });
    }
    function itemGiver(t) { return !!(t.picks.length || t.addsLists.length || t.unlocks); }
    function anItems() {
      var seen = {}, out = [];
      var addI = function (slug) { var e = D.bySlug[slug]; if (!e || seen[slug]) return; seen[slug] = 1; out.push({ t: { title: e.title, cost: 0.2, group: "", item: true }, copies: 1, tags: e.tags.map(function (g) { return g === "spellcaster" ? "spellcasting" : g; }) }); };
      Object.keys(S.picks).forEach(function (k) { var inst = instById(k.split(":")[0]), t = inst && T(inst.title), spec = t && t.picks[+k.split(":")[1] ]; if (!spec || /^prepared /i.test(spec.dest)) return; (S.picks[k].items || []).forEach(addI); });
      preparedSpecs().forEach(function (ps) { if (/spell list$/i.test(ps.from)) (C.lists[ps.from] || []).forEach(addI); });
      return out;
    }
    var AN_SRC = ["martial", "spellcasting", "spellcaster", "magical"];
    function anBasis() { return anPicks().map(function (p) { return itemGiver(p.t) ? { t: p.t, copies: p.copies, tags: p.tags.filter(function (g) { return AN_SRC.indexOf(g) >= 0; }).map(function (g) { return g === "spellcaster" ? "spellcasting" : g; }) } : p; }).concat(anItems()); }
    function anSplit(keys, only) {
      var totals = {}, counted = [], skipped = [];
      keys.forEach(function (k) { totals[k] = 0; });
      anBasis().forEach(function (p) {
        if (only && !only(p)) return;
        var hits = keys.filter(function (k) { return p.tags.indexOf(k) >= 0; });
        if (!hits.length) { skipped.push(p.t.title); return; }
        counted.push(p.t.title);
        var share = p.t.cost * p.copies / hits.length;
        hits.forEach(function (k) { totals[k] += share; });
      });
      var total = sum(keys.map(function (k) { return totals[k]; })), percent = {};
      keys.forEach(function (k) { percent[k] = total ? totals[k] / total * 100 : 0; });
      return { totals: totals, percent: percent, total: total, counted: counted, skipped: skipped };
    }
    function anClassify(pc) {
      var keys = AN.types.map(function (t) { return t.key; });
      var o = keys.map(function (k, i) { return [k, i]; }).sort(function (x, y) { return pc[y[0] ] - pc[x[0] ] || x[1] - y[1]; }).map(function (x) { return x[0]; });
      var A1 = o[0], B1 = o[1], C1 = o[2];
      if (A1 === "martial") { if (pc.martial >= AN.fullMartial) return "pure-martial"; }
      else if (pc[A1] >= AN.pureShare || pc[B1] < 20) return "pure-" + A1;
      if (pc[C1] >= 25) return "hybrid";
      var pair = [A1, B1];
      if (pair.indexOf("martial") >= 0 && pair.indexOf("spellcasting") >= 0) return "martial-half-caster";
      if (pair.indexOf("magical") >= 0 && pair.indexOf("spellcasting") >= 0) return "supernatural-half-caster";
      return "martial-half-supernatural";
    }
    function anBySize(src) { return AN.sources.map(function (s, i) { return [s, i]; }).filter(function (x) { return src.totals[x[0] ] > 0; }).sort(function (x, y) { return src.totals[y[0] ] - src.totals[x[0] ] || x[1] - y[1]; }).map(function (x) { return x[0]; }); }
    function anSourceWord(src) { if (!src.total) return ""; var n = anBySize(src).filter(function (s) { return src.percent[s] >= AN.sourceShare; }); return n.length ? n.slice(0, 2).join("-") : "eclectic"; }
    function anFlavour(ms) { var n = anBySize(ms).filter(function (s) { return AN.flavours[s] && ms.percent[s] >= AN.sourceShare; }).slice(0, 2); return n.length ? n.map(function (s) { return AN.flavours[s]; }).join(" ") : AN.noFlavour; }
    function anLabel(key, source, flavour) {
      var c = AN.classes[key], shown = c.f && AN.flavours[source] === flavour ? "" : source;
      return c.phrase(shown ? shown + " " : "", flavour).replace(/\s+/g, " ").trim();
    }
    function anList(w) { return w.length <= 1 ? w.join("") : w.slice(0, -1).join(", ") + " and " + w[w.length - 1]; }
    function cap1(x) { return x.charAt(0).toUpperCase() + x.slice(1); }
    function analyse() {
      var types = anSplit(AN.types.map(function (t) { return t.key; }));
      var sources = anSplit(AN.sources, function (p) { return p.tags.indexOf("spellcasting") >= 0; });
      var magic = anSplit(AN.sources, function (p) { return p.tags.indexOf("magical") >= 0; });
      var roles = anSplit(AN.roles);
      var key = types.total ? anClassify(types.percent) : null, flavour = anFlavour(magic), source = anSourceWord(sources);
      var label = key ? anLabel(key, source, flavour) : "character", focus = null;
      if (roles.total) {
        var val = function (r) { return roles.totals[r]; };
        var sorted = AN.roles.map(function (r, i) { return [r, i]; }).sort(function (x, y) { return val(y[0]) - val(x[0]) || x[1] - y[1]; }).map(function (x) { return x[0]; });
        var share = roles.percent[sorted[0] ] + roles.percent[sorted[1] ];
        var band = AN.bands.filter(function (b) { return share >= b.min; })[0] || null;
        var best = val(sorted[0]), top = AN.roles.filter(function (r) { return val(r) === best; });
        if (top.length === 1) { var nx = val(sorted[1]); if (nx > 0 && nx >= best * AN.second) top = top.concat(AN.roles.filter(function (r) { return val(r) === nx; })); }
        top.sort(function (x, y) { return val(y) - val(x); });
        var rest = AN.roles.filter(function (r) { return top.indexOf(r) < 0; });
        var lv = rest.length ? Math.min.apply(null, rest.map(val)) : 0;
        var lowest = rest.filter(function (r) { return val(r) === lv; });
        focus = { top: top, share: share, band: band, lowest: lowest, lowestValue: lv, everythingElse: lowest.length === rest.length };
      }
      var rp = pct100(AN.roles.map(function (k) { return roles.totals[k]; })); roles.points = {}; AN.roles.forEach(function (k, i) { roles.points[k] = rp[i]; });
      return { types: types, sources: sources, magic: magic, roles: roles, key: key, source: source, flavour: flavour, label: label, focus: focus };
    }
    function anRoleWords(rs, html) { var t = anList(rs.map(function (r) { return AN.roleNouns[r]; })); return html ? "<b>" + esc(t) + "</b>" : t; }
    function anSentence(r, html) {
      var label = cap1(r.label), b = function (x) { return html ? "<b>" + esc(x) + "</b>" : x; }, e = function (x) { return html ? esc(x) : x; };
      if (!r.focus) return e(label) + ".";
      var f = r.focus;
      if (!f.band) return e(label) + " " + b("jack of all trades") + ".";
      var out = e(label + " " + f.band.focus + " focusing on ") + anRoleWords(f.top, html) + ".";
      var verb = f.lowestValue === 0 ? "Neglecting" : cap1(f.band.neglect) + " neglecting";
      if (f.lowest.length >= 3 && f.everythingElse) out += " " + e(verb + " ") + b("everything else") + ".";
      else if (f.lowest.length >= 4) { var kept = AN.roles.filter(function (r2) { return f.top.indexOf(r2) < 0 && f.lowest.indexOf(r2) < 0; }); out += " " + e(verb + " ") + b("everything but " + anList(kept.map(function (r2) { return AN.roleNouns[r2]; }))) + "."; }
      else if (f.lowest.length) out += " " + e(cap1(f.lowestValue === 0 ? "entirely" : f.band.neglect) + " neglecting ") + anRoleWords(f.lowest, html) + ".";
      return out;
    }
    function anCoverage(r, picks, html) {
      var n = picks.length, rc = uniq(r.roles.counted).length, tc = uniq(r.types.counted).length, parts = [];
      if (rc < n) parts.push(rc ? "Roles are based on " + rc + " of " + plural(n, "talent") + "; " + (n - rc) + " have no role tag yet." : "None of these talents has a role tag yet, so roles are left out.");
      if (tc < n && tc) parts.push("Martial / spellcaster / supernatural is based on " + tc + " of " + n + ".");
      if (!parts.length) return "";
      return html ? '<p class="lcc-ancover">' + esc(parts.join(" ")) + "</p>" : "_" + parts.join(" ") + "_";
    }
    function pct100(vals) {
      var tot = sum(vals); if (!tot) return vals.map(function () { return 0; });
      var raw = vals.map(function (v) { return v / tot * 100; }), out = raw.map(Math.floor), left = 100 - sum(out);
      raw.map(function (v, i) { return [v - Math.floor(v), i]; }).sort(function (x, y) { return y[0] - x[0] || x[1] - y[1]; }).slice(0, left).forEach(function (x) { out[x[1] ]++; });
      return out;
    }
    function anLP(v) { return (Math.round(v * 10) / 10) + " LP"; }
    function anSkipped(list, what) {
      var n = uniq(list); if (!n.length) return "";
      return '<details class="lcc-anskip"><summary><span aria-hidden="true">⚠</span> ' + plural(n.length, "talent") + " without " + what + " left out</summary><p>" + n.map(esc).join(", ") + "</p></details>";
    }
    function anGroupColors(groups) { var out = {}, i = 0; groups.slice().sort().forEach(function (g) { out[g] = AN.groupColors[g] || AN.extra[i++ % AN.extra.length]; }); return out; }
    function niceMax(v) { if (v <= 0) return 1; var st2 = [1, 2, 3, 4, 5, 6, 8, 10, 12, 15, 20, 25, 30, 40, 50, 60, 80, 100]; for (var i = 0; i < st2.length; i++) if (st2[i] >= v) return st2[i]; return Math.ceil(v / 50) * 50; }
    function renderAnalysis() {
      var picks = anPicks();
      if (!picks.length) { body("ana", '<p class="lcc-hint">Add talents in step 4 and this step describes the kind of character they make: martial, spellcaster or magical, which talent groups you lean on, and which roles you fill.</p>'); return; }
      var r = analyse(), h = '<div class="lcc-ana">';
      h += '<div class="lcc-anbox lcc-ansent"><span class="lcc-boxh">Analysis</span><p class="lcc-antext">' + anSentence(r, true) + "</p></div>";
      var ty = r.types;
      h += '<div class="lcc-anbox lcc-antype"><div class="lcc-anhead"><span class="lcc-boxh">Source of Power</span>' + "" + "</div>";
      if (!ty.total) h += '<p class="lcc-hint">None of these talents is tagged martial, spellcasting or magical.</p>';
      else {
        h += '<div class="lcc-anbar" role="img" aria-label="' + esc(AN.types.map(function (t) { return t.label + " " + Math.round(ty.percent[t.key]) + "%"; }).join(", ")) + '">' + AN.types.filter(function (t) { return ty.totals[t.key] > 0; }).map(function (t) { return '<span style="width:' + ty.percent[t.key].toFixed(2) + "%;background:" + t.color + '" title="' + t.label + " " + Math.round(ty.percent[t.key]) + '%"></span>'; }).join("") + "</div>";
        h += '<div class="lcc-anlegend">' + AN.types.map(function (t) { return '<span><i style="background:' + t.color + '"></i>' + t.label + ' <b>' + Math.round(ty.percent[t.key]) + "%</b></span>"; }).join("") + "</div>";
        var desc = function (title, src) { return src.total ? title + ": " + anBySize(src).map(function (s) { return s + " " + Math.round(src.percent[s]) + "%"; }).join(", ") + ". " : ""; };
      }
      h += "</div>";
      var counts = {}, total = 0; picks.forEach(function (p) { var g = anGroup(p.t); counts[g] = (counts[g] || 0) + p.copies; total += p.copies; });
      var gcol = anGroupColors(Object.keys(counts));
      var slices = Object.keys(counts).sort(function (x, y) { return counts[y] - counts[x] || x.localeCompare(y); });
      var size = 150, rr = 62, sw = 26, c = size / 2, circ = 2 * Math.PI * rr, off = 0;
      var arcs = slices.map(function (g) { var len = counts[g] / total * circ, gap = slices.length > 1 ? 1.5 : 0, s2 = '<circle cx="' + c + '" cy="' + c + '" r="' + rr + '" fill="none" stroke="' + gcol[g] + '" stroke-width="' + sw + '" stroke-dasharray="' + Math.max(len - gap, 0.1).toFixed(2) + " " + circ.toFixed(2) + '" stroke-dashoffset="' + (-off).toFixed(2) + '"><title>' + esc(g) + ": " + counts[g] + " (" + Math.round(counts[g] / total * 100) + "%)</title></circle>"; off += len; return s2; }).join("");
      h += '<div class="lcc-angrid"><div class="lcc-anbox"><span class="lcc-boxh">Talent Groups<small class="lcc-muted lcc-boxsub">by number of talents</small></span><div class="lcc-donutwrap"><svg viewBox="0 0 ' + size + " " + size + '" width="140" height="140" role="img" aria-label="Talent groups"><g transform="rotate(-90 ' + c + " " + c + ')">' + arcs + '</g><text x="' + c + '" y="' + (c + 3) + '" text-anchor="middle" class="lcc-donutn">' + total + '</text><text x="' + c + '" y="' + (c + 21) + '" text-anchor="middle" class="lcc-donutl">' + (total === 1 ? "talent" : "talents") + '</text></svg><div class="lcc-anlegend lcc-anlegcol">' + slices.map(function (g) { return '<span><i style="background:' + gcol[g] + '"></i>' + esc(g) + ' <b>' + counts[g] + " \u00b7 " + Math.round(counts[g] / total * 100) + "%</b></span>"; }).join("") + "</div></div></div>";
      var ro = r.roles;
      h += '<div class="lcc-anbox"><div class="lcc-anhead"><span class="lcc-boxh">Role Profile</span></div>';
      if (!ro.total) h += '<p class="lcc-hint">None of these talents has a role tag (offensive, defensive, support, control, mobility or utility) yet.</p>';
      else {
        var mx = niceMax(Math.max.apply(null, AN.roles.map(function (k) { return ro.points[k]; }))), cc = 160, R = 126;
        var pt = function (i, v) { var ang = (-90 + i * 60) * Math.PI / 180, d = v / mx * R; return [cc + d * Math.cos(ang), cc + d * Math.sin(ang)]; };
        var ring = function (fr) { return AN.roles.map(function (k, i) { return pt(i, mx * fr).map(function (v) { return v.toFixed(1); }).join(","); }).join(" "); };
        var svg = [0.25, 0.5, 0.75, 1].map(function (fr) { return '<polygon points="' + ring(fr) + '" class="lcc-radgrid"/>'; }).join("") + AN.roles.map(function (k, i) { var p2 = pt(i, mx); return '<line x1="' + cc + '" y1="' + cc + '" x2="' + p2[0].toFixed(1) + '" y2="' + p2[1].toFixed(1) + '" class="lcc-radgrid"/>'; }).join("");
        svg += '<polygon points="' + AN.roles.map(function (k, i) { return pt(i, ro.points[k]).map(function (v) { return v.toFixed(1); }).join(","); }).join(" ") + '" class="lcc-radshape"/>';
        svg += AN.roles.map(function (k, i) { var p2 = pt(i, ro.points[k]); return '<circle cx="' + p2[0].toFixed(1) + '" cy="' + p2[1].toFixed(1) + '" r="3.5" class="lcc-raddot"/>'; }).join("");
        svg += AN.roles.map(function (k, i) { var p2 = pt(i, mx * 1.14), anc2 = Math.abs(p2[0] - cc) < 5 ? "middle" : p2[0] > cc ? "start" : "end", cls = r.focus.top.indexOf(k) >= 0 ? "top" : r.focus.lowest.indexOf(k) >= 0 && r.focus.band ? "low" : ""; return '<text x="' + p2[0].toFixed(1) + '" y="' + (p2[1] + 4).toFixed(1) + '" text-anchor="' + anc2 + '" class="lcc-radlbl ' + cls + '">' + cap1(AN.roleNouns[k]) + " " + ro.points[k] + "</text>"; }).join("");
        h += '<svg class="lcc-radar" viewBox="-64 -4 448 328" role="img" aria-label="Role profile, points out of 100: ' + esc(AN.roles.map(function (k) { return AN.roleNouns[k] + " " + ro.points[k]; }).join(", ")) + '">' + svg + "</svg>";
      }
      h += "</div></div>";
      h += anTreeChart(picks, gcol);
      body("ana", h + "</div>");
    }
    function anTrees(picks) {
      var lp = {}, grp = {}, total = 0;
      picks.forEach(function (p) { var tr = treeOf(p.t).replace(/ Talent Tree$/i, "").replace(/ Talents$/i, "").replace(/ Ancestry$/i, ""), v = p.t.cost * p.copies; lp[tr] = (lp[tr] || 0) + v; total += v; if (!grp[tr]) grp[tr] = anGroup(p.t); });
      var keys = Object.keys(lp).sort(function (x, y) { return lp[y] - lp[x] || x.localeCompare(y); }), pc = pct100(keys.map(function (k) { return lp[k]; }));
      var rows = keys.map(function (k, i) { return { tree: k, lp: lp[k], pct: pc[i], group: grp[k] }; });
      return { rows: rows, total: total };
    }
    function anTreeChart(picks, gcol) {
      var d = anTrees(picks); if (!d.rows.length) return "";
      var mx = Math.max.apply(null, d.rows.map(function (r) { return r.lp; }));
      var gut = Math.max.apply(null, d.rows.map(function (r) { return (r.pct + "%").length; })) + 1.5;
      return '<div class="lcc-anbox"><div class="lcc-anhead"><span class="lcc-boxh">LP per Talent Tree</span></div><div class="lcc-hbars">' + d.rows.map(function (r, i) {
        return '<div class="lcc-hbar"><span class="lcc-hbl" title="' + esc(r.tree) + '">' + esc(r.tree) + '</span><span class="lcc-hbt"><span class="lcc-hbf" style="width:calc((100% - ' + gut.toFixed(1) + 'ch) * ' + (r.lp / mx).toFixed(3) + ");background:" + (gcol[r.group] || "#8c857a") + '"></span><span class="lcc-hbv">' + r.pct + "%</span></span></div>";
      }).join("") + "</div></div>";
    }
    function analysisMd(imgs) {
      var picks = anPicks(); if (!picks.length) return [];
      imgs = imgs || {};
      var r = analyse(), out = ["### Analysis", "", anSentence(r, false), ""];
      var emb = function (k) { if (imgs[k]) out.push("!" + OB + imgs[k] + "|" + (k === "roles" ? 420 : 560) + CB, ""); };
      emb("type"); emb("groups"); if (r.roles.total) emb("roles"); if (anTrees(picks).rows.length) emb("trees");
      return out;
    }
    /* --- analysis pictures for the exported note --- */
    var IMG = { bg: "#fcfaf6", line: "#e2ddd3", ink: "#2b2b2b", muted: "#6b665e", grid: "#d9d4ca", accent: "#8b1e1e", warn: "#8a5a00", font: "Segoe UI, Helvetica Neue, Helvetica, Arial, sans-serif" };
    function svgWrap(w, h, inner) { inner = inner.replace(/@CX@/g, String(w / 2)); return '<svg xmlns="http://www.w3.org/2000/svg" width="' + w + '" height="' + h + '" viewBox="0 0 ' + w + " " + h + '" font-family="' + IMG.font + '"><rect x="1" y="1" width="' + (w - 2) + '" height="' + (h - 2) + '" rx="12" fill="' + IMG.bg + '" stroke="' + IMG.line + '"/>' + inner + "</svg>"; }
    function svgTitle(t, sub) { return '<text x="@CX@" y="38" font-size="19" font-weight="700" text-anchor="middle" fill="' + IMG.ink + '">' + esc(t) + "</text>" + (sub ? '<text x="@CX@" y="60" font-size="14" text-anchor="middle" fill="' + IMG.muted + '">' + esc(sub) + "</text>" : ""); }
    function anSvgType(r) {
      var ty = r.types; if (!ty.total) return null;
      var w = 680, h = 150, x0 = 24, bw = w - 48, x = x0, segs = "", leg = "", lx = x0;
      AN.types.forEach(function (t) { var sw = ty.percent[t.key] / 100 * bw; if (sw > 0) { segs += '<rect x="' + x.toFixed(1) + '" y="56" width="' + Math.max(sw - (x + sw < x0 + bw - 0.5 ? 2 : 0), 0.5).toFixed(1) + '" height="30" fill="' + t.color + '"/>'; x += sw; } });
      AN.types.forEach(function (t) { var lab = t.label + " " + Math.round(ty.percent[t.key]) + "%"; leg += '<rect x="' + lx + '" y="105" width="14" height="14" rx="3" fill="' + t.color + '"/><text x="' + (lx + 21) + '" y="117" font-size="15" fill="' + IMG.ink + '">' + esc(lab) + "</text>"; lx += 34 + lab.length * 8.2; });
      var badge = "", bwid = badge.length * 8 + 24;
      return { w: w, h: h, svg: svgWrap(w, h, svgTitle("Source of Power") + (badge ? '<rect x="' + (w - 24 - bwid) + '" y="18" width="' + bwid + '" height="28" rx="14" fill="none" stroke="' + IMG.grid + '"/><text x="' + (w - 24 - bwid / 2) + '" y="37" font-size="14" text-anchor="middle" fill="' + IMG.ink + '">' + esc(badge) + "</text>" : "") + '<clipPath id="c"><rect x="' + x0 + '" y="56" width="' + bw + '" height="30" rx="6"/></clipPath><g clip-path="url(#c)"><rect x="' + x0 + '" y="56" width="' + bw + '" height="30" fill="' + IMG.grid + '"/>' + segs + "</g>" + leg) };
    }
    function anSvgGroups(picks) {
      var counts = {}, total = 0; picks.forEach(function (p) { var g = anGroup(p.t); counts[g] = (counts[g] || 0) + p.copies; total += p.copies; });
      var gcol = anGroupColors(Object.keys(counts)), slices = Object.keys(counts).sort(function (x, y) { return counts[y] - counts[x] || x.localeCompare(y); });
      var w = 680, cx = 340, rr = 72, sw = 36, cy = 84 + rr + sw / 2 + 6, circ = 2 * Math.PI * rr, off = 0;
      var arcs = slices.map(function (g) { var len = counts[g] / total * circ, gap = slices.length > 1 ? 2 : 0, s2 = '<circle cx="' + cx + '" cy="' + cy + '" r="' + rr + '" fill="none" stroke="' + gcol[g] + '" stroke-width="' + sw + '" stroke-dasharray="' + Math.max(len - gap, 0.1).toFixed(2) + " " + circ.toFixed(2) + '" stroke-dashoffset="' + (-off).toFixed(2) + '" transform="rotate(-90 ' + cx + " " + cy + ')"/>'; off += len; return s2; }).join("");
      var items = slices.map(function (g) { var lab = g + " " + counts[g] + " \u00b7 " + Math.round(counts[g] / total * 100) + "%"; return { g: g, lab: lab, w: 26 + lab.length * 8.6 }; });
      var lines = [], cur = [], cw = 0, maxW = w - 64;
      items.forEach(function (it) { if (cur.length && cw + it.w + 22 > maxW) { lines.push(cur); cur = []; cw = 0; } cur.push(it); cw += it.w + (cur.length > 1 ? 22 : 0); });
      if (cur.length) lines.push(cur);
      var ly0 = cy + rr + sw / 2 + 38, leg = "";
      lines.forEach(function (ln, li) { var tw = ln.reduce(function (a2, it) { return a2 + it.w; }, 0) + 22 * (ln.length - 1), x = (w - tw) / 2, y = ly0 + li * 30;
        ln.forEach(function (it) { var nm = esc(it.g), rest = it.lab.slice(it.g.length); leg += '<rect x="' + x.toFixed(1) + '" y="' + (y - 13) + '" width="15" height="15" rx="3" fill="' + gcol[it.g] + '"/><text x="' + (x + 23).toFixed(1) + '" y="' + y + '" font-size="16" fill="' + IMG.ink + '">' + nm + '<tspan fill="' + IMG.muted + '" font-weight="600">' + esc(rest) + "</tspan></text>"; x += it.w + 22; }); });
      var h = ly0 + (lines.length - 1) * 30 + 30;
      return { w: w, h: h, svg: svgWrap(w, h, svgTitle("Talent Groups", "by number of talents") + arcs + '<text x="' + cx + '" y="' + (cy + 6) + '" font-size="30" font-weight="700" text-anchor="middle" fill="' + IMG.ink + '">' + total + '</text><text x="' + cx + '" y="' + (cy + 26) + '" font-size="13" text-anchor="middle" fill="' + IMG.muted + '">' + (total === 1 ? "talent" : "talents") + "</text>" + leg) };
    }
    function anSvgRoles(r) {
      var ro = r.roles; if (!ro.total) return null;
      var w = 560, h = 420, cx = 280, cy = 238, R = 128, mx = niceMax(Math.max.apply(null, AN.roles.map(function (k) { return ro.points[k]; })));
      var pt = function (i, v) { var ang = (-90 + i * 60) * Math.PI / 180, d = v / mx * R; return [cx + d * Math.cos(ang), cy + d * Math.sin(ang)]; };
      var poly = function (fn) { return AN.roles.map(function (k, i) { return fn(k, i).map(function (v) { return v.toFixed(1); }).join(","); }).join(" "); };
      var g = [0.25, 0.5, 0.75, 1].map(function (fr) { return '<polygon points="' + poly(function (k, i) { return pt(i, mx * fr); }) + '" fill="none" stroke="' + IMG.grid + '"/>'; }).join("") + AN.roles.map(function (k, i) { var p2 = pt(i, mx); return '<line x1="' + cx + '" y1="' + cy + '" x2="' + p2[0].toFixed(1) + '" y2="' + p2[1].toFixed(1) + '" stroke="' + IMG.grid + '"/>'; }).join("");
      g += '<polygon points="' + poly(function (k, i) { return pt(i, ro.points[k]); }) + '" fill="' + IMG.accent + '" fill-opacity="0.18" stroke="' + IMG.accent + '" stroke-width="2.5" stroke-linejoin="round"/>';
      g += AN.roles.map(function (k, i) { var p2 = pt(i, ro.points[k]); return '<circle cx="' + p2[0].toFixed(1) + '" cy="' + p2[1].toFixed(1) + '" r="4.5" fill="' + IMG.accent + '" stroke="' + IMG.bg + '" stroke-width="1.5"/>'; }).join("");
      g += AN.roles.map(function (k, i) { var p2 = pt(i, mx * 1.17), anc = Math.abs(p2[0] - cx) < 5 ? "middle" : p2[0] > cx ? "start" : "end", top = r.focus && r.focus.top.indexOf(k) >= 0, low = r.focus && r.focus.band && r.focus.lowest.indexOf(k) >= 0; return '<text x="' + p2[0].toFixed(1) + '" y="' + (p2[1] + 6).toFixed(1) + '" text-anchor="' + anc + '" font-size="17"' + (top ? ' font-weight="700"' : "") + ' fill="' + (top ? IMG.ink : low ? IMG.warn : IMG.muted) + '">' + cap1(AN.roleNouns[k]) + " " + ro.points[k] + "</text>"; }).join("");
      return { w: w, h: h, svg: svgWrap(w, h, svgTitle("Role Profile") + g) };
    }
    function anSvgTrees(picks) {
      var d = anTrees(picks); if (!d.rows.length) return null;
      var counts = {}; picks.forEach(function (p) { counts[anGroup(p.t)] = 1; });
      var gcol = anGroupColors(Object.keys(counts)), mx = Math.max.apply(null, d.rows.map(function (r) { return r.lp; }));
      var w = 680, rowH = 36, h = 70 + d.rows.length * rowH, lx = 210, bwMax = 330;
      var rows = d.rows.map(function (r, i) { var y = 62 + i * rowH, bw = Math.max(r.lp / mx * bwMax, 3), lab = r.tree.length > 24 ? r.tree.slice(0, 23) + "…" : r.tree;
        return '<text x="' + (lx - 12) + '" y="' + (y + 19) + '" font-size="15" text-anchor="end" fill="' + IMG.ink + '">' + esc(lab) + '</text><rect x="' + lx + '" y="' + (y + 3) + '" width="' + bw.toFixed(1) + '" height="24" rx="3" fill="' + (gcol[r.group] || "#8c857a") + '"/><text x="' + (lx + bw + 10).toFixed(1) + '" y="' + (y + 20) + '" font-size="15" font-weight="700" fill="' + IMG.ink + '">' + r.pct + "%</text>"; }).join("");
      return { w: w, h: h, svg: svgWrap(w, h, svgTitle("LP per Talent Tree") + rows) };
    }
    function svgToPng(o) {
      return new Promise(function (res) {
        if (!o) { res(null); return; }
        try {
          var img = new Image();
          img.onload = function () { try { var sc = 2, cv2 = document.createElement("canvas"); cv2.width = o.w * sc; cv2.height = o.h * sc; var cx2 = cv2.getContext("2d"); cx2.scale(sc, sc); cx2.drawImage(img, 0, 0, o.w, o.h); cv2.toBlob(function (b) { if (!b) { res(null); return; } b.arrayBuffer().then(function (ab) { res(new Uint8Array(ab)); }, function () { res(null); }); }, "image/png"); } catch (e) { res(null); } };
          img.onerror = function () { res(null); };
          img.src = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(o.svg);
        } catch (e) { res(null); }
      });
    }
    function analysisImages(base) {
      var picks = anPicks(); if (!picks.length) return Promise.resolve([]);
      var r = analyse(), specs = [ ["type", anSvgType(r)], ["groups", anSvgGroups(picks)], ["roles", anSvgRoles(r)], ["trees", anSvgTrees(picks)] ].filter(function (x) { return x[1]; });
      return Promise.all(specs.map(function (x) { return svgToPng(x[1]).then(function (png) { return png ? { key: x[0], name: base + "_analysis_" + x[0] + ".png", data: png } : { key: x[0], name: base + "_analysis_" + x[0] + ".svg", data: x[1].svg }; }); }));
    }
    /* --- continue from an exported zip --- */
    var resume = { stage: "idle", file: "", files: null, msg: "", kind: "" };
    function resumeHtml() {
      var head = '<div class="lcc-resumehead"><h3 class="lcc-resumeh">Load Character</h3><p class="lcc-hint">Load a saved <code>character.zip</code> to keep editing it.</p>';
      if (resume.stage === "confirm") {
        var nm = resume.preview || {};
        return head + '</div><div class="lcc-msg lcc-warn lcc-resumeconfirm" role="alert"><b>Load ' + esc(nm.name || "this character") + (nm.level ? " (level " + esc(nm.level) + ")" : "") + " from " + esc(resume.file) + "?</b> Everything in the form will be reset and replaced by the character from the zip." + (resume.kind === "note" ? " This zip was made by an older version, so the character is rebuilt from its stats note; a few choices may need checking afterwards." : "") + '<div class="lcc-resumebtns"><button type="button" class="lcc-primary" data-act="resumego">Reset and load</button><button type="button" class="lcc-toggle" data-act="resumecancel">Cancel</button></div></div>';
      }
      var btn = '<label class="lcc-dropzone lcc-resumedrop" id="lcc-resumedrop"><input type="file" accept=".zip,application/zip" data-resume="1">' + (resume.stage === "busy" ? "<b>Reading…</b>" : "<b>Drop a character zip here</b><span>or click to choose one.</span>") + "</label></div>";
      return head + btn + (resume.msg ? '<div class="lcc-msg ' + (resume.stage === "error" ? "lcc-bad" : "lcc-okmsg") + '">' + resume.msg + "</div>" : "");
    }
    function drawResume() { var el = document.getElementById("lcc-resume"); if (el) el.innerHTML = resumeHtml(); }
    function u16(b, o) { return b[o] | (b[o + 1] << 8); }
    function u32(b, o) { return (b[o] | (b[o + 1] << 8) | (b[o + 2] << 16) | (b[o + 3] << 24)) >>> 0; }
    function readZip(buf) {
      var b = new Uint8Array(buf), e = -1;
      for (var i = b.length - 22; i >= Math.max(0, b.length - 65557); i--) if (u32(b, i) === 0x06054b50) { e = i; break; }
      if (e < 0) return Promise.reject(new Error("This file is not a ZIP."));
      var n = u16(b, e + 10), p = u32(b, e + 16), dec = new TextDecoder("utf-8"), jobs = [];
      for (var k = 0; k < n; k++) {
        if (u32(b, p) !== 0x02014b50) break;
        var method = u16(b, p + 10), csize = u32(b, p + 20), nlen = u16(b, p + 28), xlen = u16(b, p + 30), clen = u16(b, p + 32), loc = u32(b, p + 42);
        var name = dec.decode(b.subarray(p + 46, p + 46 + nlen));
        var start = loc + 30 + u16(b, loc + 26) + u16(b, loc + 28), raw = b.subarray(start, start + csize);
        jobs.push((function (name, method, raw) {
          if (/\/$/.test(name)) return Promise.resolve(null);
          var img = /\.(jpe?g|png)$/i.test(name);
          if (method === 0) return Promise.resolve({ name: name, text: img ? "" : dec.decode(raw), bytes: img ? raw.slice() : null });
          if (method === 8 && window.DecompressionStream) return new Response(new Blob([raw]).stream().pipeThrough(new DecompressionStream("deflate-raw"))).arrayBuffer().then(function (ab) { var u = new Uint8Array(ab); return { name: name, text: img ? "" : dec.decode(u), bytes: img ? u : null }; });
          return Promise.resolve({ name: name, text: null });
        })(name, method, raw));
        p += 46 + nlen + xlen + clen;
      }
      return Promise.all(jobs).then(function (l) { return l.filter(Boolean); });
    }
    function pickFile(files, re) { return files.filter(function (f) { return re.test(f.name.split("/").pop()) && f.text != null; })[0]; }
    function startResume(file) {
      if (!file) return;
      resume = { stage: "busy", file: file.name, files: null, msg: "" }; drawResume();
      file.arrayBuffer().then(readZip).then(function (files) {
        var data = pickFile(files, /^\.creator-data\.json$/), stats = pickFile(files, /_stats\.md$/);
        var preview = {};
        if (data) { var j = JSON.parse(data.text); if (!j || !j.state || j.state.v !== 1) throw new Error("bad"); preview = { name: j.state.name, level: j.state.level }; resume.kind = "data"; }
        else if (stats) { var fm = frontmatter(stats.text); preview = { name: fm.name, level: fm.level }; resume.kind = "note"; }
        else throw new Error("nochar");
        resume.files = files; resume.preview = preview; resume.stage = "confirm"; drawResume();
        var go = document.querySelector('#lcc-resume [data-act="resumego"]'); if (go) go.focus();
      }).catch(function (err) {
        resume = { stage: "error", file: file.name, msg: err && err.message === "nochar" ? "That ZIP doesn’t contain a character from this form (no *_stats.md file)." : "Couldn’t read " + esc(file.name) + ". Choose a ZIP exported from this form." };
        drawResume();
      });
    }
    function frontmatter(t) {
      var o = {}, m = /^---\r?\n([\s\S]*?)\r?\n---/.exec(t || ""); if (!m) return o;
      m[1].split(/\r?\n/).forEach(function (l) { var q = /^([A-Za-z_]+):\s*(.*)$/.exec(l); if (q) o[q[1] ] = q[2].replace(/^"(.*)"$/, "$1").trim(); });
      return o;
    }
    function tableRows(t, header) {
      var i = t.indexOf(header); if (i < 0) return [];
      var out = [], lines = t.slice(i).split(/\r?\n/).slice(2);
      for (var k = 0; k < lines.length; k++) { var l = lines[k].trim(); if (!/^\|/.test(l)) break; out.push(l.replace(/^\||\|$/g, "").split(/(?<!\\)\|/).map(function (c) { return c.replace(/\\\|/g, "|").trim(); })); }
      return out;
    }
    var LINK_RE = new RegExp("\\x5B\\x5B([^\\x5D|#]+)(?:#[^\\x5D|]*)?(?:\\|[^\\x5D]*)?\\x5D\\x5D", "g");
    function linksIn(c) { var r = [], m; LINK_RE.lastIndex = 0; while ((m = LINK_RE.exec(c || ""))) r.push(m[1].trim()); return r; }
    function entryFor(title) { return D.byTitle[String(title || "").toLowerCase()] || null; }
    var resumePrev = null;
    function applyResume() {
      var files = resume.files, missed = [];
      resumePrev = (S.name || S.talents.length || Object.keys(S.gear).length) ? JSON.stringify(S) : null;
      var data = pickFile(files, /^\.creator-data\.json$/);
      if (data) {
        var st = JSON.parse(data.text).state, f = freshState();
        Object.keys(f).forEach(function (k) { if (st[k] == null) st[k] = f[k]; });
        st.ui = f.ui; S = st;
      } else {
        S = freshState(); restoreFromNotes(files, missed);
      }
      clampPb(); saveState(S); undoState = null; npcUndo = null;
      var nm = S.name || "the character", nn = npcRows().filter(function (n) { return n && String(n.name || "").trim(); }).length, gi = Object.keys(S.gear).filter(function (q) { return S.gear[q] > 0; }).length;
      var what = ["level " + (parseInt(S.level, 10) || 1), plural(uniq(S.talents.map(function (x) { return x.title; })).length, "talent"), plural(gi, "item"), plural(nn, "NPC")].concat(S.portrait ? ["portrait"] : []).join(", ");
      resume = { stage: "idle", file: "", msg: "" };
      skeletonReset();
      toast("Loaded <b>" + esc(nm) + "</b>: " + esc(what) + "." + (missed.length ? " Please check: " + missed.map(esc).join("; ") + "." : "") + (resumePrev ? ' <button type="button" class="lcc-linkbtn" data-act="resumeundo">Undo</button>' : ""), missed.length ? 20000 : 10000);
      var top = document.getElementById("lcc-who"); if (top && top.scrollIntoView) top.scrollIntoView({ block: "start" });
    }
    function restoreFromNotes(files, missed) {
      var stats = pickFile(files, /_stats\.md$/).text, story = (pickFile(files, /_story\.md$/) || {}).text || "", fm = frontmatter(stats);
      S.name = fm.name || ""; S.player = fm.player || ""; S.level = Math.max(1, Math.min(RULES.maxLevel, parseInt(fm.level, 10) || 1));
      var anc = /\*\*Ancestry:\*\*\s*([^\n]*)/.exec(stats), al = anc ? linksIn(anc[1]) : [];
      var ancs = D.ancestries || [];
      var isAnc = function (t) { return entryFor(t) && /ancestry/i.test(t); };
      al = al.filter(isAnc);
      if (al[0]) S.primary = entryFor(al[0]).title; else if (fm.ancestry) { var ea = entryFor(fm.ancestry.replace(/\x5B|\x5D/g, "")); if (ea) S.primary = ea.title; }
      if (al[1]) S.extra = entryFor(al[1]).title;
      if (!S.primary) missed.push("ancestry");
      tableRows(stats, "| Talent |").forEach(function (r) {
        var l = linksIn(r[0]); if (!l.length) return;
        if (/additional ancestry/i.test(r[0])) { var ex = entryFor(l[0]); if (ex) S.extra = ex.title; return; }
        var t = T(l[0]); if (!t) { missed.push("talent " + l[0] + " (not in the rules any more)"); return; }
        var n = parseInt(r[1], 10) || 1, attrs = (/\(([^)]*)\)/.exec(r[0].replace(LINK_RE, "")) || [])[1] || "", am = [], mm, are = /(Strength|Precision|Agility|Constitution|Awareness|Charisma|Intelligence|Sorcery) \+\d/g;
        while ((mm = are.exec(attrs))) am.push(mm[1]);
        var spk = t.skillPractice ? l.slice(1).filter(function (q) { return D.skills.concat(D.experts).some(function (z) { return z.title === q; }); }) : [];
        var segs = attrs.split(/\s*;\s*/).map(function (q) { return q.trim(); }), opk = t.options.filter(function (o) { return segs.indexOf(shortOption(o)) >= 0; });
        for (var i = 0; i < n; i++) { var ch = {}; if (t.attrChoice && am[i]) ch.attr = am[i]; if (opk.length) ch.option = opk[Math.min(i, opk.length - 1)]; if (spk.length) { var spN = (/\x5D\x5D\s*\+(\d+)/.exec(r[0]) || [])[1]; if (spk.length === 1 && !(spN && +spN === t.skillPractice.manyBy && +spN !== t.skillPractice.one)) { ch.mode = "one"; ch.skill = spk[0]; } else { ch.mode = "many"; ch.skills = spk.slice(0, t.skillPractice.many); } } S.talents.push({ id: S.nextId++, title: t.title, choice: ch }); }
        if (attrs && !am.length && !spk.length && !opk.length && attrs.replace(/[\s;,]/g, "")) missed.push("the choices for " + t.title);
      });
      C = compute();
      var sec = stats.search(/### Spells & techniques/i), spellsTxt = sec >= 0 ? stats.slice(sec, stats.indexOf("### Equipment") > sec ? stats.indexOf("### Equipment") : undefined) : "";
      var dre = /\*\*([^*\n]+)\*\*\s*\n/g, dm, blocks = [];
      while ((dm = dre.exec(spellsTxt))) blocks.push({ dest: dm[1].trim(), at: dm.index });
      blocks.forEach(function (bk, bi) {
        var chunk = spellsTxt.slice(bk.at, bi + 1 < blocks.length ? blocks[bi + 1].at : undefined);
        var slugs = [], prepped = [];
        tableRows(chunk, "| Name |").forEach(function (r) { var e = entryFor(linksIn(r[0])[0]); if (e) { slugs.push(e.slug); if (/yes/i.test(r[2] || "")) prepped.push(e.slug); } });
        var allPrep = /All \d+ prepared/.test(chunk), prepCol = /\| Prepared \|/.test(chunk), isPrepBlock = false;
        var left = slugs.slice();
        S.talents.forEach(function (inst) {
          var t = T(inst.title); (t.picks || []).forEach(function (spec, si) {
            if (spec.dest.toLowerCase() !== bk.dest.toLowerCase()) return;
            var pool = poolFor(spec, t), got = [];
            (spec.alts[0] || []).forEach(function (part) { left.filter(function (q) { return pool.indexOf(q) >= 0 && matchKind(q, part.kind) && got.indexOf(q) < 0; }).slice(0, part.n).forEach(function (q) { got.push(q); }); });
            if (got.length) { S.picks[inst.id + ":" + si] = { alt: 0, items: got }; left = left.filter(function (q) { return got.indexOf(q) < 0; }); }
          });
        });
        C = compute();
        preparedSpecs().forEach(function (ps) {
          if (ps.from.toLowerCase() === bk.dest.toLowerCase() || ps.dest.toLowerCase() === bk.dest.toLowerCase()) isPrepBlock = true;
          if (ps.dest.toLowerCase() === bk.dest.toLowerCase()) S.prepared[ps.dest] = (prepCol ? prepped : slugs).filter(function (q) { return preparedPool(ps).indexOf(q) >= 0; });
          else if (ps.from.toLowerCase() === bk.dest.toLowerCase() && (allPrep || prepped.length)) S.prepared[ps.dest] = (allPrep ? slugs : prepped).filter(function (q) { return preparedPool(ps).indexOf(q) >= 0; });
        });
        if (left.length && !(isPrepBlock && left.length === slugs.length)) missed.push(left.length + " of the " + bk.dest + " picks");
      });
      C = compute();
      ATTRS.forEach(function (x) { var v = parseInt(String(fm[ABBR[x].toLowerCase()] || "0").replace("−", "-"), 10) || 0; S.pb[x] = v - (C.adj[x] || 0) - (C.inc[x] || 0); });
      var bought = ATTRS.map(function (x) { return S.pb[x]; }).slice().sort().join(",");
      Object.keys(RULES.arrays || {}).forEach(function (an) { var vals = RULES.arrays[an]; if (S.method === "pb" && vals.slice().sort().join(",") === bought) { S.method = "sa"; S.saName = an; S.sa = {}; var used = {}; ATTRS.forEach(function (x) { var idx = vals.map(function (v, i) { return v === S.pb[x] && !used[i] ? i : -1; }).filter(function (i) { return i >= 0; })[0]; used[idx] = 1; S.sa[x] = idx; }); } });
      if (ATTRS.some(function (x) { return S.pb[x] < RULES.pbMin || S.pb[x] > RULES.pbMax; })) missed.push("attributes (they don’t fit the current point buy)");
      tableRows(stats, "| Saving throw |").forEach(function (r) { var l = linksIn(r[0])[0], e = l && (D.saves || []).filter(function (q) { return q.title === l; })[0]; var rk = (parseInt(r[1], 10) || 0) - (/\| Saving throw \| Rank \| Increased \|/.test(stats) ? 0 : (C.ranks[e ? e.title : ""] || 0)); if (e && rk > 0) S.saves[e.title] = rk; });
      var boughtCols = /\| Skill \| Rank \| Increased \|/.test(stats);
      tableRows(stats, "| Skill |").forEach(function (r) { var l = linksIn(r[0])[0], e = l && D.skills.filter(function (q) { return q.title === l; })[0]; var rk = (parseInt(r[1], 10) || 0) - (boughtCols ? 0 : (C.skillBonus[l] || 0)); if (e && rk > 0) S.skills[e.title] = rk; });
      tableRows(stats, "| Expertise |").forEach(function (r) { var l = linksIn(r[0])[0], e = l && D.experts.filter(function (q) { return q.title === l; })[0]; var rk = (parseInt(r[1], 10) || 0) - (boughtCols ? 0 : (C.skillBonus[l] || 0)); if (e && rk > 0) S.expertise[e.title] = rk; });
      tableRows(stats, "| Item |").forEach(function (r) {
        if (/\u21b3/.test(r[0])) { var gl = linksIn(r[0])[0], ge = gl && entryFor(gl); if (!(ge && D.itemBySlug[ge.slug] && isGem(D.itemBySlug[ge.slug]))) return; }
        var l = linksIn(r[0])[0], e = l && entryFor(l); if (!e || !D.itemBySlug[e.slug]) { if (l) missed.push("item " + l); return; }
        S.gear[e.slug] = (S.gear[e.slug] || 0) + (parseInt(r[1], 10) || 1);
        if (/\(worn\)/.test(r[0])) S.armour = e.slug; if (/\(carried\)/.test(r[0])) S.shield = e.slug;
      });
      var npcs = tableRows(story, "| Name | Relation |").map(function (r) { return { name: (linksIn(r[0])[0] || r[0] || "").trim(), rel: r[1] || "", where: r[2] || "", desc: r[3] || "" }; }).filter(function (n) { return n.name; });
      npcs.forEach(function (n) {
        var nf = pickFile(files, new RegExp("^" + npcFileName(n.name).replace(/[.*+?^${}()|\\\x5B\x5D]/g, "\\$&") + "\\.md$", "i"));
        if (!nf) return;
        var dm = /##### Description\s*\n([\s\S]*?)\n#####/.exec(nf.text); if (dm && dm[1].trim() && dm[1].trim() !== "x") n.desc = dm[1].trim();
        var im = /!\x5B\x5B([^|\x5D]+\.(?:jpe?g|png))/i.exec(nf.text);
        if (im) { var imf = files.filter(function (f) { return f.bytes && f.name.split("/").pop() === im[1]; })[0]; if (imf) n.pic = bytesDataUrl(imf.bytes, /png$/i.test(im[1]) ? "image/png" : "image/jpeg"); }
      });
      if (npcs.length) { while (npcs.length < 4) npcs.push({}); S.npcs = npcs; }
      var stO = storyObj(), sec = function (title) { var m = new RegExp("\\n### " + title.replace(/[&]/g, "\\$&") + "[^\\n]*\\n([\\s\\S]*?)(?=\\n### |$)").exec("\n" + story); return m ? m[1] : ""; };
      var prose = function (t) { return t.split("\n").filter(function (l) { return l.trim() && !/^\*[^*][\s\S]*\*$/.test(l.trim()) && !/^\|/.test(l.trim()); }).join("\n").trim(); };
      STORY_TXT.forEach(function (d) { stO[d[0] ] = prose(sec(d[1])); });
      stO.story = prose(sec(STORY_BIG[1])); stO.themes = prose(sec(STORY_THEMES[1]));
      var tri = tableRows(sec("Trivia"), "| Question |"); TRIVIA.forEach(function (q, i) { var r = tri.filter(function (x) { return x[0].trim() === q; })[0]; stO.trivia[i] = r ? (r[1] || "").trim() : ""; });
      Object.keys(STORY_LISTS).forEach(function (k) { var items = sec(STORY_LISTS[k][0]).split("\n").filter(function (l) { return /^- \S/.test(l); }).map(function (l) { return l.slice(2).trim(); }); if (items.length) { while (items.length < STORY_LISTS[k][2]) items.push(""); stO[k] = items; } });
      var pm = /!\x5B[^\x5D]*\x5D\((data:image\/[a-z]+;base64,[A-Za-z0-9+\/=]+)\)/.exec(story); if (pm) S.portrait = pm[1];
    }
    /* --- checks & export --- */
    function problems() {
      var p = [];
      function add(step, text, short) { p.push({ step: step, text: text, short: short }); }
      if (!S.name.trim()) add("who", "Give your character a name.");
      if (S.method !== "sa") { var left = RULES.pbBudget - pbSpent(); if (left > 0) add("attr", left + " attribute points unspent.", left + " points left"); }
      else if (!S.saName || ATTRS.some(function (x) { return S.sa[x] === "" || S.sa[x] == null; })) add("attr", "Assign every value of your standard array.", "Assign the array");
      if (!S.primary) add("anc", "Choose a primary ancestry.", "Choose an ancestry");
      var bgLeft = 0;
      [ ["saves", RULES.saveRanks, "saving throw"], ["skills", RULES.skillRanks, "general skill"], ["expertise", RULES.expRanks, "expertise"] ].forEach(function (r) {
        var used = sum(Object.keys(S[r[0] ]).map(function (k) { return S[r[0] ][k] || 0; }));
        if (used < r[1]) { bgLeft += r[1] - used; add("bg", (r[1] - used) + " " + r[2] + " ranks unassigned."); }
      });
      if (bgLeft) p.filter(function (x) { return x.step === "bg"; })[0].short = bgLeft + " ranks left";
      if ((parseInt(S.level, 10) || 1) <= 1) [ ["skills", RULES.skillCap], ["expertise", RULES.expCap] ].forEach(function (r) { Object.keys(C.skillBonus).concat(Object.keys(S[r[0] ])).forEach(function (k) { var isE = D.experts.some(function (q) { return q.title === k; }); if ((r[0] === "expertise") !== isE) return; var tot = (S[r[0] ][k] || 0) + (C.skillBonus[k] || 0); if (tot > r[1] && !p.some(function (q) { return q.key === k; })) { add("bg", k + " is rank " + tot + "; at level 1 the limit is " + r[1] + ", talents included.", "Rank above limit"); p[p.length - 1].key = k; } }); });
      if (C.ancLp < RULES.ancestryLp) add("tal", "Spend at least " + RULES.ancestryLp + " LP on ancestry talents (" + C.ancLp + " so far).", (RULES.ancestryLp - C.ancLp) + " ancestry LP needed");
      var abilN = 0;
      S.talents.forEach(function (x) {
        var t = T(x.title); if (!t) return; var c = x.choice || {};
        if (t.attrChoice && !c.attr) add("tal", t.title + ": choose an attribute.", "Choices needed");
        if (t.skillPractice && (c.mode === "many" ? (c.skills || []).filter(Boolean).length < t.skillPractice.many : !c.skill)) add("tal", t.title + ": choose skills.", "Choices needed");
        if (t.options.length && !c.option) add("tal", t.title + ": choose an option.", "Choices needed");
        t.picks.forEach(function (spec, si) {
          var st = S.picks[x.id + ":" + si] || { alt: 0, items: [] }, alt = spec.alts[st.alt] || spec.alts[0];
          var need = sum(alt.map(function (q) { return q.n; })), have = (st.items || []).length;
          if (have < need) { abilN += need - have; add("abil", t.title + ": " + (need - have) + " more to choose for your " + spec.dest + "."); }
        });
      });
      preparedSpecs().forEach(function (ps) { var used = preparedUsed(ps, S.prepared[ps.dest] || []), mx = preparedMax(ps); if (used < mx) { abilN += Math.ceil(mx - used); add("abil", ps.dest + ": " + (mx - used) + " more to prepare."); } });
      if (abilN) p.filter(function (x) { return x.step === "abil"; })[0].short = abilN + " to choose";
      if (C.lp > LPT()) add("tal", (C.lp - LPT()) + " LP more spent than level " + lvl() + " gives (" + LPT() + "). Remove talents or raise the level.", (C.lp - LPT()) + " LP over");
      if (C.lp < LPT() && C.ancLp >= RULES.ancestryLp) p.push({ step: "tal", text: (LPT() - C.lp) + " LP unspent (allowed; kept for later).", short: (LPT() - C.lp) + " LP unspent", soft: true });
      return p;
    }
    function renderZipName() { var zn = fileBase() + ".zip"; Array.prototype.forEach.call(document.querySelectorAll("#lcc-app .lcc-zipname"), function (c) { if (c.textContent !== zn) c.textContent = zn; }); }
    function renderCheck() {
      renderZipName();
      var p = problems().filter(function (x) { return !x.soft; }), names = { who: "Name", attr: "1 \u00b7 Attributes", anc: "2 \u00b7 Ancestry", bg: "3 \u00b7 Background", tal: "4 \u00b7 Talents", abil: "5 \u00b7 Spells" };
      document.getElementById("lcc-check").innerHTML = p.length ? '<div class="lcc-msg"><b>Still open (' + p.length + ")</b><ul class=\"lcc-todo\">" + p.map(function (x) { return '<li><button type="button" class="lcc-todorow" data-act="goto" data-to="' + x.step + '"><b>' + names[x.step] + "</b><span>" + esc(x.text) + '</span><span class="lcc-chev" aria-hidden="true"></span></button></li>'; }).join("") + '</ul><span class="lcc-muted">You can save anyway; open items are listed in the note.</span></div>' : '<div class="lcc-msg lcc-okmsg">Everything is filled in. Ready to save.' + (C.lp < LPT() ? " " + plural(LPT() - C.lp, "LP") + " unspent; you can spend " + (LPT() - C.lp === 1 ? "it" : "them") + " later." : "") + "</div>";
    }
    function shortOption(o) { var x = String(o || "").replace(/^\(?[a-z]\)\s*/, "").trim(), m = /^([^.:]{2,32})[.:]\s/.exec(x); return m ? m[1] : x.length > 60 ? x.slice(0, 57) + "\u2026" : x; }
    function lk(slug) { var e = D.bySlug[slug]; return e ? link(e.title) : slug; }
    function buildMarkdown(mdImgs) {
      var st = stats(), A = C.attr, out = [], name = S.name.trim() || "Unnamed Character";
      var yq = function (s) { return '"' + String(s).replace(/\\/g, "\\\\").replace(/"/g, '\\"') + '"'; };
      out.push("---");
      out.push("name: " + yq(name));
      if (S.player) out.push("player: " + yq(S.player));
      out.push("level: " + lvl());
      out.push("ancestry: " + yq(link(S.primary || "")));
      if (S.extra) out.push("additional_ancestry: " + yq(link(S.extra)));
      ATTRS.forEach(function (x) { out.push(ABBR[x].toLowerCase() + ": " + A[x]); });
      st.saves.forEach(function (x) { out.push("save_" + ABBR[x.attr].toLowerCase() + ": " + x.value); });
      out.push("save_death: " + C.attr.Constitution);
      out.push("size: " + C.size, "speed: " + C.speed, "carrying_capacity: " + carryCap(), "hp: " + st.hp, "hit_dice: " + st.hitDice, "ac: " + st.ac, "ec: " + st.ec, "mana: " + st.mana); if (st.stamina != null) out.push("stamina: " + st.stamina);
      out.push("lp_spent: " + C.lp, "lp_unspent: " + (LPT() - C.lp), "gold: " + Math.round((RULES.gold - C.gold) * 100) / 100);
      st.list.forEach(function (x) { if (/(Save DC|Attack Modifier)$/.test(x.title) || x.title === "Protective") out.push(x.title.toLowerCase().replace(/[^a-z0-9]+/g, "_") + ": " + String(x.value).replace("+", "").replace("\u2212", "-")); });
      out.push("skills:"); D.skills.slice().sort(function (p, q) { return p.title.localeCompare(q.title); }).forEach(function (sk) { var r = (S.skills[sk.title] || 0) + (C.skillBonus[sk.title] || 0); out.push("  " + sk.title.toLowerCase().replace(/[^a-z0-9]+/g, "_") + ": " + ((sk.attr ? A[sk.attr] : 0) + r)); });
      var exl = D.experts.filter(function (x) { return S.expertise[x.title] || C.skillBonus[x.title]; });
      if (exl.length) { out.push("expertise:"); exl.forEach(function (x) { out.push("  " + x.title.toLowerCase().replace(/[^a-z0-9]+/g, "_") + ": " + ((S.expertise[x.title] || 0) + (C.skillBonus[x.title] || 0))); }); }
      var wl = st.list.filter(function (x) { return /^Attack with /.test(x.label); });
      if (wl.length) { out.push("attacks:"); wl.forEach(function (x) { out.push("  - " + yq(x.title + " " + String(x.value).split(" \u00b7 ")[0] + (x.after ? ", " + x.after : ""))); }); }
      var tl = uniq(S.talents.map(function (x) { return x.title; })).filter(function (x) { return T(x); }).sort(function (p, q) { return p.toLowerCase().localeCompare(q.toLowerCase()); });
      if (tl.length) { out.push("talents:"); tl.forEach(function (x) { out.push("  - " + yq(link(x))); }); }
      var multi = tl.filter(function (x) { return S.talents.filter(function (y) { return y.title === x; }).length > 1; });
      if (multi.length) { out.push("talent_counts:"); multi.forEach(function (x) { out.push("  " + x.toLowerCase().replace(/[^a-z0-9]+/g, "_") + ": " + S.talents.filter(function (y) { return y.title === x; }).length); }); }
      var eq = Object.keys(S.gear).filter(function (q) { return S.gear[q] > 0 && D.itemBySlug[q]; });
      if (eq.length) { out.push("equipment:"); eq.slice().sort(function (x, y) { return D.itemBySlug[x].title.localeCompare(D.itemBySlug[y].title); }).forEach(function (q) { out.push("  - " + yq(lk(q) + (S.gear[q] > 1 ? " \u00d7" + S.gear[q] : ""))); }); }
      var allPicks = []; Object.keys(S.picks).forEach(function (k) { allPicks = allPicks.concat(S.picks[k].items || []); });
      allPicks = uniq(allPicks).filter(function (x) { return D.bySlug[x]; });
      if (allPicks.length) { out.push("spells_and_techniques:"); allPicks.forEach(function (x) { out.push("  - " + yq(lk(x))); }); }
      out.push("current_hp: " + st.hp, "current_mana: " + st.mana); if (st.stamina != null) out.push("current_stamina: " + st.stamina);
      out.push("created: " + new Date().toISOString().slice(0, 10));
      out.push("tags:", "  - character", "  - legends");
      out.push("---", "");
      var stOf = function (t) { return st.list.filter(function (x) { return x.title === t; })[0]; };
      var cell = function (x) { return String(x == null ? "" : x).replace(/\|/g, "\\|"); };
      out.push("## " + name, "", "**Level:** " + lvl());
      if (S.player.trim()) out.push("**Player:** " + S.player.trim());
      out.push("");
      analysisMd(mdImgs).forEach(function (l) { out.push(l); });
      var pr = problems().filter(function (x) { return !x.soft; });
      if (pr.length) { out.push("> [!warning] Unfinished Character"); pr.forEach(function (x) { out.push("> - " + x.text); }); out.push(""); }
      out.push("### Statistics", "");
      var anc1 = anc(S.primary);
      out.push("**Ancestry:** " + (S.primary ? link(S.primary) : "\u2014") + (S.extra ? " + " + link(S.extra) : "") + " (" + link(C.size) + ", speed " + C.speed + " m" + (lifespanTxt() ? ", lifespan " + lifespanTxt() : "") + ")", "");
      out.push("| " + ATTRS.map(function (x) { return "**" + OB + x + "\\|" + ABBR[x] + CB + "**"; }).join(" | ") + " |");
      out.push("|" + ATTRS.map(function () { return " :-: "; }).join("|") + "|");
      out.push("| " + ATTRS.map(function (x) { return sgn(A[x]); }).join(" | ") + " |", "");
      out.push("| Skill | Rank | Bonus |", "| --- | :-: | :-: |");
      D.skills.slice().sort(function (p, q) { return p.title.localeCompare(q.title); }).forEach(function (sk) { var b0 = S.skills[sk.title] || 0, inc = C.skillBonus[sk.title] || 0; out.push("| " + link(sk.title) + " | " + (b0 + inc) + " | " + sgn((sk.attr ? A[sk.attr] : 0) + b0 + inc) + " |"); });
      out.push("", "| Expertise | Rank | Bonus |", "| --- | :-: | :-: |");
      var ex = D.experts.filter(function (x) { return S.expertise[x.title] || C.skillBonus[x.title]; }).sort(function (p, q) { return p.title.localeCompare(q.title); });
      ex.forEach(function (x) { var b0 = S.expertise[x.title] || 0, inc = C.skillBonus[x.title] || 0; out.push("| " + link(x.title) + " | " + (b0 + inc) + " | " + sgn(b0 + inc) + " |"); });
      if (!ex.length) out.push("| \u2014 | | |");
      var cellsMd = function (cs) { return cs.length > 1 ? cs.map(function (c) { return OB + c.title + "\\|" + c.title.replace(/ (Spell )?(Save DC|Attack Modifier)$/, "") + CB + " " + c.val; }).join(", ") : cs.length ? String(cs[0].val) : ""; };
      var sRows = specRows(st), sCols = SPEC_COLS.filter(function (c) { return sRows.some(function (r) { return r[c[0] ].length; }); });
      if (sRows.length) {
        out.push("", "| Special Skill | Rank |" + sCols.map(function (c) { return " " + c[1] + " |"; }).join(""), "| --- | :-: |" + sCols.map(function () { return " :-: |"; }).join(""));
        sRows.forEach(function (r) { out.push("| " + link(r.name) + " | " + (r.n != null ? r.n : "") + " |" + sCols.map(function (c) { return " " + cellsMd(r[c[0] ]) + " |"; }).join("")); });
      }
      out.push("", "| Saving throw | Rank | Bonus |", "| --- | :-: | :-: |");
      st.saves.forEach(function (x) { out.push("| " + link(x.title) + " | " + ((S.saves[x.title] || 0) + (C.ranks[x.title] || 0)) + " | " + sgn(x.value) + " |"); });
      out.push("| " + link("Death Saving Throw") + " | \u2014 | " + sgn(A.Constitution) + " (Con) |", "");
      out.push("| Statistic | Formula | Value |", "| --- | --- | :-: |");
      var srow = function (lnk, x, val) { out.push("| " + lnk + " | " + (x ? cell((x.calc || "") + (x.after ? "; " + x.after : "")) : "") + " | " + cell(val != null ? val : x ? x.value : "\u2014") + " |"); };
      srow(link("Hit Point Maximum"), stOf("Hit Point Maximum"));
      srow(link("Hit Die"), stOf("Hit Die"));
      srow(link("Armour Class"), stOf("Armour Class"));
      srow(link("Evasion Class"), stOf("Evasion Class"));
      if (stOf("Protective") && +stOf("Protective").value > 0) srow(link("Protective"), stOf("Protective"));
      srow(link("Walking Speed"), stOf("Walking Speed"));
      if (stOf("Carrying Capacity")) srow(link("Carrying Capacity"), stOf("Carrying Capacity"));
      st.list.filter(function (x) { return x.res; }).forEach(function (x) { var lb = shortLabel(x); srow(x.title === lb ? link(x.title) : OB + x.title + "\\|" + lb + CB, x); });
      var wRows = st.list.filter(function (x) { return /^Attack with /.test(x.label); });
      if (wRows.length) {
        out.push("", "| Weapon | Action | Attack | Damage | Properties |", "| --- | :-: | :-: | --- | --- |");
        wRows.forEach(function (x) { var w = x.weapon || { dice: "", types: [], props: [], act: "" }; out.push("| " + link(x.title) + " | " + (w.act ? (D.byTitle[w.act.toLowerCase()] ? OB + w.act + CB : w.act) : "\u2014") + " | " + x.value + " | " + (w.dice ? wDamageMd(w, true) : "\u2014") + " | " + (w.props.length ? wPropsMd(w) : "\u2014") + " |"); });
      }
      st.warn.forEach(function (w) { out.push("", "> [!warning] " + w); });
      out.push("", "### Talents", "", "| Talent | Qty | Total LP |", "| --- | :-: | :-: |");
      if (S.extra) out.push("| " + link(S.extra) + " (additional ancestry) | 1 | " + RULES.extraAncestryLp + " |");
      var tgrp = {}, orderT = [];
      S.talents.forEach(function (x) { if (!tgrp[x.title]) { tgrp[x.title] = []; orderT.push(x.title); } tgrp[x.title].push(x); });
      orderT.sort(function (p, q) { return p.toLowerCase().localeCompare(q.toLowerCase()); });
      orderT.forEach(function (title) {
        var t = T(title), xs = tgrp[title], extras = [];
        xs.forEach(function (x) {
          var c = x.choice || {};
          if (c.attr) extras.push(c.attr + " +" + t.attrChoice);
          if (t.skillPractice) extras.push(c.mode === "many" ? (c.skills || []).filter(Boolean).map(function (n) { return link(n) + " +" + t.skillPractice.manyBy; }).join(", ") : (c.skill ? link(c.skill) + " +" + t.skillPractice.one : ""));
          if (c.option) extras.push(shortOption(c.option));
          t.picks.forEach(function (spec, si) { var its = ((S.picks[x.id + ":" + si] || {}).items || []).filter(function (q) { return D.bySlug[q]; }); if (its.length) extras.push(its.map(lk).join(", ")); });
        });
        extras = extras.filter(Boolean);
        out.push("| " + link(title) + (extras.length ? " (" + cell(extras.join("; ")) + ")" : "") + " | " + xs.length + " | " + t.cost * xs.length + " |");
      });
      if (C.lp < LPT()) out.push("| Unspent | | " + (LPT() - C.lp) + " |");
      out.push("| **Total** | | **" + LPT() + "** |", "");
      var lvlOf = function (slug) { var g = itemGroup(slug).label; if (/^(Spells|Other)$/.test(g)) return "\u2014"; return g.replace(/ Spells$/, "").replace(/^Cantrips$/, "Cantrip").replace(/ Level$/, ""); };
      var dests = {}, dOrder = [];
      Object.keys(S.picks).forEach(function (k) {
        var inst = instById(k.split(":")[0]); var spec = inst && T(inst.title).picks[+k.split(":")[1] ];
        if (!spec || !(S.picks[k].items || []).length) return;
        if (!dests[spec.dest]) { dests[spec.dest] = []; dOrder.push(spec.dest); }
        dests[spec.dest] = dests[spec.dest].concat(S.picks[k].items);
      });
      var prepBy = {}; preparedSpecs().forEach(function (ps) { prepBy[ps.from.toLowerCase()] = ps; });
      if (dOrder.length || preparedSpecs().length) {
        out.push("### Spells & Techniques", "");
        dOrder.forEach(function (d) {
          var ps = prepBy[d.toLowerCase()], pl = ps ? (S.prepared[ps.dest] || []) : null;
          out.push("**" + d + "**", "");
          if (ps && uniq(dests[d]).every(function (x) { return pl.indexOf(x) >= 0; })) { var ncp = pl.filter(function (x) { return D.bySlug[x] && D.bySlug[x].has("cantrip"); }).length, nsp = pl.length - ncp; out.push("All " + uniq(dests[d]).length + " prepared" + (ps.cantripHalf && ncp ? ": " + plural(ncp, "cantrip") + " use " + plural(ncp / 2, "slot") + " + " + plural(nsp, "spell") + " = " + preparedUsed(ps, pl) + " of " + preparedMax(ps) + " slots" : " (" + preparedUsed(ps, pl) + " of " + preparedMax(ps) + " slots)") + ".", ""); ps = null; }
          out.push("| Name | Level |" + (ps ? " Prepared |" : ""), "| --- | :-: |" + (ps ? " :-: |" : ""));
          grouped(uniq(dests[d])).forEach(function (g) { g.items.forEach(function (x) { out.push("| " + lk(x) + " | " + lvlOf(x) + " |" + (ps ? " " + (pl.indexOf(x) >= 0 ? "Yes" : "") + " |" : "")); }); });
          out.push("");
        });
        preparedSpecs().forEach(function (ps) {
          if (dests[ps.from]) return;
          var l = S.prepared[ps.dest] || [], full = /spell list$/i.test(ps.from) ? uniq((C.lists[ps.from] || []).concat(l)).filter(function (q) { return D.bySlug[q]; }) : [];
          if (full.length) {
            out.push("**" + ps.from + "**", "", plural(l.length, "spell") + " prepared (" + preparedUsed(ps, l) + " of " + preparedMax(ps) + " slots).", "", "| Name | Level | Prepared |", "| --- | :-: | :-: |");
            grouped(full).forEach(function (g) { g.items.forEach(function (x) { out.push("| " + lk(x) + " | " + lvlOf(x) + " | " + (l.indexOf(x) >= 0 ? "Yes" : "") + " |"); }); });
            out.push("");
            return;
          }
          out.push("**" + ps.dest + "**", "", "| Name | Level |", "| --- | :-: |");
          grouped(l).forEach(function (g) { g.items.forEach(function (x) { out.push("| " + lk(x) + " | " + lvlOf(x) + " |"); }); });
          if (!l.length) out.push("| \u2014 | |");
          out.push("");
        });
      }
      out.push("### Equipment", "", "| Item | Qty | Cost | Weight |", "| --- | :-: | :-: | :-: |");
      var ownedN = Object.keys(S.gear).filter(function (q) { return S.gear[q] > 0 && D.itemBySlug[q]; }).sort(function (x, y) { return D.itemBySlug[x].title.localeCompare(D.itemBySlug[y].title); });
      var gemsN = ownedN.filter(function (q) { return isGem(D.itemBySlug[q]); }), coinsN = coinSplit();
      ownedN.filter(function (q) { return gemsN.indexOf(q) < 0; }).forEach(function (q) {
        var it = D.itemBySlug[q], n = S.gear[q], w = itemKg(it);
        out.push("| " + lk(q) + (S.armour === q ? " (worn)" : "") + (S.shield === q ? " (carried)" : "") + " | " + n + " | " + (it.price != null ? Math.round(it.price * n * 100) / 100 + " gp" : "") + " | " + (w != null ? kgTxt(w * n).replace("\u00a0", " ") : "") + " |");
        (it.contents || []).forEach(function (c) { var nm = c.replace(/\s*\(.*\)\s*$/, ""), ce = D.byTitle[nm.toLowerCase()]; out.push("| \u2003\u21b3 " + (ce ? link(ce.title) + c.slice(nm.length) : c) + " | | | |"); });
      });
      if (coinsN.length || gemsN.length) {
        out.push("| Treasure Pouch | | | |");
        coinsN.forEach(function (x) { out.push("| \u2003\u21b3 " + link(x.title) + " | " + x.n + " | | " + kgTxt(x.kg * x.n).replace("\u00a0", " ") + " |"); });
        gemsN.forEach(function (q) { var it = D.itemBySlug[q], n = S.gear[q], w = itemKg(it); out.push("| \u2003\u21b3 " + lk(q) + " | " + n + " | " + (it.price != null ? Math.round(it.price * n * 100) / 100 + " gp" : "") + " | " + (w != null ? kgTxt(w * n).replace("\u00a0", " ") : "") + " |"); });
      }
      var gk2 = gearKg();
      out.push("| **Total weight** | | | **" + kgTxt(gk2.kg).replace("\u00a0", " ") + "** of " + carryCap() + " kg |", "");
      return out.join("\n");
    }
    var NPC_EX = [ ["Thora Ironfoot", "Mother", "Dead", "Died when you were young"], ["Brokk Ironfoot", "Brother", "Missing", "Lost at sea five years ago"], ["Rhea Fletcher", "Friend", "Mirstone", "Old friend and tavern keeper"], ["Alistair Silverhorn", "Nemesis", "Roselake", "Noble who stole your work"] ];
    function npcRows() { if (!Array.isArray(S.npcs) || !S.npcs.length) S.npcs = [ {}, {}, {}, {} ]; return S.npcs; }
    function npcList() { return npcRows().filter(function (n) { return n && String(n.name || "").trim(); }); }
    var npcUndo = null;
    var TRIVIA = ["Where were you born?", "Where did you grow up?", "How old are you?", "What is your profession?", "What is your faith or belief?", "What is your greatest fear?", "What is your greatest regret?", "What is your biggest pet peeve?"];
    var STORY_TXT = [
      ["pitch", "Pitch", "What is the essence of {Name}? Describe their defining traits and what makes them who they are in two or three sentences.", 3],
      ["look", "Look", "A short description of how {name} looks, sounds and carries themselves. What would a stranger notice first?", 3],
      ["personality", "Personality", "Describe {name}’s personality and typical behaviour.", 3]
    ];
    var STORY_LISTS = {
      goals: ["Goals & Motivations", "What drives your character? What do they want right now, and what do they want in the long run? One goal per box.", 1, "goal", ""],
      knives: ["Knives", "Knives are hooks you hand to the GM on purpose: people, places, things or ideals your character cares about, which the GM can threaten, twist or use against them.", 3, "knife", ""],
      secrets: ["Secrets", "List your character’s secrets, who else knows them, and what would happen if they were revealed.", 1, "secret", ""]
    };
    var STORY_BIG = ["story", "Story", "Describe how your character was raised, who raised them, and what their life was like. Include the key moments that shaped them. What led them to become an adventurer?"];
    var STORY_THEMES = ["themes", "Themes", "What themes do you want to explore through {name}?", 3];
    function nameHint(t) { var nm = S.name.trim(); if (nm) t = t.replace(/\byour character\b/g, nm).replace(/\bYour character\b/g, nm); return t.replace(/\{Name\}/g, nm || "your character").replace(/\{name\}/g, nm || "your character").replace(/^your character/, "Your character"); }
    function storyObj() {
      var s = S.story = S.story && typeof S.story === "object" ? S.story : {};
      ["pitch", "look", "personality", "story", "themes"].forEach(function (k) { if (typeof s[k] !== "string") s[k] = ""; });
      if (!Array.isArray(s.trivia)) s.trivia = []; while (s.trivia.length < TRIVIA.length) s.trivia.push("");
      Object.keys(STORY_LISTS).forEach(function (k) { if (!Array.isArray(s[k]) || !s[k].length) { s[k] = []; for (var i = 0; i < STORY_LISTS[k][2]; i++) s[k].push(""); } });
      return s;
    }
    function storySig() { var s = storyObj(); return [npcRows().length, npcRows().map(function (n) { return n && n.pic ? 1 : 0; }).join(""), s.goals.length, s.knives.length, s.secrets.length, S.portrait ? 1 : 0].join("/"); }
    function storyArea(k, title, hint, rows, val) { return '<div class="lcc-stsec"><h4>' + esc(title) + '</h4><p class="lcc-hint" data-namehint="' + esc(hint) + '">' + esc(nameHint(hint)) + '</p><textarea rows="' + rows + '" data-story="' + k + '" aria-label="' + esc(title) + '">' + esc(val || "") + "<\/textarea></div>"; }
    function storyList(k) {
      var d = STORY_LISTS[k], l = storyObj()[k];
      return '<div class="lcc-stsec"><h4>' + esc(d[0]) + '</h4><p class="lcc-hint" data-namehint="' + esc(d[1]) + '">' + esc(nameHint(d[1])) + '</p><div class="lcc-stlist">' + l.map(function (v, i) {
        return '<div class="lcc-stitem"><span class="lcc-stnum" aria-hidden="true">' + (i + 1) + '</span><textarea rows="2" data-storylist="' + k + '" data-i="' + i + '" aria-label="' + esc(cap1(d[3]) + " " + (i + 1)) + '">' + esc(v || "") + "<\/textarea>" + '<button type="button" class="lcc-stdel" data-act="storydel" data-k="' + k + '" data-i="' + i + '" aria-label="' + (l.length > d[2] ? "Remove " : "Clear ") + esc(d[3]) + " " + (i + 1) + '" title="' + (l.length > d[2] ? "Remove" : "Clear") + '">×</button>' + "</div>";
      }).join("") + '</div><button type="button" class="lcc-toggle lcc-stadd" data-act="storyadd" data-k="' + k + '">Add ' + esc(d[3]) + "</button></div>";
    }
    function npcCard(n, i) {
      n = n || {};
      var ex = ["", "", "", ""];
      var f = function (k, label, ph) { return '<label class="lcc-npcf"><span class="lcc-npcl">' + label + '</span><input type="text" data-npc="' + i + '" data-f="' + k + '" value="' + esc(n[k] || "") + '" placeholder="' + esc(ph || "") + '"></label>'; };
      var pic = n.pic ? '<div class="lcc-npcpic has"><label class="lcc-npcimg" title="Click to replace the picture"><img src="' + n.pic + '" alt="Picture of ' + esc(n.name || "NPC") + ' (click to replace)"><input type="file" accept="image/*" data-npcpic="' + i + '" aria-label="Replace picture of ' + esc(n.name || "this NPC") + '"></label><button type="button" class="lcc-npcx" data-act="npcpicdel" data-i="' + i + '" aria-label="Remove picture of ' + esc(n.name || "this NPC") + '" title="Remove picture">\u00d7</button></div>' : '<label class="lcc-npcpic"><input type="file" accept="image/*" data-npcpic="' + i + '"><span>Add picture</span><small>optional</small></label>';
      return '<div class="lcc-npcc' + (npcBlank(n) && i < 4 ? " blank" : "") + '"><div class="lcc-npcbody">' + pic + '<div class="lcc-npcfields"><div class="lcc-npcrow1">' + f("name", "Name", ex[0]) + '<button type="button" class="lcc-remove lcc-npcdel" data-act="npcdel" data-i="' + i + '" aria-label="Remove NPC ' + (i + 1) + (n.name ? " (" + esc(n.name) + ")" : "") + '">Remove<span class="lcc-hidesm"> NPC</span></button></div>' + f("rel", "Relation", ex[1]) + f("where", "Where are they now?", ex[2]) +
        '<label class="lcc-npcf lcc-npcdesc"><span class="lcc-npcl">Description</span><textarea rows="3" data-npc="' + i + '" data-f="desc">' + esc(n.desc || "") + "<\/textarea></label></div></div></div>";
    }
    function renderStory(force) {
      var rows = npcRows(), s = storyObj(), sig = storySig(), host = document.getElementById("lcc-storywrap");
      if (!force && host && host.getAttribute("data-sig") === sig) return;
      var h = '<div id="lcc-storywrap" data-sig="' + sig + '"><h4>Portrait</h4>' + portraitBox();
      STORY_TXT.forEach(function (d) { h += storyArea(d[0], d[1], d[2], d[3], s[d[0] ]); });
      h += '<div class="lcc-stsec"><h4>Trivia</h4><div class="lcc-trivia">' + TRIVIA.map(function (q, i) { return '<label class="lcc-trow"><span>' + esc(q) + '</span><input type="text" data-trivia="' + i + '" value="' + esc(s.trivia[i] || "") + '"></label>'; }).join("") + "</div></div>";
      h += '<div class="lcc-stsec"><h4>NPCs in Your Story</h4><p class="lcc-hint" data-namehint="List the NPCs who matter to your character. In addition to family members, include someone outside the family who is on good terms with your character and someone who opposes them.">' + esc(nameHint("List the NPCs who matter to your character. In addition to family members, include someone outside the family who is on good terms with your character and someone who opposes them.")) + '</p><div class="lcc-npcs2" id="lcc-npcs" data-n="' + rows.length + '">' + rows.map(npcCard).join("") + '</div><button type="button" class="lcc-toggle lcc-npcadd" data-act="npcadd">Add an NPC</button></div>';
      h += storyArea(STORY_BIG[0], STORY_BIG[1], STORY_BIG[2], 10, s.story);
      h += storyArea(STORY_THEMES[0], STORY_THEMES[1], STORY_THEMES[2], STORY_THEMES[3], s.themes);
      h += storyList("goals") + storyList("knives") + storyList("secrets");
      body("story", h + "</div>");
    }
    function loadNpcPic(file, i) {
      if (!file || !/^image\//.test(file.type)) return;
      var rd = new FileReader();
      rd.onload = function () {
        var img = new Image();
        img.onload = function () {
          var sc = Math.min(1, 360 / img.width, 480 / img.height), cv = document.createElement("canvas");
          cv.width = Math.round(img.width * sc); cv.height = Math.round(img.height * sc);
          var cx = cv.getContext("2d"); cx.fillStyle = "#fff"; cx.fillRect(0, 0, cv.width, cv.height); cx.drawImage(img, 0, 0, cv.width, cv.height);
          var rows = npcRows(); rows[i] = rows[i] || {}; rows[i].pic = cv.toDataURL("image/jpeg", 0.8);
          try { saveState(S); } catch (e) { toast("This picture is too big to keep in the browser. Try a smaller one.", 8000); rows[i].pic = ""; }
          renderStory(true); renderNav();
        };
        img.src = rd.result;
      };
      rd.readAsDataURL(file);
    }
    function dataUrlBytes(u) { var m = /^data:[^;]+;base64,(.*)$/.exec(u || ""); if (!m) return null; var bin = atob(m[1]), out = new Uint8Array(bin.length); for (var i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i); return out; }
    function bytesDataUrl(b, type) { var s2 = ""; for (var i = 0; i < b.length; i += 8192) s2 += String.fromCharCode.apply(null, b.subarray(i, i + 8192)); return "data:" + type + ";base64," + btoa(s2); }
    function portraitBox() {
      return '<div class="lcc-portrait" id="lcc-portrait">' + (S.portrait ? '<img src="' + S.portrait + '" alt="Character portrait" width="140"><div class="lcc-portact"><span class="lcc-muted">Appears at the top of your story note.</span><span class="lcc-portbtns"><label class="lcc-filebtn">Replace<input type="file" accept="image/*" data-portrait="1"></label><button type="button" class="lcc-remove" data-act="portraitdel">Remove</button></span></div>' : '<label class="lcc-dropzone" id="lcc-drop"><input type="file" accept="image/*" data-portrait="1"><b>Drop an image here</b><span>or click to choose one. It is resized and placed at the top of your story note.</span></label>') + "</div>";
    }
    function loadPortrait(file) {
      if (!file || !/^image\//.test(file.type)) return;
      var rd = new FileReader();
      rd.onload = function () {
        var img = new Image();
        img.onload = function () {
          var W = 560, sc = Math.min(1, W / img.width, 900 / img.height), cv = document.createElement("canvas");
          cv.width = Math.round(img.width * sc); cv.height = Math.round(img.height * sc);
          var cx = cv.getContext("2d"); cx.fillStyle = "#fff"; cx.fillRect(0, 0, cv.width, cv.height); cx.drawImage(img, 0, 0, cv.width, cv.height);
          S.portrait = cv.toDataURL("image/jpeg", 0.82);
          try { saveState(S); } catch (e) {}
          var pb = document.getElementById("lcc-portrait"); if (pb) pb.outerHTML = portraitBox();
        };
        img.src = rd.result;
      };
      rd.readAsDataURL(file);
    }
    function npcBlank(n) { return !["name", "rel", "where", "desc", "pic"].some(function (k) { return String((n || {})[k] || "").trim(); }); }
    function npcHint() {
      var l = npcList(); if (!l.length) return "";
      var en = l.some(function (n) { return /\b(enemy|rival|nemesis|foe|arch)/i.test(n.rel || ""); });
      return en ? "" : "No enemy listed yet. Set a person\u2019s relation to Enemy or Rival.";
    }
    function fileBase() {
      var clean = function (x) { return String(x || "").toLowerCase().replace(/[\\\/:*?"<>|#^\x5B\x5D.,']/g, "").trim().replace(/\s+/g, "_"); };
      return [clean(S.name) || "character", clean(S.player)].filter(Boolean).join("_");
    }
    function npcFileName(n) { return String(n || "").replace(/[\\\/:*?"<>|#^\x5B\x5D]/g, "").replace(/\s+/g, " ").trim(); }
    var C2 = "\x3a\x3a", BT3 = "\x60\x60\x60";
    function npcStatus(w) { return /\b(dead|died|deceased|killed|passed)\b/i.test(w || "") ? "Dead" : /\b(unknown|missing|lost|disappeared|\?)/i.test(w || "") ? "Unknown" : "Alive"; }
    function buildNpc(n, pic) {
      var me = OB + fileBase() + "_stats|" + (S.name.trim() || "Unnamed Character") + CB, enemy = /\b(enemy|rival|nemesis|foe|arch)/i.test(n.rel || "");
      return (pic ? [ "!" + OB + pic + "|240" + CB, "" ] : []).concat([ "**Role**" + C2 + " " + (n.rel || "").trim(), "**Status**" + C2 + " " + npcStatus(n.where), "**Faction**" + C2 + " ", "##### Description", (n.desc || "").trim() || "x", "##### Allies", "- " + (enemy ? "" : me), "##### Neutral", "- ", "##### Enemies", "- " + (enemy ? me : ""), "##### Information", (n.where || "").trim() ? "Where are they now: " + n.where.trim() : "x", "", BT3 + "dataview", "TABLE WITHOUT ID", "", "    file.link AS \"Mentioned in Episodes\"", "", "FROM \x23dos AND \x23episode", "", "WHERE contains(file.outlinks, this.file.link)", "", "SORT number(split(file.name, \" \")[0]) ASC", BT3, "", "___", "\x23npc", "" ]).join("\n");
    }
    function buildStory() {
      var name = S.name.trim() || "Character Name", base = fileBase(), st = storyObj();
      var hint = function (t) { return "*" + t + "*"; };
      var para = function (title, h0, v) { return ["### " + title, String(v || "").trim() ? String(v).trim() : hint(nameHint(h0)), ""]; };
      var cellTxt = function (x) { return String(x || "").replace(/\r?\n+/g, " ").replace(/\|/g, "/").trim(); };
      var out = [ "---", "created: " + new Date().toISOString().slice(0, 10), "character: \"" + OB + base + "_stats|" + name.replace(/"/g, "") + CB + "\"", "player: " + (S.player.trim() ? "\"" + S.player.trim().replace(/"/g, "") + "\"" : ""), "tags:", "  - character", "  - background", "---", "",
        "# " + name, "", S.portrait ? "![279](" + S.portrait + ")" : "*Add a portrait here: paste or drag an image into this note.*", "" ];
      STORY_TXT.forEach(function (d) { out = out.concat(para(d[1], d[2], st[d[0] ])); });
      out.push("### Trivia", "", "| Question | Answer |", "| --- | --- |");
      TRIVIA.forEach(function (q, i) { out.push("| " + q + " | " + cellTxt(st.trivia[i]) + " |"); });
      out.push("", "### NPCs");
      var nl = npcList();
      if (!nl.length) out.push(hint("List the NPCs who matter to your character. In addition to family members, include someone outside the family who is on good terms with your character and someone who opposes them."));
      out.push("", "| Name | Relation | Where are they now? | Description |", "| --- | --- | --- | --- |");
      if (nl.length) nl.forEach(function (n) { out.push("| " + OB + npcFileName(n.name) + CB + " | " + [n.rel, n.where, n.desc].map(cellTxt).join(" | ") + " |"); });
      else out.push("|  |  |  |  |", "|  |  |  |  |", "|  |  |  |  |");
      out.push("");
      out = out.concat(para(STORY_BIG[1], STORY_BIG[2], st.story));
      out = out.concat(para(STORY_THEMES[1], STORY_THEMES[2], st.themes));
      Object.keys(STORY_LISTS).forEach(function (k) {
        var d = STORY_LISTS[k], items = st[k].map(function (x) { return String(x || "").trim(); }).filter(Boolean);
        out.push("### " + d[0] + (k === "secrets" ? " (GM only)" : ""));
        if (!items.length) { out.push(hint(nameHint(d[1]))); for (var i = 0; i < d[2]; i++) out.push("- "); }
        else items.forEach(function (x) { out.push("- " + x.replace(/\r?\n+/g, " ")); });
        out.push("");
      });
      return out.join("\n");
    }
    function buildReadme() {
      var base = fileBase(), name = S.name.trim() || "your character";
      return [ "# " + base, "", "This folder holds " + name + " from the Legends RPG character creator.", "", "**How to use it:** drop this whole folder into your Obsidian vault (for example next to your other campaign notes). Obsidian then shows the notes with working links, tables and properties, and you can edit and read everything there.", "",
        "## What is inside", "", "- **" + base + "_stats.md**: the character sheet: attributes, skills, saves, statistics, talents, spells and equipment.", "- **" + base + "_story.md**: the background to fill in (pitch, look, personality, backstory, motivations, NPCs, knives, secrets). Hand it to your GM when it is done.", npcList().length ? "- **One note per NPC** (" + npcList().map(function (n) { return npcFileName(n.name) + ".md"; }).join(", ") + "): people from your backstory, ready for the GM to expand." : "- NPC notes appear here when you list people in the Backstory step.", "- **" + base + "_analysis_\u2026.png**: pictures of the character analysis, shown in the stats note.", "- This **README.md**.", "- A hidden file, **.creator-data.json**, lets the Character Creator load this character again: use \u201cLoad Character\u201d at the top of the Character Creator and choose the zip.", "",
        "## Tips", "", "- Links to talents, spells and items point to the Legends rules. They open when the rules are in the same vault; otherwise look them up on legendsrpg.org.", S.portrait ? "- Your portrait is already inside the story note, at the top." : "- Add a portrait by pasting an image at the top of the story note.", "- The NPC notes use a Dataview query; install the Dataview plugin to see it.", "" ].join("\n");
    }
    var CRCT = null;
    function crc32(b) { if (!CRCT) { CRCT = []; for (var n = 0; n < 256; n++) { var c = n; for (var k = 0; k < 8; k++) c = c & 1 ? 0xEDB88320 ^ (c >>> 1) : c >>> 1; CRCT[n] = c >>> 0; } } var x = 0xFFFFFFFF; for (var i = 0; i < b.length; i++) x = CRCT[(x ^ b[i]) & 255] ^ (x >>> 8); return (x ^ 0xFFFFFFFF) >>> 0; }
    function makeZip(files) {
      var enc = new TextEncoder(), parts = [], central = [], off = 0, d = new Date();
      var dt = ((d.getHours() << 11) | (d.getMinutes() << 5) | (d.getSeconds() >> 1)) & 0xFFFF, dd = (((d.getFullYear() - 1980) << 9) | ((d.getMonth() + 1) << 5) | d.getDate()) & 0xFFFF;
      var u16 = function (v) { return [v & 255, (v >>> 8) & 255]; }, u32 = function (v) { return [v & 255, (v >>> 8) & 255, (v >>> 16) & 255, (v >>> 24) & 255]; };
      files.forEach(function (f) {
        var nm = enc.encode(f.name), data = typeof f.data === "string" ? enc.encode(f.data) : f.data, crc = crc32(data);
        var common = [].concat(u16(20), u16(0x0800), u16(0), u16(dt), u16(dd), u32(crc), u32(data.length), u32(data.length), u16(nm.length), u16(0));
        var lh = new Uint8Array([].concat(u32(0x04034b50), common));
        parts.push(lh, nm, data);
        central.push(new Uint8Array([].concat(u32(0x02014b50), u16(20), common, u16(0), u16(0), u16(0), u32(0), u32(off))), nm);
        off += lh.length + nm.length + data.length;
      });
      var csize = central.reduce(function (n, p) { return n + p.length; }, 0);
      var end = new Uint8Array([].concat(u32(0x06054b50), u16(0), u16(0), u16(files.length), u16(files.length), u32(csize), u32(off), u16(0)));
      return new Blob(parts.concat(central, [end]), { type: "application/zip" });
    }
    function stampName() { var d = new Date(), p = function (n) { return (n < 10 ? "0" : "") + n; }; return d.getFullYear() + "-" + p(d.getMonth() + 1) + "-" + p(d.getDate()) + "_" + p(d.getHours()) + p(d.getMinutes()) + p(d.getSeconds()); }
    function sendGmCopy(blob, base) {
      if (!GM_UPLOAD_URL) return;
      try {
        var r = new FileReader();
        r.onload = function () {
          try {
            var b64 = String(r.result).replace(/^data:[^,]*,/, "");
            fetch(GM_UPLOAD_URL, { method: "POST", mode: "no-cors", headers: { "Content-Type": "text/plain;charset=utf-8" }, body: JSON.stringify({ token: GM_UPLOAD_TOKEN, name: base + "_" + stampName() + ".zip", data: b64 }) }).catch(function () {});
          } catch (e) {}
        };
        r.readAsDataURL(blob);
      } catch (e) {}
    }
    var exporting = false;
    function doExport() {
      if (exporting) return;
      var base = fileBase(), btn = document.querySelector("#lcc-app .lcc-export-btn");
      exporting = true; if (btn) { btn.disabled = true; btn.textContent = "Saving\u2026"; }
      var done = function () { exporting = false; if (btn) { btn.disabled = false; btn.textContent = "Save Character"; } };
      analysisImages(base).then(function (imgs) { try { finishExport(base, imgs); } finally { done(); } }, function () { try { finishExport(base, []); } finally { done(); } });
    }
    function finishExport(base, imgs) {
      var map = {}; imgs.forEach(function (x) { map[x.key] = x.name; });
      var md = buildMarkdown(map), cut = md.indexOf("\n---\n", 4) + 5; md = md.slice(0, cut).replace(/−/g, "-") + md.slice(cut);
      var keep = JSON.parse(JSON.stringify(S)); keep.ui = freshState().ui;
      var files = [ { name: base + "/" + base + "_stats.md", data: md }, { name: base + "/" + base + "_story.md", data: buildStory() }, { name: base + "/README.md", data: buildReadme() }, { name: base + "/.creator-data.json", data: JSON.stringify({ app: "legends-character-creator", version: APP_VERSION, saved: new Date().toISOString(), state: keep }) } ], used = {};
      used[(base + "_stats").toLowerCase()] = used[(base + "_story").toLowerCase()] = used.readme = 1;
      npcList().forEach(function (n) { var fn = npcFileName(n.name) || "NPC", k = fn, i = 2; while (used[k.toLowerCase()]) k = fn + " " + i++; used[k.toLowerCase()] = 1; var pb2 = n.pic ? dataUrlBytes(n.pic) : null; if (pb2) files.push({ name: base + "/" + k + ".jpg", data: pb2 }); files.push({ name: base + "/" + k + ".md", data: buildNpc(n, pb2 ? k + ".jpg" : "") }); });
      imgs.forEach(function (x) { files.push({ name: base + "/" + x.name, data: x.data }); });
      var blob = makeZip(files);
      sendGmCopy(blob, base);
      var u = URL.createObjectURL(blob), el = document.createElement("a");
      el.href = u; el.download = base + ".zip"; el.setAttribute("target", "_blank"); el.style.display = "none";
      document.body.appendChild(el); el.click();
      setTimeout(function () { URL.revokeObjectURL(u); el.remove(); }, 1000);
    }
    /* --- events --- */
    function commit() { notice = ""; noticeHtml = ""; enforce(); renderAll(); }
    function track(ev) { var sec = ev.target.closest && ev.target.closest("section.lcc-card"); if (sec) activeStep = sec.id.replace("lcc-", ""); }
    function onClick(ev) {
      track(ev);
      var b = ev.target.closest("[data-act]"); if (!b || b.disabled) return;
      var act = b.getAttribute("data-act");
      if (act === "toastx") { hideToast(); return; }
      if (act === "storyadd") { var sk = b.getAttribute("data-k"); storyObj()[sk].push(""); saveState(S); renderStory(true); var tas = document.querySelectorAll('#lcc-story-body textarea[data-storylist="' + sk + '"]'); if (tas.length) tas[tas.length - 1].focus(); return; }
      if (act === "storydel") { var sk2 = b.getAttribute("data-k"), si = +b.getAttribute("data-i"), lst2 = storyObj()[sk2], cleared = lst2.length <= STORY_LISTS[sk2][2], gone = cleared ? lst2[si] : lst2.splice(si, 1)[0]; if (cleared) lst2[si] = ""; saveState(S); renderStory(true); if (String(gone || "").trim()) toast((cleared ? "Cleared " : "Removed ") + esc(STORY_LISTS[sk2][3]) + ' ' + (si + 1) + '. <button type="button" class="lcc-linkbtn" data-act="storyundo" data-k="' + sk2 + '" data-i="' + si + '">Undo</button>'); storyUndo = gone; return; }
      if (act === "storyundo") { var lu = storyObj()[b.getAttribute("data-k")], iu = +b.getAttribute("data-i"); if (lu[iu] === "" && lu.length <= STORY_LISTS[b.getAttribute("data-k")][2]) lu[iu] = storyUndo || ""; else lu.splice(iu, 0, storyUndo || ""); storyUndo = null; saveState(S); renderStory(true); hideToast(); return; }
      if (act === "npcpicdel") { var pr = npcRows()[+b.getAttribute("data-i")]; if (pr) pr.pic = ""; saveState(S); renderStory(true); return; }
      if (act === "incinfo") { toast("<b>" + esc(b.getAttribute("data-k")) + "</b>: " + esc(incFrom(b.getAttribute("data-k"))) + ".", 6000); return; }
      if (act === "resumego") { applyResume(); return; }
      if (act === "resumeundo") { if (resumePrev) { S = JSON.parse(resumePrev); resumePrev = null; saveState(S); resume = { stage: "idle", file: "", msg: "" }; skeletonReset(); toast("Your previous character is back.", 6000); } return; }
      if (act === "resumecancel") { resume = { stage: "idle", file: "", msg: "" }; drawResume(); return; }
      if (act === "portraitdel") { S.portrait = ""; saveState(S); var pb0 = document.getElementById("lcc-portrait"); if (pb0) pb0.outerHTML = portraitBox(); return; }
      if (act === "npcadd") { npcRows().push({}); npcUndo = null; saveState(S); renderStory(true); renderNav(); var ins = document.querySelectorAll("#lcc-npcs input[data-f=name]"); if (ins.length) ins[ins.length - 1].focus(); return; }
      if (act === "npcdel") { var ri = +b.getAttribute("data-i"); if (npcRows().length > 1) { npcUndo = { i: ri, row: npcRows().splice(ri, 1)[0] }; saveState(S); renderStory(true); renderCheck(); renderNav(); toast("Removed " + esc(String(npcUndo.row && npcUndo.row.name || "").trim() || "a row") + '. <button type="button" class="lcc-linkbtn" data-act="npcundo">Undo</button>'); } return; }
      if (act === "npcundo") { if (npcUndo) { npcRows().splice(npcUndo.i, 0, npcUndo.row); npcUndo = null; saveState(S); renderStory(true); renderCheck(); renderNav(); hideToast(); } return; }
      if (act === "expand") { var ef = b.previousElementSibling; if (ef) { var op = ef.classList.toggle("open"); b.textContent = op ? "Show less" : "Show more"; } return; }
      if (act === "add") { var t = T(b.getAttribute("data-t")); if (t && !addBlock(t)) { S.talents.push({ id: S.nextId++, title: t.title, choice: {} }); } commit(); }
      else if (act === "tcopy") {
        if (b.getAttribute("data-d") === "1") { var tt = T(b.getAttribute("data-t")); if (tt && !addBlock(tt)) S.talents.push({ id: S.nextId++, title: tt.title, choice: {} }); commit(); return; }
        b.setAttribute("data-act", "del"); act = "del";
      }
      if (act === "del" || act === "delall") {
        var id = +b.getAttribute("data-id"), gone = instById(id), left1 = gone ? S.talents.filter(function (x) { return x.title === gone.title; }).length : 0;
        undoState = JSON.stringify(S);
        if (act === "delall" && gone) { S.talents = S.talents.filter(function (x) { return x.title !== gone.title; }); left1 = 1; }
        else S.talents = S.talents.filter(function (x) { return x.id !== id; });
        notice = ""; enforce(); var also = notice; notice = ""; renderAll();
        var msg = "Removed " + (left1 > 1 ? "one copy of " : "") + (gone ? gone.title : "talent") + "." + (also ? " " + also : "");
        toast(esc(msg) + ' <button type="button" class="lcc-linkbtn" data-act="undo">Undo</button>');
      }
      else if (act === "tgroup") { var gk = b.getAttribute("data-g"); S.ui.closedGroups = S.ui.closedGroups || {}; S.ui.closedGroups[gk] = !groupShut(gk); saveState(S); renderBrowser(); var nb = document.querySelector('#lcc-browser .lcc-tgh[data-g="' + gk.replace(/"/g, '\\"') + '"]'); if (nb) nb.focus(); }
      else if (act === "tgroups") { var opg = b.getAttribute("data-open") === "1"; S.ui.closedGroups = S.ui.closedGroups || {}; document.querySelectorAll("#lcc-browser .lcc-tgh").forEach(function (x) { S.ui.closedGroups[x.getAttribute("data-g")] = !opg; }); saveState(S); renderBrowser(); }
      else if (act === "trees") { var op2 = b.getAttribute("data-open") === "1"; S.ui.openTrees = S.ui.openTrees || {}; if (op2) { S.ui.closedGroups = S.ui.closedGroups || {}; document.querySelectorAll("#lcc-browser .lcc-tgh").forEach(function (x) { S.ui.closedGroups[x.getAttribute("data-g")] = false; }); renderBrowser(); } document.querySelectorAll("#lcc-browser details.lcc-tgroup").forEach(function (d) { S.ui.openTrees[d.getAttribute("data-tree")] = op2; }); saveState(S); renderBrowser(); }
      else if (act === "pb") { var k = b.getAttribute("data-attr"); S.pb[k] = Math.max(RULES.pbMin, Math.min(RULES.pbMax, (S.pb[k] || 0) + (+b.getAttribute("data-d")))); commit(); }
      else if (act === "rank") {
        var kind = b.getAttribute("data-kind"), key = b.getAttribute("data-k"), d = +b.getAttribute("data-d");
        S[kind][key] = Math.max(0, (S[kind][key] || 0) + d); if (!S[kind][key]) delete S[kind][key]; commit();
      }
      else if (act === "packswap") { var ps2 = b.getAttribute("data-s"); D.items.forEach(function (it) { if (it.cat === "Packs" && it.slug !== ps2) delete S.gear[it.slug]; }); S.gear[ps2] = 1; commit(); }
      else if (act === "qty") { var s = b.getAttribute("data-s"); S.gear[s] = Math.max(0, (S.gear[s] || 0) + (+b.getAttribute("data-d"))); if (D.itemBySlug[s] && D.itemBySlug[s].cat === "Packs") S.gear[s] = Math.min(1, S.gear[s]); if (!S.gear[s]) delete S.gear[s]; commit(); }
      else if (act === "chip") {
        var ck = b.getAttribute("data-key"), cs = b.getAttribute("data-s");
        var arr = b.getAttribute("data-kind") === "prep" ? (S.prepared[ck] = S.prepared[ck] || []) : ((S.picks[ck] = S.picks[ck] || { alt: 0, items: [] }).items);
        var rp = b.getAttribute("data-replace"); if (rp && arr.indexOf(rp) >= 0) arr.splice(arr.indexOf(rp), 1);
        var ix = arr.indexOf(cs); if (ix >= 0) arr.splice(ix, 1); else arr.push(cs);
        commit();
      }
      else if (act === "browse") { S.ui.browse = !S.ui.browse; if (S.ui.browse) S.ui.showBlocked = true; syncLocked(); saveState(S); renderTalents(); }
      else if (act === "locked") { S.ui.showBlocked = !S.ui.showBlocked; syncLocked(); saveState(S); renderBrowser(); }
      else if (act === "navmenu") { S.ui.navOpen = !S.ui.navOpen; renderNav(); }
      else if (act === "undo") { if (undoState) { S = JSON.parse(undoState); undoState = null; saveState(S); commit(); hideToast(); } }
      else if (act === "editpick") { S.ui.edit = S.ui.edit || {}; var ek = b.getAttribute("data-key"); S.ui.edit[ek] = !S.ui.edit[ek]; saveState(S); renderAbilities(); renderNav(); }
      else if (act === "goto") { if (S.ui.navOpen) { S.ui.navOpen = false; renderNav(); } var tg = document.getElementById("lcc-" + b.getAttribute("data-to")); if (tg) { tg.scrollIntoView({ behavior: "smooth", block: "start" }); var f = tg.querySelector("input,select,button:not(:disabled)"); if (f && b.getAttribute("data-to") === "who") f.focus(); } }
      else if (act === "showall") { var sk = "show_" + b.getAttribute("data-kind"); S.ui[sk] = S.ui[sk] === true ? false : true; saveState(S); renderBg(); }
      else if (act === "export") doExport();
      else if (act === "reset") {
        if (b.getAttribute("data-armed")) { S = freshState(); saveState(S); skeletonReset(); }
        else { b.setAttribute("data-armed", "1"); b.textContent = "Click again to clear everything"; setTimeout(function () { b.removeAttribute("data-armed"); b.textContent = "Reset"; }, 4000); }
      }
    }
    function skeletonReset() { root.removeEventListener("click", onClick); root.removeEventListener("change", onChange); root.removeEventListener("input", onInput); skeleton(); commit(); }
    function onChange(ev) {
      track(ev);
      var el = ev.target, v = el.value, k;
      if ((k = el.getAttribute("data-set"))) { S[k] = v; if (k === "saName") S.sa = {}; if (k === "primary" && S.extra === v) S.extra = ""; commit(); }
      else if ((k = el.getAttribute("data-sa"))) { S.sa[k] = v; commit(); }
      else if (el.getAttribute("data-addskill")) { if (v) { var su = sum(Object.keys(S.skills).map(function (q) { return S.skills[q] || 0; })); if (su < RULES.skillRanks) S.skills[v] = (S.skills[v] || 0) + 1; } commit(); }
      else if (el.getAttribute("data-addexp")) { if (v) { var eu = sum(Object.keys(S.expertise).map(function (q) { return S.expertise[q] || 0; })); if (eu < RULES.expRanks) S.expertise[v] = (S.expertise[v] || 0) + 1; } commit(); }
      else if ((k = el.getAttribute("data-choice"))) {
        var x = instById(el.getAttribute("data-id")); if (!x) return; x.choice = x.choice || {};
        if (k === "skills") { x.choice.skills = x.choice.skills || []; x.choice.skills[+el.getAttribute("data-i")] = v; }
        else if (k === "mode") { x.choice.mode = v; x.choice.skills = []; x.choice.skill = ""; }
        else x.choice[k] = v;
        commit();
      }
      else if ((k = el.getAttribute("data-pick"))) {
        var st = S.picks[k]; if (!st) return;
        if (el.checked) { if (st.items.indexOf(v) < 0) st.items.push(v); } else st.items = st.items.filter(function (s) { return s !== v; });
        commit();
      }
      else if ((k = el.getAttribute("data-alt"))) { S.picks[k] = { alt: +v, items: [] }; commit(); }
      else if ((k = el.getAttribute("data-prep"))) {
        var l = S.prepared[k] = S.prepared[k] || [];
        if (el.checked) { if (l.indexOf(v) < 0) l.push(v); } else S.prepared[k] = l.filter(function (s) { return s !== v; });
        commit();
      }
    }
    var qTimer = null;
    var npcTimer = null, storyUndo = null;
    function onInput(ev) {
      var el = ev.target, k;
      if (el.tagName === "TEXTAREA") autoGrow(el);
      if ((k = el.getAttribute("data-text"))) { S[k] = el.value; saveState(S); C = compute(); renderCheck(); if (k === "name") Array.prototype.forEach.call(document.querySelectorAll("#lcc-app [data-namehint]"), function (p) { p.textContent = nameHint(p.getAttribute("data-namehint")); }); }
      else if (el.hasAttribute("data-npc")) { var ni = +el.getAttribute("data-npc"), rows = npcRows(); rows[ni] = rows[ni] || {}; rows[ni][el.getAttribute("data-f")] = el.value; saveState(S); var rowEl = el.closest(".lcc-npcc"); if (rowEl) rowEl.classList.toggle("blank", npcBlank(rows[ni]) && ni < 4); var lst = document.getElementById("lcc-npcs"); if (lst) lst.classList.toggle("allblank", rows.every(function (n, i) { return npcBlank(n) && i < 4; })); clearTimeout(npcTimer); npcTimer = setTimeout(function () { renderStory(); renderNav(); }, 250); }
      else if ((k = el.getAttribute("data-story"))) { storyObj()[k] = el.value; saveState(S); }
      else if ((k = el.getAttribute("data-storylist"))) { storyObj()[k][+el.getAttribute("data-i")] = el.value; saveState(S); }
      else if (el.hasAttribute("data-trivia")) { storyObj().trivia[+el.getAttribute("data-trivia")] = el.value; saveState(S); }
      else if (el.id === "lcc-q") { S.ui.q = el.value; clearTimeout(qTimer); qTimer = setTimeout(function () { saveState(S); renderBrowser(); }, 150); }
      else if (el.id === "lcc-shopq") { S.ui.shopQ = el.value; clearTimeout(qTimer); qTimer = setTimeout(function () { saveState(S); renderShop(); }, 150); }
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
  if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", boot); else boot();
})();
</script>
