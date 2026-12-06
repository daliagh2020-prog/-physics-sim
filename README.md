# -physics-sim
<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>مراجعة الشحنة الكهربائية</title>
<style>
:root{--bg:#f6f8fc;--card:#fff;--ink:#1f2a44;--mut:#64708a;--line:#dfe5f1;--acc:#2f5fbf;--accl:#e9f0ff;--ok:#1f9d6b;--okl:#e3f7ef;--bad:#d64545;--badl:#fdeaea;--warn:#b7791f;--warnl:#fff6e2}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Segoe UI",Tahoma,"Noto Naskh Arabic","Geeza Pro",Arial,sans-serif;line-height:1.7;font-size:16px}
.wrap{max-width:820px;margin:0 auto;padding:12px 14px 30px}
header{text-align:center;margin:6px 0 10px}
h1{font-size:22px;margin:4px 0 0}
.sub{color:var(--mut);font-size:13px}
.bar{height:9px;background:#e6ecf7;border-radius:99px;overflow:hidden;margin:10px 0 4px}
.bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,#5b8def,#3bbf8f);transition:width .35s}
.meta{display:flex;justify-content:space-between;font-size:13px;color:var(--mut)}
.tabs{display:flex;gap:6px;overflow-x:auto;padding:10px 0 6px;scrollbar-width:thin}
.tab{flex:0 0 auto;border:1.5px solid var(--line);background:#fff;border-radius:99px;padding:6px 13px;font:inherit;font-size:14px;color:var(--ink);cursor:pointer;white-space:nowrap}
.tab.on{background:var(--accl);border-color:var(--acc);font-weight:700}
.tab.done::after{content:" ✓";color:var(--ok);font-weight:700}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:16px 16px;margin-top:8px}
.q{font-size:17px;font-weight:600;margin:0 0 12px}
.qn{color:var(--mut);font-size:13px;margin-bottom:4px}
.opts{display:grid;gap:8px}
.opt{display:block;width:100%;text-align:right;font:inherit;font-size:16px;border:1.5px solid var(--line);background:#fff;border-radius:12px;padding:10px 14px;cursor:pointer;color:var(--ink)}
.opt:hover:not(:disabled){border-color:var(--acc);background:#f6f9ff}
.opt.ok{border-color:var(--ok);background:var(--okl);font-weight:700}
.opt.bad{border-color:var(--bad);background:var(--badl)}
.opt:disabled{cursor:default}
.tf{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.tf .opt{text-align:center;font-size:18px;font-weight:700}
.fb{margin-top:12px;padding:10px 12px;border-radius:12px;font-size:15px}
.fb.ok{background:var(--okl);color:#136b49}.fb.bad{background:var(--badl);color:#9c2b2b}
.nav{display:flex;justify-content:space-between;gap:8px;margin-top:14px}
.btn{font:inherit;font-size:15px;border:0;border-radius:11px;padding:9px 18px;cursor:pointer;background:var(--acc);color:#fff}
.btn.ghost{background:#fff;color:var(--ink);border:1.5px solid var(--line)}
.btn:disabled{opacity:.4;cursor:default}
.flip{perspective:900px;height:190px;margin-top:4px;cursor:pointer}
.flip>div{position:relative;width:100%;height:100%;transition:transform .5s;transform-style:preserve-3d}
.flip.f>div{transform:rotateY(180deg)}
.face{position:absolute;inset:0;backface-visibility:hidden;border-radius:16px;display:flex;align-items:center;justify-content:center;text-align:center;padding:16px;font-size:19px;font-weight:600}
.front{background:var(--accl);border:1.5px solid #b9c9ea;color:#1c3f8f;font-size:24px}
.back{white-space:pre-line;background:var(--warnl);border:1.5px solid #f1dfb4;transform:rotateY(180deg);font-size:17px;font-weight:500}
.hint{color:var(--mut);font-size:13px;text-align:center;margin-top:6px}
.match{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.col{display:grid;gap:8px;align-content:start}
.m{font:inherit;font-size:14.5px;text-align:right;border:1.5px solid var(--line);background:#fff;border-radius:11px;padding:9px 10px;cursor:pointer;color:var(--ink)}
.m.sel{border-color:var(--acc);background:var(--accl)}
.m.done{border-color:var(--ok);background:var(--okl);cursor:default}
.m.wrong{border-color:var(--bad);background:var(--badl)}
.reason{border:1px solid var(--line);border-radius:12px;padding:10px 12px;margin-top:10px;background:#fff}
.ans{display:none;margin-top:8px;background:var(--okl);border-radius:10px;padding:8px 10px;color:#136b49;font-size:15px}
.ans.show{display:block}
.score{text-align:center}
.big{font-size:46px;font-weight:800;color:var(--acc);line-height:1.1}
.rows{margin:12px 0;display:grid;gap:6px;text-align:right}
.rw{display:flex;justify-content:space-between;background:#f3f6fc;border-radius:10px;padding:7px 12px;font-size:15px}
.sim{display:inline-block;margin-top:10px;color:var(--acc);font-weight:700;text-decoration:none;border:1.5px solid var(--acc);border-radius:11px;padding:8px 16px}
.pm{color:#d6307a;font-weight:700}.nm{color:#1a6fd1;font-weight:700}
</style>
</head>
<body>
<div class="wrap">
<header>
 <h1>مراجعة درس الشحنة الكهربائية</h1>
 <div class="sub">الفيزياء ٣ – الكهرباء الساكنة</div>
 <div class="bar"><i id="pb"></i></div>
 <div class="meta"><span id="pt">أجبتِ عن 0 من 0</span><span id="sc">الدرجة: 0</span></div>
</header>
<div class="tabs" id="tabs"></div>
<div id="view"></div>
</div>
<script>
(function(){
var DATA={
cards:[
["الكهرباء الساكنة","دراسة الشحنات الكهربائية التي تتجمع وتُحتجز في مكان ما."],
["الذرة المتعادلة","ذرة عدد الشحنات الموجبة فيها (البروتونات) يساوي عدد الشحنات السالبة (الإلكترونات)."],
["الجسيم الذي ينتقل عند الشحن","الإلكترونات هي التي تنتقل، أما البروتونات فمحتجزة داخل النواة."],
["الجسم الموجب الشحنة","جسم فقد إلكترونات، فصار عدد بروتوناته أكبر من عدد إلكتروناته."],
["الجسم السالب الشحنة","جسم اكتسب إلكترونات، فصار عدد إلكتروناته أكبر من عدد بروتوناته."],
["أمثلة على مواد مشحونة","أمثلة على مواد تُشحن بشحنة موجبة: الزجاج والصوف.\nأمثلة على مواد تُشحن بشحنة سالبة: المطاط والبلاستيك."],
["الموصل","مادة تسمح للشحنات بالانتقال خلالها بسهولة، مثل الفلزات (النحاس والألمنيوم)."],
["العازل","مادة لا تنتقل الشحنات خلالها بسهولة، مثل المطاط والبلاستيك."]
],
tf:[
["عند دلك البالون بالصوف يكتسب البالون شحنة سالبة ويكتسب الصوف شحنة موجبة.",true,"انتقلت الإلكترونات من الصوف إلى البالون."],
["يتم الشحن بانتقال البروتونات من الذرة وإليها.",false,"الذي ينتقل هو الإلكترونات، أما البروتونات فمحتجزة في النواة."],
["تكون الذرة متعادلة عندما تتساوى الشحنة الموجبة في النواة مع الشحنة السالبة للإلكترونات.",true,"عدد البروتونات يساوي عدد الإلكترونات."],
["يُشحن المطاط والبلاستيك عادةً بالشحنة السالبة.",true,"لأنهما يكتسبان إلكترونات عند دلكهما."],
["يُشحن الزجاج والصوف عادةً بالشحنة الموجبة.",true,"لأنهما يفقدان إلكترونات عند دلكهما."],
["المادة العازلة تسمح للشحنات بالانتقال خلالها بسهولة.",false,"هذه صفة الموصل، أما العازل فلا تنتقل الشحنات خلاله بسهولة."],
["الفلزات موصلات جيدة للكهرباء.",true,"لأنها تحتوي إلكترونات حرة تنتقل بسهولة."]
],
mcq:[
["إحدى المواد التالية تُشحن عادةً بالشحنة الموجبة:",["الصوف والبلاستيك","الزجاج والصوف","الزجاج والمطاط","المطاط والبلاستيك"],1,"الزجاج والصوف يفقدان إلكترونات عند الدلك فيُشحنان بشحنة موجبة."],
["عملية اكتساب الجسم للشحنة أو فقدها تعني انتقال:",["البروتونات","الإلكترونات","النيوترونات","الميزونات"],1,"الإلكترونات هي الجسيمات القابلة للانتقال."],
["الذرات التي تكتسب إلكترونًا أو أكثر تصبح:",["موجبة الشحنة","سالبة الشحنة","متعادلة الشحنة","متجانسة"],1,"زاد عدد الإلكترونات على عدد البروتونات فصارت سالبة."],
["جسم عدد البروتونات فيه أكبر من عدد الإلكترونات، فشحنته:",["موجبة","سالبة","متعادلة","صفر دائمًا"],0,"فقد الجسم إلكترونات فصار موجب الشحنة."],
["تكون الذرة متعادلة عندما:",["يزيد عدد البروتونات على الإلكترونات","يزيد عدد الإلكترونات على البروتونات","يتساوى عدد البروتونات والإلكترونات","تنعدم النواة"],2,"الشحنة الموجبة في النواة تساوي الشحنة السالبة للإلكترونات."],
["عند دلك البالون بالصوف يصبح البالون:",["موجب الشحنة","سالب الشحنة","متعادلًا","موصلًا"],1,"اكتسب البالون إلكترونات من الصوف."]
],
match:[
["الكهرباء الساكنة","دراسة الشحنات الكهربائية التي تتجمع وتُحتجز في مكان ما"],
["الجسم المتعادل","عدد الشحنات الموجبة فيه يساوي عدد الشحنات السالبة"],
["العازل","مادة لا تنتقل الشحنة خلالها بسهولة"],
["الموصل","مادة تسمح بانتقال الشحنات خلالها بسهولة"],
["الجسم الموجب الشحنة","جسم فقد إلكترونات"]
]
};

function shuffle(a){a=a.slice();for(var i=a.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1));var t=a[i];a[i]=a[j];a[j]=t}return a}
var SEC=[{id:'cards',name:'بطاقات المفاهيم'},{id:'tf',name:'صح أم خطأ'},{id:'mcq',name:'اختيار من متعدد'},{id:'match',name:'مصطلحات'},{id:'res',name:'النتيجة'}];
var st,cur='cards';
function init(){
  st={tf:{i:0,ans:{}},mcq:{i:0,ans:{},ord:{}},match:{ans:{},fin:{},tried:{},wrong:null,sel:null,order:shuffle(DATA.match.map(function(_,i){return i}))},cards:{i:0,seen:{}}};
  DATA.mcq.forEach(function(q,k){st.mcq.ord[k]=shuffle(q[1].map(function(_,i){return i}))});
  st.tf.ord=shuffle(DATA.tf.map(function(_,i){return i}));
  st.mcq.q=shuffle(DATA.mcq.map(function(_,i){return i}));
}
function totals(){
  var tot=DATA.tf.length+DATA.mcq.length+DATA.match.length, done=0,sc=0;
  Object.keys(st.tf.ans).forEach(function(k){done++; if(st.tf.ans[k].ok)sc++});
  Object.keys(st.mcq.ans).forEach(function(k){done++; if(st.mcq.ans[k].ok)sc++});
  Object.keys(st.match.ans).forEach(function(k){done++; if(st.match.ans[k])sc++});
  return {tot:tot,done:done,sc:sc};
}
function secDone(id){
  if(id==='tf')return Object.keys(st.tf.ans).length===DATA.tf.length;
  if(id==='mcq')return Object.keys(st.mcq.ans).length===DATA.mcq.length;
  if(id==='match')return Object.keys(st.match.ans).length===DATA.match.length;
  if(id==='cards')return Object.keys(st.cards.seen).length===DATA.cards.length;
  return false;
}
function renderTabs(){
  var h='';
  SEC.forEach(function(s){h+='<button class="tab'+(cur===s.id?' on':'')+(secDone(s.id)?' done':'')+'" data-t="'+s.id+'">'+s.name+'</button>'});
  document.getElementById('tabs').innerHTML=h;
  var t=totals();
  document.getElementById('pb').style.width=(t.done/t.tot*100)+'%';
  document.getElementById('pt').textContent='أجبتِ عن '+t.done+' من '+t.tot;
  document.getElementById('sc').textContent='الدرجة: '+t.sc;
}
function go(id){cur=id;render();window.scrollTo({top:0,behavior:'smooth'})}
function render(){
  renderTabs();
  var v=document.getElementById('view');
  if(cur==='cards')v.innerHTML=vCards();
  else if(cur==='tf')v.innerHTML=vTF();
  else if(cur==='mcq')v.innerHTML=vMCQ();
  else if(cur==='match')v.innerHTML=vMatch();
  else v.innerHTML=vRes();
}
function nav(prev,next,nextLabel){
  return '<div class="nav"><button class="btn ghost" data-a="prev"'+(prev?'':' disabled')+'>السابق</button><button class="btn" data-a="next"'+(next?'':' disabled')+'>'+(nextLabel||'التالي')+'</button></div>';
}
function vCards(){
  var i=st.cards.i,c=DATA.cards[i];
  return '<div class="card"><div class="qn">بطاقة '+(i+1)+' من '+DATA.cards.length+'</div>'+
   '<div class="flip" id="flip"><div><div class="face front">'+c[0]+'</div><div class="face back">'+c[1]+'</div></div></div>'+
   '<div class="hint">اضغطي على البطاقة لقلبها</div>'+nav(i>0,true,i===DATA.cards.length-1?'إلى صح أم خطأ':'التالي')+'</div>';
}
function vTF(){
  var i=st.tf.i,k=st.tf.ord[i],q=DATA.tf[k],a=st.tf.ans[k];
  var h='<div class="card"><div class="qn">السؤال '+(i+1)+' من '+DATA.tf.length+'</div><p class="q">'+q[0]+'</p><div class="tf">';
  [true,false].forEach(function(val){
    var cls='opt'; if(a){ if(val===q[1])cls+=' ok'; else if(val===a.val)cls+=' bad'; }
    h+='<button class="'+cls+'" data-v="'+val+'"'+(a?' disabled':'')+'>'+(val?'✔ صح':'✘ خطأ')+'</button>';
  });
  h+='</div>';
  if(a)h+='<div class="fb '+(a.ok?'ok':'bad')+'">'+(a.ok?'إجابة صحيحة! ':'إجابة غير صحيحة. ')+q[2]+'</div>';
  return h+nav(i>0,a&&true,i===DATA.tf.length-1?'إلى الاختيار من متعدد':'التالي')+'</div>';
}
function vMCQ(){
  var i=st.mcq.i,k=st.mcq.q[i],q=DATA.mcq[k],a=st.mcq.ans[k],ord=st.mcq.ord[k];
  var h='<div class="card"><div class="qn">السؤال '+(i+1)+' من '+DATA.mcq.length+'</div><p class="q">'+q[0]+'</p><div class="opts">';
  ord.forEach(function(oi,pos){
    var cls='opt'; if(a){ if(oi===q[2])cls+=' ok'; else if(oi===a.pick)cls+=' bad'; }
    h+='<button class="'+cls+'" data-o="'+oi+'"'+(a?' disabled':'')+'>'+'أبجد'.charAt(pos)+') '+q[1][oi]+'</button>';
  });
  h+='</div>';
  if(a)h+='<div class="fb '+(a.ok?'ok':'bad')+'">'+(a.ok?'إجابة صحيحة! ':'الإجابة الصحيحة: '+q[1][q[2]]+'. ')+q[3]+'</div>';
  return h+nav(i>0,a&&true,i===DATA.mcq.length-1?'إلى المصطلحات':'التالي')+'</div>';
}
function vMatch(){
  var h='<div class="card"><p class="q">وصّلي كل مصطلح بتعريفه: اضغطي على مصطلح ثم على تعريفه.</p><div class="match"><div class="col">';
  DATA.match.forEach(function(m,i){
    var d=!!(st.match.fin&&st.match.fin[i]); var cls='m'+(d?' done':'')+(st.match.sel===i?' sel':'');
    h+='<button class="'+cls+'" data-l="'+i+'">'+m[0]+'</button>';
  });
  h+='</div><div class="col">';
  st.match.order.forEach(function(i){
    var d=!!(st.match.fin&&st.match.fin[i]); var cls='m'+(d?' done':'')+(st.match.wrong===i?' wrong':'');
    h+='<button class="'+cls+'" data-r="'+i+'">'+DATA.match[i][1]+'</button>';
  });
  h+='</div></div><div class="fb" style="display:none" id="mfb"></div>'+nav(true,true,'عرض النتيجة')+'</div>';
  return h;
}
function vRes(){
  var t=totals(), pct=Math.round(t.sc/t.tot*100);
  var msg=t.done<t.tot?'لم تكملي كل الأسئلة بعد. أجبتِ عن '+t.done+' من '+t.tot+'.':(pct>=90?'ممتاز! أنتِ متمكنة من الدرس.':(pct>=70?'جيد جدًا، راجعي الأسئلة التي أخطأتِ فيها.':'تحتاجين مراجعة أخرى، أعيدي بطاقات المفاهيم ثم حاولي مجددًا.'));
  function cnt(o){var s=0,n=0;Object.keys(o).forEach(function(k){n++; var v=o[k]; if(v===true||(v&&v.ok))s++});return s}
  return '<div class="card score"><div class="big" dir="ltr">'+t.sc+' / '+t.tot+'</div><div>'+pct+'%</div><p>'+msg+'</p>'+
   '<div class="rows"><div class="rw"><span>صح أم خطأ</span><b dir="ltr">'+cnt(st.tf.ans)+' / '+DATA.tf.length+'</b></div>'+
   '<div class="rw"><span>اختيار من متعدد</span><b dir="ltr">'+cnt(st.mcq.ans)+' / '+DATA.mcq.length+'</b></div>'+
   '<div class="rw"><span>المصطلحات</span><b dir="ltr">'+cnt(st.match.ans)+' / '+DATA.match.length+'</b></div></div>'+
   '<button class="btn" id="again">إعادة المراجعة من جديد</button></div>';
}
document.getElementById('tabs').addEventListener('click',function(e){var b=e.target.closest('.tab');if(b)go(b.dataset.t)});
document.getElementById('view').addEventListener('click',function(e){
  var el=e.target.closest('button,.flip'); if(!el)return;
  if(el.id==='flip'||el.classList.contains('flip')){ el.classList.toggle('f'); st.cards.seen[st.cards.i]=1; renderTabs(); return; }
  if(el.id==='again'){init();go('cards');return}
  var a=el.dataset.a;
  if(a){
    var order=['cards','tf','mcq','match','res'];
    if(cur==='cards'){ if(a==='prev'&&st.cards.i>0){st.cards.i--;render()} else if(a==='next'){ if(st.cards.i<DATA.cards.length-1){st.cards.i++;render()}else go('tf') } return;}
    if(cur==='tf'){ if(a==='prev'&&st.tf.i>0){st.tf.i--;render()} else if(a==='next'){ if(st.tf.i<DATA.tf.length-1){st.tf.i++;render()}else go('mcq') } return;}
    if(cur==='mcq'){ if(a==='prev'&&st.mcq.i>0){st.mcq.i--;render()} else if(a==='next'){ if(st.mcq.i<DATA.mcq.length-1){st.mcq.i++;render()}else go('match') } return;}
    var idx=order.indexOf(cur); go(order[Math.max(0,Math.min(order.length-1,idx+(a==='next'?1:-1)))]); return;
  }
  if(cur==='tf'&&el.dataset.v!==undefined){ var k=st.tf.ord[st.tf.i],val=el.dataset.v==='true'; st.tf.ans[k]={val:val,ok:val===DATA.tf[k][1]}; render(); return;}
  if(cur==='mcq'&&el.dataset.o!==undefined){ var k2=st.mcq.q[st.mcq.i],pick=+el.dataset.o; st.mcq.ans[k2]={pick:pick,ok:pick===DATA.mcq[k2][2]}; render(); return;}
  if(cur==='match'){
    if(el.dataset.l!==undefined){ var i=+el.dataset.l; if(st.match.fin&&st.match.fin[i])return; st.match.sel=i; st.match.wrong=null; render(); return;}
    if(el.dataset.r!==undefined){ var r=+el.dataset.r; if((st.match.fin&&st.match.fin[r])||st.match.sel===null)return;
      var l=st.match.sel; st.match.tried=st.match.tried||{}; st.match.fin=st.match.fin||{};
      if(l===r){ st.match.ans[l]=!st.match.tried[l]; st.match.fin[l]=true; st.match.sel=null; st.match.wrong=null; }
      else { st.match.tried[l]=true; st.match.wrong=r; }
      render(); return; }
  }
});
init(); render();
})();
</script>
</body>
</html>
