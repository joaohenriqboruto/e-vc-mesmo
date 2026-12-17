from pathlib import Path

html = r'''<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#6f1028">
<title>Um livro chamado nós ❤️</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=Great+Vibes&family=Playfair+Display:wght@500;600;700&display=swap');
:root{--wine:#68152d;--rose:#b84b68;--paper:#fffaf5;--ink:#492d35}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;display:grid;place-items:center;padding:24px 14px;
 background:radial-gradient(circle at 15% 15%,#b85a70 0,transparent 30%),radial-gradient(circle at 85% 80%,#3e1025 0,transparent 35%),linear-gradient(135deg,#250b19,#8d2945 55%,#3c1025);
 color:var(--ink);font-family:'DM Sans',sans-serif;overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.16;background-image:radial-gradient(#fff 1px,transparent 1px);background-size:34px 34px}
.book-wrap{width:min(100%,540px);position:relative;z-index:1}
.book{min-height:610px;background:var(--paper);border-radius:8px 22px 22px 8px;box-shadow:0 25px 70px #16050c99, inset 9px 0 12px #6c23301a;overflow:hidden;position:relative}
.book:before{content:"";position:absolute;left:18px;top:0;bottom:0;width:2px;background:#ead9d1;opacity:.8}
.page{display:none;min-height:610px;padding:54px 42px 34px 48px;text-align:center;animation:appear .45s ease}
.page.active{display:flex;flex-direction:column;align-items:center;justify-content:center}
@keyframes appear{from{opacity:0;transform:translateX(12px)}to{opacity:1;transform:translateX(0)}}
.eyebrow{font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--rose);font-weight:600}
h1,h2{font-family:'Playfair Display',serif;color:var(--wine);font-weight:600}
h1{font-size:clamp(34px,8vw,52px);line-height:1.12;margin:16px 0}
h2{font-size:30px;margin:13px 0}
.script{font-family:'Great Vibes',cursive;color:var(--rose);font-size:clamp(34px,8vw,47px);margin:5px 0}
p{font-size:16px;line-height:1.85;max-width:390px;margin:12px auto;color:#634b51}
.cover{background:linear-gradient(145deg,#fff9f3,#f6e3e2)}
.cover-art{font-size:64px;margin:15px 0 4px;filter:drop-shadow(0 7px 10px #a43c5540);animation:pulse 2s infinite}
@keyframes pulse{50%{transform:scale(1.08)}}
.rule{width:65px;height:1px;background:#d9a5ad;margin:22px auto}
.music{margin:22px auto 4px;padding:15px 18px;border:1px solid #efd4d5;border-radius:15px;background:#fff4f1;width:min(100%,340px)}
.music small{display:block;color:#a05b6b;letter-spacing:1.5px;text-transform:uppercase;font-size:10px;font-weight:600}
.music a{display:inline-block;margin-top:9px;padding:10px 18px;background:var(--wine);color:white;text-decoration:none;border-radius:30px;font-size:13px;font-weight:600;transition:.2s}
.music a:hover{background:#9b3150;transform:translateY(-2px)}
.music-note{font-size:12px;color:#9c7b80;margin-top:7px}
.controls{display:flex;align-items:center;justify-content:center;gap:18px;margin:18px auto 0}
button{border:0;cursor:pointer;font:600 13px 'DM Sans',sans-serif}
.nav{padding:12px 20px;border-radius:30px;background:#fff4f1;color:var(--wine);border:1px solid #e8c5c9}
.nav.primary{background:var(--wine);color:white}
.nav:disabled{opacity:.35;cursor:not-allowed}
.counter{font-size:12px;color:#f8dfe5;letter-spacing:2px;text-align:center;margin-top:16px}
.footer{font-size:11px;color:#f5d5dd;text-align:center;margin-top:10px}
.final-heart{font-size:55px;margin:12px}
@media(max-width:480px){.book{min-height:590px}.page{min-height:590px;padding:42px 25px 28px 31px}p{font-size:15px}.controls{gap:10px}.nav{padding:11px 15px}}
</style>
</head>
<body>
<main class="book-wrap">
 <section class="book" aria-label="Livro romântico de três páginas">
  <article class="page cover active">
   <div class="eyebrow">Uma pequena lembrança para você</div>
   <div class="cover-art">❤️</div>
   <div class="script">Para o amor da minha vida</div>
   <h1>Um livro chamado nós</h1>
   <div class="rule"></div>
   <p>Algumas coisas são difíceis de explicar com palavras. Mesmo assim, escrevi estas páginas para tentar mostrar um pouquinho do que existe aqui dentro.</p>
   <p><strong>Vire a página, meu amor.</strong></p>
  </article>

  <article class="page">
   <div class="eyebrow">Página 01 · O começo</div>
   <div class="script">Desde que você chegou...</div>
   <h2>Meu mundo ganhou outro brilho</h2>
   <div class="rule"></div>
   <p>Eu não sei explicar exatamente quando aconteceu. Só sei que, aos poucos, você foi se tornando pensamento nos meus dias, sorriso sem motivo e alguém que meu coração faz questão de escolher.</p>
   <p>Se eu pudesse guardar um sentimento em uma fotografia, seria a paz que sinto quando estou com você.</p>
   <div class="music">
    <small>♫ Nossa primeira música</small>
    <a href="https://youtu.be/jId0yCLU6Mc?si=4hJT8wDuW1OCAx98úsica</a>
    <div class="music-note">Troque o link deste botão pelo seu.</div>
   </div>
  </article>

  <article class="page">
   <div class="eyebrow">Página 02 · O que eu sinto</div>
   <div class="script">Você é meu carinho favorito</div>
   <h2>Nos detalhes mora o amor</h2>
   <div class="rule"></div>
   <p>Eu amo as pequenas coisas: sua voz, seu jeito, seu sorriso e até aqueles momentos simples que, ao seu lado, se tornam especiais.</p>
   <p>Não prometo uma vida perfeita. Prometo sinceridade, cuidado, respeito e vontade de fazer dar certo, inclusive nos dias difíceis.</p>
   <div class="music">
    <small>♫ Nossa segunda música</small>
    <a href="https://youtu.be/ZYVQAsQ6QmI?si=UwGnfgtipyvtnNahmúsica</a>
    <div class="music-note">Troque o link deste botão pelo seu.</div>
   </div>
  </article>

  <article class="page">
   <div class="eyebrow">Página 03 · O nosso amanhã</div>
   <div class="script">Se for com você...</div>
   <h2>Eu quero viver cada capítulo</h2>
   <div class="rule"></div>
   <p>Quero colecionar abraços, viagens, risadas, planos e lembranças. Quero estar ao seu lado não só quando tudo estiver bonito, mas também quando a vida pedir coragem.</p>
   <p>Se o futuro é uma história que ainda vamos escrever, meu desejo é que a gente nunca perca a vontade de cuidar um do outro.</p>
   <div class="music">
    <small>♫ Nossa terceira música</small>
    <a href="https://youtu.be/kdcinSxzuPw?si=oRqFtfFkhzxL0uRhmúsica</a>
    <div class="music-note">Troque o link deste botão pelo seu.</div>
   </div>
  </article>

  <article class="page">
   <div class="eyebrow">Uma última coisa...</div>
   <div class="final-heart">💗</div>
   <div class="script">Minha escolha</div>
   <h2>É você, meu amor.</h2>
   <div class="rule"></div>
   <p>Talvez estas páginas sejam pequenas, mas o carinho que sinto por você não cabe nelas.</p>
   <p>Obrigado por existir, por dividir seus momentos comigo e por fazer parte da minha história.</p>
   <p><strong>Eu te amo. Hoje, amanhã e em cada capítulo que a vida permitir que a gente escreva juntos.</strong></p>
   <div class="script" style="font-size:38px">Com todo o meu amor. ❤️</div>
  </article>
 </section>
 <div class="controls">
  <button class="nav" id="prev" type="button" disabled>← Voltar</button>
  <button class="nav primary" id="next" type="button">Começar a ler →</button>
 </div>
 <div class="counter" id="counter">CAPA · 1 / 5</div>
 <div class="footer">Feito com carinho, especialmente para você.</div>
</main>
<script>
const pages = [...document.querySelectorAll('.page')];
const prev = document.getElementById('prev');
const next = document.getElementById('next');
const counter = document.getElementById('counter');
let current = 0;
function showPage(index){
  pages[current].classList.remove('active');
  current = index;
  pages[current].classList.add('active');
  prev.disabled = current === 0;
  next.disabled = current === pages.length - 1;
  next.textContent = current === 0 ? 'Começar a ler →' : current === pages.length - 1 ? 'Fim ❤️' : 'Próxima página →';
  const labels = ['CAPA','PÁGINA 01','PÁGINA 02','PÁGINA 03','FINAL'];
  counter.textContent = `${labels[current]} · ${current + 1} / ${pages.length}`;
}
prev.addEventListener('click',()=>{if(current>0)showPage(current-1)});
next.addEventListener('click',()=>{if(current<pages.length-1)showPage(current+1)});
document.addEventListener('keydown',e=>{
 if(e.key==='ArrowRight' && current<pages.length-1)showPage(current+1);
 if(e.key==='ArrowLeft' && current>0)showPage(current-1);
});
</script>
</body>
</html>'''
path = Path("/mnt/data/livro_de_amor.html")
path.write_text(html, encoding="utf-8")
print(path, path.stat().st_size)
