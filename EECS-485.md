## 1/12 (Dynamic page):
1. Markup language: html, markdown(Hack MD, what your are currently looking at)
2. XML(extrnsible markup language): no standard.
3. DOM: hierarchy structure of document.
4. HTML5:小篆
5. server-side dynamic v.s. client side dynamic
6. client side dynamic: AJAX send code to run in the client's server
7. Node.js
8. Model View Controller: view~output, controller ~ input, model ~ inner calculation.
9. Object-Relational Mapping: encapsulate model

## 1/17 (Session):
1. Explain why your shopping cart stays full.
2. HTTP is stateless. We chose to do so for simplicity. We implement the session in the application layer instead. The session state is store in the session variables.
3. When should a session be over? logout? expired?
4. One way to do so is to encode the session in URL. However, the URL could be bookmarked or shared, while the link is obsolete.
5. cookies: small files that the client send to the server every time. Therefore, we should store as little data in cookie as possible.
6. Third party cookie.
7. fingerprinting: 一些無關緊要的基本資訊，可以判定使用者常用的電腦。

## 1/20 Discussion:
1. Different parts of an URL.
2. Dynamic pages and sandboxing.
3. MVC and their parts: 

* model: the database
* view: the html that renders the whole page.
* control: the forms
4. Process v.s. thread: 
5. pros and cons of storing session info in cookie, local variables and databases.
## 1/24 (encryption):
1. symmetric(1 key)
2. asymmetric(2 key)
3. hash(0 key)

## 1/26 (security):

1. Man in the middle
2. replay attack(even if it's perfectly encrypted)
3. credibility level of veriSign
4. sign only the hash(integrity of file)
5. breaking sandox.
6. sybil: actually create new account.
7. 公開當下安全，但是之後就不安全了（IMDB在資料洩出之後創立）
8. K annoymity(但是對方可能有背景知識)

## 2/2 (JS)
1. prototype.
2. 可以中途增加某個instance的成員(同python)
3. b.__proto__===c.__proto__:true
4. Object.prototype:萬物的基礎
5. 差別繼承
6. DOM: tree of HTML elements
7. html initialize the DOM, JS changes it.
8. 可能JS跑完了HTML還沒寄到，
9. 早期，一旦送完邀請，伺服器響應完了，他就不理你了。

## 2/7 (AJAX):
1. stack, heap, and message queue
2. server-side-> RESTful -> RESTless
3. async-> affect send
4. JQuery

## 2/9 Networking
1. network/web
2.TCP guarantee sending, create a abstraction of circuit switch, unlike IP射後不理
3. UDP, thin wrapping over IP.
4. DHCP : allocate 
5. host:port, port is virtual
6. HTTP: server v.s. client   TCP: client v.s. client
7. TCP是把所有的選擇，所有的複雜，都推給使用者，網路本身，只要盡量加快就好。
8. stop and wait
9. receive window:剩餘的空間，接到資料
10. congestion -> lost or delayed data -> lot of retransmission -> more congestion. 
11. 解決congestion的概念，跟解決丟包一樣，被歸類為使用者端的責任。
12.觀測網路
13. 早期的TCP認為一旦一直丟包，就是壅塞，但是wifi顛覆此想法。
14. congestion window是sender猜測的大小
15. 媽的也太像追女生了吧，網路永遠不跟你講發生什麼事，只能一編猜測，一邊在樂觀與悲觀徘徊。
16. 兩個窗戶
17. 一開始探測期太長，slow start.
18. HTTP/1.1

## 2/14 Girlfriend file system 
1. files are chunks
2. consistent: 不同複製修改的順序是固定的
3. defined:修改是atomic，但順序不管

## Map reduce