<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Compliment Engine</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@400;500&display=swap');
 
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
 
  body {
    font-family: 'DM Sans', sans-serif;
    background: #fffdf7;
    color: #1a1a1a;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 2rem 1rem;
  }
 
  .container {
    width: 100%;
    max-width: 560px;
  }
 
  h1 {
    font-family: 'DM Serif Display', serif;
    font-size: 2.2rem;
    font-weight: 400;
    line-height: 1.2;
    margin-bottom: 0.3rem;
    color: #1a1a1a;
  }
 
  .subtitle {
    font-size: 14px;
    color: #888;
    margin-bottom: 2rem;
    font-style: italic;
  }
 
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 12px;
  }
 
  .field {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
 
  .field.full {
    grid-column: 1 / -1;
  }
 
  label {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #999;
    font-weight: 500;
  }
 
  select {
    appearance: none;
    background: #fff;
    border: 1px solid #e0ddd5;
    border-radius: 8px;
    padding: 10px 14px;
    font-size: 14px;
    font-family: 'DM Sans', sans-serif;
    color: #1a1a1a;
    cursor: pointer;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23999' d='M6 8L1 3h10z'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 12px center;
    padding-right: 32px;
    transition: border-color 0.2s;
  }
 
  select:hover { border-color: #c5a96e; }
  select:focus { outline: none; border-color: #c5a96e; box-shadow: 0 0 0 3px rgba(197,169,110,0.15); }
 
  .generate-btn {
    width: 100%;
    padding: 14px;
    background: #1a1a1a;
    color: #fffdf7;
    border: none;
    border-radius: 8px;
    font-size: 15px;
    font-family: 'DM Sans', sans-serif;
    font-weight: 500;
    cursor: pointer;
    margin: 16px 0;
    letter-spacing: 0.02em;
    transition: background 0.2s, transform 0.1s;
  }
 
  .generate-btn:hover { background: #333; }
  .generate-btn:active { transform: scale(0.99); }
 
  .output {
    display: none;
    background: #fff;
    border: 1px solid #e0ddd5;
    border-radius: 12px;
    padding: 1.75rem;
    margin-bottom: 12px;
    position: relative;
  }
 
  .output.visible { display: block; animation: fadeIn 0.4s ease; }
 
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(6px); }
    to { opacity: 1; transform: translateY(0); }
  }
 
  .compliment-text {
    font-family: 'DM Serif Display', serif;
    font-style: italic;
    font-size: 1.3rem;
    line-height: 1.6;
    color: #1a1a1a;
    margin-bottom: 1.25rem;
  }
 
  .actions {
    display: flex;
    gap: 10px;
  }
 
  .action-btn {
    flex: 1;
    padding: 9px;
    background: transparent;
    border: 1px solid #e0ddd5;
    border-radius: 8px;
    font-size: 13px;
    font-family: 'DM Sans', sans-serif;
    color: #666;
    cursor: pointer;
    transition: all 0.2s;
  }
 
  .action-btn:hover { border-color: #c5a96e; color: #1a1a1a; }
 
  .footer {
    text-align: center;
    margin-top: 2rem;
    font-size: 12px;
    color: #bbb;
  }
 
  .footer a { color: #c5a96e; text-decoration: none; }
  .footer a:hover { text-decoration: underline; }
 
  @media (max-width: 480px) {
    h1 { font-size: 1.8rem; }
    .compliment-text { font-size: 1.15rem; }
  }
</style>
</head>
<body>
<div class="container">
 
  <h1>Say something real.</h1>
  <p class="subtitle">Compliments that actually mean something.</p>
 
  <div class="grid">
    <div class="field">
      <label>this is for</label>
      <select id="recipient">
        <option value="partner">partner</option>
        <option value="friend">friend</option>
        <option value="coworker">coworker</option>
        <option value="host">dinner host</option>
        <option value="yourself">myself</option>
        <option value="stranger">stranger</option>
      </select>
    </div>
    <div class="field">
      <label>tone</label>
      <select id="tone">
        <option value="sincere">sincere</option>
        <option value="romantic">romantic</option>
        <option value="funny">funny & weird</option>
        <option value="witty">witty</option>
        <option value="inspirational">inspirational</option>
        <option value="cheeky">cheeky</option>
      </select>
    </div>
  </div>
 
  <div class="grid">
    <div class="field">
      <label>age range</label>
      <select id="age">
        <option value="adult">adult</option>
        <option value="teen">teen</option>
        <option value="child">child</option>
      </select>
    </div>
    <div class="field">
      <label>what to celebrate</label>
      <select id="aspect">
        <option value="presence">their presence</option>
        <option value="mind">their mind</option>
        <option value="heart">their heart</option>
        <option value="humor">their humor</option>
        <option value="work">their work ethic</option>
        <option value="cooking">their cooking</option>
        <option value="style">their style</option>
        <option value="random">surprise me</option>
      </select>
    </div>
  </div>
 
  <button class="generate-btn" onclick="generate()">generate compliment</button>
 
  <div class="output" id="output">
    <p class="compliment-text" id="complimentText"></p>
    <div class="actions">
      <button class="action-btn" onclick="generate()">another one</button>
      <button class="action-btn" id="copyBtn" onclick="copyIt()">copy</button>
    </div>
  </div>
 
  <div class="footer">
    A free tool by <a href="https://deardickinc.com" target="_blank">Dear D.I.C.K. Inc.</a> &nbsp;·&nbsp;
    <a href="https://buymeacoffee.com/CanTools" target="_blank">buy me a coffee</a>
  </div>
 
</div>
<script>
const pool = {
  presence: {
    sincere: ["The world is so much louder when you're not around.","You have an undeniable presence. You just bring such great energy to every room.","I lose track of time every time I'm around you. Every single time.","You make mundane moments feel like the highlights of my day.","Rooms feel different after you leave. Better while you were in them.","You have a really kind face. Not everyone does.","Your laugh is so distinct it works like a beacon. People orient toward it."],
    romantic: ["The world is so much louder when you're not around.","I lose track of time every time I'm around you. I've stopped fighting it.","You walked in and I forgot what I was so worried about.","You make ordinary Tuesday evenings feel like something worth remembering.","I feel more like myself when you're nearby. I don't fully understand it.","You occupy space in a way that makes other people relax. Including me. Especially me."],
    funny: ["In the event of a zombie apocalypse, I would definitely kill you last.","Your energy arrived ten minutes before you did and already had friends.","You walk into rooms like you own them and somehow nobody checks the deed.","I thought you'd be smaller. I was wrong on every level.","You're pretty cool for a person who exists. High bar. You cleared it.","You have an almost gravitational quality. People just end up near you without knowing why."],
    witty: ["You're the kind of person a room remembers after everyone else is forgotten.","You make people feel like the most interesting version of themselves. That's a rare skill.","Your presence in a room is the conversational equivalent of good lighting.","You have the rare quality of making everyone feel like they arrived at the right place.","You walk the way I feel when things are going exactly right."],
    inspirational: ["You carry a kind of calm that other people quietly borrow from.","Being around you is a reminder that goodness is still everywhere.","Your presence is a reminder that calm and kind are forms of strength.","You change the energy of spaces. That's not a small thing.","You remind people, without saying a word, that things are going to be okay."],
    cheeky: ["The audacity of being this magnetic and also this nice. Pick a lane.","You walk in and the room upgrades itself. It's honestly a little much.","Your vibe is dialed up and I cannot locate the source.","You're a lot of person to be in one room with and somehow it always works out fine.","The confidence with which you take up space should be studied."]
  },
  mind: {
    sincere: ["Your perspective on things is so refreshing. I never would have thought of that.","You are wonderfully observant. You always notice the little things.","You always know exactly what to say to make people feel understood.","The way your mind works is genuinely one of the good ones.","You connect dots that other people don't even see are in the same picture.","I bet you do crossword puzzles in ink."],
    romantic: ["Your mind was the thing I fell for first. Everything else is just evidence.","Talking to you is the closest I get to thinking clearly about unclear things.","Your perspective on things is so refreshing. I never would have thought of that.","You make ideas feel like places I want to live.","I bet you do crossword puzzles in ink. I find that unreasonably attractive."],
    funny: ["I bet you do crossword puzzles in ink.","Your brain is running software the rest of us don't have access to yet.","You think the way chocolate ninjas siege the castle of flavor — completely and without warning.","Your mind went somewhere just now and I'm still catching up from three turns ago.","You figured that out fast enough to be mildly unsettling. Well done."],
    witty: ["You have the kind of intelligence that wears its work lightly.","You process things at a speed that should come with some kind of disclaimer.","The way you think is the mental equivalent of parallel parking perfectly on the first try.","You see what's possible before other people see the problem. That's not nothing.","Your mind is aggressively useful and I mean that as the highest compliment."],
    inspirational: ["The way you think is a gift you probably underestimate.","Your perspective is genuinely one of the useful ones. The world needs more of it.","You see what's possible before other people see the problem.","Your curiosity is the kind that makes other people curious. That compounds."],
    cheeky: ["Your brain has absolutely no business functioning this well.","You're one of those people who makes everyone else feel like they should read more.","Your intelligence is aggressive and I mean that as the highest compliment.","You're clever enough to know exactly what you're doing and charming enough to get away with it."]
  },
  heart: {
    sincere: ["I admire your ability to set boundaries and take care of yourself.","I wish I were half the human you are.","You have a really kind face. Not everyone does.","You always know exactly what to say to make people feel understood.","Your kindness isn't loud. That's what makes it real.","You make people feel seen without making a production of it."],
    romantic: ["I wish I were half the human you are.","You make me want to be better at being a person. That's the highest thing.","Your kindness is the kind that doesn't announce itself. I noticed anyway.","You care about things carefully. I find that beautiful.","You are such a thoughtful person. And you make it look effortless."],
    funny: ["You're so caring, you probably apologize to furniture when you bump into it.","Your generosity makes Santa Claus look like he's working with a limited budget.","You remember things about people that people have forgotten about themselves.","You're the human equivalent of finding a twenty in a jacket you haven't worn since winter."],
    witty: ["You make people feel seen, which sounds simple and is actually very hard.","Your empathy is so calibrated it should come with a user manual for the rest of us.","You carry people's stories with care. Most people don't even notice they're doing it.","Your generosity has the rare quality of never making the other person feel small."],
    inspirational: ["You remind people that being genuinely kind is still a viable way to move through the world.","The care you show people is the kind that sticks with them. Long after.","You treat people like they matter. The ones who notice carry that with them.","Your compassion is the quiet kind. Which is the kind that lasts."],
    cheeky: ["You're almost aggressively kind and honestly it sets an unfair standard for the rest of us.","The amount of care you put into people is frankly excessive and completely appreciated.","You're too good at this whole being a decent human thing. It raises the bar for everyone."]
  },
  humor: {
    sincere: ["Your laugh is so distinct it works like a beacon. People move toward it.","You have an amazing sense of humor that never punches down. That's rare.","You make people laugh and feel good about themselves at the same time. Not easy.","Your timing is a gift. You know exactly when the room needs you."],
    romantic: ["Your laugh is one of my favorite sounds. I collect moments that cause it.","You make me laugh at things I didn't know were funny until you pointed at them.","You're funnier than you realize. Which somehow makes it funnier."],
    funny: ["You're funnier than a cat video marathon and significantly more self-aware.","Your puns should probably be regulated by some kind of international body.","You make things funny without trying and trying without being unfunny. Both are hard.","Your humor is a public service and I think it deserves recognition."],
    witty: ["Your wit is the kind that arrives exactly on time and leaves before it overstays.","You're funny in a way that makes other people feel smart for getting it.","Your sense of humor is so well-calibrated it makes the rest of us look like we're still tuning."],
    inspirational: ["You use humor to make hard things lighter. That's a form of generosity.","Your ability to find the funny in difficult moments is a kind of courage.","You make people laugh during the parts of life where laughter feels impossible. That matters."],
    cheeky: ["You're funnier than you have any right to be and I'm mildly annoyed about it.","Your sense of humor is aggressive and consistent and I respect the commitment.","You made that funny. I don't know how. Don't explain it."]
  },
  work: {
    sincere: ["You are such a thoughtful planner. I admire how proactive you are.","The way you show up for things — consistently, quietly — matters more than you know.","You do the work without making it about doing the work. That's rare.","I always admire how you handle stressful situations with such calm and grace.","Your follow-through is the kind people quietly rely on."],
    romantic: ["Watching you work is one of my favorite things. You probably don't know that.","You take things seriously without taking yourself too seriously. I find that attractive.","The way you handle pressure — that particular calm — is genuinely something."],
    funny: ["You finish things. In this economy. Legendary.","You are the human equivalent of a completed to-do list.","Your work ethic makes busy bees look like they're on an extended sabbatical.","In the event of a zombie apocalypse I would put you in charge of logistics immediately."],
    witty: ["You make competence look like a casual choice.","You're the kind of person who gets things done before anyone realizes things needed doing.","Your follow-through is the stuff of quiet legend.","You could absolutely be doing less and getting away with it. The fact that you don't is what separates you."],
    inspirational: ["You work like someone who believes what they're doing matters. And it does.","Your consistency is a kind of courage most people overlook.","The standard you hold yourself to quietly raises the bar for everyone near you.","You remind people that doing good work with integrity is still possible."],
    cheeky: ["Your work ethic is aggressively competent and I'm taking notes.","You finish things. Every time. It's a little much. Keep going.","You're annoyingly reliable. I say that with nothing but admiration and mild jealousy."]
  },
  cooking: {
    sincere: ["The balance of flavors here is incredible. I can tell you put real thought into this.","You can taste that this was made with actual care. That's not nothing.","This is the kind of food that makes you slow down and pay attention.","You made something from ingredients and turned it into a memory. That's a real skill."],
    romantic: ["You made this for me and I haven't gotten over it yet.","There's something deeply attractive about a person who feeds people this well.","This meal is the most loving thing that happened to me today."],
    funny: ["This food tastes like a horde of chocolate ninjas sieging the castle of my mind and killing the shogun of flavor.","I don't know what you did to this but it should be studied.","I came here for dinner and left with a new life philosophy.","This is so good it's almost suspicious. What did you put in this."],
    witty: ["You cook the way good writers write — you know exactly when to stop adding things.","This is the rare meal where every element earns its place on the plate.","You have an editor's eye for flavor. Nothing here is accidental."],
    inspirational: ["Cooking for people is an act of generosity. This meal is proof you understand that.","Food made with care tastes different. This tastes like you cared.","You have a gift for making people feel welcome through the way you feed them."],
    cheeky: ["Okay but who taught you to do this and do they take students.","This is genuinely better than most things I've paid for. Don't let it go to your head.","You cooked this like you had something to prove. I'm glad you did.","The audacity of this being this good on a weeknight."]
  },
  style: {
    sincere: ["You have the absolute best taste. It shows in everything you choose.","You dress like someone who has opinions and knows where things are.","You look like you were put together on purpose. Every time.","There's a considered quality to how you present yourself. It works."],
    romantic: ["You're butter upon bacon — completely unnecessary and absolutely essential.","I could not have imagined you into existence. The universe had to do that.","You look like the answer to a question I didn't know I was asking."],
    funny: ["Your teeth look like they were polished by elves while you slept.","You look this good and you're not even trying. It's genuinely inconvenient for everyone else.","You're pretty tall. Good job.","I thought you'd be smaller. I was wrong on every level.","If you were a fruit, you'd be a fine-apple. Obviously."],
    witty: ["You have the rare quality of looking exactly like yourself and pulling it off completely.","You look like someone who does crossword puzzles in ink.","You dress like the protagonist of a film where things work out.","You look like you showed up on purpose. Most people don't."],
    inspirational: ["You wear your story well.","You look like someone who has been through things and came out the other side.","There is a quiet confidence in how you carry yourself. It says something."],
    cheeky: ["You have objectively great taste and I think you know it.","The audacity of looking that good while also being that nice.","You're doing a lot with what you've got and the results are frankly unfair.","You walk into rooms like the protagonist of a film about someone who walks into rooms well."]
  }
};
 
const childSafe = {
  tones: ['sincere','funny','witty','inspirational'],
  aspects: ['presence','mind','heart','humor','work']
};
 
function generate() {
  let tone = document.getElementById('tone').value;
  let aspect = document.getElementById('aspect').value;
  const age = document.getElementById('age').value;
 
  if (age === 'child') {
    if (!childSafe.tones.includes(tone)) tone = 'sincere';
    if (aspect === 'cooking' || aspect === 'style') aspect = 'heart';
  }
 
  if (aspect === 'random') {
    const aspects = Object.keys(pool);
    const safe = age === 'child' ? childSafe.aspects : aspects;
    aspect = safe[Math.floor(Math.random() * safe.length)];
  }
 
  const tonePool = pool[aspect][tone] || pool[aspect]['sincere'];
  const compliment = tonePool[Math.floor(Math.random() * tonePool.length)];
 
  document.getElementById('complimentText').textContent = compliment;
  const out = document.getElementById('output');
  out.classList.remove('visible');
  void out.offsetWidth;
  out.classList.add('visible');
  document.getElementById('copyBtn').textContent = 'copy';
}
 
function copyIt() {
  const text = document.getElementById('complimentText').textContent;
  navigator.clipboard.writeText(text).then(() => {
    document.getElementById('copyBtn').textContent = 'copied!';
    setTimeout(() => document.getElementById('copyBtn').textContent = 'copy', 2000);
  });
}
</script>
</body>
</html>
 
