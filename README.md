
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#090b1c">
<title>제47회 용마제 | FESTIVAL EXPERIENCE</title>

<style>
:root{
 --bg:#090b1d;
 --ink:#fbfaff;
 --muted:#c1c4d8;
 --line:#ffffff28;
 --glass:#ffffff12;
 --mint:#9dffe9;
 --violet:#bca2ff;
 --pink:#ff9ed0;
 --ease:cubic-bezier(.22,1,.36,1);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 margin:0;background:var(--bg);color:var(--ink);
 font-family:Inter,-apple-system,BlinkMacSystemFont,"Apple SD Gothic Neo","Noto Sans KR",sans-serif;
 overflow-x:hidden;font-weight:650;letter-spacing:-.015em
}
body:before{
 content:"";position:fixed;inset:-45%;z-index:-2;pointer-events:none;
 background:conic-gradient(from 30deg,transparent,#24d9bd35,transparent,#8658ff45,transparent,#ff65b535,transparent);
 filter:blur(85px);animation:aurora 24s linear infinite
}
body:after{
 content:"";position:fixed;inset:0;z-index:-1;pointer-events:none;
 background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.18'/%3E%3C/svg%3E");
 opacity:.12
}
@keyframes aurora{to{transform:rotate(360deg) scale(1.08)}}
@keyframes float{50%{transform:translateY(-17px)}}
@keyframes shimmer{to{background-position:200% center}}
@keyframes rise{
 from{opacity:0;transform:translateY(14px) scale(.985);filter:blur(5px)}
 to{opacity:1;transform:none;filter:blur(0)}
}
@keyframes pulse{50%{box-shadow:0 0 0 10px #9dffe900}}
a{color:inherit;text-decoration:none}
button{font:inherit;color:inherit;cursor:pointer}
.wrap{width:min(100% - 36px,760px);margin:auto}

header{
 position:fixed;z-index:20;top:0;left:0;right:0;
 padding:calc(12px + env(safe-area-inset-top)) 18px 12px;
 display:flex;justify-content:space-between;align-items:center;
 background:#090b1d9c;backdrop-filter:blur(22px);
 border-bottom:1px solid #ffffff12
}
.brand{font-size:11px;font-weight:900;letter-spacing:.14em}
.brand b{color:var(--mint)}
.header-actions{display:flex;gap:7px}
.small-btn{
 border:1px solid var(--line);background:#ffffff10;
 border-radius:99px;padding:9px 12px;font-size:11px;
 backdrop-filter:blur(18px)
}

.hero{
 min-height:83svh;display:flex;align-items:flex-end;
 padding:130px 0 55px;position:relative;isolation:isolate;overflow:hidden
}
.hero-art{position:absolute;inset:13% -12% 10%;z-index:-1}
.orb{
 position:absolute;border-radius:50%;filter:blur(3px);
 mix-blend-mode:screen;animation:float 7s ease-in-out infinite
}
.orb.a{
 width:55vw;height:55vw;max-width:390px;max-height:390px;
 left:3%;top:12%;
 background:radial-gradient(circle at 35% 30%,#eafffa,#42e4c4 15%,#197cb8 46%,transparent 72%)
}
.orb.b{
 width:58vw;height:58vw;max-width:430px;max-height:430px;
 right:0;top:0;
 background:radial-gradient(circle at 35% 30%,#ffe7f5,#ff62bc 17%,#8144e8 49%,transparent 73%);
 animation-delay:-2s
}
.orb.c{
 width:42vw;height:42vw;max-width:320px;max-height:320px;
 left:34%;bottom:0;
 background:radial-gradient(circle at 35% 30%,#fff1c9,#ffb85c 17%,#e85a9b 48%,transparent 73%);
 animation-delay:-4s
}
.kicker{font-size:10px;letter-spacing:.22em;color:var(--mint);font-weight:850}
.hero h1{
 font-size:clamp(50px,13vw,92px);line-height:.93;
 letter-spacing:-.075em;margin:15px 0;font-weight:950
}
.gradient{
 background:linear-gradient(100deg,#fff,#9dffe9 30%,#c5a3ff 62%,#ff9ed0 88%,#fff);
 background-size:200% auto;color:transparent;background-clip:text;
 -webkit-background-clip:text;animation:shimmer 8s linear infinite
}
.hero p,.desc{color:#d5d7e8;font-size:14px;line-height:1.85;font-weight:650}
.hero p{max-width:390px;margin:20px 0 24px}
.actions{display:flex;gap:9px;flex-wrap:wrap}
.primary,.secondary{border-radius:99px;padding:13px 17px;font-size:12px;font-weight:850}
.primary{
 color:#09131c;border:0;
 background:linear-gradient(110deg,#9dffe9,#b8c3ff 55%,#ffc0e0);
 box-shadow:0 8px 30px #73e7dc35
}
.secondary{
 background:#ffffff10;border:1px solid var(--line);
 backdrop-filter:blur(18px)
}

section{padding:62px 0;scroll-margin-top:72px}
.section-title{
 font-size:clamp(32px,8.2vw,50px);
 letter-spacing:-.06em;line-height:1.08;margin:11px 0;font-weight:950
}
.desc{margin:0 0 23px}
.glass{
 background:linear-gradient(145deg,#ffffff1e,#ffffff08);
 border:1px solid var(--line);
 box-shadow:inset 0 1px #ffffff20,0 18px 55px #0003;
 backdrop-filter:blur(24px);-webkit-backdrop-filter:blur(24px);
 border-radius:24px
}
.schedule-intro{padding:20px;position:relative;overflow:hidden}
.schedule-intro:after{
 content:"";position:absolute;width:180px;height:180px;
 right:-75px;top:-85px;
 background:radial-gradient(circle,#b88cff55,transparent 70%)
}
.schedule-intro h3{font-size:22px;letter-spacing:-.04em;margin:9px 0}
.schedule-intro p{font-size:12px;line-height:1.7;color:var(--muted);margin:0}

.tabs{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin:17px 0 13px}
.tab{
 padding:15px 12px;border-radius:18px;border:1px solid var(--line);
 background:#ffffff0b;text-align:left;transition:.3s var(--ease);
 position:relative;overflow:hidden
}
.tab small{display:block;color:#bfc3d7;font-size:10px;margin-bottom:5px}
.tab strong{font-size:17px}
.tab.active{
 background:linear-gradient(135deg,#9dffe92b,#b28cff35,#ff8ecb20);
 border-color:#b8ffe5a0;box-shadow:0 8px 30px #8e8bff20;
 transform:translateY(-2px)
}
.tab.active:after{
 content:"";position:absolute;right:-20px;top:-24px;
 width:80px;height:80px;border-radius:50%;
 background:#c2fff52b;filter:blur(8px)
}
.part-panel{animation:rise .45s var(--ease)}
.part-heading{
 display:flex;align-items:flex-end;justify-content:space-between;
 margin:22px 2px 12px
}
.part-heading h3{font-size:24px;margin:0;letter-spacing:-.05em}
.part-heading span{font-size:10px;color:#c0c4d9}
.schedule-list{display:grid;gap:9px}

.performance{
 display:grid;grid-template-columns:38px 1fr 28px;gap:11px;
 align-items:center;padding:15px;border-radius:19px;cursor:pointer;
 transition:transform .55s var(--ease),border-color .55s var(--ease),
 background .55s var(--ease),box-shadow .55s var(--ease);
 position:relative;overflow:hidden
}
.performance:active{transform:scale(.99)}
.performance:hover{
 border-color:#baffeb90;background:linear-gradient(120deg,#ffffff24,#ffffff0b);
 box-shadow:0 14px 34px #0003
}
.number{
 width:34px;height:34px;display:grid;place-items:center;
 border-radius:12px;background:linear-gradient(145deg,#9dffe92b,#b28cff35);
 font-size:12px;font-weight:900;color:#dffff8
}
.performance .type{
 font-size:9px;color:var(--mint);letter-spacing:.1em;
 font-weight:850;margin-bottom:4px
}
.performance h4{font-size:16px;line-height:1.4;margin:0 0 4px;font-weight:850}
.performance p{font-size:12px;line-height:1.55;color:#c9cce0;margin:0;font-weight:650}
.arrow{font-size:18px;color:#c8c5e9}
.note{font-size:10px;color:#9fa5c0;line-height:1.7;margin:12px 3px}

.booth-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.booth{padding:17px;min-height:124px}
.booth b{font-size:15px;font-weight:900}
.booth p{font-size:12px;color:#cbd0e3;line-height:1.65;font-weight:650}
.booth-tabs{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin:20px 0 14px}
.booth-tab{
 border:1px solid var(--line);border-radius:16px;padding:13px 6px;
 background:#ffffff0a;font-size:12px;font-weight:850;
 transition:all .55s var(--ease)
}
.booth-tab.active{
 background:linear-gradient(130deg,#9dffe92b,#b28cff38,#ff9ed028);
 border-color:#baffeb9c;transform:translateY(-3px);
 box-shadow:0 10px 28px #8e8bff20
}
.booth-results{display:grid;gap:10px}
.booth-result{
 padding:16px 17px;display:grid;grid-template-columns:1fr auto;
 gap:10px;align-items:center;animation:rise .65s var(--ease) both
}
.booth-result h4{font-size:15px;font-weight:900;margin:5px 0}
.booth-result p{font-size:12px;line-height:1.6;color:#cbd0e3;margin:0}
.booth-location{
 font-size:11px;font-weight:900;color:#a7ffea;background:#9dffe918;
 border:1px solid #9dffe93b;padding:9px 10px;border-radius:12px;white-space:nowrap
}
.booth-kind{font-size:9px;color:var(--mint);font-weight:900;letter-spacing:.12em}
.booth-empty{padding:22px;text-align:center;color:#cbd0e3;font-size:12px;line-height:1.7}

.modal{
 position:fixed;inset:0;z-index:50;background:#030513b8;
 backdrop-filter:blur(13px);display:none;align-items:flex-end;
 justify-content:center;padding:12px
}
.modal.open{display:flex}
.sheet{
 width:min(100%,520px);padding:22px;border-radius:26px;
 animation:rise .3s;max-height:78svh;overflow:auto
}
.sheet-top{display:flex;justify-content:space-between;align-items:center}
.close{
 width:34px;height:34px;border-radius:50%;
 border:1px solid var(--line);background:#ffffff12;font-size:20px
}
.sheet h3{font-size:23px;margin:20px 0 8px}
.sheet p{
 font-size:13px;line-height:1.9;color:#c9cce0;
 white-space:pre-line;word-break:keep-all
}
footer{
 text-align:center;color:#9298b3;font-size:10px;letter-spacing:.12em;
 padding:35px 0 calc(35px + env(safe-area-inset-bottom))
}
.reveal{
 opacity:0;transform:translateY(22px);
 transition:opacity .7s var(--ease),transform .7s var(--ease)
}
.reveal.visible{opacity:1;transform:none}

/* Liquid Glass refinement */
:root{
 --glass:rgba(255,255,255,.075);
 --line:rgba(255,255,255,.19);
 --mint:#a8fff0;
 --ease:cubic-bezier(.2,.8,.2,1)
}
body{
 background:
 radial-gradient(ellipse at 15% 8%,rgba(55,205,190,.14),transparent 35%),
 radial-gradient(ellipse at 88% 30%,rgba(151,105,255,.16),transparent 38%),
 linear-gradient(155deg,#080b1b 0%,#11132b 48%,#090b1c 100%)
}
header{
 background:linear-gradient(180deg,rgba(20,23,45,.72),rgba(15,18,38,.48));
 border-bottom:1px solid rgba(255,255,255,.16);
 box-shadow:0 10px 35px rgba(0,0,0,.12);
 backdrop-filter:blur(30px) saturate(175%);
 -webkit-backdrop-filter:blur(30px) saturate(175%)
}
.small-btn,.secondary,.tab,.booth-tab{
 background:linear-gradient(145deg,rgba(255,255,255,.16),rgba(255,255,255,.045));
 border:1px solid rgba(255,255,255,.2);
 box-shadow:inset 0 1px 0 rgba(255,255,255,.18),0 8px 24px rgba(0,0,0,.12);
 backdrop-filter:blur(22px) saturate(165%);
 -webkit-backdrop-filter:blur(22px) saturate(165%);
 transition:transform .28s var(--ease),background .28s,border-color .28s,box-shadow .28s
}
.small-btn:active,.secondary:active,.tab:active,.booth-tab:active{transform:scale(.97)}
.glass{
 position:relative;
 background:linear-gradient(135deg,rgba(255,255,255,.17),rgba(255,255,255,.055) 48%,rgba(255,255,255,.075));
 border:1px solid rgba(255,255,255,.2);
 box-shadow:inset 0 1px 0 rgba(255,255,255,.22),inset 0 -1px 0 rgba(255,255,255,.045),0 22px 65px rgba(0,0,0,.24);
 backdrop-filter:blur(28px) saturate(170%);
 -webkit-backdrop-filter:blur(28px) saturate(170%)
}
.glass:before{
 content:"";position:absolute;inset:0;border-radius:inherit;pointer-events:none;
 background:linear-gradient(115deg,rgba(255,255,255,.13),transparent 25%,transparent 70%,rgba(255,255,255,.045));
 opacity:.8
}
.performance,.booth-result,.schedule-intro{overflow:hidden}
.performance{
 transition:transform .32s var(--ease),border-color .32s,box-shadow .32s
}
.performance:hover,.booth-result:hover{
 transform:translateY(-3px);border-color:rgba(169,255,241,.42);
 box-shadow:inset 0 1px 0 rgba(255,255,255,.24),0 22px 55px rgba(0,0,0,.28),0 0 30px rgba(120,235,220,.07)
}
.tab.active,.booth-tab.active{
 color:#08151c;
 background:linear-gradient(120deg,#a6ffeb,#c8c4ff 58%,#ffd0e5);
 border-color:rgba(255,255,255,.65);
 box-shadow:0 8px 28px rgba(129,235,224,.18),inset 0 1px 0 rgba(255,255,255,.8)
}
.primary{
 background:linear-gradient(115deg,#a8ffeb,#c7caff 55%,#ffd0e7);
 box-shadow:0 10px 35px rgba(128,235,222,.2),inset 0 1px 0 rgba(255,255,255,.8);
 transition:transform .25s var(--ease),filter .25s
}
.primary:hover{transform:translateY(-2px);filter:brightness(1.06)}
.hero-art{filter:saturate(1.12)}
.orb{opacity:.88}
.number{
 background:linear-gradient(145deg,rgba(255,255,255,.19),rgba(255,255,255,.055));
 border:1px solid rgba(255,255,255,.2);
 box-shadow:inset 0 1px rgba(255,255,255,.2)
}
.modal .sheet{
 background:linear-gradient(145deg,rgba(39,43,73,.88),rgba(17,20,43,.82));
 border:1px solid rgba(255,255,255,.22);
 box-shadow:0 30px 90px rgba(0,0,0,.45),inset 0 1px rgba(255,255,255,.2);
 backdrop-filter:blur(34px) saturate(170%);
 -webkit-backdrop-filter:blur(34px) saturate(170%)
}
@media(min-width:680px){
 .wrap{width:min(100% - 60px,760px)}
 .hero{min-height:94svh}
 .booth-grid{grid-template-columns:repeat(4,1fr)}
 .performance{grid-template-columns:42px 1fr 30px;padding:17px}
 .tabs{gap:14px}
}
@media(prefers-reduced-motion:reduce){
 *,*:before,*:after{
  animation-duration:.01ms!important;
  animation-iteration-count:1!important;
  scroll-behavior:auto!important;
  transition-duration:.01ms!important
 }
}
</style>
</head>

<body>

<header>
 <a class="brand" href="#home">YONGMAJE <b>✦</b> 47</a>
 <div class="header-actions">
  <a class="small-btn" href="#schedule">일정 보기 <span aria-hidden="true">↓</span></a>
 </div>
</header>

<main>

<section class="hero" id="home">
 <div class="hero-art">
  <i class="orb a"></i>
  <i class="orb b"></i>
  <i class="orb c"></i>
 </div>
 <div class="wrap">
  <div class="kicker">MASAN YONGMA HIGH SCHOOL · 2026</div>
  <h1>제47회<br><span class="gradient">용마제</span></h1>
  <p>우리의 청춘이 모여 만드는 축제.<br>무대 위의 빛과 음악, 함께 만드는 가장 특별한 하루를 만나보세요.</p>
  <div class="actions">
   <a class="primary" href="#schedule">공연 일정 확인하기 ↗</a>
   <a class="secondary" href="#booths">축제 더 알아보기</a>
  </div>
 </div>
</section>

<section id="schedule">
 <div class="wrap">
  <div class="kicker reveal">THE MAIN EVENT · PERFORMANCE</div>
  <h2 class="section-title reveal">오늘의 무대를<br>직접 선택해 보세요.</h2>
  <p class="desc reveal">1부와 2부로 나뉘어 진행되는 용마제 공연.<br>궁금한 순서를 누르면 공연의 상세 정보를 확인할 수 있습니다.</p>

  <div class="glass schedule-intro reveal">
   <div class="kicker">YONGMAJE LIVE</div>
   <h3>두 개의 파트, 하나의 축제.</h3>
   <p>공연 순서를 따라가며 오늘의 무대를 미리 만나보세요.</p>
  </div>

  <div class="tabs reveal" role="tablist" aria-label="공연 파트 선택">
   <button class="tab active" role="tab" aria-selected="true" data-part="one">
    <small>PART 01 · FIRST STAGE</small>
    <strong>1부 공연</strong>
   </button>
   <button class="tab" role="tab" aria-selected="false" data-part="two">
    <small>PART 02 · SECOND STAGE</small>
    <strong>2부 공연</strong>
   </button>
  </div>

  <div class="part-heading reveal">
   <h3 id="partTitle">1부 공연</h3>
   <span id="partCount">09 PROGRAMS</span>
  </div>
  <div class="schedule-list" id="scheduleList" aria-live="polite"></div>
 </div>
</section>

<section id="booths">
 <div class="wrap">
  <div class="kicker reveal">EXPLORE THE FESTIVAL</div>
  <h2 class="section-title reveal">공연 전후로<br>축제를 더 즐겨보세요.</h2>
  <p class="desc reveal">먹거리·게임·기타 부스 중 원하는 종류를 선택해 보세요.<br>선택한 부스의 이름과 실제 위치가 부드럽게 펼쳐집니다.</p>

  <div class="booth-tabs reveal" role="tablist" aria-label="부스 종류 선택">
   <button class="booth-tab active" data-booth="food" role="tab" aria-selected="true">🍴 먹거리</button>
   <button class="booth-tab" data-booth="game" role="tab" aria-selected="false">🎮 게임</button>
   <button class="booth-tab" data-booth="other" role="tab" aria-selected="false">✦ 기타</button>
  </div>
  <div class="booth-results" id="boothResults" aria-live="polite"></div>
 </div>
</section>

<section>
 <div class="wrap">
  <div class="glass schedule-intro reveal" style="text-align:center;padding:28px">
   <div class="kicker">SEE YOU ON STAGE</div>
   <h3>우리의 무대에서 만나요.</h3>
   <p>제47회 용마제, 함께 즐길 준비 되셨나요?</p>
   <a class="primary" href="#schedule" style="display:inline-block;margin-top:15px">공연 순서 다시 보기 ↑</a>
  </div>
 </div>
</section>

</main>

<footer>MASAN YONGMA HIGH SCHOOL · THE 47TH YONGMAJE</footer>

<div class="modal" id="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
 <div class="glass sheet">
  <div class="sheet-top">
   <span class="kicker">PERFORMANCE DETAILS</span>
   <button class="close" id="closeModal" aria-label="닫기">×</button>
  </div>
  <h3 id="modalTitle"></h3>
  <p id="modalDesc"></p>
 </div>
</div>

<script>

/* ==========================================
   1. 공연 기본 정보
   ========================================== */

const schedule = {
 one: [
  ["오프닝 영상","용마와 사는 남자","방송반"],
  ["컴퓨터 게임","아스고어",""],
  ["피아노","브람스 발라드 op.118 no.3","피아노 배틀"],
  ["댄스","트와이스 - What is love",""],
  ["발라드","인사",""],
  ["랩","Good Day",""],
  ["노래 대결","복면가왕 1라운드","리로스쿨 투표"],
  ["랩","chosen 1",""],
  ["댄스","BAD 외 2곡","축제준비위원회"]
 ],

 two: [
  ["특별공연","내서여고 댄스부 Lia",""],
  ["댄스","짧은치마, 롤링판, 올라잇",""],
  ["발라드","말리 꽃",""],
  ["댄스","Super Sonic",""],
  ["기타 솔로","하바네라",""],
  ["댄스","트와이스 - Cheer up",""],
  ["랩","Always Awake",""],
  ["댄스","뱅뱅뱅","축제준비위원회"],
  ["노래 대결","복면가왕 2라운드","1라운드 통과자 / 리로스쿨 투표"],
  ["기타, 베이스\n드럼 연주","악기 잼 back in black",""],
  ["밴드 동아리 CHAOS","좋지아니한가, 데저트이글,\n애상, 케롤 메들리",""]
 ]
};


/* ==========================================
   2. 공연별 비고 입력 영역
   총 20개: 1부 9개 + 2부 11개

   아래 따옴표 안의 문장을 직접 수정하면
   방문객에게 해당 내용이 표시됩니다.
   ========================================== */

const scheduleNotes = {

 one: [

  // 1부 1번째 공연
  "용마고등학교의 자랑, 방송부의 첫 번째 영상",

  // 1부 2번째 공연
  "1부 두 번째 공연의 상세 설명을 입력하세요.",

  // 1부 3번째 공연
  "1부 세 번째 공연의 상세 설명을 입력하세요.",

  // 1부 4번째 공연
  "1부 네 번째 공연의 상세 설명을 입력하세요.",

  // 1부 5번째 공연
  "1부 다섯 번째 공연의 상세 설명을 입력하세요.",

  // 1부 6번째 공연
  "1부 여섯 번째 공연의 상세 설명을 입력하세요.",

  // 1부 7번째 공연
  "1부 일곱 번째 공연의 상세 설명을 입력하세요.",

  // 1부 8번째 공연
  "1부 여덟 번째 공연의 상세 설명을 입력하세요.",

  // 1부 9번째 공연
  "1부 아홉 번째 공연의 상세 설명을 입력하세요."

 ],

 two: [

  // 2부 1번째 공연
  "2부 첫 번째 공연의 상세 설명을 입력하세요.",

  // 2부 2번째 공연
  "2부 두 번째 공연의 상세 설명을 입력하세요.",

  // 2부 3번째 공연
  "2부 세 번째 공연의 상세 설명을 입력하세요.",

  // 2부 4번째 공연
  "2부 네 번째 공연의 상세 설명을 입력하세요.",

  // 2부 5번째 공연
  "2부 다섯 번째 공연의 상세 설명을 입력하세요.",

  // 2부 6번째 공연
  "2부 여섯 번째 공연의 상세 설명을 입력하세요.",

  // 2부 7번째 공연
  "2부 일곱 번째 공연의 상세 설명을 입력하세요.",

  // 2부 8번째 공연
  "2부 여덟 번째 공연의 상세 설명을 입력하세요.",

  // 2부 9번째 공연
  "2부 아홉 번째 공연의 상세 설명을 입력하세요.",

  // 2부 10번째 공연
  "2부 열 번째 공연의 상세 설명을 입력하세요.",

  // 2부 11번째 공연
  "2부 열한 번째 공연의 상세 설명을 입력하세요."

 ]

};


/* ==========================================
   3. 공연 일정 표시 기능
   ========================================== */

let activePart = "one";

const list = document.querySelector("#scheduleList");
const modal = document.querySelector("#modal");

function renderPart(part) {

 activePart = part;

 document.querySelectorAll(".tab").forEach(t => {
  const active = t.dataset.part === part;
  t.classList.toggle("active", active);
  t.setAttribute("aria-selected", String(active));
 });

 document.querySelector("#partTitle").textContent =
  part === "one" ? "1부 공연" : "2부 공연";

 document.querySelector("#partCount").textContent =
  String(schedule[part].length).padStart(2,"0") + " PROGRAMS";

 list.innerHTML = "";

 schedule[part].forEach((item,i) => {

  const card = document.createElement("article");
  card.className = "glass performance reveal";

  card.innerHTML = `
   <span class="number">${String(i+1).padStart(2,"0")}</span>
   <div>
    <div class="type"></div>
    <h4></h4>
    <p></p>
   </div>
   <span class="arrow">↗</span>
  `;

  card.querySelector(".type").textContent = item[0];
  card.querySelector("h4").textContent = item[1];
  card.querySelector("p").textContent = item[2] || "";

  card.addEventListener("click", () => openDetail(part,i));

  list.append(card);

  requestAnimationFrame(() => card.classList.add("visible"));

 });

}


/* ==========================================
   4. 공연 상세 정보 표시 기능
   ========================================== */

function openDetail(part,i) {

 const item = schedule[part][i];

 // 해당 공연에 입력한 비고 내용 가져오기
 const note = scheduleNotes[part][i];

 // 공연 제목 표시
 document.querySelector("#modalTitle").textContent = item[1];

 // 상세 정보 구성
 document.querySelector("#modalDesc").textContent =
  `${part === "one" ? "1부" : "2부"} 공연 · ${i+1}번째 순서
분야: ${item[0]}

세부 설명: ${note || "등록된 설명이 없습니다."}`;

 // 상세 정보 창 열기
 modal.classList.add("open");
 document.body.style.overflow = "hidden";

}


/* ==========================================
   5. 상세 정보 창 닫기
   ========================================== */

function closeModal() {
 modal.classList.remove("open");
 document.body.style.overflow = "";
}

document.querySelectorAll(".tab").forEach(t => {
 t.addEventListener("click", () => renderPart(t.dataset.part));
});

document.querySelector("#closeModal").addEventListener("click",closeModal);

modal.addEventListener("click",e => {
 if(e.target === modal) closeModal();
});

document.addEventListener("keydown",e => {
 if(e.key === "Escape") closeModal();
});


/* ==========================================
   6. 부스 정보
   ========================================== */

const boothData = {

 food: [
  {name:"와사바리",detail:"와플 만들기 · 음료",location:"신관 2층",class:"1-1"},
  {name:"수빈이네 분식집",detail:"떡볶이 · 어묵",location:"신관 2층",class:"1-2"},
  {name:"라면 먹고 갈래",detail:"라면 및 간단 먹거리",location:"신관 2층",class:"1-3"},
  {name:"혼지식당",detail:"음식 부스",location:"신관 3층",class:"1-6"},
  {name:"캡사이신지혜",detail:"불닭 오믈렛 판매",location:"본관 2층",class:"2-1"},
  {name:"효스토랑",detail:"알리오 올리오 · 까르보나라",location:"본관 2층",class:"2-2"},
  {name:"도티의 라면가게",detail:"닭꼬치 · 라면",location:"본관 3층",class:"2-3"},
  {name:"재욱파스타",detail:"파스타 · 소시지 · 고기",location:"본관 3층",class:"2-6"}
 ],

 game: [
  {name:"hit & sing",detail:"탁구장 · 노래방",location:"신관 3층",class:"1-4"},
  {name:"용마랜드",detail:"보드게임",location:"신관 3층",class:"1-5"},
  {name:"7반 진남들",detail:"보드게임 · 미니농구 · 다트",location:"신관 3층",class:"1-7"},
  {name:"민성이는 못말려",detail:"미니게임 · 카페",location:"본관 3층",class:"2-4"},
  {name:"르브론 제임수",detail:"농구와 사격 게임",location:"본관 3층",class:"2-5"}
 ],

 other: [
  {name:"7반 진남들",detail:"마술 체험",location:"신관 3층",class:"1-7"},
  {name:"학생 작품 전시",detail:"미술 · 국어 · 과학 전시",location:"본관 2층 복도",class:"전시"}
 ]

};


/* ==========================================
   7. 부스 표시 기능
   ========================================== */

function renderBooths(kind) {

 document.querySelectorAll(".booth-tab").forEach(btn => {

  const active = btn.dataset.booth === kind;

  btn.classList.toggle("active",active);
  btn.setAttribute("aria-selected",String(active));

 });

 const target = document.querySelector("#boothResults");

 target.innerHTML = "";

 boothData[kind].forEach((item,i) => {

  const card = document.createElement("article");
  card.className = "glass booth-result";
  card.style.animationDelay = (i*55) + "ms";

  const left = document.createElement("div");
  const kindLabel = document.createElement("div");
  const title = document.createElement("h4");
  const detail = document.createElement("p");
  const loc = document.createElement("div");

  kindLabel.className = "booth-kind";
  kindLabel.textContent = item.class + " CLASS";

  title.textContent = item.name;
  detail.textContent = item.detail;

  loc.className = "booth-location";
  loc.textContent = item.location;

  left.append(kindLabel,title,detail);
  card.append(left,loc);

  target.append(card);

 });

}

document.querySelectorAll(".booth-tab").forEach(btn => {
 btn.addEventListener("click",() => renderBooths(btn.dataset.booth));
});


/* ==========================================
   8. 초기 화면 실행
   ========================================== */

renderPart("one");
renderBooths("food");


/* ==========================================
   9. 스크롤 애니메이션
   ========================================== */

const observer = new IntersectionObserver(entries => {

 entries.forEach(e => {

  if(e.isIntersecting) {

   e.target.classList.add("visible");
   observer.unobserve(e.target);

  }

 });

},{threshold:.12});

document.querySelectorAll(".reveal").forEach(el => {
 observer.observe(el);
});

</script>
</body>
</html>
