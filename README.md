

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nova AI Chatbot</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}

body{
font-family:Arial,sans-serif;
background:#f1edff;
height:100vh;
display:flex;
flex-direction:column;
}

header{
background:linear-gradient(120deg,#5635d9,#a15be8);
color:white;
padding:20px 30px;
display:flex;
justify-content:space-between;
align-items:center;
}

header h2{font-size:25px}

.container{
flex:1;
padding:20px;
display:flex;
justify-content:center;
min-height:0;
}

.chatbox{
width:100%;
max-width:1100px;
background:white;
border-radius:18px;
display:flex;
flex-direction:column;
overflow:hidden;
box-shadow:0 5px 25px #0002;
}

.chat-header{
padding:20px;
background:#faf8ff;
border-bottom:1px solid #eee;
}

.chat-header h3{color:#7045dc}
.chat-header p{color:#888;margin-top:6px}

.messages{
flex:1;
padding:25px;
overflow-y:auto;
display:flex;
flex-direction:column;
gap:15px;
}

.welcome{
margin:auto;
text-align:center;
color:#777;
line-height:1.8;
}

.welcome h1{
color:#7045dc;
margin:15px 0;
}

.message{
max-width:80%;
padding:14px 18px;
border-radius:14px;
line-height:1.6;
white-space:pre-wrap;
overflow-wrap:anywhere;
}

.user{
align-self:flex-end;
background:#7045dc;
color:white;
}

.bot{
align-self:flex-start;
background:#f1edff;
color:#222;
}

.input-area{
display:flex;
gap:10px;
padding:18px;
border-top:1px solid #eee;
}

.input-area input{
flex:1;
min-width:0;
padding:15px;
border:1px solid #ddd;
border-radius:10px;
outline:none;
font-size:15px;
}

button{
border:none;
padding:0 22px;
border-radius:10px;
cursor:pointer;
}

.send{background:#7045dc;color:white;font-size:20px}
.clear{background:white;border:1px solid #7045dc;color:#7045dc}

footer{
text-align:center;
padding:10px;
color:#999;
font-size:12px;
}

@media(max-width:600px){
.container{padding:8px}
.messages{padding:15px}
.message{max-width:90%}
.input-area{padding:10px;gap:6px}
button{padding:0 13px}
}
</style>
</head>

<body>

<header>
<h2>🤖 Nova AI Assistant</h2>
<span>● Online</span>
</header>

<div class="container">
<div class="chatbox">

<div class="chat-header">
<h3>Nova AI Chatbot</h3>
<p>Your friendly smart assistant</p>
</div>

<div class="messages" id="messages">

<div class="welcome" id="welcome">
<div style="font-size:55px">✨</div>
<h1>Hello! Welcome to Nova AI</h1>
<p>Ask me anything! I'm ready to help you.</p>
</div>

</div>

<div class="input-area">
<input id="question" placeholder="Ask your question..."
onkeydown="if(event.key==='Enter')sendMessage()">

<button class="send" onclick="sendMessage()">➤</button>
<button class="clear" onclick="clearChat()">Clear</button>
</div>

<footer>Nova AI Assistant | JavaScript Chatbot</footer>

</div>
</div>

<script>

const knowledge = [

{
keywords:["hello","hi","hey","hai"],
answer:"Hello! 😊 Welcome to Nova AI. How can I help you today?"
},

{
keywords:["your name","who are you","name"],
answer:"I'm Nova AI, your friendly virtual chatbot assistant! 🤖"
},

{
keywords:["how are you","epdi iruka"],
answer:"I'm doing great! 😊 Thanks for asking. How are you?"
},

{
keywords:["html"],
answer:"HTML stands for HyperText Markup Language. It is used to create the structure of web pages."
},

{
keywords:["css"],
answer:"CSS stands for Cascading Style Sheets. It is used to design websites with colors, layouts, fonts and animations."
},

{
keywords:["javascript","js"],
answer:"JavaScript is a programming language used to make websites interactive and dynamic."
},

{
keywords:["python"],
answer:"Python is a popular programming language used in AI, machine learning, automation and web development."
},

{
keywords:["ai","artificial intelligence"],
answer:"Artificial Intelligence (AI) is technology that enables computers to perform tasks such as understanding language, recognizing images and solving problems."
},

{
keywords:["computer"],
answer:"A computer is an electronic device that processes data and performs tasks based on instructions."
},

{
keywords:["internet"],
answer:"The Internet is a worldwide network that connects computers and allows people to share information."
},

{
keywords:["india"],
answer:"India is a country in South Asia. Its capital is New Delhi. 🇮🇳"
},

{
keywords:["tamil nadu"],
answer:"Tamil Nadu is a state in southern India. Its capital is Chennai."
},

{
keywords:["college"],
answer:"College is an educational institution where students study higher education and develop professional skills."
},

{
keywords:["thank you","thanks"],
answer:"You're welcome! ❤️ Happy to help you."
},

{
keywords:["bye","goodbye"],
answer:"Goodbye! 👋 Have a wonderful day!"
},

{
keywords:["time"],
answer:"Your current time is " + new Date().toLocaleTimeString()
},

{
keywords:["date","today"],
answer:"Today's date is " + new Date().toLocaleDateString()
},

{
keywords:["joke"],
answer:"Why did the computer go to the doctor? Because it had a virus! 😂"
},

{
keywords:["help"],
answer:"Sure! I can answer questions about HTML, CSS, JavaScript, Python, AI, computers and general topics."
}

];

function getAnswer(question){

let q=question.toLowerCase().trim();

for(let item of knowledge){

for(let keyword of item.keywords){

if(q.includes(keyword)){
return item.answer;
}

}

}

return "Sorry! I don't have an answer for this question in my offline knowledge. 😔 Please try asking about HTML, CSS, JavaScript, Python, AI or computers.";
}

function addMessage(text,type){

const messages=document.getElementById("messages");

const welcome=document.getElementById("welcome");

if(welcome)welcome.remove();

const div=document.createElement("div");

div.className="message "+type;

div.textContent=text;

messages.appendChild(div);

messages.scrollTop=messages.scrollHeight;

}

function sendMessage(){

const input=document.getElementById("question");

const question=input.value.trim();

if(question==="")return;

addMessage(question,"user");

input.value="";

setTimeout(()=>{

const answer=getAnswer(question);

addMessage(answer,"bot");

},400);

}

function clearChat(){

document.getElementById("messages").innerHTML=`
<div class="welcome" id="welcome">
<div style="font-size:55px">✨</div>
<h1>Hello! Welcome to Nova AI</h1>
<p>Ask me anything! I'm ready to help you.</p>
</div>
`;

}

</script>

</body>
</html>
