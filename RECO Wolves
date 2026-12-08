<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#10131c"><title>RECO Wolves</title>
<link rel="manifest" href="manifest.webmanifest">
<style>
:root{--bg:#0b0e16;--panel:#151b28;--line:#293347;--txt:#f4f6fb;--muted:#a6b0c2;--a:#8b5cf6;--cyan:#35d6df}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--txt);font:15px system-ui,sans-serif}
header{padding:15px;position:sticky;top:0;background:#10131cf2;border-bottom:1px solid var(--line);z-index:2}
.brand{font-size:22px;font-weight:900}.brand span{color:var(--cyan)}.sub{font-size:10px;letter-spacing:2px;color:var(--muted)}
main{max-width:700px;margin:auto;padding:14px 14px 90px}.page{display:none}.page.on{display:block}
nav{position:fixed;bottom:0;left:0;right:0;background:#10131cf5;border-top:1px solid var(--line);display:flex;justify-content:space-around;padding:8px 2px}
nav button{background:none;color:var(--muted);font-size:11px;padding:6px}nav button b{display:block;font-size:19px}nav button.on{color:var(--cyan)}
button{border:0;border-radius:12px;padding:11px 14px;background:var(--a);color:white;font-weight:700}
.secondary{background:#20283a;border:1px solid var(--line)}input,textarea{width:100%;padding:11px;border-radius:11px;border:1px solid var(--line);background:#0e1420;color:white;margin:6px 0 10px}
textarea{min-height:65px}.card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:14px;margin:12px 0}
h2{font-size:20px;margin:9px 0 12px}h3{font-size:16px;margin:3px 0 10px}.muted{color:var(--muted)}.small{font-size:12px}
.row{display:flex;align-items:center;gap:9px;justify-content:space-between}.actions{display:flex;gap:7px;flex-wrap:wrap}.actions button{flex:1}
.notice{background:#182638;border:1px solid #31516b;color:#d5eaf7;padding:11px;border-radius:12px;font-size:12px;line-height:1.5}
.rail{display:flex;gap:12px;overflow:auto;padding:7px 0}.story{text-align:center;min-width:60px;font-size:11px;color:var(--muted)}.avatar{width:54px;height:54px;border-radius:50%;display:grid;place-items:center;background:linear-gradient(135deg,#7049e8,#20aebc);margin:auto auto 5px;font-weight:900}
.post img,.post video{width:100%;max-height:420px;object-fit:contain;border-radius:12px;background:#05070a}.bubble{padding:10px;background:#20283a;border-radius:12px;margin:7px 0;max-width:90%}.mine{margin-left:auto;background:#38265d}.hidden{display:none}.status{color:var(--cyan);font-size:12px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:9px}.tile{padding:13px;background:#20283a;border:1px solid var(--line);border-radius:13px}
</style></head>
<body>
<header><div class="brand">RECO <span>Wolves</span></div><div class="sub">CREATE · CONNECT · SHARE</div></header>
<main>
<section id="home" class="page on">
 <div class="row"><h2>Stories</h2><button onclick="pickStory()">＋ Add story</button></div><div id="stories" class="rail"></div>
 <h2>For you</h2><div class="card"><h3>Create a post</h3><textarea id="caption" placeholder="Share something…"></textarea><input id="postfile" type="file" accept="image/*,video/*"><button onclick="post()">Publish</button></div><div id="feed"></div>
</section>
<section id="live" class="page"><h2>LIVE</h2><div class="notice">Practice mode only: this does not broadcast your camera or connect real viewers.</div><div class="card"><h3>Start a practice LIVE</h3><input id="livetitle" placeholder="LIVE title"><button onclick="toggleLive()">Go LIVE</button><p id="liveinfo" class="status">Not live</p></div><div class="card"><h3>Demo gifts</h3><p class="small muted">Practice coins only. No payment or cash value.</p><b>🪙 <span id="coins">100</span> coins</b><div class="actions"><button class="secondary" onclick="gift('🐺 Wolf',10)">🐺 10</button><button class="secondary" onclick="gift('💎 Gem',25)">💎 25</button><button class="secondary" onclick="gift('⭐ Star',5)">⭐ 5</button></div><p id="giftinfo" class="status"></p></div></section>
<section id="chat" class="page"><h2>Chat</h2><div class="notice">This is a local sample chat. Messages are not delivered to other phones.</div><div class="card"><h3>Wolf Den</h3><div id="messages"><div class="bubble">Welcome to RECO Wolves 🐺</div></div><input id="message" placeholder="Type a message"><div class="actions"><button onclick="send()">Send</button><button class="secondary" onclick="sticker()">🐺 Sticker</button><button class="secondary" onclick="emoji()">😂 Emoji</button><button class="secondary" onclick="game()">🎮 Game</button></div></div></section>
<section id="explore" class="page"><h2>Explore</h2><div class="notice">Sample explore page; trending content is not connected to a public network.</div><div class="grid"><div class="tile">🔥<b> Trending</b><div class="small muted">Video discovery</div></div><div class="tile">🎵<b> Music</b><div class="small muted">Audio preview</div></div><div class="tile">📣<b> Channels</b><div class="small muted">Sample channels</div></div><div class="tile">👥<b> Communities</b><div class="small muted">Topic groups</div></div></div>
<div class="card"><h3>Music preview</h3><p class="small muted">Choose audio you have permission to use. This previews audio separately; it does not merge it into a video.</p><input id="audiofile" type="file" accept="audio/*"><audio id="audio" controls class="hidden" style="width:100%"></audio></div>
<div class="card"><h3>Channels</h3><p>🐺 RECO Updates <button class="secondary" onclick="join('RECO Updates')">Follow</button></p><p>🎮 Gaming Wolves <button class="secondary" onclick="join('Gaming Wolves')">Follow</button></p><h3>Communities / Groups</h3><p>🎨 Creators Corner <button class="secondary" onclick="join('Creators Corner')">Join</button></p><p>⚽ Sports Talk <button class="secondary" onclick="join('Sports Talk')">Join</button></p><p id="joininfo" class="status"></p></div></section>
<section id="profile" class="page"><h2>Profile</h2><div class="card"><div class="row"><div class="avatar">RW</div><div><b>Wolf Creator</b><div class="small muted">@wolfcreator · sample profile</div></div></div><div class="row" style="margin:18px 0"><span><b id="followers">12</b><div class="small muted">Followers</div></span><span><b id="following">8</b><div class="small muted">Following</div></span><span><b id="count">0</b><div class="small muted">Posts</div></span></div><button class="secondary" onclick="follow()">＋ Follow sample creator</button></div>
<div class="card"><h3>Privacy & safety</h3><label><input type="checkbox" id="private" onchange="settings()"> Private account (demo)</label><br><label><input type="checkbox" id="hideonline" onchange="settings()"> Hide last seen / online (demo)</label><p class="small muted">These switches do not secure a real account until a backend enforces them.</p><div class="actions"><button class="secondary" onclick="moderate('Block')">Block</button><button class="secondary" onclick="moderate('Report')">Report</button></div><p id="modinfo" class="status"></p></div>
<div class="card"><h3>Verified badge</h3><p class="small muted">Blue tick is a design preview only. Real verification requires identity and authenticity checks.</p><span style="color:#79baff">✓ Verified preview</span></div>
<div class="card"><h3>Premium & ads</h3><p class="small muted">Premium filters and ad-free mode are previews. Ads and payments are not connected.</p><button class="secondary" onclick="alert('Premium preview only — no payment is taken.')">Preview Premium</button><p class="small muted">Ad placement is not connected. A real service needs age-appropriate advertising and privacy controls.</p></div></section>
</main>
<nav><button class="on" onclick="tab('home',this)"><b>⌂</b>Home</button><button onclick="tab('live',this)"><b>●</b>LIVE</button><button onclick="tab('chat',this)"><b>▤</b>Chat</button><button onclick="tab('explore',this)"><b>⌕</b>Explore</button><button onclick="tab('profile',this)"><b>◉</b>Profile</button></nav>
<script>
let posts=[],stories=[],coins=100,live=false,following=8;
const el=id=>document.getElementById(id);
function tab(id,b){document.querySelectorAll('.page').forEach(x=>x.classList.remove('on'));el(id).classList.add('on');document.querySelectorAll('nav button').forEach(x=>x.classList.remove('on'));b.classList.add('on')}
function save(){try{localStorage.setItem('rw_posts',JSON.stringify(posts));localStorage.setItem('rw_stories',JSON.stringify(stories));localStorage.setItem('rw_coins',coins)}catch(e){}}
function fileURL(f){return new Promise(ok=>{if(!f)return ok('');let r=new FileReader();r.onload=()=>ok(r.result);r.readAsDataURL(f)})}
async function post(){let f=el('postfile').files[0],t=el('caption').value.trim();if(!f&&!t)return alert('Write something or choose a photo/video.');posts.unshift({t,url:await fileURL(f),type:f?.type||'',likes:0});save();el('caption').value='';el('postfile').value='';drawFeed()}
function drawFeed(){el('feed').innerHTML='';el('count').textContent=posts.length;if(!posts.length){el('feed').innerHTML='<p class="muted">Your posts will appear here.</p>';return}posts.forEach((p,i)=>{let d=document.createElement('div');d.className='card post';let m=p.url?(p.type.startsWith('video')?`<video controls src="${p.url}"></video>`:`<img src="${p.url}" alt="Post">`):'';d.innerHTML=`<b>🐺 Wolf Creator</b><p class="postcaption"></p>${m}<div class="actions"><button class="secondary" onclick="like(${i})">♡ Like · ${p.likes}</button><button class="secondary" onclick="alert('Demo report only')">Report</button></div>`;d.querySelector('.postcaption').textContent=p.t;el('feed').append(d)})}
function like(i){posts[i].likes++;save();drawFeed()}
function pickStory(){let x=document.createElement('input');x.type='file';x.accept='image/*,video/*';x.onchange=async()=>{let f=x.files[0];if(!f)return;stories.unshift({url:await fileURL(f),type:f.type,time:Date.now()});save();drawStories()};x.click()}
function drawStories(){stories=stories.filter(s=>Date.now()-s.time<86400000);el('stories').innerHTML='';stories.forEach((s,i)=>{let b=document.createElement('button');b.className='secondary';b.textContent='Story '+(i+1);b.onclick=()=>{let w=window.open();if(w)w.document.write(s.type.startsWith('video')?`<video controls autoplay src="${s.url}" style="max-width:100%"></video>`:`<img src="${s.url}" style="max-width:100%">`)};el('stories').append(b)});let a=document.createElement('button');a.className='secondary';a.textContent='＋ Your story';a.onclick=pickStory;el('stories').prepend(a)}
function toggleLive(){live=!live;el('liveinfo').textContent=live?'🔴 Practice LIVE started (simulated)':'Practice LIVE ended'}
function gift(n,c){if(coins<c)return el('giftinfo').textContent='Not enough demo coins';coins-=c;el('coins').textContent=coins;save();el('giftinfo').textContent='Sent '+n+' — demo only'}
function bubble(t,m=false){let d=document.createElement('div');d.className='bubble'+(m?' mine':'');d.textContent=t;el('messages').append(d)}
function send(){let t=el('message').value.trim();if(t){bubble(t,true);el('message').value=''}}
function sticker(){bubble('🐺✨ WOLF POWER ✨🐺',true)}function emoji(){bubble('😂🔥💜🐺',true)}
function game(){let answer=Math.floor(Math.random()*5)+1;let guess=prompt('Guess a number from 1 to 5');if(guess!==null)bubble(Number(guess)===answer?'🎉 Correct!':'🎮 It was '+answer+'. Try again!')}
function join(n){el('joininfo').textContent='Joined '+n+' (demo only).'}
function follow(){following++;el('following').textContent=following;alert('Sample follow count updated.')}
function settings(){localStorage.setItem('rw_private',el('private').checked);localStorage.setItem('rw_hide',el('hideonline').checked)}
function moderate(a){let u=prompt(a+' which username?');if(u)el('modinfo').textContent=a+' '+u+' (local demo only).'}
el('audiofile').addEventListener('change',()=>{let f=el('audiofile').files[0];if(f){el('audio').src=URL.createObjectURL(f);el('audio').classList.remove('hidden')}});
try{posts=JSON.parse(localStorage.getItem('rw_posts')||'[]');stories=JSON.parse(localStorage.getItem('rw_stories')||'[]');coins=Number(localStorage.getItem('rw_coins')||100);el('private').checked=localStorage.getItem('rw_private')==='true';el('hideonline').checked=localStorage.getItem('rw_hide')==='true'}catch(e){}
el('coins').textContent=coins;drawStories();drawFeed();
if('serviceWorker' in navigator && location.protocol.startsWith('http'))navigator.serviceWorker.register('./sw.js').catch(()=>{});
</script></body></html>
