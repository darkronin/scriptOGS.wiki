Welcome to the scriptOGS wiki!
look into:
https://codepen.io/redouglas/pen/gobsm

```
javascript:(function(){
var f = document.getElementsByClassName('f16');
var histoflag = [], histoflagtitle = [];
var histoflagi = [], j = 0;
for(var i = 0; i<f.length;i++){
j = histoflagtitle.indexOf( f[i].title );
if( j == -1 ){ histoflagtitle.push( f[i].title); histoflag.push(1); histoflagi.push(i);
} else { histoflag[j]++;}}
alert(histoflagtitle);console.log(histoflagtitle);console.log(histoflag);console.log(histoflagi);

function givedonut(){var mt = document.getElementsByClassName('ChatChannelList')[0];gg = Object.assign(document.createElement('div'));gg.style.position='fixed';gg.style.zIndex ='1';
gg.style.left = '250px';gg.style.top = '150px';gg.style.width = '500px';gg.style.height = '100px';gg.style.background='white';hh  = Object.assign(document.createElement('div'));
/* build innerHTML */ for(var i = 0; i<histoflag.length;i++){
hh=f[histoflagi[i]]; /*.parentElement.cloneNode();console.log(hh);*/
if(hh != undefined) { gg.appendChild(hh); gg.appendChild(document.createElement('br')); }
}
// hh.innerHTML+='</DIV>';
//hh = f[5];

// hh.onclick=function(ev){mt.removeChild(gg);};//gg.appendChild(hh);
//hh = f[6]; gg.appendChild(hh);
mt.appendChild(gg);}
givedonut();
})();
```
