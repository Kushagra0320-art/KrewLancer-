(function(){
const C=COPY,$=(s,r=document)=>r.querySelector(s),$$=(s,r=document)=>[...r.querySelectorAll(s)];
const h2=(a,id)=>`<h2 ${id?'id="'+id+'"':''}>${a.join('<br>')}</h2>`;
const inr=n=>'₹'+Math.round(n).toLocaleString('en-IN');
$('#top').innerHTML=`<div class="wrap"><a class="logo" href="#">${C.brand}</a><nav aria-label="Main">${C.nav.map(n=>`<a href="${n[1]}">${n[0]}</a>`).join('')}</nav><a class="btn" href="#start">${C.join}</a></div>`;
$('#main').innerHTML=`
<section class="hero" style="border:0"><div class="wrap"><p class="lab">${C.hero.kicker}</p>
<h1>${C.hero.h.map(x=>`<span>${x}</span>`).join('')}</h1>
<div class="row"><div><p>${C.hero.sub}</p><p style="margin-top:20px"><a class="btn" href="#talent">${C.hero.cta}</a></p>
<ul class="facts">${C.hero.facts.map(f=>`<li>${f}</li>`).join('')}</ul></div>
<figure><div class="film" role="img" aria-label="Placeholder for hero film"><video muted loop playsinline data-src="" aria-hidden="true"></video><span class="lab">${C.hero.slot}</span></div>
<figcaption class="lab">${C.hero.fig}</figcaption><div class="card"><span class="lab">${C.hero.card[0]}</span><b>${C.hero.card[1]}</b><span class="lab">${C.hero.card[2]}: ${C.hero.card[3]}</span></div></figure></div></div></section>
<section id="services" class="alt"><div class="wrap"><p class="lab">02 / Services</p>${h2(C.services.h)}<p>${C.services.sub}</p>
<div class="grid">${C.services.cards.map(c=>`<article class="cell"><h3>${c[0]}</h3><p>${c[1]}</p></article>`).join('')}</div>
<p style="margin-top:24px"><a class="btn ghost" href="#talent">${C.services.link}</a></p></div></section>
<section id="crew" class="dark"><div class="wrap"><p class="lab">03 / ${C.crew.rule}</p>${h2(C.crew.h)}<p>${C.crew.body}</p>
<div class="grid four">${C.crew.stats.map(s=>`<div class="stat"><b>${s[0]}</b>${s[1]}</div>`).join('')}</div>
<div class="grid four">${C.crew.people.map(p=>`<figure><div class="ph">Profile photo slot</div><figcaption><b>${p[0]}</b><br>${p[1]} · ${p[2]}</figcaption></figure>`).join('')}</div>
<p class="lab" style="margin-top:16px">${C.crew.fig}</p></div></section>
<section id="timeline"><div class="wrap"><p class="lab">04 / Project timeline</p>${h2(C.timeline.h)}<p>${C.timeline.sub}</p>
<ol class="tl" style="list-style:none"><span class="rail"></span><span class="draw"></span>${C.timeline.steps.map(s=>`<li class="step"><span class="badge">${s[0]}</span><h3>${s[1]}</h3><p>${s[2]}</p></li>`).join('')}</ol>
<a class="btn ghost" href="#start">${C.timeline.link}</a></div></section>
<section id="projects" class="alt"><div class="wrap"><p class="lab">05 / Open projects board</p>${h2(C.board.h)}
<div class="tw"><table><thead><tr>${C.board.cols.map(c=>`<th scope="col">${c}</th>`).join('')}</tr></thead><tbody>${C.board.rows.map((r,i)=>`<tr><td>${r[0]}</td><td>${r[1]}</td><td>${r[2]}</td><td>${r[3]||'Full'}</td><td><button class="btn ghost join" data-i="${i}">${r[4]}</button></td></tr>`).join('')}</tbody></table></div>
<p class="ok" id="boardok" role="status" hidden>${C.board.done}</p></div></section>
<section id="talent"><div class="wrap two"><div><p class="lab">06 / Pick a skill</p>${h2(C.pick.h)}<fieldset class="chips" style="border:0;padding:0"><legend class="lab">Skill</legend>${C.pick.opts.map((o,i)=>`<label><input type="radio" name="skill" value="${o}" ${i?'':'checked'}><span>${o}</span></label>`).join('')}</fieldset>
<p class="lab" style="margin-top:24px">${C.pick.fig}</p></div><div class="ph" style="aspect-ratio:4/3">Guide photo slot</div></div></section>
<section class="alt"><div class="wrap"><h2 id="creators">${C.filter.h.join('<br>')}</h2><div class="filters" role="group" aria-labelledby="creators">
<label class="f">${C.filter.labels[0]}<select id="fs"><option value="">All</option>${C.pick.opts.map(o=>`<option>${o}</option>`).join('')}</select></label>
<label class="f">${C.filter.labels[1]}<select id="fl">${C.filter.levels.map((l,i)=>`<option value="${i+1}" ${i==4?'selected':''}>${l}</option>`).join('')}</select></label>
<label class="f">${C.filter.labels[2]}<input id="fb" type="number" min="0" step="1000" value="200000"></label>
<label class="f">${C.filter.labels[3]}<select id="fd">${C.filter.durations.map((l,i)=>`<option value="${[999,7,15,999][i]}" ${i==3?'data-min="15"':''}>${l}</option>`).join('')}</select></label></div>
<div class="grid four" id="clist" aria-live="polite"></div></div></section>
<section id="start" class="dark"><div class="wrap two"><div>${h2(C.book.h)}<p>${C.book.body}</p>
<div class="tot" style="margin-top:24px" aria-live="polite">${C.book.tot.map((t,i)=>`<div><span>${t}</span><b id="t${i}"></b></div>`).join('')}</div></div>
<form id="bf" novalidate><label class="f">${C.book.f[0]}<input type="date" id="bd" required><span class="err" id="e-date"></span></label>
<label class="f">${C.book.f[1]}<select id="bc">${[1,2,3,4,5].map(n=>`<option>${n}</option>`).join('')}</select></label>
<label class="f" style="grid-auto-flow:column;justify-content:start;align-items:center;gap:10px"><input type="checkbox" id="br" style="width:auto">${C.book.f[2]}</label>
<label class="f">${C.book.f[3]}<input id="bt" required><span class="err" id="e-title"></span></label>
<label class="f">${C.book.f[4]}<textarea id="bb" rows="4"></textarea><span class="err" id="e-brief"></span></label>
<label class="f">${C.book.f[5]}<input id="bp" autocomplete="name"><span class="err" id="e-contact"></span></label>
<label class="f">${C.book.f[6]}<select id="bl">${C.filter.levels.map((l,i)=>`<option value="${i+1}">${l}</option>`).join('')}</select></label>
<button class="btn" type="submit">${C.book.btn}</button><p class="ok" id="bok" role="status" tabindex="-1" hidden style="color:var(--ink)">${C.book.ok}</p></form></div></section>
<section><div class="wrap grid">${C.quotes.map(q=>`<figure><blockquote>${q[0]}</blockquote><figcaption class="lab" style="margin-top:12px">${q[1]}</figcaption></figure>`).join('')}</div></section>`;
$('#foot').innerHTML=`<div class="wrap two"><div><b class="logo">${C.brand}</b><p>${C.footer.line}</p><p class="lab">${C.tagline}</p></div>
<form id="nf" novalidate><p>${C.footer.news}</p><label class="f"><span class="lab">Email</span><input id="ne" type="email" autocomplete="email"></label><span class="err" id="nerr" role="alert"></span>
<button class="btn" type="submit">${C.footer.btn}</button><p class="ok" id="nok" role="status" hidden style="color:var(--ink)">${C.footer.ok}</p></form></div>`;

/* Creators filter */
const list=$('#clist');
function draw(){const s=$('#fs').value,l=+$('#fl').value,b=+$('#fb').value,d=+$('#fd').value,mn=$('#fd').selectedOptions[0].dataset.min?15:0;
 const r=C.creators.filter(c=>(!s||c[1]===s)&&c[2]<=l&&c[3]<=b&&c[4]<=d&&c[4]>=mn);
 list.innerHTML=r.length?r.map(c=>`<article class="cell"><h3>${c[0]}</h3><p>${c[1]} · ${C.filter.levels[c[2]-1]}</p><p class="mono">from ${inr(c[3])} · ${c[4]} days</p></article>`).join(''):`<p>${C.filter.empty}</p>`}
['fs','fl','fb','fd'].forEach(i=>$('#'+i).addEventListener('input',draw));draw();
$$('input[name=skill]').forEach(r=>r.addEventListener('change',()=>{$('#fs').value=r.value;draw()}));

/* Booking */
const base=[0,20000,35000,60000,90000,140000];
function tot(){const t=(base[+$('#bl').value]*+$('#bc').value)+($('#br').checked?8000:0);
 $('#t0').textContent=inr(t);$('#t1').textContent=inr(t*.25);$('#t2').textContent=inr(t*.75)}
['bd','bc','br','bl'].forEach(i=>$('#'+i).addEventListener('input',tot));tot();
$('#bd').min=new Date(Date.now()+864e5).toISOString().slice(0,10);
$('#bf').addEventListener('submit',e=>{e.preventDefault();const E={};
 if(!$('#bd').value||$('#bd').value<$('#bd').min)E.date=C.book.errs.date;
 if(!$('#bt').value.trim())E.title=C.book.errs.title;
 if(!$('#bb').value.trim())E.brief=C.book.errs.brief;
 if(!/[A-Za-z]{2,}.*\d[\d\s+-]{7,}/.test($('#bp').value))E.contact=C.book.errs.contact;
 ['date','title','brief','contact'].forEach(k=>$('#e-'+k).textContent=E[k]||'');
 const bad=Object.keys(E);if(bad.length){({date:'#bd',title:'#bt',brief:'#bb',contact:'#bp'})[bad[0]]&&$(({date:'#bd',title:'#bt',brief:'#bb',contact:'#bp'})[bad[0]]).focus();return}
 $('#bok').hidden=false;$('#bok').focus()});
$('#nf').addEventListener('submit',e=>{e.preventDefault();const ok=/^[^@\s]+@[^@\s]+\.[^@\s]{2,}$/.test($('#ne').value);
 $('#nerr').textContent=ok?'':C.footer.err;$('#nok').hidden=!ok});
$$('.join').forEach(b=>b.addEventListener('click',()=>{$('#boardok').hidden=false;b.disabled=true}));

/* Timeline draws itself: transform only */
const tl=$('.tl'),dr=$('.draw');
if(!matchMedia('(prefers-reduced-motion:reduce)').matches){
 const f=()=>{const r=tl.getBoundingClientRect(),v=innerHeight;dr.style.transform=`scaleY(${Math.min(1,Math.max(0,(v*.7-r.top)/r.height))})`};
 addEventListener('scroll',f,{passive:true});addEventListener('resize',f);f()}else dr.style.transform='scaleY(1)';
/* Hero film loads only when a source is supplied */
const v=$('video');if(v.dataset.src&&!matchMedia('(prefers-reduced-motion:reduce)').matches){v.src=v.dataset.src;v.play().catch(()=>{})}
})();
