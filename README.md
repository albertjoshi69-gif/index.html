# CLASS-10-TRACKER
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#111827">
<title>Class 10 Chapter Tracker</title>
<style>
:root{color-scheme:dark;--bg:#0b1220;--panel:#151f30;--panel2:#1d2a3d;--text:#f3f6fb;--muted:#a8b4c7;--accent:#42c995;--line:#2a3950}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font:16px system-ui,-apple-system,Segoe UI,sans-serif}
main{max-width:760px;margin:auto;padding:22px 15px 50px}.top{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
h1{font-size:26px;margin:0 0 5px}.sub{color:var(--muted);font-size:13px}
.summary,.subject,.group{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:16px;margin-top:16px}
.stats{display:flex;justify-content:space-between;align-items:center;gap:12px}.percent{font-size:27px;font-weight:800;color:var(--accent)}
.track{height:11px;background:#29364a;border-radius:20px;overflow:hidden;margin:12px 0 8px}.fill{height:100%;width:0;background:var(--accent);transition:width .2s}
.muted{color:var(--muted);font-size:13px}.subject h2{font-size:19px;margin:0}.subject-head{display:flex;justify-content:space-between;align-items:center;gap:8px}
.count{font-size:13px;color:var(--accent);font-weight:700}.group{background:var(--panel2);padding:13px;margin-top:12px}.group h3{font-size:15px;margin:0 0 8px;color:#dbe6f5}
label.item{display:flex;align-items:flex-start;gap:11px;padding:9px 2px;border-top:1px solid #ffffff12;line-height:1.4;font-size:14px;cursor:pointer}
input[type=checkbox]{width:19px;height:19px;accent-color:var(--accent);flex:none;margin:0}
.item:has(input:checked) span{text-decoration:line-through;color:#9bb4a9}
button{border:1px solid var(--line);background:var(--panel2);color:var(--text);padding:10px 13px;border-radius:10px;font-weight:650;cursor:pointer}
button:active{transform:scale(.98)}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:14px}
.note{margin-top:18px;color:var(--muted);font-size:12px;line-height:1.5}
</style>
</head>
<body>
<main>
 <div class="top"><div><h1>My Class 10 Tracker</h1><div class="sub">CBSE • Chapter completion checklist</div></div><button id="reset">Reset all</button></div>
 <section class="summary">
  <div class="stats"><strong>Overall progress</strong><span class="percent" id="percent">0%</span></div>
  <div class="track"><div class="fill" id="fill"></div></div>
  <div class="stats muted"><span id="completed">0 completed</span><span id="remaining">0 remaining</span></div>
  <div class="actions"><button id="expand">Expand all</button><button id="collapse">Collapse all</button></div>
 </section>
 <div id="subjects"></div>
 <p class="note">Your ticks are saved automatically on this device in this browser. This checklist is a broad NCERT reference; compare it with your school's CBSE 2026–27 syllabus because chapter coverage can vary.</p>
</main>
<script>
const data = [
{name:"Mathematics (Standard)",groups:[
["Mathematics",["Real Numbers","Polynomials","Pair of Linear Equations in Two Variables","Quadratic Equations","Arithmetic Progressions","Triangles","Coordinate Geometry","Introduction to Trigonometry","Some Applications of Trigonometry","Circles","Areas Related to Circles","Surface Areas and Volumes","Statistics","Probability"]]]},
{name:"Science",groups:[
["Physics",["Light – Reflection and Refraction","The Human Eye and the Colourful World","Electricity","Magnetic Effects of Electric Current"]],
["Chemistry",["Chemical Reactions and Equations","Acids, Bases and Salts","Metals and Non-metals","Carbon and Its Compounds"]],
["Biology",["Life Processes","Control and Coordination","How do Organisms Reproduce?","Heredity","Our Environment"]]]},
{name:"Social Science",groups:[
["History",["The Rise of Nationalism in Europe","Nationalism in India","The Making of a Global World","The Age of Industrialisation","Print Culture and the Modern World"]],
["Geography",["Resources and Development","Forest and Wildlife Resources","Water Resources","Agriculture","Minerals and Energy Resources","Manufacturing Industries","Lifelines of National Economy"]],
["Political Science",["Power Sharing","Federalism","Gender, Religion and Caste","Political Parties","Outcomes of Democracy"]],
["Economics",["Development","Sectors of the Indian Economy","Money and Credit","Globalisation and the Indian Economy","Consumer Rights"]]]},
{name:"English",groups:[
["First Flight – Prose",["A Letter to God","Nelson Mandela: Long Walk to Freedom","Two Stories About Flying","From the Diary of Anne Frank","Glimpses of India","Mijbil the Otter","Madam Rides the Bus","The Sermon at Benares","The Proposal"]],
["First Flight – Poems",["Dust of Snow","Fire and Ice","A Tiger in the Zoo","How to Tell Wild Animals","The Ball Poem","Amanda!","The Trees","Fog","The Tale of Custard the Dragon","For Anne Gregory"]],
["Footprints Without Feet",["A Triumph of Surgery","The Thief's Story","The Midnight Visitor","A Question of Trust","Footprints Without Feet","The Making of a Scientist","The Necklace","Bholi","The Book That Saved the Earth"]]]},
{name:"Hindi (Course A)",groups:[
["क्षितिज – काव्य खंड",["सूरदास के पद","राम-लक्ष्मण-परशुराम संवाद","साखियाँ और सबद","आत्मकथ्य","उत्साह और अट नहीं रही है","यह दंतुरित मुस्कान और फसल","छाया मत छूना","कन्यादान","संगतकार"]],
["क्षितिज – गद्य खंड",["नेताजी का चश्मा","बालगोबिन भगत","लखनवी अंदाज़","मानवीय करुणा की दिव्य चमक","एक कहानी यह भी","स्त्री शिक्षा के विरोधी कुतर्कों का खंडन","नौबतखाने में इबादत","संस्कृति"]],
["कृतिका",["माता का आँचल","जॉर्ज पंचम की नाक","साना-साना हाथ जोड़ि","एही ठैयाँ झुलनी हेरानी हो रामा!","मैं क्यों लिखता हूँ?"]]]}
];
const storeKey="cbse10ChapterTracker_v1";
let saved={};try{saved=JSON.parse(localStorage.getItem(storeKey)||"{}")||{}}catch(e){}
const root=document.getElementById("subjects");
let allBoxes=[];
data.forEach((subject,si)=>{
 const section=document.createElement("section");section.className="subject";
 const head=document.createElement("div");head.className="subject-head";
 const h=document.createElement("h2");h.textContent=subject.name;
 const count=document.createElement("span");count.className="count";count.id="count-"+si;
 head.append(h,count);section.append(head);
 subject.groups.forEach(([groupName,chapters],gi)=>{
  const group=document.createElement("details");group.className="group";group.open=true;
  const summary=document.createElement("summary");summary.textContent=groupName;summary.style.cursor="pointer";summary.style.fontWeight="700";summary.style.marginBottom="6px";group.append(summary);
  chapters.forEach((chapter,ci)=>{
   const id=`${si}-${gi}-${ci}`;
   const label=document.createElement("label");label.className="item";
   const input=document.createElement("input");input.type="checkbox";input.checked=!!saved[id];input.dataset.id=id;
   const span=document.createElement("span");span.textContent=chapter;
   input.addEventListener("change",()=>{saved[id]=input.checked;localStorage.setItem(storeKey,JSON.stringify(saved));update()});
   label.append(input,span);group.append(label);allBoxes.push({input,si});
  });
  section.append(group);
 });
 root.append(section);
});
function update(){
 const total=allBoxes.length,done=allBoxes.filter(x=>x.input.checked).length,p=Math.round(done/total*100);
 document.getElementById("percent").textContent=p+"%";
 document.getElementById("fill").style.width=p+"%";
 document.getElementById("completed").textContent=done+" completed";
 document.getElementById("remaining").textContent=(total-done)+" remaining";
 data.forEach((s,i)=>{const boxes=allBoxes.filter(x=>x.si===i);document.getElementById("count-"+i).textContent=boxes.filter(x=>x.input.checked).length+"/"+boxes.length});
}
document.getElementById("reset").addEventListener("click",()=>{if(confirm("Clear every completed tick?")){saved={};localStorage.removeItem(storeKey);allBoxes.forEach(x=>x.input.checked=false);update()}});
document.getElementById("expand").addEventListener("click",()=>document.querySelectorAll("details").forEach(x=>x.open=true));
document.getElementById("collapse").addEventListener("click",()=>document.querySelectorAll("details").forEach(x=>x.open=false));
update();
</script>
</body></html>
