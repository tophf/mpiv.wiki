Basics
------


<table>
    <colgroup>
    <col style="width: 12%" />
    <col style="width: 16%" />
    <col style="width: 70%" />
    </colgroup>
    <thead>
    <tr class="header">
    <th><strong>Property</strong></th>
    <th><strong>(meaning)</strong></th>
    <th><strong>Syntax (and examples)</strong></th>
    </tr>
    </thead>
    <tbody>
    <tr class="odd">
    <td>"u"</td>
    <td>AdBlock filter (fast)</td>
    <td><code>{"u":"|https://example.com/", "q":"#imageid"}</code></td>
    </tr>
    <tr class="even">
    <td>"r"</td>
    <td>regular expression</td>
    <td></td>
    </tr>
    <tr class="odd">
    <td>"q"</td>
    <td>query</td>
    <td><code>{"r":"imagebam\\.com/image/", "q":"img[id]"}</code></td>
    </tr>
    <tr class="odd">
    <td>"c"</td>
    <td>text caption</td>
    <td><code>{"r":"pinterest\\.com/pin/", "q":".pinImage", "c":"meta[property='og:description']"}</code></td>
    </tr>
</table>

Special Cases
------

<table>
    <colgroup>
    <col style="width: 12%" />
    <col style="width: 16%" />
    <col style="width: 70%" />
    </colgroup>
    <thead>
    <tr class="header">
    <th><strong>Property</strong></th>
    <th><strong>(meaning)</strong></th>
    <th><strong>Syntax (and examples)</strong></th>
    </tr>
    <tr class="even">
    <td rowspan="3">"s"</td>
    <td>substitution</td>
    <td><code>{"r":"hotimg\\.com/image/([a-z0-9]+)", "s":"http://www.hotimg.com/direct/$1"}</code></td>
    </tr>
    <tr class="even">
    <td>vim/sed syntax</td>
    <td><code>{"r":"hotimg\\.com/image", "s":"/image/direct/"}</code></td>
    </tr>
    <tr class="even">
    <td>list of subst. patterns</td>
    <td><code>{"r":"example\\.com/pics", "s":["/small/large/", "/small/medium/"]}</code></td>
    </tr>
    <tr class="odd">
    <td>"html":true</td>
    <td>search inside HTML source (instead of href and src attributes of links and images.)</td>
    <td><p>By default, the regular expression is applied on href and src attributes of links and images. MPIV looks at thumbnail locations first and surrounding links second.</p>
    <p>Insert <code>"html":true</code> to search inside their HTML source instead. This way your regular expression is able to access URL segments in e.g. data attributes and inline styles.<br />
    However, processing large chunks of HTML is bad for performance. You should therefore avoid using <code>"html":true</code> without additional constrains (explained further below).</p>
    <p>If <code>"html":true</code> is present, you must provide a substitution pattern.</p></td>
    </tr>
    <tr class="even">
    <td>"xhr":true</td>
    <td>images will be downloaded in an alternative way which should circumvent obnoxious protections.</td>
    <td><p>Some sites (usually the ones with money-making schemes and obnoxious ads) force users to view their images directly on their site by prohibiting <a href="http://en.wikipedia.org/wiki/Inline_linking">hotlinking</a>. Insert the property <code>"xhr":true</code> into the host rule and images will be downloaded in an alternative way which should circumvent such protections.</p>
    <p><code>{"r":"stooorage\\.com/show/", "q":"#page_body div div img", "xhr":true}</code></p></td>
    </tr>
    <tr class="odd">
    <td>"e"</td>
    <td>process elements other than &lt;a&gt; and &lt;img&gt;, e.g. &lt;li&gt;</td>
    <td><p>f you want MPIV to process elements other than &lt;a&gt; and &lt;img&gt; because a site uses let's say &lt;li&gt; elements with CSS backgrounds as thumbnails, you need to specify a selector for them in property "e". Keep in mind that even now regular expressions will only be applied on href and src attributes. That means if the matching element lacks href and src attributes, you need to set <code>"html":true</code> or <a href="https://w9p.co/userscripts/mpiv/host_rules.html#advanced">write your own parsing code</a>.</p>
    <p>Property "e" can also be used as an elegant alternative to "r".</p>
    <p><code>{"e":"a.avatar", "s":"/small/large/"}</code></p></td>
    </tr>
    <tr class="even">
    <td>"d"</td>
    <td>site's domain</td>
    <td><p>In order to avoid needless evaluation of rules that make only sense on a single website, write the site's domain (or a part of it) in property "d".</p>
    <p><code>{"d":"example-shop", "r":"data-product-pic=\"(http+?)\"", "s":"$1", "html":true}</code></p></td>
    </tr>
    </tbody>
</table>





Advanced Use
------

<table>
    <colgroup>
    <col style="width: 13%" />
    <col style="width: 15%" />
    <col style="width: 71%" />
    </colgroup>
    <thead>
    <tr class="header">
    <th colspan="3"><strong>Advanced Use</strong></th>
    </tr>
    </thead>
    <tbody>
    <tr class="odd">
    <td colspan="3"><p>Rule properties "s", "q" and "c" may contain JavaScript code which provides a maximum of flexibility.</p>
    <p>While "s" and "q" can either return a single URL or an array of URLs, "c" is expected to return a descriptive text string.</p>
    <p><code>{"r":"example\\.com/foo", "s":"if(node.className == 'ad') return ''; else return m.input.toLowerCase();"}</code></p>
    <p><code>{"e":"a.pic", "s":"return ['png', 'gif', 'jpg'].map(function(ext) { return node.dataset.base + ext; });"}</code></p>
    <p>If "s" returns false, MPIV will proceed to the next rule. If "s" returns '' (empty string), no further rule will be evaluated.</p></td>
    </tr>
    <tr class="even">
    <td>"s"</td>
    <td>substitution</td>
    <td><p>"s" available variables:</p>
    <p><code>m</code> <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/exec"><u>RegExp result array</u></a></p>
    <p><code>node</code> <a href="https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement"><u>HTML element</u></a> that triggered popup</p></td>
    </tr>
    <tr class="odd">
    <td>"q"</td>
    <td>query</td>
    <td rowspan="2"><p>"q" and "c" available variables:</p>
    <p><code>doc</code> <a href="https://developer.mozilla.org/en-US/docs/Web/API/HTMLDocument"><u>DOM tree</u></a> of remote page (when "q" exists and HTTP response could be parsed)</p>
    <p><code>text</code> raw HTTP response / source code of HTML page</p>
    <p><code>node</code> <a href="https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement"><u>HTML element</u></a> that triggered popup (in local DOM tree)</p></td>
    </tr>
    <tr class="odd">
    <td>"c"</td>
    <td>text caption</td>
    </tr>
    <tr class="even">
    <td>"follow":true</td>
    <td></td>
    <td><p>Property <code>"follow":true</code> causes MPIV to completely restart rule evaluation with the URL returned by "q" or "s" as input. This comes in handy when you deal with sites that don't host images themselves. If neither "q" nor "s" exists, MPIV will follow all HTTP redirections (Location header) and restart evaluation with the last URL requested. Rules with <code>"html":true</code> will be skipped during re-evaluation if the new input URL was taken from a different page.</p>
    <p><code>{"r":"example\\.com/view", "q":"a[href*="imagebam"]", "follow":true}</code></p>
    <p><code>{"r":"example\\.com/redirect\.php\?decrypt=", "follow":true}</code>
    </p></td>
    </tr>
    <tr class="odd">
    <td>"rect"</td>
    <td></td>
    <td>A few sites clip their thumbnails by putting them in containers smaller than the thumbnails themselves. As a result, MPIV's popup stays open longer than you would expect because your mouse cursor hasn't left the invisible part of the thumbnail yet. If you encounter a situation like this, write a CSS selector in property <code>"rect"</code> to guide MPIV to an ancestor node whose bounding rectangle makes more sense to you.</td>
    </tr>
    <tr class="even">
    <td>"manual":true</td>
    <td></td>
    <td>Insert property <code>"manual":true</code> to disable automatic popup activation on a case-by-case basis.</td>
    </tr>
    <tr class="odd">
    <td>"css"</td>
    <td></td>
    <td><p>Use property "css" to apply CSS styling to the page in case the rule gets chosen.</p>
    <p><code>{"e":"a.user-profile", "q":"#user-pic", "css":"#user-hovercard { display:none; }"}</code></p></td>
    </tr>
    <tr class="header">
    <td>"g"</td>
    <td>gallery</td>
    <td><p><i>(from <a href="https://github.com/tophf/mpiv/issues/25#issuecomment-606808750">here</a><i>) <br>Originally it was only for the remote URLs, but in this fork it can be used on current page as well by specifying "s":"gallery".</p>
    <p>For function mode the parameters are:</p>
    <ul>
    <li><p><code>text</code> - remote response text, undefined in <code>"s":"gallery"</code> mode</p></li>
    <li><p><code>doc</code> - remote response as document, undefined in <code>"s":"gallery"</code> mode</p></li>
    <li><p><code>url</code> - remote response URL, undefined in <code>"s":"gallery"</code> mode</p></li>
    <li><p><code>m</code> - the match object/array</p></li>
    <li><p><code>rule</code> - the rule object so you can use its properties</p></li>
    <li><p><code>node</code> - the original hovered/matched node</p></li>
    <li><p><code>cb</code> - the callback function to provide results if your function generates the gallery asynchronously, simply call it like this: <code>cb(items)</code></p></li>
    </ul>
    <br>
    <p>For declarative syntax:</p>
    <ul>
    <li><p><code>fix</code> function parameters:</p>
    <ul>
    <li><p><code>s</code> - string: caption, title, url</p></li>
    <li><p><code>isURL</code> - whether s is for the url property</p></li>
    </ul></li>
    <li><p>both <code>entry</code> and <code>image</code> are in the same document, which is remote by default.</p></li>
    <li><p><code>entry</code> is the gallery item container so you can use short relative selectors for image and caption inside that container e.g. <code>"entry":".item", "image":"img", "caption":"span.description"</code></p></li>
    </ul></td>
    </tr>
    </thead>
    <tbody>
    <tr class="odd">
    <td>"e"</td>
    <td>parent-child</td>
    <td><p><i>(from <a href="https://github.com/tophf/mpiv/commit/2054a38d838adb9e62b90f6176c77073307aad4c">here</a>)</i><br />
    <code>"e": {".parent-selector": ".image-selector"}</code> syntax makes MPIV find a .parent-selector and then find its child element .image-selector, which will be processed further in a safe declarative "s" rule without js code.</p>
    <p><code>"e": {".parent1": ".image1", ".parent2": ".image2"}</code> is an example of using multiple parent-child relations.</p>
    <p><code>"e": ".selector"</code> syntax is still supported but it's problematic on sites with a hover overlay, which prevents the image from being reported to MPIV, because rules have to use js code (potentially malicious) in "s" to pick the correct child element.</p></td>
    </tr>
    <tr class="even">
    <td colspan="3">MPIV has basic support for HTML5 video. Host rules may point to <a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Element/source">source elements</a> and return URLs ending in webm/mp4.</td>
    </tr>
    </tbody>
</table>