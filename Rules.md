* **Don't rename this page as it's used by the script's rule installer!**
* To install a rule you can click the code in the second column, assuming MPIV script is active on this page
* To add/edit a rule here directly you need to be a collaborator so if you're not just post your changes for the rules in [Discussions](https://github.com/tophf/mpiv/discussions/categories/mpiv-host-rules).

Name | Rule
--------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
0xxx | `{"d":"0xxx","r":"0img\\.net/\\?v=","s":"/\\?v=/images//"}`
10pix | `{"r":"10pix\\.ru/view.*","q":"#image"}`
22pixx.xyz (rarbg.to screenshots imagehost) | `{"r":"22pixx\\.xyz/[a-z-]+/([0-9a-z/]+.jpe?g).html","s":"https://www.22pixx.xyz/o/$1"}`
500px | `{"d":"500px.com","u":"//500px.com/photo/","s":"for(var i=0,n=node,v;i++<5&&n;n=n.parentNode)for(v of Object.values(n))if((v=v?.children?.props?.photo?.images?.[0]?.url)) return v"}`
8muses (old template) | `{"r":"(www\\.8muses\\.com/_data/.+)cu_e[0-9x]+(.+)","s":"http://$1me$2"}`
addons.mozilla.org (icons/thumbnails in list, gallery mode) | `{"d":"addons.mozilla.org","e":".addon .summary img, .addon .info h3 img, .addon .icon img","g":{"entry":"#preview.slider li","image":"a"},"s":"for(var a=node; a && (a.tagName!='A'); a=a.parentNode){}; return a ? a.href : false"}`
addons.mozilla.org (screenshot) | `{"d":"addons.mozilla.org","r":"(.*/previews/)\\w+([^?]+)","s":"$1original$2"}`
AdultDDL | `{"d":"adultddl","r":"secure\\.adultddl\\.ws/\\?l=","follow":true}`
Afisha | `{"r":"afisha\\.ru/.*/photo","q":"#ctl00_CenterPlaceHolder_ucPhotoPageContent_imgBigPhoto"}`
Aha! | `{"d":"ideas.aha.io","r":"//.+?/attachments/","s":"var item=node.closest('.attachment'); return item.closest('.attachments').querySelector('.item[class*=\"' + item.dataset.attachmentId + '\"] img').src"}`
AliExpress (mini thumbnails) | `{"d":"aliexpress.com","e":".osp a.item-img","q":"return (e=doc.querySelector('#img img'))?e.src.replace(/(\\.jpg)_.+?\\.jpg.*/,'$1'):false"}`
AliExpress (thumbnails | `{"d":"aliexpress.com","r":"(.+?\\.jpg)_.+?\\.jpg.*","s":"$1"}`
All Poster | `{"r":"all-poster\\.ru","q":"img"}`
Alpha Coders (Wall) | `{"d":"wall.alphacoders.com","r":"(//images.+?/)thumb-\\d+-(.+)","s":"p=node.closest('.thumb-container'); return !p ? m[1]+m[2] : p.innerHTML.replace(/^[\\s\\S]*data-href.*?(\\/\\/.+?\\/download\\/.*?)\"[\\s\\S]*/, '$1')"}`
Amazon link | `{"d":".amazon.", "e":"a[href]", "r":"amazon\\.(?:com\|de\|fr\|it\|ca\|co\\.uk\|com\\.mx\|co\\.jp\|sg\|ae\|br\|com\\.au\|nl\|in\|sa\|tr\|se\|pl)/(\\S+/)?(dp\|gp)/[^?#]+", "g":"let _=text.match(/'colorImages': { 'initial': (\\[.+\\])},\\n/);if(_){_=JSON.parse(_[1]).map(u=>u.hiRes\|\|u.large)}else{_=doc.querySelector(\"[role='main'] img[src*='media-amazon']\")\|\|node.querySelector('img');if(!_)return '';_=[_.src]}_=_.map(u=>({url:u.replace(/(.+\\/[^/.]+)\\.[^/]+(\\.\\w+)$/,'$1$2')}));_.title=doc.title;return _"}`
Amazon reviews carousel | `{"d": ".amazon.", "e": ".a-carousel-card img+div","html":true,"r":".", "s": "gallery", "g":"var _=[...doc.querySelectorAll('.a-carousel-card [data-url]')].map(e=>({url:e.dataset.url}));_.index=node.closest('[data-url]').dataset.url;return _"}`
Amazon thumbnail | `{"d":".amazon.", "e":"img[src]", "r":"((?:(?:images\\.\|(?:images-[a-z]{2}\\.ssl-\|(?![gz]-)[^.?]+\\.)images-)amazon\|ia\\.media-imdb\|m\\.media-amazon)\\.com/images/[^/]/[^.]+(?:(?!\\.[A-Za-z]{3,4}$)\\.[^A-Z_.]+)*)(?:$\|(?!_(?:CB\|V)\\d{4,}_\\.)[^?]*(\\.\\w+).*)", "s":"let _=node.closest(\"a:is([href*='/dp/'],[href*='/gp/'])\");if(_)return _.href.split('?')[0];delete rule.g;return 'https://'+m[1]+m[2];", "g":"let _=text.match(/'colorImages': { 'initial': (\\[.+\\])},\\n/);if(_){_=JSON.parse(_[1]).map(u=>u.hiRes\|\|u.large)}else{_=doc.querySelector(\"[role='main'] img[src*='media-amazon']\")\|\|node;_=[_.src]}_=_.map(u=>({url:u.replace(/(.+\\/[^/.]+)\\.[^/]+(\\.\\w+)$/,'$1$2')}));_.title=doc.title;return _"}`
AndroidPIT avatars | `{"r":"fs(\\d+)\\.androidpit\\.info/user/(x\\d+)/(\\d+)-65x70(.+)","s":"http://fs$1.androidpit.info/user/$2/$3-130x140$4"}`
AndroidTapp | `{"r":"http:\\/\\/www.androidtapp.com\\/wp-content\\/uploads\\/(\\d{4}\\/\\d{2}\\/.+)-120x200\\.(png\|jpg)","s":"http://www.androidtapp.com/wp-content/uploads/$1.$2"}`
AniList.co | `{"d": "anilist.co", "e": "a.cover,a.avatar,a.user,a.name,a.media,a.character,a.favourite,div.avatar,div.image,a.image,.episode,.review-card,.cover-link", "s": "var url = node.querySelector('img')?.src \|\| node.getAttribute('data-src') \|\| node.style.backgroundImage.split('\"')[1] \|\| node.querySelector('div.banner')?.getAttribute('data-src') \|\| node.parentElement.getAttribute('data-src'); return [url?.replace(/\\/(avatar\|cover)\\/[^\\/]*/i,'/$1/large'), url]"}`
archdaily | `{"d":"archdaily.com","e":"a,img,.nr-image","html":true,"r":"(//images\\.adsttc\\.com/media/images/.+?/)(newsletter\|slideshow\|thumb_jpg\|small_jpg\|medium_jpg\|large_jpg)(/.+?)(\\.\\w+)","s":["$1original$3$4","$1large_jpg$3$4"]}`
archive.moe (redirects) | `{"r":"archive.moe/[a-z0-9]+/redirect/","q":"return text.match(/url=([^\"]+)/)[1];"}`
ArtStation | `{"d": "artstation.com", "r": "artwork/([^/]+)$", "s": "projects/$1.json", "g": "var j=JSON.parse(text);g=j.assets.map(i=>({url:i.image_url,desc:i.title})); g.title=j.title + j.tags.map(t=>' #'+t).join(''); return g"}`
Avito | `{"d": "avito.ru", "e": "li[class^=\"photo-slider-list-item-\"],img[class^=\"photo-slider-image\"],div[class^=\"photo-slider-item\"]", "g": "var g = [...doc.querySelectorAll('.gallery-extended-imgs-wrapper > div')].map(_=>({url:_.getAttribute('data-url')})); g.index = Array.prototype.indexOf.call(node.parentNode.children, node); return g", "s": "return node.closest('a').href"}`
Baidu Tieba | `{"r":"(hiphotos\|imgsrc)\\.baidu\\.com/(.+?)/.+?([0-9a-f]{40})","s":"http://$1.baidu.com/$2/pic/item/$3.jpg"}`
BakaBT | `{"d":"bakabt.me","r":"(bakashots\\.me/[^/.]+)","s":"https://$1"}`
Bandcamp | `{"d":"bandcamp.com","r":"bcbits\\.com/img/.+?_(\\d{1,2})","s":"/_(\\d{1,2})/_10/","c":"return node.alt.replace(' thumbnail','')","css":".tooltip, .collected-by .deets .pic > .tooltip {visibility:hidden;opacity:0}"}`
BAYIMG | `{"r":"bayimg.com/\\w+$","q":"#mainImage"}`
Behance (project thumbnail in Activity/Discover, gallery mode) | `{"d":"behance.net","e":".cover-img-link","r":"/gallery/\\d+/.+","g":"g=[]; if(m=text.match(/<meta property=\"og:title\" content=\"(.+?)\\s*\"/)) g.title=m[1]; if(m=text.match(/#primary-project-content[^}]+?background-image:.+?(https.+?)[')]/)) g.push({url:m[1]}); r=/<img[^>]+?src=\"(https:..m\\d+\\.behance.+?\\/modules\\/\\d+\\/).+?(\\/.+?)[\"?]/g; while(m=r.exec(text)) g.push({url:[m[1]+'orig'+m[2],m[1]+'hd'+m[2],m[1]+'disp'+m[2]]}); return g"}`
Behance (single images) | `{"d":"behance.net","r":"(m\\d+.+?modules/\\d+/).+?(/.+?)(\\?\|$)","s":["http://$1orig$2","http://$1hd$2","http://$1disp$2"]}`
bharatstudent.com | `{"r":"bharatstudent\\.com","s":"/thumb/normal/"}`
Bing Images | `{"d":"bing.com","e":"a[m*='murl']","r":"murl&quot;:&quot;(.+?)&quot;","s":"$1","html":true}`
Blu-ray.com | `{"d":"blu-ray.com","r":"(//images.+?/\\d+_\\d+)(\\.jpg)","s":["$1_1080p$2","$1_large$2"]}`
Booru.io | `{"d":"booru.io","r":"/p/(.*)","s":"var req = new XMLHttpRequest(); req.open('GET', '/api/entity/' + m[1], false); req.send(null); var data = JSON.parse(req.responseText); return 'https://booru.io/data/' + data.transforms[''];"}`
Bugzilla attachments | `{"d":"bugzilla.mozilla.org","r":"attachment.+?id=\\d+","s":"return 'https://bug' + new URLSearchParams(location.search).get('id') + '.bmoattachments.org/' + m[0]","rect":"td"}`
BustedCoverage/CoedMagazine/CollegeCandy/TheChive | `{"r":"([a-z]+.files.wordpress.com/[^\\?]+)\\?","s":"http://$1"}`
CairoZoom | `{"d":"cairozoom.com","e":"li > img + div","s":"return node.previousElementSibling.src.replace('/ThumbnailImages', '/Original(NoWaterMark)')"}`
Celebslam | `{"r":"(.+?celebuzz\\.com/.+?)(post\|gallery)_[a-z]+/(post\|gallery)_[a-z]+(.+)","s":"$1gallery_enlarged/gallery_enlarged$4"}`
Celebuzz/Egotastic/Idolator/SocialiteLife/Superficial/WWTDD | `{"r":"([a-z0-9\\.]+(celebuzz\|egotastic\|idolator\|socialitelife\|thesuperficial\|wwtdd)\\.com/wp-content/.+?)-(e[0-9]+-)?[0-9x]+\\.(jpe?g\|png\|gif)","s":"http://$1.$4"}`
CHIP News | `{"r":"chip\\.de\\/.+grossbild","q":"img[alt]"}`
Christian Forums | `{"d":"christianforums","e":"img[src*='avatars'], a.avatar > span","s":"var u = node.src \|\| node.style.backgroundImage.match(/[^()'\"]{10,}/)[0]; return u.replace(/avatars\\/.\\//, 'avatars/l/');"}`
Chrome Developer | `{"d":"developer.chrome.com","r":".+\\.(jpe?\|pn)g.+","s":"/\\?auto=format&w=\\d+//","css":"img {filter: blur(0) !important;}"}`
Chromium Bugtracker | `{"d":"bugs.chromium.org","r":"(attachment.+?)&thumb=1","s":"$1"}`
chronos.to | `{"r":"chronos\\.to/t/([0-9]+)/([0-9]+)/([a-z0-9]+)+","s":"http://i$1.chronos.to/i/$2/$3.jpg"}`
Cinespot | `{"r":"cinespot\\.net/gallery.+html","q":"#gsImageView img"}`
cl.ly | `{"r":"//cl\\.ly/[^/]+$","q":"meta[property='og:image']"}`
com! Magazin | `{"r":"com-magazin\\.de.+tx_cms_showpic","q":"img"}`
CoreIMG | `{"r":"coreimg\\.net/t/([0-9]+)/([0-9]+)/([a-z0-9]+)+","s":"http://i$1.coreimg.net/i/$2/$3.jpg"}`
crazyimg.com | `{"r":"(crazyimg\\.com\\/images\\/[^$]+.jpg).html","s":"http://$1","xhr":true}`
d3.ru | `{"d":"d3.ru","e":"img[data-src], a.b-preview_image","s":"return node.localName=='img' ? node.dataset.src : false"}`
Danbooru | `{"d":"donmai.us","r":"(https://cdn.+/)\\d+x\\d+(/.+\\.)(jpe?g)","s":["$1original$2$3","$1original$2png"]}`
Derpibooru | `{"r":"derpibooru\\.org/[0-9]+","q":"[title='View (no tags in filename)']"}`
Derpibooru comments and forums | `{"d":"derpibooru.org","s":"return node.parentNode.parentNode.parentNode.href;","q":"[title='View (no tags in filename)']"}`
Desan | `{"r":"desan\\.gixx\\.ru","q":"#imagen > a > img"}`
DeviantArt | `{"d":"deviantart.com","e":"[data-super-full-img] *, a img[src*='/th/']","s":"var el=node.closest('[data-super-full-img]'); if (el) return el.dataset.superFullImg; try { var meta=JSON.parse([].map.call(document.querySelectorAll('script:not([src])'), s=>s.textContent.split(/__pageload\\s*=/)[1]).filter(Boolean)[0]).metadata; for (var k in meta) if ((meta[k].sizing \|\| []).some(s=>s.src.includes(node.src))) return meta[k].src } catch(e) {}"}`
Direct Upload | `{"r":"directupload\\.net","q":".lupe"}`
Discogs | `{"r":"(s.pixogs.com\\/image\\/.-)([^\\-]+)-(.+-.+)","s":"http://$1$3"}`
Dofiga | `{"r":"dofiga\\.net /\\?image=[0-9]","q":"#image"}`
Douban | `{"r":"(img\\d+\\.douban\\.com/)(?:(view/)(?:photo\|movie_poster_cover)/(?!large)[^/]+\|(icon/u(?=\\d))\|[sm](?=pic/))(.*)","s":"return 'http://' + m[1] + (m[2] ? m[2] + 'photo/photo' : ((m[3]\|\|'') + 'l')) + m[4];"}`
Dreamstime | `{"d": "dreamstime.com", "e": {"a": "img"}, "s":"/^//"}`
DumpPix | `{"r":"(www\\.dumppix\\.com/images/\\w+)_thumb\\.jpg","s":"http://$1.jpg","html":true,"xhr":true}`
e621 | `{"r":"e621\\.net/post/show/","q":"div.content a[href*='/data/']"}`
EasyIMGHost | `{"r":"easyimghost\\.com\\/ImageHosting\\/","q":"img#img_obj"}`
Ebay images | `{"d":"ebay.com","r":"(i\\.ebayimg\\.com\\/)(thumbs\\/)?(images\\/.*s)-l[0-9]+(\\.[a-z]3,4})","s":"https://$1$3-l1600$4"}`
Ebay thumnails | `{"d":"ebay.com","e":"td.tdThumb>div>img","r":"(i\\.ebayimg\\.com\\/images\\/.*s)-l[0-9]+(\\.[a-z]{3,4})","s":["https://$1-l1600$2"]}`
e-hentai | `{"d":"e-hentai.org","r":"e-hentai.org\\/s","q":"#img"}`
Encyclopedia Damatica | `{"r":"(images\\.encyclopediadramatica\\.es/)thumb/([a-z0-9]+/[a-z0-9]+/.+?\\.(jpe?g\|gif\|png\|svg))","s":"http://$1$2"}`
ExtraImage | `{"r":"extraimage\\.net","q":"#image-viewer-container"}`
ExtraImago | `{"r":"extraimago\\.com/image/","q":"a.btn:nth-child(1)"}`
fansshare | `{"r":"www\\.fansshare\\.com","q":"#mainimage"}`
fastpic.ru | `{"e": "a[href*=fastpic][href*=view]", "q": ".image"}`
Feedly | `{"d":"feedly.com","e":".visual, #floatingBar img, #feedlyPageHeader img","s":"return node.classList.contains('visual') && (m=node.style.backgroundImage.match(/(http.+?)\"?\\)/)) ? m[1] : ''"}`
Fitbamob | `{"r":"fitbamob.com/(b\|r/[a-z]+)/([0-9a-z]+)","s":"http://fitbamob.com/api/1.1/video/$2/?mode=embed&format=json","q":"return JSON.parse(text).webm_url"}`
forum.scanlover.com (attachments) | `{"r":"forum\\.scanlover\\.com/attachmentshow\\.php\\?attachmentid=\\d+&d=\\d+","q":"img#photo"}`
Foto Pic | `{"r":"foto-pic\\.net","q":"img"}`
Foursquare | `{"d":"foursquare.com","e":"div.photoShadow, li.photo, img","s":"var url = node.src \|\| (node.tagName == 'DIV' ? node.parentNode.parentNode : node).querySelector('img').src; return url.replace(/[0-9]+x[0-9]+/, 'original');","distinct":true}`
Fox Pix | `{"r":"foxpix\\.org/viewer.php","q":".text_align_center > a > img"}`
FreeBunker | `{"r":"www\\.freebunker\\.com","q":"#img_obj","xhr":true}`
freeimagepic.com | `{"r":"(freeimagepic\\.com/)thumbs(/\\w+\\.\\w+)","s":"http://$1images$2"}`
Furaffinity | `{"d":"furaffinity.net", "e": "a[href^='/view/']", "q": "img#submissionImg"}`
Gamespot box | `{"r":"gamespot\\.com/pages/image_viewer/boxshot\\.php","q":".boxshot > img"}`
Gamespot screenshots | `{"r":"(http://image\\.gamespotcdn\\.net/.+)(gum\|embed\|thumb)(\\d+\\.jpg)","s":"$1screen$3","html":true}`
GearBest (product grid) | `{"d":"gearbest","e":".i_proImg > a, a.proImg_a","q":"return doc.querySelector('#js_jqzoom img').getAttribute('jqimg');"}`
Gelbooru | `{"d": "gelbooru.com","e": "a img","s": [ "/thumbnail/sample/g", "/(.*)thumbnails(.*)thumbnail_(.*)\\.(jpg\|png)/$1images$2$3.jpg/g", "/(.*)thumbnails(.*)thumbnail_(.*)\\.(jpg\|png)/$1images$2$3.jpeg/g", "/(.*)thumbnails(.*)thumbnail_(.*)\\.(jpg\|png)/$1images$2$3.png/g", "/(.*)/$1/i"]}`
gifporntube.com | `{"r":"gifporntube\\.com/gifs/\\d+\\.html","q":[".player [src*='.webm']",".player [src*='.mp4']"]}`
Gifyu | `{"r":"gifyu\\.com","s":"/\\.th//"}`
Github (avatars and pictures in issues, wiki, etc.) | `{"d":"github.com","r":"(avatars.+?&s=)\\d+\|(raw\\.github)(\\.com/.+?/img/.+)$\|/(github)(\\.com/.+?/)blob/([^/]+/.+?\\.(?:png\|jpg\|jpeg\|bmp\|gif\|cur\|ico))$","s":"return 'https://'+(m[1] ? m[1]+'460' : m[2] ? m[2]+'usercontent'+m[3] : 'raw.'+m[4]+'usercontent'+m[5]+m[6])"}`
Goodreads | `{"r":"{\"goodreads\":{\"img\":\"^(i(?:mages)?\\\\.gr-assets\\\\.com\\/(?:images\\/(?:[^/]+\\/){1,3})?(?:author\|book\|user)s\\/\\\\d+)[^/]+(\\/\\\\d+)[^?]*\\\\.\",\"to\":\"$1i$2.\"}}"}`
Google Mail (disable in attachment view) | `{"d":"mail.google.com","e":"div.aLF-aPX-aPk-aMh img","s":""}`
Google Play (App list icon: gallery of screenshots) | `{"d":"play.google.com","e":".card-click-target","html":true,"r":"href=\"(.+?)\"","s":"$1","g":"rx=/data-screenshot-item-index.*?><img [^>]*?src=\"(.+?)\"/g; g=[]; while(m=rx.exec(text)) g.push({url:m[1].replace(/=.*/,'=h900')}); return g"}`
Google Play (App page: screenshot) | `{"d":"play.google.com","r":"(https?://lh\\d+\\.(ggpht\|googleusercontent)\\.com/.+?)=.*","s":"$1=h900"}`
GossipCop | `{"r":"[a-z0-9]+\\.mediaite\\.com/gossipcop/uploads/","s":"return node.src.replace(/thumbs\\/thumbs_\|-[0-9]+x[0-9]+/, '');"}`
Gravatar | `{"r":"gravatar\\.com/.+?([a-z0-9]{32})","s":"http://gravatar.com/avatar/$1?s=200"}`
GreasyFork screenshots | `{"d": "greasyfork.org", "u": "//greasyfork.s3.", "e": "a"}`
Guys With iPhones | `{"r":"guyswithiphones\\.com/[0-9]+/[0-9]+/[0-9]{3,}/$","q":"#bigimg > img"}`
Gyazo | `{"r":"//(gyazo\\.com/\\w{32,})","q":".image","xhr":true}`
HD Wallpapers | `{"d":"hdwallpapers4you","r":"-[0-9]+/","q":"a[href*='/wallpaper/']","c":""}`
Heise Newsticker | `{"d":"heise.de","s":"if(node.hasAttribute('data-zoom-src')) return node.src.replace(/\\/imgs.+/, node.getAttribute('data-zoom-src'))"}`
HelloKisses | `{"r":"hellokisses\\.com/\\d+","q":"#indivPost-leftColumn img"}`
hentai-foundry | ``{"d":"hentai-foundry.com","r":"/pictures/user/(.*?)/(\\d+)/([^/]+)","s":"var u=`//pictures.hentai-foundry.com/${m[1][0].toLowerCase()}/${m[1]}/${m[2]}/${m[1]}-${m[2]}-${m[3]}.`; return [u+'jpg', u+'png', u+'gif']"}``
Hollywood Tuna (Thumbnails) | `{"d":"hollywoodtuna.com","e":"p > a","r":"page_id=\\d+&id=","g":{"entry":"#mygallery .panel","image":"img","fix":"return s.replace(/(\\images)(\\d+\\/)/,'$&bigimages$2')"}}`
Hollywood Tuna ("View all photos" link, gallery mode) | `{"d":"hollywoodtuna.com","r":"^(.+?/images)(\\d*/)(.+)$","s":"return m[1]+m[2]+'bigimages'+m[2]+m[3].replace('_small.','.')"}`
HotImg | `{"r":"hotimg\\.com/image/([a-z0-9]+)","s":"http://www.hotimg.com/direct/$1"}`
HQ Cub | `{"r":"img\\.hqclub\\.net","q":"#img_obj"}`
Huanqiu | `{"r":"(himg[0-9]+\\.huanqiu\\.com\\/attachment.+?)thumb.*_(.+)","s":"http://$1$2"}`
iceZap | `{"r":"icezap\\.com","q":".centred_resized"}`
Iconosquare | `{"r":"(https://scontent\\.cdninstagram\\.com/.+?/)s\\d+x\\d+/(.+)$","s":"$1$2"}`
idlebrain | `{"r":"(idlebrain\\.com/.*)images/th_(.+)","s":"http://$1images/$2"}`
IDontLikeYouInThatWay | `{"r":"(.+?idontlikeyouinthatway\\.com/.+)(t/\|-banner)(.+)","s":"$1$3"}`
IGN | `{"r":"ign\\.com/images/","q":"#peekWindow > a"}`
Image18 | `{"r":"image18\\.org/show/","q":"#picture"}`
Image2You | `{"r":"(http://image2you\\.ru/allimages/)\\d_(_img_.+\\.(png\|gif\|jpe?g))","s":"$1$2","html":true}`
ImageBanana | `{"r":"(imagebanana.com)\\/view\\/(.+)","s":"http://i.$1/img/$2"}`
ImageCurl | `{"r":"imgcrl\\.org/v/([a-z0-9]+)","s":["http://cdn.imagecurl.org/images/$1.png","http://cdn.imagecurl.org/images/$1.jpg"],"xhr":true}`
imagecurl - superfast url rewrite - no xhr - for rarbg -updated 24Feb2020 | `{"r":"(imagecurl.com)\\/viewer.php\\?file=(.+)$","s":"https://$1/images/$2"}`
imagefruit.com | `{"r":"imagefruit.com","q":"#img_obj"}`
imagefruit, imgcarry, imagesnake, imgshots, freebunker, pornbus | `{"r":"(imagefruit\|imgcarry\|imagesnake\|freebunker\|imgshots\|pornbus)\\.(com\|org)/show/([0-9]+)/([a-z0-9]+).jpg","s":"https://www.$1.$2/tn/i$3/$4.jpg"}`
ImageLike | `{"r":"imagelike\\.org","q":"#fullsize > a"}`
ImageSnake | `{"r":"imagesnake\\.com","q":"#img_obj","xhr":true}`
imagetwist.com | `{"r":"(https?://(?:[^/.]+\\.)?imagetwist\\.com)/th/(.+)","s":"$1/i/$2/img.jpg","xhr":true}`
imagexport.com | `{"r":"imagexport.com","q":"#body > p > img"}`
imagezilla | `{"r":"imagezilla.net/thumbs2/(.*)_tn.jpg","s":"http://imagezilla.net/images/$1.jpg"}`
IMDb | `{"d":"imdb.com","e":"img[src*='m.media-amazon.com'], .ipc-media--poster + .ipc-lockup-overlay *, .ipc-lockup-overlay > .ipc-lockup-overlay__screen","s":"return (node.tagName=='IMG' ? node : node.closest('.ipc-lockup-overlay').previousElementSibling.querySelector('img') \|\| node.closest('.ipc-lockup-overlay').previousElementSibling.previousElementSibling.querySelector('img') ).src.replace(/V1\\.?_.+?\\./, '')"}`
IMG Babes | `{"r":"imgbabes\\.com/.+\\.html","q":"#this_image","xhr":true}`
imgclick.net | `{"r":"(.*.imgclick.net/.*)_t(.*)","s":"$1$2"}`
imgCredit.xyz | `{"r":"imgcredit\\.xyz","q":".centred"}`
ImgDino | `{"r":"(imgdino.com)(/viewer.php\\?file=)([^\\/]+).(jpe?g\|gif\|png)","q":"#cursor_lupa","xhr":true}`
imgExtra | `{"r":"imgextra\\.uk/image/","q":"a.btn:nth-child(1)"}`
imgmade.com | `{"r":"(imgmade\\.com/images/\\d+/\\d+/\\w+)_tn(\\.\\w+)","s":"http://$1$2"}`
imgmax | `{"r":"(https?://imgmax.com/images/.+?)\\.[^.]+\\.jpg","s":"$1.jpg"}`
ImgPrime | `{"r":"imgprime\\.com","s":"/small/big/"}`
IMGRobot | `{"r":"imgrobot\\.com/images","s":"/\\.md\\.jpg/.jpg/"}`
imgrock.net | `{"d":"imgrock\\.net\\/[^$]+\\.html","r":"img.pic","follow":true}`
IMGSEN.SE | `{"r":"imgsen\\.se","s":"/small/big/"}`
Img Shots | `{"r":"www\\.imgshots\\.com","q":"#img_obj","xhr":true}`
ImgShow | `{"r":"imgshow\\.me/images/.+?\\.th\\.","s":"/\\.th\\././"}`
imgSpot.org | `{"r":"imgspot.org","s":"/small/big/"}`
ImgTag | `{"r":"imgtag\\.ru","q":"img"}`
IMG.YT | `{"r":"img\\.yt","s":"/small/big/"}`
imx.to | `{"r":"^https?://imx\\.to/u/t/(.+)","s":"https://imx.to/u/i/$1"}`
Inkbunny | `{"r":"inkbunny\\.net/s/[0-9]+","q":"#size_container > a:nth-child(2)"}`
instagr | `{"r":"instagr(\\.am\|am\\.com)/p","s":"return m.input.substr(0, m.input.lastIndexOf('/')) + '/?__a=1';","q":"var m = JSON.parse(text).graphql.shortcode_media;return m.video_url \|\| m.display_resources[m.display_resources.length-1].src;","rect":"div.PhotoGridMediaItem","c":"var m = JSON.parse(text).graphql.shortcode_media.edge_media_to_caption.edges[0]; if(m === undefined) {return '(no caption)';} return m.node.text;"}`
instagram | `{"d":"instagram.com","e":"a[href*='/p/'], a[role='button'], div[role='button'] img, article div, article div div img","s":"var n = node.closest('a[href*=\"/p/\"], article'); if(!n) return false; var a = n.matches('a[href*=\"/p/\"]') ? n : n.querySelector('a[href*=\"/p/\"]'); return a.href.replace('liked_by/','');","follow":true}`
Instagram 2 | `{"r":"instagr(\\.am\|am\\.com)/p","s":"return m.input.substr(0, m.input.lastIndexOf('/')) + '/?__a=1';","q":"var m = JSON.parse(text).graphql.shortcode_media;return m.video_url \|\| m.display_resources[m.display_resources.length-1].src;","rect":"div.PhotoGridMediaItem","c":"var m = JSON.parse(text).graphql.shortcode_media.edge_media_to_caption.edges[0]; if(m === undefined) {return '(no caption)';} return m.node.text;"}`
Instagram 2/2 | `{"r":"instagr(\\.am\|am\\.com)/p","s":"return m.input.substr(0, m.input.lastIndexOf('/')) + '/?__a=1';","q":"var m = JSON.parse(text).graphql.shortcode_media;return m.video_url \|\| m.display_resources[m.display_resources.length-1].src;","rect":"div.PhotoGridMediaItem","c":"var m = JSON.parse(text).graphql.shortcode_media.edge_media_to_caption.edges[0]; if(m === undefined) {return '(no caption)';} return m.node.text;"}`
Instagram Part 1/2 | `{"d":"instagram.com","e":"a[href*='/p/'], a[role='button'], div[role='button'] img, article div, article div div img","s":"var n = node.closest('a[href*=\"/p/\"], article'); if(!n) return false; var a = n.matches('a[href*=\"/p/\"]') ? n : n.querySelector('a[href*=\"/p/\"]'); return a.href.replace('liked_by/','');","follow":true}`
InterPals Penpals | `{"r":"(ipstatic\\.net/)thumbs/[0-9x]+(.+?)(_[0-9])?(\\..+)","s":"http://$1photos$2$4"}`
io.ua (images) | `{"r":"\\.io\\.ua/img_aa/\\w+/(\\d+)/(\\d+)/(\\d+)","s":["https://f.io.ua/img_aa/full/$1/$2/$3_f.jpg","https://g.io.ua/img_aa/large/$1/$2/$3.jpg"]}`
iPic | `{"r":"ipic\\.lv/galleries/.+\\.html","q":"#gal_pic"}`
iPicture | `{"r":"ipicture\\.ru/Gallery/viewfull/\\d*\\.html","q":"#newImg"}`
issues.chromium.org | `{"d": "issues.chromium.org","e": ".bv2-issue-attachment-image + div a[href$='download=false']"}`
iTrash | `{"r":"itrash\\.ru/.*\\.(jpg\|png)","q":"img.full"}`
iTunes.apple.com | `{"d":"itunes.apple.com","e":"a,img,picture,.we-artwork__image","html":true,"r":"(//is\\d+-ssl\\.mzstatic\\.com/image/thumb/Music.+?)(/source/\|\\.jpg/\|\\.png/)(.+?)(\\.\\w+)","s":"$1$210000x0w.png"}`
JPEG Share | `{"r":"jpegshare\\.net","q":"img"}`
Just Jared | `{"r":"(http:\\/\\/.+justjared(jr)?\\.com\\/wp-content\\/uploads\\/.+?\\/)thumbs\\/(.+)","s":"$1$3"}`
k236 | `{"r":"img\\.k236\\.net/v\\.php","q":"img"}`
KinoPoisk (posters) | `{"d":"kinopoisk.ru","r":"/images/(sm_film\|film\|poster)/(?:sm_)?(\\d+)\|/im/(poster)/\\d+.+?\\d\\.jpg","s":"if(m[3]=='poster') return [node.src.replace(/(\\kinopoisk.ru-).+?(-\\d+)(\\.jpg)/,'$1$2--o--.jpg'),node.src.replace('.jpg','--o--.jpg')]; if(m[1]=='film' \|\| m[1]=='sm_film') return [node.src.replace(m[1],'film_big'),node.src.replace(m[1],'film')]; u='http://st-im.kinopoisk.ru/im/poster/'+m[2][0]+'/'+m[2][1]+'/'+m[2][2]+'/kinopoisk.ru-'+escape(document.querySelector('meta[name=\"keywords\"]').content.match(/.+? \\((.+?)\\)/)[1].replace(/\\s/g,'-').replace(/[^\\x20-\\x7F]/g,function(m){return '_26_23'+m.charCodeAt(0)+'_3B'})).replace(/[^a-zA-Z0-9\\-]/g,'_')+'-'+m[2]; return [u+'--o--.jpg',u+'.jpg']"}`
KinoPoisk ("постеры" link, gallery mode) | `{"d":"kinopoisk.ru","e":"a","r":"/film/\\d+/(posters\|covers\|fanart)","g":{"entry":"a[href*=\"/picture/\"]:not([title])","image":"img","fix":"if (!isURL) return s; m=s.match(/(poster)\\/(?:sm_)?(\\d+)/); u='http://st-im.kinopoisk.ru/im/poster/'+m[2][0]+'/'+m[2][1]+'/'+m[2][2]+'/kinopoisk.ru-'+escape(document.querySelector('meta[name=\"keywords\"]').content.match(/.+? \\((.+?)\\)/)[1].replace(/\\s/g,'-').replace(/[^\\x20-\\x7F]/g,function(m){return '_26_23'+m.charCodeAt(0)+'_3B'})).replace(/[^a-zA-Z0-9\\-]/g,'_')+'-'+m[2]; return [u+'--o--.jpg',u+'.jpg']"}}`
kitsu.io | `{"d": "kitsu.io", "s": "var url = ''; if(node.tagName === 'A'){try{url = node.parentElement.parentElement.firstElementChild.firstElementChild.src\|\|'';}catch{}} else if(node.tagName === 'IMG') {url = node.src;} return [url.replace(/small\|medium/i, 'large')];"}`
Know Your Meme (thumbnails) | `{"d":"knowyourmeme.com","r":"i\\d*(.kym-cdn.com/[^/]+/[^/]+/).+?(/\\d+.*)$","s":["http://i0$1original$2","http://i1$1original$2","http://i2$1original$2","http://i3$1original$2"]}`
Konachan | `{"r":"konachan\\.(com\|net)/post/show/","q":"#image.image","xhr":true}`
Kouhi.me (mini thumbnails) | `{"d":".kouhi.me","e":"a.image","r":"data:image/","s":"return node.href","q":".fullMedia a","html":true}`
Kouhi.me (thumbnails) | `{"d":".kouhi.me","r":"(.+?)/thumb(/.+?)/[^/]+$","s":"$1$2"}`
Letterboxd avatars | `{"d":"letterboxd","e":"a.avatar, a#avatar-zoom","s":"/\\/film\\/.+//","q":"#avatar-large img"}`
Lightshot (1 of 2) | `{"r":"prntscr\\.com\\/(.+)","q":".image__pic"}`
Lightshot (2 of 2) | `{"r":"prnt\\.sc","q":"meta[name='twitter:image:src']"}`
Linkpic | `{"r":"linkpic\\.ru/(big/)?[a-z0-9]+/([a-z0-9]+\\.[a-z]+)\\.html.+?([a-z0-9]+\\.linkpic\\.ru/\\d+/\\d+/)","s":"http://$3$2","html":true}`
Lurkmore | `{"r":"lurkmore\\.to","q":"#file img"}`
luxpic.ru | `{"r":"(luxpic\\.ru/images/[^$]+)_tn(\\.[^$]+)","s":"http://$1$2"}`
MajorGeeks (for program screenshots) | `{"r":"majorgeeks\\.com/index\\.php","s":"/thumb/file/"}`
Mature Erotic | `{"d":"mature-erotic.com","r":"(^.+?)=thumbs.+?\\\\(\\d+.+)","s":"$1=photos\\$2"}`
Meetup | `{"r":"( src=\"\|url\\()(http://photos[\\d]\\.meetupstatic\\.com[^\"]*)(thumb\|member\|global)(_[^\"]*\\.jpeg)","s":"$2highres$4","html":true}`
MemeGenerator | `{"r":"(memegenerator\\.net/instance)/([0-9]+)","s":"http://images.$1s/500x/$2.jpg"}`
Mobygames Screenshots from other pages | `{"d":"mobygames.com","r":"(\\/images\\/shots\\/)s(\\/.*\\.[A-Za-z]{3})","s":"https://www.mobygames.com$1l$2"}`
Mobygames Screenshots page | `{"d":"mobygames.com","e":"a.thumbnail-image","q":"img.img-responsive"}`
Motherless | `{"d":"motherless.com","e":"*[data-mediatype='image'] > a, *[data-mediatype='video'] > a","q":"return /fileurl = .(.+?).;/.exec(text)[1];"}`
Moviegalleri | `{"r":"moviegalleri\\.net","s":"/thumbs\\/thumbs_//"}`
MyAnimeList | `{"d":"myanimelist.net","e":"img,li[style*='cdn'] a,a.link-image,a[style*='cdn']","html":true,"r":"(//[^/]*?cdn[^/]*?/.+?\|//myanimelist)(t\|_thumb\|)(\\.(?:png\|jpe?g\|webp\|net/.*))[\"')?]","s":"m1=m[1].replace(/\\/r\\/\\d+x\\d+/,''); hasLarge=(m1+m[3]).match('/(anime\|manga)/'); return m[2]=='t' \|\| hasLarge && !m[3].match('/') ? [m1+'l'+m[3],m1+m[3]] : (node.src ? (m1+m[2]+m[3]).replace(/_?thumbs?\\/?/g,'') : node.closest('[style*=\"cdn\"]').style.backgroundImage.replace(/^.+?(\\/{2}.+?)(\\.(?:jpe?g\|webp)).*$/,hasLarge ? '$1l$2' : '$1$2').replace(/\\/r\\/\\d+x\\d+/,''))"}`
MyPict | `{"r":"mypict\\.org","q":"#fullim"}`
MyPix | `{"r":"mypix\\.me/viewer.php","q":".page_body > div > div > a > img"}`
MyWed | `{"r":"mywed\\.ru(.+)?\\/photo\\/","q":".pict"}`
nhentai | `{"d":"nhentai.net","r":"nhentai\\.net\\/g\\/[0-9]*\\/[0-9]*\\/","q":"#image-container>a>img"}`
nhentai - cover link (gallery mode) | `{"d": "nhentai.", "e": "a.cover", "g": { "entry": ".gallerythumb", "fix": "return isURL ? s.replace(/(\\d+)t\\./,'$1.').replace('//t','//i') : s" }}`
old.reddit gallery in posts (hover the title) | `{"d":"reddit.com", "u": "\|\|reddit.com/gallery/", "g": {"image": "div.gallery-tiles img.preview", "fix": "var m; return isURL && (m=s.match(/(redd\\.it\\/\\w+\\.\\w+)/)) ? 'https://i.'+m[1] : s"}}`
Paheal | `{"d":"rule34.paheal.net","r":"^(.+?/)_thumbs.*","s":"return node.parentNode.href","q":"#main_image"}`
Photobucket | `{"r":"(i\\d+\\.photobucket\\.com/.+/)th_([^/]+\\.(?:png\|jpg\|jpeg))$","s":"http://$1$2"}`
Photosight | `{"r":"photosight\\.ru/photos","q":".bigphotobox"}`
pic2net | `{"r":"pic2net\\.ru/view/.*\\.(jpe?g\|gif\|png)","q":".preview > img"}`
pic4u | `{"r":"([a-z\\d]+\\.pic4you\\.ru/allimage/y[\\d\\/-]+)-thumb(\\.[a-z]+)","s":"http://$1$2","html":true}`
PicBug | `{"r":"picbug\\.ru/share-(.*)\\.html","s":"http://picbug.ru/image-$1.jpg"}`
Piccsy | `{"r":"piccsy\\.com/\\d+/\\d+","q":".p-picc img"}`
Pic Games | `{"r":"pic-games\\.ru","q":"img"}`
PicImage | `{"r":"picimage\\.net\\/i","q":"#wrapper > div > div > div > a > img"}`
PicPlus | `{"r":"picplus\\.ru/ful/","s":"/ful/img/"}`
picsave.org | `{"r":"picsave\\.org/index\\.php\\?seite=display&img=([^$]+)","q":"#imageslink img","xhr":true}`
PicsCrazy | `{"r":"pzy.be/t/(.+)","s":"http://pzy.be/i/$1","xhr":true}`
PicsHD | `{"r":"picshd\\.com/([a-z0-9]+)$","s":"http://i.picshd.com/$1.jpg"}`
PicState | `{"r":"picstate\\.com/view/","q":"#image_container img"}`
PicTube | `{"r":"pictube\\.ru/\\?v.*","q":"#full_image"}`
pikabu.ru | `{"d":"pikabu.ru","e":".story img, .comment img","r":"data-large-image=\"(.*?)\"","s":"$1","html":true}`
Pikbox | `{"r":"pikbox\\.ru/view\\.php\\?filename=(.*)","s":"http://pikbox.ru/images7/$1"}`
Pinterest | `{"d":"pinterest.com","e":"img, .Pin *","s":"if (e=node.localName=='img' ? node : node.querySelector('img') \|\| node.parentNode.querySelector('img') \|\| node.parentNode.parentNode.querySelector('img')) { var u=e.src.replace(/\\/\\d+x\\d*\\//,'/736x/').replace(/(avatars.+?)_\\d+(\\.jpg)/,'$1_140$2'); return [u, u.replace('/736x/','/564x/'), false] } return false","c":"return (e=node.parentNode.parentNode.querySelector('img')) && (e.alt.trim() != '') ? e.alt : false"}`
PixelMake | `{"r":"pixelmake\\.ru/gallery/photo/full/\\?idPhoto=(.*)","s":"http://pixelmake.ru/uploads/full/$1.jpg"}`
PixelUp | `{"r":"pixelup\\.net/image","q":"center img"}`
pixhost.to fix | `{"r":"pixhost.to","q":"#image"}`
Pixiv | `{"r":"(www\\.pixiv\\.net)/(?:\\w\\w/)?artworks/(\\d+).*", "s":"if(!location.host.endsWith('pixiv.net'))rule.xhr=true;return 'https://'+m[1]+'/ajax/illust/'+m[2]+'/pages'", "g":"let _=JSON.parse(text).body.map(_=>({url:_.urls.original})),i=node.querySelector('img[alt]');_.title=i?i.alt:node.href;return _"}`
Pixs | `{"r":"pixs\\.ru/showimage/.*","q":"#imgg"}`
pixsense.net | `{"r":"(www\\.)?pixsense\\.net\\/site\\/v\\/.+","q":"a[href][style=\"float:left\"]","xhr":true}`
PIXXXels.org | `{"r":"pixxxels\\.org","q":"a.btn:nth-child(2)"}`
Popoholic | `{"r":"(popoholic\\.com/)(images2?/.+)","s":"http://$1big$2"}`
pornpics.com - gallery | `{"d":"pornpics.com","e":"a[href*='/galleries/']","g":{"image":"#main a[href$='jpg']","title":".gallery-title-h1"}}`
postimg.cc | `{"r":"postimg\\.cc","q":"#download"}`
Powerlogo | `{"r":"powerlogo\\.ru/show-image.php","q":".content-container > center > img"}`
prntscr.com + prnt.sc | `{"r":"//(prntscr\\.com\|prnt\\.sc)\\/(.+)","q":"meta[property='og:image']","xhr":true}`
PublicFeet | `{"d":"publicfeet.com","e":"a > div.pvbox","s":"return 'http://www.publicfeet.com/photos/' + /[0-9]+/.exec(node.style.backgroundImage) + '.jpg';"}`
Raagalahari | `{"r":"raagalahari\\.com","s":"/t\\.jp/.jp/"}`
Radikal.ru | `{"r":"(http://(?:s\\d+\|\\w+)\\.radikal\\.ru/.+?)[xt](\\.\\w+)$","s":"$1$2"}`
rarbg.to - display THUMBNAIL on mouseover. | `{"r":"rarbg.to","q":"table.lista:nth-child(2)"}`
reddit upload image links | `{"d":"reddit.com","r":"reddit\\.com/r/.+/comments/.+","s":"if ((node.classList.contains('title') \|\| node.classList.contains('thumbnail')) && ( node.parentNode.querySelector('span.domain a').href.indexOf('/domain/i.redd.it/') !== -1) \|\| ( node.parentNode.querySelector('span.domain a').href.indexOf('/domain/i.reddituploads.com/') !== -1) ) return node.href; else return '';","q":"div.media-preview-content a"}`
redgifs.com | `{"r": "redgifs\\.com/watch/\\w+$",  "q": ".video.media > source:nth-child(2)" }`
Rotten Tomatoes | `{"d":"rottentomatoes","e":"#poster_link img, .media img, img + div.filter","s":"return (node.src ? node : node.previousElementSibling).src.replace(/resizing.flixster.com\\/unsafe\\/[0-9x]+\\//, '').replace(/_tmb\|_det/, '_ori')"}`
Rukes | `{"r":"(photo\\.rukes\\.com/.+/)thumbs(/.+)","s":"http://$1slides$2"}`
Rukes (gallery mode) | `{"r":"photo\\.rukes\\.com/\\w+/\\w+\\.html","g":{"title":"h1","entry":"td.indexThumbnail","image":"img","fix":"return s.replace('thumbs', 'slides');"}}`
Rule34 | `{"d":"rule34.xxx","r":"^(.+?/)thumbnails(.+?/)thumbnail_(.+?)\\.jpg","s":["$1images$2$3.webm","$1images$2$3.jpg","$1images$2$3.jpeg","$1images$2$3.png","$1images$2$3.gif"]}`
RuPic | `{"r":"rupic\\.org","q":"#imagen > a > img"}`
Ruthe Cartoons | `{"d":"ruthe.de","e":"#archiv_inner img, #cont_thumbs img","s":"/tn_//"}`
Sankaku Channel | `{"r":"chan\\.sankakucomplex\\.com/post/show/","q":"#image","xhr":true}`
SavePic | `{"r":"savepic\\.(ru\|su\|net)/.*\\.htm","q":".b-picture img"}`
Screencast | `{"r":"screencast\\.com/t/\\S+","q":"img.embeddedObject"}`
Scrin | `{"r":"scrin\\.org","q":"img"}`
Sex.com (board link gallery mode) | `{"d":"sex.com","r":"sex\\.com/.+?/.+?/$","g":{"entry":".small_pin_box","image":".image","fix":"return s.replace(/\\/(236\|30x30\|60x60\|126x126\|216x162)\\//,'/620/')","title":"title"}}`
Sex.com (thumbnails) | `{"d":"sex.com","r":"(^.*?images\\.sex\\.com.+?)/(?:236\|300\|30x30\|60x60\|126x126\|216x162)/(.+)","s":"$1/620/$2"}`
ShePoses | `{"r":"sheposes\\.com/\\w+/\\d+","q":".content a img"}`
shutterstock search | `{"d":"shutterstock.com","e":"[data-highresolution], .img-wrap img, .overlay a","s":"if (node.href) node=node.closest('li').querySelector('[data-highresolution], .img-wrap img'); return !node ? '' : node.localName=='img' ? node.src.replace(/\\/\\/thumb\\d+(\\.shutterstock\\.com)(\\/[^\\/]+){3}(.+)$/, '//image$1/z$3') : node.dataset.highresolution"}`
Skrinshot | `{"r":"skrinshot\\.ru/view\\.php\\?img=(\\d+)","s":"http://skrinshot.ru/files/$1.jpg"}`
SmugMug | `{"d":"smugmug.com","r":"(smugmug\\.com/.+?/)([SMLX]\|Ti)(/.+?-)\\2(\\.[^.]+)","s":"$1X2$3X2$4"}`
SomeImage | `{"r":"someimage\\.com/[a-z0-9]+$","q":"img#viewimage","xhr":true}`
SoundCloud | `{"d":"soundcloud.com","e":"a,img,.image__full","html":true,"r":"(//i\\d+\\.sndcdn\\.com/.+?-)t\\d+x\\d+(\\.\\w+)","s":["$1original.jpg","$1original.png","$1original.gif"]}`
Spiegel Online | `{"r":"(cdn[0-9]+\\.spiegel\\.de/images/image-[0-9]+)","s":"http://$1-galleryV9-egni.jpg"}`
ss.movierls.net | `{"r":"ss\\.movierls\\.net/image/\\w+$","q":"link[rel=\"image_src\"]","xhr":true}`
StillPics | `{"r":"stillpics\\.net\\/image","q":"#theimage","xhr":true}`
stock.adobe.com | `{"d": "stock.adobe.com", "e": {".search-result-cell": ".js-search-result-thumbnail"}, "q": "meta[property='og:image']"}
StockTwits | `{"d":"stocktwits.com","r":"stream_\\d+","s":"/stream/original/"}`
Subefotos | `{"r":"subefotos.com/ver/\\?([a-z0-9\\.]+)","s":"http://fotos.subefotos.com/$1"}`
Swagirl | `{"r":"swagirl\\.com/host/view","q":"img.img_full_screen"}`
Take.ms | `{"r":"//take.ms/[^/]+$"}`
Taobao | `{"r":"((?:img\\d\\d\\.taobaocdn\|g(?:[^.]*\\.?){1,2}?\\.alicdn)\\.com\\/)(?:img\\/\|tps\\/http:\\/\\/img\\d\\d+\\.taobaocdn\\.com\\/)?((?:imgextra\|bao\\/uploaded)\\/i\\d+\\/[^!]+![^.]+\\.[^_]+)_.+","s":"http://$1$2"}`
tehPARADOX (thread list, gallery mode) | `{"d":"tehparadox","e":"a[id^='thread_title_']","g":{"image":"div.post img.tcattdimgresizer"}}`
Telug TV Stars | `{"d":"telugutvstars.co.in","r":"^(.+?/(?:galleries\|uploads).+?/?)(?:thumbs/thumbs_\|-\\d+x\\d+)(.+)$","s":"$1$2"}`
thedoujin | `{"d": "thedoujin.com", "e": "a img", "s": ["/(.*)thumbs\\.(.*)thumbnails(.*)thumbnail_(.*)/$1$2images$3$4/g", "/(.*)/$1/i"]}`
tophf/MPIV imagefap | `{"r":"imagefap\\.com/(image\|photo)","q":"[itemprop='contentUrl']"}`
tophf/MPIV imagefap - gallery links on current page | `{"d":"imagefap.com","r":"imagefap\\.com/(image\|photo)/.+pgid","e":".expp-container tbody > tr > td[style^=\"width:180px\"] > a","s":"gallery","g":"var g = [...document.querySelectorAll(rule.e)].map(_=>({url:_.href})); g.index = node.href; return g","q":"[itemprop='contentUrl']"}`
Topit | `{"d":"topit.me","e":"img","r":"topit\\.me/(m\\d*/.+\|.*?m\\.jpg$)","s":"u=[]; function both(pat,rep){if(node.src.match(pat))return u.push(node.src.replace(pat,rep),node.src.replace(pat,rep.replace('o','l')))} return both('/m/','/o/')\|\|both('/m','/o')\|\|both('m.','o.') ? u : false"}`
Trackitdown | `{"d":"trackitdown.net","r":"(//.+?cloudfront\\.net/graphics/.+?)__","s":"$1_original.jpg"}`
trumbhost.com | `{"r":"(trumbhost\\.com\\/images\\/\\d+\\/\\d+\\/\\w+)_tn(\\.[^$]+)","s":"http://$1$2","xhr":true}`
Tumblr _1280 images | `{"r":"(\\d*\\.media\\.tumblr\\.com\\/[A-Za-z0-9]*\\/tumblr_[A-Za-z0-9]*_).*(\\.[A-Za-z]{3})","s":"https://$11280$2"}`
Twinpix | `{"r":"twinpix\\.nu/gallery/photo/","q":"#RIGHT > center > img"}`
Twitter GIFs (having the 'Video autoplay' setting disabled) | `{"d":"twitter.com","e":"div[data-testid=\"poster\"]","s":"var bg = node.style.backgroundImage,url = /http[^\\\")]+/.exec(bg)[0];if (url.indexOf('.jpg') == -1){return url.replace('_thumb', '').replace('.png', '.mp4');} else {return url.replace('_thumb', '').replace('.jpg', '.mp4');}"}`
Twitter GIFs (having the 'Video autoplay' setting enabled) | `{"d":"twitter.com","e":"video","s":"var bg = node.poster, url = /http[^\\\")]+/.exec(bg)[0];if (url.indexOf('.jpg') == -1){return url.replace('_thumb', '').replace('.png', '.mp4');} else {return url.replace('_thumb', '').replace('.jpg', '.mp4');}"}`
Twitter original images | `{"d":"twitter.com","r":"pbs\\.twimg\\.com/media/.*(large\|medium\|small\|[0-9]{3}x[0-9]{3})","s":["/large\|medium\|small\|[0-9]{3}x[0-9]{3}/orig/"]}`
Twitter Post to Image | `{"r":"twitter\\.com/.+/status/.+","s":" var xmlReq = new XMLHttpRequest(); xmlReq.open('GET', 'https://www.googleapis.com/pagespeedonline/v1/runPagespeed?screenshot=true&strategy=mobile&url=' + node.href, false); xmlReq.send(); var data = JSON.parse(xmlReq.responseText); var base64Image = data['screenshot']['data']; base64Image = base64Image.replace(/_/g, '/').replace(/-/g, '+'); return 'data:image/png;base64,' + base64Image; "}`
upload.ee | `{"r":"upload\\.ee/thumb","s":"/thumb/image/"}`
UploadImageX | `{"r":"uploadimagex\\.com","q":"img"}`
up.sexfv.com | `{"r":"(up\\.sexfv\\.com/image\\.php\\?d)m(=\\w+)","s":"http://$1i$2"}`
Userstyles.org | `{"r":"userstyles\\.org/styles/\\d+/","q":"a[title]"}`
Userstyles.org (search results) | `{"d":"userstyles.org","r":"(//.+?style_screenshot)(?:_thumbnail\|)(s/.*?)(?:-thumbnail\|)(\\..+)","s":"$1$2$3"}`
vavvi.com | `{"r":"(vavvi\\.com/images/\\d+/\\d+/\\w+)_tn(\\.\\w+)","s":"http://$1$2"}`
vecteezy.com | `{"d:": "vecteezy.com", "html": true, "r": "src=\"([^\"]+)/thumbnails/([0-9/]+)small\\w*(/[^\"]+)", "s": "$1/previews/$2non_2x$3"}`
Vidble (single picture) | `{"r":"vidble.com\\/album\\/([a-zA-Z0-9]+)","q":"#ContentPlaceHolder1_divContent center img"}`
VK (Avatars) | `{"r":"userapi\\.com\\/u(\\d+)\\/e_","s":"http://vk.com/id$1","html":true,"q":"#page_avatar img"}`
VK (Photos) | `{"d":"vk.com","r":"vk\\.me/.+?\\.jpg","s":"return (m=node.parentNode.outerHTML.replace(/&quot;/g,'').match(/(http.+?),.+?,z_:\\[(.+?),/)) ? m[1]+m[2]+'.jpg' : (e=document.querySelector('#pv_open_original')) ? e.href : false"}`
Wallbase | `{"r":"wallbase\\.cc/wallpaper/","q":"img.wall"}`
Wallhaven | `{"d":"wallhaven.cc","r":"/wallpaper/\\d+$","s":"img=node.querySelector('img') \|\| node.parentNode.querySelector('img'); if (!img) return ''; src=img.src.replace('thumb/small/th-','full/wallhaven-'); return [src,src.replace('.jpg','.png')]"}`
Weibo | `{"r":"(ww[0-9]\\.sinaimg\\.cn)/(thumbnail\|square)/([a-z0-9]+)","s":"http://$1/mw1024/$3.jpg"}`
WikiMapia | `{"r":"wikimapia\\.org\\/showphoto","q":"#photoshow_image"}`
Wikimedia (file links) | `{"r":"wikimedia\\.org/wiki/File","q":".fullImageLink a","follow":true}`
Wikimedia (thumbnails) | `{"r":"(upload\\.wikimedia\\.org/wikipedia/commons/thumb.+?)-\\d+px-(.+)","s":"https://$1-1920px-$2"}`
Wikipedia (ALL links) | `{"r":"wikipedia\\.org/wiki/","q":"return (e=doc.querySelector('.thumb img')\|\|doc.querySelector('img'))?e.src:false","follow":true}`
xhamster galleries | `{"r":"https?:\\/\\/ept\\.xhcdn\\.com\\/([0-9]+)\\/([0-9]+)\\/([0-9]+)\\/([a-z0-9]+)_[0-9]+.jpg","s":"https://ep2.xhcdn.com/$1/$2/$3/$4_1000.jpg"}`
XXX FreeImage | `{"r":"(xxx\\.freeimage\\.us/)[a-z]+(\\.php\\?id=\\w+)","s":"http://$1image$2"}`
xxxscreens.com | `{"r":"xxxscreens\\.com","s":"/small/big/"}`
yande.re | `{"r":"yande\\.re/post/show/","q":"#highres"}`
yande.re (small thumbnails) | `{"d":"yande.re","e":"a.thumb","r":"/preview/","s":"return node.href","q":"e=doc.querySelector('#image'); if(!e)return false; u=e.src.replace('/sample/','/image/'); return [u,u.replace('.jpg','.png')]","html":true}`
Yandex Fotki | `{"r":"(img)\\d*(-fotki\\.yandex\\.)(?:ru\|net)(/get/.+?/.+?/.+?_)(?:STATIC\|)(.+?)_(?:-\\d+-\|)(L\|S\|XS\|XXS\|XXXS)\\d*","s":["http://$1$2ru$3$4_orig","http://$1$2ru$3$4_XXXL","http://$1$2ru$3$4_XXL","http://$1$2ru$3$4_XL"]}`
Yandex Image Search | `{"r":"yandex\\.ru/yandsearch.+rpt=simage\|\\.(jpe?g\|gif\|png)$","s":"return node.className.indexOf('b-images-item__link') < 0 ? false : node.href + '&nojs=1';","q":".b-duplicate__size a"}`
Yandex Market | `{"d":"market.yandex.","r":"&size=","s":"return node.closest('a')","q":".product-card-gallery__image img"}`
Yandex Market | `{"r":"mdata\\.yandex\\.net/"}`
yapx.ru | `{"r":"^(\\w+://)(?:i\\.)?(yapx\\.ru/\\w+?)s?(\\.(?!gif)\\w+)$","s":"$1i.$2$3"}`
You-Logo | `{"r":"you-logo\\.ru/thumbnails/","s":"/thumbnails/pictures/"}`
Youpic | `{"r":"youpic\\.su\\/view.php","q":"#img_view"}`
YouTube (disable over thumbnails) | `{"d":"www.youtube.com","e":"ytd-thumbnail *","s":""}`
YouTube (preview image) | `{"u": "||youtu","r":"(youtu\\.be/\|youtube\\.(googleapis\\.)?com/(watch.+?v=\|v/))([a-z0-9_-]+)","s":["https://img.youtube.com/vi/$4/maxresdefault.jpg","https://img.youtube.com/vi/$4/0.jpg"]}`
YYets | `{"r":"(res\\.yyets\\.com\\/ftp\\/\\d+\\/\\d+)\\/[ms]_(.*)","s":"http://$1/$2"}`
Zimbio | `{"r":"(www.+zimbio\\.com\\/.+)[a-z](\\.jpg)","s":"http://$1x$2","html":true}`
