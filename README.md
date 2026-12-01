# yschiu1119.github.io
唐詩宋詞衝刺練習
<!DOCTYPE html>
<html lang="zh-HK">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>唐詩宋詞衝刺練習</title>
<style>
/* 方向：單欄練習頁，顏色沿用溫習筆記各範疇（內容藍、形式綠、意義黃、主題紫、字詞紅、體裁灰、比較橙） */
:root{
  --bg:#f5f6f8; --card:#ffffff; --ink:#1d2433; --muted:#5d6678; --line:#d9dde5;
  --accent:#2b4a7e; --accent-ink:#ffffff; --ok:#1f7a3d; --okbg:#e6f4ea; --bad:#b3261e; --badbg:#fdeceb;
  --z-bg:#fbebeb; --z-bd:#e3a3a3; --z-ink:#8a2f2f;
  --t-bg:#f0efec; --t-bd:#c4c1b8; --t-ink:#55524a;
  --c-bg:#e7f1fb; --c-bd:#9cc2ea; --c-ink:#1f4f85;
  --f-bg:#e5f4e4; --f-bd:#98cf95; --f-ink:#25672a;
  --m-bg:#f9eeda; --m-bd:#e3c27e; --m-ink:#7a5410;
  --s-bg:#efedff; --s-bd:#b9b0ee; --s-ink:#4a3f9a;
  --b-bg:#f9ece7; --b-bd:#e5ad97; --b-ink:#8a3d1f;
  --sans:system-ui,-apple-system,"PingFang HK","Noto Sans TC","Microsoft JhengHei",sans-serif;
  --verse:"DFKai-SB","BiauKai","Kaiti TC","KaiTi","Noto Serif TC",serif;
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#121722; --card:#1b2231; --ink:#e8ecf4; --muted:#9aa5ba; --line:#2f394d;
    --accent:#8fb1ee; --accent-ink:#0f1626; --ok:#7bd69a; --okbg:#173325; --bad:#ff9a92; --badbg:#3a1d1b;
    --z-bg:#3a2224; --z-bd:#7b4a4d; --z-ink:#f3b4b4;
    --t-bg:#2a2b2e; --t-bd:#55565a; --t-ink:#c9c9c6;
    --c-bg:#1b2c42; --c-bd:#3d6491; --c-ink:#a8cdf5;
    --f-bg:#1c3320; --f-bd:#3f7a45; --f-ink:#a6dfa8;
    --m-bg:#3a2f18; --m-bd:#8a6d2c; --m-ink:#ecd08f;
    --s-bg:#2a2650; --s-bd:#5f56a8; --s-ink:#c9c2f7;
    --b-bg:#3a2519; --b-bd:#8a5a41; --b-ink:#f0bea5;
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#121722; --card:#1b2231; --ink:#e8ecf4; --muted:#9aa5ba; --line:#2f394d;
  --accent:#8fb1ee; --accent-ink:#0f1626; --ok:#7bd69a; --okbg:#173325; --bad:#ff9a92; --badbg:#3a1d1b;
  --z-bg:#3a2224; --z-bd:#7b4a4d; --z-ink:#f3b4b4;
  --t-bg:#2a2b2e; --t-bd:#55565a; --t-ink:#c9c9c6;
  --c-bg:#1b2c42; --c-bd:#3d6491; --c-ink:#a8cdf5;
  --f-bg:#1c3320; --f-bd:#3f7a45; --f-ink:#a6dfa8;
  --m-bg:#3a2f18; --m-bd:#8a6d2c; --m-ink:#ecd08f;
  --s-bg:#2a2650; --s-bd:#5f56a8; --s-ink:#c9c2f7;
  --b-bg:#3a2519; --b-bd:#8a5a41; --b-ink:#f0bea5;
  color-scheme:dark;
}
*{box-sizing:border-box}
html,body{margin:0;background:var(--bg);color:var(--ink);font-family:var(--sans);font-size:16px;line-height:1.65;-webkit-text-size-adjust:100%}
body{min-height:100%}
#app{max-width:720px;margin:0 auto;padding:16px 16px 40px}
h1{font-size:1.5rem;line-height:1.3;margin:0 0 4px;text-wrap:balance}
h2{font-size:1.05rem;margin:0 0 8px}
.eyebrow{font-size:.85rem;color:var(--muted);margin:0 0 6px}
.lead{color:var(--muted);margin:0 0 16px}
button{font:inherit;color:inherit;cursor:pointer}
button:focus-visible,select:focus-visible,summary:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:16px;margin:0 0 14px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;min-height:46px;padding:10px 16px;border-radius:10px;border:1px solid var(--line);background:var(--card);font-weight:600}
.btn.primary{background:var(--accent);color:var(--accent-ink);border-color:var(--accent)}
.btn:disabled{opacity:.45;cursor:not-allowed}
.btn.block{width:100%}
.row{display:flex;gap:10px;flex-wrap:wrap}
.row>*{flex:1 1 200px}
.modes{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:10px;margin:0 0 14px}
.mode{display:flex;flex-direction:column;align-items:flex-start;gap:2px;text-align:left;padding:12px 14px;border-radius:12px;border:1px solid var(--line);background:var(--card);min-height:76px}
.mode b{font-size:1rem}
.mode span{font-size:.85rem;color:var(--muted)}
.mode:disabled{opacity:.45;cursor:not-allowed}
.mode.main{border-color:var(--accent);box-shadow:inset 0 0 0 1px var(--accent)}
.stats{display:flex;gap:18px;flex-wrap:wrap;margin:0 0 14px;font-variant-numeric:tabular-nums}
.stats div{display:flex;flex-direction:column}
.stats b{font-size:1.4rem;line-height:1.2}
.stats span{font-size:.8rem;color:var(--muted)}
/* 掌握度表 */
.gridwrap{overflow-x:auto;margin:0 -4px;padding:0 4px}
table.grid{border-collapse:separate;border-spacing:3px;width:100%;min-width:0;table-layout:fixed}
.grid th{font-size:.68rem;font-weight:700;padding:4px 0;text-align:center;border-radius:6px}
.grid th.rowh{text-align:left;font-size:.7rem;padding:0 2px 0 0;width:23%;white-space:nowrap;background:none;line-height:1.2}
.cellbtn{position:relative;width:100%;min-height:44px;border-radius:8px;border:1px solid;padding:4px 0 8px;font-size:.72rem;font-variant-numeric:tabular-nums;overflow:hidden}
.cellbtn i{position:absolute;left:0;bottom:0;height:5px;background:currentColor;opacity:.55}
.cellbtn.empty{border-style:dashed;opacity:.35;cursor:default}
.k-z{background:var(--z-bg);border-color:var(--z-bd);color:var(--z-ink)}
.k-t{background:var(--t-bg);border-color:var(--t-bd);color:var(--t-ink)}
.k-c{background:var(--c-bg);border-color:var(--c-bd);color:var(--c-ink)}
.k-f{background:var(--f-bg);border-color:var(--f-bd);color:var(--f-ink)}
.k-m{background:var(--m-bg);border-color:var(--m-bd);color:var(--m-ink)}
.k-s{background:var(--s-bg);border-color:var(--s-bd);color:var(--s-ink)}
.k-b{background:var(--b-bg);border-color:var(--b-bd);color:var(--b-ink)}
.chip{display:inline-block;font-size:.8rem;font-weight:700;padding:2px 10px;border-radius:999px;border:1px solid}
.legend{display:flex;flex-wrap:wrap;gap:6px;margin:8px 0 0;font-size:.8rem;color:var(--muted)}
.weak{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0 0}
details.card summary{cursor:pointer;font-weight:700}
details.card[open] summary{margin-bottom:10px}
.formula{border:1px solid var(--c-bd);background:var(--c-bg);border-radius:10px;padding:12px;margin:8px 0}
.contrast{margin:8px 0;padding:10px 12px;border-left:4px solid var(--m-bd);background:var(--m-bg);border-radius:6px}
.contrast p{margin:2px 0}
/* 練習畫面 */
.top{display:flex;align-items:center;gap:10px;margin:0 0 10px}
.top .btn{min-height:40px;padding:6px 12px}
.bar{flex:1;height:8px;border-radius:99px;background:var(--line);overflow:hidden}
.bar>div{height:100%;background:var(--accent);transition:width .25s}
.meta{display:flex;gap:6px;flex-wrap:wrap;margin:0 0 10px}
.qtext{font-size:1.1rem;font-weight:600;margin:0 0 12px;line-height:1.6}
.verse{font-family:var(--verse);font-size:1.15rem}
.opt{display:flex;gap:10px;align-items:flex-start;width:100%;text-align:left;margin:0 0 8px;padding:12px 14px;border-radius:10px;border:1.5px solid var(--line);background:var(--card);min-height:48px}
.opt .k{flex:none;width:1.6em;height:1.6em;border-radius:50%;border:1.5px solid var(--line);display:grid;place-items:center;font-size:.8rem;font-weight:700}
.opt.sel{border-color:var(--accent);box-shadow:inset 0 0 0 1px var(--accent)}
.opt.sel .k{background:var(--accent);color:var(--accent-ink);border-color:var(--accent)}
.opt.right{border-color:var(--ok);background:var(--okbg)}
.opt.wrong{border-color:var(--bad);background:var(--badbg)}
.mrow{display:grid;grid-template-columns:1fr;gap:6px;padding:10px 0;border-bottom:1px solid var(--line)}
.mrow:last-child{border-bottom:0}
select{font:inherit;font-size:16px;width:100%;min-height:44px;padding:8px 10px;border-radius:8px;border:1.5px solid var(--line);background:var(--card);color:var(--ink)}
select.right{border-color:var(--ok);background:var(--okbg)}
select.wrong{border-color:var(--bad);background:var(--badbg)}
.fillp{line-height:2.6}
.fillp select{display:inline-block;width:auto;max-width:100%;min-height:40px;margin:0 4px;vertical-align:middle}
.pool{display:flex;flex-wrap:wrap;gap:8px;margin:0 0 12px}
.pool button{padding:8px 12px;border-radius:10px;border:1.5px solid var(--line);background:var(--card);min-height:44px}
.pool button:disabled{opacity:.35}
.slots{display:flex;flex-direction:column;gap:6px;margin:0 0 12px}
.slot{display:flex;gap:8px;align-items:center;min-height:44px;padding:6px 10px;border:1.5px dashed var(--line);border-radius:10px}
.slot.filled{border-style:solid;border-color:var(--accent);cursor:pointer;background:none;text-align:left;width:100%}
.slot.right{border-color:var(--ok);background:var(--okbg)}
.slot.wrong{border-color:var(--bad);background:var(--badbg)}
.slot b{flex:none;width:1.6em}
.conf{position:sticky;bottom:0;background:var(--card);padding:10px 0 6px;margin-top:10px;border-top:1px solid var(--line)}
.conf p{margin:0 0 6px;font-size:.85rem;color:var(--muted)}
.conf .row>*{flex:1 1 90px}
.fb{border-radius:12px;padding:14px;margin:12px 0 0;border:1.5px solid}
.fb.ok{background:var(--okbg);border-color:var(--ok)}
.fb.no{background:var(--badbg);border-color:var(--bad)}
.fb.show{background:var(--card);border-color:var(--line)}
.fb h3{margin:0 0 6px;font-size:1rem}
.fb p{margin:4px 0}
.ref{font-size:.85rem;color:var(--muted)}
.ans-list{margin:6px 0;padding-left:1.2em}
.sumlist{list-style:none;padding:0;margin:0}
.sumlist li{padding:10px 0;border-bottom:1px solid var(--line)}
.sumlist li:last-child{border-bottom:0}
.note{font-size:.85rem;color:var(--muted)}
.warn{font-size:.85rem;padding:8px 10px;border-radius:8px;background:var(--m-bg);color:var(--m-ink);margin:0 0 12px}
@media (prefers-reduced-motion:reduce){.bar>div{transition:none}}
@media (min-width:560px){.mrow{grid-template-columns:1fr 1fr;align-items:center}}
</style>
</head>
<body>
<div id="app"></div>
<script>
const QUESTIONS=[{"id":"sj01","poem":"山居秋暝","cat":"字詞","type":"mcq","q":"「空山新雨後，天氣晚來秋」的「暝」（題目《山居秋暝》）解作？","opts":["黃昏時候","清晨","雨後","深夜"],"ans":0,"hint":"看「唐詩重點字詞」表，山居秋暝的第一條。","why":"暝：黃昏時候。","ref":"唐詩重點字詞 › 山居秋暝","chk":["暝：黃昏時候"]},{"id":"sj02","poem":"山居秋暝","cat":"字詞","type":"mcq","q":"「隨意春芳歇，王孫自可留」的「王孫」在詩中指？","opts":["隱士","貴族子弟","朝廷官員","漁夫"],"ans":0,"hint":"「王孫」原本是另一個意思，這裏的意思不同。","why":"王孫原指貴族子弟，這裏指隱士。","ref":"唐詩重點字詞 › 山居秋暝","chk":["王孫：原指貴族子弟，這裏指隱士"]},{"id":"sj03","poem":"山居秋暝","cat":"體裁","type":"mcq","q":"《山居秋暝》的體裁是？","opts":["五言律詩（近體詩）","七言律詩（近體詩）","五言古詩（古體詩）","七言古詩（古體詩）"],"ans":0,"hint":"看「唐詩三首的體裁」表。全詩 8 句，每句 5 字。","why":"全詩 8 句，每句 5 字，是五言律詩，屬近體詩。","ref":"唐詩三首的體裁","chk":["五言律詩（近體詩）","全詩8 句，每句 5 字"]},{"id":"sj04","poem":"山居秋暝","cat":"內容","type":"match","q":"把四聯配上內容。","rows":["首聯","頷聯","頸聯","尾聯"],"right":["交代背景（時間、地點、天氣）","描寫山中景物","描寫山中的人事活動","藉山間景物抒發感情"],"ans":[0,1,2,3],"hint":"看《山居秋暝》「主題／思想」表的「各聯小主題」。","why":"首聯交代背景；頷聯寫山中景物；頸聯寫人事活動；尾聯藉景抒情。","ref":"山居秋暝 › 內容、主題／思想","chk":["首聯：交代背景","頷聯：描寫山中景物","頸聯：描寫山中的人事活動","尾聯：藉山間景物抒發感情"]},{"id":"sj05","poem":"山居秋暝","cat":"內容","type":"mcq","q":"「竹喧歸浣女，蓮動下漁舟」描寫的是山村怎樣的生活？","opts":["勤勞而簡樸平靜","熱鬧奢華","孤單寂寞","憂國憂民"],"ans":0,"hint":"看「內容」表頸聯的「特徵」。","why":"頸聯寫洗衣女子歸來、漁舟順流而下，特徵是山村生活勤勞而簡樸平靜。","ref":"山居秋暝 › 內容（頸聯）","chk":["特徵：山村生活勤勞而簡樸平靜"]},{"id":"sj06","poem":"山居秋暝","cat":"形式","type":"match","q":"分辨《山居秋暝》的「多感官描寫」：把詩句配上感官。","rows":["天氣晚來秋","竹喧歸浣女","明月松間照，清泉石上流"],"right":["觸覺","聽覺","視覺"],"ans":[0,1,2],"hint":"看「形式」表，「多感官描寫」分成觸覺、聽覺、視覺三行。","why":"「晚來秋」寫天氣涼快，是觸覺；「竹喧」是聲音，是聽覺；明月、清泉是看見的景象，是視覺。","ref":"山居秋暝 › 形式（多感官描寫）","chk":["描寫秋雨後天氣涼快","描寫由竹林裏傳來的浣女喧鬧聲"]},{"id":"sj07","poem":"山居秋暝","cat":"形式","type":"mcq","q":"「竹喧歸浣女」用竹林傳來的喧鬧聲，反襯山間的幽靜。這是哪種反襯？","opts":["以聲襯靜","以光襯暗","以樂景襯哀","以熱鬧襯孤獨"],"ans":0,"hint":"看「形式」表「善用反襯」三行。","why":"以竹林裏傳來的浣女喧鬧聲，反襯山間的幽靜，是「以聲襯靜」。「以光襯暗」指的是「明月松間照」。","ref":"山居秋暝 › 形式（善用反襯）","chk":["以聲襯靜","以光襯暗"]},{"id":"sj08","poem":"山居秋暝","cat":"形式","type":"mcq","q":"下列哪一句屬於「動態描寫」？","opts":["清泉石上流","明月松間照","隨意春芳歇","王孫自可留"],"ans":0,"hint":"看「形式」表的「動態描寫」和「靜態描寫」兩行。","why":"動態描寫：清泉石上流、竹喧歸浣女、蓮動下漁舟；「明月松間照」是靜態描寫。","ref":"山居秋暝 › 形式（動態／靜態描寫）","chk":["動態描寫","靜態描寫","明月松間照"]},{"id":"sj09","poem":"山居秋暝","cat":"形式","type":"mcq","q":"「隨意春芳歇，王孫自可留」用了甚麼手法？","opts":["用典：反用《招隱士》","借喻","象徵","疊字"],"ans":0,"hint":"看「形式」表「修辭手法」的第一行。","why":"反用《招隱士》「王孫兮歸來，山中兮不可以久留」的典故，認為山中比朝廷好，表達歸隱山林的意願。","ref":"山居秋暝 › 形式（用典）","chk":["反用《招隱士》「王孫兮歸來，山中兮不可以久留」"]},{"id":"sj10","poem":"山居秋暝","cat":"意義","type":"mcq","q":"「竹喧歸浣女，蓮動下漁舟」是「竹喧浣女歸，蓮動漁舟下」的倒裝。倒裝突顯了哪兩個字的動作？","opts":["歸、下","喧、動","竹、蓮","女、舟"],"ans":0,"hint":"看「意義」表「善用倒裝，突出重點」。","why":"倒裝突顯了「歸」和「下」的動作，為寧靜的山間平添一份動感。","ref":"山居秋暝 › 意義（二）","chk":["突顯了「歸」和「下」的動作"]},{"id":"sj11","poem":"山居秋暝","cat":"主題","type":"mcq","q":"《山居秋暝》的中心思想是？","opts":["喜愛山居生活，厭倦官場，樂意歸隱","憂國憂民，對國家前途憂慮","孤單鬱悶，卻以想像自我開解","年華老去，功業未成"],"ans":0,"hint":"看「主題／思想」表的「中心思想」。","why":"描寫山間秋夜的雨後景色和人物活動，表達對山居生活的喜愛，並抒發厭倦官場、樂意歸隱的情懷。","ref":"山居秋暝 › 主題／思想","chk":["表達作者對山居生活的喜愛，並抒發他厭倦官場，樂意歸隱的情懷"]},{"id":"dl01","poem":"登樓","cat":"字詞","type":"mcq","q":"「北極朝廷終不改」的「北極」指？","opts":["北極星，比喻朝廷","北方邊境","北方敵人","皇帝本人"],"ans":0,"hint":"看「唐詩重點字詞」表，登樓一行。","why":"北極：北極星，比喻北方的朝廷。","ref":"唐詩重點字詞 › 登樓","chk":["北極：北極星，比喻北方的朝廷"]},{"id":"dl02","poem":"登樓","cat":"字詞","type":"mcq","q":"「可憐後主還祠廟」的「後主」是誰？","opts":["三國蜀漢的劉禪","三國吳國的孫權","南唐後主李煜","諸葛亮"],"ans":0,"hint":"「後主」與下一句《梁甫吟》的諸葛亮有關，看字詞表。","why":"後主：三國時期蜀漢的後主劉禪。","ref":"唐詩重點字詞 › 登樓","chk":["後主：三國時期蜀漢的後主劉禪"]},{"id":"dl03","poem":"登樓","cat":"體裁","type":"mcq","q":"《登樓》的體裁和句式是？","opts":["七言律詩，全詩 8 句，每句 7 字","五言律詩，全詩 8 句，每句 5 字","五言古詩，全詩 14 句，每句 5 字","七言古詩，句數不限"],"ans":0,"hint":"看「唐詩三首的體裁」表。","why":"《登樓》是七言律詩（近體詩），全詩 8 句，每句 7 字。","ref":"唐詩三首的體裁","chk":["七言律詩（近體詩）","全詩8 句，每句 7 字"]},{"id":"dl04","poem":"登樓","cat":"內容","type":"match","q":"把四聯配上小主題。","rows":["首聯","頷聯","頸聯","尾聯"],"right":["交代登樓背景","描寫登樓所見的景色","聯想國家時局","抒發作者的感情"],"ans":[0,1,2,3],"hint":"看《登樓》「主題／思想」表的「各聯小主題」。","why":"首聯交代登樓背景；頷聯寫所見景色；頸聯聯想國家時局；尾聯抒發感情。","ref":"登樓 › 主題／思想","chk":["首聯：交代登樓背景","頷聯：描寫登樓所見的景色","頸聯：聯想國家時局","尾聯：抒發作者的感情"]},{"id":"dl05","poem":"登樓","cat":"內容","type":"mcq","q":"「北極朝廷終不改，西山寇盜莫相侵」表達了甚麼？","opts":["堅信唐室政權穩固，並告誡吐蕃別再侵略","暗諷唐代宗昏庸","感歎自己報國無門","嚮往隱居生活"],"ans":0,"hint":"看「內容」表頸聯。","why":"堅信唐室政權如北極星一樣堅定不移；告誡吐蕃別再犯境，因為侵擾只是徒勞。","ref":"登樓 › 內容（頸聯）","chk":["堅信唐室政權如北極星一樣堅定不移","告誡吐蕃別再犯境侵略"]},{"id":"dl06","poem":"登樓","cat":"形式","type":"mcq","q":"「花近高樓傷客心」及「錦江春色來天地」用春天美景寫傷痛，是哪種手法？","opts":["以樂景反襯哀情","以聲襯靜","以光襯暗","以熱鬧襯孤獨"],"ans":0,"hint":"看「形式」表「善用反襯」。","why":"以繁花盛放的美景和鋪天蓋地的春色，反襯客居異地、憂國憂民的傷痛。","ref":"登樓 › 形式（善用反襯）","chk":["以樂景反襯哀情"]},{"id":"dl07","poem":"登樓","cat":"形式","type":"mcq","q":"「北極朝廷終不改」以北極星比喻唐室政權，這個修辭是？","opts":["借喻","明喻","借代","象徵"],"ans":0,"hint":"看「形式」表「修辭手法」，再看第四部分「易混淆點」。","why":"只出現喻體（北極星），沒有「如／像」，是借喻。","ref":"登樓 › 形式（借喻）；易混淆點","chk":["借喻","以北極星比喻唐室政權"]},{"id":"dl08","poem":"登樓","cat":"形式","type":"mcq","q":"「西山寇盜莫相侵」以「西山寇盜」指吐蕃，這個修辭是？","opts":["借代","借喻","用典","對偶"],"ans":0,"hint":"看「形式」表「修辭手法」最後兩行。","why":"以「西山寇盜」借代吐蕃。","ref":"登樓 › 形式（借代）","chk":["以「西山寇盜」借代吐蕃"]},{"id":"dl09","poem":"登樓","cat":"形式","type":"match","q":"下面三項分別象徵或諷刺甚麼？","rows":["玉壘浮雲變古今（浮雲）","日暮聊為《梁甫吟》（日暮）","可憐後主還祠廟（後主）"],"right":["世事變遷不定，政權興亡更替無常","自己年華老去","借蜀漢後主諷刺唐代宗昏庸","對山居生活的嚮往"],"ans":[0,1,2],"hint":"看「形式」表「用典」和兩行「象徵」。","why":"浮雲象徵世事變遷；日暮象徵年華老去；後主是用典，諷刺唐代宗。","ref":"登樓 › 形式（用典、象徵）","chk":["象徵世事變遷不定，政權興亡更替無常","以「日暮」象徵自己年華老去","諷刺唐代宗的昏庸"]},{"id":"dl10","poem":"登樓","cat":"意義","type":"mcq","q":"「西山寇盜莫相侵」的「莫」字，表達了甚麼？","opts":["堅決有力地告誡吐蕃，並流露憤慨","祝願唐朝國祚長存","感歎年華老去","表達歸隱之志"],"ans":0,"hint":"看「意義」表「用字準確，語言精練」。「祝願國祚長存」是「終」字。","why":"「莫」字堅決有力地告誡外敵吐蕃，並流露憤慨之情；「終」字才是表達對唐朝國祚長存的祝願。","ref":"登樓 › 意義（三）","chk":["堅決有力地表達了對外敵吐蕃的告誡"]},{"id":"dl11","poem":"登樓","cat":"主題","type":"mcq","q":"《登樓》的「潛在意思」是？","opts":["借後主暗諷唐代宗昏庸，寄望朝廷任用賢才","暗示厭倦官場","寄託鄙棄世俗的情懷","暗諷南宋朝廷偏安"],"ans":0,"hint":"看「主題／思想」表的「潛在意思」。","why":"借後主暗諷唐代宗昏庸，慨歎朝廷沒有賢臣，寄望朝廷任用賢才。","ref":"登樓 › 主題／思想","chk":["借後主暗諷唐代宗昏庸，慨歎朝廷沒有賢臣，寄望朝廷任用賢才"]},{"id":"yx01","poem":"月下獨酌","cat":"字詞","type":"mcq","q":"「永結無情遊」的「無情」解作？","opts":["忘情，泯除是非得失、物我之別的境界","沒有感情","冷酷","薄情"],"ans":0,"hint":"「無情」語出《莊子》，不是字面意思。看字詞表。","why":"無情：即忘情，語出《莊子‧德充符》，指泯除是非得失、物我之別的境界。","ref":"唐詩重點字詞 › 月下獨酌","chk":["無情：即忘情，語出《莊子‧德充符》，指泯除是非得失、物我之別的境界"]},{"id":"yx02","poem":"月下獨酌","cat":"字詞","type":"mcq","q":"「行樂須及春」的「及」解作？","opts":["趁着","到達","和","及格"],"ans":0,"hint":"看字詞表，「及春」即……。","why":"及：趁着（「及春」即趁着春天）。","ref":"唐詩重點字詞 › 月下獨酌","chk":["及：趁着（「及春」即趁着春天）"]},{"id":"yx03","poem":"月下獨酌","cat":"體裁","type":"mcq","q":"下列哪項是《月下獨酌》（古詩）和律詩的分別？","opts":["古詩句數不限，對仗、平仄都不限","古詩必須 8 句","古詩頷聯、頸聯必須對仗","古詩平仄相對"],"ans":0,"hint":"看「易混淆點」的「律詩 vs 古詩」。","why":"律詩 8 句，頷聯、頸聯必須對偶，平仄有規定；古詩句數不限，對仗、平仄都不限。《月下獨酌》全詩 14 句。","ref":"易混淆點；唐詩三首的體裁","chk":["古詩句數不限，對仗、平仄都不限","全詩14 句，每句 5 字"]},{"id":"yx04","poem":"月下獨酌","cat":"內容","type":"match","q":"判斷各部分情緒是「抑」（低落）還是「揚」（高昂）。","rows":["第 1–2 句：花間一壺酒，獨酌無相親","第 3–4 句：舉杯邀明月，對影成三人","第 5–6 句：月既不解飲，影徒隨我身","第 9–10 句：我歌月徘徊，我舞影零亂","第 11–12 句：醒時同交歡，醉後各分散"],"right":["抑","揚"],"ans":[0,1,0,1,0],"hint":"看「內容」表每行最後的「心情」，括號內有（抑）或（揚）。","why":"1–2 抑；3–4 揚；5–6 抑；7–8 揚；9–10 揚；11–12 抑；13–14 揚。古詩的情緒多次抑揚起伏。","ref":"月下獨酌 › 內容","chk":["（抑）","（揚）","古詩不受格律限制，情緒可以多次抑揚起伏"]},{"id":"yx05","poem":"月下獨酌","cat":"內容","type":"mcq","q":"「月既不解飲，影徒隨我身」表達了作者怎樣的心情？","opts":["由喜轉悲，復感寂寞","由悲轉喜","豁然開朗，喜極而歌","孤獨難耐"],"ans":0,"hint":"看「內容」表第 5–6 句的「心情」。前一句的心情是「由悲轉喜」。","why":"慨歎月亮不懂得喝酒，影子也只是跟隨着自己，復感寂寞，所以是由喜轉悲（抑）。","ref":"月下獨酌 › 內容（5–6 句）","chk":["心情：由喜轉悲。（抑）"]},{"id":"yx06","poem":"月下獨酌","cat":"形式","type":"mcq","q":"「花間」「明月」本是良辰美景，作者卻獨自飲酒。這是哪種手法？","opts":["以樂景反襯哀思（以樂襯哀）","以聲襯靜","以光襯暗","以動襯靜"],"ans":0,"hint":"看「形式」表「善用反襯」第一行。","why":"身處花間月下的良辰美景，卻沒有良朋相伴，以樂景反襯哀思，突顯其哀。","ref":"月下獨酌 › 形式（善用反襯）","chk":["以樂景反襯哀思，突顯其哀"]},{"id":"yx07","poem":"月下獨酌","cat":"形式","type":"mcq","q":"「舉杯邀明月，對影成三人」及「我歌月徘徊，我舞影零亂」想像三人既歌且舞，這是哪種手法？","opts":["以熱鬧襯孤獨","以聲襯靜","以光襯暗","以樂景襯哀"],"ans":0,"hint":"看「形式」表「善用反襯」第二行。","why":"想像三人既歌且舞，渲染熱鬧的氛圍，反襯自己在現實中的孤單。","ref":"月下獨酌 › 形式（善用反襯）","chk":["以熱鬧襯孤獨"]},{"id":"yx08","poem":"月下獨酌","cat":"形式","type":"match","q":"辨認《月下獨酌》的修辭。","rows":["「徘徊」二字韻母相同","「零亂」二字聲母相同","把月亮和影子人格化，月亮像為聽歌而徘徊","「醒時」的「交歡」與「醉後」的「分散」相對照"],"right":["疊韻","雙聲","擬人","對比"],"ans":[0,1,2,3],"hint":"看「形式」表「修辭手法」：對比、擬人、雙聲、疊韻各一行。","why":"徘徊是疊韻；零亂是雙聲；人格化是擬人；醒時與醉後相照是對比。","ref":"月下獨酌 › 形式（修辭手法）","chk":["「徘徊」二字韻母相同","「零亂」二字聲母相同","作者把月亮和影子人格化","以「醒時」的「交歡」對比「醉後」的「分散」"]},{"id":"yx09","poem":"月下獨酌","cat":"形式","type":"mcq","q":"「花間一壺酒」與哪一句前後呼應？（春天繁花盛放，所以在「花間」飲酒）","opts":["行樂須及春","永結無情遊","對影成三人","相期邈雲漢"],"ans":0,"hint":"看「形式」表「呼應緊密」第一行。","why":"「花間一壺酒」與「行樂須及春」互相呼應：春天繁花盛放，應該及時行樂，所以在「花間」飲酒。","ref":"月下獨酌 › 形式（呼應緊密）","chk":["「花間一壺酒」與「行樂須及春」互相呼應"]},{"id":"yx10","poem":"月下獨酌","cat":"意義","type":"mcq","q":"「詩人在良辰美景中倍感孤單……時而高昂振奮，時而低沉愁悶」說明本詩哪一個賞析重點？","opts":["詩意曲折，跌宕有致","風格浪漫，馳騁想像","感情真摯，不作矯飾","意境高遠，清秀明淨"],"ans":0,"hint":"看「意義」表三個賞析重點，找「起伏跌宕」。","why":"感情逶迤曲折，起伏跌宕，時而高昂、時而低沉，所以是「詩意曲折，跌宕有致」。","ref":"月下獨酌 › 意義（二）","chk":["二、詩意曲折，跌宕有致","起伏跌宕"]},{"id":"yx11","poem":"月下獨酌","cat":"主題","type":"mcq","q":"《月下獨酌》的「潛在意思」是？","opts":["寄託鄙棄世俗、追求高潔的情懷","暗諷朝廷昏庸","暗示厭倦官場","暗諷南宋偏安"],"ans":0,"hint":"看「主題／思想」表的「潛在意思」。","why":"寄託鄙棄世俗、追求高潔的情懷；中心思想則是抒發孤獨鬱悶，展現曠達超脫的人生態度。","ref":"月下獨酌 › 主題／思想","chk":["寄託鄙棄世俗、追求高潔的情懷"]},{"id":"nn01","poem":"念奴嬌","cat":"字詞","type":"mcq","q":"「一尊還酹江月」的「酹」解作？","opts":["把酒灑在地上表示祭奠","乾杯","酬謝","斟酒"],"ans":0,"hint":"看「宋詞重點字詞及語譯」，念奴嬌一行。","why":"酹：把酒灑在地上表示祭奠。語譯：人生就像一場夢，不如把一杯酒灑在地上，祭奠江上的明月。","ref":"宋詞重點字詞及語譯 › 念奴嬌","chk":["酹：把酒灑在地上表示祭奠"]},{"id":"nn02","poem":"念奴嬌","cat":"體裁","type":"mcq","q":"《念奴嬌‧赤壁懷古》中，「念奴嬌」和「赤壁懷古」分別是？","opts":["詞牌、詞題","詞題、詞牌","都是詞牌","都是詞題"],"ans":0,"hint":"看「詞的基本知識」：詞牌是曲調名稱，詞題是內容題目。","why":"念奴嬌是詞牌（曲調名稱）；赤壁懷古是詞題（內容題目）。全篇 100 字，屬長調（91 字或以上）。","ref":"宋詞三首的體裁；詞的基本知識","chk":["詞牌：曲調名稱","詞題：內容題目","念奴嬌／赤壁懷古","100 字，長調；雙調"]},{"id":"nn03","poem":"念奴嬌","cat":"內容","type":"match","q":"各片的小主題是？","rows":["上片","下片"],"right":["憑弔赤壁：壯麗景色及由此引起的聯想和感歎","懷古抒情：緬懷周瑜，抒發感慨"],"ans":[0,1],"hint":"看《念奴嬌》「主題／思想」表的「各片小主題」。","why":"上片寫赤壁景色及聯想；下片緬懷周瑜、抒發感慨。","ref":"念奴嬌 › 主題／思想","chk":["上片：憑弔赤壁","下片：懷古抒情"]},{"id":"nn04","poem":"念奴嬌","cat":"內容","type":"mcq","q":"「遙想公瑾當年，小喬初嫁了，雄姿英發」為何寫小喬？","opts":["以美人襯托英雄，突顯周瑜年少得意","暗諷周瑜貪戀美色","抒發思念妻子","借小喬抒發歸隱之志"],"ans":0,"hint":"看「內容」表下片第一行。","why":"以美人襯托英雄，突顯周瑜年少得意的英雄形象。","ref":"念奴嬌 › 內容（下片）","chk":["以美人襯托英雄","突顯周瑜年少得意的英雄形象"]},{"id":"nn05","poem":"念奴嬌","cat":"內容","type":"order","q":"上片的聯想順序是怎樣？按先後排列。","items":["眼前滔滔江水","古代的風流人物","古代戰場之景（赤壁）","赤壁之戰的多少豪傑"],"hint":"看「意義」表（一）「佈局奇巧，聯想自然」，由眼前之景一步步聯想。","why":"由眼前的滔滔江水，聯想到古代的風流人物，再由古代戰場之景，聯想到赤壁之戰，再聯想到古代的「多少豪傑」。","ref":"念奴嬌 › 意義（一）","chk":["上片由眼前的滔滔江水聯想到古代的風流人物，再由古代戰場之景，聯想到赤壁之戰，再聯想到古代的「多少豪傑」"]},{"id":"nn06","poem":"念奴嬌","cat":"形式","type":"match","q":"周瑜形象的描寫方式。","rows":["雄姿英發。羽扇綸巾","談笑間、檣櫓灰飛煙滅","小喬初嫁了"],"right":["肖像描寫","行動描寫","間接描寫"],"ans":[0,1,2],"hint":"看「形式」表「人物描寫」三行。","why":"羽扇綸巾是肖像；談笑間燒毀戰船是行動；以小喬襯托是間接描寫。","ref":"念奴嬌 › 形式（人物描寫）","chk":["肖像描寫：","行動描寫：","間接描寫："]},{"id":"nn07","poem":"念奴嬌","cat":"形式","type":"mcq","q":"「遙想公瑾當年……多情應笑我，早生華髮」運用了甚麼手法？","opts":["反襯：以功業顯赫的周瑜反襯年老的自己一事無成","明喻","借景抒情","疊字"],"ans":0,"hint":"看「形式」表「反襯手法」第一行。","why":"以功業顯赫的周瑜反襯年老的自己一事無成、仕途失意。","ref":"念奴嬌 › 形式（反襯手法）","chk":["以功業顯赫的周瑜反襯年老的自己一事無成，仕途失意"]},{"id":"nn08","poem":"念奴嬌","cat":"形式","type":"mcq","q":"「捲起千堆雪」中，「雪」借喻甚麼？","opts":["浪花","白雲","冰雹","白髮"],"ans":0,"hint":"看「形式」表「借喻」。","why":"以雪借喻浪花。只出現喻體，所以是借喻。","ref":"念奴嬌 › 形式（借喻）","chk":["以雪借喻浪花"]},{"id":"nn09","poem":"念奴嬌","cat":"意義","type":"mcq","q":"蘇軾詞風豪放。下列哪項最能說明？","opts":["寫景選取氣象恢宏、壯麗磅礡的景物，並在作品中說理","寫景細膩幽靜，借景抒發愁緒","以疊字開篇","以婦女的歡愉美態襯托孤高"],"ans":0,"hint":"看「意義」表（二）「詞風豪放，工於選材」。","why":"蘇軾寫景選取氣象恢宏的景物（陡峭崖壁、滔天白浪），並在作品中說理（由英雄豪傑體悟「人間如夢」）。","ref":"念奴嬌 › 意義（二）","chk":["選取氣象恢宏、壯麗磅礡的景物","他卻往往在作品中說理"]},{"id":"nn10","poem":"念奴嬌","cat":"主題","type":"mcq","q":"《念奴嬌‧赤壁懷古》的中心思想是？","opts":["憑弔赤壁、懷想周瑜，抒發年華老去、功業未成的無奈，並以豁達態度自我慰藉","描寫元宵熱鬧，抒發不甘流俗的情懷","抒發國破家亡後的孤獨愁苦","抒發對山居生活的喜愛"],"ans":0,"hint":"看「主題／思想」表的「中心思想」。","why":"藉憑弔赤壁遺跡和懷想周瑜，抒發自己年華老去、功業未成的無奈，並以邀月共飲的豁達態度尋求自我慰藉。","ref":"念奴嬌 › 主題／思想","chk":["藉憑弔赤壁遺跡和懷想周瑜，抒發自己年華老去、功業未成的無奈"]},{"id":"ss01","poem":"聲聲慢","cat":"字詞","type":"mcq","q":"「乍暖還寒時候，最難將息」的「乍暖還寒」解作？","opts":["剛剛還很暖和，很快又變冷，指天氣變化無常","天氣漸漸變暖","寒冷的天氣","春天的天氣"],"ans":0,"hint":"看「宋詞重點字詞及語譯」，聲聲慢一行。","why":"乍暖還寒：剛剛還很暖和，很快又變冷，指深秋天氣變化無常。","ref":"宋詞重點字詞及語譯 › 聲聲慢","chk":["乍暖還寒：剛剛還很暖和，很快又變冷"]},{"id":"ss02","poem":"聲聲慢","cat":"字詞","type":"mcq","q":"「這次第，怎一箇愁字了得」的「次第」和「了得」分別是？","opts":["光景、情形；概括得了","次序；了結","一個接一個；明白","等級；了解"],"ans":0,"hint":"看字詞表，聲聲慢一行的最後兩條。","why":"次第：光景、情形；了得：概括得了。語譯：這光景，豈是一個「愁」字就能概括得了！","ref":"宋詞重點字詞及語譯 › 聲聲慢","chk":["次第：光景、情形","了得：概括得了"]},{"id":"ss03","poem":"聲聲慢","cat":"體裁","type":"mcq","q":"《聲聲慢》的字數、長短及詞風是？","opts":["97 字，長調，雙調，婉約","100 字，長調，雙調，豪放","67 字，中調，雙調，豪放","58 字或以下，小令，婉約"],"ans":0,"hint":"看「宋詞三首的體裁」表。","why":"《聲聲慢》97 字，長調（91 字或以上），雙調；詞風婉約。","ref":"宋詞三首的體裁","chk":["97 字，長調；雙調","婉約"]},{"id":"ss04","poem":"聲聲慢","cat":"內容","type":"mcq","q":"「三杯兩盞淡酒，怎敵他晚來風急」暗示了甚麼？","opts":["喝酒抵不住寒意，借酒消愁不成","酒的味道很好","作者酒量很好","作者喜歡喝酒"],"ans":0,"hint":"看「內容」表上片第三行。","why":"喝酒抵不住寒意，暗示借酒消愁不成。","ref":"聲聲慢 › 內容（上片）","chk":["喝酒抵不住寒意，暗示借酒消愁不成"]},{"id":"ss05","poem":"聲聲慢","cat":"內容","type":"mcq","q":"「雁過也，正傷心，卻是舊時相識」表達了作者甚麼情感？","opts":["思念故鄉和故國","自傷年華老去","感到度日如年","愁思難以形容"],"ans":0,"hint":"看「內容」表上片第四行；其他選項是下片的內容。","why":"描寫秋雁南飛，表達思念故鄉和故國之情。","ref":"聲聲慢 › 內容（上片）","chk":["描寫秋雁南飛，表達思念故鄉和故國之情"]},{"id":"ss06","poem":"聲聲慢","cat":"形式","type":"match","q":"分辨觸景生情和融情入景。","rows":["雁過也，正傷心，卻是舊時相識","滿地黃花堆積，憔悴損，如今有誰堪摘"],"right":["觸景生情（先見景，後生情）","融情入景（先有情，把情寫進景）"],"ans":[0,1],"hint":"看「易混淆點」的「觸景生情 vs 融情入景」。","why":"看見南下飛雁，勾起思念，是觸景生情；寫黃花凋謝，源自自傷年華老去的愁苦，是融情入景。","ref":"易混淆點；聲聲慢 › 形式（借景抒情）","chk":["先見景、後生情","先有情、把情寫進景"]},{"id":"ss07","poem":"聲聲慢","cat":"形式","type":"mcq","q":"《聲聲慢》開首連用了幾組疊字？","opts":["七組","三組","五組","九組"],"ans":0,"hint":"看「形式」表「疊字」。","why":"開首「尋尋覓覓，冷冷清清，悽悽慘慘戚戚」連用七組疊字，下片再用「點點滴滴」。","ref":"聲聲慢 › 形式（疊字）","chk":["開首連用七組疊字"]},{"id":"ss08","poem":"聲聲慢","cat":"形式","type":"mcq","q":"「滿地黃花堆積，憔悴損，如今有誰堪摘？」用了甚麼修辭？","opts":["反問","疊字","對偶","借代"],"ans":0,"hint":"看「形式」表「修辭手法」。","why":"反問，自傷年華老去、孤苦無依。","ref":"聲聲慢 › 形式（反問）","chk":["自傷年華老去、孤苦無依"]},{"id":"ss09","poem":"聲聲慢","cat":"形式","type":"match","q":"分辨《聲聲慢》的「多感官描寫」。","rows":["乍暖還寒時候，最難將息","雁過也。滿地黃花堆積，憔悴損","梧桐更兼細雨，到黃昏、點點滴滴"],"right":["觸覺","視覺","視覺和聽覺"],"ans":[0,1,2],"hint":"看「形式」表「多感官描寫」三行。","why":"乍暖還寒寫天氣冷暖，是觸覺；雁、黃花是視覺；梧桐細雨既有景象又有雨聲，是視覺和聽覺。","ref":"聲聲慢 › 形式（多感官描寫）","chk":["描寫天氣時暖時冷","描寫大雁南飛，黃花遍地，渲染秋意","以及雨水打在梧桐上的聲音"]},{"id":"ss10","poem":"聲聲慢","cat":"意義","type":"mcq","q":"《聲聲慢》開首連用七組疊字，有甚麼作用？","opts":["為全首詞的悲愴「秋情」奠下基調","突顯周瑜的英雄形象","反襯「那人」的孤高","說明詞牌的格律"],"ans":0,"hint":"看「意義」表（二）「起筆奇特，感情強烈」。","why":"七個疊字為全首詞的悲愴「秋情」奠下基調，層次井然，又不落俗套。","ref":"聲聲慢 › 意義（二）","chk":["為全首詞的悲愴「秋情」奠下基調"]},{"id":"ss11","poem":"聲聲慢","cat":"主題","type":"mcq","q":"《聲聲慢‧秋情》的中心思想是？","opts":["通過描寫眼前秋景，抒發國破家亡、丈夫離世後孤獨愁苦的心情","抒發年華老去、功業未成的無奈","表達不甘流俗、淡泊孤高的情懷","抒發憂國憂民之情"],"ans":0,"hint":"看「主題／思想」表的「中心思想」。","why":"通過描寫眼前的秋景，抒發國破家亡、丈夫離世後孤獨愁苦的心情。","ref":"聲聲慢 › 主題／思想","chk":["通過描寫眼前的秋景，抒發國破家亡、丈夫離世後孤獨愁苦的心情"]},{"id":"qy01","poem":"青玉案","cat":"字詞","type":"mcq","q":"「驀然回首，那人卻在、燈火闌珊處」的「闌珊」解作？","opts":["暗淡、零落","熱鬧","明亮","遙遠"],"ans":0,"hint":"看字詞表，青玉案一行的最後一條。","why":"闌珊：暗淡、零落。語譯：忽然回頭一看，那人卻在燈火暗淡、零落的地方。","ref":"宋詞重點字詞及語譯 › 青玉案","chk":["闌珊：暗淡、零落"]},{"id":"qy02","poem":"青玉案","cat":"字詞","type":"mcq","q":"「眾裏尋他千百度」的「度」解作？","opts":["次、回","度過","程度","溫度"],"ans":0,"hint":"看字詞表，青玉案一行。","why":"度：次、回。","ref":"宋詞重點字詞及語譯 › 青玉案","chk":["度：次、回"]},{"id":"qy03","poem":"青玉案","cat":"體裁","type":"mcq","q":"《青玉案‧元夕》共 67 字，屬於？","opts":["中調（59–90 字）","小令（58 字或以下）","長調（91 字或以上）","三疊"],"ans":0,"hint":"看「詞的基本知識」的字數分類。","why":"小令 58 字或以下；中調 59–90 字；長調 91 字或以上。67 字屬中調。","ref":"詞的基本知識；宋詞三首的體裁","chk":["小令 58 字或以下｜中調 59–90 字｜長調（慢詞）91 字或以上","67 字，中調；雙調"]},{"id":"qy04","poem":"青玉案","cat":"內容","type":"mcq","q":"《青玉案》下片主要寫甚麼？","opts":["元宵夜所見的人物（賞燈的婦女、「那人」）","元宵夜所見的景色","赤壁的壯麗景色","庭園中的秋景"],"ans":0,"hint":"看「主題／思想」表的「各片小主題」。上片寫景物和人事活動。","why":"上片寫元宵夜所見景色（景物、人事活動）；下片寫所見人物（賞燈婦女、「那人」）。","ref":"青玉案 › 主題／思想","chk":["下片：元宵夜所見的人物（賞燈的婦女、「那人」）"]},{"id":"qy05","poem":"青玉案","cat":"內容","type":"mcq","q":"按筆記，作者以「那人」自喻，表現自己怎樣的情操？","opts":["孤高不羣的高尚情操","年華老去的悲哀","建功立業的志向","嚮往隱居的心願"],"ans":0,"hint":"看「內容」表下片最後一行。","why":"以「那人」自喻，表現自己孤高不羣的高尚情操。（筆記提醒：「那人」的含意歷來有多種解讀。）","ref":"青玉案 › 內容（下片）","chk":["以「那人」自喻，表現自己孤高不羣的高尚情操"]},{"id":"qy06","poem":"青玉案","cat":"形式","type":"match","q":"分辨《青玉案》的「多感官描寫」。","rows":["鳳簫聲動","寶馬雕車香滿路","玉壺光轉"],"right":["聽覺","視覺和嗅覺","視覺"],"ans":[0,1,2],"hint":"看「形式」表「多感官描寫」四行。","why":"簫聲是聽覺；馬車（看見）和香氣（嗅到）是視覺和嗅覺；明月轉動是視覺。","ref":"青玉案 › 形式（多感官描寫）","chk":["描寫簫聲奏起，樂韻悠揚","描寫路過的名貴馬車，以及馬車留下的香氣","明月轉動"]},{"id":"qy07","poem":"青玉案","cat":"形式","type":"mcq","q":"「眾裏尋他千百度；驀然回首，那人卻在、燈火闌珊處」與上片的熱鬧景象，形成了甚麼手法？","opts":["反襯：以元夕燈市的熱鬧，反襯「那人」置身燈火稀疏零落處","以聲襯靜","借景抒情","疊字"],"ans":0,"hint":"看「形式」表「反襯手法」。","why":"以元夕燈市的熱鬧盛況，反襯「那人」置身燈火稀疏零落的地方；又以婦女爭妍鬥麗，反襯「那人」不慕繁華、自甘寂寞。","ref":"青玉案 › 形式（反襯手法）","chk":["以元夕燈市的熱鬧盛況，反襯「那人」置身燈火稀疏零落的地方"]},{"id":"qy08","poem":"青玉案","cat":"形式","type":"match","q":"辨認《青玉案》的修辭。","rows":["更吹落、星如雨","東風夜放花千樹（花千樹＝花燈）","寶馬雕車（指富貴人家出門）","鳳簫聲動，玉壺光轉"],"right":["明喻","借喻","借代","對偶"],"ans":[0,1,2,3],"hint":"看「形式」表「其他修辭手法」，再看「易混淆點」。","why":"「星如雨」有喻詞，是明喻；「花千樹」只出現喻體，是借喻；寶馬雕車借代富貴人家；兩句句式整齊，是對偶。","ref":"青玉案 › 形式；易混淆點","chk":["春風把滿天煙花如雨點般吹落","以千樹繁花盛放借喻滿城花燈","以寶馬雕車借代富貴人家出門","句式整齊"]},{"id":"qy09","poem":"青玉案","cat":"意義","type":"mcq","q":"「一個『卻』字，把『那人』與眾不同的特質以強烈對比的反差襯托出來」，說明本詞哪一個賞析重點？","opts":["對比反襯，效果強烈","暗藏機鋒，寄託深遠","起筆奇特，感情強烈","情真意切，感人肺腑"],"ans":0,"hint":"看「意義」表（一）。","why":"前面着力鋪寫熱鬧的景與人，「那人」偏偏不在其中；一個「卻」字以強烈對比突顯「那人」不隨俗、不攀附的形象。","ref":"青玉案 › 意義（一）","chk":["一、對比反襯，效果強烈","一個「卻」字"]},{"id":"qy10","poem":"青玉案","cat":"主題","type":"mcq","q":"《青玉案‧元夕》的「潛在意思」是？","opts":["暗諷南宋朝廷偏安江南、不思進取","借後主暗諷唐代宗昏庸","寄託鄙棄世俗的情懷","抒發丈夫離世的悲痛"],"ans":0,"hint":"看「主題／思想」表的「潛在意思」。","why":"暗諷南宋朝廷偏安江南、不思進取；「那人」的含意歷來有多種解讀。","ref":"青玉案 › 主題／思想","chk":["暗諷南宋朝廷偏安江南、不思進取"]},{"id":"x01","poem":"跨篇","cat":"形式","type":"mcq","q":"「江山如畫」屬於哪種修辭？","opts":["明喻（有喻詞「如」）","借喻","借代","象徵"],"ans":0,"hint":"看「易混淆點」的「明喻 vs 借喻」。","why":"明喻有喻詞（如、像）；借喻只出現喻體。「江山如畫」有「如」，是明喻。","ref":"易混淆點；念奴嬌 › 形式（明喻）","chk":["明喻有喻詞（江山如畫、星如雨）"]},{"id":"x02","poem":"跨篇","cat":"形式","type":"mcq","q":"「檣櫓灰飛煙滅」的「檣櫓」是借喻還是借代？用「像」字測試。","opts":["借代：不能變成「檣櫓像戰船」","借喻：可以變成「檣櫓像戰船」","借代：因為有喻詞","借喻：因為靠相關"],"ans":0,"hint":"看「易混淆點」的「分辨技巧」。","why":"「檣櫓」是船的桅杆和船槳，「船的桅杆和船槳像戰船」（船像船）並不合理，所以是借代。借喻如「北極星像朝廷」可以成立。","ref":"易混淆點（借喻 vs 借代）","chk":["借代靠「相關 / 以局部代全部」","可以變明喻句的是借喻，不能變明喻句的是借代"]},{"id":"x03","poem":"跨篇","cat":"形式","type":"mcq","q":"「蛾兒雪柳黃金縷」以頭飾指盛裝打扮的婦女。這是？","opts":["借代","借喻","明喻","擬人"],"ans":0,"hint":"「頭飾」和「婦女」是相關，不是相似。看「易混淆點」。","why":"以頭飾借代盛裝打扮的婦女。借代靠「相關／以局部代全部」。","ref":"青玉案 › 形式（借代）；易混淆點","chk":["以頭飾借代盛裝打扮的婦女"]},{"id":"x04","poem":"跨篇","cat":"形式","type":"mcq","q":"「先有情，把情寫進景」，例如「滿地黃花堆積，憔悴損」。這種寫法叫？","opts":["融情入景","觸景生情","直接抒情","借事抒情"],"ans":0,"hint":"看「易混淆點」的「觸景生情 vs 融情入景」。","why":"先有情、把情寫進景是融情入景；先見景、後生情是觸景生情。","ref":"易混淆點","chk":["先有情、把情寫進景 → 融情入景"]},{"id":"x05","poem":"跨篇","cat":"形式","type":"match","q":"下面哪一篇用了這種襯托？","rows":["以聲、以動襯靜，突顯幽靜","以繁花春色襯哀，更見憂傷","以熱鬧燈市、盛裝婦女反襯「那人」","以周瑜反襯自己，功業未成"],"right":["山居秋暝","登樓","青玉案","念奴嬌"],"ans":[0,1,2,3],"hint":"看第四部分「跨篇章比較總表」的「襯托」一行。","why":"山居：以聲、以動襯靜；登樓：以繁花春色襯哀；青玉案：熱鬧燈市反襯「那人」；念奴嬌：以周瑜反襯自己。","ref":"跨篇章比較總表（襯托）","chk":["山居：以聲、以動襯靜","登樓：以繁花春色襯哀","青玉案：熱鬧燈市、盛裝婦女反襯「那人」","念奴嬌：以小喬襯周瑜；以周瑜反襯自己"]},{"id":"x06","poem":"跨篇","cat":"比較","type":"mcq","q":"《山居秋暝》和《青玉案》相同的地方是？","opts":["都用多感官描寫，動靜結合","都借歷史人物抒發壯志未酬","都以疊字開篇","都是古詩"],"ans":0,"hint":"看「常考比較點」第一行。","why":"都用多感官描寫，動靜結合。山居以動襯靜突顯幽靜；青玉案以熱鬧（動）襯「那人」（靜）突顯孤高。","ref":"常考比較點（山居 × 青玉案）","chk":["都用多感官描寫，動靜結合"]},{"id":"x07","poem":"跨篇","cat":"比較","type":"mcq","q":"李白（《月下獨酌》）和李清照（《聲聲慢》）面對孤單，表現有何分別？","opts":["李白想像與月、影同樂，較積極；李清照愁緒無法排遣，較消極","李白較消極，李清照較積極","兩人都以想像自我開解","兩人都借歷史人物寄託"],"ans":0,"hint":"看「常考比較點」第二行。","why":"李白想像與月、影同樂，自我開解，較積極；李清照愁緒無法排遣，較消極。","ref":"常考比較點（月下獨酌 × 聲聲慢）","chk":["李白想像與月、影同樂，自我開解，較積極","李清照愁緒無法排遣，較消極"]},{"id":"x08","poem":"跨篇","cat":"比較","type":"mcq","q":"《登樓》和《念奴嬌》不同的地方是？","opts":["杜甫以諸葛亮自喻，傷感報國無門；蘇軾以周瑜反襯自己，以「人間如夢」自我寬解","杜甫嚮往歸隱；蘇軾心繫國家","杜甫用疊字；蘇軾用反問","杜甫寫元宵；蘇軾寫秋景"],"ans":0,"hint":"看「常考比較點」第三行。","why":"相同：都借歷史人物寄寓壯志未酬。不同：杜甫以諸葛亮自喻，傷感報國無門；蘇軾以周瑜反襯自己，最後以「人間如夢」自我寬解。","ref":"常考比較點（登樓 × 念奴嬌）","chk":["杜甫以諸葛亮自喻，傷感報國無門","蘇軾以周瑜反襯自己，最後以「人間如夢」自我寬解"]},{"id":"x09","poem":"跨篇","cat":"比較","type":"mcq","q":"《山居秋暝》和《登樓》都是律詩，結構相同，但志向不同。兩人的志向是？","opts":["王維嚮往歸隱；杜甫心繫國家","王維心繫國家；杜甫嚮往歸隱","兩人都嚮往歸隱","兩人都心繫國家"],"ans":0,"hint":"看「兩首律詩對照重點」及「常考比較點」。","why":"王維選擇留在山中（隱）；杜甫心繫國家（仕）。","ref":"兩首律詩對照重點；常考比較點","chk":["王維嚮往歸隱","杜甫心繫國家"]},{"id":"x10","poem":"跨篇","cat":"比較","type":"mcq","q":"《月下獨酌》和《念奴嬌》失意時都能豁達面對。李白和蘇軾各靠甚麼？","opts":["李白靠想像（與月、影相約天上）；蘇軾靠領悟（人間如夢）","李白靠領悟；蘇軾靠想像","兩人都靠想像","兩人都靠歸隱"],"ans":0,"hint":"看「常考比較點」最後一行。","why":"李白靠想像（與月、影相約天上）；蘇軾靠領悟（人間如夢）。","ref":"常考比較點（月下獨酌 × 念奴嬌）","chk":["李白靠想像（與月、影相約天上）","蘇軾靠領悟（人間如夢）"]},{"id":"x11","poem":"跨篇","cat":"形式","type":"fill","q":"答題公式（登樓）：把句子填完整。","tpl":["杜甫運用","，寫「花近高樓傷客心」「錦江春色來天地」，突顯","，表達","。"],"blanks":[{"opts":["反襯（以樂景襯哀情）","借喻","疊字","用典"],"ans":0},{"opts":["自己客居異地、憂國憂民的傷痛更哀","政權穩固不移","山居生活的幽靜","功業未成"],"ans":0},{"opts":["憂傷之情","歸隱之志","豁達之情","孤高之情"],"ans":0}],"hint":"答題公式：手法 → 詩句 → 效果 → 主題。看「登樓 › 形式（善用反襯）」。","why":"以繁花春色的美景，反襯自己客居異地、憂國憂民的傷痛，以樂景寫哀情，更見其哀。","ref":"答題公式；登樓 › 形式","chk":["以樂景反襯哀情","客居異地、憂國憂民的傷痛"]},{"id":"x12","poem":"跨篇","cat":"形式","type":"fill","q":"答題公式（山居秋暝）：把句子填完整。","tpl":["王維運用","，寫「竹喧歸浣女」，突顯","，表達","。"],"blanks":[{"opts":["以聲襯靜","以樂景襯哀","借代","疊字"],"ans":0},{"opts":["山間的幽靜","國家的危難","孤單寂寞","熱鬧繁華"],"ans":0},{"opts":["對山居生活的嚮往","憂國憂民","年華老去的感慨","自甘寂寞的孤高"],"ans":0}],"hint":"看「山居秋暝 › 形式（善用反襯）」的「以聲襯靜」。","why":"以竹林裏傳來的浣女喧鬧聲，反襯山間的幽靜；全詩借景抒情，表達對山居生活的嚮往。","ref":"答題公式；山居秋暝 › 形式、主題","chk":["以聲襯靜","反襯山間的幽靜","表達他對山居生活的嚮往"]},{"id":"x13","poem":"跨篇","cat":"形式","type":"fill","q":"答題公式（念奴嬌）：把句子填完整。","tpl":["蘇軾運用","，以功業顯赫的周瑜","，突顯","。"],"blanks":[{"opts":["反襯","借喻","疊字","用典"],"ans":0},{"opts":["反襯年老的自己一事無成","比喻朝廷","借代戰船","襯托幽靜"],"ans":0},{"opts":["自己年華老去、功業未成的感慨","山居的幽靜","元夕的熱鬧","孤高不羣的情操"],"ans":0}],"hint":"看「念奴嬌 › 形式（反襯手法）」。","why":"以功業顯赫的周瑜反襯年老的自己一事無成、仕途失意。","ref":"答題公式；念奴嬌 › 形式","chk":["以功業顯赫的周瑜反襯年老的自己一事無成"]},{"id":"x14","poem":"跨篇","cat":"形式","type":"fill","q":"答題公式（杜甫的借喻）：把筆記的示範填完整。","tpl":["杜甫運用","，以北極星比喻唐室朝廷（北極朝廷終不改），突顯","，表達","。"],"blanks":[{"opts":["借喻","借代","明喻","象徵"],"ans":0},{"opts":["政權穩固不移","世事變遷不定","年華老去","山間幽靜"],"ans":0},{"opts":["祈願國家安定的心意","歸隱山林的意願","孤高不羣的情操","自傷年華老去"],"ans":0}],"hint":"看第一部分「答題」框中的例子。","why":"這是筆記的示範答案：杜甫運用借喻，以北極星比喻唐室朝廷，突顯政權穩固不移，表達祈願國家安定的心意。","ref":"一、四大範疇分析框架（答題框）","chk":["杜甫運用借喻，以北極星比喻唐室朝廷（北極朝廷終不改），突顯政權穩固不移，表達祈願國家安定的心意"]}];
</script>
<script>
(function(){
'use strict';
var KEY='tsc-sprint-v1';
var CK={字詞:'z',體裁:'t',內容:'c',形式:'f',意義:'m',主題:'s',比較:'b'};
var CATS=['字詞','體裁','內容','形式','意義','主題','比較'];
var POEMS=['山居秋暝','登樓','月下獨酌','念奴嬌','聲聲慢','青玉案','跨篇'];
var PLABEL={'跨篇':'跨篇章'};
var BANK={};QUESTIONS.forEach(function(q){BANK[q.id]=q;});
var store={},storeOK=true;
try{var raw=localStorage.getItem(KEY);if(raw)store=JSON.parse(raw)||{};}catch(e){storeOK=false;store={};}
function save(){try{localStorage.setItem(KEY,JSON.stringify(store));}catch(e){storeOK=false;}}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c];});}
function shuffle(a){a=a.slice();for(var i=a.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1));var t=a[i];a[i]=a[j];a[j]=t;}return a;}
function mastered(id){var r=store[id];return !!(r&&r.ok&&r.conf!=='guess');}
function attempted(q){var id=(q&&q.id)||q;return !!store[id];}
function qs(poem,cat){return QUESTIONS.filter(function(q){return q.poem===poem&&q.cat===cat;});}
function chip(cat){var k=CK[cat];return '<span class="chip k-'+k+'">'+cat+'</span>';}
var app=document.getElementById('app');
var S=null,U=null;

/* ───── 首頁 ───── */
function home(){
  S=null;U=null;
  var total=QUESTIONS.length,done=QUESTIONS.filter(attempted).length,mast=QUESTIONS.filter(function(q){return mastered(q.id);}).length;
  var wrongN=QUESTIONS.filter(function(q){return attempted(q)&&!mastered(q.id);}).length;
  var cells=[];
  var h='<p class="eyebrow">中四中文 · 唐詩三首及宋詞三首</p><h1>唐詩宋詞衝刺練習</h1>';
  h+='<p class="lead">先作答，後看解釋。答錯或沒把握的題目會在同一節再出現，直到答對為止。所有答案都來自溫習筆記，題目下方會標明出處。</p>';
  if(!storeOK)h+='<p class="warn">這個瀏覽器不能儲存進度，關閉頁面後進度會消失。</p>';
  h+='<div class="stats"><div><b>'+done+' / '+total+'</b><span>已作答</span></div><div><b>'+mast+'</b><span>已掌握</span></div><div><b>'+wrongN+'</b><span>待重溫</span></div></div>';
  h+='<div class="modes">';
  h+='<button class="mode main" data-act="diag"><b>① 先做診斷（10 題）</b><span>找出弱項，約 3 分鐘</span></button>';
  h+='<button class="mode" data-act="weak"><b>② 練習弱項</b><span>自動揀掌握度最低的 3 個範圍</span></button>';
  h+='<button class="mode" data-act="mix"><b>③ 混合練習（12 題）</b><span>六篇打亂出題，優先未掌握的題目</span></button>';
  h+='<button class="mode" data-act="wrong"'+(wrongN?'':' disabled')+'><b>④ 重溫錯題（'+wrongN+'）</b><span>答錯或沒把握的題目</span></button>';
  h+='</div>';
  h+='<div class="card"><h2>掌握度</h2><p class="note" style="margin:0 0 8px">點選格子，練習該範圍。顏色與溫習筆記的表格相同；格中數字是「已掌握／題數」。</p><div class="gridwrap"><table class="grid"><thead><tr><th></th>';
  CATS.forEach(function(c){h+='<th class="k-'+CK[c]+'">'+c+'</th>';});
  h+='</tr></thead><tbody>';
  POEMS.forEach(function(p){
    h+='<tr><th class="rowh" scope="row">'+(PLABEL[p]||p)+'</th>';
    CATS.forEach(function(c){
      var list=qs(p,c);
      if(!list.length){h+='<td><div class="cellbtn empty k-'+CK[c]+'" aria-hidden="true">–</div></td>';return;}
      var m=list.filter(function(q){return mastered(q.id);}).length;
      var pct=Math.round(100*m/list.length);
      h+='<td><button class="cellbtn k-'+CK[c]+'" data-act="cell" data-p="'+p+'" data-c="'+c+'" aria-label="'+(PLABEL[p]||p)+' '+c+'，已掌握 '+m+' 題，共 '+list.length+' 題">'+m+'/'+list.length+'<i style="width:'+pct+'%"></i></button></td>';
    });
    h+='</tr>';
  });
  h+='</tbody></table></div>';
  var weak=weakCells();
  if(done>0&&weak.length){h+='<div class="weak"><span class="note" style="align-self:center">建議先練：</span>';weak.forEach(function(w){h+='<button class="btn" data-act="cell" data-p="'+w.p+'" data-c="'+w.c+'">'+(PLABEL[w.p]||w.p)+' · '+w.c+'</button>';});h+='</div>';}
  h+='</div>';
  h+=primer();
  h+='<div class="card"><h2>溫習小提示</h2><p style="margin:0">分兩段溫習，中間休息；答錯的題目先想一想，再看提示。睡眠有助鞏固記憶，臨睡前不要熬夜。進度只儲存在這部裝置的這個瀏覽器，換機或清除資料會消失。</p></div>';
  h+='<p class="note"><button class="btn" data-act="reset" style="min-height:36px;padding:4px 10px;font-weight:400">清除我的進度</button></p>';
  app.innerHTML=h;
  window.scrollTo(0,0);
}
function weakCells(){
  var arr=[];
  POEMS.forEach(function(p){CATS.forEach(function(c){var l=qs(p,c);if(!l.length)return;var m=l.filter(function(q){return mastered(q.id);}).length;var t=l.filter(function(q){return attempted(q);}).length;arr.push({p:p,c:c,n:l.length,m:m,t:t,r:m/l.length+Math.random()*0.001});});});
  arr=arr.filter(function(a){return a.m<a.n;});
  arr.sort(function(a,b){return a.r-b.r;});
  return arr.slice(0,3);
}
function primer(){
  return '<details class="card"><summary>速記卡：框架、答題公式、易混淆點</summary>'+
  '<div class="formula"><b>四大範疇</b>：<span class="chip k-c">內容</span> 六何、意象、情節、感情；<span class="chip k-s">主題</span> 中心思想、潛在意思；<span class="chip k-f">形式</span> 體裁、結構、寫作手法、修辭；<span class="chip k-m">意義</span> 內容、形式、主題安排所產生的效果、作用。四者互相影響，作品才生成意義。</div>'+
  '<div class="formula"><b>答題公式</b>：作者運用＿＿（形式：手法），描寫＿＿（內容：詩句），營造／突顯＿＿（意義：效果），表達＿＿（主題：情感、主旨）。<br><b>例</b>：杜甫運用借喻，以北極星比喻唐室朝廷（北極朝廷終不改），突顯政權穩固不移，表達祈願國家安定的心意。</div>'+
  '<div class="contrast"><p><b>觸景生情 vs 融情入景</b></p><p>先見景、後生情 → 觸景生情（雁過也，正傷心）；先有情、把情寫進景 → 融情入景（滿地黃花堆積，憔悴損）。</p></div>'+
  '<div class="contrast"><p><b>律詩 vs 古詩</b></p><p>律詩 8 句，頷聯、頸聯必須對偶，平仄有規定；古詩句數不限，對仗、平仄都不限。</p></div>'+
  '<div class="contrast"><p><b>明喻 vs 借喻</b></p><p>明喻有喻詞（江山如畫、星如雨）；借喻只出現喻體（北極→朝廷、花千樹→花燈、千堆雪→浪花）。</p></div>'+
  '<div class="contrast"><p><b>借喻 vs 借代</b></p><p>借喻靠「相似」（北極星穩固，像朝廷）；借代靠「相關／以局部代全部」（檣櫓代戰船、蛾兒雪柳代盛裝婦女）。</p><p>分辨技巧：用「像」測試。「北極」可以變成「北極星像朝廷」，是借喻；「檣櫓」不可以變成「檣櫓像戰船」，是借代。</p></div>'+
  '</details>';
}

/* ───── 開始練習 ───── */
function pickDiag(){
  var ids=[];
  POEMS.slice(0,6).forEach(function(p){var l=QUESTIONS.filter(function(q){return q.poem===p;});ids.push(shuffle(l)[0].id);});
  var rest=shuffle(QUESTIONS.filter(function(q){return ids.indexOf(q.id)<0&&(q.poem==='跨篇'||q.cat==='形式'||q.cat==='內容');}));
  while(ids.length<10&&rest.length)ids.push(rest.shift().id);
  return ids;
}
function start(ids,label,kind){
  ids=shuffle(ids);
  S={ids:ids.slice(),queue:ids.slice(),rec:{},first:{},missed:[],label:label,kind:kind||''};
  nextQ();
}
function nextQ(){
  if(!S.queue.length){return summary();}
  var q=BANK[S.queue[0]];
  U={tried:0,answered:false,sel:null,pick:[],vals:[],reveal:false};
  if(q.type==='mcq'){U.order=shuffle(q.opts.map(function(_,i){return i;}));}
  if(q.type==='match'){U.ro=shuffle(q.right.map(function(_,i){return i;}));U.vals=q.rows.map(function(){return '';});}
  if(q.type==='order'){U.shuf=shuffle(q.items.map(function(_,i){return i;}));}
  if(q.type==='fill'){U.bo=q.blanks.map(function(b){return shuffle(b.opts.map(function(_,i){return i;}));});U.vals=q.blanks.map(function(){return '';});}
  renderQ();
}
function uniqueRemaining(){var s={};S.queue.forEach(function(id){s[id]=1;});return Object.keys(s).length;}

/* ───── 題目畫面 ───── */
function complete(q){
  if(q.type==='mcq')return U.sel!==null;
  if(q.type==='match'||q.type==='fill')return U.vals.every(function(v){return v!=='';});
  if(q.type==='order')return U.pick.length===q.items.length;
  return false;
}
function inputHTML(q){
  var h='',dis=U.answered?' disabled':'';
  var key=U.answered&&(U.result==='ok'||U.reveal);
  if(q.type==='mcq'){
    U.order.forEach(function(oi,di){
      var cls='opt';
      if(U.answered){if(key&&oi===q.ans)cls+=' right';else if(U.sel===di)cls+=' wrong';}else if(U.sel===di)cls+=' sel';
      h+='<button class="'+cls+'" data-act="opt" data-i="'+di+'"'+dis+'><span class="k">'+'ABCD'[di]+'</span><span>'+esc(q.opts[oi])+'</span></button>';
    });
  }else if(q.type==='match'){
    q.rows.forEach(function(r,ri){
      var cls='';
      if(U.answered)cls=(String(U.vals[ri])===String(q.ans[ri]))?' right':' wrong';
      h+='<div class="mrow"><div>'+esc(r)+'</div><select class="'+cls.trim()+'" data-act="sel" data-i="'+ri+'"'+dis+' aria-label="'+esc(r)+'"><option value="">選擇…</option>';
      U.ro.forEach(function(rj){h+='<option value="'+rj+'"'+(String(U.vals[ri])===String(rj)?' selected':'')+'>'+esc(q.right[rj])+'</option>';});
      h+='</select></div>';
    });
  }else if(q.type==='fill'){
    h+='<p class="fillp">';
    q.tpl.forEach(function(t,i){
      h+=esc(t);
      if(i<q.blanks.length){
        var cls='';if(U.answered)cls=(String(U.vals[i])===String(q.blanks[i].ans))?'right':'wrong';
        h+='<select class="'+cls+'" data-act="fsel" data-i="'+i+'"'+dis+' aria-label="第 '+(i+1)+' 空"><option value="">選擇…</option>';
        U.bo[i].forEach(function(oj){h+='<option value="'+oj+'"'+(String(U.vals[i])===String(oj)?' selected':'')+'>'+esc(q.blanks[i].opts[oj])+'</option>';});
        h+='</select>';
      }
    });
    h+='</p>';
  }else if(q.type==='order'){
    h+='<p class="note" style="margin:0 0 6px">按先後次序點選；點已選的項目可取消。</p><div class="pool">';
    U.shuf.forEach(function(oi){var used=U.pick.indexOf(oi)>=0;h+='<button data-act="pick" data-i="'+oi+'"'+((used||U.answered)?' disabled':'')+'>'+esc(q.items[oi])+'</button>';});
    h+='</div><div class="slots">';
    for(var i=0;i<q.items.length;i++){
      if(i<U.pick.length){
        var cls='slot filled';
        if(U.answered)cls+=(U.pick[i]===i)?' right':' wrong';
        h+='<button class="'+cls+'" data-act="unpick" data-i="'+i+'"'+dis+'><b>'+(i+1)+'.</b><span>'+esc(q.items[U.pick[i]])+'</span></button>';
      }else h+='<div class="slot"><b>'+(i+1)+'.</b><span class="note">未選</span></div>';
    }
    h+='</div>';
  }
  return h;
}
function answerText(q){
  if(q.type==='mcq')return '<p><b>答案：</b>'+esc(q.opts[q.ans])+'</p>';
  if(q.type==='match'){var h='<ul class="ans-list">';q.rows.forEach(function(r,i){h+='<li>'+esc(r)+' → <b>'+esc(q.right[q.ans[i]])+'</b></li>';});return '<p><b>答案：</b></p>'+h+'</ul>';}
  if(q.type==='order'){var h2='<ol class="ans-list">';q.items.forEach(function(t){h2+='<li>'+esc(t)+'</li>';});return '<p><b>答案次序：</b></p>'+h2+'</ol>';}
  if(q.type==='fill'){var s='';q.tpl.forEach(function(t,i){s+=esc(t);if(i<q.blanks.length)s+='<b>'+esc(q.blanks[i].opts[q.blanks[i].ans])+'</b>';});return '<p><b>答案：</b>'+s+'</p>';}
  return '';
}
function renderQ(){
  var q=BANK[S.queue[0]];
  var N=S.ids.length,left=uniqueRemaining(),pct=Math.round(100*(N-left)/N);
  var h='<div class="top"><button class="btn" data-act="quit">← 返回</button><div class="bar" role="progressbar" aria-valuemin="0" aria-valuemax="100" aria-valuenow="'+pct+'" aria-label="進度"><div style="width:'+pct+'%"></div></div><span class="note">'+(N-left)+'/'+N+'</span></div>';
  h+='<div class="card"><div class="meta"><span class="chip k-t">'+(PLABEL[q.poem]||q.poem)+'</span>'+chip(q.cat)+'</div>';
  h+='<p class="qtext">'+esc(q.q)+'</p>'+inputHTML(q);
  if(U.answered){
    h+=feedbackHTML(q);
  }else{
    var ready=complete(q);
    h+='<div class="conf"><p>'+(ready?'你有多肯定？選一個就會提交答案。':'完成作答後，選擇你的把握程度。')+'</p><div class="row">'+
    '<button class="btn primary" data-act="conf" data-v="sure"'+(ready?'':' disabled')+'>我肯定</button>'+
    '<button class="btn" data-act="conf" data-v="mostly"'+(ready?'':' disabled')+'>大概</button>'+
    '<button class="btn" data-act="conf" data-v="guess"'+(ready?'':' disabled')+'>估的</button></div></div>';
  }
  h+='</div>';
  app.innerHTML=h;
}
function feedbackHTML(q){
  var f='';
  if(U.result==='ok'){
    f+='<div class="fb ok"><h3>✓ 答對'+(U.tried?'（再試答對）':'')+'</h3><p>'+esc(q.why)+'</p><p class="ref">筆記出處：'+esc(q.ref)+'</p>'+(U.requeued?'<p class="ref">這題稍後會再出現一次，鞏固記憶。</p>':'')+'</div>';
    f+='<p style="margin:12px 0 0"><button class="btn primary block" data-act="next">下一題</button></p>';
  }else if(!U.reveal){
    f+='<div class="fb no"><h3>✗ 未對</h3><p><b>提示：</b>'+esc(q.hint)+'</p></div>';
    f+='<div class="row" style="margin-top:12px"><button class="btn primary" data-act="retry">再試一次</button><button class="btn" data-act="reveal">看答案</button></div>';
  }else{
    f+='<div class="fb show"><h3>'+(U.result==='ok'?'✓ 答對':'正確答案')+'</h3>'+answerText(q)+'<p>'+esc(q.why)+'</p><p class="ref">筆記出處：'+esc(q.ref)+'</p><p class="ref">這題稍後會再出現，直到你答對並有把握。</p></div>';
    f+='<p style="margin:12px 0 0"><button class="btn primary block" data-act="next">下一題</button></p>';
  }
  return f;
}

/* ───── 評分與間隔重現 ───── */
function grade(q){
  if(q.type==='mcq')return U.order[U.sel]===q.ans;
  if(q.type==='match')return q.rows.every(function(_,i){return String(U.vals[i])===String(q.ans[i]);});
  if(q.type==='order')return U.pick.every(function(v,i){return v===i;});
  if(q.type==='fill')return q.blanks.every(function(b,i){return String(U.vals[i])===String(b.ans);});
  return false;
}
function requeue(id,minGap,maxGap){
  var pos=Math.min(S.queue.length,minGap+Math.floor(Math.random()*(maxGap-minGap+1)));
  S.queue.splice(pos,0,id);
}
function submit(conf){
  var q=BANK[S.queue[0]];
  if(!complete(q)||U.answered)return;
  var ok=grade(q);
  U.answered=true;
  if(U.tried===0){
    var rec=store[q.id]||{wrong:0,seen:0};
    rec.ok=ok;rec.conf=conf;rec.seen=(rec.seen||0)+1;if(!ok)rec.wrong=(rec.wrong||0)+1;rec.t=Date.now();
    store[q.id]=rec;save();
    if(S.first[q.id]===undefined){S.first[q.id]=ok;if(!ok)S.missed.push(q.id);}
    var n=S.rec[q.id]||0;
    if(!ok&&n<3){S.rec[q.id]=n+1;requeue(q.id,3,5);}
    else if(ok&&conf==='guess'&&n<2){S.rec[q.id]=n+1;requeue(q.id,4,6);U.requeued=true;}
    U.result=ok?'ok':'no';
    U.reveal=false;
    if(ok)U.requeued=U.requeued||false;
  }else{
    U.result=ok?'ok':'no';U.reveal=true;
  }
  renderQ();
}

/* ───── 結果 ───── */
function summary(){
  var ids=S.ids,n=ids.length;
  var firstOK=ids.filter(function(id){return S.first[id];}).length;
  var h='<p class="eyebrow">'+esc(S.label)+'</p><h1>完成</h1>';
  h+='<div class="stats"><div><b>'+firstOK+' / '+n+'</b><span>首次答對</span></div><div><b>'+S.missed.length+'</b><span>需要重溫</span></div></div>';
  if(S.missed.length){
    h+='<div class="card"><h2>首次答錯的題目</h2><ul class="sumlist">';
    S.missed.forEach(function(id){var q=BANK[id];h+='<li><div class="meta" style="margin:0 0 4px"><span class="chip k-t">'+(PLABEL[q.poem]||q.poem)+'</span>'+chip(q.cat)+'</div><div>'+esc(q.q)+'</div><div class="ref">筆記出處：'+esc(q.ref)+'</div></li>';});
    h+='</ul></div>';
  }else h+='<div class="card"><p style="margin:0">這一輪全部首次答對。</p></div>';
  h+='<div class="row">';
  if(S.missed.length)h+='<button class="btn primary" data-act="redo">再做這些錯題</button>';
  h+='<button class="btn'+(S.missed.length?'':' primary')+'" data-act="home">回首頁</button></div>';
  app.innerHTML=h;window.scrollTo(0,0);
}

/* ───── 事件 ───── */
app.addEventListener('click',function(e){
  var t=e.target.closest('[data-act]');if(!t||t.disabled)return;
  var a=t.getAttribute('data-act');
  if(a==='opt'){U.sel=+t.getAttribute('data-i');renderQ();}
  else if(a==='pick'){U.pick.push(+t.getAttribute('data-i'));renderQ();}
  else if(a==='unpick'){U.pick.splice(+t.getAttribute('data-i'),1);renderQ();}
  else if(a==='conf'){submit(t.getAttribute('data-v'));}
  else if(a==='retry'){var rq=BANK[S.queue[0]];U.tried=1;U.answered=false;U.sel=null;U.pick=[];
    if(rq.type==='match')U.vals=U.vals.map(function(v,i){return String(v)===String(rq.ans[i])?v:'';});
    else if(rq.type==='fill')U.vals=U.vals.map(function(v,i){return String(v)===String(rq.blanks[i].ans)?v:'';});
    U.result=null;renderQ();}
  else if(a==='reveal'){U.reveal=true;renderQ();}
  else if(a==='next'){S.queue.shift();nextQ();}
  else if(a==='quit'){home();}
  else if(a==='home'){home();}
  else if(a==='diag'){start(pickDiag(),'診斷（10 題）','diag');}
  else if(a==='weak'){
    var w=weakCells();var ids=[];
    if(!w.length){start(shuffle(QUESTIONS.map(function(q){return q.id;})).slice(0,12),'混合練習','mix');return;}
    w.forEach(function(c){qs(c.p,c.c).forEach(function(q){if(!mastered(q.id)&&ids.indexOf(q.id)<0)ids.push(q.id);});});
    start(shuffle(ids).slice(0,14),'練習弱項','weak');
  }
  else if(a==='mix'){
    var nm=QUESTIONS.filter(function(q){return !mastered(q.id);}),m=QUESTIONS.filter(function(q){return mastered(q.id);});
    var pool=shuffle(nm).concat(shuffle(m)).slice(0,12).map(function(q){return q.id;});
    start(pool,'混合練習（12 題）','mix');
  }
  else if(a==='wrong'){
    var ws=QUESTIONS.filter(function(q){return attempted(q)&&!mastered(q.id);}).map(function(q){return q.id;});
    if(ws.length)start(ws,'重溫錯題','wrong');
  }
  else if(a==='redo'){start(S.missed.slice(),'重做錯題','redo');}
  else if(a==='cell'){
    var p=t.getAttribute('data-p'),c=t.getAttribute('data-c');
    var ids2=qs(p,c).map(function(q){return q.id;});
    start(ids2,(PLABEL[p]||p)+' · '+c,'cell');
  }
  else if(a==='reset'){
    t.outerHTML='<span class="note">確定清除？ <button class="btn" data-act="reset-yes" style="min-height:36px;padding:4px 10px">清除</button> <button class="btn" data-act="home" style="min-height:36px;padding:4px 10px">取消</button></span>';
  }
  else if(a==='reset-yes'){store={};save();home();}
});
app.addEventListener('change',function(e){
  var t=e.target;var a=t.getAttribute('data-act');
  if(a==='sel'){U.vals[+t.getAttribute('data-i')]=t.value;renderQ();}
  else if(a==='fsel'){U.vals[+t.getAttribute('data-i')]=t.value;renderQ();}
});
home();
})();
</script>
</body>
</html>
