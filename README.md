<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Expedição Saber</title>
<meta name="claude:search" content="Jogo educativo de navegador em português para alunos do 3º ao 8º ano. Três mini jogos de ação: atirar em meteoros de matemática, pescar palavras e separar itens de ciências. A série pode ser trocada a qualquer momento.">
<style>
:root{box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0);--bg:#e8f6fb;--tx:#10243f;--card:#fff;color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0d1b30;--tx:#eef6ff;--card:#182c4a;color-scheme:dark}}
:root[data-theme=dark]{--bg:#0d1b30;--tx:#eef6ff;--card:#182c4a;color-scheme:dark}
*{box-sizing:inherit}html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--tx);font:16px "Trebuchet MS",system-ui,sans-serif;display:flex;flex-direction:column;max-width:720px;margin:auto}
button,select{font:inherit;font-weight:700;border:0;border-radius:12px;padding:10px 14px;cursor:pointer;background:var(--card);color:var(--tx);box-shadow:0 3px 0 #0004}
input{font:inherit;padding:10px;border-radius:12px;border:2px solid #789;background:var(--card);color:var(--tx)}
#menu{padding:20px;overflow:auto}h1{font-size:2.2rem;margin:8px 0}
.m{display:block;width:100%;text-align:left;margin:14px 0;padding:18px;color:#fff;font-size:1.25rem}.m small{display:block;font-weight:400;font-size:.9rem}
#game{display:none;flex:1;flex-direction:column;min-height:0;padding:8px}
#hud{display:flex;justify-content:space-between;align-items:center;gap:6px}
#goal{text-align:center;font-weight:700;font-size:1.3rem;margin:8px}
#area{flex:1;position:relative;overflow:hidden;border-radius:18px;background:#102a52;color:#fff;touch-action:none;min-height:240px}
.o{position:absolute;transform:translate(-50%,-50%);white-space:nowrap;font-weight:700;text-align:center;user-select:none}
#msg{min-height:3.2em;text-align:center;margin:8px}
#ctl{display:flex;gap:8px}#ctl button{flex:1;padding:16px 6px}
#over{position:absolute;inset:0;display:none;place-content:center;text-align:center;background:#000b;gap:12px;z-index:5;padding:16px}
</style>
</head>
<body>
<div id="menu">
<h1>🧭 Expedição Saber</h1>
<label>Minha série: <select id="grade"></select></label>
<p><input id="nome" maxlength="16" placeholder="Seu nome de player" aria-label="Seu nome"> <button id="share">📤 Copiar minha pontuação</button></p>
<button class="m" style="background:#6a3fc4" data-g="meteor">☄️ Caça-Meteoros<small>Matemática: pilote a nave e acerte a resposta.</small></button>
<button class="m" style="background:#007a8a" data-g="fish">🎣 Pescaria de Palavras<small>Português: toque só nos peixes certos.</small></button>
<button class="m" style="background:#b4501e" data-g="sort">📦 Esteira do Cientista<small>Ciências: mande cada item para o lado certo.</small></button>
<button class="m" style="background:#27763a" data-g="snake">🐍 Cobrinha do Inglês<small>Coma a tradução certa.</small></button>
<button class="m" style="background:#a12d63" data-g="memo">🧠 Memória Bilíngue<small>Ache os pares em inglês e português.</small></button>
<button class="m" style="background:#345bb5" data-g="time">⏳ Máquina do Tempo<small>História: toque do mais antigo ao mais novo.</small></button>
<div id="rbox"><h2>🏆 Ranking online</h2><p id="rstat">Carregando…</p><ol id="rank"></ol></div>
</div>
<div id="game">
<div id="hud"><button id="back">⬅ Menu / série</button><b id="stats"></b></div>
<div id="goal"></div>
<div id="area"><div id="over"></div></div>
<div id="msg" aria-live="polite"></div>
<div id="ctl"></div>
</div>
<script>
// COLOQUE O LINK DO SEU SITE ENTRE AS ASPAS (se deixar vazio, usa o endereço da página)
const LINK_DO_JOGO='';
const $=s=>document.querySelector(s),area=$('#area');
const R=(a,b)=>a+Math.floor(Math.random()*(b-a+1)),P=a=>a[R(0,a.length-1)];
const store={get(k){try{return localStorage.getItem(k)}catch(e){return null}},set(k,v){try{localStorage.setItem(k,v)}catch(e){}}};
const sel=$('#grade');for(let i=3;i<=8;i++)sel.add(new Option(i+'º ano',i));
sel.value=store.get('serie')||3;sel.onchange=()=>store.set('serie',sel.value);

function math(g){let a=R(2,9),b=R(2,9),c=R(2,9);
if(g==3)return P([[`${a*5} + ${b*3}`,a*5+b*3],[`${a*6} − ${b}`,a*6-b],[`${c} × 3`,c*3]]);
if(g==4)return P([[`${a} × ${b}`,a*b],[`${a*b} ÷ ${a}`,b]]);
if(g==5)return P([[`${a} + ${b} × ${c}`,a+b*c],[`1/${a} de ${a*b}`,b]]);
if(g==6)return P([[`10% de ${a*10}`,a],[`${a}²`,a*a],[`25% de ${a*4}`,a]]);
if(g==7)return P([[`−${a} + ${b}`,b-a],[`x + ${a} = ${b}. x?`,b-a],[`(−${a}) × ${b}`,-a*b]]);
return P([[`${a}x + ${b} = ${a*c+b}. x?`,c],[`√${a*a} + ${b}`,a+b],[`2³ + ${a}`,8+a]])}
// [regra, certos, errados]
const words={
3:['substantivos (nomes de coisas, seres, lugares)','gato escola bola Brasil flor menino casa rio','correr bonito pular feliz comer azul'],
4:['verbos (ações)','correr pular estudar dormir cantar escrever nadar sorrir','mesa azul feliz livro alto sapato'],
5:['adjetivos (características)','bonito alto veloz gentil azul corajoso macio frio','mesa correr janela ontem nós cantar'],
6:['proparoxítonas (antepenúltima sílaba forte)','lâmpada médico árvore pássaro música mágico sílaba ônibus','café mesa janela amor papel táxi sofá'],
7:['advérbios','ontem sempre nunca rapidamente aqui muito talvez longe','casa bonito nós correr porém livro'],
8:['conjunções','mas porque embora porém portanto pois contudo conforme','ontem nós lindo sobre correr aqui']};
// [pergunta, lado A, itens A, lado B, itens B]
const sorts={
3:['O animal tem coluna vertebral?','Vertebrado','cachorro,sapo,tubarão,galinha,cobra,cavalo','Invertebrado','aranha,minhoca,polvo,borboleta,caracol,água-viva'],
4:['Mamífero ou ave?','Mamífero','baleia,morcego,golfinho,leão,vaca','Ave','pinguim,avestruz,coruja,galinha,beija-flor'],
5:['A fonte de energia é renovável?','Renovável','sol,vento,água dos rios,biomassa,marés','Não renovável','petróleo,carvão mineral,gás natural,urânio,gasolina'],
6:['A mistura é homogênea ou heterogênea?','Homogênea','água + sal dissolvido,água + álcool,vinagre,aço,ar filtrado','Heterogênea','água + óleo,água + areia,granito,salada,feijão + arroz'],
7:['A doença é causada por vírus ou bactéria?','Vírus','gripe,dengue,sarampo,catapora,raiva','Bactéria','tuberculose,cólera,tétano,leptospirose,coqueluche'],
8:['Transformação física ou química?','Física','gelo derretendo,papel rasgado,água fervendo,vidro quebrando,açúcar dissolvendo','Química','ferro enferrujando,papel queimando,leite azedando,bolo assando,fruta apodrecendo']};

let S=null;
function el(t,x,y,size,bg){const d=document.createElement('div');d.className='o';d.textContent=t;d.style.fontSize=size+'px';if(bg){d.style.background=bg;d.style.padding='10px 14px';d.style.borderRadius='40px'}area.appendChild(d);const o={d,x,y};place(o);return o}
function place(o){o.d.style.left=o.x+'px';o.d.style.top=o.y+'px'}
function drop(o){o.d.remove();S.objs=S.objs.filter(q=>q!==o)}
function hud(){$('#stats').textContent=`⭐ ${S.pts}  🏆 ${S.best}  🚀 fase ${lv()}  ${'❤️'.repeat(S.life)}`}
const lv=()=>1+Math.floor(S.pts/6),say=t=>$('#msg').textContent=t;
function hit(ok,info){if(ok){S.pts++;if(S.pts>S.best){S.best=S.pts;store.set(S.key,S.best)}say('✅ '+info)}else{S.life--;say('❌ '+info)}hud();if(S.life<1)save();if(S.life<1){S.run=false;const o=$('#over');o.style.display='grid';o.innerHTML=`<h2>Fim da expedição!</h2><p>Você fez ${S.pts} ⭐</p><button id="sendpts">📤 Copiar pontuação</button><button id="again">Jogar de novo</button>`;$('#again').onclick=()=>start(S.mode)}}

function start(mode){
const g=+sel.value,key=mode+g;
[...area.querySelectorAll('.o')].forEach(e=>e.remove());$('#over').style.display='none';
$('#menu').style.display='none';$('#game').style.display='flex';
S={mode,g,key,best:+store.get(key)||0,pts:0,life:3,objs:[],shots:[],t:0,run:true,W:area.clientWidth,H:area.clientHeight,dir:0};
const c=$('#ctl');c.innerHTML='';hud();
const btn=(t,f)=>{const b=document.createElement('button');b.textContent=t;b.onclick=f;c.appendChild(b);return b};
if(mode=='meteor'){S.ship=el('🚀',S.W/2,S.H-35,40);S.ship.d.style.rotate='-45deg';
 for(const[t,d]of[['◀',-1],['▶',1]]){const b=btn(t);b.onpointerdown=()=>S.dir=d;b.onpointerup=b.onpointerleave=b.onpointercancel=()=>S.dir=0}
 btn('🔥 Atirar',fire);say('Mova com ◀ ▶, setas ou o dedo. Atire com espaço ou 🔥.');wave()}
if(mode=='fish'){$('#goal').textContent=g+'º ano: pesque '+words[g][0];say('Toque só nos peixes certos. Deixe os outros passarem.')}
if(mode=='sort'){const s=sorts[g];$('#goal').textContent=s[0];btn('⬅ '+s[1],()=>send(0));btn(s[3]+' ➡',()=>send(1));say('Use os botões ou as setas antes que o item caia.')}
extra(mode,g,btn);
}
function wave(){S.objs.slice().forEach(drop);const[q,a]=math(S.g);S.q=q;S.a=a;$('#goal').textContent=q+(q.includes('?')?'':' = ?');
const set=new Set([a]);while(set.size<4)set.add(a+R(-6,6));
[...set].sort(()=>Math.random()-.5).forEach((n,i)=>{const o=el(n,S.W*(i+.5)/4,30-R(0,30),22,'#8a5a44');o.n=n;S.objs.push(o)})}
function fire(){if(S&&S.run&&S.mode=='meteor'&&S.shots.length<2)S.shots.push(el('🔺',S.ship.x,S.ship.y-30,18))}
function send(side){if(!S.run||S.mode!='sort'||!S.objs[0])return;const o=S.objs[0],s=sorts[S.g];drop(o);hit(side==o.side,`${o.name}: ${s[o.side?3:1]}.`)}

let last=0;
function loop(now){const dt=Math.min((now-last)/1000,.05);last=now;requestAnimationFrame(loop);
if(!S||!S.run)return;S.W=area.clientWidth;S.H=area.clientHeight;if(S.ship)S.ship.y=S.H-35;const speed=1+(lv()-1)*.15;
if(S.mode=='meteor'){S.ship.x=Math.max(25,Math.min(S.W-25,S.ship.x+S.dir*320*dt));place(S.ship);
 for(const b of S.shots.slice()){b.y-=480*dt;place(b);const m=S.objs.find(o=>Math.abs(o.x-b.x)<34&&Math.abs(o.y-b.y)<28);
  if(m||b.y<0){b.d.remove();S.shots.splice(S.shots.indexOf(b),1)}
  if(m){const ok=m.n===S.a;drop(m);hit(ok,ok?`${S.q} → ${S.a}`:`${m.n} não é a resposta. Tente outro!`);if(ok&&S.run)wave();break}}
 for(const o of S.objs){o.y+=28*speed*dt;place(o)}
 if(S.run&&S.objs.some(o=>o.y>S.H-70)){hit(false,`O meteoro chegou! ${S.q} → ${S.a}`);if(S.run)wave()}}
if(S.mode=='fish'){S.t-=dt;if(S.t<=0){S.t=1.5/speed;const w=words[S.g],ok=Math.random()<.55,name=P(w[ok?1:2].split(' ')),left=Math.random()<.5;
  const o=el('🐟 '+name,left?-70:S.W+70,R(30,S.H-30),18,'#0d7f91');o.ok=ok;o.name=name;o.v=(left?1:-1)*R(60,90);S.objs.push(o);
  o.d.onpointerdown=()=>{if(!S.run)return;drop(o);hit(o.ok,`“${name}” ${o.ok?'faz':'não faz'} parte: ${w[0]}.`)}}
 for(const o of S.objs.slice()){o.x+=o.v*speed*dt;place(o);if(o.x<-90||o.x>S.W+90)drop(o)}}
if(S.mode=='snake')snake(dt);
if(S.mode=='sort'){if(!S.objs[0]){const s=sorts[S.g],side=R(0,1),name=P(s[side?4:2].split(','));const o=el('📦 '+name,S.W/2,0,19,'#a9571f');o.side=side;o.name=name;S.objs.push(o)}
 const o=S.objs[0];o.y+=55*speed*dt;place(o);if(o.y>S.H-20){drop(o);hit(false,`Caiu! ${o.name}: ${sorts[S.g][o.side?3:1]}.`)}}
}
requestAnimationFrame(loop);

const en=['dog=cachorro,cat=gato,sun=sol,book=livro,red=vermelho,house=casa','apple=maçã,water=água,school=escola,green=verde,bird=pássaro,milk=leite','mother=mãe,chair=cadeira,window=janela,friend=amigo,happy=feliz,rain=chuva','breakfast=café da manhã,kitchen=cozinha,teacher=professor,always=sempre,cheap=barato,city=cidade','yesterday=ontem,bought=comprou,library=biblioteca,dangerous=perigoso,weather=clima,between=entre','although=embora,improve=melhorar,knowledge=conhecimento,environment=meio ambiente,actually=na verdade,achieve=alcançar'];
const hist=['Portugueses chegam ao Brasil|1500;Independência do Brasil|1822;Abolição da escravidão|1888;Proclamação da República|1889','Tratado de Tordesilhas|1494;Fundação de Salvador|1549;Família real chega ao Brasil|1808;Independência do Brasil|1822','Invenção da escrita|cerca de 3200 a.C.;Grande Pirâmide de Gizé|cerca de 2560 a.C.;Queda de Roma|476;Colombo chega à América|1492','Grande Pirâmide de Gizé|cerca de 2560 a.C.;Primeiros Jogos Olímpicos|776 a.C.;Início do Império Romano|27 a.C.;Queda de Roma|476','Queda de Constantinopla|1453;Colombo chega à América|1492;Reforma de Lutero|1517;Revolução Gloriosa|1688','Independência dos EUA|1776;Revolução Francesa|1789;Independência do Haiti|1804;Independência do Brasil|1822'];
const mix=a=>a.sort(()=>Math.random()-.5);
function extra(mode,g,btn){const pairs=en[g-3].split(',').map(x=>x.split('='));
const grid=(t,i,n,cols)=>{const o=el(t,0,0,15,'#1f6f9f');o.d.style.left=100*(i%cols+.5)/cols+'%';o.d.style.top=100*(Math.floor(i/cols)+.5)/Math.ceil(n/cols)+'%';return o};
if(mode=='memo'){S.life=8;hud();let open=null,lock=false,left=pairs.length;const run=S;$('#goal').textContent='Ache os pares';say('Vire duas cartas por vez.');
 mix(pairs.flatMap((p,k)=>[[p[0],k],[p[1],k]])).forEach(([t,k],i)=>{const o=grid('❓',i,12,3);o.d.onclick=()=>{if(lock||!run.run||o.done||o===open)return;o.d.textContent=t;if(!open){open=o;return}
  const a=open;open=null;if(a.k===k){a.done=o.done=true;hit(true,`${pairs[k][0]} = ${pairs[k][1]}`);if(!--left)finish('Você achou todos!')}else{lock=true;hit(false,'Não formam par.');setTimeout(()=>{lock=false;a.d.textContent=o.d.textContent='❓'},900)}};o.k=k})}
if(mode=='time'){const ev=hist[g-3].split(';').map(x=>x.split('|'));let next=0;const run=S;$('#goal').textContent='Toque do mais antigo ao mais novo';say('Comece pelo acontecimento mais antigo.');
 mix(ev.map((e,i)=>i)).forEach((k,i)=>{const o=grid(ev[k][0],i,4,1);o.d.onclick=()=>{if(!run.run||o.done)return;if(k===next){o.done=true;next++;o.d.textContent=`${next}. ${ev[k][0]} (${ev[k][1]})`;hit(true,'Certo!');if(next==4)finish('Linha do tempo completa!')}else hit(false,'Há um acontecimento mais antigo.')}})}
if(mode=='snake'){S.pairs=pairs;S.body=[[5,5],[4,5]];S.v=[1,0];S.went=[1,0];S.t=0;newWord();
 for(const[t,v]of[['◀',[-1,0]],['▲',[0,-1]],['▼',[0,1]],['▶',[1,0]]])btn(t,()=>turn(v));say('Setas, botões ou toque no campo para virar.')}}
function turn(v){if(v[0]!=-S.went[0]||v[1]!=-S.went[1])S.v=v}
function newWord(){const three=mix([...S.pairs]).slice(0,3),target=P(three);S.word=target;$('#goal').textContent=`Como se diz “${target[1]}” em inglês?`;
 S.food=[];for(const p of three){let c;do c=[R(0,8),R(0,10)];while([...S.body,...S.food.map(f=>f.c)].some(q=>Math.abs(q[0]-c[0])+Math.abs(q[1]-c[1])<3));S.food.push({c,t:p[0]})}}
function snake(dt){S.t+=dt;if(S.t<Math.max(.18,.4-lv()*.03))return;S.t=0;S.went=S.v;
 const h=[(S.body[0][0]+S.v[0]+9)%9,(S.body[0][1]+S.v[1]+11)%11];const f=S.food.find(f=>f.c+''==h+'');
 const crash=S.body.slice(0,-1).some(q=>q+''==h+'');S.body.unshift(h);if(!f)S.body.pop();
 if(crash){S.body=[h,[(h[0]-S.v[0]+9)%9,(h[1]-S.v[1]+11)%11]];hit(false,'Você bateu em si mesmo!')}
 else if(f){const ok=f.t==S.word[0];if(!ok)S.body.pop();hit(ok,`${S.word[1]} = ${S.word[0]}`);if(S.run)newWord()}
 area.querySelectorAll('.o').forEach(e=>e.remove());const at=(t,c,z,bg)=>el(t,S.W*(c[0]+.5)/9,S.H*(c[1]+.5)/11,z,bg);
 S.body.forEach((c,i)=>at(i?'🟢':'🐸',c,20));S.food.forEach(f=>at(f.t,f.c,14,'#8a3f9f'))}
function finish(t){S.run=false;save();const o=$('#over');o.style.display='grid';o.innerHTML=`<h2>${t}</h2><p>${S.pts} ⭐</p><button id="sendpts">📤 Copiar pontuação</button><button id="again">Jogar de novo</button>`;$('#again').onclick=()=>start(S.mode)}

let db=null,uid=null;const nome=$('#nome');nome.value=store.get('nome')||'';nome.onchange=()=>{store.set('nome',nome.value.trim());save()};
async function save(){if(!db||!uid||!nome.value.trim())return;try{const ref=db.doc('scores/'+uid),snap=await ref.get(),rec={...(snap.exists?snap.data().rec:{})};
 for(const m of['meteor','fish','sort','snake','memo','time'])for(let g=3;g<=8;g++){const v=+store.get(m+g)||0;if(v>(rec[m+g]||0))rec[m+g]=v}
 const total=Object.values(rec).reduce((a,b)=>a+b,0);await ref.set({nome:nome.value.trim(),rec,total})}catch(e){$('#rstat').textContent='Não consegui salvar sua pontuação. Você pode não ter permissão para gravar.'}}
(async()=>{const off=()=>$('#rstat').textContent='Ranking indisponível aqui. Entre na sua conta Claude para ver.';
 try{if(!window.claude){$('#rbox').hidden=true;return}db=await claude.use('db');const u=await claude.use('user');if(!db||!u)return off();uid=await u.id();
 db.collection('scores').orderBy('total','desc').limit(10).onSnapshot(q=>{$('#rank').textContent='';for(const d of q.docs){const li=document.createElement('li'),x=d.data();li.textContent=`${String(x.nome).slice(0,16)}: ${Number(x.total)||0} ⭐`;$('#rank').appendChild(li)}$('#rstat').textContent=q.docs.length?'Soma dos recordes de cada jogador.':'Ninguém ainda. Escreva seu nome e jogue!'},off);save()}catch(e){off()}})();
const NAMES={meteor:'Caça-Meteoros',fish:'Pescaria de Palavras',sort:'Esteira do Cientista',snake:'Cobrinha do Inglês',memo:'Memória Bilíngue',time:'Máquina do Tempo'};
async function share(b,frase){const quem=nome.value.trim();const t=`🧭 Expedição Saber\n${quem?quem+': ':''}${frase}\nConsegue me passar? ${LINK_DO_JOGO||location.href.split('#')[0]}`;try{await navigator.clipboard.writeText(t);b.textContent='✅ Copiado! Agora é só colar'}catch(e){const a=document.createElement('textarea');a.value=t;a.rows=4;a.readOnly=true;a.style.width='100%';b.after(a);a.select();b.textContent='Copie o texto abaixo'}}
$('#share').onclick=()=>{let total=0;for(const m in NAMES)for(let g=3;g<=8;g++)total+=+store.get(m+g)||0;share($('#share'),`já somei ${total} ⭐ nos meus recordes!`)};
$('#over').addEventListener('click',e=>{if(e.target.id=='sendpts')share(e.target,`fiz ${S.pts} ⭐ no ${NAMES[S.mode]} (${S.g}º ano)!`)});
document.querySelectorAll('.m').forEach(b=>b.onclick=()=>start(b.dataset.g));
$('#back').onclick=()=>{save();S=null;$('#game').style.display='none';$('#menu').style.display='block'};
onkeydown=e=>{if(!S||e.target===nome)return;const k=e.key;if(S.mode=='snake'){const v={ArrowLeft:[-1,0],ArrowRight:[1,0],ArrowUp:[0,-1],ArrowDown:[0,1]}[k];if(v){e.preventDefault();turn(v)}return}if(S.mode=='meteor'){if(k=='ArrowLeft')S.dir=-1;if(k=='ArrowRight')S.dir=1;if(k==' '){e.preventDefault();fire()}}else if(S.mode=='sort'){if(k=='ArrowLeft')send(0);if(k=='ArrowRight')send(1)}};
onkeyup=e=>{if(S&&e.key.startsWith('Arrow'))S.dir=0};
area.onpointerdown=area.onpointermove=e=>{if(S&&S.mode=='snake'&&e.type=='pointerdown'){const r=area.getBoundingClientRect(),h=S.body[0],dx=e.clientX-r.left-S.W*(h[0]+.5)/9,dy=e.clientY-r.top-S.H*(h[1]+.5)/11;turn(S.went[0]?[0,Math.sign(dy)||1]:[Math.sign(dx)||1,0])}if(S&&S.mode=='meteor'&&(e.buttons||e.type=='pointerdown'))S.ship.x=e.clientX-area.getBoundingClientRect().left};
onresize=()=>{if(S){S.W=area.clientWidth;S.H=area.clientHeight;if(S.ship)S.ship.y=S.H-35}};
</script>
</body>
</html>