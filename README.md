# Skipass 2026-2027 – Radar QN

Mappa interattiva del prezzo del giornaliero per adulti in alta stagione: https://cosimofire.github.io/skipass-2026/mappa/

Fonte: [Altroconsumo](https://www.altroconsumo.it/vita-privata-famiglia/viaggi-tempo-libero/news/prezzi-skipass-stagione-2026-2027), prezzi rilevati il 4 novembre 2026.

## Note sui dati (`data/skipass.csv`)

- Solo località italiane (32 nella tabella; l'articolo ne dichiara 33).
- Adamello: la fonte indica +25%, i due prezzi danno +2,9%; la mappa usa il valore calcolato.
- Valle Silver non è in mappa: località non identificata.
- Coordinate inserite a mano e approssimative; i cerchi vicini sono scostati.
- Confini: openpolis (regioni italiane) e Natural Earth.

## Snippet

```html
<iframe src="https://cosimofire.github.io/skipass-2026/mappa/" width="100%" height="900" frameborder="0" scrolling="no" title="Prezzi degli skipass giornalieri in Italia, stagione 2026-2027"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://cosimofire.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```
