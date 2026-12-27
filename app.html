const db=supabase.createClient("https://bsirfnjauicmunrjtfff.supabase.co","sb_publishable_SEJ6mDeQc-yt2gW3C1q2jw_7vqXsjEf");
const $=id=>document.getElementById(id);
let posts=[],filter="All",user=null,editing=null;
const esc=s=>String(s).replace(/[&<>"']/g,c=>"&#"+c.charCodeAt(0)+";");
function show(){
const one=+(location.hash.match(/^#s-(\d+)$/)||[])[1];
const rows=posts.filter(p=>one?p.id===one:filter==="All"||p.type===filter);
$("list").innerHTML=rows.length?rows.map((p,i)=>`<article tabindex="0" class="${p.type} ${i?"":"lead"} ${one?"open":""}" data-id="${p.id}"><div class="pic" ${p.image_url?`style="background-image:url('${encodeURI(p.image_url)}')"`:""}><span>${p.type}</span></div><div class="body"><h2>${esc(p.title)}</h2><p>${esc(p.summary)}</p><div class="more"><p style="white-space:pre-line">${esc(p.body)}</p>${p.source_url?`<a href="${esc(p.source_url)}" target="_blank" rel="noopener">Read the source</a>`:""}<p><a href="#s-${p.id}">Open story</a> | <a href="https://wa.me/?text=${encodeURIComponent(p.title+" "+location.href.split("#")[0]+"#s-"+p.id)}" target="_blank" rel="noopener">Share on WhatsApp</a></p>${one?'<p><a href="#">All stories</a></p>':""}${user?"<p><button>Edit</button> <button>Delete</button></p>":""}</div><small>${new Date(p.created_at).toLocaleDateString("en-KE")}. Tap to read</small></div></article>`).join(""):"<p>No stories yet.</p>";
document.querySelectorAll("nav button").forEach(b=>b.setAttribute("aria-pressed",b.dataset.f===filter));
}
async function load(){
const {data,error}=await db.from("posts").select("*").order("created_at",{ascending:false}).limit(50);
if(error){$("list").textContent="Could not load stories. Please refresh.";return}
posts=data;show();
}
$("list").onclick=async e=>{
const a=e.target.closest("article");if(!a)return;
if(e.target.textContent==="Edit"){const p=posts.find(x=>x.id==a.dataset.id);editing=p;$("ty").value=p.type;$("ti").value=p.title;$("su").value=p.summary;$("bo").value=p.body;$("so").value=p.source_url;$("pub").textContent="Save changes";$("admin").hidden=false;$("admin").scrollIntoView();return}
if(e.target.tagName==="BUTTON"){if(e.target.textContent==="Delete"){e.target.textContent="Tap again to delete";return}await db.from("posts").delete().eq("id",a.dataset.id);load();return}
if(e.target.tagName!=="A")a.classList.toggle("open");
};
document.querySelectorAll("nav button").forEach(b=>b.onclick=()=>{filter=b.dataset.f;show()});
$("adm").onclick=e=>{e.preventDefault();$("admin").hidden=false;$("admin").scrollIntoView()};
$("in").onclick=async()=>{const {error}=await db.auth.signInWithPassword({email:$("em").value.trim(),password:$("pw").value});$("msg").textContent=error?error.message:"Logged in."};
$("out").onclick=()=>db.auth.signOut();
$("pub").onclick=async()=>{
if(!$("ti").value.trim()){$("msg").textContent="Write a headline first.";return}
$("pub").disabled=true;
let image_url=editing?editing.image_url:"";
const f=$("ph").files[0];
if(f){
const name=Date.now()+"."+f.type.split("/")[1];
const up=await db.storage.from("photos").upload(name,f);
if(up.error){$("msg").textContent="Photo not uploaded: "+up.error.message;$("pub").disabled=false;return}
image_url=db.storage.from("photos").getPublicUrl(name).data.publicUrl;
}
const row={type:$("ty").value,title:$("ti").value.trim(),summary:$("su").value,body:$("bo").value,source_url:$("so").value.trim(),image_url};
const {data,error}=await (editing?db.from("posts").update(row).eq("id",editing.id).select():db.from("posts").insert(row).select());
$("pub").disabled=false;
if(error||!data.length){$("msg").textContent="Not saved. "+(error?error.message:"This login cannot publish yet.");return}
$("msg").textContent="Saved.";editing=null;$("pub").textContent="Publish";
["ti","su","bo","so","ph"].forEach(i=>$(i).value="");load();
};
window.onhashchange=()=>{show();scrollTo(0,0)};
db.auth.onAuthStateChange((_,s)=>{user=s&&s.user;$("login").hidden=!!user;$("writer").hidden=!user;show()});
load();
