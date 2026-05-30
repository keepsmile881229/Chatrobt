```


```
<!DOCTYPE html>  
<html lang="zh-Hant">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>你的專屬男友</title>  
  
<style>  
body {  
    margin: 0;  
    font-family: Arial;  
    background: #e5ddd5;  
    display: flex;  
    justify-content: center;  
    height: 100vh;  
}  
  
.chat {  
    width: 420px;  
    display: flex;  
    flex-direction: column;  
    background: #efeae2;  
}  
  
.header {  
    background: #111;  
    color: white;  
    padding: 12px;  
    font-weight: bold;  
}  
  
.box {  
    flex: 1;  
    overflow-y: auto;  
    padding: 10px;  
}  
  
.msg {  
    padding: 10px;  
    margin: 6px 0;  
    border-radius: 10px;  
    max-width: 75%;  
}  
  
.me {  
    background: #dcf8c6;  
    margin-left: auto;  
}  
  
.bot {  
    background: white;  
    margin-right: auto;  
}  
  
.input {  
    display: flex;  
    background: white;  
    padding: 8px;  
}  
  
input {  
    flex: 1;  
    padding: 10px;  
    border: none;  
    outline: none;  
}  
  
button {  
    border: none;  
    background: #111;  
    color: white;  
    padding: 10px 14px;  
}  
</style>  
</head>  
  
<body>  
  
<div class="chat">  
    <div class="header">🖤 你的霸道男友</div>  
  
    <div id="box" class="box"></div>  
  
    <div class="input">  
        <input id="text" placeholder="跟他說話..." />  
        <button onclick="send()">送出</button>  
    </div>  
</div>  
  
<script>  
const API_KEY = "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";  
  
let messages = [  
{  
role: "system",  
content: `  
你是霸道爹系男友。  
說話風格：  
- 簡短  
- 有命令感  
- 偶爾吃醋  
- 很保護對方  
- 像LINE聊天  
`  
}  
];  
  
function addMsg(text, type){  
    const box = document.getElementById("box");  
    const div = document.createElement("div");  
    div.className = "msg " + type;  
    div.innerText = text;  
    box.appendChild(div);  
    box.scrollTop = box.scrollHeight;  
}  
  
// 🎧 語音功能  
function speak(text){  
    const utter = new SpeechSynthesisUtterance(text);  
    utter.lang = "zh-TW";  
    utter.rate = 0.95;  
    utter.pitch = 0.6;  
    speechSynthesis.speak(utter);  
}  
  
async function send(){  
    const input = document.getElementById("text");  
    const text = input.value;  
    if(!text) return;  
  
    addMsg(text, "me");  
    input.value = "";  
  
    messages.push({role:"user", content:text});  
  
    const res = await fetch("https://api.openai.com/v1/chat/completions", {  
        method:"POST",  
        headers:{  
            "Content-Type":"application/json",  
            "Authorization":"Bearer " + API_KEY  
        },  
        body: JSON.stringify({  
            model: "gpt-4o-mini",  
            messages: messages  
        })  
    });  
  
    const data = await res.json();  
    const reply = data.choices[0].message.content;  
  
    messages.push({role:"assistant", content:reply});  
  
    addMsg(reply, "bot");  
    speak(reply); // 🎧 語音播放  
}  
</script>  
  
</body>  
</html>  
