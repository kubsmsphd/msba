# msba
Homepage for MSBA
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>MSBA | Korea University Business School</title>

<style>
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:80px}
body{
  margin:0;
  font-family:Arial,"Malgun Gothic",sans-serif;
  color:#20212a;
  word-break:keep-all;
}
a{text-decoration:none;color:inherit}
button{cursor:pointer;font:inherit}
.wrap{max-width:1350px;margin:auto;padding:0 7%}
header{
  background:white;
  position:sticky;
  top:0;
  z-index:100;
  border-bottom:1px solid #eee;
}
nav{
  display:flex;
  align-items:center;
  justify-content:space-between;
  height:82px;
}
.brand{display:flex;align-items:center;gap:15px}
.ku{
  font:bold 36px Georgia;
  color:#860028;
  border-right:1px solid #ccc;
  padding-right:15px;
}
.brand strong{font:bold 15px Georgia;display:block}
.brand small{font-size:10px;letter-spacing:1px;color:#666}
.links{display:flex;gap:30px;font-size:14px;font-weight:bold}
.links a:hover{color:#860028}
.menu{display:none;background:none;border:0;font-size:24px}

/* 건물 사진 자동 슬라이드 */
.hero{
  position:relative;
  isolation:isolate;
  background:#47091e;
  min-height:620px;
  overflow:hidden;
  display:flex;
  align-items:center;
  color:white;
}
.slide{
  position:absolute;
  inset:0;
  opacity:0;
  transition:opacity 1.5s ease-in-out;
  z-index:-3;
  overflow:hidden;
}
.slide.active{opacity:1}
.slide img{
  width:100%;
  height:100%;
  object-fit:cover;
  object-position:center;
  transform:scale(1);
}
.slide.active img{
  transform:scale(1.07);
  transition:transform 7s linear;
}
.hero::before{
  content:"";
  position:absolute;
  inset:0;
  z-index:-2;
  background:linear-gradient(
    90deg,
    rgba(35,3,15,.96) 0%,
    rgba(87,0,31,.84) 32%,
    rgba(92,0,35,.37) 65%,
    rgba(20,11,15,.16) 100%
  );
}
.hero::after{
  content:"";
  position:absolute;
  inset:0;
  z-index:-1;
  background:linear-gradient(0deg,#19000c77,transparent 40%);
}
.hero .wrap{width:100%;padding-top:90px;padding-bottom:120px}
.eyebrow{
  font-size:11px;
  letter-spacing:3px;
  font-weight:bold;
  color:#860028;
  margin-bottom:22px;
}
.hero .eyebrow{color:#f6d4dc}
h1{
  font:normal clamp(62px,8.2vw,112px)/1 Georgia;
  letter-spacing:-3px;
  margin:0 0 25px;
}
h1 em{color:#f9dce4}
.hero p{font-size:18px;color:white;line-height:1.9}
.actions{display:flex;gap:14px;flex-wrap:wrap;margin-top:35px}
.btn{
  border:1px solid #ffffffaa;
  padding:17px 25px;
  font-size:14px;
  font-weight:bold;
  display:inline-flex;
  gap:25px;
  transition:.25s;
}
.primary{background:white;color:#860028}
.btn:hover{background:#860028;color:white}
#network{
  position:absolute;
  inset:0;
  width:100%;
  height:100%;
  pointer-events:none;
  z-index:-1;
}
.controls{
  position:absolute;
  bottom:35px;
  right:7%;
  display:flex;
  align-items:center;
  gap:14px;
}
.controls button{
  width:40px;
  height:40px;
  background:#0003;
  border:1px solid #ffffff80;
  color:white;
  border-radius:50%;
  font-size:16px;
}
.controls button:hover{background:white;color:#860028}
.counter{font:18px Georgia;white-space:nowrap}
.track{width:85px;height:2px;background:#ffffff50}
#progress{height:100%;width:0;background:white}
#building{
  position:absolute;
  bottom:45px;
  left:7%;
  font-size:12px;
  letter-spacing:1px;
  color:#ffffffcc;
}

/* 주요 정보 */
.stats{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  padding:45px 0;
  border-bottom:1px solid #ddd;
}
.stat{text-align:center;border-right:1px solid #ddd}
.stat:last-child{border:0}
.stat b{
  font:normal clamp(30px,4vw,52px) Georgia;
  color:#860028;
}
.stat span{display:block;margin-top:8px;font-size:14px;color:#666}
section{padding:90px 0}
h2{
  font:normal clamp(36px,4.5vw,58px)/1.2 Georgia;
  margin:0 0 25px;
  letter-spacing:-1px;
}
h3{font-size:20px;line-height:1.6}
p{font-size:16px;line-height:1.9;color:#61616b}
.intro{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:60px;
  align-items:center;
}
.intro img{width:100%;height:340px;object-fit:cover}
.gray{background:#f5f5f6}
.cards{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
  margin-top:40px;
}
.card{
  background:white;
  border-top:3px solid #860028;
  padding:32px;
  transition:.3s;
}
.card:hover{transform:translateY(-6px);box-shadow:0 10px 25px #0001}
.card p{font-size:14px}
.num{font:italic 36px Georgia;color:#860028}
.dark{background:#171925;color:white}
.dark p{color:#c7c7d0}
.dark .eyebrow{color:#e5a2b6}
.project{
  border-top:1px solid #ffffff35;
  padding:24px 0;
  display:flex;
  gap:25px;
  align-items:center;
  line-height:1.7;
}
.project span{font:italic 26px Georgia;color:#e9a6ba}
.partners{
  display:flex;
  flex-wrap:wrap;
  gap:28px;
  margin-top:35px;
  color:#eee;
  font-weight:bold;
}
details{border-bottom:1px solid #ddd;padding:24px 0}
summary{cursor:pointer;font-weight:bold;list-style:none}
summary::after{content:"+";float:right;color:#860028;font-size:21px}
details[open] summary::after{content:"−"}
.apply{background:#860028;color:white;padding:65px 0}
.apply .wrap{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:24px;
  flex-wrap:wrap;
}
.apply h2{margin:0}
.apply p{color:#f0d0da}
footer{background:#12131a;color:white;padding:45px 0}
footer p{font-size:13px;color:#aaa}
.note{font-size:12px;color:#888}

@media(max-width:850px){
  nav{height:70px}
  .menu{display:block}
  .links{
    display:none;
    position:absolute;
    top:70px;
    left:0;
    right:0;
    flex-direction:column;
    background:white;
    padding:26px 7%;
  }
  .links.open{display:flex}
  .hero{min-height:560px}
  .hero::before{
    background:linear-gradient(90deg,#310011ed,#65002599,#25001155);
  }
  .hero p{font-size:15px}
  .hero .wrap{padding-top:75px;padding-bottom:145px}
  .controls{bottom:25px}
  #building{bottom:80px}
  .stats{grid-template-columns:1fr 1fr;row-gap:35px}
  .stat:nth-child(2){border:0}
  .intro,.cards{grid-template-columns:1fr;gap:25px}
  section{padding:60px 0}
  .brand strong{font-size:12px}
  .brand small{font-size:9px}
  .btn{padding:14px 17px;gap:12px}
}
@media(prefers-reduced-motion:reduce){
  *{transition:none!important;scroll-behavior:auto!important}
  .slide.active img{transform:none}
}
</style>
</head>

<body>
<header>
<nav class="wrap">
  <a class="brand" href="#home">
    <span class="ku">KU</span>
    <div>
      <strong>KOREA UNIVERSITY</strong>
      <small>BUSINESS SCHOOL · MSBA</small>
    </div>
  </a>
  <div class="links" id="links">
    <a href="#about">About</a>
    <a href="#curriculum">Curriculum</a>
    <a href="#capstone">Capstone</a>
    <a href="#faq">FAQ</a>
    <a href="#admissions" style="color:#860028">Admissions ↗</a>
  </div>
  <button class="menu" id="menu" aria-label="메뉴 열기">☰</button>
</nav>
</header>

<main id="home">

<div class="hero">

  <div class="slide active">
    <img src="https://biz.korea.ac.kr/images/sub/school_links_intro02.jpg"
         alt="LG-POSCO 경영관" fetchpriority="high">
  </div>

  <div class="slide">
    <img src="https://biz.korea.ac.kr/images/sub/school_links_intro03.jpg"
         alt="현대자동차경영관">
  </div>

  <div class="slide">
    <img src="https://biz.korea.ac.kr/images/sub/school_links_intro01.jpg"
         alt="경영본관">
  </div>

  <canvas id="network" aria-hidden="true"></canvas>

  <div class="wrap">
    <div class="eyebrow">KOREA UNIVERSITY BUSINESS SCHOOL</div>
    <h1>Business<br><em>Analytics</em></h1>
    <p>
      고려대학교 일반대학원 경영학과<br>
      Business Analytics 전공 석사과정
    </p>
    <div class="actions">
      <a class="btn primary" href="#about">전공 알아보기 →</a>
      <a class="btn" href="#admissions">입학 안내 ↗</a>
    </div>
  </div>

  <span id="building">LG-POSCO 경영관</span>

  <div class="controls">
    <span class="counter" id="counter">01 / 03</span>
    <div class="track"><div id="progress"></div></div>
    <button id="prev" aria-label="이전 사진">‹</button>
    <button id="pause" aria-label="일시정지">Ⅱ</button>
    <button id="next" aria-label="다음 사진">›</button>
  </div>
</div>

<div class="wrap">
  <div class="stats">
    <div class="stat"><b>1 Year</b><span>1년 집중 석사과정</span></div>
    <div class="stat"><b>6 Modules</b><span>모듈형 교육과정</span></div>
    <div class="stat"><b>32 Credits</b><span>총 이수학점</span></div>
    <div class="stat"><b>Capstone</b><span>기업 연계 프로젝트</span></div>
  </div>
  <p class="note">2026학년도 입학설명회 기준</p>
</div>

<section id="about">
<div class="wrap intro">
  <div>
    <div class="eyebrow">01 / ABOUT MSBA</div>
    <h2>Where Business<br>Meets Data.</h2>
    <h3>경영을 이해하고, 데이터로 답을 찾다.</h3>
    <p>
      고려대학교 Business Analytics 석사과정은 경영학적 사고와
      데이터 분석 역량을 함께 갖춘 인재를 양성합니다.
    </p>
    <p>
      1년간의 집중적인 교육과 실제 기업 데이터를 활용한
      산학협력 프로젝트를 통해 경영 의사결정에 필요한
      분석 역량을 키웁니다.
    </p>
  </div>
  <img src="https://biz.korea.ac.kr/images/sub/school_links_intro03.jpg"
       alt="고려대학교 현대자동차경영관" loading="lazy">
</div>
</section>

<section class="gray" id="curriculum">
<div class="wrap">
  <div class="eyebrow">02 / CURRICULUM</div>
  <h2>Learn. Analyze. Apply.</h2>
  <p>6개 모듈을 통해 데이터 분석의 기초부터 기업 현장 적용까지 학습합니다.</p>
  <div class="cards">
    <div class="card">
      <div class="num">01</div>
      <h3>Analytics Foundations</h3>
      <p>비즈니스 애널리틱스의 원리와 프로그래밍을 학습합니다.</p>
    </div>
    <div class="card">
      <div class="num">02</div>
      <h3>AI & Business</h3>
      <p>인공지능과 데이터 분석 기법을 다양한 경영 분야에 적용합니다.</p>
    </div>
    <div class="card">
      <div class="num">03</div>
      <h3>Capstone Project</h3>
      <p>기업의 실제 경영 과제를 분석하고 해결 방안을 제시합니다.</p>
    </div>
  </div>
</div>
</section>

<section class="dark" id="capstone">
<div class="wrap">
  <div class="eyebrow">03 / INDUSTRY COLLABORATION</div>
  <h2>Real Data.<br>Real Business Challenges.</h2>
  <p>기업과 협력하여 실제 데이터를 분석하고 경영 과제에 대한 해법을 제시합니다.</p>
  <div class="project">
    <span>01</span>
    고객 리뷰 분석을 통한 핵심 키워드 도출 및 대응 전략 수립
  </div>
  <div class="project">
    <span>02</span>
    LLM을 활용한 경영관리 데이터 분석 체계 개발
  </div>
  <p>과거 산학협력 기업</p>
  <div class="partners">
    <span>LG생활건강</span><span>LG CNS</span>
    <span>현대자동차</span><span>롯데멤버스</span>
    <span>GS리테일</span><span>우리카드</span><span>PwC</span>
  </div>
</div>
</section>

<section id="faq">
<div class="wrap">
  <div class="eyebrow">04 / FAQ</div>
  <h2>Frequently Asked Questions</h2>
  <details>
    <summary>비전공자도 지원할 수 있나요?</summary>
    <p>기존 입학설명회 기준으로 학부 전공과 관계없이 지원할 수 있습니다.
    해당 학년도 모집요강을 확인해 주세요.</p>
  </details>
  <details>
    <summary>교육과정은 어떻게 운영되나요?</summary>
    <p>1년간 6개 모듈로 운영되며 교과목 수강과 캡스톤 프로젝트를 병행합니다.</p>
  </details>
  <details>
    <summary>졸업논문을 작성해야 하나요?</summary>
    <p>Business Analytics 전공은 학위논문을 캡스톤 프로젝트로 대체합니다.</p>
  </details>
</div>
</section>

<div class="apply" id="admissions">
<div class="wrap">
  <div>
    <h2>Join KUBS MSBA.</h2>
    <p>모집 일정과 지원 자격을 확인해 보세요.</p>
  </div>
  <a class="btn primary" href="https://graduate.korea.ac.kr/"
     target="_blank" rel="noopener">대학원 입학 안내 ↗</a>
</div>
</div>
</main>

<footer>
<div class="wrap">
  <strong>KOREA UNIVERSITY BUSINESS SCHOOL</strong>
  <p>고려대학교 일반대학원 경영학과 Business Analytics 전공<br>
  02841 서울특별시 성북구 안암로 145</p>
</div>
</footer>

<script>
const slides = document.querySelectorAll('.slide');
const names = ['LG-POSCO 경영관','현대자동차경영관','경영본관'];
const reduced = matchMedia('(prefers-reduced-motion: reduce)').matches;

let current = 0;
let playing = !reduced;
let elapsed = 0;
let last = performance.now();
const duration = 5000;

const pauseButton = document.getElementById('pause');
const progress = document.getElementById('progress');

function showSlide(index){
  slides[current].classList.remove('active');
  current = (index + slides.length) % slides.length;
  slides[current].classList.add('active');
  document.getElementById('counter').textContent =
    String(current + 1).padStart(2,'0') + ' / 03';
  document.getElementById('building').textContent = names[current];
  elapsed = 0;
  progress.style.width = '0%';
}

function updateButton(){
  pauseButton.textContent = playing ? 'Ⅱ' : '▶';
  pauseButton.setAttribute('aria-label',playing ? '일시정지' : '자동 재생');
}

function tick(now){
  if(playing && !document.hidden){
    elapsed += Math.min(now - last, 100);
    if(elapsed >= duration) showSlide(current + 1);
    progress.style.width = (elapsed/duration*100) + '%';
  }
  last = now;
  requestAnimationFrame(tick);
}

document.getElementById('next').onclick = () => showSlide(current+1);
document.getElementById('prev').onclick = () => showSlide(current-1);
pauseButton.onclick = () => {
  playing = !playing;
  updateButton();
};

updateButton();
requestAnimationFrame(tick);

/* 모바일 터치 슬라이드 */
let touchX = 0;
const hero = document.querySelector('.hero');
hero.addEventListener('touchstart',e=>{
  touchX = e.changedTouches[0].clientX;
},{passive:true});
hero.addEventListener('touchend',e=>{
  const diff = touchX-e.changedTouches[0].clientX;
  if(Math.abs(diff)>60) showSlide(current+(diff>0?1:-1));
},{passive:true});

/* 모바일 메뉴 */
const links = document.getElementById('links');
document.getElementById('menu').onclick = () => links.classList.toggle('open');
links.onclick = () => links.classList.remove('open');

/* 데이터 웨이브 그래픽 */
const canvas = document.getElementById('network');
const ctx = canvas.getContext('2d');
let w,h;

function resize(){
  w = canvas.clientWidth;
  h = canvas.clientHeight;
  canvas.width = w*2;
  canvas.height = h*2;
  ctx.setTransform(2,0,0,2,0,0);
}

function wave(t){
  ctx.clearRect(0,0,w,h);
  for(let j=0;j<25;j++){
    ctx.beginPath();
    for(let i=0;i<=100;i++){
      const x = w*(.20+i*.008);
      const y = h*(.64+.13*Math.sin(i*.068+j*.08+t*.0003)
                 +.007*j+.06*Math.sin(i*.12-j*.09));
      ctx.lineTo(x,y);
      if(i%5===0 && j%4===0){
        ctx.fillStyle='rgba(255,220,235,.35)';
        ctx.fillRect(x,y,2,2);
      }
    }
    ctx.strokeStyle='rgba(255,200,225,.10)';
    ctx.lineWidth=1;
    ctx.stroke();
  }
  if(!reduced)requestAnimationFrame(wave);
}

resize();
wave(0);
window.addEventListener('resize',()=>{
  resize();
  if(reduced)wave(0);
});
</script>
</body>
</html>