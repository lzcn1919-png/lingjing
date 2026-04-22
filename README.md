[index (2).html](https://github.com/user-attachments/files/26963535/index.2.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>灵镜 · AI心理洞察</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,"PingFang SC","Hiragino Sans GB",sans-serif;background:#f7f7f5;min-height:100vh;display:flex;justify-content:center}
#app{width:100%;max-width:480px;min-height:100vh;background:#fff;padding:1.5rem 1.25rem 4rem}
.prog-wrap{margin:0 0 1.75rem}
.prog-meta{display:flex;justify-content:space-between;font-size:12px;color:#999;margin-bottom:8px}
.prog-bar{height:3px;background:#eee;border-radius:2px}
.prog-fill{height:100%;background:#7F77DD;border-radius:2px;transition:width 0.4s}
.opt-btn{width:100%;padding:14px 16px;border-radius:12px;background:#fff;border:0.5px solid rgba(0,0,0,0.15);text-align:left;cursor:pointer;font-size:15px;color:#1a1a1a;margin-bottom:10px;line-height:1.55;display:block;font-family:inherit}
.opt-btn:active{background:#f0efff}
.cta-btn{width:100%;padding:15px;background:#534AB7;border:none;border-radius:12px;color:#fff;font-size:16px;font-weight:600;cursor:pointer;font-family:inherit}
.cta-btn:active{background:#3C3489}
.sec-btn{width:100%;padding:13px;background:none;border:0.5px solid rgba(0,0,0,0.15);border-radius:12px;color:#666;font-size:14px;cursor:pointer;margin-top:12px;font-family:inherit}
.back-btn{background:none;border:none;color:#999;cursor:pointer;font-size:13px;padding:0;font-family:inherit}
.q-text{font-size:18px;color:#1a1a1a;line-height:1.65;margin-bottom:1.75rem;font-weight:500}
.dots{display:flex;gap:8px;justify-content:center}
.dot{width:8px;height:8px;border-radius:50%;background:#7F77DD;animation:pulse 1.2s ease-in-out infinite}
.dot:nth-child(2){animation-delay:.2s}
.dot:nth-child(3){animation-delay:.4s}
@keyframes pulse{0%,100%{opacity:.2;transform:scale(.7)}50%{opacity:1;transform:scale(1)}}
.pay-card{background:#f7f7f5;border:0.5px solid rgba(0,0,0,0.12);border-radius:12px;padding:1.25rem;margin-bottom:1rem}
.report-body{font-size:15px;color:#555;line-height:1.9;white-space:pre-wrap}
hr{border:none;border-top:0.5px solid #eee;margin:1.5rem 0}
.tag{display:inline-block;background:#EEEDFE;color:#534AB7;font-size:11px;padding:3px 10px;border-radius:20px;font-weight:600}
</style>
</head>
<body>
<div id="app"></div>
<script>
var Q=[
  {q:"当伴侣需要独处空间时，你的第一反应是？",opts:[["理解并尊重，这完全正常","S"],["担心是不是我做了什么","A"],["感到如释重负，我也需要自己的时间","Av"],["内心不安，但说不清楚在担心什么","D"]]},
  {q:"关系出现争吵或冷战时，你通常会？",opts:[["主动沟通，表达感受，寻找解决方案","S"],["反复追问，需要被不断确认对方还爱我","A"],["关闭情绪，转移注意力，假装没事","Av"],["想靠近又怕更受伤，陷入矛盾状态","D"]]},
  {q:"对方几个小时没回消息，你的感受？",opts:[["以为ta在忙，没什么特别的想法","S"],["开始各种猜测，是不是生我的气了","A"],["反而觉得轻松，不喜欢频繁联系","Av"],["焦虑但压着，或会做出一些冲动行为","D"]]},
  {q:"在关系中，你对"亲密感"的期待是？",opts:[["既能深度连接，也能保持各自独立","S"],["希望时刻确认彼此重要性，越亲密越好","A"],["保持一定距离会让我更舒服","Av"],["渴望亲密但又害怕被吞噬","D"]]},
  {q:"当你感到脆弱或需要支持时，你会？",opts:[["直接向伴侣表达，寻求帮助","S"],["绕弯子说，希望对方主动察觉","A"],["选择独自消化，不想给对方添麻烦","Av"],["时而倾诉时而逃避，自己也不知道想要什么","D"]]},
  {q:"分手或被拒绝后，你通常会？",opts:[["悲伤但能够接受，慢慢疗愈后继续前行","S"],["非常难以接受，反复回想并试图挽回","A"],["比较快地转移注意力，专注于自我提升","Av"],["情绪极度不稳定，可能有一些极端反应","D"]]},
  {q:"感情里你最担心的是什么？",opts:[["我们之间缺乏真实的连接和共同成长","S"],["被遗弃，或者对方不再爱我","A"],["失去独立性，被关系束缚","Av"],["既怕被抛弃，又怕被控制","D"]]},
  {q:"伴侣问你爱我吗，你的内心反应是？",opts:[["当然，我很乐意表达","S"],["好担心自己说得不够有力ta会不会不信","A"],["有点尴尬，这类话说出口有点难","Av"],["想说但有防御心，担心说了反而变弱势","D"]]}
];
var T={
  S:{name:"安全型",tagline:"爱的港湾",color:"#1D9E75",bg:"#E1F5EE",desc:"你在关系中有健康的信任感，能在深度连接的同时保持自我独立。你知道表达需求，也能包容差异。这是最健康的依恋模式——不代表没有挑战，而是你有能力优雅地面对。"},
  A:{name:"焦虑型",tagline:"渴望连接的灵魂",color:"#BA7517",bg:"#FAEEDA",desc:"你在关系中渴望深度连接，对伴侣高度敏感。这种敏感背后，藏着对自己是否值得被爱的深层疑问。你的情感丰富而深刻——这是你独特的力量，也是你成长的方向。"},
  Av:{name:"回避型",tagline:"独立的守护者",color:"#185FA5",bg:"#E6F1FB",desc:"你习惯独立处理情绪，对过度亲密感到不适。这并非冷漠，而是一种自我保护的方式。你的内心其实渴望连接——只是还在寻找那个让你真正感到安全的人。"},
  D:{name:"混乱型",tagline:"矛盾中寻找平衡",color:"#D4537E",bg:"#FBEAF0",desc:"你在亲密关系中体验到矛盾——渴望爱又害怕受伤，想靠近又本能地逃开。这通常与早期的经历有关。你的内心极其丰富，而理解自己的模式，是走向疗愈的第一步。"}
};
var step=0,answers=[],resultKey=null,reportText='',loading=false;
function calcResult(){var c={S:0,A:0,Av:0,D:0};answers.forEach(function(a){c[a]++});return Object.entries(c).sort(function(a,b){return b[1]-a[1]})[0][0]}
function render(){
  var app=document.getElementById('app');
  if(step===0){
    var html='<div style="padding-top:2.5rem;text-align:center">';
    html+='<div style="font-size:56px;font-weight:800;letter-spacing:-2px;margin-bottom:4px;color:#1a1a1a">灵镜</div>';
    html+='<div style="font-size:11px;letter-spacing:4px;color:#aaa;margin-bottom:2.5rem">INNER MIRROR</div>';
    html+='<div style="font-size:16px;color:#555;line-height:1.7;margin-bottom:0.5rem">发现你在爱中的依恋模式</div>';
    html+='<div style="font-size:13px;color:#aaa;margin-bottom:2.5rem">8道题 · 约3分钟 · AI专属报告</div>';
    html+='<button class="cta-btn" onclick="step=1;render()">开始测评</button>';
    html+='<div style="display:flex;justify-content:center;gap:1rem;margin-top:1.5rem;flex-wrap:wrap">';
    html+='<span style="font-size:12px;color:#aaa">✓ 基于依恋理论</span>';
    html+='<span style="font-size:12px;color:#aaa">✓ AI个性化解读</span>';
    html+='<span style="font-size:12px;color:#aaa">✓ 已有12万+人测试</span>';
    html+='</div></div>';
    html+='<hr style="border:none;border-top:0.5px solid #eee;margin:1.5rem 0">';
    html+='<div style="font-size:12px;color:#bbb;text-align:center;margin-bottom:12px">四种依恋类型</div>';
    Object.values(T).forEach(function(t){
      html+='<div style="display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:0.5px solid #f5f5f5">';
      html+='<span style="width:8px;height:8px;border-radius:50%;background:'+t.color+';flex-shrink:0;display:inline-block"></span>';
      html+='<span style="font-size:14px;font-weight:500;color:#1a1a1a">'+t.name+'</span>';
      html+='<span style="font-size:13px;color:#888">'+t.tagline+'</span></div>';
    });
    app.innerHTML=html;return;
  }
  if(step>=1&&step<=Q.length){
    var qi=step-1,q=Q[qi],pct=Math.round(qi/Q.length*100);
    var html='<div class="prog-wrap"><div class="prog-meta"><span>'+step+' / '+Q.length+'</span>';
    html+='<button class="back-btn" onclick="if(step>1){step--;answers.pop();render()}">← 返回</button></div>';
    html+='<div class="prog-bar"><div class="prog-fill" style="width:'+pct+'%"></div></div></div>';
    html+='<div class="q-text">'+q.q+'</div>';
    q.opts.forEach(function(o){html+='<button class="opt-btn" onclick="pick(\''+o[1]+'\')">'+o[0]+'</button>'});
    app.innerHTML=html;return;
  }
  if(step===Q.length+1){
    app.innerHTML='<div style="text-align:center;padding:5rem 0"><div style="font-size:18px;color:#888;margin-bottom:2rem">正在解读你的模式</div><div class="dots"><div class="dot"></div><div class="dot"></div><div class="dot"></div></div></div>';
    setTimeout(function(){resultKey=calcResult();step=Q.length+2;render()},1800);return;
  }
  if(step===Q.length+2){
    var t=T[resultKey];
    var html='<div style="text-align:center;padding:2rem 0 1.5rem">';
    html+='<div style="font-size:12px;color:#aaa;margin-bottom:12px">你的依恋类型是</div>';
    html+='<div style="font-size:48px;font-weight:800;color:#1a1a1a;margin-bottom:6px">'+t.name+'</div>';
    html+='<div style="font-size:15px;color:#888">'+t.tagline+'</div></div>';
    html+='<div style="background:'+t.bg+';border-radius:12px;padding:1.25rem;margin-bottom:1.25rem;font-size:14px;color:'+t.color+';line-height:1.8">'+t.desc+'</div>';
    html+='<div class="pay-card">';
    html+='<div style="font-size:16px;font-weight:600;color:#1a1a1a;margin-bottom:6px">解锁 AI 深度报告</div>';
    html+='<div style="font-size:13px;color:#888;line-height:2;margin-bottom:1rem">· 核心心理模式深度分析<br>· 你在关系中的三大优势<br>· 专属成长建议（可操作）<br>· AI给你的个性化话语</div>';
    html+='<div style="display:flex;align-items:baseline;gap:10px;margin-bottom:1.25rem">';
    html+='<span style="font-size:28px;font-weight:700;color:#1a1a1a">¥9.9</span>';
    html+='<span style="font-size:13px;color:#bbb;text-decoration:line-through">¥39</span>';
    html+='<span class="tag">限时优惠</span></div>';
    html+='<button class="cta-btn" onclick="unlockReport()">解锁完整报告</button></div>';
    html+='<button class="sec-btn" onclick="reset()">重新测试</button>';
    html+='<div style="text-align:center;margin-top:1.5rem"><button onclick="shareResult()" style="background:none;border:none;color:#bbb;font-size:13px;cursor:pointer;font-family:inherit">分享给朋友 →</button></div>';
    app.innerHTML=html;return;
  }
  if(step===Q.length+3){
    var t2=T[resultKey];
    var html='<div style="display:flex;align-items:center;gap:10px;margin-bottom:1.75rem">';
    html+='<div style="width:4px;height:28px;background:'+t2.color+';border-radius:2px;flex-shrink:0"></div>';
    html+='<div style="font-size:20px;font-weight:600;color:#1a1a1a">'+t2.name+' · 深度报告</div></div>';
    if(loading){
      html+='<div style="text-align:center;padding:3rem 0">';
      html+='<div class="dots"><div class="dot"></div><div class="dot"></div><div class="dot"></div></div>';
      html+='<div style="font-size:14px;color:#888;margin-top:1.25rem">AI正在生成你的专属报告…</div></div>';
    }else{
      html+='<div class="report-body">'+reportText+'</div>';
      html+='<hr style="border:none;border-top:0.5px solid #eee;margin:1.5rem 0">';
      html+='<button class="cta-btn" onclick="shareResult()">分享给朋友看看</button>';
      html+='<button class="sec-btn" onclick="reset()">重新测试</button>';
    }
    app.innerHTML=html;return;
  }
}
function pick(type){answers.push(type);step++;render()}
function reset(){step=0;answers=[];resultKey=null;reportText='';loading=false;render()}
function unlockReport(){
  step=Q.length+3;loading=true;render();
  var t=T[resultKey];
  fetch("https://api.anthropic.com/v1/messages",{
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body:JSON.stringify({model:"claude-sonnet-4-20250514",max_tokens:800,messages:[{role:"user",content:"你是温暖专业的心理咨询师。为依恋类型「"+t.name+"」的用户写深度报告，温暖不评判。严格按格式：\n\n【核心心理模式】\n2-3句。\n\n【你的关系优势】\n· 优势一\n· 优势二\n· 优势三\n\n【成长的方向】\n· 建议一\n· 建议二\n· 建议三\n\n【给你的话】\n2-3句温暖的话。\n\n直接输出。"}]})
  }).then(function(r){return r.json()}).then(function(d){
    reportText=d.content.map(function(c){return c.text||''}).join('\n').trim();
    loading=false;render();
  }).catch(function(){
    reportText="【核心心理模式】\n作为"+t.name+"，你在亲密关系中有着细腻真实的内心世界。你对情感有着深刻的感知，这种感知既是你理解他人的能力，也塑造了你独特的关系模式。学会读懂自己，是改变关系质量最重要的一步。\n\n【你的关系优势】\n· 情感感知细腻，能深刻理解伴侣的内心状态\n· 对关系认真投入，真正在乎彼此的连接\n· 自我觉察能力强，有意愿和能力持续成长\n\n【成长的方向】\n· 当情绪涌来时，先暂停5秒，再决定是否行动\n· 练习直接说出我感到……而不是绕弯子表达\n· 每天花5分钟记录自己的情绪感受，培养内在稳定感\n\n【给你的话】\n你愿意认识自己，这本身就是一种勇气。所有的关系模式都是可以改变的，而改变始于你此刻做出的这个选择。你值得被深爱，也完全有能力给予和接受健康的爱。";
    loading=false;render();
  });
}
function shareResult(){
  var t=T[resultKey];
  var url=window.location.href;
  var text="我刚做了依恋类型测评，结果是「"+t.name+"」——"+t.tagline+"。AI给了我一份超准的分析，来测测你的？ "+url;
  if(navigator.share){navigator.share({title:'灵镜',text:text,url:url}).catch(function(){})}
  else if(navigator.clipboard){navigator.clipboard.writeText(text).then(function(){alert('已复制，去分享吧！')})}
  else{alert('链接：'+url)}
}
render();
</script>
</body>
</html>
