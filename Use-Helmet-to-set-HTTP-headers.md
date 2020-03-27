### Use Helmet to set HTTP headers
Helmet can help protect your app from some well-known web vulnerabilities by setting HTTP headers appropriately.

Helmet is actually just a collection of smaller middleware functions that set security-related HTTP response headers:

* csp sets the Content-Security-Policy header to help prevent cross-site scripting    attacks and other cross-site injections.
* hidePoweredBy removes the X-Powered-By header.
* hpkp Adds Public Key Pinning headers to prevent man-in-the-middle attacks with forged certificates.
* hsts sets Strict-Transport-Security header that enforces secure (HTTP over SSL/TLS) connections to the server.
* ieNoOpen sets X-Download-Options for IE8+.
* noCache sets Cache-Control and Pragma headers to disable client-side caching.
* noSniff sets X-Content-Type-Options to prevent browsers from MIME-sniffing a response away from the declared content-type.
* frameguard sets the X-Frame-Options header to provide clickjacking protection.
* xssFilter sets X-XSS-Protection to enable the Cross-site scripting (XSS) filter in most recent web browsers.

### Installatie
Installeer met npm 
`npm install helmet --save`

Require helmet binnen een express app
`const helmet = require('helmet')`
`app.use(helmet())`

Je kan de verschillende functies van helmet individueel gebruiken. 
Zo kan je ze inschakelen of juist uitschakelen. 

#### Bronnen

StrongLoop, & IBM. (z.d.). Security Best Practices for Express in Production. Geraadpleegd op 26 maart 2020, van https://expressjs.com/en/advanced/best-practice-security.html

Hahn, H. (2020, 24 maart). Helmetjs/helmet. Geraadpleegd op 26 maart 2020, van https://github.com/helmetjs/helmet