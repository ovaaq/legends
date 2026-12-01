---
publish: true
title: Character Creator
---

This form builds a level 1 character by following [[2 Character Creation]]. It reads talents, ancestries, skills, spells and equipment from the published site, so it always matches the current rules.

<div id="lcc-app"><p><em>Loading the character creator… If nothing appears, reload the page. (Inside Obsidian you only see this note’s source; the form runs on the published site.)</em></p></div>

<style>
#lcc-app{--lcc-ok:#2e7d32;--lcc-bad:#b3261e;--lcc-warn:#b26a00;font-size:0.95rem;line-height:1.45;margin:1rem 0}
#lcc-app *{box-sizing:border-box}
#lcc-app .lcc-card{border:1px solid var(--lightgray);border-radius:8px;padding:1rem 1.1rem;margin:0 0 1rem 0;background:var(--light)}
#lcc-app .lcc-card>h3{margin:0 0 .6rem 0;display:flex;justify-content:space-between;align-items:baseline;gap:.5rem;flex-wrap:wrap}
#lcc-app .lcc-card>h3 small{font-weight:normal;font-size:.8rem;color:var(--gray)}
#lcc-app h4{margin:.9rem 0 .4rem 0}
#lcc-app label{display:block;font-size:.8rem;color:var(--gray);margin:.4rem 0 .15rem 0}
#lcc-app input[type=text],#lcc-app input[type=search],#lcc-app textarea,#lcc-app select{width:100%;padding:.35rem .5rem;border:1px solid var(--lightgray);border-radius:5px;background:var(--light);color:var(--darkgray);font:inherit}
#lcc-app textarea{min-height:3.2rem;resize:vertical}
#lcc-app .lcc-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:.4rem .9rem}
#lcc-app table{width:100%;border-collapse:collapse;margin:.3rem 0}
#lcc-app th,#lcc-app td{padding:.25rem .4rem;border-bottom:1px solid var(--lightgray);text-align:left;vertical-align:middle}
#lcc-app td.n,#lcc-app th.n{text-align:center;white-space:nowrap}
#lcc-app button{font:inherit;cursor:pointer;border:1px solid var(--lightgray);background:var(--light);color:var(--darkgray);border-radius:5px;padding:.15rem .55rem;margin:0 .1rem}
#lcc-app button:hover:not(:disabled){border-color:var(--secondary);color:var(--secondary)}
#lcc-app button:disabled{opacity:.35;cursor:not-allowed}
#lcc-app button.lcc-primary{background:var(--secondary);color:var(--light);border-color:var(--secondary);padding:.55rem 1.1rem;font-weight:600}
#lcc-app button.lcc-primary:hover{opacity:.9;color:var(--light)}
#lcc-app .lcc-pill{display:inline-block;padding:.05rem .5rem;border-radius:999px;border:1px solid var(--lightgray);font-size:.78rem;margin:.1rem .2rem .1rem 0;white-space:nowrap}
#lcc-app .lcc-ok{color:var(--lcc-ok)}
#lcc-app .lcc-bad{color:var(--lcc-bad)}
#lcc-app .lcc-warn{color:var(--lcc-warn)}
#lcc-app .lcc-muted{color:var(--gray);font-size:.85rem}
#lcc-app .lcc-bar{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center;margin:.3rem 0 .6rem 0}
#lcc-app .lcc-talent{display:grid;grid-template-columns:2rem 1fr auto;gap:.4rem;align-items:start;padding:.3rem 0;border-bottom:1px dashed var(--lightgray)}
#lcc-app .lcc-talent.blocked{opacity:.6}
#lcc-app .lcc-talent .lcc-req{font-size:.8rem;color:var(--gray)}
#lcc-app .lcc-talent .lcc-why{font-size:.8rem;color:var(--lcc-bad)}
#lcc-app details{margin:.2rem 0}
#lcc-app details>summary{cursor:pointer;font-weight:600;padding:.2rem 0}
#lcc-app .lcc-desc{white-space:pre-wrap;font-size:.83rem;color:var(--darkgray);background:var(--lightgray);border-radius:5px;padding:.4rem .6rem;margin:.3rem 0}
#lcc-app .lcc-picks{display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:.1rem .6rem;margin:.3rem 0 .6rem 0}
#lcc-app .lcc-picks label{display:flex;gap:.35rem;align-items:center;color:var(--darkgray);font-size:.88rem;margin:0}
#lcc-app .lcc-chosen{border-left:3px solid var(--secondary);padding:.35rem .7rem;margin:.5rem 0;background:var(--light)}
#lcc-app .lcc-stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:.5rem}
#lcc-app .lcc-stat{border:1px solid var(--lightgray);border-radius:6px;padding:.4rem .6rem}
#lcc-app .lcc-stat b{display:block;font-size:1.15rem}
#lcc-app .lcc-stat span{font-size:.75rem;color:var(--gray)}
#lcc-app .lcc-msg{border-radius:6px;padding:.4rem .7rem;margin:.4rem 0;background:var(--lightgray);font-size:.85rem}
#lcc-app ul.lcc-list{margin:.2rem 0 .2rem 1.1rem;padding:0}
#lcc-app a.lcc-link{color:var(--secondary)}
#lcc-app .lcc-ranks{display:grid;grid-template-columns:repeat(auto-fill,minmax(270px,1fr));gap:0 1.2rem}
#lcc-app .lcc-rank{display:grid;grid-template-columns:1fr auto 2.6rem;gap:.4rem;align-items:center;padding:.15rem 0;border-bottom:1px solid var(--lightgray)}
#lcc-app .lcc-rank.on{font-weight:600}
#lcc-app .lcc-rank .n{text-align:right;white-space:nowrap}
#lcc-app .lcc-pick{border:1px solid var(--lightgray);border-radius:8px;padding:.75rem .9rem .85rem;margin:.7rem 0}
#lcc-app .lcc-pick-head{display:flex;justify-content:space-between;align-items:center;gap:.5rem;flex-wrap:wrap}
#lcc-app .lcc-pick-text{margin:.2rem 0 .3rem 0}
#lcc-app .lcc-group-h{display:flex;justify-content:space-between;align-items:center;font-size:.75rem;font-weight:600;text-transform:uppercase;letter-spacing:.05em;color:var(--gray);margin:.8rem 0 .4rem 0;padding-bottom:.2rem;border-bottom:1px solid var(--lightgray)}
#lcc-app .lcc-group-h .lcc-pill{text-transform:none;letter-spacing:0;margin:0}
#lcc-app .lcc-chips{display:flex;flex-wrap:wrap;gap:.4rem}
#lcc-app .lcc-chip{display:inline-flex;align-items:center;border:1px solid var(--lightgray);border-radius:999px;background:var(--light);line-height:1.2}
#lcc-app .lcc-chip button{border:0;margin:0;border-radius:999px 0 0 999px;background:transparent;padding:.3rem .2rem .3rem .75rem;font-size:.88rem;color:var(--darkgray)}
#lcc-app .lcc-chip a{padding:.3rem .65rem .3rem .3rem;font-size:.72rem;color:var(--gray);text-decoration:none;background:transparent}
#lcc-app .lcc-chip:hover{border-color:var(--secondary)}
#lcc-app .lcc-chip.on{background:var(--secondary);border-color:var(--secondary)}
#lcc-app .lcc-chip.on button,#lcc-app .lcc-chip.on button:hover,#lcc-app .lcc-chip.on a{color:var(--light)}
#lcc-app .lcc-chip.off{opacity:.4}
#lcc-app .lcc-chip.off:hover{border-color:var(--lightgray)}
#lcc-app .lcc-seg{display:inline-flex;border:1px solid var(--lightgray);border-radius:6px;overflow:hidden;margin:.4rem 0 .1rem 0}
#lcc-app .lcc-seg label{margin:0;padding:.25rem .8rem;font-size:.85rem;color:var(--darkgray);cursor:pointer}
#lcc-app .lcc-seg label+label{border-left:1px solid var(--lightgray)}
#lcc-app .lcc-seg label.on{background:var(--lightgray);font-weight:600}
#lcc-app .lcc-seg input{display:none}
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
    pbBudget: 40, pbMin: -3, pbMax: 4,
    pbCost: { "-3": 0, "-2": 1, "-1": 2, "0": 4, "1": 6, "2": 8, "3": 11, "4": 14 },
    arrays: { Balanced: [2, 2, 2, 1, 0, -1, -1, -1], Focused: [3, 3, 2, 0, -1, -1, -2, -2], Specialist: [4, 3, 2, -1, -1, -1, -2, -3] },
    saveRanks: 4, skillRanks: 10, skillCap: 4, expRanks: 4, expCap: 2, baseHp: 12, baseAc: 8, baseEc: 10, attrLimit: 5
  };
  /* Increased Health table (Con -> hit die, hit points). */
  var HEALTH = [ [0, "d4", 2], [1, "d4", 3], [2, "d6", 4], [3, "d8", 5], [4, "d10", 6], [5, "d12", 7], [6, "d12", 8] ];
  var NUMW = { one: 1, two: 2, three: 3, four: 4, five: 5, six: 6, seven: 7, eight: 8, a: 1, an: 1 };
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
      if (e.has("general_skill") && !/template/i.test(e.title)) {
        var mod = field(e.text(), "Modifier") || "";
        var attr = ATTRS.filter(function (a) { return mod.indexOf(a) >= 0; })[0] || null;
        D.skills.push({ title: e.title, attr: attr });
      }
      if (e.has("expert_skill") && !/template/i.test(e.title)) D.experts.push({ title: e.title });
      if (/ Saving Throw$/.test(e.title) && !/^Death /.test(e.title) && e.has("keyword")) {
        D.saves.push({ title: e.title, attr: e.title.split(" ")[0] });
      }
      var it = parseItem(e); if (it) { D.items.push(it); D.itemBySlug[it.slug] = it; }
      if (/(Save DC|Attack Modifier)$/.test(e.title)) { var f = parseFormula(e); if (f) D.formulas.push(f); }
    });
    var sortT = function (a, b) { return a.title.localeCompare(b.title); };
    D.talents.sort(sortT); D.ancestries.sort(sortT); D.skills.sort(sortT); D.experts.sort(sortT); D.saves.sort(sortT); D.items.sort(sortT);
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
  function readRules(D) {
    var p, m, t;
    if ((p = page(D, "2.5 Select Talents"))) {
      t = p.text();
      if ((m = /starts with (\d+)/i.exec(t))) RULES.lp = +m[1];
      if ((m = /spend (\d+) of them on Ancestry/i.exec(t))) RULES.ancestryLp = +m[1];
    }
    if ((p = page(D, "2.3 Choose an Ancestry")) && (m = /For (\d+) LP, you may select an additional/i.exec(p.text()))) RULES.extraAncestryLp = +m[1];
    if ((p = page(D, "2.6 Buy Starting Equipment")) && (m = /starting fund of (\d+)/i.exec(p.text()))) RULES.gold = +m[1];
    if ((p = page(D, "2.4 Build a Background"))) {
      t = p.text();
      if ((m = /Distribute (\d+) Ranks? among your Saving Throws/i.exec(t))) RULES.saveRanks = +m[1];
      if ((m = /Distribute (\d+) Ranks? among your General Skills[\s\S]*?cannot exceed Rank (\d+)/i.exec(t))) { RULES.skillRanks = +m[1]; RULES.skillCap = +m[2]; }
      if ((m = /Distribute (\d+) Ranks? among your Expertis[\s\S]*?cannot exceed Rank (\d+)/i.exec(t))) { RULES.expRanks = +m[1]; RULES.expCap = +m[2]; }
    }
    if ((p = page(D, "Point Buy"))) {
      t = p.text();
      if ((m = /You have (\d+) points/i.exec(t))) RULES.pbBudget = +m[1];
      if ((m = /highest .*? start with is \+?(\d+)/i.exec(t))) RULES.pbMax = +m[1];
      if ((m = /reduced below [−\-](\d+)/i.exec(t))) RULES.pbMin = -m[1];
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
  function parseTalent(e, D) {
    var t = e.text();
    var costS = field(t, "Cost");
    var m = costS && /(\d+)\s*LP/i.exec(costS);
    if (!m) { D.issues.push(e.title + ": no LP cost found"); return null; }
    var T = {
      slug: e.slug, title: e.title, entry: e, cost: +m[1],
      reqText: field(t, "Requirements") || field(t, "Requirement") || "",
      tree: field(t, "Tree") || "", group: field(t, "Group") || "", following: field(t, "Following") || field(t, "Following Talents") || "",
      ranks: [], ec: 0, speed: 0, ac: 0, resources: [], resMax: [], health: false, mana: false, attrChoice: 0,
      skillPractice: null, options: [], picks: [], prepared: null, memory: null, addsLists: [], maxCopies: 99, exclusivePact: false
    };
    T.isAncestry = /Ancestry Talent/i.test(T.group) || e.has("ancestry");
    if (!T.group) T.group = T.isAncestry ? "Ancestry Talent" : "Other";
    if ((m = /can be taken (once|twice|thrice|(\d+) times)/i.exec(t))) T.maxCopies = m[1] === "once" ? 1 : m[1] === "twice" ? 2 : m[1] === "thrice" ? 3 : +m[2];
    if (/can't form a pact with any other entity|can’t form a pact with any other entity/i.test(t)) T.exclusivePact = true;
    var re = /Increase (?:your )?([A-Z][A-Za-z]+) Rank by (\d+)/g;
    while ((m = re.exec(t))) T.ranks.push([ m[1], +m[2] ]);
    if ((m = /Increase your Evasion Class by (\d+)/i.exec(t))) T.ec = +m[1];
    if ((m = /Increase your Walking Speed by (\d+) metre/i.exec(t))) T.speed = +m[1];
    if ((m = /\+(\d+) bonus to (?:your )?Armour Class/i.exec(t)) || (m = /Increase your Armour Class by (\d+)/i.exec(t))) T.ac = +m[1];
    re = /You have (\d+) ([A-Z][A-Za-z]*(?: [A-Z][A-Za-z]*)* Points?)\b/g;
    while ((m = re.exec(t))) T.resources.push([ m[2].replace(/s$/, ""), +m[1] ]);
    re = /You gain (\d+) additional ([A-Z][A-Za-z]*(?: [A-Z][A-Za-z]*)* Points?)\b/g;
    while ((m = re.exec(t))) T.resources.push([ m[2].replace(/s$/, ""), +m[1] ]);
    re = /Your ([A-Z][a-z]+) Maximum equals your ([A-Z][a-z]+)/g;
    while ((m = re.exec(t))) T.resMax.push([ m[1], m[2] ]);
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
    var cat = e.has("shield") ? "Shields" : e.has("armour") ? "Armour" : e.has("weapon") ? "Weapons" : e.has("pack") ? "Packs" : e.has("kit") ? "Kits & tools" : (e.has("alchemical_item") || e.has("potion")) ? "Alchemical items & potions" : "Adventuring gear";
    var it = { slug: e.slug, title: e.title, price: price, cat: cat, tags: e.tags, armour: null, props: field(t, "Properties") || "", damage: field(t, "Damage") || "", category: field(t, "Category") || "", rare: e.has("rare") };
    var a = field(t, "Armour");
    if (a && (m = /([+\-]?\d+)/.exec(a))) it.armour = +m[1];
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
      if ((m = /^([A-Z][A-Za-z]+) Rank (\d+)\+?/.exec(r))) { items.push({ type: "rank", name: m[1], n: +m[2] }); pos += m[0].length; continue; }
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
  function freshState() {
    var pb = {}; ATTRS.forEach(function (a) { pb[a] = 0; });
    return {
      v: 1, name: "", player: "", concept: "", appearance: "", personality: "", history: "",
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
    var D = null, S = loadState(), C = null, notice = "";
    root.innerHTML = '<div class="lcc-card"><h3>Character Creator</h3><p class="lcc-muted">Loading the rules from this site…</p></div>';
    loadIndex().then(function (idx) {
      D = buildData(idx);
      if (!D.talents.length) throw new Error("No talents found in the site index.");
      skeleton(); enforce(); renderAll();
    }).catch(function (err) {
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
      if (count >= t.maxCopies) return t.maxCopies === 1 ? "Already taken (can be taken once)" : "Already taken " + plural(t.maxCopies, "time");
      if (t.exclusivePact) {
        var other = S.talents.filter(function (x) { var u = T(x.title); return u && u.exclusivePact && x.title !== t.title; })[0];
        if (other) return "You already have a pact (" + other.title + ")";
      }
      var r = reqCheck(t, null); if (r) return r;
      if (C.lp + t.cost > RULES.lp) return "Not enough LP (" + (RULES.lp - C.lp) + " left)";
      if (!t.isAncestry && C.otherLp + t.cost > RULES.lp - RULES.ancestryLp) return "Only " + (RULES.lp - RULES.ancestryLp) + " LP may go to non-ancestry talents";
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
          if (counts[t.title] > t.maxCopies) { bad = x; break; }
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
      if (C.lp > RULES.lp && S.extra) { S.extra = ""; removed.push("additional ancestry"); C = compute(); }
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
    function a(slugOrTitle, text) {
      var e = D.bySlug[slugOrTitle] || D.byTitle[String(slugOrTitle).toLowerCase()];
      if (!e) return esc(text || slugOrTitle);
      return '<a class="lcc-link"  href="' + esc(href(e.slug)) + '">' + esc(text || e.title) + "</a>";
    }
    function card(id, title) { return '<div class="lcc-card" id="lcc-' + id + '"><h3>' + title + '<small id="lcc-' + id + '-sub"></small></h3><div id="lcc-' + id + '-body"></div></div>'; }
    function skeleton() {
      root.innerHTML =
        '<div class="lcc-card"><div class="lcc-grid">' + txt("name", "Character name") + txt("player", "Player") + '</div><div id="lcc-notice"></div></div>' +
        card("attr", "1 · Attributes") + card("anc", "2 · Ancestry") + card("bg", "3 · Background") +
        card("tal", "4 · Talents") + card("abil", "5 · Spells, formulas & techniques") + card("gear", "6 · Starting equipment") +
        card("stats", "7 · Calculated stats") +
        '<div class="lcc-card"><h3>Export</h3><div id="lcc-check"></div><div class="lcc-bar"><button class="lcc-primary" data-act="export">Export character as .md file</button><span class="lcc-muted" style="flex:1">Downloads an Obsidian note with links to every talent, spell and item.</span><button data-act="reset">Start over</button></div>' +
        (D.issues.length ? '<details style="margin-top:.4rem"><summary class="lcc-muted" style="font-weight:normal">Rules data notes (' + D.issues.length + ')</summary><ul class="lcc-list lcc-muted">' + D.issues.map(function (x) { return "<li>" + esc(x) + "</li>"; }).join("") + "</ul></details>" : "") + "</div>";
      var tb = document.getElementById("lcc-tal-body");
      tb.innerHTML = '<div id="lcc-lp"></div><div id="lcc-mine"></div><h4>Add talents</h4><div class="lcc-bar"><input type="search" id="lcc-q" placeholder="Search talents, trees or text…" style="flex:1 1 220px" value="' + esc(S.ui.q) + '"><select id="lcc-group" style="flex:0 1 220px"></select><label style="margin:0;display:flex;gap:.3rem;align-items:center"><input type="checkbox" id="lcc-blocked"' + (S.ui.showBlocked ? " checked" : "") + "> show locked</label></div><div id=\"lcc-browser\"></div>";
      var gb = document.getElementById("lcc-gear-body");
      gb.innerHTML = '<div id="lcc-cart"></div><h4>Shop</h4><input type="search" id="lcc-shopq" placeholder="Search items…" value="' + esc(S.ui.shopQ) + '"><div id="lcc-shop"></div>';
      var groups = uniq(D.talents.map(function (t) { return t.group; })).sort();
      document.getElementById("lcc-group").innerHTML = '<option value="">All talent groups</option>' + groups.map(function (g) { return "<option" + (g === S.ui.group ? " selected" : "") + ">" + esc(g) + "</option>"; }).join("");
      root.addEventListener("click", onClick);
      root.addEventListener("change", onChange);
      root.addEventListener("input", onInput);
    }
    function txt(k, label, ph) { return "<div><label>" + label + '</label><input type="text" data-text="' + k + '" value="' + esc(S[k]) + '" placeholder="' + esc(ph || "") + '"></div>'; }
    function setSub(id, html) { var el = document.getElementById("lcc-" + id + "-sub"); if (el) el.innerHTML = html; }
    function body(id, html) { var el = document.getElementById("lcc-" + id + "-body"); if (el) el.innerHTML = html; }
    function renderAll() {
      C = compute();
      var n = document.getElementById("lcc-notice");
      n.innerHTML = notice ? '<div class="lcc-msg lcc-warn">' + esc(notice) + "</div>" : "";
      renderAttrs(); renderAnc(); renderBg(); renderTalents(); renderAbilities(); renderGear(); renderStats(); renderCheck();
    }
    function renderAttrs() {
      var h = '<div class="lcc-bar"><label style="margin:0"><input type="radio" name="lcc-method" data-set="method" value="pb"' + (S.method === "pb" ? " checked" : "") + "> " + a("Point Buy") + "</label>" +
        '<label style="margin:0"><input type="radio" name="lcc-method" data-set="method" value="sa"' + (S.method === "sa" ? " checked" : "") + "> " + a("Standard Array") + "</label>";
      var spent = 0;
      if (S.method === "sa") {
        h += '<select data-set="saName" style="width:auto"><option value="">Choose an array…</option>' + Object.keys(RULES.arrays).map(function (k) { return "<option" + (S.saName === k ? " selected" : "") + ' value="' + esc(k) + '">' + esc(k) + " (" + RULES.arrays[k].map(sgn).join(", ") + ")</option>"; }).join("") + "</select>";
      } else {
        ATTRS.forEach(function (x) { spent += RULES.pbCost[String(S.pb[x] || 0)] || 0; });
        h += '<span class="lcc-pill ' + (spent > RULES.pbBudget ? "lcc-bad" : spent === RULES.pbBudget ? "lcc-ok" : "") + '">' + spent + " / " + RULES.pbBudget + " points</span>";
      }
      h += "</div><table><tr><th>Attribute</th><th class=\"n\">" + (S.method === "sa" ? "Array value" : "Bought") + '</th><th class="n">Size (' + esc(C.size) + ')</th><th class="n">Talents</th><th class="n">Total</th><th class="n">Limit</th></tr>';
      var arr = RULES.arrays[S.saName], used = {};
      if (S.method === "sa") ATTRS.forEach(function (x) { if (S.sa[x] !== "" && S.sa[x] != null) used[S.sa[x] ] = x; });
      ATTRS.forEach(function (x) {
        var cell;
        if (S.method === "sa") {
          cell = arr ? '<select data-sa="' + x + '" style="width:auto"><option value="">—</option>' + arr.map(function (v, i) { var taken = used[i] && used[i] !== x; return '<option value="' + i + '"' + (String(S.sa[x]) === String(i) ? " selected" : "") + (taken ? " disabled" : "") + ">" + sgn(v) + "</option>"; }).join("") + "</select>" : "—";
        } else {
          var v = S.pb[x] || 0;
          var upCost = (RULES.pbCost[String(v + 1)] || 0) - (RULES.pbCost[String(v)] || 0);
          cell = '<button data-act="pb" data-attr="' + x + '" data-d="-1"' + (v <= RULES.pbMin ? " disabled" : "") + ">−</button> <b>" + sgn(v) + '</b> <button data-act="pb" data-attr="' + x + '" data-d="1"' + (v >= RULES.pbMax || spent + upCost > RULES.pbBudget ? " disabled" : "") + ">+</button>";
        }
        var over = C.attr[x] > C.limit[x];
        h += "<tr><td>" + a(x) + " <span class=\"lcc-muted\">" + ABBR[x] + '</span></td><td class="n">' + cell + '</td><td class="n">' + (C.adj[x] ? sgn(C.adj[x]) : "") + '</td><td class="n">' + (C.inc[x] ? sgn(C.inc[x]) : "") + '</td><td class="n"><b class="' + (over ? "lcc-bad" : "") + '">' + sgn(C.attr[x]) + '</b></td><td class="n">' + sgn(C.limit[x]) + "</td></tr>";
      });
      h += "</table>";
      body("attr", h);
      setSub("attr", S.method === "pb" ? "Point buy" : "Standard array");
    }
    function renderAnc() {
      var prim = D.ancestries.filter(function (x) { return x.primary; });
      var h = '<div class="lcc-grid"><div><label>Primary ancestry (sets size, speed and lifespan)</label><select data-set="primary"><option value="">Choose…</option>' +
        prim.map(function (x) { return "<option" + (S.primary === x.title ? " selected" : "") + ">" + esc(x.title) + "</option>"; }).join("") + "</select></div>";
      var canExtra = C.lp - (S.extra ? RULES.extraAncestryLp : 0) + RULES.extraAncestryLp <= RULES.lp;
      h += "<div><label>Additional ancestry (" + RULES.extraAncestryLp + " LP, counts toward the " + RULES.ancestryLp + ' ancestry LP)</label><select data-set="extra"><option value="">None</option>' +
        D.ancestries.filter(function (x) { return x.title !== S.primary; }).map(function (x) { return "<option" + (S.extra === x.title ? " selected" : "") + (!canExtra && S.extra !== x.title ? " disabled" : "") + ">" + esc(x.title) + (x.primary ? "" : " (rare)") + "</option>"; }).join("") + "</select></div></div>";
      var p = anc(S.primary), e = anc(S.extra);
      if (p) {
        h += '<p>Size <b>' + esc(C.size) + "</b> · Walking speed <b>" + C.speed + " m</b>" + (p.lifespan ? " · Lifespan " + esc(p.lifespan) : "") + "</p>";
        var sz = C.adj; var parts = Object.keys(sz).map(function (k) { return ABBR[k] + " " + sgn(sz[k]); });
        if (parts.length) h += '<p class="lcc-muted">Size adjustments (already applied above): ' + parts.join(", ") + ". Limits move by the same amount.</p>";
      } else h += '<p class="lcc-muted">Pick a primary ancestry to unlock its ancestry talents.</p>';
      body("anc", h);
      setSub("anc", S.primary ? esc(S.primary) + (S.extra ? " + " + esc(S.extra) : "") : "");
    }
    function rankTable(kind, list, cap, total) {
      var store = S[kind], used = sum(Object.keys(store).map(function (k) { return store[k] || 0; }));
      var h = '<p><span class="lcc-pill ' + (used === total ? "lcc-ok" : used > total ? "lcc-bad" : "") + '">' + used + " / " + total + " ranks</span>" + (cap ? ' <span class="lcc-muted">max ' + cap + " each at creation</span>" : "") + '</p><div class="lcc-ranks">';
      list.forEach(function (x) {
        var v = store[x.title] || 0;
        var bonus = kind === "saves" ? 0 : (C.skillBonus[x.title] || 0);
        var mod = kind === "expertise" ? (v + bonus) : ((x.attr ? C.attr[x.attr] : 0) + v + bonus);
        h += '<div class="lcc-rank' + (v ? " on" : "") + '"><span>' + a(x.title) + (x.attr ? ' <span class="lcc-muted">' + ABBR[x.attr] + "</span>" : "") + (bonus ? ' <span class="lcc-muted">(+' + bonus + " from talents)</span>" : "") + '</span><span class="n"><button data-act="rank" data-kind="' + kind + '" data-k="' + esc(x.title) + '" data-d="-1"' + (v <= 0 ? " disabled" : "") + '>−</button> <b>' + v + '</b> <button data-act="rank" data-kind="' + kind + '" data-k="' + esc(x.title) + '" data-d="1"' + (used >= total || (cap && v >= cap) ? " disabled" : "") + ">+</button></span>" +
          '<b class="n">' + (kind === "expertise" ? (v + bonus) : sgn(mod)) + "</b></div>";
      });
      return h + "</div>";
    }
    function renderBg() {
      var h = "<h4>" + a("Saving Throw", "Saving throws") + "</h4>" + rankTable("saves", D.saves, 0, RULES.saveRanks);
      h += "<h4>" + a("General Skill", "General skills") + "</h4>" + rankTable("skills", D.skills, RULES.skillCap, RULES.skillRanks);
      h += "<h4>" + a("Expertise") + "</h4>" + rankTable("expertise", D.experts, RULES.expCap, RULES.expRanks);
      body("bg", h);
    }
    function lpBar() {
      var other = RULES.lp - RULES.ancestryLp;
      return '<div class="lcc-bar"><span class="lcc-pill ' + (C.lp === RULES.lp ? "lcc-ok" : "") + '"><b>' + C.lp + " / " + RULES.lp + "</b> LP spent</span>" +
        '<span class="lcc-pill ' + (C.ancLp >= RULES.ancestryLp ? "lcc-ok" : "lcc-warn") + '">Ancestry ' + C.ancLp + " / " + RULES.ancestryLp + " (minimum)</span>" +
        '<span class="lcc-pill">Other ' + C.otherLp + " / " + other + " (maximum)</span>" +
        (C.lp < RULES.lp ? '<span class="lcc-muted">Unspent LP is kept for later.</span>' : "") + "</div>";
    }
    function renderTalents() {
      document.getElementById("lcc-lp").innerHTML = lpBar();
      var mine = S.talents.map(function (x) {
        var t = T(x.title); if (!t) return "";
        var deps = S.talents.filter(function (y) { return y.id !== x.id; }).filter(function (y) { var u = T(y.title); return u && !u.req.bad && u.req.groups.length && u.req.groups.every(function (g) { return g.some(function (it) { return it.type === "talent" && it.name.toLowerCase() === x.title.toLowerCase(); }); }); }).map(function (y) { return y.title; });
        var h = '<div class="lcc-chosen"><div style="display:flex;justify-content:space-between;gap:.5rem;flex-wrap:wrap"><span><b>' + a(t.slug) + "</b> <span class=\"lcc-pill\">" + t.cost + " LP</span>" + (t.isAncestry ? '<span class="lcc-pill">ancestry</span>' : "") + (t.tree ? '<span class="lcc-muted">' + esc(t.tree) + "</span>" : "") + "</span>" +
          '<button data-act="del" data-id="' + x.id + '" title="' + (deps.length ? "Also removes: " + esc(uniq(deps).join(", ")) : "Remove") + '">Remove</button></div>';
        h += choiceUI(x, t);
        return h + "</div>";
      }).join("");
      document.getElementById("lcc-mine").innerHTML = mine || '<p class="lcc-muted">No talents yet. Start with ancestry talents: you must spend at least ' + RULES.ancestryLp + " LP on them.</p>";
      renderBrowser();
      setSub("tal", C.lp + " / " + RULES.lp + " LP");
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
        h += '<label>Option</label><select data-choice="mode" data-id="' + x.id + '"><option value="one"' + (mode === "one" ? " selected" : "") + ">+" + sp.one + " to one skill or expertise</option><option value=\"many\"" + (mode === "many" ? " selected" : "") + ">+" + sp.manyBy + " to " + sp.many + " different skills or expertises</option></select>";
        var opt = function (sel, k, idx) { return '<select data-choice="' + k + '" data-id="' + x.id + '"' + (idx != null ? ' data-i="' + idx + '"' : "") + '><option value="">Choose…</option>' + names.map(function (n) { var dup = mode === "many" && (x.choice.skills || []).indexOf(n) >= 0 && sel !== n; return "<option" + (sel === n ? " selected" : "") + (dup ? " disabled" : "") + ">" + esc(n) + "</option>"; }).join("") + "</select>"; };
        if (mode === "many") { x.choice.skills = x.choice.skills || []; h += '<div class="lcc-grid">'; for (var i = 0; i < sp.many; i++) h += "<div>" + opt(x.choice.skills[i] || "", "skills", i) + "</div>"; h += "</div>"; }
        else h += opt(x.choice.skill || "", "skill");
      }
      if (t.options.length) {
        h += '<label>Choose one</label><select data-choice="option" data-id="' + x.id + '"><option value="">Choose…</option>' + t.options.map(function (o) { return "<option" + (x.choice.option === o ? " selected" : "") + ' value="' + esc(o) + '">' + esc(o.length > 110 ? o.slice(0, 107) + "…" : o) + "</option>"; }).join("") + "</select>";
      }
      var picksN = t.picks.length;
      if (picksN) h += '<div class="lcc-muted" style="margin-top:.3rem">Choices for this talent are in step 5.</div>';
      return h;
    }
    function renderBrowser() {
      var q = (S.ui.q || "").toLowerCase().trim(), grp = S.ui.group, show = S.ui.showBlocked;
      var ancs = [S.primary, S.extra].filter(Boolean).map(function (x) { return x.toLowerCase(); });
      var rows = [], shown = 0, locked = 0;
      var list = D.talents.filter(function (t) {
        if (grp && t.group !== grp) return false;
        if (t.isAncestry && t.req.groups.length && !t.req.bad) {
          var forMine = t.req.groups.some(function (g) { return g.some(function (it) { return it.type === "ancestry" && ancs.indexOf(it.name.toLowerCase()) >= 0; }); });
          if (!forMine && !q) return false;
        }
        if (q && (t.title + " " + t.tree + " " + t.group + " " + (q.length > 3 ? t.entry.text() : "")).toLowerCase().indexOf(q) < 0) return false;
        return true;
      });
      var byGroup = {};
      list.forEach(function (t) { var why = addBlock(t); if (why) locked++; if (why && !show) return; (byGroup[t.group] = byGroup[t.group] || []).push({ t: t, why: why }); shown++; });
      var order = Object.keys(byGroup).sort(function (x, y) { return (/ancestry/i.test(y) ? 1 : 0) - (/ancestry/i.test(x) ? 1 : 0) || x.localeCompare(y); });
      order.forEach(function (g) {
        var items = byGroup[g];
        var open = q || grp || /ancestry/i.test(g) ? " open" : "";
        rows.push("<details" + open + "><summary>" + esc(g) + ' <span class="lcc-muted">(' + items.length + ")</span></summary>");
        items.forEach(function (o) {
          var t = o.t, cnt = S.talents.filter(function (x) { return x.title === t.title; }).length;
          rows.push('<div class="lcc-talent' + (o.why ? " blocked" : "") + '"><button data-act="add" data-t="' + esc(t.title) + '"' + (o.why ? " disabled" : "") + ' title="Add">+</button><div><b>' + a(t.slug) + "</b>" + (cnt ? ' <span class="lcc-pill lcc-ok">taken' + (cnt > 1 ? " ×" + cnt : "") + "</span>" : "") +
            (t.tree ? ' <span class="lcc-muted">' + esc(t.tree) + "</span>" : "") +
            (t.reqText ? '<div class="lcc-req">Requires: ' + esc(t.reqText) + "</div>" : "") + (o.why ? '<div class="lcc-why">' + esc(o.why) + "</div>" : "") +
            '<details><summary class="lcc-muted" style="font-weight:normal">details</summary><div class="lcc-desc">' + esc(describe(t)) + "</div></details></div>" +
            '<span class="lcc-pill">' + t.cost + " LP</span></div>");
        });
        rows.push("</details>");
      });
      document.getElementById("lcc-browser").innerHTML = '<p class="lcc-muted">' + shown + " shown" + (show ? "" : " · " + locked + " locked talents hidden") + "</p>" + (rows.join("") || '<p class="lcc-muted">Nothing matches.</p>');
    }
    function describe(t) {
      return t.entry.text().split("\n").filter(function (l) { return l.trim() && !/^\s*(Requirements?|Cost|Tree|Group|Following(?: Talents)?):{2}/i.test(l) && !/^-{3,}$/.test(l.trim()); }).slice(0, 14).join("\n").slice(0, 900);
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
    function chip(s, on, disabled, kind, key, tip) {
      var e = D.bySlug[s];
      return '<span class="lcc-chip' + (on ? " on" : "") + (disabled ? " off" : "") + '"' + (tip ? ' title="' + esc(tip) + '"' : "") + '><button type="button" data-act="chip" data-kind="' + kind + '" data-key="' + esc(key) + '" data-s="' + esc(s) + '"' + (disabled ? " disabled" : "") + ">" + (on ? "✓ " : "") + esc(e.title) + '</button><a  href="' + esc(href(s)) + '" title="Open ' + esc(e.title) + '">↗</a></span>';
    }
    function countPill(n, max, label) { return '<span class="lcc-pill ' + (n === max ? "lcc-ok" : n > max ? "lcc-bad" : "") + '">' + n + " / " + max + (label ? " " + esc(label) : "") + "</span>"; }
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
          var groups = grouped(opts);
          var partGroups = alt.map(function (p) { return groups.filter(function (g) { return g.items.some(function (s) { return matchKind(s, p.kind); }); }).length; });
          h += '<div class="lcc-pick"><div class="lcc-pick-head"><span><b>' + a(t.slug) + '</b> <span class="lcc-muted">→ ' + esc(spec.dest) + "</span></span>" + (done ? '<span class="lcc-pill lcc-ok">done</span>' : '<span class="lcc-pill lcc-warn">to choose</span>') + "</div>";
          h += '<div class="lcc-muted lcc-pick-text">' + esc(spec.text) + "</div>";
          if (spec.alts.length > 1) h += '<div class="lcc-seg">' + spec.alts.map(function (al, i) { return '<label class="' + (st.alt === i ? "on" : "") + '"><input type="radio" name="alt-' + key + '" data-alt="' + key + '" value="' + i + '"' + (st.alt === i ? " checked" : "") + "> " + al.map(function (p) { return plural(p.n, p.kind.label); }).join(" + ") + "</label>"; }).join("") + "</div>";
          var loose = alt.map(function (p, i) { return partGroups[i] === 1 ? "" : countPill(counts[i], p.n, p.kind.label + (p.n === 1 ? "" : "s")); }).join("");
          if (loose) h += '<div class="lcc-bar">' + loose + "</div>";
          if (!opts.length) h += '<p class="lcc-muted">Nothing to choose from yet' + (spec.pool.list ? " (your " + esc(spec.pool.list) + " is empty)" : "") + ".</p>";
          groups.forEach(function (g) {
            var pi = -1;
            alt.forEach(function (p, i) { if (partGroups[i] === 1 && g.items.some(function (s) { return matchKind(s, p.kind); })) pi = i; });
            h += '<div class="lcc-group-h"><span>' + esc(g.label) + "</span>" + (pi >= 0 ? countPill(counts[pi], alt[pi].n) : "") + '</div><div class="lcc-chips">' + g.items.map(function (s) {
              var on = st.items.indexOf(s) >= 0;
              var full = !on && !alt.some(function (p, i) { return matchKind(s, p.kind) && counts[i] < p.n; });
              var dup = !on && taken[s];
              return chip(s, on, full || dup, "pick", key, dup ? "Already in your " + spec.dest : "");
            }).join("") + "</div>";
          });
          h += "</div>";
        });
      });
      preparedSpecs().forEach(function (ps) {
        var list = S.prepared[ps.dest] = S.prepared[ps.dest] || [];
        var max = preparedMax(ps), used = preparedUsed(ps, list), pool = preparedPool(ps);
        var extra = max - ps.base - (C.attr[ps.attr] || 0) - (C.ranks[ps.rank] || 0);
        h += '<div class="lcc-pick"><div class="lcc-pick-head"><span><b>' + esc(ps.dest) + "</b></span>" + countPill(used, max) + "</div>" +
          '<div class="lcc-muted lcc-pick-text">From your ' + esc(ps.from) + ": " + ps.base + " + " + esc(ps.attr) + " (" + sgn(C.attr[ps.attr] || 0) + ") + " + esc(ps.rank) + " Rank (" + (C.ranks[ps.rank] || 0) + ")" + (extra ? " + " + extra + " from talents" : "") + (ps.cantripHalf ? ". Two cantrips count as one spell." : ".") + " You can change these after each Long Rest.</div>";
        if (!pool.length) h += '<p class="lcc-muted">Choose spells above first.</p>';
        grouped(pool).forEach(function (g) {
          h += '<div class="lcc-group-h"><span>' + esc(g.label) + '</span></div><div class="lcc-chips">' + g.items.map(function (s) {
            var on = list.indexOf(s) >= 0, w = ps.cantripHalf && D.bySlug[s].has("cantrip") ? 0.5 : 1;
            return chip(s, on, !on && used + w > max, "prep", ps.dest, "");
          }).join("") + "</div>";
        });
        h += "</div>";
      });
      body("abil", h || '<p class="lcc-muted">None of your talents ask you to choose spells, formulas or techniques.</p>');
    }
    function renderGear() {
      var left = Math.round((RULES.gold - C.gold) * 100) / 100;
      var owned = Object.keys(S.gear).filter(function (s) { return S.gear[s] > 0 && D.itemBySlug[s]; });
      var armours = owned.filter(function (s) { var it = D.itemBySlug[s]; return it.cat === "Armour" && it.armour != null; });
      var shields = owned.filter(function (s) { return D.itemBySlug[s].cat === "Shields"; });
      if (S.armour && armours.indexOf(S.armour) < 0) S.armour = "";
      if (S.shield && shields.indexOf(S.shield) < 0) S.shield = "";
      var h = '<div class="lcc-bar"><span class="lcc-pill ' + (left < 0 ? "lcc-bad" : "lcc-ok") + '"><b>' + left + " gp</b> left of " + RULES.gold + " gp</span></div>";
      if (owned.length) {
        h += "<table><tr><th>Item</th><th class=\"n\">Qty</th><th class=\"n\">Cost</th></tr>" + owned.map(function (s) {
          var it = D.itemBySlug[s];
          return "<tr><td>" + a(s) + '</td><td class="n"><button data-act="qty" data-s="' + esc(s) + '" data-d="-1">−</button> ' + S.gear[s] + ' <button data-act="qty" data-s="' + esc(s) + '" data-d="1"' + (it.price && it.price > left ? " disabled" : "") + ">+</button></td><td class=\"n\">" + (it.price == null ? '<span class="lcc-warn">no price</span>' : Math.round(it.price * S.gear[s] * 100) / 100 + " gp") + "</td></tr>";
        }).join("") + "</table>";
        h += '<div class="lcc-grid"><div><label>Worn armour</label><select data-set="armour"><option value="">None</option>' + armours.map(function (s) { return '<option value="' + esc(s) + '"' + (S.armour === s ? " selected" : "") + ">" + esc(D.itemBySlug[s].title) + "</option>"; }).join("") + "</select></div>" +
          '<div><label>Shield</label><select data-set="shield"><option value="">None</option>' + shields.map(function (s) { return '<option value="' + esc(s) + '"' + (S.shield === s ? " selected" : "") + ">" + esc(D.itemBySlug[s].title) + "</option>"; }).join("") + "</select></div></div>";
      } else h += '<p class="lcc-muted">Nothing bought yet.</p>';
      document.getElementById("lcc-cart").innerHTML = h;
      renderShop(left);
      setSub("gear", left + " gp left");
    }
    function renderShop(left) {
      if (left == null) left = Math.round((RULES.gold - C.gold) * 100) / 100;
      var q = (S.ui.shopQ || "").toLowerCase().trim(), cats = {};
      D.items.forEach(function (it) {
        if (q && (it.title + " " + it.cat + " " + it.category).toLowerCase().indexOf(q) < 0) return;
        (cats[it.cat] = cats[it.cat] || []).push(it);
      });
      var h = Object.keys(cats).sort().map(function (c) {
        return "<details" + (q ? " open" : "") + "><summary>" + esc(c) + ' <span class="lcc-muted">(' + cats[c].length + ")</span></summary><table>" + cats[c].map(function (it) {
          var info = [it.armour != null ? (it.cat === "Shields" ? "AC " + sgn(it.armour) : "AC " + it.armour) : "", it.damage, it.props].filter(Boolean).join(" · ");
          return '<tr><td><button data-act="qty" data-s="' + esc(it.slug) + '" data-d="1"' + (it.price != null && it.price > left ? " disabled" : "") + ">+</button></td><td>" + a(it.slug) + (it.rare ? ' <span class="lcc-muted">rare</span>' : "") + '<div class="lcc-muted">' + esc(info) + '</div></td><td class="n">' + (it.price == null ? '<span class="lcc-warn">no price</span>' : it.price + " gp") + "</td></tr>";
        }).join("") + "</table></details>";
      }).join("");
      document.getElementById("lcc-shop").innerHTML = h || '<p class="lcc-muted">Nothing matches.</p>';
    }
    /* --- stats --- */
    function stats() {
      var A = C.attr, st = { warn: [] };
      st.hp = RULES.baseHp + A.Constitution;
      var hrow = HEALTH.filter(function (r) { return A.Constitution >= r[0]; }).pop() || HEALTH[0];
      st.hp += hrow[2] * C.health;
      st.hitDice = (1 + C.health) + hrow[1];
      st.mana = Math.max(0, A.Sorcery) + C.mana * Math.max(1, A.Sorcery);
      var arm = S.armour && D.itemBySlug[S.armour], sh = S.shield && D.itemBySlug[S.shield];
      st.ac = (arm ? arm.armour : RULES.baseAc) + (sh ? sh.armour : 0) + C.ac;
      var restr = arm ? (propN(arm.props, "Restricting") || 0) : 0;
      st.ec = RULES.baseEc + A.Agility - restr + C.ec;
      st.protective = arm ? propN(arm.props, "Protective") : null;
      [arm, sh].forEach(function (it) {
        if (!it) return;
        var hv = propN(it.props, "Heavy");
        if (hv && A.Strength < hv) st.warn.push(it.title + " is Heavy (" + hv + "): your Strength is " + sgn(A.Strength) + ".");
        var need = it.cat === "Shields" ? "Shield Training" : it.armourType ? it.armourType + " Armour Training" : null;
        if (need && T(need) && !S.talents.some(function (x) { return x.title === need; })) st.warn.push("No " + need + " for " + it.title + ": untrained armour stops spellcasting (see " + (it.cat === "Shields" ? "Shield Training" : "Untrained Armour Penalty") + ").");
      });
      st.init = A.Agility;
      st.res = Object.keys(C.res).map(function (k) { return [k, C.res[k] ]; });
      C.resMax.forEach(function (r) { st.res.push([r[0], Math.max(0, A[r[1] ] || 0)]); });
      st.dcs = D.formulas.map(function (f) { var v = evalFormula(f.expr); return v ? { title: f.title, val: v } : null; }).filter(Boolean);
      st.weapons = Object.keys(S.gear).filter(function (s) { var it = D.itemBySlug[s]; return it && it.cat === "Weapons" && S.gear[s] > 0; }).map(function (s) {
        var it = D.itemBySlug[s], pr = it.props;
        var att = /Finesse/.test(pr) ? Math.max(A.Strength, A.Precision) : (/Ranged|Ammunition/.test(pr) || /Bow|Crossbow|Sling/i.test(it.category)) ? A.Precision : A.Strength;
        return { title: it.title, slug: s, atk: att + (C.ranks.Martial || 0), dmg: it.damage };
      });
      return st;
    }
    /* Evaluates "8 + Sorcery + Spellcraft Rank"-style formulas; only shown when the character has the rank. */
    function evalFormula(expr) {
      var parts = expr.split("+").map(function (p) { return p.trim(); }), total = 0, usesRank = false, okRank = true;
      for (var i = 0; i < parts.length; i++) {
        var p = parts[i].replace(/\s*Rank$/, "").trim();
        if (/^\d+$/.test(p)) { total += +p; continue; }
        var alts = p.split(/\s+or\s+/), best = null;
        for (var j = 0; j < alts.length; j++) {
          var w = alts[j].trim(), v = null;
          if (ATTRS.indexOf(w) >= 0) v = C.attr[w];
          else if (D.rankNames[w]) { usesRank = true; v = C.ranks[w] || 0; if (!v) okRank = false; }
          else return null;
          best = best == null ? v : Math.max(best, v);
        }
        total += best;
      }
      if (!usesRank || !okRank) return null;
      return total;
    }
    function renderStats() {
      var st = stats(), h = '<div class="lcc-stats">';
      function box(k, v, note) { h += '<div class="lcc-stat"><span>' + k + "</span><b>" + v + "</b>" + (note ? '<span>' + note + "</span>" : "") + "</div>"; }
      box(a("Hit Point Maximum", "Hit points"), st.hp, RULES.baseHp + " + Con" + (C.health ? " + Increased Health" : ""));
      box(a("Hit Die", "Hit dice"), st.hitDice, "");
      box(a("Armour Class"), st.ac, S.armour ? esc(D.itemBySlug[S.armour].title) : "no armour");
      box(a("Evasion Class"), st.ec, RULES.baseEc + " + Agi" + (st.protective != null ? "" : ""));
      box(a("Initiative"), "d20 " + sgn(st.init), "d20 + Agi");
      box(a("Walking Speed", "Speed"), C.speed + " m", esc(C.size));
      box(a("Mana Point Maximum", "Mana"), st.mana, "Sor" + (C.mana ? " + Increased Mana" : ""));
      if (st.protective) box(a("Protective"), st.protective, "from armour");
      st.res.forEach(function (r) { box(a(r[0], r[0] + "s"), r[1], ""); });
      Object.keys(C.ranks).sort().forEach(function (k) { box(a(k, k + " Rank"), C.ranks[k], ""); });
      st.dcs.forEach(function (d) { box(a(d.title), d.title.indexOf("Modifier") > 0 ? sgn(d.val) : d.val, ""); });
      h += "</div>";
      if (st.weapons.length) h += "<h4>Weapon attacks</h4><table>" + st.weapons.map(function (w) { return "<tr><td>" + a(w.slug) + '</td><td class="n">' + sgn(w.atk) + '</td><td>' + esc(w.dmg) + "</td></tr>"; }).join("") + "</table>";
      h += "<h4>Saving throws</h4><table><tr>" + D.saves.map(function (s) { return '<td class="n">' + a(s.title, s.attr) + "<br><b>" + sgn((C.attr[s.attr] || 0) + (S.saves[s.title] || 0)) + "</b></td>"; }).join("") + "</tr></table>";
      if (st.warn.length) h += st.warn.map(function (w) { return '<div class="lcc-msg lcc-warn">' + esc(w) + "</div>"; }).join("");
      body("stats", h);
    }
    /* --- checks & export --- */
    function problems() {
      var p = [];
      if (!S.name.trim()) p.push("Give your character a name.");
      if (S.method === "pb") { var spent = sum(ATTRS.map(function (x) { return RULES.pbCost[String(S.pb[x] || 0)] || 0; })); if (spent < RULES.pbBudget) p.push((RULES.pbBudget - spent) + " attribute points unspent."); }
      else if (!S.saName || ATTRS.some(function (x) { return S.sa[x] === "" || S.sa[x] == null; })) p.push("Assign every value of your standard array.");
      if (!S.primary) p.push("Choose a primary ancestry.");
      [ ["saves", RULES.saveRanks, "saving throw"], ["skills", RULES.skillRanks, "general skill"], ["expertise", RULES.expRanks, "expertise"] ].forEach(function (r) {
        var used = sum(Object.keys(S[r[0] ]).map(function (k) { return S[r[0] ][k] || 0; }));
        if (used < r[1]) p.push((r[1] - used) + " " + r[2] + " ranks unassigned.");
      });
      if (C.ancLp < RULES.ancestryLp) p.push("Spend at least " + RULES.ancestryLp + " LP on ancestry talents (" + C.ancLp + " so far).");
      S.talents.forEach(function (x) {
        var t = T(x.title); if (!t) return; var c = x.choice || {};
        if (t.attrChoice && !c.attr) p.push(t.title + ": choose an attribute.");
        if (t.skillPractice && (c.mode === "many" ? (c.skills || []).filter(Boolean).length < t.skillPractice.many : !c.skill)) p.push(t.title + ": choose skills.");
        if (t.options.length && !c.option) p.push(t.title + ": choose an option.");
        t.picks.forEach(function (spec, si) {
          var st = S.picks[x.id + ":" + si] || { alt: 0, items: [] }, alt = spec.alts[st.alt] || spec.alts[0];
          var need = sum(alt.map(function (q) { return q.n; }));
          if ((st.items || []).length < need) p.push(t.title + ": " + (need - (st.items || []).length) + " more to choose for your " + spec.dest + ".");
        });
      });
      preparedSpecs().forEach(function (ps) { var used = preparedUsed(ps, S.prepared[ps.dest] || []); if (used < preparedMax(ps)) p.push(ps.dest + ": " + (preparedMax(ps) - used) + " more to prepare."); });
      return p;
    }
    function renderCheck() {
      var p = problems();
      document.getElementById("lcc-check").innerHTML = p.length ? '<div class="lcc-msg"><b>Still open (' + p.length + "):</b><ul class=\"lcc-list\">" + p.map(function (x) { return "<li>" + esc(x) + "</li>"; }).join("") + "</ul>You can export anyway; open items are listed in the note.</div>" : '<div class="lcc-msg lcc-ok">Everything is filled in. Ready to export.</div>';
    }
    function lk(slug) { var e = D.bySlug[slug]; return e ? link(e.title) : slug; }
    function buildMarkdown() {
      var st = stats(), A = C.attr, out = [], name = S.name.trim() || "Unnamed Character";
      var yq = function (s) { return '"' + String(s).replace(/\\/g, "\\\\").replace(/"/g, '\\"') + '"'; };
      out.push("---");
      out.push("name: " + yq(name));
      if (S.player) out.push("player: " + yq(S.player));
      out.push("level: 1");
      out.push("ancestry: " + yq(link(S.primary || "")));
      if (S.extra) out.push("additional_ancestry: " + yq(link(S.extra)));
      out.push("size: " + C.size, "speed: " + C.speed, "hp: " + st.hp, "hit_dice: " + st.hitDice, "ac: " + st.ac, "ec: " + st.ec, "mana: " + st.mana);
      out.push("lp_spent: " + C.lp, "lp_unspent: " + (RULES.lp - C.lp), "gold: " + Math.round((RULES.gold - C.gold) * 100) / 100);
      out.push("created: " + new Date().toISOString().slice(0, 10));
      out.push("tags:", "  - character", "  - legends");
      out.push("---", "");
      out.push("# " + name, "");
      var anc1 = anc(S.primary);
      out.push("**Ancestry:** " + (S.primary ? link(S.primary) : "—") + (S.extra ? " + " + link(S.extra) : "") + " (" + link(C.size) + ", " + C.speed + " m" + (anc1 && anc1.lifespan ? ", lifespan " + anc1.lifespan : "") + ")", "");
      out.push("## Attributes", "");
      out.push("| " + ATTRS.map(function (x) { return OB + x + "\\|" + ABBR[x] + CB; }).join(" | ") + " |");
      out.push("|" + ATTRS.map(function () { return " :-: "; }).join("|") + "|");
      out.push("| " + ATTRS.map(function (x) { return sgn(A[x]); }).join(" | ") + " |", "");
      out.push("Method: " + (S.method === "pb" ? link("Point Buy") : link("Standard Array") + " (" + S.saName + ")") + ". Size adjustments and talents are included.", "");
      out.push("## Background", "");
      out.push("**Saving throws:** " + D.saves.map(function (s) { return link(s.title) + " " + sgn((A[s.attr] || 0) + (S.saves[s.title] || 0)) + (S.saves[s.title] ? " (rank " + S.saves[s.title] + ")" : ""); }).join(", "), "");
      var sk = D.skills.filter(function (s) { return S.skills[s.title] || C.skillBonus[s.title]; }).map(function (s) { var r = (S.skills[s.title] || 0) + (C.skillBonus[s.title] || 0); return link(s.title) + " " + sgn((s.attr ? A[s.attr] : 0) + r) + " (rank " + r + ")"; });
      out.push("**General skills:** " + (sk.join(", ") || "—"), "");
      var ex = D.experts.filter(function (s) { return S.expertise[s.title] || C.skillBonus[s.title]; }).map(function (s) { return link(s.title) + " " + ((S.expertise[s.title] || 0) + (C.skillBonus[s.title] || 0)); });
      out.push("**Expertise:** " + (ex.join(", ") || "—"), "");
      out.push("## Talents (" + C.lp + " / " + RULES.lp + " LP)", "");
      if (S.extra) out.push("- Additional ancestry: " + link(S.extra) + " (" + RULES.extraAncestryLp + " LP)");
      var grouped = {}, orderT = [];
      S.talents.forEach(function (x) { if (!grouped[x.title]) { grouped[x.title] = []; orderT.push(x.title); } grouped[x.title].push(x); });
      orderT.sort(function (p, q) { return (T(q).isAncestry ? 1 : 0) - (T(p).isAncestry ? 1 : 0); });
      orderT.forEach(function (title) {
        var t = T(title), xs = grouped[title], extras = [];
        xs.forEach(function (x) {
          var c = x.choice || {};
          if (c.attr) extras.push(c.attr + " +" + t.attrChoice);
          if (t.skillPractice) extras.push(c.mode === "many" ? (c.skills || []).filter(Boolean).map(function (n) { return link(n) + " +" + t.skillPractice.manyBy; }).join(", ") : (c.skill ? link(c.skill) + " +" + t.skillPractice.one : ""));
          if (c.option) extras.push(c.option);
        });
        out.push("- " + link(title) + (xs.length > 1 ? " ×" + xs.length : "") + " (" + t.cost * xs.length + " LP" + (t.isAncestry ? ", ancestry" : "") + ")" + (extras.filter(Boolean).length ? ": " + extras.filter(Boolean).join("; ") : ""));
      });
      if (C.lp < RULES.lp) out.push("- Unspent: " + (RULES.lp - C.lp) + " LP");
      out.push("");
      var dests = {}, dOrder = [];
      Object.keys(S.picks).forEach(function (k) {
        var inst = instById(k.split(":")[0]); var spec = inst && T(inst.title).picks[+k.split(":")[1] ];
        if (!spec || !(S.picks[k].items || []).length) return;
        if (!dests[spec.dest]) { dests[spec.dest] = []; dOrder.push(spec.dest); }
        dests[spec.dest] = dests[spec.dest].concat(S.picks[k].items);
      });
      if (dOrder.length || preparedSpecs().length) {
        out.push("## Spells, formulas and techniques", "");
        dOrder.forEach(function (d) {
          var items = uniq(dests[d]).sort(function (x, y) { var ex1 = D.bySlug[x], ey = D.bySlug[y]; return ((ey && ey.has("cantrip")) ? 1 : 0) - ((ex1 && ex1.has("cantrip")) ? 1 : 0) || lk(x).localeCompare(lk(y)); });
          var can = items.filter(function (s) { return D.bySlug[s] && D.bySlug[s].has("cantrip"); }), rest = items.filter(function (s) { return can.indexOf(s) < 0; });
          out.push("**" + d + ":** " + (can.length ? "Cantrips: " + can.map(lk).join(", ") + (rest.length ? ". " : "") : "") + rest.map(lk).join(", "), "");
        });
        preparedSpecs().forEach(function (ps) { var l = S.prepared[ps.dest] || []; out.push("**" + ps.dest + " (" + preparedUsed(ps, l) + " / " + preparedMax(ps) + "):** " + (l.map(lk).join(", ") || "—"), ""); });
      }
      out.push("## Stats", "");
      out.push("- " + link("Hit Point Maximum") + ": " + st.hp + " · " + link("Hit Die") + ": " + st.hitDice);
      out.push("- " + link("Armour Class") + ": " + st.ac + " · " + link("Evasion Class") + ": " + st.ec + (st.protective ? " · " + link("Protective") + " " + st.protective : ""));
      out.push("- " + link("Initiative") + ": d20 " + sgn(st.init) + " · " + link("Walking Speed") + ": " + C.speed + " m");
      out.push("- " + link("Mana Point Maximum", "Mana") + ": " + st.mana);
      st.res.forEach(function (r) { out.push("- " + link(r[0]) + ": " + r[1]); });
      Object.keys(C.ranks).sort().forEach(function (k) { out.push("- " + link(k) + " " + link("Rank") + ": " + C.ranks[k]); });
      st.dcs.forEach(function (d) { out.push("- " + link(d.title) + ": " + (d.title.indexOf("Modifier") > 0 ? sgn(d.val) : d.val)); });
      st.weapons.forEach(function (w) { out.push("- Attack with " + lk(w.slug) + ": " + sgn(w.atk) + (w.dmg ? ", " + w.dmg : "")); });
      st.warn.forEach(function (w) { out.push("- ⚠ " + w); });
      out.push("", "## Equipment", "");
      Object.keys(S.gear).filter(function (s) { return S.gear[s] > 0 && D.itemBySlug[s]; }).forEach(function (s) {
        var it = D.itemBySlug[s];
        out.push("- " + lk(s) + (S.gear[s] > 1 ? " ×" + S.gear[s] : "") + (it.price != null ? " (" + Math.round(it.price * S.gear[s] * 100) / 100 + " gp)" : " (no price)") + (S.armour === s ? " — worn" : "") + (S.shield === s ? " — carried" : ""));
      });
      out.push("- Coins: " + Math.round((RULES.gold - C.gold) * 100) / 100 + " gp", "");
      var p = problems();
      if (p.length) { out.push("> [!warning] Unfinished"); p.forEach(function (x) { out.push("> - " + x); }); out.push(""); }
      out.push("*Created with the Legends RPG character creator. Rules: " + link("2 Character Creation") + ".*", "");
      return out.join("\n");
    }
    function doExport() {
      var name = (S.name.trim() || "character").replace(/[\\\/:*?"<>|#^\x5B\x5D]/g, "").trim() || "character";
      var blob = new Blob([buildMarkdown()], { type: "text/markdown;charset=utf-8" });
      var u = URL.createObjectURL(blob), el = document.createElement("a");
      el.href = u; el.download = name + ".md"; el.setAttribute("target", "_blank"); el.style.display = "none";
      document.body.appendChild(el); el.click();
      setTimeout(function () { URL.revokeObjectURL(u); el.remove(); }, 1000);
    }
    /* --- events --- */
    function commit() { notice = ""; enforce(); renderAll(); }
    function onClick(ev) {
      var b = ev.target.closest("[data-act]"); if (!b || b.disabled) return;
      var act = b.getAttribute("data-act");
      if (act === "add") { var t = T(b.getAttribute("data-t")); if (t && !addBlock(t)) { S.talents.push({ id: S.nextId++, title: t.title, choice: {} }); } commit(); }
      else if (act === "del") { var id = +b.getAttribute("data-id"); S.talents = S.talents.filter(function (x) { return x.id !== id; }); commit(); }
      else if (act === "pb") { var k = b.getAttribute("data-attr"); S.pb[k] = Math.max(RULES.pbMin, Math.min(RULES.pbMax, (S.pb[k] || 0) + (+b.getAttribute("data-d")))); commit(); }
      else if (act === "rank") {
        var kind = b.getAttribute("data-kind"), key = b.getAttribute("data-k"), d = +b.getAttribute("data-d");
        S[kind][key] = Math.max(0, (S[kind][key] || 0) + d); if (!S[kind][key]) delete S[kind][key]; commit();
      }
      else if (act === "qty") { var s = b.getAttribute("data-s"); S.gear[s] = Math.max(0, (S.gear[s] || 0) + (+b.getAttribute("data-d"))); if (!S.gear[s]) delete S.gear[s]; commit(); }
      else if (act === "chip") {
        var ck = b.getAttribute("data-key"), cs = b.getAttribute("data-s");
        var arr = b.getAttribute("data-kind") === "prep" ? (S.prepared[ck] = S.prepared[ck] || []) : ((S.picks[ck] = S.picks[ck] || { alt: 0, items: [] }).items);
        var ix = arr.indexOf(cs); if (ix >= 0) arr.splice(ix, 1); else arr.push(cs);
        commit();
      }
      else if (act === "export") doExport();
      else if (act === "reset") {
        if (b.getAttribute("data-armed")) { S = freshState(); saveState(S); skeletonReset(); }
        else { b.setAttribute("data-armed", "1"); b.textContent = "Click again to clear everything"; setTimeout(function () { b.removeAttribute("data-armed"); b.textContent = "Start over"; }, 4000); }
      }
    }
    function skeletonReset() { root.removeEventListener("click", onClick); root.removeEventListener("change", onChange); root.removeEventListener("input", onInput); skeleton(); commit(); }
    function onChange(ev) {
      var el = ev.target, v = el.value, k;
      if ((k = el.getAttribute("data-set"))) { S[k] = v; if (k === "saName") S.sa = {}; if (k === "primary" && S.extra === v) S.extra = ""; commit(); }
      else if ((k = el.getAttribute("data-sa"))) { S.sa[k] = v; commit(); }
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
      else if (el.id === "lcc-group") { S.ui.group = v; saveState(S); renderBrowser(); }
      else if (el.id === "lcc-blocked") { S.ui.showBlocked = el.checked; saveState(S); renderBrowser(); }
    }
    var qTimer = null;
    function onInput(ev) {
      var el = ev.target, k;
      if ((k = el.getAttribute("data-text"))) { S[k] = el.value; saveState(S); C = compute(); renderCheck(); }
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
