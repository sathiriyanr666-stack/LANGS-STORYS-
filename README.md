<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Langs Stories</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}

:root{
  --bg:#090909;
  --surface:#151515;
  --surface2:#202020;
  --text:#f5f5f5;
  --muted:#999;
  --primary:#e50914;
  --border:#292929;
}

body{
  background:var(--bg);
  color:var(--text);
  font-family:Arial,sans-serif;
  line-height:1.6;
}

button,input{
  font:inherit;
}

button{
  cursor:pointer;
}

header{
  position:sticky;
  top:0;
  z-index:20;
  background:rgba(9,9,9,.96);
  border-bottom:1px solid var(--border);
  backdrop-filter:blur(10px);
}

.header-inner{
  max-width:1100px;
  margin:auto;
  min-height:70px;
  padding:12px 18px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:12px;
}

.logo{
  color:white;
  font-weight:bold;
  letter-spacing:2px;
  font-size:21px;
  cursor:pointer;
}

.logo small{
  display:block;
  color:#777;
  font-size:9px;
  letter-spacing:2px;
  margin-top:2px;
}

.nav{
  display:flex;
  gap:5px;
}

.nav button{
  background:transparent;
  color:#aaa;
  border:0;
  padding:9px 10px;
  border-radius:7px;
}

.nav button:hover,
.nav button.active{
  background:var(--surface2);
  color:white;
}

.lang{
  display:flex;
  background:var(--surface2);
  padding:3px;
  border-radius:30px;
}

.lang button{
  border:0;
  background:transparent;
  color:#888;
  padding:7px 10px;
  border-radius:25px;
  font-size:12px;
}

.lang button.active{
  background:#fff;
  color:#111;
}

main{
  max-width:1100px;
  margin:auto;
}

.hero{
  padding:55px 20px;
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:35px;
  align-items:center;
}

.kicker{
  color:var(--primary);
  font-size:12px;
  letter-spacing:3px;
  text-transform:uppercase;
}

.hero h1{
  font-size:clamp(38px,6vw,65px);
  line-height:1.05;
  margin:15px 0;
}

.hero p{
  color:var(--muted);
  max-width:560px;
  font-size:16px;
}

.hero-img{
  min-height:330px;
  border-radius:20px;
  background:
    radial-gradient(circle at 50% 35%,#5a2020 0,#1a0b0b 35%,#0b0b0b 72%);
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  border:1px solid var(--border);
  box-shadow:0 20px 70px rgba(0,0,0,.5);
}

.hero-img span{
  font-size:55px;
}

.btn{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:8px;
  border:0;
  border-radius:8px;
  padding:13px 19px;
  background:var(--primary);
  color:white;
  font-weight:bold;
  margin-top:25px;
}

.btn.secondary{
  background:var(--surface2);
  border:1px solid var(--border);
}

.section{
  padding:20px;
}

.section-title{
  display:flex;
  align-items:center;
  justify-content:space-between;
  margin-bottom:18px;
}

.section-title h2{
  font-size:25px;
}

.featured{
  display:grid;
  grid-template-columns:1fr 1fr;
  overflow:hidden;
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:18px;
}

.cover{
  min-height:320px;
  background:linear-gradient(145deg,#3a1818,#111);
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:65px;
}

.story-info{
  padding:28px;
  display:flex;
  flex-direction:column;
  justify-content:center;
}

.badge{
  display:inline-block;
  width:max-content;
  background:#292929;
  padding:5px 10px;
  border-radius:20px;
  font-size:11px;
  color:#ccc;
}

.story-info h3{
  font-size:32px;
  margin:12px 0;
}

.muted{
  color:var(--muted);
}

.grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:18px;
}

.card{
  overflow:hidden;
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:15px;
  transition:.2s;
}

.card:hover{
  transform:translateY(-4px);
  border-color:#555;
}

.card-cover{
  height:210px;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:55px;
  background:linear-gradient(145deg,#251313,#101010);
}

.card-body{
  padding:18px;
}

.card-body h3{
  font-size:20px;
  margin:8px 0;
}

.card-body p{
  color:var(--muted);
  font-size:13px;
}

.meta{
  display:flex;
  gap:8px;
  align-items:center;
  color:#777;
  font-size:11px;
}

.page{
  padding:40px 20px 70px;
}

.page h1{
  font-size:42px;
  margin:10px 0;
}

.search{
  position:relative;
  margin:25px 0 15px;
}

.search input{
  width:100%;
  background:var(--surface);
  border:1px solid var(--border);
  color:white;
  padding:14px 16px;
  border-radius:10px;
  outline:none;
}

.search input:focus{
  border-color:#666;
}

.chips{
  display:flex;
  gap:8px;
  overflow-x:auto;
  padding:5px 0 15px;
}

.chips button{
  flex:none;
  border:0;
  border-radius:25px;
  padding:9px 15px;
  background:var(--surface2);
  color:#aaa;
}

.chips button.active{
  background:var(--primary);
  color:white;
}

.reader{
  max-width:750px;
  margin:auto;
  padding:45px 20px 80px;
}

.reader-top{
  display:flex;
  justify-content:space-between;
  gap:10px;
  flex-wrap:wrap;
}

.reader h1{
  font-size:clamp(32px,7vw,54px);
  line-height:1.1;
  margin:15px 0;
}

.reader .excerpt{
  color:#999;
  font-size:17px;
  margin-bottom:30px;
}

.reader p{
  margin:0 0 22px;
  color:#ddd;
  font-size:18px;
}

.reader-controls{
  display:flex;
  gap:8px;
  flex-wrap:wrap;
  margin:20px 0 30px;
}

.small-btn{
  background:var(--surface2);
  border:1px solid var(--border);
  color:white;
  border-radius:8px;
  padding:9px 13px;
}

.progress{
  height:4px;
  background:#222;
  border-radius:5px;
  margin:20px 0 35px;
  overflow:hidden;
}

.progress div{
  height:100%;
  background:var(--primary);
  width:0%;
}

.about{
  max-width:720px;
  margin:auto;
}

.about p{
  color:#ccc;
  font-size:17px;
  margin:20px 0;
}

.empty{
  padding:50px 0;
  text-align:center;
  color:#888;
}

footer{
  border-top:1px solid var(--border);
  padding:35px 20px;
  text-align:center;
  color:#555;
  margin-top:40px;
}

@media(max-width:800px){
  .hero{
    grid-template-columns:1fr;
  }

  .featured{
    grid-template-columns:1fr;
  }

  .grid{
    grid-template-columns:repeat(2,1fr);
  }

  .nav{
    display:none;
  }
}

@media(max-width:500px){
  .grid{
    grid-template-columns:1fr;
  }

  .hero{
    padding-top:35px;
  }

  .hero-img{
    min-height:230px;
  }

  .page h1{
    font-size:34px;
  }

  .reader p{
    font-size:17px;
  }
}
</style>
</head>

<body>

<header>
  <div class="header-inner">

    <div class="logo" onclick="showHome()">
      LANGS STORIES
      <small>EVERY STORY HAS A SECRET</small>
    </div>

    <div class="nav">
      <button id="navHome" onclick="showHome()">Home</button>
      <button id="navStories" onclick="showLibrary()">Library</button>
      <button id="navSaved" onclick="showSaved()">Saved</button>
      <button id="navAbout" onclick="showAbout()">About</button>
    </div>

    <div class="lang">
      <button id="enBtn" onclick="setLang('en')">EN</button>
      <button id="taBtn" onclick="setLang('ta')">தமிழ்</button>
    </div>

  </div>
</header>

<div id="app"></div>

<footer>
  © 2026 LANGS STORIES 🎬<br>
  <span id="footerText"></span>
</footer>

<script>
const stories = [
{
 slug:"the-lamp-that-remembered",
 category:"village",
 emoji:"🏮",
 minutes:5,
 featured:true,
 title:{
  en:"The Lamp That Remembered",
  ta:"நினைவில் நிற்கும் விளக்கு"
 },
 excerpt:{
  en:"A brass lamp in Thenpalai keeps every kindness it has ever seen, and lights the lane accordingly.",
  ta:"தேன்பாலையில் ஒரு பித்தளை விளக்கு, பார்த்த ஒவ்வொரு அன்பையும் நினைவில் வைத்து பாதையை ஒளிரச் செய்கிறது."
 },
 place:{en:"Thenpalai",ta:"தேன்பாலை"},
 paragraphs:[
 {
  en:"In the village of Thenpalai, a brass lamp sat on the stone ledge of Meera’s house. It was older than the neem tree, older than the well. Every evening Meera’s mother filled it with oil and struck a match. The flame was small, but it reached farther than it should.",
  ta:"தேன்பாலை என்ற ஊரில், மீரா வீட்டின் கல் ஜன்னல் விளிம்பில் ஒரு பித்தளை விளக்கு இருந்தது. வேப்ப மரத்தை விட பழையது, கிணற்றை விட பழையது. மாலைதோறும் மீராவின் அம்மா எண்ணெய் ஊற்றி தீமூட்டினாள். சுடர் சிறியது. ஆனால் அது எட்ட வேண்டியதை விட தூரம் எட்டியது."
 },
 {
  en:"People walking home from the fields said the lamp knew their names. When old Raman was late, the light stretched down the lane until his stick found the path. When the schoolteacher returned with a bag of books, the flame leaned toward the gate as if to say, you are not alone.",
  ta:"வயலிலிருந்து நடந்து வருபவர்கள், விளக்கு அவர்கள் பெயரை அறிந்திருக்கிறது என்றார்கள். வயதான ராமன் தாமதமானால், வெளிச்சம் சந்து வழியே நீண்டு அவன் கைத்தடி பாதையைக் கண்டடையும். ஆசிரியர் புத்தகப் பையுடன் திரும்பினால், சுடர் வாசலை நோக்கி சாய்ந்து, நீ தனியாக இல்லை என்று சொல்வது போலிருந்தது."
 },
 {
  en:"Meera asked her grandmother why the lamp was so kind. “It remembers,” said Paati. “Every time someone is helped in this house, the lamp keeps a little of that kindness. Kindness does not go out. It waits.”",
  ta:"விளக்கு ஏன் இவ்வளவு அன்பாக இருக்கிறது என்று மீரா பாட்டியிடம் கேட்டாள். “அது நினைவில் வைக்கிறது,” என்றாள் பாட்டி. “இந்த வீட்டில் யாருக்காவது உதவி கிடைக்கும்போதெல்லாம், விளக்கு அந்த அன்பில் ஒரு சிறு பகுதியை வைத்துக்கொள்கிறது. அன்பு அணைவதில்லை. அது காத்திருக்கிறது.”"
 },
 {
  en:"One monsoon night the oil ran low. Meera was afraid the lane would go dark. She sat beside the lamp and told it every kind thing she could remember: the neighbor who shared rice, the boy who carried water for the widow, the stranger who mended the well.",
  ta:"ஒரு மழைக்கால இரவில் எண்ணெய் குறைந்தது. சந்து இருண்டுவிடும் என்று மீரா பயந்தாள். விளக்கு அருகில் அமர்ந்து, நினைவில் இருந்த அன்பான செயல்களைச் சொன்னாள். அரிசி பகிர்ந்த அயலார். விதவைக்குத் தண்ணீர் சுமந்த சிறுவன். கிணற்றைச் சரிசெய்த அந்நியர்."
 },
 {
  en:"The flame grew steady. It did not grow bigger. It grew sure. In the morning the whole village had found its way home. Meera still fills the lamp. She has learned that a small light, if it remembers, is enough.",
  ta:"சுடர் நிலைபெற்றது. பெரிதாகவில்லை. உறுதியானது. காலையில் ஊர் முழுவதும் வீடு திரும்பியிருந்தது. மீரா இன்னும் விளக்கில் எண்ணெய் ஊற்றுகிறாள். நினைவில் நிற்கும் சிறிய ஒளி போதும் என்பதை அவள் கற்றுக்கொண்டாள்."
 }
 ]
},

{
 slug:"mango-season",
 category:"friendship",
 emoji:"🥭",
 minutes:4,
 title:{en:"Mango Season",ta:"மாம்பழக் காலம்"},
 excerpt:{
  en:"Arun and Divya wait for the first mango of summer, and learn that waiting is sweeter when it is shared.",
  ta:"கோடையின் முதல் மாம்பழத்துக்காக அருணும் திவ்யாவும் காத்திருக்கிறார்கள். பகிர்ந்த காத்திருப்பு இனிப்பு என்பதை அறிகிறார்கள்."
 },
 place:{en:"A courtyard in Madurai",ta:"மதுரை முற்றம்"},
 paragraphs:[
 {
  en:"The mango tree in Arun’s courtyard kept its own calendar. When the leaves grew darker, schoolbags felt heavier. When the first pale fruit appeared, the whole lane began to look up.",
  ta:"அருணின் முற்றத்தில் இருந்த மாமரம் தன் சொந்த நாட்காட்டியை வைத்திருந்தது. இலைகள் அடர்ந்தால் பள்ளிப்பைகள் கனத்தன. முதல் வெளிறிய பழம் தோன்றியதும், சந்து முழுவதும் மேலே பார்க்கத் தொடங்கியது."
 },
 {
  en:"Divya lived across the wall. She could not see the highest branch, but she could hear Arun counting. “Not yet,” he would call. “Still green.” She answered by rattling the latch, which meant, I am waiting too.",
  ta:"திவ்யா சுவருக்கு அப்பால் வசித்தாள். உயர்ந்த கிளையை அவளால் பார்க்க முடியவில்லை. ஆனால் அருண் எண்ணும் குரலைக் கேட்க முடிந்தது. “இன்னும் இல்லை,” என்று அருண் கூவுவான். “இன்னும் பச்சையாக இருக்கிறது.” அவள் தாழை அசைத்து பதில் சொன்னாள். நானும் காத்திருக்கிறேன் என்று."
 },
 {
  en:"On the third Thursday of Vaikasi, a mango loosened itself and fell into the basket Arun had placed. He did not eat it. He climbed the wall with the fruit wrapped in a towel.",
  ta:"வைகாசி மூன்றாம் வியாழக்கிழமை, ஒரு மாம்பழம் தானாகவே நழுவி, அருண் வைத்திருந்த கூடையில் விழுந்தது. அவர் அதைச் சாப்பிடவில்லை. பழத்தை துணியில் சுற்றிக்கொண்டு சுவரை ஏறினார்."
 },
 {
  en:"They sat in the shade of Divya’s neem and split it with a steel spoon. The first slice was for the tree. The second was for Paati, who had once said that mangoes taste of patience. The rest they ate slowly.",
  ta:"திவ்யாவின் வேப்ப நிழலில் அமர்ந்து எஃகுக் கரண்டியால் பிரித்தனர். முதல் துண்டு மரத்துக்கு. இரண்டாம் துண்டு பாட்டிக்கு. மாம்பழம் பொறுமையின் சுவை என்று அவர் சொல்லியிருந்தார். மீதியை மெதுவாகச் சாப்பிட்டனர்."
 },
 {
  en:"The next week there were many mangoes. They still saved the first of each day for someone who had not tasted it yet. That, Arun decided, was the real season.",
  ta:"அடுத்த வாரம் மாம்பழங்கள் நிறைய வந்தன. இருந்தாலும் ஒவ்வொரு நாளும் முதல் பழத்தை இன்னும் சுவைக்காதவருக்காக வைத்தனர். அதுதான் உண்மையான காலம் என்று அருண் முடிவு செய்தார்."
 }
 ]
},

{
 slug:"the-moons-extra-star",
 category:"night",
 emoji:"🌙",
 minutes:5,
 title:{en:"The Moon’s Extra Star",ta:"நிலவின் கூடுதல் நட்சத்திரம்"},
 excerpt:{
  en:"On a terrace in Coimbatore, a sleepless boy finds a star that does not belong — and a wish that is not his.",
  ta:"கோயம்புத்தூர் மாடியில், தூங்க முடியாத ஒரு சிறுவன் தனக்குச் சொந்தமில்லாத ஒரு நட்சத்திரத்தையும், தனக்குச் சொந்தமில்லாத ஒரு விருப்பத்தையும் காண்கிறான்."
 },
 place:{en:"A terrace in Coimbatore",ta:"கோயம்புத்தூர் மாடி"},
 paragraphs:[
 {
  en:"Kavin could not sleep. The fan turned. The street dog made its usual speech. On the terrace the moon was so large it seemed to have borrowed light from tomorrow.",
  ta:"கவினுக்குத் தூக்கம் வரவில்லை. விசிறி சுற்றியது. தெரு நாய் வழக்கம் போல் பேசியது. மாடியில் நிலா அவ்வளவு பெரியதாக இருந்தது, நாளைக்கான வெளிச்சத்தை கடன் வாங்கியது போலிருந்தது."
 },
 {
  en:"He counted stars the way his science teacher had taught him: not all of them, only the ones that stayed still. One star did not stay still. It hung a little apart, brighter than it had any right to be.",
  ta:"அறிவியல் ஆசிரியர் சொன்னபடி நட்சத்திரங்களை எண்ணினான். எல்லாவற்றையும் அல்ல, அசையாமல் இருப்பவை மட்டும். ஒரு நட்சத்திரம் அசையாமல் இல்லை. சற்று தனியாகத் தொங்கியது. இருக்க வேண்டியதை விட பிரகாசமாக இருந்தது."
 },
 {
  en:"“You are extra,” Kavin told it, politely. The star did not answer. But the air on the terrace felt as if someone had left a sentence unfinished.",
  ta:"“நீ கூடுதல்,” என்று கவின் மரியாதையாகச் சொன்னான். நட்சத்திரம் பதில் சொல்லவில்லை. ஆனால் மாடிக் காற்று, யாரோ ஒரு வாக்கியத்தை முடிக்காமல் விட்டுவிட்டது போலிருந்தது."
 },
 {
  en:"He remembered his little sister asking for a story about a moon that kept a spare star for people who had used up their wishes. Kavin sat on the mat and finished the story in a whisper.",
  ta:"தன் தங்கை, விருப்பங்களைச் செலவழித்தவர்களுக்காக நிலா ஒரு உதிரி நட்சத்திரத்தை வைத்திருக்கும் கதையைக் கேட்டிருந்தது நினைவுக்கு வந்தது. கவின் பாயில் அமர்ந்து கதையை மெதுவாக முடித்தான்."
 },
 {
  en:"In the morning the star was gone. Kavin told his sister the ending at breakfast. She nodded, as if she had known it all along, and asked for toast.",
  ta:"காலையில் நட்சத்திரம் இல்லை. காலை உணவில் கவின் தங்கைக்கு முடிவைச் சொன்னான். அவள் தலையாட்டினாள், எல்லாம் ஏற்கனவே தெரியும் என்பது போல, பிறகு ரொட்டி கேட்டாள்."
 }
 ]
},

{
 slug:"rain-on-the-terrace",
 category:"family",
 emoji:"🌧️",
 minutes:4,
 title:{en:"Rain on the Terrace",ta:"மாடியில் மழை"},
 excerpt:{
  en:"The first monsoon arrives, and a grandmother teaches her family that rain remembers names.",
  ta:"முதல் பருவமழை வருகிறது. மழை பெயர்களை நினைவில் வைக்கும் என்று பாட்டி குடும்பத்துக்குச் சொல்கிறார்."
 },
 place:{en:"Tirunelveli",ta:"திருநெல்வேலி"},
 paragraphs:[
 {
  en:"The first rain of the year did not knock. It arrived all at once, like a relative who had been waiting at the gate.",
  ta:"ஆண்டின் முதல் மழை கதவு தட்டவில்லை. வாசலில் காத்திருந்த உறவினர் போல ஒரே நேரத்தில் வந்தது."
 },
 {
  en:"On the terrace in Tirunelveli, banana leaves turned into drums, and the family brought out steel tumblers of tea as if they had been expecting a guest.",
  ta:"திருநெல்வேலி மாடியில் வாழை இலைகள் மேளமான. குடும்பம் எஃகு டம்ளர்களில் தேநீர் கொண்டு வந்தது, விருந்தினரை எதிர்பார்த்தது போல."
 },
 {
  en:"Paati said, “Rain has a good memory. If you speak kindly while it falls, it carries the words to the wells.”",
  ta:"பாட்டி சொன்னார்: “மழைக்கு நல்ல நினைவு இருக்கிறது. அது விழும்போது அன்பாகப் பேசினால், வார்த்தைகளைக் கிணற்றுக்குக் கொண்டு செல்லும்.”"
 },
 {
  en:"They took turns saying names into the rain: the cousin in Chennai, the retired teacher, and the neighbor’s new baby.",
  ta:"மழையில் பெயர்களைச் சொல்ல முறை வைத்தனர்: சென்னையில் இருக்கும் உறவு, ஓய்வு பெற்ற ஆசிரியர், அயலார் வீட்டுப் புதிய குழந்தை."
 },
 {
  en:"When the rain thinned, the terrace smelled of wet brick and cardamom. Paati poured the last of the tea.",
  ta:"மழை மெலிந்ததும் மாடியில் நனைந்த செங்கல் மற்றும் ஏலக்காய் வாசம். பாட்டி கடைசித் தேநீரை ஊற்றினார்."
 }
 ]
}
];

const copy={
 en:{
  tagline:"A small library of stories, in English and Tamil.",
  heroKicker:"English · Tamil",
  heroTitle:"Stories that travel in two languages.",
  heroBody:"Quiet tales of lamps, rain, mangoes, and moonlight. Read each story in English or Tamil — the same voice, two homes.",
  browse:"Browse the library",
  featured:"Featured",
  latest:"From the library",
  allStories:"All stories",
  library:"Library",
  saved:"Saved",
  about:"About",
  read:"Read story",
  minutes:"min",
  search:"Search titles and places",
  noResults:"No stories match that search.",
  save:"Save",
  savedStory:"Saved ✓",
  continue:"Continue reading",
  next:"Next story",
  prev:"Previous",
  back:"Library",
  textSize:"Text size",
  aboutTitle:"A library with two voices",
  empty:"Nothing saved yet. Open a story and tap Save to keep it here.",
  count:"Original stories",
  footer:"Written for reading aloud, and for reading slowly.",
  categories:{
   all:"All",village:"Village",friendship:"Friendship",night:"Night",
   family:"Family",sea:"Sea",animals:"Animals",magic:"Gentle magic"
  }
 },
 ta:{
  tagline:"ஆங்கிலம் மற்றும் தமிழில் ஒரு சிறிய கதை நூலகம்.",
  heroKicker:"ஆங்கிலம் · தமிழ்",
  heroTitle:"இரண்டு மொழிகளில் பயணிக்கும் கதைகள்.",
  heroBody:"விளக்கு, மழை, மாம்பழம், நிலவொளி பற்றிய அமைதியான கதைகள். ஒவ்வொரு கதையையும் ஆங்கிலத்திலும் தமிழிலும் படியுங்கள்.",
  browse:"நூலகத்தைப் பார்",
  featured:"சிறப்புக் கதை",
  latest:"நூலகத்திலிருந்து",
  allStories:"அனைத்துக் கதைகள்",
  library:"நூலகம்",
  saved:"சேமித்தவை",
  about:"பற்றி",
  read:"கதையைப் படி",
  minutes:"நிமிடம்",
  search:"தலைப்புகளையும் இடங்களையும் தேடு",
  noResults:"பொருந்தும் கதைகள் இல்லை.",
  save:"சேமி",
  savedStory:"சேமிக்கப்பட்டது ✓",
  continue:"தொடர்ந்து படி",
  next:"அடுத்த கதை",
  prev:"முந்தையது",
  back:"நூலகம்",
  textSize:"எழுத்து அளவு",
  aboutTitle:"இரண்டு குரல்கள் கொண்ட நூலகம்",
  empty:"இன்னும் கதைகள் சேமிக்கப்படவில்லை. ஒரு கதையைத் திறந்து சேமி என்பதை அழுத்துங்கள்.",
  count:"அசல் கதைகள்",
  footer:"சத்தமாகப் படிக்கவும், மெதுவாகப் படிக்கவும் எழுதப்பட்டவை.",
  categories:{
   all:"அனைத்தும்",village:"ஊர்",friendship:"நட்பு",night:"இரவு",
   family:"குடும்பம்",sea:"கடல்",animals:"விலங்குகள்",magic:"மென்மையான மாயம்"
  }
 }
};

let lang=localStorage.getItem("langs-lang") || "en";
let saved=JSON.parse(localStorage.getItem("langs-saved") || "[]");
let progress=JSON.parse(localStorage.getItem("langs-progress") || "{}");
let lastRead=localStorage.getItem("langs-last-read");
let currentCategory="all";
let currentQuery="";
let currentStory=null;
let textSize=18;

function saveData(){
 localStorage.setItem("langs-saved",JSON.stringify(saved));
 localStorage.setItem("langs-progress",JSON.stringify(progress));
 if(lastRead)localStorage.setItem("langs-last-read",lastRead);
}

function setLang(l){
 lang=l;
 localStorage.setItem("langs-lang",l);
 document.documentElement.lang=l;
 updateLangButtons();
 renderCurrent();
}

function updateLangButtons(){
 document.getElementById("enBtn").classList.toggle("active",lang==="en");
 document.getElementById("taBtn").classList.toggle("active",lang==="ta");
}

function categoryName(c){
 return copy[lang].categories[c];
}

function getStory(slug){
 return stories.find(s=>s.slug===slug);
}

function setActive(id){
 ["navHome","navStories","navSaved","navAbout"].forEach(x=>{
   document.getElementById(x).classList.remove("active");
 });
 if(id)document.getElementById(id).classList.add("active");
}

function showHome(){
 currentStory=null;
 setActive("navHome");
 renderHome();
 window.scrollTo(0,0);
}

function showLibrary(){
 currentStory=null;
 setActive("navStories");
 renderLibrary();
 window.scrollTo(0,0);
}

function showSaved(){
 currentStory=null;
 setActive("navSaved");
 renderSaved();
 window.scrollTo(0,0);
}

function showAbout(){
 currentStory=null;
 setActive("navAbout");
 renderAbout();
 window.scrollTo(0,0);
}

function renderCurrent(){
 if(currentStory) renderReader(currentStory.slug);
 else {
   const active=document.querySelector(".nav button.active");
   if(active && active.id==="navStories") renderLibrary();
   else if(active && active.id==="navSaved") renderSaved();
   else if(active && active.id==="navAbout") renderAbout();
   else renderHome();
 }
 updateLangButtons();
}

function storyCard(s){
 return `
 <div class="card" onclick="openStory('${s.slug}')">
   <div class="card-cover">${s.emoji}</div>
   <div class="card-body">
     <div class="meta">
       <span class="badge">${categoryName(s.category)}</span>
       <span>◷ ${s.minutes} ${copy[lang].minutes}</span>
     </div>
     <h3>${s.title[lang]}</h3>
     <p>${s.excerpt[lang]}</p>
     <p style="margin-top:12px">${s.place[lang]}</p>
   </div>
 </div>`;
}

function renderHome(){
 const featured=stories.find(s=>s.featured) || stories[0];
 const rest=stories.filter(s=>s.slug!==featured.slug);
 const cont=lastRead ? getStory(lastRead):null;
 const c=copy[lang];

 document.getElementById("app").innerHTML=`
 <main>

 <section class="hero">
   <div>
     <div class="kicker">${c.heroKicker}</div>
     <h1>${c.heroTitle}</h1>
     <p>${c.heroBody}</p>

     <button class="btn" onclick="showLibrary()">
       ${c.browse} →
     </button>

     ${cont ? `
       <button class="btn secondary" onclick="openStory('${cont.slug}')">
         ${c.continue}
       </button>
     `:""}
   </div>

   <div class="hero-img">
     <div>
       <span>📖</span>
       <h2>LANGS STORIES</h2>
       <p>${c.tagline}</p>
     </div>
   </div>
 </section>

 <section class="section">
   <div class="section-title">
     <h2>${c.featured}</h2>
   </div>

   <div class="featured" onclick="openStory('${featured.slug}')">
     <div class="cover">${featured.emoji}</div>
     <div class="story-info">
       <span class="badge">${categoryName(featured.category)}</span>
       <h3>${featured.title[lang]}</h3>
       <p class="muted">${featured.excerpt[lang]}</p>
       <p class="muted" style="margin-top:12px">
         ${featured.place[lang]} · ${featured.minutes} ${c.minutes}
       </p>
       <button class="btn">${c.read} →</button>
     </div>
   </div>
 </section>

 <section class="section">
   <div class="section-title">
     <h2>${c.latest}</h2>
     <button class="small-btn" onclick="showLibrary()">${c.allStories} →</button>
   </div>

   <div class="grid">
     ${rest.map(storyCard).join("")}
   </div>
 </section>

 </main>`;
}

function renderLibrary(){
 const c=copy[lang];
 const cats=["all","village","friendship","night","family","sea","animals","magic"];

 const filtered=stories.filter(s=>{
   const categoryOK=currentCategory==="all" || s.category===currentCategory;
   const q=currentQuery.toLowerCase().trim();

   const text=(
     s.title.en+" "+s.title.ta+" "+
     s.excerpt.en+" "+s.excerpt.ta+" "+
     s.place.en+" "+s.place.ta
   ).toLowerCase();

   return categoryOK && (!q || text.includes(q));
 });

 document.getElementById("app").innerHTML=`
 <main class="page">

   <div class="kicker">${c.count}</div>
   <h1>${c.library}</h1>
   <p class="muted">${c.tagline}</p>

   <div class="search">
     <input
       id="searchInput"
       value="${currentQuery}"
       placeholder="${c.search}"
       oninput="searchStories(this.value)"
     >
   </div>

   <div class="chips">
     ${cats.map(cat=>`
       <button
        class="${currentCategory===cat?"active":""}"
        onclick="chooseCategory('${cat}')">
        ${c.categories[cat]}
       </button>
     `).join("")}
   </div>

   ${
    filtered.length
    ? `<div class="grid">${filtered.map(storyCard).join("")}</div>`
    : `<div class="empty">${c.noResults}</div>`
   }

 </main>`;
}

function searchStories(value){
 currentQuery=value;
 renderLibrary();

 const input=document.getElementById("searchInput");
 if(input){
   input.focus();
   input.setSelectionRange(value.length,value.length);
 }
}

function chooseCategory(cat){
 currentCategory=cat;
 renderLibrary();
}

function renderSaved(){
 const c=copy[lang];
 const list=stories.filter(s=>saved.includes(s.slug));

 document.getElementById("app").innerHTML=`
 <main class="page">

   <h1>${c.saved}</h1>

   ${
    list.length
    ? `<div class="grid">${list.map(storyCard).join("")}</div>`
    : `
      <div class="empty">
        <p>${c.empty}</p>
        <button class="btn" onclick="showLibrary()">${c.browse}</button>
      </div>
    `
   }

 </main>`;
}

function renderAbout(){
 const c=copy[lang];

 const body=lang==="en"
 ? [
  "Langs Stories is a small reading room. Every tale here exists in English and in Tamil, so a family can share one story in two voices.",
  "The stories are original and short. They are meant to be read aloud on a terrace, or quietly on a bus. Nothing here is in a hurry.",
  "Save the ones you want to return to. They stay on this device. The library is free, and it is for anyone who likes a well-lit page."
 ]
 : [
  "Langs Stories ஒரு சிறிய வாசிப்பு அறை. இங்குள்ள ஒவ்வொரு கதையும் ஆங்கிலத்திலும் தமிழிலும் இருக்கிறது. ஒரு குடும்பம் ஒரே கதையை இரண்டு குரல்களில் பகிரலாம்.",
  "கதைகள் அசல், சுருக்கமானவை. மாடியில் சத்தமாகப் படிக்கவும், பேருந்தில் அமைதியாகப் படிக்கவும். இங்கு எதுவும் அவசரப்படவில்லை.",
  "திரும்பி வர விரும்பும் கதைகளைச் சேமியுங்கள். அவை இந்தச் சாதனத்திலேயே இருக்கும். இந்த நூலகம் இலவசம்."
 ];

 document.getElementById("app").innerHTML=`
 <main class="page">
   <div class="about">
     <div class="kicker">${c.heroKicker}</div>
     <h1>${c.aboutTitle}</h1>

     ${body.map(p=>`<p>${p}</p>`).join("")}

     <button class="btn" onclick="showLibrary()">
       ${c.browse}
     </button>
   </div>
 </main>`;
}

function openStory(slug){
 currentStory=slug;
 lastRead=slug;
 saveData();
 renderReader(slug);
 window.scrollTo(0,0);
}

function toggleSave(slug){
 if(saved.includes(slug)){
   saved=saved.filter(x=>x!==slug);
 }else{
   saved.push(slug);
 }

 saveData();
 renderReader(slug);
}

function changeTextSize(amount){
 textSize=Math.min(24,Math.max(15,textSize+amount));

 const content=document.getElementById("readerText");
 if(content)content.style.fontSize=textSize+"px";
}

function renderReader(slug){
 const s=getStory(slug);
 if(!s)return;

 currentStory=slug;
 lastRead=slug;
 saveData();

 const c=copy[lang];
 const index=stories.findIndex(x=>x.slug===slug);
 const next=stories[(index+1)%stories.length];
 const prev=stories[(index-1+stories.length)%stories.length];

 document.getElementById("app").innerHTML=`
 <main class="reader">

   <div class="reader-top">
     <button class="small-btn" onclick="showLibrary()">← ${c.back}</button>

     <button class="small-btn" onclick="toggleSave('${s.slug}')">
       ${saved.includes(s.slug) ? c.savedStory : "♡ "+c.save}
     </button>
   </div>

   <div style="margin-top:35px">
     <span class="badge">${categoryName(s.category)}</span>

     <h1>${s.title[lang]}</h1>

     <div class="meta">
       <span>${s.place[lang]}</span>
       <span>·</span>
       <span>◷ ${s.minutes} ${c.minutes}</span>
     </div>

     <p class="excerpt">${s.excerpt[lang]}</p>

     <div class="reader-controls">
       <button class="small-btn" onclick="changeTextSize(-1)">A−</button>
       <span class="small-btn">${c.textSize}</span>
       <button class="small-btn" onclick="changeTextSize(1)">A+</button>
     </div>

     <div class="progress">
       <div id="progressBar"></div>
     </div>

     <article id="readerText">
       ${s.paragraphs.map(p=>`<p>${p[lang]}</p>`).join("")}
     </article>

     <div class="reader-controls" style="margin-top:35px">
       <button class="small-btn" onclick="openStory('${prev.slug}')">
         ← ${c.prev}
       </button>

       <button class="small-btn" onclick="openStory('${next.slug}')">
         ${c.next} →
       </button>
     </div>

   </div>

 </main>`;

 document.getElementById("readerText").style.fontSize=textSize+"px";

 updateProgressBar();

 document.querySelector(".reader").addEventListener("scroll",()=>{});
}

function updateProgressBar(){
 const article=document.getElementById("readerText");
 const bar=document.getElementById("progressBar");

 if(!article || !bar)return;

 function update(){
   const rect=article.getBoundingClientRect();
   const total=article.offsetHeight-window.innerHeight;
   let value=0;

   if(total>0){
     value=Math.max(0,Math.min(1,(-rect.top+80)/total));
   }

   bar.style.width=(value*100)+"%";

   if(currentStory){
     progress[currentStory]=value;
     saveData();
   }
 }

 window.onscroll=update;
 update();
}

document.getElementById("footerText").textContent=copy[lang].footer;
updateLangButtons();
showHome();
</script>

</body>
</html>
