[index.html](https://github.com/user-attachments/files/35975555/index.html)
# perfect-irregular-verbs-interactive<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Неправильные глаголы</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=PT+Sans:wght@400;700&family=PT+Serif:wght@400;700&display=swap" rel="stylesheet">
<style>
/* Фирменный стиль INSPIRO Teachers: молочный фон, оливковый, золотой акцент. Одна колонка, крупные элементы. */
:root{
  --bg:#F8F6F0; --surface:#FFFFFF; --olive-l:#E6E8D4; --sand:#EDE4D4; --olive-m:#C9CBB2;
  --olive:#4F5535; --olive-s:#666D49; --gold:#A47B16;
  --ink:#2B2B2B; --sub:#6B6B63; --foot:#7C7C72; --line:#CFC8B4;
  --good:#3F5A27; --good-bg:#E4ECD6; --good-line:#5C7A3A;
  --bad:#8E3328; --bad-bg:#F4DFD9; --bad-line:#A5473A;
  --serif:Cambria,"PT Serif",Georgia,serif;
  --sans:Calibri,"PT Sans",system-ui,-apple-system,"Segoe UI",sans-serif;
  color-scheme:light;
}
*{box-sizing:border-box}
html,body{margin:0;background:var(--bg);color:var(--ink);font-family:var(--sans);-webkit-text-size-adjust:100%}
body{min-height:100%;font-size:18px;line-height:1.4}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<style>
.app{max-width:560px;margin:0 auto;padding:20px 16px 36px;display:flex;flex-direction:column;gap:18px}
.brand{display:flex;justify-content:space-between;align-items:flex-end;gap:12px;padding-bottom:12px;border-bottom:1px solid var(--gold)}
.logo{display:flex;flex-direction:column;line-height:1.15}
.logo b{font-family:var(--serif);font-size:24px;font-weight:700;color:var(--olive);letter-spacing:.01em}
.logo span{font-size:14px;color:var(--sub);margin-top:2px}
.by{text-align:right;display:flex;flex-direction:column;line-height:1.2}
.by small{font-size:13px;color:var(--foot);letter-spacing:.08em;text-transform:uppercase}
.by b{font-family:var(--serif);font-size:22px;color:var(--olive);font-weight:700}
.by span{font-size:14px;color:var(--sub)}
.hero{display:flex;justify-content:space-between;align-items:flex-end;gap:12px}
h1{margin:0;font-family:var(--serif);font-weight:700;font-size:34px;line-height:1.1;color:#2B2B28;letter-spacing:-.01em}
.hero p{margin:6px 0 0;font-size:18px;color:var(--sub)}
.stats{display:flex;gap:18px}
.stat{display:flex;flex-direction:column;align-items:flex-end;font-size:13px;color:var(--foot);letter-spacing:.06em;text-transform:uppercase;line-height:1.1}
.stat b{font-family:var(--serif);font-size:32px;color:var(--olive);font-variant-numeric:tabular-nums;letter-spacing:0;text-transform:none}
.seg{display:grid;grid-template-columns:repeat(3,1fr);background:var(--sand);border-radius:14px;padding:4px;gap:4px}
.seg button{font:inherit;font-weight:700;font-size:17px;min-height:48px;border:0;border-radius:10px;background:transparent;color:var(--sub);cursor:pointer}
.seg button[aria-pressed="true"]{background:var(--surface);color:var(--olive);box-shadow:0 1px 0 var(--gold),0 1px 4px rgba(79,85,53,.15)}
.chips{display:flex;gap:8px;flex-wrap:wrap}
.chip{font:inherit;font-weight:700;font-size:16px;min-height:44px;padding:0 16px;border-radius:999px;border:1px solid var(--line);background:transparent;color:var(--sub);cursor:pointer;display:inline-flex;align-items:center;gap:8px}
.chip[aria-pressed="true"]{border-color:var(--gold);background:var(--olive-l);color:var(--olive)}
.chip .n{min-width:24px;height:24px;border-radius:12px;background:var(--bad-bg);color:var(--bad);font-size:14px;display:inline-flex;align-items:center;justify-content:center;padding:0 6px}
button:focus-visible,input:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
.col{display:flex;flex-direction:column;gap:16px}
.bar{height:4px;background:var(--line);border-radius:2px;overflow:hidden}
.bar i{display:block;height:100%;width:0;background:var(--gold);transition:width .25s}
.meta{display:flex;justify-content:space-between;align-items:center;font-size:15px;color:var(--foot);font-variant-numeric:tabular-nums}
.card{background:var(--olive-l);border-radius:18px;padding:24px 22px;display:flex;flex-direction:column;gap:6px;align-items:flex-start}
.lab{font-size:13px;font-weight:700;color:var(--olive-s);text-transform:uppercase;letter-spacing:.1em}
.verb{font-family:var(--serif);font-size:clamp(52px,17vw,88px);font-weight:700;line-height:1.02;letter-spacing:-.02em;overflow-wrap:anywhere;color:var(--olive)}
.ru{font-size:24px;color:var(--sub)}
.say{margin-top:12px;font:inherit;font-weight:700;font-size:16px;min-height:44px;padding:0 16px;border-radius:12px;border:1px solid var(--olive-s);background:transparent;color:var(--olive);display:inline-flex;align-items:center;gap:8px;cursor:pointer}
.say svg{width:22px;height:22px}
.fields{display:flex;flex-direction:column;gap:14px}
.fld label{display:block;font-size:14px;font-weight:700;color:var(--sub);margin-bottom:6px;letter-spacing:.04em}
.row{display:flex;align-items:center;gap:12px;flex-wrap:wrap}
.row input{flex:1 1 180px;min-width:0;font-family:var(--serif);font-size:28px;font-weight:700;height:64px;padding:0 16px;border-radius:14px;border:1.5px solid var(--line);background:var(--surface);color:var(--ink)}
.row input.ok{border-color:var(--good-line);background:var(--good-bg);color:var(--good)}
.row input.no{border-color:var(--bad-line);background:var(--bad-bg);color:var(--bad)}
.fix{font-family:var(--serif);font-size:26px;font-weight:700;color:var(--good)}
.btns{display:flex;gap:10px}
.primary,.ghost{font:inherit;font-weight:700;font-size:20px;min-height:60px;border-radius:14px;cursor:pointer;border:0}
.primary{flex:1;background:var(--olive);color:var(--bg);box-shadow:0 2px 0 var(--gold)}
.ghost{padding:0 18px;background:transparent;color:var(--sub);border:1px solid var(--line);font-size:17px}
.opts{display:flex;flex-direction:column;gap:10px}
.opt{font-family:var(--serif);font-size:24px;font-weight:700;min-height:68px;padding:10px 16px;text-align:left;border-radius:14px;border:1.5px solid var(--line);background:var(--surface);color:var(--ink);cursor:pointer}
.opt.ok{border-color:var(--good-line);background:var(--good-bg);color:var(--good)}
.opt.no{border-color:var(--bad-line);background:var(--bad-bg);color:var(--bad)}
.opt:disabled{cursor:default}
.res{font-family:var(--serif);font-size:24px;font-weight:700}
.res.ok{color:var(--good)} .res.no{color:var(--bad)}
.ex{background:var(--sand);border-radius:16px;padding:16px 18px;display:flex;flex-direction:column;gap:6px;font-size:20px}
.ex p{margin:0}
.ex b{color:var(--gold)}
.ex .sub{color:var(--sub);font-size:17px}
.after{display:flex;flex-direction:column;gap:12px}
.timer{display:flex;align-items:center;gap:12px}
.timer .bar{flex:1;height:8px}
.timer .bar i{transition:none}
.timer b{font-family:var(--serif);font-size:30px;color:var(--olive);font-variant-numeric:tabular-nums;min-width:56px;text-align:right}
.big{font-family:var(--serif);font-size:64px;font-weight:700;line-height:1;color:var(--olive);font-variant-numeric:tabular-nums}
.big small{font-size:24px;color:var(--sub);font-weight:400}
.errlist{display:flex;flex-direction:column;gap:10px;margin:0;padding:0;list-style:none}
.errlist li{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:12px 16px;display:flex;flex-direction:column;gap:2px}
.errlist .v{font-family:var(--serif);font-size:22px;font-weight:700;color:var(--olive)}
.errlist .v span{font-family:var(--sans);font-weight:400;color:var(--sub);font-size:17px;margin-left:8px}
.errlist .g{color:var(--bad);font-size:17px}
.errlist .c{color:var(--good);font-size:17px;font-weight:700}
.empty{color:var(--sub);font-size:19px}
.lives{display:inline-flex;gap:6px;vertical-align:middle;margin-left:6px}
.lives i{width:12px;height:12px;border-radius:50%;border:1.5px solid var(--gold);background:var(--gold)}
.lives i.off{background:transparent}
.field{position:relative;height:320px;overflow:hidden;background:var(--surface);border-top:1px solid var(--gold);border-bottom:1px solid var(--gold);border-radius:6px;touch-action:manipulation}
.field .aim{position:absolute;left:50%;top:50%;width:88px;height:88px;margin:-44px 0 0 -44px;border:1px solid var(--gold);border-radius:50%;opacity:.3;pointer-events:none}
.field .aim::before,.field .aim::after{content:"";position:absolute;background:var(--gold)}
.field .aim::before{left:50%;top:-10px;bottom:-10px;width:1px}
.field .aim::after{top:50%;left:-10px;right:-10px;height:1px}
.field .word{position:absolute;left:0;will-change:transform;transition:opacity .3s,scale .3s}
.field .word.in{opacity:0;scale:.6}
.field .word.pop{opacity:0;scale:1.4}
.word .cross{margin-right:8px}
.burst{position:absolute;width:20px;height:20px;margin:-10px 0 0 -10px;border:2px solid var(--gold);border-radius:50%;opacity:.9;pointer-events:none;transition:scale .45s ease-out,opacity .45s}
.burst.go{scale:5;opacity:0}
.tools{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.set{display:flex;flex-direction:column;gap:6px}
.word{font-family:var(--serif);font-size:26px;font-weight:700;height:52px;padding:0 20px;border-radius:26px;border:1.5px solid var(--line);background:var(--bg);color:var(--olive);cursor:pointer;white-space:nowrap}
.word.ok{border-color:var(--good-line);background:var(--good-bg);color:var(--good)}
.word.no{border-color:var(--bad-line);background:var(--bad-bg);color:var(--bad)}
.forms{font-family:var(--serif);font-size:24px;color:var(--olive);font-weight:700}
.hist{display:flex;flex-direction:column;gap:6px;font-size:17px}
.hist .h{display:flex;justify-content:space-between;gap:12px;padding:8px 0;border-bottom:1px solid var(--line);font-variant-numeric:tabular-nums}
.hist .h span{color:var(--sub)}
.hist .h b{font-family:var(--serif);color:var(--olive);white-space:nowrap}
.foot{margin-top:8px;padding-top:12px;border-top:1px solid var(--line);font-size:14px;color:var(--foot);text-align:center;line-height:1.5}
.foot b{font-family:var(--serif);color:var(--olive);font-size:16px}
.toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);background:var(--olive);color:var(--bg);padding:12px 18px;border-radius:12px;font-size:16px;max-width:calc(100% - 32px);text-align:center;opacity:0;pointer-events:none;transition:opacity .2s}
.toast.on{opacity:1}
</style>

<div class="app">
  <header class="brand">
    <div class="logo"><b>TutorOK Club</b><span>твоя методическая опора</span></div>
    <div class="by"><span>@stasia_vins</span></div>
  </header>
  <div class="hero">
    <div><h1>Неправильные глаголы</h1><p>Тренажёр · Irregular verbs · 50 частых глаголов</p></div>
    <div class="stats">
      <div class="stat">Счёт<b id="score">0</b></div>
      <div class="stat">Серия<b id="streak">0</b></div>
    </div>
  </div>
  <div class="seg" role="group" aria-label="Тип задания">
    <button type="button" id="tType" aria-pressed="true">Вписать</button>
    <button type="button" id="tChoose" aria-pressed="false">Выбрать</button>
    <button type="button" id="tShoot" aria-pressed="false">Shooting</button>
  </div>
  <div class="chips" role="group" aria-label="Режим">
    <button type="button" class="chip" id="mAll" aria-pressed="true">Все глаголы</button>
    <button type="button" class="chip" id="mMist" aria-pressed="false">Мои ошибки <span class="n" id="mistN">0</span></button>
    <button type="button" class="chip" id="mSpeed" aria-pressed="false">60 секунд</button>
  </div>
  <main id="stage" aria-live="polite"></main>
  <footer class="foot"><b>TutorOK Club</b> | твоя методическая опора • @stasia_vins</footer>
</div>
<div class="toast" id="toast" role="status"></div>

<script>
const RAW = `be|was/were|been|быть|I *was* at home yesterday.|We have *been* here before.|Вчера я был дома.
become|became|become|становиться|He *became* a doctor in 2020.|She has *become* very tall.|Он стал врачом в 2020 году.
begin|began|begun|начинать|The lesson *began* at nine.|It has *begun* to rain.|Урок начался в девять.
break|broke|broken|ломать, разбивать|I *broke* my phone last week.|The window is *broken*.|На прошлой неделе я разбил телефон.
bring|brought|brought|приносить|She *brought* some cake to school.|Have you *brought* your book?|Она принесла в школу торт.
buy|bought|bought|покупать|Mum *bought* a new bag.|I have *bought* two tickets.|Мама купила новую сумку.
catch|caught|caught|ловить, поймать|He *caught* the ball.|We have *caught* the bus.|Он поймал мяч.
choose|chose|chosen|выбирать|I *chose* the blue shirt.|They have *chosen* a name.|Я выбрал синюю рубашку.
come|came|come|приходить, приезжать|My friend *came* at six.|She has *come* home.|Мой друг пришёл в шесть.
do|did|done|делать|I *did* my homework.|Have you *done* it?|Я сделал домашнее задание.
drink|drank|drunk|пить|He *drank* a glass of water.|I have *drunk* my tea.|Он выпил стакан воды.
drive|drove|driven|водить машину|Dad *drove* us to school.|She has *driven* a lot today.|Папа отвёз нас в школу.
eat|ate|eaten|есть, кушать|We *ate* pizza yesterday.|Have you *eaten* yet?|Вчера мы ели пиццу.
fall|fell|fallen|падать|The leaves *fell* from the tree.|He has *fallen* off his bike.|Листья упали с дерева.
feel|felt|felt|чувствовать|I *felt* tired after work.|She has *felt* ill all day.|После работы я чувствовал усталость.
find|found|found|находить|I *found* my keys.|Have you *found* a job?|Я нашёл свои ключи.
fly|flew|flown|летать, лететь|We *flew* to Rome in May.|I have never *flown* alone.|В мае мы летали в Рим.
forget|forgot|forgotten|забывать|I *forgot* his name.|She has *forgotten* her bag.|Я забыл его имя.
get|got|got/gotten|получать, становиться|I *got* a letter today.|He has *got* a new job.|Сегодня я получил письмо.
give|gave|given|давать|She *gave* me a book.|I have *given* him a gift.|Она дала мне книгу.
go|went|gone|идти, ехать|We *went* to the park.|He has *gone* home.|Мы ходили в парк.
have|had|had|иметь|I *had* a big breakfast.|We have *had* lunch.|Я плотно позавтракал.
hear|heard|heard|слышать|I *heard* a strange noise.|Have you *heard* the news?|Я услышал странный шум.
keep|kept|kept|хранить, держать|She *kept* the letter.|I have *kept* all the photos.|Она сохранила письмо.
know|knew|known|знать|I *knew* the answer.|We have *known* him for years.|Я знал ответ.
leave|left|left|уходить, покидать|They *left* at eight.|She has *left* her phone at home.|Они ушли в восемь.
lose|lost|lost|терять, проигрывать|I *lost* my wallet.|We have *lost* the game.|Я потерял кошелёк.
make|made|made|делать, создавать|He *made* a cake for me.|I have *made* a mistake.|Он испёк для меня торт.
mean|meant|meant|значить, иметь в виду|I *meant* to call you.|She has always *meant* well.|Я хотел тебе позвонить.
meet|met|met|встречать, знакомиться|We *met* in 2019.|Have you *met* her?|Мы познакомились в 2019 году.
pay|paid|paid|платить|I *paid* by card.|He has *paid* the bill.|Я заплатил картой.
put|put|put|класть, ставить|She *put* the cup on the table.|I have *put* it away.|Она поставила чашку на стол.
read|read|read|читать|I *read* this book last year.|Have you *read* it?|В прошлом году я прочитал эту книгу. Произносится «ред».
run|ran|run|бегать, бежать|He *ran* to the station.|She has *run* five kilometres.|Он побежал на станцию.
say|said|said|говорить, сказать|She *said* hello.|He has *said* no.|Она сказала «привет».
see|saw|seen|видеть|I *saw* a cat in the yard.|Have you *seen* my keys?|Я увидел во дворе кошку.
sell|sold|sold|продавать|He *sold* his old car.|We have *sold* everything.|Он продал свою старую машину.
send|sent|sent|отправлять|I *sent* you a message.|She has *sent* the email.|Я отправил тебе сообщение.
sit|sat|sat|сидеть, садиться|We *sat* near the window.|He has *sat* here all day.|Мы сидели у окна.
sleep|slept|slept|спать|I *slept* well last night.|The baby has *slept* for two hours.|Прошлой ночью я хорошо спал.
speak|spoke|spoken|говорить, разговаривать|She *spoke* to the teacher.|I have *spoken* to him.|Она поговорила с учителем.
swim|swam|swum|плавать|We *swam* in the sea.|I have *swum* here before.|Мы плавали в море.
take|took|taken|брать, взять|I *took* an umbrella.|Who has *taken* my pen?|Я взял зонт.
teach|taught|taught|учить, преподавать|He *taught* English at school.|She has *taught* me a lot.|Он преподавал английский в школе.
tell|told|told|рассказывать, сообщать|She *told* me a secret.|I have *told* him everything.|Она рассказала мне секрет.
think|thought|thought|думать|I *thought* about you.|We have *thought* about it.|Я думал о тебе.
understand|understood|understood|понимать|I *understood* the rule.|Have you *understood* everything?|Я понял правило.
wear|wore|worn|носить одежду|She *wore* a red dress.|I have *worn* these shoes for years.|На ней было красное платье.
win|won|won|выигрывать, побеждать|Our team *won* the game.|He has *won* a prize.|Наша команда выиграла игру.
write|wrote|written|писать|I *wrote* a letter to Anna.|She has *written* a story.|Я написал письмо Ане.`;

const V = RAW.trim().split("\n").map(l => {
  const p = l.split("|");
  return { v1:p[0], v2:p[1].split("/"), v3:p[2].split("/"), ru:p[3], e2:p[4], e3:p[5], ru2:p[6] };
});

const $ = s => document.querySelector(s);
const stage = $("#stage");
const ICON = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M11 5 6 9H3v6h3l5 4V5z"/><path d="M15.5 8.5a5 5 0 0 1 0 7"/><path d="M18.5 5.5a9 9 0 0 1 0 13"/></svg>';

function load(k, d){ try{ const v = localStorage.getItem(k); return v ? JSON.parse(v) : d; }catch(e){ return d; } }
function save(k, v){ try{ localStorage.setItem(k, JSON.stringify(v)); }catch(e){} }

let mist = load("iv-mistakes", []).filter(i => Number.isInteger(i) && i >= 0 && i < V.length);
let best = load("iv-best", 0);
let bestShoot = load("iv-best-shoot2", {});
const CFG = Object.assign({ speed:1, n:5, time:120, sfx:true, voice:true }, load("iv-cfg", {}));
const saveCfg = () => save("iv-cfg", CFG);
const bs = () => bestShoot[CFG.time] || 0;
let hist = load("iv-hist", []);
const TASKN = { type:"Вписать", choose:"Выбрать", shoot:"Shooting" };
const MODEN = { all:"все глаголы", mistakes:"мои ошибки", speed:"60 секунд" };
/* результат раунда записывается после каждого ответа, поэтому он остаётся, даже если закрыть страницу */
function saveRound(){
  if (!S.sess.total) return;
  const e = { t:S.rid, task:S.task, mode:S.mode, time:(S.task === "shoot" ? CFG.time : S.mode === "speed" ? 60 : 0), ok:S.sess.ok, total:S.sess.total };
  const k = hist.findIndex(h => h.t === S.rid);
  if (k >= 0) hist[k] = e; else hist.unshift(e);
  hist = hist.slice(0, 60); save("iv-hist", hist);
}
function histHTML(title, skip, withBest){
  const items = hist.filter(h => h.task === S.task && h.t !== skip).slice(0, 4);
  const b = withBest ? (S.task === "shoot" ? bs() : (S.mode === "speed" ? best : 0)) : 0;
  if (!items.length && !b) return "";
  const rows = items.map(h => `<div class="h"><span>${new Date(h.t).toLocaleString("ru-RU", { day:"numeric", month:"short", hour:"2-digit", minute:"2-digit" })} · ${MODEN[h.mode]}${h.task === "shoot" ? " · " + h.time + " с" : ""}</span><b>${h.ok} из ${h.total}</b></div>`).join("");
  const bestRow = b ? `<div class="h"><span>Лучший результат</span><b>${b}</b></div>` : "";
  return `<div><div class="lab" style="margin-bottom:6px">${title}</div><div class="hist">${bestRow}${rows}</div></div>`;
}

/* звуки: щелчок при выстреле, мягкий сигнал при попадании, низкий сигнал при промахе */
let AC = null;
function ac(){
  try{
    if (!AC){ const C = window.AudioContext || window.webkitAudioContext; if (C) AC = new C(); }
    if (AC && AC.state === "suspended") AC.resume();
  }catch(e){}
  return AC;
}
function tone(f, t0, dur, type, vol, f2){
  const a = ac(); if (!a) return;
  try{
    const o = a.createOscillator(), g = a.createGain(), T = a.currentTime + t0;
    o.type = type; o.frequency.setValueAtTime(f, T);
    if (f2) o.frequency.exponentialRampToValueAtTime(f2, T + dur);
    g.gain.setValueAtTime(0.0001, T);
    g.gain.exponentialRampToValueAtTime(vol, T + 0.01);
    g.gain.exponentialRampToValueAtTime(0.0001, T + dur);
    o.connect(g); g.connect(a.destination); o.start(T); o.stop(T + dur + 0.03);
  }catch(e){}
}
const SFX = {
  click(){ tone(1500, 0, 0.05, "square", 0.07, 500); },
  ok(){ tone(660, 0.06, 0.12, "sine", 0.18); tone(990, 0.16, 0.24, "sine", 0.18); },
  bad(){ tone(230, 0.06, 0.14, "sawtooth", 0.12, 150); tone(165, 0.2, 0.22, "sawtooth", 0.12, 110); }
};
const play = n => { if (CFG.sfx) SFX[n](); };

const S = { rid:Date.now(), task:"type", mode:"all", view:"play", deck:[], i:0, score:0, streak:0, answered:false, lives:3,
            sess:{ ok:0, total:0, errs:[] }, left:60, t0:0, tid:0, adv:0, opts:[], raf:0, lane:null };

function shuffle(a){ a = a.slice(); for(let i=a.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [a[i],a[j]]=[a[j],a[i]]; } return a; }
const fmt = s => s.replace(/\*(.+?)\*/g, "<b>$1</b>");
const cur = () => V[S.deck[S.i]];
const forms = a => a.join(" / ");
const allForms = v => v.v1 + " – " + forms(v.v2) + " – " + forms(v.v3);

function norm(s, ok){
  const parts = s.toLowerCase().replace(/\s+/g, "").split("/").filter(Boolean);
  return parts.length > 0 && parts.every(p => ok.includes(p)) && new Set(parts).size === parts.length;
}
function ed(w){
  if (/e$/.test(w)) return w + "d";
  if (/[^aeiou]y$/.test(w)) return w.slice(0,-1) + "ied";
  return w + "ed";
}
function makeOptions(v){
  const correct = forms(v.v2) + " – " + forms(v.v3);
  const r = ed(v.v1), a2 = v.v2[0], a3 = v.v3[0];
  const other = shuffle(V.filter(x => x !== v))[0];
  const pairs = [[a3,a2],[r,r],[a2,r],[r,a3],[v.v1,a3],[a2,v.v1],[v.v1,a2],[a2,other.v3[0]],[other.v2[0],a3]];
  const seen = new Set([correct]);
  const bad = [];
  shuffle(pairs).forEach(([x,y]) => {
    if (v.v2.includes(x) && v.v3.includes(y)) return;
    const s = x + " – " + y;
    if (seen.has(s)) return;
    seen.add(s); bad.push(s);
  });
  return shuffle([correct, bad[0], bad[1]]).map(t => ({ t, ok: t === correct }));
}

function speak(text){
  try{
    const ss = window.speechSynthesis;
    if (!ss || typeof SpeechSynthesisUtterance === "undefined") throw 0;
    ss.cancel();
    const u = new SpeechSynthesisUtterance(text);
    u.lang = "en-US"; u.rate = 0.85;
    const vo = ss.getVoices().find(x => /^en[-_](US|GB)/i.test(x.lang));
    if (vo) u.voice = vo;
    ss.speak(u);
  }catch(e){ toast("Озвучка недоступна на этом устройстве"); }
}
function speakVerb(v, all){
  if (!all) return speak(v.v1);
  if (v.v1 === "read") return speak("read, red, red");
  speak([v.v1, ...v.v2, ...v.v3].join(", "));
}
let toastT = 0;
function toast(t){ const el = $("#toast"); el.textContent = t; el.classList.add("on"); clearTimeout(toastT); toastT = setTimeout(() => el.classList.remove("on"), 2500); }

const timed = () => S.mode === "speed" || S.task === "shoot";
const LIMIT = () => S.task === "shoot" ? CFG.time : 60;

function stopAll(){ clearInterval(S.tid); clearTimeout(S.adv); cancelAnimationFrame(S.raf); }

function startRound(){
  stopAll();
  S.rid = Date.now();
  S.score = 0; S.streak = 0; S.i = 0; S.answered = false; S.lives = 3;
  S.sess = { ok:0, total:0, errs:[] };
  if (S.mode === "mistakes") S.deck = shuffle(mist);
  else S.deck = shuffle(V.map((_, i) => i));
  S.view = timed() && S.deck.length ? "ready" : "play";
  if (S.view === "play" && S.deck.length) prepare();
  render();
}
function prepare(){ S.answered = false; if (S.task === "choose") S.opts = makeOptions(cur()); }
function startSpeed(){
  S.view = "play"; S.left = LIMIT(); S.t0 = Date.now();
  prepare(); render();
  S.tid = setInterval(tick, 200);
}
function tick(){
  S.left = Math.max(0, LIMIT() - (Date.now() - S.t0) / 1000);
  const tm = $("#tm"), bar = $("#tbar");
  if (tm) tm.textContent = Math.ceil(S.left);
  if (bar) bar.style.width = (S.left / LIMIT() * 100) + "%";
  if (S.left <= 0) finish();
}
function next(){
  clearTimeout(S.adv);
  S.i++;
  if (S.i >= S.deck.length){
    if (timed()){
      S.deck = S.mode === "mistakes" ? shuffle(mist) : shuffle(V.map((_, i) => i));
      S.i = 0;
      if (!S.deck.length) return finish();
    } else return finish();
  }
  prepare(); render();
}
function finish(){
  stopAll();
  const key = S.task === "shoot" ? "shoot" : "main";
  S.newBest = false;
  if (timed()){
    if (key === "shoot" && S.sess.ok > bs()){ bestShoot[CFG.time] = S.sess.ok; save("iv-best-shoot2", bestShoot); S.newBest = true; }
    if (key === "main" && S.sess.ok > best){ best = S.sess.ok; save("iv-best", best); S.newBest = true; }
  }
  S.view = "results"; render();
}

function record(v, idx, ok, given){
  S.sess.total++;
  if (ok){
    S.sess.ok++; S.score++; S.streak++;
    if (S.mode === "mistakes"){ mist = mist.filter(i => i !== idx); save("iv-mistakes", mist); }
  } else {
    S.streak = 0;
    S.sess.errs.push({ idx, given });
    if (!mist.includes(idx)){ mist.push(idx); save("iv-mistakes", mist); }
  }
  updateTop();
  saveRound();
}

function updateTop(){
  $("#score").textContent = S.score;
  $("#streak").textContent = S.streak;
  $("#mistN").textContent = mist.length;
  $("#mistN").style.display = mist.length ? "" : "none";
  $("#tType").setAttribute("aria-pressed", S.task === "type");
  $("#tChoose").setAttribute("aria-pressed", S.task === "choose");
  $("#tShoot").setAttribute("aria-pressed", S.task === "shoot");
  $("#mAll").setAttribute("aria-pressed", S.mode === "all");
  $("#mMist").setAttribute("aria-pressed", S.mode === "mistakes");
  $("#mSpeed").setAttribute("aria-pressed", S.mode === "speed");
  $("#mSpeed").style.display = S.task === "shoot" ? "none" : "";
}

function exampleHTML(v){
  return `<div class="ex"><div class="lab">Пример</div>
    <p>${fmt(v.e2)}</p><p class="sub">${v.ru2}</p><p>${fmt(v.e3)}</p></div>
    <button type="button" class="say" id="sayAll">${ICON}Прослушать все формы</button>`;
}
function cardHTML(v){
  return `<section class="card">
    <div class="lab">1-я форма</div>
    <div class="verb">${v.v1}</div>
    <div class="ru">${v.ru}</div>
    <button type="button" class="say" id="say">${ICON}Произнести</button>
  </section>`;
}
function livesHTML(){
  return `<span class="lives" aria-label="Жизни: ${S.lives}">${[0,1,2].map(k => `<i class="${k < S.lives ? "" : "off"}"></i>`).join("")}</span>`;
}
function headHTML(){
  if (timed())
    return `<div class="timer"><div class="bar"><i id="tbar" style="width:${S.left/LIMIT()*100}%"></i></div><b id="tm">${Math.ceil(S.left)}</b></div>`;
  const n = S.deck.length;
  const left = `<span>Глагол ${S.i + 1} из ${n}</span>`;
  const bar = `<div class="bar"><i style="width:${(S.i + (S.answered ? 1 : 0)) / n * 100}%"></i></div>`;
  return `${bar}<div class="meta">${left}<button type="button" class="ghost" id="stop" style="min-height:36px;padding:0 12px;font-size:14px">Завершить</button></div>`;
}

function render(){
  updateTop();
  cancelAnimationFrame(S.raf);
  if (S.view === "ready") return renderReady();
  if (S.view === "results") return renderResults();
  if (!S.deck.length){
    stage.innerHTML = `<div class="card"><div class="verb" style="font-size:40px">Ошибок нет</div>
      <p class="empty">Здесь соберутся глаголы, в которых вы ошиблись. Пока список пуст.</p>
      <button type="button" class="primary" id="toAll" style="align-self:stretch">Тренировать все глаголы</button></div>`;
    $("#toAll").onclick = () => setMode("all");
    return;
  }
  const v = cur();
  if (S.task === "shoot") return renderShoot(v);
  stage.innerHTML = `<div class="col">${headHTML()}${cardHTML(v)}${S.task === "type" ? typeFormHTML() : optsHTML(v)}<div id="after"></div></div>`;
  $("#say").onclick = () => speakVerb(v, false);
  const stop = $("#stop"); if (stop) stop.onclick = finish;
  if (S.task === "type") bindType(v); else bindChoose(v);
}

function typeFormHTML(){
  const f = (id, label) => `<div class="fld"><label for="${id}">${label}</label>
    <div class="row"><input id="${id}" type="text" autocomplete="off" autocapitalize="none" autocorrect="off" spellcheck="false" enterkeyhint="next"><span class="fix" id="fx-${id}"></span></div></div>`;
  return `<form class="fields" id="f" novalidate>${f("a2","2-я форма")}${f("a3","3-я форма")}
    <div class="btns"><button type="button" class="ghost" id="idk">Не знаю</button><button type="submit" class="primary" id="go">Проверить</button></div></form>`;
}
function bindType(v){
  const a2 = $("#a2"), a3 = $("#a3");
  a2.focus();
  a2.addEventListener("keydown", e => { if (e.key === "Enter" && !S.answered && !a3.value.trim()){ e.preventDefault(); a3.focus(); } });
  $("#f").addEventListener("submit", e => { e.preventDefault(); if (S.answered) next(); else checkType(v); });
  $("#idk").onclick = () => { if (S.answered) return; a2.value = ""; a3.value = ""; checkType(v); };
}
function checkType(v){
  S.answered = true;
  const a2 = $("#a2"), a3 = $("#a3");
  const r2 = norm(a2.value, v.v2), r3 = norm(a3.value, v.v3);
  [[a2, r2, v.v2], [a3, r3, v.v3]].forEach(([inp, ok, f]) => {
    inp.readOnly = true; inp.classList.add(ok ? "ok" : "no");
    if (!ok) $("#fx-" + inp.id).textContent = forms(f);
  });
  const ok = r2 && r3;
  record(v, S.deck[S.i], ok, (a2.value.trim() || "—") + " / " + (a3.value.trim() || "—"));
  showAfter(v, ok);
  $("#idk").style.display = "none";
  const go = $("#go"); go.textContent = "Дальше";
  if (S.mode !== "speed") go.focus();
  scheduleAdvance(ok);
}

function optsHTML(v){
  return `<div class="lab" style="margin-bottom:-6px">Выберите 2-ю и 3-ю формы</div><div class="opts" id="opts">${
    S.opts.map((o, i) => `<button type="button" class="opt" data-i="${i}">${o.t}</button>`).join("")}</div>`;
}
function bindChoose(v){
  document.querySelectorAll(".opt").forEach(b => b.onclick = () => {
    if (S.answered) return;
    S.answered = true;
    const i = +b.dataset.i, o = S.opts[i];
    document.querySelectorAll(".opt").forEach((x, k) => {
      x.disabled = true;
      if (S.opts[k].ok) x.classList.add("ok");
    });
    if (!o.ok) b.classList.add("no");
    record(v, S.deck[S.i], o.ok, o.t);
    showAfter(v, o.ok);
    scheduleAdvance(o.ok);
  });
}

function showAfter(v, ok){
  const nextBtn = S.task === "choose" ? `<button type="button" class="primary" id="nx">Дальше</button>` : "";
  $("#after").innerHTML = `<div class="after"><div class="res ${ok ? "ok" : "no"}">${ok ? "Верно" : "Есть ошибка"}</div>${exampleHTML(v)}${nextBtn}</div>`;
  $("#sayAll").onclick = () => speakVerb(v, true);
  const nx = $("#nx"); if (nx){ nx.onclick = next; if (S.mode !== "speed") nx.focus(); }
  if (S.mode !== "speed") $("#after").scrollIntoView({ block:"nearest", behavior:"smooth" });
}
function scheduleAdvance(ok){
  if (S.mode !== "speed") return;
  clearTimeout(S.adv);
  S.adv = setTimeout(() => { if (S.view === "play") next(); }, ok ? 900 : 2200);
}

/* ---------- Shooting ---------- */
const PITCH = 60;
function toolsHTML(){
  return `<div class="tools">
    <button type="button" class="chip" id="tgSfx" aria-pressed="${CFG.sfx}">Звуки: ${CFG.sfx ? "вкл" : "выкл"}</button>
    <button type="button" class="chip" id="tgVoice" aria-pressed="${CFG.voice}">Голос: ${CFG.voice ? "вкл" : "выкл"}</button>
    <button type="button" class="ghost" id="stop" style="min-height:44px;padding:0 14px;font-size:16px;margin-left:auto">Закончить</button></div>`;
}
function renderShoot(v){
  stage.innerHTML = `<div class="col">${headHTML()}
    <section class="card"><div class="lab">Найди английский глагол</div>
      <div class="verb" id="ruw" style="font-size:clamp(36px,11vw,56px)">${v.ru}</div></section>
    <div class="field" id="field" style="height:${CFG.n * PITCH + 12}px"><div class="aim"></div></div>
    ${toolsHTML()}
    <div id="after" style="min-height:40px"></div></div>`;
  $("#stop").onclick = finish;
  $("#tgSfx").onclick = e => { CFG.sfx = !CFG.sfx; saveCfg(); e.currentTarget.setAttribute("aria-pressed", CFG.sfx); e.currentTarget.textContent = "Звуки: " + (CFG.sfx ? "вкл" : "выкл"); if (CFG.sfx) play("click"); };
  $("#tgVoice").onclick = e => { CFG.voice = !CFG.voice; saveCfg(); e.currentTarget.setAttribute("aria-pressed", CFG.voice); e.currentTarget.textContent = "Голос: " + (CFG.voice ? "вкл" : "выкл"); if (!CFG.voice) try{ speechSynthesis.cancel(); }catch(_){} };
  startField();
}
function onScreen(){ return S.sh.lanes.filter(L => L.v).map(L => L.v); }
function randomDistractor(){
  const used = new Set(onScreen()); used.add(S.sh.target);
  return shuffle(V.filter(x => !used.has(x)))[0];
}
function spawn(L, v, x0, pop){
  const H = S.sh, el = document.createElement("button");
  el.type = "button"; el.className = "word" + (pop ? " in" : ""); el.textContent = v.v1;
  el.style.top = L.top + "px";
  H.field.appendChild(el);
  L.el = el; L.v = v; L.w = el.offsetWidth; L.dead = false;
  L.mul = 0.8 + Math.random() * 0.45;
  L.x = x0 === undefined ? H.fw + 10 + Math.random() * 60 : x0;
  el.style.transform = `translateX(${L.x}px)`;
  el.onclick = () => tapLane(L);
  if (pop) requestAnimationFrame(() => requestAnimationFrame(() => el.classList.remove("in")));
}
function nextVerb(){
  S.i++;
  if (S.i >= S.deck.length){
    S.deck = S.mode === "mistakes" && mist.length ? shuffle(mist) : shuffle(V.map((_, i) => i));
    S.i = 0;
  }
  return V[S.deck[S.i]];
}
function startField(){
  const field = $("#field");
  const H = S.sh = { field, fw: field.clientWidth, lanes: [], target: cur(), wrong: false, last: performance.now() };
  for (let k = 0; k < CFG.n; k++) H.lanes.push({ top: 6 + k * PITCH, el: null, v: null, x: 0, w: 0, mul: 1, dead: false });
  const tl = Math.floor(Math.random() * CFG.n);
  H.lanes.forEach((L, k) => {
    const x0 = H.fw * (0.1 + Math.random() * 0.85);
    spawn(L, k === tl ? H.target : randomDistractor(), k === tl ? H.fw * 0.7 : x0);
  });
  S.raf = requestAnimationFrame(frame);
}
function frame(t){
  const H = S.sh; if (!H || S.view !== "play") return;
  const dt = Math.min((t - H.last) / 1000, 0.05); H.last = t;
  const base = (130 + Math.min(S.sess.ok * 4, 100)) * CFG.speed;
  H.lanes.forEach(L => {
    if (!L.el || L.dead) return;
    L.x -= base * L.mul * dt;
    L.el.style.transform = `translateX(${L.x}px)`;
    if (L.x + L.w < 0) leave(L);
  });
  S.raf = requestAnimationFrame(frame);
}
function leave(L){
  const H = S.sh, v = L.v;
  L.el.remove();
  if (v === H.target){ S.streak = 0; updateTop(); spawn(L, v); }
  else spawn(L, randomDistractor());
}
function burst(L, cls){
  const H = S.sh, b = document.createElement("div");
  b.className = "burst"; b.style.left = (L.x + L.w / 2) + "px"; b.style.top = (L.top + 26) + "px";
  if (cls === "no") b.style.borderColor = "var(--bad-line)";
  H.field.appendChild(b);
  requestAnimationFrame(() => requestAnimationFrame(() => b.classList.add("go")));
  setTimeout(() => b.remove(), 600);
}
function tapLane(L){
  const H = S.sh;
  if (S.view !== "play" || L.dead) return;
  ac(); play("click");
  const ok = L.v === H.target, old = L.el, v = H.target, idx = S.deck[S.i];
  L.dead = true;
  burst(L, ok ? "ok" : "no");
  if (ok){
    play("ok");
    old.classList.add("ok", "pop");
    if (!H.wrong) record(v, idx, true, v.v1);
    if (CFG.voice) speak(v.v1);
    $("#after").innerHTML = `<div class="after"><div class="res ok">Попал</div><div class="forms">${allForms(v)}</div></div>`;
    setTimeout(() => old.remove(), 350);
    const nv = nextVerb();
    const other = H.lanes.find(x => x !== L && x.v === nv && !x.dead);
    H.target = nv; H.wrong = false;
    $("#ruw").textContent = nv.ru;
    spawn(L, other ? randomDistractor() : nv, H.fw * (0.3 + Math.random() * 0.45), true);
  } else {
    play("bad");
    old.classList.add("no");
    old.insertAdjacentHTML("afterbegin", '<span class="cross">✕</span>');
    if (!H.wrong){ H.wrong = true; record(v, idx, false, L.v.v1); }
    else { S.streak = 0; updateTop(); }
    $("#after").innerHTML = `<div class="after"><div class="res no">Мимо</div></div>`;
    setTimeout(() => { old.remove(); if (S.view === "play" && S.sh === H) spawn(L, randomDistractor()); }, 450);
  }
}

function setSegHTML(label, key, vals){
  return `<div class="set"><div class="lab">${label}</div><div class="seg">${
    vals.map(([val, name]) => `<button type="button" data-k="${key}" data-v="${val}" aria-pressed="${CFG[key] == val}">${name}</button>`).join("")}</div></div>`;
}

function renderReady(){
  const shoot = S.task === "shoot";
  const rec = shoot ? bs() : best;
  const settings = shoot ? `<div class="col">${
    setSegHTML("Скорость", "speed", [[0.75, "Медленно"], [1, "Средне"], [1.4, "Быстро"]])}${
    setSegHTML("Слов на экране", "n", [[4, "4"], [5, "5"], [6, "6"]])}${
    setSegHTML("Время", "time", [[60, "60 с"], [120, "120 с"], [180, "180 с"]])}</div>` : "";
  stage.innerHTML = `<div class="col"><section class="card">
    <div class="lab">${shoot ? "Shooting" : "Режим на скорость"}</div>
    <div class="verb" style="font-size:56px">${LIMIT()} секунд</div>
    <p class="ru" style="font-size:20px;margin:6px 0 0">${shoot ? "По полю летят неправильные глаголы. Стреляйте, нажимая на верный ответ. Попали? Сразу появится следующее слово. Каждый верный ответ даёт 1 балл. Выбирайте подходящий режим и тренируйтесь медленнее или быстрее." : "Каждый верный ответ даёт 1 балл."}</p>
  </section>${settings}<button type="button" class="primary" id="go" style="width:100%">Старт</button>${histHTML("Мои результаты", 0, true)}</div>`;
  $("#go").onclick = () => { ac(); startSpeed(); };
  document.querySelectorAll(".set .seg button").forEach(b => b.onclick = () => {
    CFG[b.dataset.k] = +b.dataset.v; saveCfg(); renderReady();
  });
}

function renderResults(){
  const { ok, total, errs } = S.sess;
  const pct = total ? Math.round(ok / total * 100) : 0;
  const seen = new Set();
  const list = errs.filter(e => !seen.has(e.idx) && seen.add(e.idx));
  const lead = S.task === "shoot" ? "Вы выбрали" : "Ваш ответ";
  const rows = list.map(e => { const v = V[e.idx]; return `<li><div class="v">${v.v1}<span>${v.ru}</span></div>
    <div class="g">${lead}: ${e.given}</div><div class="c">Верно: ${allForms(v)}</div></li>`; }).join("");
  const rec = timed() ? `<p class="empty" style="margin:6px 0 0">${S.newBest ? "Новый рекорд." : "Рекорд: " + (S.task === "shoot" ? bs() : best)}</p>` : "";
  stage.innerHTML = `<div class="col">
    <section class="card"><div class="lab">Итоги</div>
      <div class="big">${ok}<small> из ${total}</small></div>
      <p class="ru" style="margin:4px 0 0">Точность ${pct}%</p>${rec}</section>
    <div><div class="lab" style="margin-bottom:10px">Мои ошибки${list.length ? " · " + list.length : ""}</div>
      ${list.length ? `<ul class="errlist">${rows}</ul>` : `<p class="empty">В этом раунде ошибок нет.</p>`}</div>
    ${histHTML("Прошлые результаты", S.rid, false)}
    <div class="btns" style="flex-direction:column">
      <button type="button" class="primary" id="again">Ещё раз</button>
      ${mist.length && S.mode !== "mistakes" ? `<button type="button" class="ghost" id="rep" style="min-height:56px">Повторить ошибки (${mist.length})</button>` : ""}
    </div></div>`;
  $("#again").onclick = startRound;
  const rep = $("#rep"); if (rep) rep.onclick = () => setMode("mistakes");
}

function setMode(m){ S.mode = m; startRound(); }
function setTask(t){ S.task = t; if (t === "shoot" && S.mode === "speed") S.mode = "all"; startRound(); }

$("#tType").onclick = () => setTask("type");
$("#tChoose").onclick = () => setTask("choose");
$("#tShoot").onclick = () => setTask("shoot");
$("#mAll").onclick = () => setMode("all");
$("#mMist").onclick = () => setMode("mistakes");
$("#mSpeed").onclick = () => setMode("speed");

try{ if (window.speechSynthesis) window.speechSynthesis.getVoices(); }catch(e){}
startRound();
</script>
</body>
</html>
