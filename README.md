<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<title>荷氏集团第三期匿名问卷</title>

<style>
body{
    margin:0;
    font-family: Arial;
    background:#0f0f14;
    color:#fff;
}

.container{
    max-width:900px;
    margin:0 auto;
    padding:20px;
}

h1{
    text-align:center;
    color:#ff4fd8;
}

.block{
    background:#1b1b24;
    padding:15px;
    margin:12px 0;
    border-radius:12px;
    white-space:pre-wrap;
}

.title{
    color:#7cc7ff;
    font-weight:bold;
    margin-bottom:8px;
}

label{
    display:block;
    margin:4px 0;
    font-size:14px;
}

input[type="text"], textarea, select{
    width:100%;
    padding:8px;
    margin-top:6px;
    border-radius:8px;
    border:none;
    background:#111;
    color:#fff;
}

button{
    padding:10px 16px;
    margin:5px;
    border:none;
    border-radius:10px;
    cursor:pointer;
    background:linear-gradient(90deg,#ff4fd8,#7cc7ff);
    color:#fff;
}

hr{border:0;border-top:1px solid #333;margin:20px 0;}

.small{font-size:12px;color:#aaa;}
.card{background:#1b1b24;margin:10px 0;padding:10px;border-radius:10px;}
</style>
</head>

<body>

<div class="container">

<h1>🎵 荷氏集团第三期匿名问卷</h1>

<div style="text-align:center">
<button onclick="showForm()">填写问卷</button>
<button onclick="showAdmin()">后台查看</button>
<button onclick="exportData()">导出数据</button>
</div>

<!-- ================= 表单 ================= -->
<div id="formView">

<div class="block">
🎵「荷氏集团第三期合照」活动招募&匿名问卷

活动前言：
因为音乐相遇，因为歌声相识。
这一期，我们把每个人都变成故事里的角色。

🐾 动物形象
🎼 音乐元素
⚖️ 阵营归属

（无对错、无优劣、主打主观共鸣）
</div>

<div class="block">
<div class="title">群昵称（不要乱写）</div>
<input type="text" id="name">
</div>

<!-- 音乐 -->
<div class="block">
<div class="title">① 最喜欢的音乐类型（可多选）</div>
<label><input type="checkbox" name="music" value="流行 Pop"> 流行 Pop</label>
<label><input type="checkbox" name="music" value="摇滚 Rock"> 摇滚 Rock</label>
<label><input type="checkbox" name="music" value="民谣 Folk"> 民谣 Folk</label>
<label><input type="checkbox" name="music" value="古典 Classical"> 古典 Classical</label>
<label><input type="checkbox" name="music" value="爵士 Jazz"> 爵士 Jazz</label>
<label><input type="checkbox" name="music" value="电音 EDM"> 电音 EDM</label>
<label><input type="checkbox" name="music" value="R&B"> R&B</label>
<label><input type="checkbox" name="music" value="国风/古风"> 国风/古风</label>
<label><input type="checkbox" name="music" value="动漫歌曲"> 动漫歌曲</label>
<label><input type="checkbox" name="music" value="K-Pop"> K-Pop</label>
<label>其他：<input type="text" id="music_other"></label>
</div>

<!-- 唱歌 -->
<div class="block">
<div class="title">② 平时最喜欢唱的类型（可多选）</div>
<label><input type="checkbox" name="sing" value="抒情慢歌"> 抒情慢歌</label>
<label><input type="checkbox" name="sing" value="热血"> 高燃热血</label>
<label><input type="checkbox" name="sing" value="情歌"> 情歌对唱</label>
<label><input type="checkbox" name="sing" value="伤感"> 伤感歌曲</label>
<label><input type="checkbox" name="sing" value="甜歌"> 可爱甜歌</label>
<label><input type="checkbox" name="sing" value="古风"> 古风歌曲</label>
<label><input type="checkbox" name="sing" value="摇滚"> 摇滚歌曲</label>
<label><input type="checkbox" name="sing" value="动漫"> 动漫歌曲</label>
<label><input type="checkbox" name="sing" value="英文"> 英文歌曲</label>
<label><input type="checkbox" name="sing" value="粤语"> 粤语歌曲</label>
<label><input type="checkbox" name="sing" value="全能"> 什么都唱</label>
</div>

<!-- 性格 -->
<div class="block">
<div class="title">③ 个人气质标签（可多选）</div>

<label><input type="checkbox" name="tag" value="人来疯"> 人来疯</label>
<label><input type="checkbox" name="tag" value="潜水"> 潜水</label>
<label><input type="checkbox" name="tag" value="气氛组"> 气氛组</label>
<label><input type="checkbox" name="tag" value="社恐"> 社恐</label>
<label><input type="checkbox" name="tag" value="高冷"> 高冷</label>
<label><input type="checkbox" name="tag" value="反差"> 反差</label>
<label><input type="checkbox" name="tag" value="emo"> emo</label>
<label><input type="checkbox" name="tag" value="脑洞"> 脑洞</label>
<label><input type="checkbox" name="tag" value="摆烂"> 摆烂</label>
<label><input type="checkbox" name="tag" value="大佬"> 大佬</label>
<label><input type="checkbox" name="tag" value="戏精"> 戏精</label>
<label><input type="checkbox" name="tag" value="守护"> 守护</label>
<label><input type="checkbox" name="tag" value="自由"> 自由</label>
<label><input type="checkbox" name="tag" value="中二"> 中二</label>
<label><input type="checkbox" name="tag" value="猫系"> 猫系</label>
<label><input type="checkbox" name="tag" value="犬系"> 犬系</label>
<label><input type="checkbox" name="tag" value="树懒"> 树懒</label>
<label><input type="checkbox" name="tag" value="电量随机"> 电量随机</label>
<label><input type="checkbox" name="tag" value="吃瓜"> 吃瓜</label>
<label><input type="checkbox" name="tag" value="无法定义"> 无法定义</label>

</div>

<!-- MBTI -->
<div class="block">
<div class="title">④ MBTI</div>
<select id="mbti">
<option>INTJ</option><option>INTP</option><option>ENTP</option><option>ENFP</option>
<option>INFJ</option><option>INFP</option><option>ESTP</option><option>ESFP</option>
<option>ISTJ</option><option>ISFJ</option><option>ESTJ</option><option>ESFJ</option>
<option>ISTP</option><option>ISFP</option><option>不确定</option>
</select>
</div>

<!-- 动物 -->
<div class="block">
<div class="title">⑤ 想成为的动物</div>
<input type="text" id="animal">
</div>

<!-- 颜色 -->
<div class="block">
<div class="title">⑥ 喜欢的颜色</div>
<label><input type="checkbox" name="color" value="黑"> 黑</label>
<label><input type="checkbox" name="color" value="白"> 白</label>
<label><input type="checkbox" name="color" value="红"> 红</label>
<label><input type="checkbox" name="color" value="蓝"> 蓝</label>
<label><input type="checkbox" name="color" value="绿"> 绿</label>
<label><input type="checkbox" name="color" value="紫"> 紫</label>
<label><input type="checkbox" name="color" value="金"> 金</label>
<label><input type="checkbox" name="color" value="银"> 银</label>
<label><input type="checkbox" name="color" value="粉"> 粉</label>
<label><input type="checkbox" name="color" value="黄"> 黄</label>
<label><input type="checkbox" name="color" value="彩虹"> 彩虹</label>
</div>

<!-- 第一印象 -->
<div class="block">
<div class="title">⑦ 希望别人第一眼觉得你是</div>
<label><input type="checkbox" name="role" value="主唱"> 主唱</label>
<label><input type="checkbox" name="role" value="指挥"> 指挥</label>
<label><input type="checkbox" name="role" value="旅人"> 旅人</label>
<label><input type="checkbox" name="role" value="独奏"> 独奏</label>
<label><input type="checkbox" name="role" value="BOSS"> BOSS</label>
<label><input type="checkbox" name="role" value="气氛"> 气氛</label>
<label><input type="checkbox" name="role" value="治愈"> 治愈</label>
<label><input type="checkbox" name="role" value="摇滚"> 摇滚</label>
<label><input type="checkbox" name="role" value="月光"> 月光</label>
<label><input type="checkbox" name="role" value="孤狼"> 孤狼</label>
<label><input type="checkbox" name="role" value="吉祥物"> 吉祥物</label>
<label><input type="checkbox" name="role" value="整活"> 整活</label>
<label><input type="checkbox" name="role" value="反差"> 反差</label>
</div>

<!-- 一句话 -->
<div class="block">
<div class="title">⑧ 一句话形容自己（不公开）</div>
<textarea id="quote"></textarea>
</div>

<div style="text-align:center">
<button onclick="submit()">提交问卷</button>
</div>

</div>

<!-- ================= 后台 ================= -->
<div id="adminView" style="display:none;"></div>

</div>

<script>

function getData(){
    return JSON.parse(localStorage.getItem("survey") || "[]");
}

function saveData(d){
    localStorage.setItem("survey", JSON.stringify(d));
}

function genId(d){
    return "HS-" + String(d.length+1).padStart(4,"0");
}

function collect(name){
    return [...document.querySelectorAll(`input[name="${name}"]:checked`)]
    .map(i=>i.value);
}

function submit(){

    let data = getData();

    const item = {
        id: genId(data),
        time: new Date().toLocaleString(),
        name: document.getElementById("name").value,
        music: collect("music"),
        sing: collect("sing"),
        tag: collect("tag"),
        color: collect("color"),
        role: collect("role"),
        mbti: document.getElementById("mbti").value,
        animal: document.getElementById("animal").value,
        quote: document.getElementById("quote").value
    };

    data.push(item);
    saveData(data);

    alert("提交成功：" + item.id);
}

function showAdmin(){
    let data = getData();

    document.getElementById("adminView").innerHTML =
    `<h2>📊 后台数据</h2>
    <button onclick="clearData()">清空</button>
    ` + data.map(d=>`
        <div class="card">
        <b>${d.id}</b><br>
        ${d.name}<br>
        ${d.mbti}<br>
        ${d.role?.join(",")}<br>
        ${d.time}
        </div>
    `).join("");

    document.getElementById("formView").style.display="none";
    document.getElementById("adminView").style.display="block";
}

function showForm(){
    location.reload();
}

function clearData(){
    localStorage.removeItem("survey");
    location.reload();
}

function exportData(){
    let data = getData();
    let blob = new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
    let a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = "survey.json";
    a.click();
}

</script>

</body>
</html># survey-system
