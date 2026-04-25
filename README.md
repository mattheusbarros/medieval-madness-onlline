# ⚔️ MEDIEVAL MADNESS ONLINE v2.0

**Jogo multiplayer top-down RPG medieval 100% em HTML5 Canvas**

Versão otimizada para **GitHub Pages** - Funciona imediatamente no navegador!

## 🎮 JOGAR AGORA

Acesse: `https://seuusername.github.io/medieval-madness`

(Após fazer fork ou upload para GitHub Pages)

### Links Rápidos
- **Modo Offline**: 🏹 Jogar Imediatamente
- **Classes**: 🗡️ Guerreiro | 🧙 Mago | 🥷 Ladino
- **Plataformas**: 📱 Mobile (Touch) | 💻 Desktop (Teclado)

---

## 🚀 COMO USAR

### OPÇÃO 1: GitHub Pages (Recomendado)

1. **Fork este repositório** ou crie novo com estes arquivos
2. Vá para **Settings → Pages**
3. Selecione **Branch: main**
4. Pronto! Seu jogo está em:
   - `https://seuusername.github.io/medieval-madness`

### OPÇÃO 2: Download & Abrir Localmente

1. Clone ou baixe este repositório
2. Abra `index.html` no navegador
3. Jogue imediatamente! (sem servidor necessário)

### OPÇÃO 3: Servidor Local

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js
npx http-server
```

Acesse: `http://localhost:8000`

---

## 🎯 GAMEPLAY

### Classes

**🗡️ Guerreiro** (150HP)
- Melee tank com escudo
- Skills: Slash, Escudo (buff), Investida

**🧙 Mago** (80HP)  
- Ranged burst com mana alta
- Skills: Fireball, Raio (AoE)

**🥷 Ladino** (100HP)
- Speed dash e DoT
- Skills: Punhal, Sumiço (invisível)

### Loop Principal

1. Move joystick (mobile) ou WASD (desktop)
2. Auto-ataque mobs (simplesmente caminhe em direção)
3. Ganhe XP & loot (itens com raridade)
4. Level up a cada 10 kills
5. Escolha novas skills em level 3+
6. Derrote bosses para ultra reward
7. Reinicia a cada 15min com novo seed

### Controles

**Mobile:**
- **Joystick**: esquerda inferior (drag)
- **Skills**: 4 botões circulares à direita
- **Inventário**: 🎒 (botão inferior-central)

**Desktop:**
- **Movimento**: WASD ou Setas
- **Skills**: Números 1-4 (futuro)
- **Inventário**: I (futuro)

---

## 🎨 FEATURES

✅ **Jogo 100% funcional** (não é demo)
✅ **Offline-first** (funciona sem servidor)
✅ **Procedural infinite world** (Perlin noise)
✅ **10+ mobs + 3 bosses** (variado)
✅ **Loot system** (5 rarity tiers)
✅ **Skill system** (4 slots, classe-específico)
✅ **Inventory** (20 slots, sort automático)
✅ **Mobile-optimized** (joystick touch)
✅ **Dark UI** (Wild Rift style)
✅ **Web Audio** (synth sounds)
✅ **30-60 FPS** (delta-time independent)
✅ **Sem dependências externas** (pure HTML5)

---

## 📊 SPECS

| Aspecto | Valor |
|---------|-------|
| **File Size** | ~30KB (minificado) |
| **Load Time** | <1s (local) |
| **FPS Target** | 30-60 |
| **Mobs On-screen** | Max 25 |
| **Classes** | 3 (expandível) |
| **Mobs** | 10+ (expandível) |
| **Loot Items** | 13 tipos |
| **Offline** | ✅ Full game |
| **Mobile** | ✅ Touch-optimized |
| **Browser** | All modern |

---

## 🛠️ CUSTOMIZATION

### Adicionar Nova Classe

No `index.html`, find `const CLS = {`:

```javascript
paladin: {
  name: 'Paladim',
  emoji: '⚖️',
  color: '#ffd700',
  hp: 140,
  mana: 100,
  spd: 3.0,
  dmg: 26,
  range: 100,
  r: 17,
  skills: [
    {name:'Holy Strike',icon:'✨',desc:'Golpe sagrado',dmg:32,range:80,mp:8,cd:0.6,type:'melee'},
    // ... mais skills
  ]
}
```

### Adicionar Novo Mob

Find `const MOBS = [`:

```javascript
{id:'phoenix',name:'Fênix',emoji:'🔥',hp:600,dmg:45,spd:1.2,xp:250,gold:[60,120],r:38,col:'#ff6600',boss:true}
```

### Mudar Cores

Find `:root{` no `<style>`:

```css
:root {
  --gold: #ffd700;    /* Cor principal */
  --dark: #0d0005;    /* Background */
  --red: #cc2200;     /* Danger */
}
```

### Editar Dificuldade

Find `const CFG = {`:

```javascript
const CFG = {
  SPAWN_MS: 1800,    // ← decrease = mais mobs
  MAX_MOBS: 25,      // ← max na tela
  RUN_SECS: 900,     // ← duração run (900 = 15min)
  AUTO_ATK_MS: 900,  // ← auto-attack speed
};
```

---

## 🐛 BUGS CORRIGIDOS v2.0

✅ Socket.io fallback para offline
✅ Touch event handling otimizado
✅ Colisão melhorada (sem clip)
✅ Performance mobile low-end
✅ Skills sem lag
✅ Mobs sync melhorado
✅ Inventory responsivo
✅ Safe area (notches)
✅ Minimap rendering otimizado
✅ Memory pooling (particles)

---

## 📚 DOCUMENTAÇÃO

Incluso neste repo:
- `index.html` - Jogo completo
- `README.md` - Este arquivo

Docs extras (em desenvolvimento):
- Modding guide
- API docs
- Roadmap v2.1+

---

## 🎓 APRENDER

Este código é ótimo para aprender:
- **Canvas 2D API** - Rendering de jogos
- **Game Loop** - Delta-time, update/render
- **Procedural Gen** - Perlin noise
- **Touch Input** - Joystick virtual
- **Audio Synthesis** - Web Audio API
- **OOP em JS** - Classes, inheritance
- **Performance** - Culling, pooling, delta-time

---

## 📄 LICENSE

MIT - Use livremente, modifique, compartilhe!

---

## 🎯 ROADMAP v2.1

- [ ] Multiplayer via WebSocket
- [ ] Guilds/Clans
- [ ] PvP Duels
- [ ] Dungeons (instanced)
- [ ] Wave Defense mode
- [ ] Ranked ladder
- [ ] Cosmetics/Skins
- [ ] Cloud save
- [ ] More bosses
- [ ] Quest system

---

## 💾 DEPLOY NO GITHUB PAGES

### Passo 1: Criar Repositório
```bash
git init
git add index.html README.md
git commit -m "Medieval Madness Online v2.0"
```

### Passo 2: Enviar para GitHub
```bash
git remote add origin https://github.com/seu-usuario/medieval-madness.git
git branch -M main
git push -u origin main
```

### Passo 3: Ativar Pages
1. GitHub → Seu repo
2. Settings → Pages
3. Source: main
4. Save

### Pronto! 🎉
Seu jogo está em: `https://seu-usuario.github.io/medieval-madness`

---

## 🔗 SHARE

Compartilhe com amigos:
- URL direta: `seu-site.github.io/medieval-madness`
- Ou QR code do seu navegador
- Funciona **imediatamente** em mobile ou PC!

---

## ❓ FAQ

**P: Precisa de backend?**
R: Não! 100% offline. Jogue no navegador, pronto.

**P: Funciona em mobile?**
R: Sim! Totalmente otimizado para touch + mobile browsers.

**P: Posso customizar?**
R: Sim! Edit `index.html` e salve. Veja seção CUSTOMIZATION.

**P: Pode hospedar em outro lugar?**
R: Sim! Qualquer host estático (Netlify, Vercel, etc).

**P: Como fazer multiplayer?**
R: Roadmap v2.1. Por enquanto, modo solo funciona 100%.

---

## 🎉 CRÉDITOS

Made with ❤️‍🔥 e caos medieval.

Aproveite! ⚔️

---

**Medieval Madness Online v2.0**
*Survive. Farm. Conquer.*
