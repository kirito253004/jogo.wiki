 https:///play/cCdse8Xa
<head>

<head>
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <meta charset="UTF-8">
  <meta name="description" content="Create your own HTML5 multiplayer games in a browser!">
  <meta name="keywords" content="Da Sandbox - Name Tags!, io games, modd.io, io game engine, online web game, .io game">
  <meta name="author" content="m0dE">
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="viewport" content="user-scalable=no, width=device-width, initial-scale=1.0" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black">
  <meta http-equiv="X-UA-Compatible" content="IE=9">
  <title>
    Da Sandbox - Name Tags! - powered by modd.io - Play & Make IO games
  </title>

  <meta name="Da Sandbox - Name Tags!" content="black">

  <!-- facebook post metadata -->
  <meta property="og:type" content="game" />
  <meta property="og:title" content="Da Sandbox - Name Tags!" />
  <meta property="og:description" content="Create your own HTML5 multiplayer games in a browser!" />
  <meta property="og:image" content="https://cache.modd.io/asset/spriteImage/1605195434350_dasandbox.jpg" />
  
  <script src="/cdn-cgi/apps/head/Ism42MzRR9o9LQaxMi7FJOkaxvc.js"></script><script type="text/javascript">
    window.NREUM || (NREUM = {}), __nr_require = function (e, n, t) { function r(t) { if (!n[t]) { var o = n[t] = { exports: {} }; e[t][0].call(o.exports, function (n) { var o = e[t][1][n]; return r(o || n) }, o, o.exports) } return n[t].exports } if ("function" == typeof __nr_require) return __nr_require; for (var o = 0; o < t.length; o++)r(t[o]); return r }({ 1: [function (e, n, t) { function r() { } function o(e, n, t) { return function () { return i(e, [c.now()].concat(u(arguments)), n ? null : this, t), n ? void 0 : this } } var i = e("handle"), a = e(3), u = e(4), f = e("ee").get("tracer"), c = e("loader"), s = NREUM; "undefined" == typeof window.newrelic && (newrelic = s); var p = ["setPageViewName", "setCustomAttribute", "setErrorHandler", "finished", "addToTrace", "inlineHit", "addRelease"], d = "api-", l = d + "ixn-"; a(p, function (e, n) { s[n] = o(d + n, !0, "api") }), s.addPageAction = o(d + "addPageAction", !0), s.setCurrentRouteName = o(d + "routeName", !0), n.exports = newrelic, s.interaction = function () { return (new r).get() }; var m = r.prototype = { createTracer: function (e, n) { var t = {}, r = this, o = "function" == typeof n; return i(l + "tracer", [c.now(), e, t], r), function () { if (f.emit((o ? "" : "no-") + "fn-start", [c.now(), r, o], t), o) try { return n.apply(this, arguments) } catch (e) { throw f.emit("fn-err", [arguments, this, e], t), e } finally { f.emit("fn-end", [c.now()], t) } } } }; a("actionText,setName,setAttribute,save,ignore,onEnd,getContext,end,get".split(","), function (e, n) { m[n] = o(l + n) }), newrelic.noticeError = function (e, n) { "string" == typeof e && (e = new Error(e)), i("err", [e, c.now(), !1, n]) } }, {}], 2: [function (e, n, t) { function r(e, n) { if (!o) return !1; if (e !== o) return !1; if (!n) return !0; if (!i) return !1; for (var t = i.split("."), r = n.split("."), a = 0; a < r.length; a++)if (r[a] !== t[a]) return !1; return !0 } var o = null, i = null, a = /Version\/(\S+)\s+Safari/; if (navigator.userAgent) { var u = navigator.userAgent, f = u.match(a); f && u.indexOf("Chrome") === -1 && u.indexOf("Chromium") === -1 && (o = "Safari", i = f[1]) } n.exports = { agent: o, version: i, match: r } }, {}], 3: [function (e, n, t) { function r(e, n) { var t = [], r = "", i = 0; for (r in e) o.call(e, r) && (t[i] = n(r, e[r]), i += 1); return t } var o = Object.prototype.hasOwnProperty; n.exports = r }, {}], 4: [function (e, n, t) { function r(e, n, t) { n || (n = 0), "undefined" == typeof t && (t = e ? e.length : 0); for (var r = -1, o = t - n || 0, i = Array(o < 0 ? 0 : o); ++r < o;)i[r] = e[n + r]; return i } n.exports = r }, {}], 5: [function (e, n, t) { n.exports = { exists: "undefined" != typeof window.performance && window.performance.timing && "undefined" != typeof window.performance.timing.navigationStart } }, {}], ee: [function (e, n, t) { function r() { } function o(e) { function n(e) { return e && e instanceof r ? e : e ? f(e, u, i) : i() } function t(t, r, o, i) { if (!d.aborted || i) { e && e(t, r, o); for (var a = n(o), u = v(t), f = u.length, c = 0; c < f; c++)u[c].apply(a, r); var p = s[y[t]]; return p && p.push([b, t, r, a]), a } } function l(e, n) { h[e] = v(e).concat(n) } function m(e, n) { var t = h[e]; if (t) for (var r = 0; r < t.length; r++)t[r] === n && t.splice(r, 1) } function v(e) { return h[e] || [] } function g(e) { return p[e] = p[e] || o(t) } function w(e, n) { c(e, function (e, t) { n = n || "feature", y[t] = n, n in s || (s[n] = []) }) } var h = {}, y = {}, b = { on: l, addEventListener: l, removeEventListener: m, emit: t, get: g, listeners: v, context: n, buffer: w, abort: a, aborted: !1 }; return b } function i() { return new r } function a() { (s.api || s.feature) && (d.aborted = !0, s = d.backlog = {}) } var u = "nr@context", f = e("gos"), c = e(3), s = {}, p = {}, d = n.exports = o(); d.backlog = s }, {}], gos: [function (e, n, t) { function r(e, n, t) { if (o.call(e, n)) return e[n]; var r = t(); if (Object.defineProperty && Object.keys) try { return Object.defineProperty(e, n, { value: r, writable: !0, enumerable: !1 }), r } catch (i) { } return e[n] = r, r } var o = Object.prototype.hasOwnProperty; n.exports = r }, {}], handle: [function (e, n, t) { function r(e, n, t, r) { o.buffer([e], r), o.emit(e, n, t) } var o = e("ee").get("handle"); n.exports = r, r.ee = o }, {}], id: [function (e, n, t) { function r(e) { var n = typeof e; return !e || "object" !== n && "function" !== n ? -1 : e === window ? 0 : a(e, i, function () { return o++ }) } var o = 1, i = "nr@id", a = e("gos"); n.exports = r }, {}], loader: [function (e, n, t) { function r() { if (!E++) { var e = x.info = NREUM.info, n = l.getElementsByTagName("script")[0]; if (setTimeout(s.abort, 3e4), !(e && e.licenseKey && e.applicationID && n)) return s.abort(); c(y, function (n, t) { e[n] || (e[n] = t) }), f("mark", ["onload", a() + x.offset], null, "api"); var t = l.createElement("script"); t.src = "https://" + e.agent, n.parentNode.insertBefore(t, n) } } function o() { "complete" === l.readyState && i() } function i() { f("mark", ["domContent", a() + x.offset], null, "api") } function a() { return O.exists && performance.now ? Math.round(performance.now()) : (u = Math.max((new Date).getTime(), u)) - x.offset } var u = (new Date).getTime(), f = e("handle"), c = e(3), s = e("ee"), p = e(2), d = window, l = d.document, m = "addEventListener", v = "attachEvent", g = d.XMLHttpRequest, w = g && g.prototype; NREUM.o = { ST: setTimeout, SI: d.setImmediate, CT: clearTimeout, XHR: g, REQ: d.Request, EV: d.Event, PR: d.Promise, MO: d.MutationObserver }; var h = "" + location, y = { beacon: "bam.nr-data.net", errorBeacon: "bam.nr-data.net", agent: "js-agent.newrelic.com/nr-1130.min.js" }, b = g && w && w[m] && !/CriOS/.test(navigator.userAgent), x = n.exports = { offset: u, now: a, origin: h, features: {}, xhrWrappable: b, userAgent: p }; e(1), l[m] ? (l[m]("DOMContentLoaded", i, !1), d[m]("load", r, !1)) : (l[v]("onreadystatechange", o), d[v]("onload", r)), f("mark", ["firstbyte", u], null, "api"); var E = 0, O = e(5) }, {}] }, {}, ["loader"]);
    ; NREUM.loader_config = { accountID: "2427863", trustKey: "2427863", agentID: "373164788", licenseKey: "c3f7035df5", applicationID: "373164788" }
      ; NREUM.info = { beacon: "bam.nr-data.net", errorBeacon: "bam.nr-data.net", licenseKey: "c3f7035df5", applicationID: "373164788", sa: 1 }
  </script>


  <script src="/api/game-report/game-access/5f847c8cc3ba54218289d8dc/client-load-start?version=693"></script>
  <link rel="shortcut icon" type="image/png" href="/favicon.ico" />

  <script crossorigin="anonymous" type='text/javascript' src="https://cdnjs.cloudflare.com/ajax/libs/lodash.js/4.17.10/lodash.min.js"></script>

  <!-- lzstring -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/lz-string/1.4.4/lz-string.min.js"></script>

  <!-- bootstrap -->
  <script crossorigin="anonymous" src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
  <script crossorigin="anonymous" src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.0/umd/popper.min.js"></script>
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css">
  <script crossorigin="anonymous" src="https://maxcdn.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js"></script>

  <!-- context menu -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/jquery-contextmenu/2.7.1/jquery.contextMenu.min.css">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-contextmenu/2.7.1/jquery.contextMenu.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-contextmenu/2.7.1/jquery.ui.position.js"></script>

  <!-- <script crossorigin="anonymous" async='async' src='https://www.googletagservices.com/tag/js/gpt.js'></script> -->
  <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.6.3/css/all.css" integrity="sha384-UHRtZLI+pbxtHCWp1t77Bi1L4ZtiqrqD80Kn4Z8NTSRyMA2Fd33n5dQ8lWUE00s/" crossorigin="anonymous">

  <!--     Fonts and icons     -->
  <script src="/assets/js/template.js?version=693"></script>
  <script src="/assets/js/from.js"></script>
  <script src="/assets/js/mordernizer.custom.js"></script>
  <script src="/assets/js/progress-button.js?version=693"></script>

  <link href="/assets/css/common.css?version=693" rel="stylesheet" crossorigin="anonymous">
  <link href="/assets/css/custom.css?version=693" rel="stylesheet" crossorigin="anonymous">
  <link href="/assets/css/progress-button.css?version=693" rel="stylesheet" crossorigin="anonymous">

  <script async src="//api.adinplay.com/libs/aiptag/pub/BRN/modd.io/tag.min.js"></script>
  <script>
    var aiptag = aiptag || {};
    aiptag.consented = true; //GDPR setting, please set this value to false if an EU user has declined or not yet accepted marketing cookies, for users outside the EU please use true
    aiptag.cmd = aiptag.cmd || [];
    aiptag.cmd.display = aiptag.cmd.display || [];
    aiptag.cmd.player = aiptag.cmd.player || [];
  </script>
  <script crossorigin="anonymous" src="https://cdnjs.cloudflare.com/ajax/libs/limonte-sweetalert2/7.26.11/sweetalert2.all.js"></script>

  <!-- cpm star -->
  <!-- <script>

    (function (zonefile) {
      var rnd = Math.round(Math.random() * 999999);
      var s = document.createElement('script'); s.type = 'text/javascript'; s.async = true;
      var host = "enjoy.modd.io";
      if (window.location.hash == "#urlzing") { host = "//staging.urlzing.com"; }
      s.src = "//" + host + "/" + zonefile + "?rnd=" + rnd;
      var s2 = document.getElementsByTagName('script')[0];
      s2.parentNode.insertBefore(s, s2);
      var y = window.location.href.split('#')[0].split('').reduce(function (a, b) { return (a << 5) - a + b.charCodeAt(0) >>> 1 }, 0); y = (10 + ((y * 7) % 26)).toString(36) + y.toString(36);
      var drutObj = window[y] = window[y] || {};
      window.cpmstarAPI = window["_" + zonefile] = function (o) { (drutObj.cmd = drutObj.cmd || []).push(o); }
    }('gobtlrkyjI9ix7sgkstZieX5/in4y/bv8hsjqsx/ez8y5xX.js'));

  </script> -->
  
  <script>
    var _rollbarConfig = {
        accessToken: "5e8af1792a844fa2b7128d0448fb9a2a",
        captureUncaught: false,
        captureUnhandledRejections: false,
        payload: {
            environment: "production"
        },
        checkIgnore: function(isUncaught, args, payload) {
          console.log(args)
          if(isUncaught) {
            // dont log on rollbar
            return true;
          }
        }
    };
    // Rollbar Snippet
    !function(r){var e={};function o(n){if(e[n])return e[n].exports;var t=e[n]={i:n,l:!1,exports:{}};return r[n].call(t.exports,t,t.exports,o),t.l=!0,t.exports}o.m=r,o.c=e,o.d=function(r,e,n){o.o(r,e)||Object.defineProperty(r,e,{enumerable:!0,get:n})},o.r=function(r){"undefined"!=typeof Symbol&&Symbol.toStringTag&&Object.defineProperty(r,Symbol.toStringTag,{value:"Module"}),Object.defineProperty(r,"__esModule",{value:!0})},o.t=function(r,e){if(1&e&&(r=o(r)),8&e)return r;if(4&e&&"object"==typeof r&&r&&r.__esModule)return r;var n=Object.create(null);if(o.r(n),Object.defineProperty(n,"default",{enumerable:!0,value:r}),2&e&&"string"!=typeof r)for(var t in r)o.d(n,t,function(e){return r[e]}.bind(null,t));return n},o.n=function(r){var e=r&&r.__esModule?function(){return r.default}:function(){return r};return o.d(e,"a",e),e},o.o=function(r,e){return Object.prototype.hasOwnProperty.call(r,e)},o.p="",o(o.s=0)}([function(r,e,o){var n=o(1),t=o(4);_rollbarConfig=_rollbarConfig||{},_rollbarConfig.rollbarJsUrl=_rollbarConfig.rollbarJsUrl||"https://cdnjs.cloudflare.com/ajax/libs/rollbar.js/2.13.0/rollbar.min.js",_rollbarConfig.async=void 0===_rollbarConfig.async||_rollbarConfig.async;var a=n.setupShim(window,_rollbarConfig),l=t(_rollbarConfig);window.rollbar=n.Rollbar,a.loadFull(window,document,!_rollbarConfig.async,_rollbarConfig,l)},function(r,e,o){var n=o(2);function t(r){return function(){try{return r.apply(this,arguments)}catch(r){try{console.error("[Rollbar]: Internal error",r)}catch(r){}}}}var a=0;function l(r,e){this.options=r,this._rollbarOldOnError=null;var o=a++;this.shimId=function(){return o},"undefined"!=typeof window&&window._rollbarShims&&(window._rollbarShims[o]={handler:e,messages:[]})}var i=o(3),s=function(r,e){return new l(r,e)},d=function(r){return new i(s,r)};function c(r){return t(function(){var e=Array.prototype.slice.call(arguments,0),o={shim:this,method:r,args:e,ts:new Date};window._rollbarShims[this.shimId()].messages.push(o)})}l.prototype.loadFull=function(r,e,o,n,a){var l=!1,i=e.createElement("script"),s=e.getElementsByTagName("script")[0],d=s.parentNode;i.crossOrigin="",i.src=n.rollbarJsUrl,o||(i.async=!0),i.onload=i.onreadystatechange=t(function(){if(!(l||this.readyState&&"loaded"!==this.readyState&&"complete"!==this.readyState)){i.onload=i.onreadystatechange=null;try{d.removeChild(i)}catch(r){}l=!0,function(){var e;if(void 0===r._rollbarDidLoad){e=new Error("rollbar.js did not load");for(var o,n,t,l,i=0;o=r._rollbarShims[i++];)for(o=o.messages||[];n=o.shift();)for(t=n.args||[],i=0;i<t.length;++i)if("function"==typeof(l=t[i])){l(e);break}}"function"==typeof a&&a(e)}()}}),d.insertBefore(i,s)},l.prototype.wrap=function(r,e,o){try{var n;if(n="function"==typeof e?e:function(){return e||{}},"function"!=typeof r)return r;if(r._isWrap)return r;if(!r._rollbar_wrapped&&(r._rollbar_wrapped=function(){o&&"function"==typeof o&&o.apply(this,arguments);try{return r.apply(this,arguments)}catch(o){var e=o;throw e&&("string"==typeof e&&(e=new String(e)),e._rollbarContext=n()||{},e._rollbarContext._wrappedSource=r.toString(),window._rollbarWrappedError=e),e}},r._rollbar_wrapped._isWrap=!0,r.hasOwnProperty))for(var t in r)r.hasOwnProperty(t)&&(r._rollbar_wrapped[t]=r[t]);return r._rollbar_wrapped}catch(e){return r}};for(var p="log,debug,info,warn,warning,error,critical,global,configure,handleUncaughtException,handleAnonymousErrors,handleUnhandledRejection,captureEvent,captureDomContentLoaded,captureLoad".split(","),u=0;u<p.length;++u)l.prototype[p[u]]=c(p[u]);r.exports={setupShim:function(r,e){if(r){var o=e.globalAlias||"Rollbar";if("object"==typeof r[o])return r[o];r._rollbarShims={},r._rollbarWrappedError=null;var a=new d(e);return t(function(){e.captureUncaught&&(a._rollbarOldOnError=r.onerror,n.captureUncaughtExceptions(r,a,!0),e.wrapGlobalEventHandlers&&n.wrapGlobals(r,a,!0)),e.captureUnhandledRejections&&n.captureUnhandledRejections(r,a,!0);var t=e.autoInstrument;return!1!==e.enabled&&(void 0===t||!0===t||"object"==typeof t&&t.network)&&r.addEventListener&&(r.addEventListener("load",a.captureLoad.bind(a)),r.addEventListener("DOMContentLoaded",a.captureDomContentLoaded.bind(a))),r[o]=a,a})()}},Rollbar:d}},function(r,e){function o(r,e,o){if(e.hasOwnProperty&&e.hasOwnProperty("addEventListener")){for(var n=e.addEventListener;n._rollbarOldAdd&&n.belongsToShim;)n=n._rollbarOldAdd;var t=function(e,o,t){n.call(this,e,r.wrap(o),t)};t._rollbarOldAdd=n,t.belongsToShim=o,e.addEventListener=t;for(var a=e.removeEventListener;a._rollbarOldRemove&&a.belongsToShim;)a=a._rollbarOldRemove;var l=function(r,e,o){a.call(this,r,e&&e._rollbar_wrapped||e,o)};l._rollbarOldRemove=a,l.belongsToShim=o,e.removeEventListener=l}}r.exports={captureUncaughtExceptions:function(r,e,o){if(r){var n;if("function"==typeof e._rollbarOldOnError)n=e._rollbarOldOnError;else if(r.onerror){for(n=r.onerror;n._rollbarOldOnError;)n=n._rollbarOldOnError;e._rollbarOldOnError=n}e.handleAnonymousErrors();var t=function(){var o=Array.prototype.slice.call(arguments,0);!function(r,e,o,n){r._rollbarWrappedError&&(n[4]||(n[4]=r._rollbarWrappedError),n[5]||(n[5]=r._rollbarWrappedError._rollbarContext),r._rollbarWrappedError=null);var t=e.handleUncaughtException.apply(e,n);o&&o.apply(r,n),"anonymous"===t&&(e.anonymousErrorsPending+=1)}(r,e,n,o)};o&&(t._rollbarOldOnError=n),r.onerror=t}},captureUnhandledRejections:function(r,e,o){if(r){"function"==typeof r._rollbarURH&&r._rollbarURH.belongsToShim&&r.removeEventListener("unhandledrejection",r._rollbarURH);var n=function(r){var o,n,t;try{o=r.reason}catch(r){o=void 0}try{n=r.promise}catch(r){n="[unhandledrejection] error getting `promise` from event"}try{t=r.detail,!o&&t&&(o=t.reason,n=t.promise)}catch(r){}o||(o="[unhandledrejection] error getting `reason` from event"),e&&e.handleUnhandledRejection&&e.handleUnhandledRejection(o,n)};n.belongsToShim=o,r._rollbarURH=n,r.addEventListener("unhandledrejection",n)}},wrapGlobals:function(r,e,n){if(r){var t,a,l="EventTarget,Window,Node,ApplicationCache,AudioTrackList,ChannelMergerNode,CryptoOperation,EventSource,FileReader,HTMLUnknownElement,IDBDatabase,IDBRequest,IDBTransaction,KeyOperation,MediaController,MessagePort,ModalWindow,Notification,SVGElementInstance,Screen,TextTrack,TextTrackCue,TextTrackList,WebSocket,WebSocketWorker,Worker,XMLHttpRequest,XMLHttpRequestEventTarget,XMLHttpRequestUpload".split(",");for(t=0;t<l.length;++t)r[a=l[t]]&&r[a].prototype&&o(e,r[a].prototype,n)}}}},function(r,e){function o(r,e){this.impl=r(e,this),this.options=e,function(r){for(var e=function(r){return function(){var e=Array.prototype.slice.call(arguments,0);if(this.impl[r])return this.impl[r].apply(this.impl,e)}},o="log,debug,info,warn,warning,error,critical,global,configure,handleUncaughtException,handleAnonymousErrors,handleUnhandledRejection,_createItem,wrap,loadFull,shimId,captureEvent,captureDomContentLoaded,captureLoad".split(","),n=0;n<o.length;n++)r[o[n]]=e(o[n])}(o.prototype)}o.prototype._swapAndProcessMessages=function(r,e){var o,n,t;for(this.impl=r(this.options);o=e.shift();)n=o.method,t=o.args,this[n]&&"function"==typeof this[n]&&("captureDomContentLoaded"===n||"captureLoad"===n?this[n].apply(this,[t[0],o.ts]):this[n].apply(this,t));return this},r.exports=o},function(r,e){r.exports=function(r){return function(e){if(!e&&!window._rollbarInitialized){for(var o,n,t=(r=r||{}).globalAlias||"Rollbar",a=window.rollbar,l=function(r){return new a(r)},i=0;o=window._rollbarShims[i++];)n||(n=o.handler),o.handler._swapAndProcessMessages(l,o.messages);window[t]=n,window._rollbarInitialized=!0}}}}]);
    //End Rollbar Snippet
</script>


  <script>
    // Optional callback to handle response data
    // var loginCallback = function(response) {
    //   if (response) {
    //     console.log(response);
    //     console.log(response.authResponse.details);
    //   }
    // }

    window.idAsyncInit = function () { // SDK downloaded
      ID.Event.subscribe('id.init', function () { // SDK initialized
        ID.getLoginStatus(function (data) { // Try Autologin
          if (data.status == 'not_linked') {
            ID.login(loginCallback);
          }
        });


        $('#sdk-login').click(function () {
          ID.login(loginCallback);
        });
        $('#sdk-register').click(function () {
          ID.register(loginCallback);
        });
      });

      ID.init({
        appId: '5d68cad3d55930a28e5c4e28'
      });
    };
  </script>


  <!-- Hotjar Tracking Code for www.modd.io -->
  <!-- <script>
    (function (h, o, t, j, a, r) {
      h.hj = h.hj || function () { (h.hj.q = h.hj.q || []).push(arguments) };
      h._hjSettings = { hjid: 833230, hjsv: 6 };
      a = o.getElementsByTagName('head')[0];
      r = o.createElement('script'); r.async = 1;
      r.src = t + h._hjSettings.hjid + j + h._hjSettings.hjsv;
      a.appendChild(r);
    })(window, document, 'https://static.hotjar.com/c/hotjar-', '.js?sv=');
  </script> -->
</head>

<body style="background-color: black;overflow: hidden;user-select:text;">
  <script>
    // don't move this downwards becauase at the time or writing this code
    // this variable is being used in different files so we need to make sure that
    // this variable gets initialied first
    var analyticsUrl = '/';
  </script>

  
  <div class="modal" id="enter-email-modal">
    <div class="modal-dialog modal-dialog-centered">
      <div class="modal-content">
        <div class="modal-body">
          Please verify your email to participate in chat. <a target="_blank" href="/user/KIRITO253004">[Verify email]</a>
        </div>
      </div>
    </div>
  </div>
  
  <div class="modal fade p-0" id="login-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered" role="document">
        <div class="modal-content">
            <form onsubmit="userLogin(event, {reloadOnSuccess: true})" id='login-form'>
                <div class="modal-header d-none d-md-flex">
                    <h5 class="modal-title">Login</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>

                <div class="modal-body">
                    <div class="row text-center">
                        <div class="col">
                            <div id="login-error" class="alert alert-danger" style="display: none;"></div>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col-9">
                            <div class="form-group row">
                                <div class="col-12">
                                    <input class="form-control" type="text" id="username" placeholder="Username">
                                </div>
                            </div>
                            <div class="form-group row">
                                <div class="col-12">
                                    <input class="form-control" type="password" id="password" placeholder="Password">
                                </div>
                            </div>
                        </div>
                        <div class="col-3">
                            <div class="row">
                                <div class="col-12 pl-0">
                                    <button type="submit" class="btn btn-block btn-lg btn-primary login-button">
                                        <i class="d-none d-sm-inline fas fa-sign-in-alt"></i>
                                        <span>Login</span>
                                    </button>
                                </div>
                            </div>
                            <div class="row">
                                <div class="col-12 d-flex justify-content-center pt-1 pl-0">
                                    <a class="forget-password" href="" data-dismiss="modal" data-toggle="modal" data-target="#forget-password-modal">
                                        Forgot Password?
                                    </a>
                                </div>
                                <div class="col-12 d-flex justify-content-center pt-1 pl-0">
                                    <a class="forget-password" href="" data-dismiss="modal" data-toggle="modal" data-target="#forget-username-modal">
                                        Forgot Username?
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="row">
                        <div class="col-12 text-center">
                            <a href='#' class="mx-2" onclick="openTOSModal()">Terms</a> and
                            <a href='#' class="mx-2" onclick="openPPModal()">Policy</a>
                        </div>
                    </div>

                    <div class="hide-on-mobile">
                        <div class="row px-3">
                            <div class="col-12 or-separation">
                                <span>or</span>
                            </div>
                        </div>

                        <div class="row my-md-2 my-1">
                            <div class="col-12">
                                <div class="d-flex justify-content-center">
                                    <a class="btn btn-block facebook-login-button" href="/auth/facebook">
                                        <div class="d-flex justify-content-center align-items-center">
                                            <i class="fab fa-facebook-square fa-2x mr-2"></i>
                                            <span>
                                                Continue with Facebook
                                            </span>
                                        </div>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="row px-3">
                        <div class="col-12 or-separation">
                            <span>or</span>
                        </div>
                    </div>

                    <div class="row mt-1 mt-md-2">
                        <div class="col-12">
                            <button type="button" class="btn btn-lg btn-info btn-block" data-toggle="modal" data-target="#signupmodal">
                                <i class="fa fa-user-plus"></i>
                                <span>Sign Up</span>
                            </button>
                        </div>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade" id="signupmodal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true" data-backdrop="true">
    <div class="modal-dialog modal-dialog-centered" role="document" style="min-width: 500px;">
        <div class="modal-content">
            <form onsubmit="userSignup(event)">
                <div class="modal-header d-none d-md-flex">
                    <h5 class="modal-title">Sign Up</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>

                <div class="modal-body">
                    <div class="row text-center">
                        <div class="col-12">
                            <div class="alert alert-danger" style="display: none;" id="signup-error"></div>
                        </div>
                    </div>

                    <div class="row">
                        <div class="col-9">
                            <div class="form-group row">
                                <div class="col-12">
                                    <input
                                        id="signup_username" 
                                        class="form-control"
                                        type="text"
                                        title="username should be in alphanumeric"
                                        placeholder="Username"
                                        required
                                    />
                                </div>
                            </div>
                            <div class="form-group row">
                                <div class="col-12">
                                    <input id="signup_email" class="form-control" type="email" placeholder="Email" required />
                                </div>
                            </div>
                            <div class="form-group row">
                                <div class="col-12">
                                    <input id="signup_password" class="form-control" placeholder="Password" type="password" required />
                                </div>
                            </div>
                            <div class="form-group row mb-0">
                                <div class="col-12">
                                    <input id="signup_confirm_password" class="form-control" placeholder="Confirm Password" type="password" required />
                                </div>
                            </div>
                        </div>
                        <div class="col-3 d-flex pl-0">
                            <button type="submit" class="btn btn-lg btn-block btn-primary px-1">
                                <div>
                                    <i class="fa fa-user-plus"></i>
                                </div>
                                <div>
                                    <span>Sign Up</span>
                                </div>
                            </button>
                        </div>
                    </div>

                    <div class="row mt-3">
                        <div class="col-12 text-center">
                            <a href="/agreement/tos" class="mx-2" target="_blank">Terms of Service</a>
                            <a href="/agreement/pp" class="mx-2" target="_blank">Privacy Policy</a>
                        </div>
                    </div>

                    <div class="hide-on-mobile">
                        <div class="row px-3">
                            <div class="col-12 or-separation">
                                <span>or</span>
                            </div>
                        </div>

                        <div class="row mt-2">
                            <div class="col-12">
                                <a class="btn btn-block facebook-login-button" href="/auth/facebook">
                                    <div class="d-flex justify-content-center align-items-center">
                                        <i class="fab fa-facebook-square fa-2x mr-2"></i>
                                        <span>
                                            Continue with Facebook
                                        </span>
                                    </div>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade" id="forget-password-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered" role="document">
        <div class="modal-content">
            <form onsubmit="forgotPasswordSubmit(event)" novalidate>
                <div class="modal-header d-none d-md-flex">
                    <h5 class="modal-title">Request Password Reset</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>

                <div class="modal-body">
                    <div class="row text-center">
                        <div class="col-12">
                            <div class="alert text-center alert-success d-none" id="email-success">
                            </div>
                        </div>
                        <div class="col-12">
                            <div class="alert text-center alert-danger d-none" id="email-error">
                            </div>
                        </div>
                    </div>
                    <div class="form-group">
                        <input type="text" class="form-control" required id="forgetpwd-username" placeholder="Username">
                    </div>
                    <div class="form-group mb-0">
                        <input type="email" class="form-control" required id="forgetpwd-email" placeholder="Email">
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="submit" class="btn btn-lg btn-block btn-info">
                        <i class="fa fa-envelope"></i>
                        <span>Send Link to Email</span>
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade" id="forget-username-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel"
    aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered" role="document">
        <div class="modal-content">
            <form onsubmit="forgotUsernameSubmit(event)" novalidate>
                <div class="modal-header d-none d-md-flex">
                    <h5 class="modal-title">Request Username</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>

                <div class="modal-body">
                    <div class="row text-center">
                        <div class="col-12">
                            <div class="alert text-center alert-success d-none" id="forget-username-success">
                            </div>
                        </div>
                        <div class="col-12">
                            <div class="alert text-center alert-danger d-none" id="forget-username-error">
                            </div>
                        </div>
                    </div>
                    <div class="form-group mb-0">
                        <input
                            id="forget-username-email"
                            class="form-control"
                            type="email"
                            placeholder="Email"
                            required
                        >
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="submit" class="btn btn-lg btn-block btn-info">
                        <i class="fa fa-envelope"></i>
                        <span>Send Link to Email</span>
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade p-0" id="quick-signup-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered" role="document">
        <div class="modal-content">
            <form onsubmit="quickSignup(event)" id='quick-signup-form'>
                <div class="modal-header">
                    <h5 class="modal-title">Enter your username</h5>
                </div>

                <div class="modal-body">
                    <div class="row text-center">
                        <div class="col">
                            <div class="alert alert-danger quick-signup-error" style="display: none;"></div>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col-9 pr-0">
                            <div class="form-group row mb-0">
                                <div class="col-12">
                                    <input class="form-control" type="text" id="username" pattern="[a-z0-9A-Z]*" placeholder="Username">
                                </div>
                            </div>
                        </div>
                        <div class="col-3">
                            <button class="btn btn-info btn-block" type="submit">
                                <span>Enter</span>
                            </button>
                        </div>
                    </div>

                    <div class="row">
                        <div class="col-12 text-center">
                            <small style="font-size:11px;">By entering username, you agree to our
                                <a href='#' onclick="openTOSModal()">Terms</a> and
                                <a href='#' onclick="openPPModal()">Policy</a>
                            </small>
                        </div>
                    </div>

                    <div class="row my-2 text-center">
                        <div class="col-12">
                            Already have an Account? <a href='#' onclick="openLoginModal()">Login</a>
                        </div>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade" id="tos-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header d-none d-md-flex">
                <h5 class="modal-title">Terms of Service</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <!-- dont put src directly here because it will load tos whenever login page is loaded
                and it messes up google analytics look at openTOSModal() -->
                <iframe width="100%" height="400" frameborder="0"></iframe>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="pp-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header d-none d-md-flex">
                <h5 class="modal-title">Privacy Policy</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <!-- dont put src directly here because it will load pp whenever login page is loaded
                and it messes up google analytics, look at openPPModal() -->
                <iframe width="100%" height="400" frameborder="0"></iframe>
            </div>
        </div>
    </div>
</div>
    
  
<div class="modal fade p-0" id="login-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered" role="document">
        <div class="modal-content">
            <form onsubmit="userLogin(event, {reloadOnSuccess: true})" id='login-form'>
                <div class="modal-header d-none d-md-flex">
                    <h5 class="modal-title">Login</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>

                <div class="modal-body">
                    <div class="row text-center">
                        <div class="col">
                            <div id="login-error" class="alert alert-danger" style="display: none;"></div>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col-9">
                            <div class="form-group row">
                                <div class="col-12">
                                    <input class="form-control" type="text" id="username" placeholder="Username">
                                </div>
                            </div>
                            <div class="form-group row">
                                <div class="col-12">
                                    <input class="form-control" type="password" id="password" placeholder="Password">
                                </div>
                            </div>
                        </div>
                        <div class="col-3">
                            <div class="row">
                                <div class="col-12 pl-0">
                                    <button type="submit" class="btn btn-block btn-lg btn-primary login-button">
                                        <i class="d-none d-sm-inline fas fa-sign-in-alt"></i>
                                        <span>Login</span>
                                    </button>
                                </div>
                            </div>
                            <div class="row">
                                <div class="col-12 d-flex justify-content-center pt-1 pl-0">
                                    <a class="forget-password" href="" data-dismiss="modal" data-toggle="modal" data-target="#forget-password-modal">
                                        Forgot Password?
                                    </a>
                                </div>
                                <div class="col-12 d-flex justify-content-center pt-1 pl-0">
                                    <a class="forget-password" href="" data-dismiss="modal" data-toggle="modal" data-target="#forget-username-modal">
                                        Forgot Username?
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="row">
                        <div class="col-12 text-center">
                            <a href='#' class="mx-2" onclick="openTOSModal()">Terms</a> and
                            <a href='#' class="mx-2" onclick="openPPModal()">Policy</a>
                        </div>
                    </div>

                    <div class="hide-on-mobile">
                        <div class="row px-3">
                            <div class="col-12 or-separation">
                                <span>or</span>
                            </div>
                        </div>

                        <div class="row my-md-2 my-1">
                            <div class="col-12">
                                <div class="d-flex justify-content-center">
                                    <a class="btn btn-block facebook-login-button" href="/auth/facebook">
                                        <div class="d-flex justify-content-center align-items-center">
                                            <i class="fab fa-facebook-square fa-2x mr-2"></i>
                                            <span>
                                                Continue with Facebook
                                            </span>
                                        </div>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="row px-3">
                        <div class="col-12 or-separation">
                            <span>or</span>
                        </div>
                    </div>

                    <div class="row mt-1 mt-md-2">
                        <div class="col-12">
                            <button type="button" class="btn btn-lg btn-info btn-block" data-toggle="modal" data-target="#signupmodal">
                                <i class="fa fa-user-plus"></i>
                                <span>Sign Up</span>
                            </button>
                        </div>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade" id="signupmodal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true" data-backdrop="true">
    <div class="modal-dialog modal-dialog-centered" role="document" style="min-width: 500px;">
        <div class="modal-content">
            <form onsubmit="userSignup(event)">
                <div class="modal-header d-none d-md-flex">
                    <h5 class="modal-title">Sign Up</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>

                <div class="modal-body">
                    <div class="row text-center">
                        <div class="col-12">
                            <div class="alert alert-danger" style="display: none;" id="signup-error"></div>
                        </div>
                    </div>

                    <div class="row">
                        <div class="col-9">
                            <div class="form-group row">
                                <div class="col-12">
                                    <input
                                        id="signup_username" 
                                        class="form-control"
                                        type="text"
                                        title="username should be in alphanumeric"
                                        placeholder="Username"
                                        required
                                    />
                                </div>
                            </div>
                            <div class="form-group row">
                                <div class="col-12">
                                    <input id="signup_email" class="form-control" type="email" placeholder="Email" required />
                                </div>
                            </div>
                            <div class="form-group row">
                                <div class="col-12">
                                    <input id="signup_password" class="form-control" placeholder="Password" type="password" required />
                                </div>
                            </div>
                            <div class="form-group row mb-0">
                                <div class="col-12">
                                    <input id="signup_confirm_password" class="form-control" placeholder="Confirm Password" type="password" required />
                                </div>
                            </div>
                        </div>
                        <div class="col-3 d-flex pl-0">
                            <button type="submit" class="btn btn-lg btn-block btn-primary px-1">
                                <div>
                                    <i class="fa fa-user-plus"></i>
                                </div>
                                <div>
                                    <span>Sign Up</span>
                                </div>
                            </button>
                        </div>
                    </div>

                    <div class="row mt-3">
                        <div class="col-12 text-center">
                            <a href="/agreement/tos" class="mx-2" target="_blank">Terms of Service</a>
                            <a href="/agreement/pp" class="mx-2" target="_blank">Privacy Policy</a>
                        </div>
                    </div>

                    <div class="hide-on-mobile">
                        <div class="row px-3">
                            <div class="col-12 or-separation">
                                <span>or</span>
                            </div>
                        </div>

                        <div class="row mt-2">
                            <div class="col-12">
                                <a class="btn btn-block facebook-login-button" href="/auth/facebook">
                                    <div class="d-flex justify-content-center align-items-center">
                                        <i class="fab fa-facebook-square fa-2x mr-2"></i>
                                        <span>
                                            Continue with Facebook
                                        </span>
                                    </div>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade" id="forget-password-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered" role="document">
        <div class="modal-content">
            <form onsubmit="forgotPasswordSubmit(event)" novalidate>
                <div class="modal-header d-none d-md-flex">
                    <h5 class="modal-title">Request Password Reset</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>

                <div class="modal-body">
                    <div class="row text-center">
                        <div class="col-12">
                            <div class="alert text-center alert-success d-none" id="email-success">
                            </div>
                        </div>
                        <div class="col-12">
                            <div class="alert text-center alert-danger d-none" id="email-error">
                            </div>
                        </div>
                    </div>
                    <div class="form-group">
                        <input type="text" class="form-control" required id="forgetpwd-username" placeholder="Username">
                    </div>
                    <div class="form-group mb-0">
                        <input type="email" class="form-control" required id="forgetpwd-email" placeholder="Email">
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="submit" class="btn btn-lg btn-block btn-info">
                        <i class="fa fa-envelope"></i>
                        <span>Send Link to Email</span>
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade" id="forget-username-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel"
    aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered" role="document">
        <div class="modal-content">
            <form onsubmit="forgotUsernameSubmit(event)" novalidate>
                <div class="modal-header d-none d-md-flex">
                    <h5 class="modal-title">Request Username</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>

                <div class="modal-body">
                    <div class="row text-center">
                        <div class="col-12">
                            <div class="alert text-center alert-success d-none" id="forget-username-success">
                            </div>
                        </div>
                        <div class="col-12">
                            <div class="alert text-center alert-danger d-none" id="forget-username-error">
                            </div>
                        </div>
                    </div>
                    <div class="form-group mb-0">
                        <input
                            id="forget-username-email"
                            class="form-control"
                            type="email"
                            placeholder="Email"
                            required
                        >
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="submit" class="btn btn-lg btn-block btn-info">
                        <i class="fa fa-envelope"></i>
                        <span>Send Link to Email</span>
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade p-0" id="quick-signup-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered" role="document">
        <div class="modal-content">
            <form onsubmit="quickSignup(event)" id='quick-signup-form'>
                <div class="modal-header">
                    <h5 class="modal-title">Enter your username</h5>
                </div>

                <div class="modal-body">
                    <div class="row text-center">
                        <div class="col">
                            <div class="alert alert-danger quick-signup-error" style="display: none;"></div>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col-9 pr-0">
                            <div class="form-group row mb-0">
                                <div class="col-12">
                                    <input class="form-control" type="text" id="username" pattern="[a-z0-9A-Z]*" placeholder="Username">
                                </div>
                            </div>
                        </div>
                        <div class="col-3">
                            <button class="btn btn-info btn-block" type="submit">
                                <span>Enter</span>
                            </button>
                        </div>
                    </div>

                    <div class="row">
                        <div class="col-12 text-center">
                            <small style="font-size:11px;">By entering username, you agree to our
                                <a href='#' onclick="openTOSModal()">Terms</a> and
                                <a href='#' onclick="openPPModal()">Policy</a>
                            </small>
                        </div>
                    </div>

                    <div class="row my-2 text-center">
                        <div class="col-12">
                            Already have an Account? <a href='#' onclick="openLoginModal()">Login</a>
                        </div>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade" id="tos-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header d-none d-md-flex">
                <h5 class="modal-title">Terms of Service</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <!-- dont put src directly here because it will load tos whenever login page is loaded
                and it messes up google analytics look at openTOSModal() -->
                <iframe width="100%" height="400" frameborder="0"></iframe>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="pp-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header d-none d-md-flex">
                <h5 class="modal-title">Privacy Policy</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <!-- dont put src directly here because it will load pp whenever login page is loaded
                and it messes up google analytics, look at openPPModal() -->
                <iframe width="100%" height="400" frameborder="0"></iframe>
            </div>
        </div>
    </div>
</div>
    

<div class="modal fade" id="create-game-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Choose a Template!</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <div class="row">
                    <div id="wizard" class="w-100"></div>
                </div>
            </div>
        </div>
    </div>
</div>
<script>
    $('#create-game-modal').on('hidden.bs.modal', function () {
        window.wizardRef.firstStep();
    });
</script>

<div class="modal fade" id="access-denind-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Access Denied</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <p>You're allowed to create up to 10 games this time. If you want to make more games, please ask
                    our mods in
                    Modd.io Discord server</p>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="contact-us-modal" tabindex="-1" role="dialog">
    <div class="modal-dialog modal-lg modal-dialog-centered" role="document">
        <div class="modal-content">
            <div class="modal-body p-0" style="height: 80vh;">
            </div>
        </div>
    </div>
</div>
<script>
    $('#contact-us-modal').on('shown.bs.modal', function () {
        var iframe = $('<iframe class= "h-100 w-100" src = "https://forms.gle/D4fpmC8jUWkpXiSd9" frameborder = "0"></iframe >');
        $('#contact-us-modal .modal-body').html('').append(iframe);
    });
</script>

<div class="modal fade" id="no-email-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Access Denied</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <p>May be your email address is not configured/verified. Please configure/verify your email address. To
                    configure/verify
                    please click configure
                </p>
            </div>
            <div class="modal-footer">
                
                <a href='user/KIRITO253004' class='btn btn-primary'>Configure</a>
                
            </div>
        </div>
    </div>
</div>

<div class="modal fade modal-md" id="paypal-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Paypal Account Email Address</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <Form id='paypal-modal-form' onsubmit="updatePaypalEmailaddress(event)">
                <div class="modal-body">
                    <div class="form-group row">
                        <label for="staticEmail" class="col-sm-5 col-form-label">Paypal email address</label>
                        <div class="col-sm-7">
                            <input type="email" class="form-control" id="payPalEmail" required>
                        </div>
                    </div>
                    <div class="text-center">
                        <small>This email will be used to pay you if you create good games.</small>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type='submit' class='btn btn-primary'> Update</button>
                </div>
            </Form>
        </div>
    </div>
</div>

<div class="modal fade" id="email-verification-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Email Verification</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <p>Your Email is not being verified. Please click on verify to send verification link to your email</p>
            </div>
            <div class="modal-footer">
                
                <a onclick="emailVerification()" style='color: white;' class='btn btn-primary cursor-pointer'>Verify</a>
                
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="tile-selection-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Select Tile</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <div id='map-pallet-img' class="d-flex justify-content-center"></div>
            </div>
            <div class="modal-footer">

            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="report-issue-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Report Issue</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <form onsubmit='handleReportSubmit(event)' id='report-issue-form'>
                <div class="modal-body">
                    <div class="form-group">
                        <label for="issue">Issue</label>
                        <select class="form-control" id="issue" required>
                            <option value="game_doesn't_work">Game doesn't work</option>
                            <option value='copyright_infringement'>Copyright infringement</option>
                            <option value='other'>Other</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="description">Description</label>
                        <textarea class="form-control" id="description" rows="3" required></textarea>
                    </div>
                    <div class="form-group">
                        <label for="whoareyou">Who are you?</label>
                        <textarea class="form-control" rows="3" id='whoareyou'></textarea>
                    </div>
                    <div class="form-group">
                        <label for="contactEmail">how can we contact you? </label>
                        <input type="email" class="form-control" placeholder='Your email address' id="contactEmail" required>
                    </div>
                </div>
                <div class="modal-footer" style='justify-content: space-between !important;'>
                    <button type='button' data-dismiss="modal" aria-label="Close" class='btn btn-danger'>Cancel</button>
                    <button type='submit' class='btn btn-info'>Report</button>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade" id="youtubeModal" tabindex="-1" role="dialog" data-backdrop="static" data-keyboard="false">
    <div class="modal-dialog modal-lg modal-xl" role="document">
        <div class="modal-content" id='modal-for-youtube'>
            <div class="modal-header">
                <h5 class="modal-title" id="videoName"></h5>
                <button type="button" class="close" onclick='removeVideoFromIframe()' data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <div class='text-center' id='video-div'>

                </div>
            </div>
        </div>
    </div>
</div>

<div class="modal" id="region-modal-client" tabindex="-1" role="dialog">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title" id="region-modal-title">Update region</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <form id='region-form'>
                <div class="modal-body">
                    <div class="form-group row">
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Key</label>
                        <div class="col-sm-10">
                            <input type="text" class="form-control" placeholder='key' id="region-modal-key" required>
                        </div>
                    </div>
                    <div class="form-group row" style='display:none'>
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Default Key </label>
                        <div class="col-sm-10">
                            <input type="text" class="form-control" disabled placeholder='datatype' id="region-modal-defaultKey" required>
                        </div>
                    </div>
                    <div class="form-group row" style='display:none'>
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Datatype </label>
                        <div class="col-sm-10">
                            <input type="text" class="form-control" disabled placeholder='datatype' id="region-modal-datatype" required>
                        </div>
                    </div>
                    <div class="form-group row">
                        <label for="inputEmail3" class="col-sm-2 col-form-label">X </label>
                        <div class="col-sm-4">
                            <input type="text" class="form-control restrict-number" placeholder='x' id="region-modal-x" required>
                        </div>
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Y </label>
                        <div class="col-sm-4">
                            <input type="text" class="form-control restrict-number" placeholder='y' id="region-modal-y" required>
                        </div>
                    </div>
                    <div class="form-group row">
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Width </label>
                        <div class="col-sm-4">
                            <input type="text" class="form-control restrict-number" placeholder='width' id="region-modal-width" required>
                        </div>
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Height </label>
                        <div class="col-sm-4">
                            <input type="text" class="form-control restrict-number" placeholder='height' id="region-modal-height" required>
                        </div>
                    </div>
                </div>
                <div class='modal-footer' style="justify-content: space-between;">
                    <button class='btn btn-danger' id='region-delete-btn' tabindex="-1">
                        <i class='fa fa-times'></i> Delete</button>
                    <div>
                        <button class='btn btn-primary' id='region-update-btn' type='submit'>
                            <i class='fa fa-pencil'></i> Update</button>
                        <button class='btn btn-info' data-dismiss="modal" aria-label="Close">
                            <i class='fa fa-times'></i> Cancel</button>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal" id="entities-modal" tabindex="-1" role="dialog" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 id="entity-modal-title">Select entity to place on the map</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close" onclick="$('#entities-modal').hide()">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <form id='entities-form'>
                <div class="modal-body">
                    <div class="form-group row">
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Entity Type</label>
                        <div class="col-sm-10">
                            <select class="form-control" name="entity-type" id="entity-type" required>
                                <option value="unitTypes">Units</option>
                                <option value="itemTypes">Items</option>
                                <option value="projectileTypes">Projectiles</option>
                            </select>
                        </div>
                    </div>
                    <div class="form-group row d-none" id="player-list-div">
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Owned by (AI player) </label>
                        <div class="col-sm-10">
                            <select class="form-control" name="entity-player" id="player-list" required>
                                <option value="">select player</option>
                            </select>
                        </div>
                    </div>
                    <div class="form-group row">
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Entity </label>
                        <div class="col-sm-10">
                            <select class="form-control" name="entity" id="entities-list" required>
                                <option value="">select entity</option>
                            </select>
                        </div>
                    </div>
                    <div class="entity-hidden d-none">
                        <input type="text" class="d-none" name="entity-index" required>
                        <input type="text" class="d-none" name="entity-isEdit" required>
                        <div class="form-group row">
                            <label for="inputEmail3" class="col-sm-2 col-form-label">X </label>
                            <div class="col-sm-2">
                                <input type="text" class="form-control" name="entity-x" required>
                            </div>
                            <label for="inputEmail3" class="col-sm-1 col-form-label">Y </label>
                            <div class="col-sm-2">
                                <input type="text" class="form-control" name="entity-y" required>
                            </div>
                            <label for="inputEmail3" class="col-sm-3 col-form-label">Rotation (degree)</label>
                            <div class="col-sm-2">
                                <input type="text" class="form-control" name="entity-rotation" required>
                            </div>
                        </div>
                        <div class="form-group row">
                            <label for="inputEmail3" class="col-sm-2 col-form-label">Width </label>
                            <div class="col-sm-4">
                                <input type="text" class="form-control" placeholder='width' name="entity-width" required>
                            </div>
                            <label for="inputEmail3" class="col-sm-2 col-form-label">Height </label>
                            <div class="col-sm-4">
                                <input type="text" class="form-control" placeholder='height' name="entity-height" required>
                            </div>
                        </div>
                    </div>
                </div>
                <div class='modal-footer text-right' style="justify-content: space-between;">
                    <div>
                        <button type="button" class='btn btn-danger entity-hidden d-none' id='entity-delete' tabindex="-1">
                            <i class='fa fa-times'></i>
                            Delete
                        </button>
                    </div>
                    <div>
                        <button class='btn btn-primary ' id='entity-save' type='submit'>
                            Select
                        </button>
                        <button type="button" class='btn btn-info entity-hidden d-none' data-dismiss="modal" aria-label="Close" onclick="$('#entities-modal').hide()">
                            <i class='fa fa-times'></i> Cancel
                        </button>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal" id="debris-modal" tabindex="-1" role="dialog">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title" id="region-modal-title">Update debris</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <form id='debris-form'>
                <div class="modal-body">
                    <div class="form-group row">
                        <label for="inputEmail3" class="col-sm-1 col-form-label">Name </label>
                        <div class="col-sm-11">
                            <input type="text" class="form-control" placeholder='name' id="debris-name">
                        </div>
                    </div>
                    <div class="form-group row" style='display:none'>
                        <label for="inputEmail3" class="col-sm-1 col-form-label">Gid </label>
                        <div class="col-sm-11">
                            <input type="text" class="form-control" placeholder='gid' id="debris-gid" required>
                        </div>
                    </div>
                    <div class="form-group row" style='display:none'>
                        <label for="inputEmail3" class="col-sm-1 col-form-label">visible </label>
                        <div class="col-sm-11">
                            <!-- <input type="text" class="form-control" placeholder='datatype' id="debris-visible"> -->
                            <div class="btn-group btn-group-toggle" data-toggle="buttons">
                                <label class="btn btn-primary active" id='visible-true'>
                                    <input type="radio" name="options" id="option1" value='true' autocomplete="off" checked> Yes
                                </label>
                                <label class="btn btn-primary" id='visible-false'>
                                    <input type="radio" name="options" id="option2" value='false' autocomplete="off">
                                    No
                                </label>
                            </div>
                        </div>
                    </div>
                    <div class="form-group row" style='display:none'>
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Id </label>
                        <div class="col-sm-10">
                            <input type="text" class="form-control" placeholder='datatype' id="debris-id">
                        </div>
                    </div>
                    <div class="form-group row">
                        <label for="inputEmail3" class="col-sm-1 col-form-label">Width </label>
                        <div class="col-sm-5">
                            <input type="text" class="form-control restrict-number" step='any' placeholder='width' id="debris-width">
                        </div>
                        <label for="inputEmail3" class="col-sm-1 col-form-label">Height </label>
                        <div class="col-sm-5">
                            <input type="text" class="form-control restrict-number" step='any' placeholder='height' id="debris-height">
                        </div>
                    </div>
                    <div class="form-group row">
                        <label for="inputEmail3" class="col-sm-1 col-form-label">X </label>
                        <div class="col-sm-3">
                            <input type="text" class="form-control restrict-number" step='any' placeholder='width' id="debris-x">
                        </div>
                        <label for="inputEmail3" class="col-sm-1 col-form-label">Y </label>
                        <div class="col-sm-3">
                            <input type="text" class="form-control restrict-number" step='any' placeholder='height' id="debris-y">
                        </div>
                        <label for="inputEmail3" class="col-sm-1 col-form-label">Rotation </label>
                        <div class="col-sm-3">
                            <input type="text" class="form-control restrict-number" step='any' placeholder='rotation' id="debris-rotation">
                        </div>
                    </div>
                    <div class="form-group row">
                        <label for="inputEmail3" class="col-sm-1 col-form-label">Density </label>
                        <div class="col-sm-3">
                            <input type="text" class="form-control restrict-number" step='any' placeholder='density' id="debris-density">
                        </div>
                        <label for="inputEmail3" class="col-sm-1 col-form-label">Friction </label>
                        <div class="col-sm-3">
                            <input type="text" class="form-control restrict-number" step='any' placeholder='density' id="debris-friction">
                        </div>
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Restitution </label>
                        <div class="col-sm-2">
                            <input type="text" class="form-control restrict-number" step='any' placeholder='restitution' id="debris-restitution">
                        </div>
                    </div>
                    <div class="form-group row">
                        <label for="inputEmail3" class="col-sm-2 col-form-label">Body type </label>
                        <div class="col-sm-3">
                            <select id='debris-type' class="form-control">
                                <option value='static'>static</option>
                                <option value='dynamic'>dynamic</option>
                            </select>
                        </div>
                    </div>
                </div>
                <div class='modal-footer' style="justify-content: space-between;">
                    <button class='btn btn-danger' id='debris-delete'>
                        <i class='fa fa-times'></i> Delete</button>
                    <div>
                        <button class='btn btn-primary' id='debris-update'>
                            <i class='fa fa-pencil-alt'></i> Update</button>
                        <button class='btn btn-info' data-dismiss="modal" aria-label="Close">
                            <i class='fa fa-times'></i> Cancel</button>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>

<div class="modal fade" id="logout-info" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Warning</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <span>
                    You are about to log out without setting your recovery email. This means you may permanently lose
                    access to this account. Are you sure you want to Proceed?
                </span>
                <br />
                <div class="alert alert-info mt-4">
                    <strong>
                        We suggest you to set email address and get it verified first.
                    </strong>
                </div>
            </div>
            <div class="modal-footer">
                <button class="btn btn-secondary" data-dismiss="modal">
                    Cancel
                </button>

                
                <a href="/user/KIRITO253004" class='btn btn-primary cursor-pointer'>Set Email
                    Address</a>
                

                <button class="btn btn-danger" onclick="logoutUser()" data-dismiss="modal">
                    Yes, Log out
                </button>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="coin-shop" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Coin Shop</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <div class="row justify-content-center">
                    <div class="col-9">
                        <div class="coin-shop p-0">
    <div class="coin-offer-container btn-purchase-coins text-center py-3 mr-3" name="1.99">
        <div class="coin-offer-ui w-100 d-flex justify-content-center">

            <img src="/assets/images/coin-pack-1.png" class="p-2 w-100 mobile-img" alt="coin" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$1.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 mr-3 btn-purchase-coins" name="4.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center">

            <img src="/assets/images/coin-pack-2.png" class="p-2 w-100 mobile-img" alt="coin-pack-2" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">1,500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$4.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 mr-3 btn-purchase-coins" name="9.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center">
            <img src="/assets/images/coin-pack-3.png" class="p-2 w-100 mobile-img" alt="coin-pack-3" />
            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">3,500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$9.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 btn-purchase-coins" name="19.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center align-items-center h-100">
            <img src="/assets/images/coin-pack-4.png" class="p-2 w-100 mobile-img" alt="coin-pack-4" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">8,000</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$19.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>
</div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="refresh-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <!-- <div class="modal-header">
                <h5 class="modal-title">Refresh</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div> -->

            <div class="modal-body">
                <div class="row">
                    <div class="col-10 offset-1">
                        Server stopped responding. Would you like to refresh this page?
                    </div>
                </div>
            </div>

            <div class="modal-footer py-2">
                <button class="btn btn-primary" onclick="window.location.reload()">
                    <i class="fa fa-sync mr-2"></i>
                    Refresh
                </button>
                <button class="btn btn-secondary" type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <!-- <i class="fa fa-time mr-2"></i> -->
                    Close
                </button>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="add-friends-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Add Friends</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>

            <div class="modal-body">
                <div class="input-group my-3">
                    <input type="text" class="form-control" id="add-friend-typeahead" autocomplete="off" placeholder="Search Users..." data-user-id="" />
                    <div class="input-group-append">
                        <button class="btn btn-primary disabled" id="add-friend" type="button" onclick="sendFriendRequest()">
                            Add Friend
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>
  <div class='alert alert-warning' id='item-purchase-warning'>
  </div>

  <div id="featured-youtuber" style="display:none;">
    <div>
      <h5 class='m-0'>
        Watch
        <a id="featured-youtuber-link" href='' target='_black'>
        </a>
        play!
      </h5>
      <small>
        <a href='/youtuber/cCdse8Xa'>Apply here to become our featured Youtuber</a>
      </small>
    </div>
  </div>
  
  <script>
    $(document).ready(function () {
        $.ajax('/showads.js')
            .done(function () {
                if (typeof gameId != 'undefined') {
                    // countAdImpression(gameId, 'banner', 2);
                }
                adBlockStatus(false);
            })
            .fail(function (d) {
                if (d.status === 0 || d.statusText == 'error') {
                    window.adBlockEnabled = true;
                    adBlockStatus(true);
                }
            });
    });
</script>

  
  <style>
    .xpaystation-widget-lightbox {
      z-index: 110000 !important;
    }

    .modal {
      z-index: 99999;
    }

    .swal2-container.swal2-shown {
      z-index: 100000
    }
  </style>
  
    <!-- adinplay -->
    
    <div id="preroll" style="z-index:40000; position: absolute; display:none" class="absolute-center"></div>
    <div id="user-permission-tracker"></div>
    <div class='d-flex justify-content-center'>
      <div class="alert alert-secondary text-center cursor-pointer bg-light" id="disable-ads-be-our-patron" style="position:absolute;z-index:40001;display: none;" onclick="ige.shop.openModdShop('', '#disable-ads-shop');">
        <strong class="text-primary">Wanna disable Ads? Get "Disable Ads" package!</strong>
      </div>
    </div>
    
  

  <div class="modal text-center" tabindex="-1" id="gameover-modal" role="dialog" style=" top: 15%">
    <div class="modal-dialog modal-lg" role="document">
      <div class="modal-content">

        <div class="modal-body">
          <ul class="list-group" id="survivor-list">

          </ul>
        </div>
      </div>
    </div>
  </div>
  
  <div class="modal fade" tabindex="-1" id="server-disconnect-modal" role="dialog" style=" top: 15%">
    <div class="modal-dialog" role="document">
      <div class="modal-content">
        <div class="modal-header d-flex hide-on-mobile">
          <h5 class="modal-title">Connection Lost</h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>
        <div class="modal-body">
          Lost connection to the game server. Please refresh this page or visit our homepage.
        </div>
        <div class="border-top p-3">
          <div class="row">
            <div class="col-12 col-md-6">
              <a href="/" class="btn btn-primary btn-block">
                <i class="fa fa-home"></i> Return to homepage
              </a>
            </div>

            <div class="col-12 col-md-6 mt-3 mt-md-0">
              <a onClick="clearRefreshInterval(); window.location.href = window.location.pathname;" class="btn btn-info text-white btn-block">
                <i class="fa fa-sync"></i>
                <span id="connection-lost-refresh">Refresh</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="modal fade" tabindex="-1" id="setting-modal" role="dialog">
    <div class="modal-dialog" role="document">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Settings</h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>
        <div class="modal-body">
          <div class="row mb-2">
            <div class='col-sm-4'>
              <label>Sound</label>
            </div>
            <div class='col-sm-8'>
              <div class="btn-group btn-group-toggle btn-group-sm" data-toggle="buttons">
                <label class="btn btn-success" id="sound-on" style="width:100px">
                  <input type="radio" name="options" autocomplete="off" checked> On
                </label>
                <label class="btn btn-light" id="sound-off" style="width:100px">
                  <input type="radio" name="options" autocomplete="off"> Off
                </label>
              </div>
            </div>

          </div>
          <div class="row mb-2">
            <div class='col-sm-4'>
              <label>Music</label>
            </div>
            <div class='col-sm-8'>
              <div class="btn-group btn-group-toggle btn-group-sm" data-toggle="buttons">
                <label class="btn btn-success" id="music-on" style="width:100px">
                  <input type="radio" name="options" autocomplete="off" checked> On
                </label>
                <label class="btn btn-light" id="music-off" style="width:100px">
                  <input type="radio" name="options" autocomplete="off"> Off
                </label>
              </div>
            </div>
          </div>
          <div class="row">
            <div class='col-sm-4'>
              <label>Resolution</label>
            </div>
            <div class='col-sm-8'>
              <div class="btn-group btn-group-toggle btn-group-sm" data-toggle="buttons">
                <label class="btn btn-light" id="resolution-low" style="width:100px">
                  <input type="radio" name="options" autocomplete="off"> Low (Faster)
                </label>
                <label class="btn btn-success" id="resolution-high" style="width:100px">
                  <input type="radio" name="options" autocomplete="off" checked> High
                </label>
              </div>
            </div>
          </div>

          <div class="row mt-4">
            <div class="col-sm-12">
              <strong>
                For Chrome or Opera users
              </strong>
            </div>
            <div class="col-sm-12">
              Enable Hardware Acceleration in your browser to get better experience, visit
              <a href="https://www.lifewire.com/hardware-acceleration-in-chrome-4125122" target="_blank">
                https://www.lifewire.com/hardware-acceleration-in-chrome-4125122
              </a>
              for more details.
            </div>
          </div>
        </div>
        <div class="modal-footer">
          <button type="button" class="btn btn-primary" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">Close</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <div class="modal fade" id="error-log-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document" style="width: 90%;max-width:1200px;">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Error Logs</h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>

        <div class="modal-body" id='error-log-content' style='overflow-y: auto;max-height: 500px;'></div>
      </div>
    </div>
  </div>

  <div class="modal fade" id="event-logs-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel"
    aria-hidden="true">
    <div class="modal-dialog" role="document">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Something went wrong</h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>
  
        <div class="modal-body">
          <div id="event-logs-content"></div>

          <div>
            <span>
              Something went wrong, help us by sending the logs mentioned above on
            </span>
            <a
              href="https://discord.gg/XRe8T7K"
              target="_blank"
              role="button"
            >
              <i class="fab fa-discord fa-lg"></i>
            </a>
            <span>
              or email us at
            </span>
            <a href="/cdn-cgi/l/email-protection#68090c0501062805070c0c460107"><span class="__cf_email__" data-cfemail="254441484c4b65484a41410b4c4a">[email&#160;protected]</span></a>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="modal fade" id="dev-status-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document" style="width: 90%;max-width:1200px;">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Status</h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>

        <div class="modal-body" id='dev-status-content'></div>
      </div>
    </div>
  </div>

  <div id="menu-button-container" class="row pointer-events-none" style="left: 0px; right: 0; text-align: right;">
    <div class="col-3 pr-2 pl-0 pointer-events-all">
      <div id="modd-shop-div" class="h-100 align-items-center">
        <div id="top-menu-buttons" class="float-left mr-2" role="group">
          <button type="button" class="btn btn-secondary open-menu-button" style="display:none">
            <i class="fa fa-bars" aria-hidden="true"></i>
            <span class="d-none d-md-inline">Menu</span>
          </button>
          <button type="button" class="btn btn-secondary" id='mobile-chat-button' onclick="$('#chat-message-input').show(); $('#chat-message-input input').focus()" style="display:none">
            <i class="fas fa-comment" aria-hidden="true"></i>
          </button>
          <!-- <button type="button" class="btn btn-secondary" id='mobile-chat-toggle-button' onclick="$('#mobile-chat-box').toggle('d-none');" style="display:none">
            <i class="fas fa-comments" aria-hidden="true"></i>
          </button> -->
          <button type="button" class="btn btn-secondary open-modd-shop-button" id="mobile-shop-button" style="display:none">
            <i class="fas fa-tshirt" aria-hidden="true"></i>
          </button>
          <!-- <button type="button" class="btn btn-secondary d-block d-md-none" id='logout' onclick="logout()">
            <i class="fas fa-power-off" aria-hidden="true"></i>
          </button> -->
        </div>

        <!-- dev panels -->
        <button id="toggle-dev-panels" onclick="toggleDevConsole()" style="display: none;" class="btn btn-danger hide-on-mobile float-left">
          Dev Console
        </button>
        <button class="btn btn-warning hide-on-mobile" style="z-index:9999;display: none;margin-left: 10px;" id="kick-player">
          Moderate
        </button>
      </div>
    </div>
    <div id="counter" class="col-6 p-0 d-flex align-items-center justify-content-center">
      <div class="ui-text-top dark-bg text-center"></div>
      <div class="highscore-text" style="z-index:9000;font-size:4rem">
      </div>
    </div>
    <div id="login-div" class="text-right pointer-events-all hide-on-mobile col-3 pl-2 py-0 pr-0 user-select-none" style="font-size: 0.5rem;">
      
      <div>
        <div>
          <div style="display: inline;">
            Connected
            <span id="server-text"></span>
          </div>
        </div>
        <div style="display:block;text-align: right;">
          <small>
            <span id='updateping'>0</span> ms
            <span id='updatefps'>0</span> fps
          </small>
        </div>
      </div>
      
    </div>

    <div
      id="game-suggestions-card"
      class="d-none d-xl-none card mt-2 pointer-events-all dark-bg p-0"
      style="width: 18rem; display: none;"
    >
      <div class="card-body p-1 text-light">
        <div class="d-flex justify-content-between align-items-center p-1 border-bottom">
          <div>
            <span class="card-title my-1">Trending games</span>
          </div>
          <div class="pb-1">
            <button onclick="closeGamesSuggestionCard()" type="button" class="close" data-dismiss="modal" aria-label="Close">
              <span aria-hidden="true">&times;</span>
            </button>
          </div>
        </div>
        <ul class="list-group list-group-flush">
        </ul>
      </div>
    </div>

    <!-- <div id="invite-players-card" class="card mt-2 pointer-events-all dark-bg p-0" style="width: 18rem; display: none;">
      <div class="card-body p-1 text-light">
        <div class="d-flex justify-content-between align-items-center p-1 border-bottom">
          <div>
            <span class="card-title my-1">Get More Players</span>
          </div>
          <div class="pb-1">
            <button onclick="closeInvitePlayersCard()" type="button" class="close" data-dismiss="modal" aria-label="Close">
              <span aria-hidden="true">&times;</span>
            </button>
          </div>
        </div>
        <ul class="list-group list-group-flush">
          <li class="list-group-item p-2 border-top-0 bg-dark cursor-pointer">
            <button class="btn btn-primary btn-block" onclick="promoteGameOnFacebook()">
              <i class="fab fa-facebook mr-2"></i>
              <span>Share on Facebook</span>
            </button>
          </li>
          <li class="list-group-item p-2 border-top-0 bg-dark cursor-pointer">
            <button class="btn btn-info btn-block" onclick="promoteGameOnTwitter()">
              <i class="fab fa-twitter mr-2"></i>
              <span>Share on Twitter</span>
            </button>
          </li>
          <li class="list-group-item p-2 border-top-0 bg-dark cursor-pointer">
            <input class="form-control" type="text" disabled value="https://www.modd.io/play/cCdse8Xa">
          </li>
        </ul>
      </div>
    </div> -->
  </div>

  <div id="mobile-chat-box" class="hide-on-computer pointer-events-none rounded p-2 invisible">
    <div id="chat-history" class="text-light hide-on-computer h-100 w-100"></div>
  </div>

  <span class="pointer-events-none ui-text-center-lg"></span>

  <!-- Help Modal -->
  <div class="modal" id="help-modal" tabindex="-1">
    <div class="modal-dialog">
      <div class="modal-content">
        <!-- Modal Header -->
        <div class="modal-header">
          <h5 class="modal-title">
            Welcome to
            <span class="game-name"></span>
          </h5>

          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>

        <!-- Modal Body -->
        <div class="modal-body">
          Move - WASD or Arrow Keys
          <br /> Turn / Spin - Mouse Movement
          <br /> Activate Item/Ability - Mouse Clicks
          <br /> Pick up item - Walk over it
          <br /> Drop item - G
          <!-- Last item - Q -->
        </div>

      </div>
    </div>
  </div>

  <!-- MODD item shop modal -->
  <div class="modal" id="modd-item-shop-modal" tabindex="-1" style='z-index:2050'>
    <div class="modal-dialog modal-lg modal-dialog-centered" role="document">
      <div class="modal-content">

        <div class="modal-header text-center">
          <span id='modd-item-shop-header'>Item Shops</span>

          
            <div style="position: fixed;right: 40px;">
              <span id="coin-icon"></span>
              <span class="h3 align-middle player-coins">
                5
              </span>
            </div>
          

          <button id='modd-item-shop-dismiss-button' type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>

        <div class="modal-body d-flex flex-column">
          
          <div class="row order-2 order-sm-1 hide-on-mobile" id="shop-ad">
            <div class="col text-center">
              <div id='modd-io_728x90_shop'>
                <script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script type='text/javascript'>
                  aiptag.cmd.display.push(function () { aipDisplayTag.display('modd-io_728x90_shop'); });
                </script>
              </div>
              <!-- <script>
                  (function (w, pid) {
                    var r = function (c, m) { c = c.split('').reduce(function (a, b) { return (a << 5) - a + b.charCodeAt(0) >>> m }, 0); return (10 + ((c * 7) % 26)).toString(36) + c.toString(36); }, y = r(w.location.href, 1), c = r(w.location.href + pid, 0);
                    w.document.write('<div style="overflow:hidden" class="' + c + '"></div>');
                    w[y] = w[y] || {}; (w[y].libcmd = w[y].libcmd || []).push({ kind: 'asynctagfetch', pid: pid, pindex: w.document.getElementsByClassName(c).length - 1 });
                  })(window, 78723);
              </script> -->
            </div>
          </div>
          
          <div class="container order-1 order-sm-2 mt-0 mt-md-3" id="item-shop-modal">
            <ul class="nav nav-tabs row item-shop-navbar hide-on-mobile">
              <li class="nav-item">
                <span class="nav-link active" id='unit' name="units" style="display: none;">Unit</span>
              </li>
              <li class="nav-item">
                <span class="nav-link" id='item' name="items" style="display: none;">Item</span>
              </li>
            </ul>
            <div class="row mt-0 mt-md-3">

              <div class="items-shop col">

              </div>

            </div>
          </div>

        </div>
      </div>
    </div>
  </div>

  <!-- player input modal -->
  <div class="modal fade align-items-center" id="player-input-modal" tabindex="-1">
    <div class="modal-dialog modal-lg" role="document">
      <div class="modal-content">

        <div class="modal-body">
          <div class="form-group">
            <label id="player-input-field-label">Email address</label>
            <input id="player-input-field" class="form-control">
          </div>

          <div class="row">
            <div class="col-sm-12 d-flex justify-content-end">
              <div id="player-input-cancel-container">
                <button type="button" id="player-input-cancel" class="btn pull-right">Cancel</button>
              </div>
              <div id="player-input-submit-container">
                <button type="button" id="player-input-submit" class="btn pull-right btn-primary ml-2">Submit</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- custom modal -->
  <div class="modal fade align-items-center" id="custom-modal" tabindex="-1">
    <div class="modal-dialog modal-lg modal-dialog-centered" role="document">
      <div class="modal-content">

        <div class="modal-header text-center">
          <h4 class="modal-title"></h4>
          <button id='custom-modal-dismiss-button' type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>

        <div class="modal-body">
          <div class="content"></div>
        </div>

        <div class="modal-footer">
          <div class="row">
            <div class="col-sm-12">
              <div id="custom-modal-cancel-container">
                <button type="button" data-dismiss="modal" id="custom-modal-cancel" class="btn pull-right">Close</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- dialogue modal -->
  <div class="modal" id="modd-dialogue-modal" tabindex="-1" style='z-index:9050' data-backdrop='static' data-keyboard='false'>
    <div class="modal-dialog modal-lg modal-dialog-centered" role="document">
      <div class="modal-content">
        <div class="modal-body">
          <div class="row row-eq-height">
            <div class="col-4 d-none" id="modd-dialogue-image-container">
              <img
                id="modd-dialogue-image" 
                class="loading w-100 rounded"
                src=""
                alt="image"
                onload="this.style.background = 'none';"
              >
            </div>

            <div class="col-12" id="modd-dialogue-message-container">
              <div class="d-flex flex-column h-100">
                <div class="flex-shrink-0 flex-grow-1 wrap-text">
                  <p id="modd-dialogue-message"></p>

                  <p class="position-absolute mb-0 text-muted d-none" id="modd-dialogue-skip-hint" style="bottom: 0; right: 15px;">
                    press enter/click to continue.
                  </p>
                </div>

                <div id="modd-dialogue-options-container">
                  <div id="modd-dialogue-options" class="w-100"></div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- MODD shop modal -->
  <div class="modal" id="modd-shop-modal" tabindex="-1">
    <div class="modal-dialog modal-lg modal-dialog-centered" role="document">
      <div class="modal-content">

        <div class="modal-header text-center">

          <h5 class="modal-title align-middle">
            You have
            <span class="text-warning h3 player-coins">
              5
            </span> coins
          </h5>

          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>

        </div>

        <div class="modal-body">
          <div class="container">

            <div class="row">
              <div class="col-12">
                <div class="row mb-3 justify-content-center hide-on-mobile">
                  <div class="small-chest-button pointer-events-none coin-shop col-2 text-center pl-0 cursor-pointer" onclick="openChest('small', gameId)">
                    <div class="coin-offer-container w-100 text-center py-1">
                      <div class="coin-offer-ui d-flex align-items-center h-100">
                        <img src="/assets/images/small-chest-closed.png" class="w-100 small-chest-image" alt="small_chest" />
                        <div class="coin-offer-text w-100" style="z-index: 1;">
                          <div class="small-chest-pre-message">
                            <p class="m-0">
                              <i class="fa fa-lock"></i>
                            </p>
                            <p class="m-0">
                              Locked for
                            </p>
                          </div>
                          <div class="w-100">
                            <p class="m-0">
                              <span class="small-chest-text coin-amount">5 Free Coins</span>
                            </p>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>

                  <div class="big-chest-button pointer-events-none coin-shop col-2 text-center pl-0 cursor-pointer" onclick="openChest('big', gameId)">
                    <div class="coin-offer-container w-100 text-center py-3">
                      <div class="coin-offer-ui d-flex align-items-center h-100">
                        <img src="/assets/images/big-chest-closed.png" class="w-100 big-chest-image" alt="big_chest" />
                        <div class="coin-offer-text w-100" style="z-index: 1;">
                          <div class="big-chest-pre-message">
                            <p class="m-0">
                              <i class="fa fa-lock"></i>
                            </p>
                            <p class="m-0">
                              Locked for
                            </p>
                          </div>
                          <div class="w-100">
                            <p class="m-0 w-100">
                              <span class="big-chest-text coin-amount"></span>
                            </p>
                            <p class="position-absolute w-100 hide-on-mobile">
                              <i class="fas fa-mobile-alt mr-1"></i>
                              Only
                            </p>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>

                  <div class="col-8 px-0">
                    <div class="coin-shop p-0">
    <div class="coin-offer-container btn-purchase-coins text-center py-3 mr-3" name="1.99">
        <div class="coin-offer-ui w-100 d-flex justify-content-center">

            <img src="/assets/images/coin-pack-1.png" class="p-2 w-100 mobile-img" alt="coin" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$1.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 mr-3 btn-purchase-coins" name="4.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center">

            <img src="/assets/images/coin-pack-2.png" class="p-2 w-100 mobile-img" alt="coin-pack-2" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">1,500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$4.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 mr-3 btn-purchase-coins" name="9.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center">
            <img src="/assets/images/coin-pack-3.png" class="p-2 w-100 mobile-img" alt="coin-pack-3" />
            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">3,500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$9.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 btn-purchase-coins" name="19.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center align-items-center h-100">
            <img src="/assets/images/coin-pack-4.png" class="p-2 w-100 mobile-img" alt="coin-pack-4" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">8,000</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$19.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>
</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="col-12 p-0">
              <ul class="nav nav-tabs row shop-navbar">
                <li class="nav-item">
                  <span class="nav-link" id='unitSkins' name="unitSkins">Unit Skins</span>
                </li>
                <li class="nav-item">
                  <span class="nav-link" id='itemSkins' name="itemSkins">Item Skins</span>
                </li>
              </ul>
            </div>

            <div class="row" style="margin-top: 20px">
              <div class="col-sm-3 pl-0">
                <div class="shop-sidebar">
                </div>
                
                <div class="row text-center hide-on-mobile">
                  <div class="col">
                    <a class="btn btn-success btn-block" style="white-space: inherit;" target="_blank" href="/sandbox/game/cCdse8Xa/shop?new=true" role="button">
                      Submit your design
                    </a>
                  </div>
                </div>
                

                <div class="row my-4 hide-on-mobile" id="disable-ads-shop">
                  <div class="col-12 mt-3">
                    <h5> Disable Ads ? </h5>
                    <small class="text-muted">Disable ads in all modd.io games</small>
                  </div>

                  <div class="col-12 my-3">
                    <button class="btn btn-outline-success btn-block d-flex align-items-center justify-content-center" onclick="selectDisableAdPackage(300)">
                      <img alt="coin" src="/assets/images/coin.png" style="width:15px; height: 15px" />
                      300
                      for 1 month
                    </button>
                  </div>
                </div>
              </div>
              <div class="col-9 pl-0">
                <div class="shop-items"></div>
              </div>
            </div>

            <div class="row" style="margin-top:10px">
              <div class="col-9 offset-3 p-0 d-flex justify-content-center">
                <div id="mod-shop-pagination">
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- share modal -->
    
    <div style="background: rgba(0,0,0,0.6)" class="modal share-modal fade" tabindex="-1">
      <div class="modal-dialog">
        <div class="modal-content">
          <div class="modal-header">
            <h4 class="modal-title">Share</h4>
          </div>
          <div class="modal-body">
            <h6>
              Before getting this free item, please support
              SONadam by sharing
              Da Sandbox - Name Tags! on one of the following sites:
            </h6>
            <br>

            

            <center>	
	<a 
	    class="btn" 
	    style="background: #4267AA; color: white;"
	    href="#" 
	    onclick="shareOnFacebook(share.item, share.from, { url: share.url })"
	>
	    <span class="fa fa-facebook"></span> Facebook
	</a>
	<a 
		class="btn twitter-btn"
		style="background: #1DA1D2; color: white;"
	>
	    <span class="fa fa-twitter"></span> Twitter
	</a>
</center>

<script>
	var share = {
		url: "http://beta.modd.io/play/cCdse8Xa",
		text: "Hilarious games at https://www.modd.io// LOL",
		item: JSON.parse('{}'),
		from: "shop-modal",
	};
	var fbUrl = share.url;
	var twitterUrl = "https://twitter.com/intent/tweet?url=share.url&text=" + share.text + "&hashtags=games,Modd.IO";

	$(document).ready(function() {
		$('a.twitter-btn').each(function(){ 
			$(this).attr("href", twitterUrl);
			$(this).data("from", share.from);
        });
	});
</script>

          </div>
        </div>
      </div>
    </div>
    
  </div>

  <!-- shopping modal -->
  <div class="modal" id="shop-modal" tabindex="-1">
    <div class="modal-dialog modal-sm" role="document">
      <div class="modal-content">

        <div class="modal-header text-center">

          <h5 class="modal-title">
            You have
            <span class="text-warning h3 player-points"></span>
            <span class="game-currency"></span>
          </h5>

          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
          <!-- <img class="fb-share" alt="fb-share" style="cursor:pointer; z-index: 20000" src="https://d1wofkmqsniyp0.cloudfront.net/public/v2.0/imgs/fbshare.png"> -->

        </div>

        <div class="modal-body text-center">

        </div>

      </div>
    </div>
  </div>

  <!-- website modal -->
  <div class="modal" id="website-modal" tabindex="-1">
    <div class="modal-dialog modal-lg modal-dialog-centered" role="document" style="max-width: 1280px;width: 100%;height: 80%;">
      <div class="modal-content h-100">
        <div class="modal-body h-100 p-2">
          <div class="content h-100">
            <iframe frameborder="0" class="h-100 w-100 border rounded"></iframe>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- social share modal -->
  <div class="modal" id="social-share-modal" tabindex="-1">
    <div class="modal-dialog modal-dialog-centered">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Tell your friends about this game</h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>
        <div class="modal-body">
          <div class="row">
            <div class="col-6">
              <button class="btn btn-primary btn-block" onclick="promoteGameOnFacebook()">
                <i class="fab fa-facebook mr-2"></i>
                <span>Share on Facebook</span>
              </button>
            </div>
            <div class="col-6">
              <button class="btn btn-info btn-block" onclick="promoteGameOnTwitter()">
                <i class="fab fa-twitter mr-2"></i>
                <span>Share on Twitter</span>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="modal" id="purchasable-purchase-modal" tabindex="-1" role="dialog">
    <div class="modal-dialog modal-lg" role="document">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Purchase Skin</h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>

        <div class="modal-body">
          <div class="purchasable-info-container"></div>

          <div class="coin-offers hide-on-mobile">
            <h4>
              Need more coins ?
            </h4>
            <hr />
            <div class="row my-4 d-flex justify-content-center">
              <div class="coin-shop p-0">
    <div class="coin-offer-container btn-purchase-coins text-center py-3 mr-3" name="1.99">
        <div class="coin-offer-ui w-100 d-flex justify-content-center">

            <img src="/assets/images/coin-pack-1.png" class="p-2 w-100 mobile-img" alt="coin" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$1.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 mr-3 btn-purchase-coins" name="4.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center">

            <img src="/assets/images/coin-pack-2.png" class="p-2 w-100 mobile-img" alt="coin-pack-2" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">1,500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$4.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 mr-3 btn-purchase-coins" name="9.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center">
            <img src="/assets/images/coin-pack-3.png" class="p-2 w-100 mobile-img" alt="coin-pack-3" />
            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">3,500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$9.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 btn-purchase-coins" name="19.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center align-items-center h-100">
            <img src="/assets/images/coin-pack-4.png" class="p-2 w-100 mobile-img" alt="coin-pack-4" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">8,000</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$19.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>
</div>
            </div>
          </div>
        </div>

        <div class="modal-footer">
          <button class="btn btn-secondary" data-dismiss="modal">
            <i class="fa fa-times"></i> Cancel
          </button>
          <button id="purchase-skin-button" class="btn btn-primary" onclick="purchaseSkin(event)">
            Purchase
          </button>
        </div>
      </div>
    </div>
  </div>

  <div class="modal absolute-vertical-center" id="disable-ad-modal" tabindex="-1" role="dialog">
    <div class="modal-dialog modal-lg" role="document">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title"></h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>

        <div class="modal-body">
          <div class="disable-ad-info-container"></div>

          <div class="coin-offers mt-4 hide-on-mobile">
            <h4>
              Need more coins ?
            </h4>
            <hr />
            <div class="row my-4 d-flex justify-content-center">
              <div class="coin-shop p-0">
    <div class="coin-offer-container btn-purchase-coins text-center py-3 mr-3" name="1.99">
        <div class="coin-offer-ui w-100 d-flex justify-content-center">

            <img src="/assets/images/coin-pack-1.png" class="p-2 w-100 mobile-img" alt="coin" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$1.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 mr-3 btn-purchase-coins" name="4.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center">

            <img src="/assets/images/coin-pack-2.png" class="p-2 w-100 mobile-img" alt="coin-pack-2" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">1,500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$4.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 mr-3 btn-purchase-coins" name="9.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center">
            <img src="/assets/images/coin-pack-3.png" class="p-2 w-100 mobile-img" alt="coin-pack-3" />
            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">3,500</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$9.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <div class="coin-offer-container text-center py-3 btn-purchase-coins" name="19.99">
        <div class="coin-offer-ui w-100  d-flex justify-content-center align-items-center h-100">
            <img src="/assets/images/coin-pack-4.png" class="p-2 w-100 mobile-img" alt="coin-pack-4" />

            <div class="offer-text-container">
                <div class="coin-offer-text w-100">
                    <p class="m-0">
                        <div>
                            <span>Get</span>
                            <span class="coin-amount">8,000</span>
                        </div>
                        <div>
                            Coins for
                        </div>
                        <div class="coin-price w-100">$19.99</div>
                    </p>
                </div>
            </div>
        </div>
    </div>
</div>
            </div>
          </div>
        </div>

        <div class="modal-footer">
          <button class="btn btn-secondary" data-dismiss="modal">
            <i class="fa fa-times"></i> Cancel
          </button>
          <button class="btn btn-primary" onclick="disableAd()">
            Disable Ad
          </button>
        </div>
      </div>
    </div>
  </div>

  <div class="modal absolute-center" tabindex="-1" id="confirm-purchase-modal" role="dialog">
    <div class="modal-dialog modal-sm" role="document">
      <div class="modal-content">
        <div class="modal-body">
        </div>
        <div class="modal-footer">
          <button type="button" class="btn btn-light float-left" data-dismiss="modal">Cancel</button>
          <button type="button" class="btn btn-success float-right" id="confirm-purchase-button">Buy</button>
        </div>
      </div>
    </div>
  </div>

  <div class="modal fade" id="leaderboard-modal" tabindex="-1" role="dialog" aria-labelledby="modalLabel" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Top 25 Highscores</h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>

        <div class="modal-body" id='error-log-content'>
          <div class='mt-3'>
            <table class="table table-hover" style="border:1px solid #eceeef">
              
            </table>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Invite Friends modal -->
  <div class="modal fade" id="invite-friends-modal" tabindex="-1" role="dialog" aria-hidden="true">
    <div class="modal-dialog" role="document">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Invite Friends</h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>
        <div class="modal-body">
          <span>
            Copy this URL and share it with your friends to invite them
          </span>
          <div class="form-group mt-4">
            <label>
              <strong>
                URL
              </strong>
            </label>
            <div class="input-group mb-3">
              <input type="text" id="invite-friends-modal-url" class="form-control" disabled>
              <div class="input-group-append">
                <button type="button" class="btn btn-outline-primary" data-toggle="popover" data-trigger="hover" data-placement="top" data-content="Copy" data-dismiss="modals" onclick="copyURL()">
                  <i class="fa fa-copy"></i>
                </button>
              </div>
            </div>
          </div>
        </div>
        <div class="modal-footer">
          <button type="button" class="btn btn-primary" data-dismiss="modal">Close</button>
        </div>
      </div>
    </div>
  </div>

  <div class="modal absolute-center" tabindex="-1" id="disconnected-modal" role="dialog">
    <div class="modal-dialog modal-sm" role="document">
      <div class="modal-content">
        <div class="modal-body">
          <h4>Disconnected</h4>
          <div id="disconnect-reason"></div>
        </div>
        <div class="modal-footer">
          <button type="button" class="btn btn-success" id="reconnect-button" data-dismiss="modal">Reconnect</button>
        </div>
      </div>
    </div>
  </div>

  <div class="modal fade" id="respawn-modal">
    <div class="modal-dialog" role="document">
      <div class="modal-content">

        <div class="modal-header text-center">
          <button type="button" class="close" data-dismiss="modal">
            <span aria-hidden="true">&times;</span>
            <span class="sr-only">Close</span>
          </button>

          <h4>
            <span class="text-success">
              Hi
              <span class="player-name"></span>, you have
              <span class="text-warning h3 player-points" style="margin-right: 10px"></span>
              <span class="game-currency"></span>
              <a href="/logout" class="float-right btn btn-success">logout</a>
            </span>
          </h4>
        </div>

        <div class="modal-body row">

        </div>

      </div>
    </div>
  </div>

  <div class="modal fade" id="kick-players-outofgame-modal">
    <div class="modal-dialog modal-lg" role="document">
      <div class="modal-content">

        <div class="modal-header text-center">
          <h5>Kick user</h5>
          <button type="button" class="close" data-dismiss="modal">
            <span aria-hidden="true">&times;</span>
            <span class="sr-only">Close</span>
          </button>
        </div>

        <div id='kick-player-body' class="modal-body" style="max-height: 600px;overflow-y: scroll;">

        </div>
      </div>
    </div>
  </div>

  <div class="alert alert-warning alert-dismissible" id='streaming-entity-warning' role="alert" style='display:none;left: 30%;right:30%;z-index: 99999;position: absolute;top:20px'>
    <button type="button" class="close" data-dismiss="alert" aria-label="Close">
      <span aria-hidden="true">&times;</span>
    </button>
    <strong>Warning!</strong> Your streaming entity count is too high. It should be less than 150
  </div>

  <div id="game-div" style="overflow: hidden;">

    <!-- overlay div for game suggetion  -->
    <div class="row white-bg container-fluid more-game-defualt" id="more-games" style="padding: 10px;">
      <button style="font-size:35px;position: absolute;top:7px;right:7px;z-index:10" id='close-game-suggestion' type="button" class="close" data-dismiss="modal" aria-label="Close">
        <span aria-hidden="true">×</span>
      </button>
      <div class="col-sm-12">
        <div class="row">
          <div class="col">
            <h6>Like
              Da Sandbox - Name Tags!? Try these games!
            </h6>
          </div>
        </div>
        <div class="row">
          <div id="overlay-div-game-suggestion-list" class="col-sm-9" style="display:inline-flex">
          </div>
        </div>
      </div>
    </div>


    <div id="menu-wrapper" class="d-flex position-absolute">
      <div id='left-menu' class="flex-column hide-on-mobile p-3" style="max-width: 320px">
	<div id='user-div' class="flex-shrink-0 mb-3" style="box-shadow: 0 0 15px rgba(0,0,0,.5);">
		<div class="card">
	<div class="card-body" style="padding: 10px 1.25rem 10px 1.25rem;">
		
		<div class="d-flex justify-content-between">
			<div>
				<a href='/user/KIRITO253004' target="_blank">
					KIRITO253004
				</a>
			</div>
			<a href="/logout">
				<small>Logout</small>
			</a>
		</div>
		<div>
			<div class='player-coins'>
				<img src="/assets/images/coin.png" / style="height: 20px" alt="coins">
				5
			</div>
		</div>
		
	</div>
</div>
	</div>

	<div id='menu-div' class="flex-shrink-0 mb-3" style="box-shadow: 0 0 15px rgba(0,0,0,.5);">
		<ul class="list-group">
	<a href='/' class="list-group-item list-group-item-action">
		<i class="fas fa-home mr-2 text-center" style="width:20px"></i>
		<span>Browse Games</span>
	</a>

	
	<a href='#' class="list-group-item list-group-item-action open-modd-shop-button">
		<i class="fas fa-shopping-cart mr-2 text-center" style="width:20px"></i>
		<span>Shop</span>
	</a>
	

	<a href='/sandbox' class="list-group-item list-group-item-action">
		<i class="fas fa-wrench mr-2 text-center" style="width:20px"></i>
		<div class="d-inline">
			Make Games
		</div>
	</a>

	<a id='mod-this-game-menu-item' href='/sandbox/game/cCdse8Xa/scripts'
		class="list-group-item list-group-item-action d-none">
		<i class="fas fa-code mr-2 text-center" style="width:20px"></i>
		<div class="d-inline">
			MOD this game
		</div>
	</a>

	<a href='#' class="list-group-item list-group-item-action" onclick="$('#setting-modal').modal('show')"
		data-toggle="popover" data-placement="right" title="Low frame rate" data-trigger="manual"
		data-content="Your frame rate is low. Please try low resolution">
		<i class="fas fa-cog mr-2 text-center" style="width:20px"></i>
		<span>Settings</span>
	</a>

	<a href="https://www.patreon.com/moddio" target="_blank" role="button" class="list-group-item list-group-item-action">
		<i class="fab fa-patreon mr-2 text-center" style="width:20px"></i>
		<span>Support modd.io</span>
	</a>
</ul>
	</div>

	
		<script src="/assets/js/lib/autocomplete.min.js"></script>
<div class="card d-none flex-column flex-grow-1 rounded" id="friends-panel">
    <div class="card-body d-flex flex-column" style="padding: 10px 20px;">
        <div id='title-row' class="row flex-shrink-0">
            <div class="col-9">
                <h5>Friends</h5>
            </div>
            <div class="col-3">
                <button class="btn btn-primary btn-sm float-right" data-toggle="modal" data-target="#add-friends-modal">
                    <i class="fa fa-plus"></i> Add
                </button>
            </div>
        </div>
    
        <div id='tabs-row' class="mt-2 flex-shrink-0">
            <ul class="nav nav-tabs nav-fill">
                <li class="nav-item" onclick="changeFriendPanelTab('all')">
                    <a class="friend-panel-tab tab-all nav-link" href="#" style="padding: 3px">
                        <small>
                            <span class="mr-2">Online</span>
                            <span class="all-friends-count badge badge-primary"></span>
                        </small>
                    </a>
                </li>
                <li class="nav-item" onclick="changeFriendPanelTab('pending')">
                    <a class="friend-panel-tab tab-pending nav-link" href="#" style="padding: 3px">
                        <small>
                            <span class="mr-2">Pending</span>
                            <span class="pending-request-count badge badge-primary"></span>
                        </small>
                    </a>
                </li>
            </ul>
        </div>
    
        <div id="friends-panel-list" class="flex-grow-1 mt-2 text-dark" style="overflow-y: auto; font-size: smaller;">
    
        </div>
    </div>
</div>

<script>
    var allFriends = [];
    var pendingRequests = [];
    var currentTab = '';

    $.get('/api/user/friends')
        .then(function(data) {
            var incomingRequests = data.message.incomingRequests;
            var sentRequests = data.message.sentRequests;

            incomingRequests.forEach(function (request) {
                if (request.status === 'pending') {
                    pendingRequests.push(request.from);
                }
                else if (request.status === 'accepted') {
                    allFriends.push(request.from)
                }
            });

            sentRequests.forEach((request) => {
                if (request.status === 'accepted') {
                    allFriends.push(request.to)
                }
            });

            allFriends.sort(function(a, b) {
                return b.currentServers.length - a.currentServers.length;
            });

            allFriends.forEach(function (friend) {
                friend.local.username = friend.local.username.replace(/</g, '&lt;');
                friend.local.username = friend.local.username.replace(/>/g, '&gt;');
            });

            // rendering both panels because these functions are also responsible for rendering
            // the tabs that we have in game
            renderFriendTabInGame();
            renderPendingTabInGame();

            updateTabs();
            changeFriendPanelTab('all');
        });

    function updateTabs () {
        if (pendingRequests) {
            $('.pending-request-count').text(pendingRequests.length || '');
        }

        if (allFriends && allFriends.length) {
            var activeFriends = allFriends.filter(function (friend) {
                return friend.currentServers && friend.currentServers.length;
            });

            $('.all-friends-count').text(activeFriends.length || '');
        }
    }

    function renderAllFriendsPanel () {
        updateTabs();
        var friendListPanel = $('#friends-panel-list');
        var finalHtml = '';
        
        friendListPanel.html('');

        if (!allFriends || !allFriends.length) {
            finalHtml += 
                "<div class='pt-3 d-flex justify-content-center align-items-center flex-column'>" + 
                    "<div class='text-center text-muted'>" + 
                        "You don't have any friends yet ;-; Add friends by pressing [Add friend] button above" +
                    "</div>" +
                "</div>";
        }
        else {
            allFriends.forEach(function (friend) {
                var gamesList = '';

                if (friend.currentServers && friend.currentServers.length) {
                    // temporary thing only, in future we will show list of all games
                    friend.currentServers = [friend.currentServers[0]];
                    gamesList = "<small>Playing: ";
                    friend.currentServers.forEach(function(server, index, array) {
                        var isLastElement = index === array.length - 1;
                        var url = '/play/' + server.gameSlug + '?server=' + server.id;

                        gamesList +=
                            "<a href='" + url + "'>" +
                                server.gameName +
                            "</a>" +
                            "<span>" + (isLastElement ? '' : ', ') + "</span>";
                    });
                    gamesList += "</small>";
                }

                finalHtml +=
                    '<div class="d-flex justify-content-between align-items-center mb-2">' + 
                        '<div class="col-12 pl-0">' +
                            '<div class="dropdown">' +
                                '<div class="cursor-pointer" id="dropdownMenuButton-' + friend._id + '" data-toggle="dropdown">' + friend.local.username + '</div>' +
                                '<div class="dropdown-menu" aria-labelledby="dropdownMenuButton-' + friend._id + '">' +
                                    '<a class="dropdown-item" href="/user/' + friend.local.username + '" target="_blank">View Profile</a>' +
                                    '<a class="dropdown-item unfriend-request" href="#" data-user-id="' + friend._id + '">Unfriend</a>' +
                                '</div>' +
                            '</div>' +
                            '<div class="position-relative ' + friend._id + '-game-list">' + gamesList + '</div>' +
                        '</div>' +
                    '</div>';
            });
        }

        friendListPanel.append($(finalHtml));
    }

    function renderPendingTabInGame() {
        var pendingList = $('#pending-list');
        var finalHtml = '';

        if (!pendingList) {
            return;
        }

        pendingList.html('');

        if (!pendingRequests || !pendingRequests.length) {
            finalHtml += "<div class='pt-3 text-center text-light'>You don't have any new friend requests.</div>";
        }
        else {
            pendingRequests.forEach(function (friend) {
                var gamesList = '';

                finalHtml +=
                    '<div class="border-bottom py-2 row mx-2 align-items-center">' +
                        '<div class="col-8 px-0"><a class="text-light" href="/user/' + friend.local.username + '" target="_blank">' + friend.local.username + '</a></div>' +
                            '<div class="col-4 px-0">' +
                                '<div class="btn-group btn-group-sm float-right" role="group">' +
                                    '<button type="button" class="accept-request btn btn-success" data-user-id="' + friend._id + '">' +
                                        '<i class="fa fa-check"></i>' +
                                    '</button>' +
                                    '<button type="button" class="reject-request btn btn-danger" data-user-id="' + friend._id + '">' +
                                        '<i class="fa fa-times"></i>' +
                                    '</button>' +
                                '</div>' +
                            '</div>' +
                        '</div>' +
                    '</div>';
            });
        }

        pendingList.append($(finalHtml));
    }

    function renderFriendTabInGame() {
        var friendList = $('#friends-list');
        var finalHtml = '';

        if (!friendList) {
            return;
        }

        friendList.html('');

        if (!allFriends || !allFriends.length) {
            finalHtml +=
                "<div class='pt-4 mt-3 d-flex justify-content-center align-items-center flex-column'>" +
                    "<div class='text-center text-light'>" +
                        "You don't have any friends yet ;-; Add friends by pressing [Add friend] button above" +
                    "</div>" +
                "</div>";
        }
        else {
            allFriends.forEach(function (friend) {
                var gamesList = '';

                if (friend.currentServers && friend.currentServers.length) {
                    // temporary thing only, in future we will show list of all games
                    friend.currentServers = [friend.currentServers[0]];
                    gamesList = "<small>Playing: ";
                    friend.currentServers.forEach(function (server, index, array) {
                        var isLastElement = index === array.length - 1;
                        var url = '/play/' + server.gameSlug + '?server=' + server.id;

                        gamesList +=
                            "<a href='" + url + "' style='color: yellow'>" +
                                server.gameName +
                            "</a>" +
                            "<span>" + (isLastElement ? '' : ', ') + "</span>";
                    });
                    gamesList += "</small>";
                }

                finalHtml +=
                    '<div class="d-flex justify-content-between align-items-center mb-2">' +
                        '<div class="col-12 pl-0">' +
                            '<div class="dropdown">' +
                                '<div class="cursor-pointer text-light" id="dropdownMenuButton-' + friend._id + '" data-toggle="dropdown">' +
                                    friend.local.username +
                                '</div>' +
                                '<div class="dropdown-menu" aria-labelledby="dropdownMenuButton-' + friend._id + '">' +
                                    '<a class="dropdown-item" href="/user/' + friend.local.username + '" target="_blank">View Profile</a>' +
                                    '<a class="dropdown-item unfriend-request" href="#" data-user-id="' + friend._id + '">Unfriend</a>' +
                                '</div>' +
                            '</div>' +
                            '<div class="position-relative text-light ' + friend._id + '-game-list">' + gamesList + '</div>' +
                        '</div>' +
                    '</div>';
            });
        }

        friendList.append($(finalHtml));
    }

    function renderPendingRequestPanel() {
        updateTabs();
        var friendListPanel = $('#friends-panel-list');
        var finalHtml = '';
        
        friendListPanel.html('');

        if (!pendingRequests || !pendingRequests.length) {
            finalHtml += "<div class='pt-3 text-center text-muted'>You don't have any new friend requests.</div>";
        }
        else {
            pendingRequests.forEach(function (friend) {
                var gamesList = '';

                finalHtml +=
                    '<div class="border-bottom py-2 row mx-2 align-items-center">' +
                        '<div class="col-8 px-0"><a href="/user/' + friend.local.username + '" target="_blank">' + friend.local.username + '</a></div>' +
                        '<div class="col-4 px-0">' +
                            '<div class="btn-group btn-group-sm float-right" role="group">' +
                                '<button type="button" class="accept-request btn btn-success" data-user-id="' + friend._id + '">' +
                                    '<i class="fa fa-check"></i>' +
                                '</button>' +
                                '<button type="button" class="reject-request btn btn-danger" data-user-id="' + friend._id + '">' +
                                    '<i class="fa fa-times"></i>' +
                                '</button>' +
                            '</div>' +
                        '</div>' +
                    '</div>';
            });
        }

        friendListPanel.append($(finalHtml));
    }

    function changeFriendPanelTab (tabName) {
        if (currentTab === tabName) {
            return;
        }

        if (tabName === 'all') {
            $('.friend-panel-tab.tab-all').addClass('active');
            $('.friend-panel-tab.tab-pending').removeClass('active');
            renderAllFriendsPanel();
        }
        else {
            $('.friend-panel-tab.tab-all').removeClass('active');
            $('.friend-panel-tab.tab-pending').addClass('active');
            renderPendingRequestPanel();
        }

        currentTab = tabName;
    };

    function initListeners() {
        $('#friends-panel-list, #pending-list').on('click', '.accept-request', function(e) {
            var triggeringElement = $(e.currentTarget);
            var userId = triggeringElement.data().userId;
            
            triggeringElement.addClass('disabled');
            triggeringElement.html('<i class="fa fa-sync fa-spin"></i>')
            
            $.post('/api/user/request/' + userId + '/accept') 
            .then(function(data) {
                pendingRequests = pendingRequests.filter(function(pendingRequest) {
                    return pendingRequest._id !== userId;
                });

                allFriends.push(data.message);
                renderPendingRequestPanel();
                renderPendingTabInGame();
            });
        });

        $('#friends-panel-list, #pending-list').on('click', '.reject-request', function(e) {
            var triggeringElement = $(e.currentTarget);
            var userId = triggeringElement.data().userId;

            $.post('/api/user/request/' + userId + '/reject')
            .then(function() {
                pendingRequests = pendingRequests.filter(function(pendingRequest) {
                    return pendingRequest._id !== userId;
                });

                renderPendingRequestPanel();
                renderPendingTabInGame();
            });
        });

        $('#friends-panel-list').on('click', '.unfriend-request', function(e) {
            var triggeringElement = $(e.currentTarget);
            var userId = triggeringElement.data().userId;
            var name = '';

            for (var i=0; i<allFriends.length; i++) {
                if (allFriends[i]._id === userId) {
                    name = allFriends[i].local.username;
                }
            }

            swal({
                title: 'Are you sure?',
                text: "You want to unfriend " + name + " ?",
                type: 'warning',
                showCancelButton: true,
                confirmButtonText: 'Yes'
            }).then((result) => {
                if (result.value) {
                    $.post('/api/user/request/' + userId + '/unfriend')
                    .then(function() {
                        allFriends = allFriends.filter(function(friendRequest) {
                            return friendRequest._id !== userId;
                        });
            
                        renderAllFriendsPanel();
                    });
                }
            })
        });
    }

    function initTypeahead() {
        $("#add-friend-typeahead").typeahead({
            items: 10,
            minLength: 3,
            delay: 200,
            fitToElement: true,
            afterSelect: function(selectedUser) {
                $('#add-friend').removeClass('disabled');
                $('#add-friend-typeahead').data({
                    userId: selectedUser._id
                });
            },
            displayText: function (item) { return item.local.username },
            source: function(query, callback) {
                $('#add-friend').addClass('disabled');
                $.get("/api/user/searchUsers?username=" + query)
                .then(function(data) {
                    callback(data.message || []);
                });
            }
        });
    }

    $(document).ready(function() {
        initTypeahead();
        initListeners();
    });
</script>
	
</div>

<div id='right-menu' class="d-flex justify-content-center align-items-center flex-grow-1">
	<div class="w-100">
		<h1 class="text-center game-title">
		</h1>
		
		<div class="row flex-grow-0 menu-row margin-auto justify-content-center">
			<!-- changed d-lg-block to d-sm-block because wanted to show it in mobile app -->
			<div id="menu-column-left-container" class="d-none d-sm-block" style="min-width: 235px;">
				<div class="white-bg" style="box-shadow: 0 0 15px rgba(0,0,0,.5);">
					<div class="mb-2 d-flex justify-content-between">
	<span><b>Earn Free Coins!</b></span>
	<span><a href="#" id="shopbutton" class="d-none open-modd-shop-button">Open Shop</a></span>
</div>
<div class="row justify-content-center">
	<div class="small-chest-button pointer-events-none coin-shop col-6 text-center px-2 cursor-pointer"
		onclick="openChest('small', gameId)" style="height: 125px;">
		<div class="coin-offer-container w-100 text-center py-1 py-md-2" style="background-color: #d2d2d2">
			<div class="w-100 h-100 menu-small-chest-image"
				style="background: url(/assets/images/small-chest-closed.png) 50% 100% / contain; background-repeat: no-repeat;">
				<span class="badge badge-warning">+5 Coins</span>
				<div class="coin-offer-text mb-2 w-100" style="bottom:0px; position: absolute;">
					<div class="small-chest-pre-message">
						<p class="m-0">
							<i class="fa fa-lock"></i>
						</p>
						<p class="m-0">
							Locked for
						</p>
					</div>
					<div class="w-100">
						<p class="m-0">
							<span class="menu-small-chest-text coin-amount"></span>
						</p>
					</div>
				</div>
			</div>
		</div>
	</div>

	<div class="big-chest-button pointer-events-none coin-shop col-6 text-center px-2 cursor-pointer"
		onclick="openChest('big', gameId)" style="height: 125px;">
		<div class="coin-offer-container w-100 text-center py-1 py-md-2" style="background-color: #d2d2d2">
			<div class="w-100 h-100 menu-big-chest-image"
				style="background: url(/assets/images/big-chest-closed.png) 50% 100% / contain; background-repeat: no-repeat;">
				<span class="badge badge-warning">+10 Coins</span>
				<div class="coin-offer-text mb-2 w-100" style="bottom:0px;position: absolute;">
					<div class="big-chest-pre-message">
						<p class="m-0">
							<i class="fa fa-lock"></i>
						</p>
						<p class="m-0">
							Locked for
						</p>
					</div>
					<div class="w-100">
						<p class="m-0 w-100">
							<span class="menu-big-chest-text coin-amount"></span>
						</p>
						<p class="mt-2 mb-0 w-100 hide-on-mobile">
							<i class="fas fa-mobile-alt mr-1"></i>
							Only
						</p>
					</div>
				</div>
			</div>
		</div>
	</div>
</div>


<div class="row hide-on-mobile mt-3">
	<div class="col px-2">
		<button id="watch-ad-button" class="btn btn-danger btn-block" onclick="ige.ad.showRewardAd()">
			<div id='active-text'>
				<i class="fas fa-play mr-2"></i>
				Watch an ad for 1 coin
			</div>

			<div id='locked-text' class="d-none">
				<p class="m-0">
					<i class="fa fa-lock"></i>
					Locked for
					<span id="video-ad-timer"></span>
				</p>
			</div>
		</button>
	</div>
</div>


				</div>
			</div>
		
			<div id="menu-column-main-container" class="pl-3" style=";">
				<div id="menu-column-main">
					<div class="white-bg" style="max-width: 480px">
						<div id="menu-form">
	<div class="float-left small" id="login-error-message"></div>

	<div class="hide-on-mobile">
		
			<strong>Da Sandbox - Name Tags!</strong>
			by
			<a href="/user/SONadam" target="_blank">SONadam</a>
		
	</div>

	<div class="pr-3 mt-1 hide-on-mobile" style="overflow-y: auto; max-height: 200px; margin-bottom: 15px;">
		
		World Record - 2.4m - tbao


-Gamers-

		
	</div>

	<!-- Server List -->
<div class="form-group row server-list-container d-none my-2">
	<label for="server" class="col-2 col-form-label hide-on-mobile">Server: </label>
	<div id="server-dropdown-container" class="col-10">
		<select id="server-list" game-slug="cCdse8Xa" class="form-control form-control-sm custom-select"
			value="Z4H2S3XDx92qXjNG55oxhGqI">
			

			
							<option
								class="game-server"
								id="server-option-0"
								owner="5b8b0cea2eddb900eb6c1766"
								player-count="45"
								max-players="55"
								data-url="wss://asia-3.modd.io:443"
								data-server-id="fYoNO51B5LHf2ClEjO59az34"
								value="fYoNO51B5LHf2ClEjO59az34"
							>
								(
								45 /
								55
								)
								
							</option>
			

			
							<option
								class="game-server"
								id="server-option-1"
								owner="5b8b0cea2eddb900eb6c1766"
								player-count="21"
								max-players="55"
								data-url="wss://ussouth-10.modd.io:443"
								data-server-id="Z4H2S3XDx92qXjNG55oxhGqI"
								value="Z4H2S3XDx92qXjNG55oxhGqI"
							>
								(
								21 /
								55
								)
								
							</option>
			
		</select>
	</div>
</div>


	
	<div id="mobile-logout-button" class="d-none text-center small">
		Logged in as KIRITO253004
		<a class="mt-2" href="/logout?redirect=/play/cCdse8Xa">
			(Logout)
		</a>
	</div>
	

	<a id="home-button" href="/" class="btn btn-secondary hide-on-computer">
		<i class="fa fa-home" aria-hidden="true"></i>
	</a>

	<button type="button" id="play-game-button" class="progress-button btn-block p-0 mb-my-2 mt-1 d-none"
		data-style="rotate-side-down" data-perspective data-horizontal>
		<div class="bg-success rounded">
			<i class="fa fa-gamepad pr-2 py-3" aria-hidden="true"></i>
			Play Game
		</div>
	</button>



<div class="text-center smaller-font mt-1">
	<span>By clicking "Play Game", you agree to our
		<a target='_blank' href="https://www.modd.io/agreement/tos">Terms</a> and
		<a target='_blank' href="https://www.modd.io/agreement/pp">Policy</a>
	</span>
</div>



</div>		
					</div>
				</div>
			</div>
		
			<div class="pl-3" id="menu-column-right-container" style=";">
				<div id="menu-column-left" class="d-none d-lg-block bg-white rounded p-3" style="max-width: 235px; width: 235px;">
					<div class="mb-2 d-flex justify-content-between">
	<span><b>Newest Skins</b></span>
	<span><a href="#" class="open-modd-shop-button">Show more</a></span>
</div>


<div id="loading-skins">
	<div class="alert alert-info text-center mt-3">
		<span class="fa fa-sync fa-spin mr-2"></span>
		Loading Skins...
	</div>
</div>

<div id="skins-list" class="d-none justify-content-center py-2"></div>

				</div>
			</div>
			
		</div>
	</div>
</div>
      <iframe src="https://iogames.space/braains-io" style="display: none;"></iframe>
    </div>


  </div>

  <div id="tracker"></div>
  <div class="text-danger absolute-center h4 blink text-center" id="reloading-message">Reloading</div>

  <!-- Counter -->
  <!-- removing class bcz to show text in mobile
          class="game-ui" -->
  <div
    style="
      position: absolute;
      bottom: 0px;
      left: 50%;
      min-width: 100px;
      transform: translate(-50%);
      -webkit-transform: translate(-50%);
      -moz-transform: translate(-50%);
      -ms-transform: translate(-50%);
      -o-transform: translate(-50%);
    "
  >
    <div class="game-ui user-select-none" style="" id="unit-status">
      <div class="" id='inventory-slots-key-stroke' role="group" aria-label="Justified button">
      </div>
      <div id='inventory-slots' role="group" aria-label="Justified button group" style="margin-bottom:5px;">
      </div>
      <div id="attribute-bars" style="margin-left:2px;margin-right:2px;">
      </div>
    </div>
  </div>

  <div id="dev-console" style="display:none">
    <div id="dev-console-table" class="game-ui dark-bg" style="position: absolute; text-align: right; padding:5px;">
      <div class="col-sm-12">
        <h6 style="color:white;z-index: 9999;"> Developer Console</h6>
      </div>
      <div class="col-sm-12">
        <button class='btn btn-danger btn-sm' id='dev-error-button' style="z-index: 9999;">Errors (0)</button>
        <button class="btn btn-primary btn-sm" id='bandwidth-usage' style="z-index:9999;">Status</button>
        <button class='btn btn-info btn-sm' id='add-player-instance' style="z-index: 9999;">Add player</button>
      </div>
    </div>

    <div class="col-sm-12">
      <table id="variables-table" style="text-align: right;padding:5px;">
      </table>
    </div>
  </div>
  <div id="leaderboard" class="position-absolute text-white d-none user-select-none">
    <!-- Server ID: <span id="server-id"></span> -->
    <div class="shop ui-text-scoreboard">
    </div>

    <span id='scoreboard-header'>
      <u id="leaderboard-title" class="cursor-pointer" onclick="ige.scoreboard && ige.scoreboard.toggleScores()">Leaderboard</u>
      <div id="leaderboard-toggle" style='display:inline;' class="pull-right"></div>
    </span>
    <div id="scoreboard" class="pull-right" style="padding: 10px 19px 0px 0px"></div>
  </div>

  <div id="trade-request-div" class="dark-bg absolute-center">
    <div>
      <span id="requested-by" style="display:none"></span>
      <span id="trade-request-message"></span>
    </div>
    <div class="text-center" style="margin-top: 10px">
      <span class="btn btn-success" id="accept-trade-request-button">Yes</span>
      <span class="btn btn-light cancel-trade-request-button">No</span>
    </div>
  </div>
  <!--
      <div id="trade-busy-div" class="dark-bg absolute-center">
        <div>
          <span class="trader-name"></span> is busy
        </div>
        <div class="text-center">
          <span class="btn btn-light" id="close-trade-busy-button">Close</span>
        </div>
      </div>
 -->

  <!-- trade commented out -->
  <div id="trade-div" class="dark-bg absolute-center">
    <span id="trader-name"></span>'s offer
    <div id="offer-trading-slots">
      <div id="offer-1" class="btn btn-light trade-offer-slot"></div>
      <div id="offer-2" class="btn btn-light trade-offer-slot"></div>
      <div id="offer-3" class="btn btn-light trade-offer-slot"></div>
      <div id="offer-4" class="btn btn-light trade-offer-slot"></div>
      <div id="offer-5" class="btn btn-light trade-offer-slot"></div>
    </div>

    <br />
    <br /> Your offer
    <div id="user-trading-slots">
      <!-- <div id="item-13" name='13' class="btn btn-light inventory-slot"></div>
      <div id="item-14" name='14' class="btn btn-light inventory-slot"></div>
      <div id="item-53" name='53' class="btn btn-light inventory-slot"></div>
      <div id="item-54" name='54' class="btn btn-light inventory-slot"></div>
      <div id="item-55" name='55' class="btn btn-light inventory-slot"></div> -->
    </div>

    <br />
    <br />
    <small id="trade-message" class="float-left"></small>
    <div class="float-right">
      <span class="btn btn-success" id="accept-trade-button">Accept</span>
      <span class="btn btn-light cancel-trade-button">Cancel</span>
    </div>
  </div>


  
  <div
    style="
      position: absolute;
      right: 0px;
      bottom: 0px;
      text-align: right;
      width: 240px
    "
  >
    <div id="backpack" class="dark-bg" style="display: none;margin-bottom: 15px;">
      <div id="backpack-items-div" class="row d-flex justify-content-center">
      </div>
    </div>

    <a href="#" id="open-inventory-button" class="btn-sm btn-success" style="display: none; margin-left: 20px;position: relative;right: 10px;font-size: 18px;width: 150px;">
      <i class="glyphicon glyphicon glyphicon-user"></i> Backpack
    </a>  
    <div id="my-score-div" class="game-ui dark-bg score-div d-block user-select-none">
      <span id="players-attribute-div">
      </span>

      <span id="item-info-div">
        <span id='item-name'></span>
        <span id='item-ammo'></span>
      </span>
    </div>
  </div>


  <!-- chat panel -->
  <div class="absolute-center" id="chat-input-field-div" style="width:21%">
    <div class="form-group" id='chat-message-input'>
      <div class="input-group d-flex justify-content-center">
        <form onsubmit="ige.chat.sendChatMessage(); return false">
          <input type="text" class="form-control btn-sm" id="message" placeholder="Press Enter to send the message" />
        </form>
        <div class="input-group-append" onclick="ige.chat.sendChatMessage()">
          <button class="btn btn-secondary" type="button">
            <i class="fa fa-comment"></i>
          </button>
        </div>
      </div>
    </div>
  </div>

  <div
    style="
      position: absolute;
      bottom: 0;
      min-width: 350px;
      max-width: 450px;
      width: 25%;
    "
  >
    <div
      id="chat-box"
      class="game-ui"
      style=""
    >
      <div id="chat-tab-container" class="hide-on-mobile d-flex flex-column">
        <ul id="tabs" class="nav nav-pills">
          <li class="nav-item">
            <a class="nav-link active" id="pills-chat-tab" data-toggle="pill" href="#pills-chat" role="tab" aria-controls="pills-chat" aria-selected="true">Chat</a>
          </li>
          <li class="nav-item" onclick="renderFriendTabInGame();">
            <a class="nav-link" id="pills-friends-tab" data-toggle="pill" href="#pills-friends" role="tab" aria-controls="pills-friends" aria-selected="false">
              Friends
              <span class="all-friends-count badge text-dark" style="background: yellow"></span>
            </a>
          </li>
          <li class="nav-item" onclick="renderPendingTabInGame();">
            <a class="nav-link" id="pills-pending-tab" data-toggle="pill" href="#pills-pending" role="tab" aria-controls="pills-pending" aria-selected="false">
              Pending
              <span class="pending-request-count badge text-dark" style="background: yellow"></span>
            </a>
          </li>
          
          <li class="nav-item">
            <a id="hide-chat" class="cursor-pointer hide-on-mobile nav-link" style="position: absolute; right: 0;">
              Hide
            </a>
          </li>
          
        </ul>
        <div class="tab-content flex-grow-1 d-flex" style="background-color: rgba(0, 0, 0, 0.5); border-radius: 0px 5px 5px 5px;">
          <div class="tab-pane fade show active w-100" id="pills-chat" role="tabpanel" aria-labelledby="pills-chat-tab">
            <div class="h-100 w-100 p-3">
              <div id="chat-history" class="hide-on-mobile h-100"></div>
            </div>
          </div>
          <div class="tab-pane fade w-100 position-relative" id="pills-friends" role="tabpanel" aria-labelledby="pills-friends-tab">
            <button class="btn btn-default btn-sm position-absolute" style="top: 10px; right: 25px; z-index: 1;" data-toggle="modal" data-target="#add-friends-modal">
              <i class="fa fa-plus"></i>Add Friend
            </button>
            <div id="friends-list" class="p-3 h-100 w-100 text-dark flex-grow-1">

            </div>
          </div>
          <div class="tab-pane fade w-100" id="pills-pending" role="tabpanel" aria-labelledby="pills-pending-tab">
            <div id="pending-list" class="p-3 h-100 w-100 text-dark flex-grow-1">

            </div>
          </div>
        </div>
      </div>
    </div>

    <div id="show-chat" class="btn btn-success d-none">
      <i class="fa fa-comment mr-1"></i>
      Show Chat
    </div>
  </div>
  <!-- chat panel -->

  </div>

  <!-- context menu -->
  <div id="unit-context-menu" class="dropdown-menu" style="display: none; position: absolute;">
    <a id="add-friend-menu-option" class="dropdown-item" onclick="addFriendFromUnitContextMenu()">Add Friend</a>
    <a id="remove-friend-menu-option" class="dropdown-item" onclick="removeFriendFromUnitContextMenu()">Remove Friend</a>
  </div>

</body>


<script crossorigin="anonymous" type="text/javascript" src='https://code.jquery.com/ui/1.12.1/jquery-ui.min.js'></script>

<script>
  var mode = 'play';
  var isOpenedFromIframe = 'true' === 'true';
  var gameId = '5f847c8cc3ba54218289d8dc'
  var gameSlug = 'cCdse8Xa'
  var tier = '2'
  var adblockMessage = $('.adblock-message-container');
  var assetsProvider = '';
  var timers = {"smallChest":-5009,"bigChest":0,"videoAd":0};
  var gameDetails = {"name":"Da Sandbox - Name Tags!","tier":"2","gameSlug":"cCdse8Xa","creator":{"name":"SONadam"},"patchNotes":null,"redirectLink":{"android":null,"ios":null},"moreIoGames":false,"cover":"https://cache.modd.io/asset/spriteImage/1605195434350_dasandbox.jpg","access":"private"};
  var purchasables = '';
  var creator = 'SONadam';
  var noAds = false;
  var isGSConnectionCheckerStarted = false;
  var userId = '5f9b3d89960b8b0187549bb0'
  var sessionId = 'uaFQjrvadvZ8fmSTlCQDNgDdUzLKMwAQ'
  var isLoggedIn = true;
  var userPurchases = null;
  var os = '';
  localStorage.setItem('token',"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1ZjliM2Q4OTk2MGI4YjAxODc1NDliYjAiLCJjcmVhdGVkQXQiOjE2MDU4MDgzMzAxODgsImlhdCI6MTYwNTgwODMzMH0.dxTvqYC9x79NmeOvzoTscDk2OaXSLZusEAFNenISAKU");

  function separate(str) {
    var alphabets = '';
    var numbers = '';
    var chars = str.split('');
    var numberRegex = /[0-9]/;

    // get number segment from end
    while (chars.length) {
      var char = chars[chars.length - 1];

      if (numberRegex.test(char)) {
        numbers = char + numbers;
        chars.pop();
      }
      else {
        break;
      }
    }

    return {
      alphabets: chars.join(''),
      numbers: numbers,
    };
  }

  // fetch server ip array from EJS to JS
  var serverIPString = "asia-3,ussouth-10";
  var serverIPs = serverIPString.split(',');

  serverIPs.forEach(function (serverIP, index) {
    var separated = separate(serverIP);
    var optionText = separated.alphabets + ' ' + separated.numbers;
    var optionId = 'server-option-' + index;

    document.getElementById(optionId).innerHTML = optionText + document.getElementById(optionId).innerHTML;
  });

  window.joinGameSent = {};

  
    var user = {
      _id: '5f9b3d89960b8b0187549bb0',
      coins: 5,
      local: {
        username: 'KIRITO253004',
        email: '',
      }
    };
  
  var playGameButton = document.getElementsByClassName('progress-button')[0];
  var changeServerButton = document.getElementById('change-server');
  var serverList = document.getElementById('server-list');

  function lockVideoAd (seconds) {
    var videoAdTimer = setInterval(function () {
      seconds--;

      if (seconds <= 0) {
        clearInterval(videoAdTimer);
        $('#watch-ad-button')
          .removeClass('pointer-events-none')
          .addClass('cursor-pointer');

        $('#watch-ad-button #active-text').removeClass('d-none');
        $('#watch-ad-button #locked-text').addClass('d-none');
        return;
      }
      else {
        $('#watch-ad-button').removeClass('cursor-pointer').addClass('pointer-events-none');
      }

      var text = toHHMMSS(seconds);
      $('#watch-ad-button #active-text').addClass('d-none');
      $('#watch-ad-button #locked-text').removeClass('d-none');
      $('#video-ad-timer').text(text);
    }, 1000);
  }

  function setupTreasureChestTimers() {
    var smallChestInSeconds = timers.smallChest;
    var bigChestInSeconds = timers.bigChest;
    var videoAdInSeconds = timers.videoAd;

    var smallChestTimer = setInterval(function () {
      smallChestInSeconds--;

      if (smallChestInSeconds <= 0) {
        clearInterval(smallChestTimer);
        $('.small-chest-button')
          .removeClass('pointer-events-none')
          .addClass('cursor-pointer');

        $('.small-chest-text').text('5 Free Coins');
        $('.menu-small-chest-text').text('Click here to open!');

        $('.small-chest-pre-message').addClass('d-none');
        return;
      }
      else {
        $('.small-chest-button')
          .removeClass('cursor-pointer')
          .addClass('pointer-events-none');
      }

      var text = toHHMMSS(smallChestInSeconds);
      $('.small-chest-text').text(text);
      $('.menu-small-chest-text').text(text);
    }, 1000);

    var bigChestTimer = setInterval(function () {
      bigChestInSeconds--;

      if (bigChestInSeconds <= 0) {
        clearInterval(bigChestTimer);
        $('.big-chest-button')
          .removeClass('pointer-events-none')
          .addClass('cursor-pointer');

        $('.big-chest-text').text('10 Free Coins');
        $('.menu-big-chest-text').text('Click here to open!');

        $('.big-chest-pre-message').addClass('d-none');
        return;
      }
      else {
        $('.big-chest-button')
          .removeClass('cursor-pointer')
          .addClass('pointer-events-none');
      }

      var text = toHHMMSS(bigChestInSeconds);
      $('.big-chest-text').text(text);
      $('.menu-big-chest-text').text(text);
    }, 1000);

    if (videoAdInSeconds > 0) {
      lockVideoAd(videoAdInSeconds);
    }
  }

  function startProgressButton() {
    // show loading only if user has not selected the game already
    var speedThreshold = 0.85;
    var completionEffectValue = 0.98;

    var getNextProgressValue = function () {
      if (window.activatePlayGame) {
        if (progressButton.progressValue === completionEffectValue) {
          return 1;
        }
        else {
          return completionEffectValue;
        }
      }

      if (progressButton.progressValue >= speedThreshold) {
        return Math.min(progressButton.progressValue + Math.random() * 0.01, completionEffectValue);
      }
      else {
        return Math.min(progressButton.progressValue + Math.random() * 0.1, speedThreshold)
      }
    }

    if (playGameButton) {
      $(playGameButton).removeClass('d-none');

      window.progressButton = new ProgressButton(playGameButton, {
        callback: function (instance) {
          var jQueryButton = $(instance.button);
          var data = jQueryButton.data();
          var interval = setInterval(function () {
            var progress = getNextProgressValue();
            // console.log(progress);
            instance._setProgress(progress);

            if (progressButton.progressValue === 1) {
              instance._stop(1, true);
              clearInterval(interval);
              clearTimeout(window.refreshModalTimer);
            }
          }, 700);

          initRefreshTimer();

          jQueryButton.addClass('loading-mode');

          if (data && data.loadingText) {
            var textElem = $('#' + data.loadingText);

            if (textElem) {
              textElem.show();
            }
          }
        },
        preActiveMode: function (instance) {
          var jQueryButton = $(instance.button);
          var data = jQueryButton.data();

          jQueryButton.removeClass('loading-mode');
          $('.server-list-container').removeClass('d-none');

          // hide loading text
          if (data && data.loadingText) {
            var textElem = $('#' + data.loadingText);

            if (textElem) {
              textElem.hide();
            }
          }
        }
      });

      window.progressButton._startLoading();
    }
  }

  function initGSConnectionChecker() {
    setInterval(function () {
      var currentTimestamp = Date.now();
      var difference = currentTimestamp - window.lastGSMessageReceived;
      var threshold = 8000;

      if (difference > threshold) {
        $('#refresh-modal').modal('show');
      }
    }, 5000);
  }

  function setupCpmStarVideoAd() {
  }

  $(document).ready(function () {
    $('#invite-friends-modal-url').val(location.href);

    // function bringDownUnitStatus() {
    //   $('#unit-status').css({ bottom: 0 });
    // }

    // if (noAds) {
    //   bringDownUnitStatus();
    // }

    // $('body').on('click', '[name=cpmstar_anchor_close_button]', function () {
    //   bringDownUnitStatus();
    // });

    $.post('/api/game-report/game-access/' + gameId + '/client-load-end')
      .then(function () { }, function (xhr, status, error) {
        // $.post('/api/log', {
        //   game: gameId,
        //   status: xhr.status,
        //   text: xhr.statusText
        // });
      });    

    startProgressButton();

    if (user && user._id) {
      setupTreasureChestTimers();
      setupCpmStarVideoAd();
    }

    
      window.onbeforeunload = function (event) {
        //show conformation when ever player is in the game else not
        // if (ige.client && ige.client.myPlayer && ige.client.myPlayer._stats.selectedUnitId) {
        //   if (!ige.client.disconnected) {
        //     return 'Changes you made may not be saved.';
        //   }
        // }
      };
    

    $('#purchasable-purchase-modal').on('shown.bs.modal', function () {
      $("#purchase-skin-button").attr("disabled", false)
      displayPurchaseModal($(this));
    });

    $('#disable-ad-modal').on('shown.bs.modal', function () {
      displayDisableAdModal($(this));
    });
  });

  function initRefreshTimer() {
    window.refreshModalTimer = setTimeout(function () {
      $('#refresh-modal').modal('show');
    }, 15000);
  }

  function copyURL() {
    var modalBody = $('#invite-friends-modal .modal-body');
    var copyText = $("#invite-friends-modal-url").val();
    var el = document.createElement('textarea');

    el.value = copyText;
    modalBody.append(el);

    el.select();

    document.execCommand('copy');

    el.parentNode.removeChild(el);
  }

  function adBlockStatus(status) {
    if (status) {
      replaceAdsWithDiv()
    }
    else {
      // hide adblock
      adblockMessage.popover('hide');
    }
  }

  function replaceAdsWithDiv() {
    $('#300x250_adunit').html("Please disable your adblock, or this game will become inaccessible after 5 minutes");
    $('#banner-ad-horizontal').html("<div class='col'>Please disable your adblock, or this game will become inaccessible after 5 minutes</div>");
  }



  window.onerror = function (msg, url, line, col, error) {
    var obj = {
      msg: msg,
      url: url,
      line: line,
      col: col,
      error: error
    };

    if (tier !== '1' && creator === 'm0dE') {
      // $.post('/api/log', {
      //   event: 'browser-error',
      //   gameId: gameId,
      //   msg: msg,
      //   url: url,
      //   line: line,
      //   col: col,
      //   error: error
      // });
    }

    var suppressErrorAlert = false;
    // If you return true, then error alerts (like in older versions of
    // Internet Explorer) will be suppressed.
    return suppressErrorAlert;
  };

  function notifyAboutAdblocker() {
    //show adblock
    var adblockMessage = $('.adblock-message-container');
    setTimeout(function () {
      adblockMessage.popover('show')

      setTimeout(function () {
        // hide adblock
        adblockMessage.popover('hide')
      }, 6000);
    }, 2000)
  }


</script>

<script type="application/javascript">
  var isInIFrame = false
  console.log("inside iframe of ", document.referrer);

  if (document.referrer) {
    if (window.location != window.parent.location && document.referrer.includes("y8")) {
      // use to play video ads
      isInIFrame = true;

      // hiding more games link
      $('#more-io-games').hide();
      // hiding shop ad
      $('#shop-ad').hide();

      // loading Y8 SDK
      // Load the JS SDK
      (function (d, s, id) {
        var js, fjs = d.getElementsByTagName(s)[0];
        if (d.getElementById(id)) { return; }
        js = d.createElement(s); js.id = id;
        js.src = document.location.protocol == 'https:' ? "https://cdn.y8.com/api/sdk.js" : "http://cdn.y8.com/api/sdk.js";
        fjs.parentNode.insertBefore(js, fjs);
      }(document, 'script', 'id-jssdk'));
    } else if (document.referrer.includes("crazygames")) {
      $('#more-io-games-anchor').attr("href", "https://www.crazygames.com")
    }
    
  } else {
      // cpmstar anchor ad code. only shown outside iframe
      // 
      //       var cpmstar_anchorad_settings = {
      //     poolid: 79390, //Pool ID assigned by CPMStar
      //     dir: 1
      //   };

      //   (function (d, t, s) { t = d.createElement('script'); t.type = 'text/javascript'; t.src = (d.location.protocol == 'https:' ? '//server' : '//cdn') + '.cpmstar.com/cached/js/anchorad_v100.pack.js'; t.async = true; s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(t, s); })(document, {}, {});
      // 
  }

  function loadJS(file) {
    // DOM: Create the script element
    var jsElm = document.createElement("script");
    // set the type attribute
    jsElm.type = "application/javascript";
    // make the script element load file
    jsElm.src = file;
    // finally insert the element to the body element in order to load the script
    document.body.appendChild(jsElm);
  }
</script>

  <script type="text/javascript" src="/assets/pixi/pixi-legacy.min.js?version=693"></script>
  <script type="text/javascript" src="/assets/game-test.js?version=693"></script>

 <!-- google analytics -->
<script>
    (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
    (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
    m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
    })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

    ga('create', 'UA-83647799-1', 'auto');
    ga('send', 'pageview');
</script>

</html>

<!DOCTYPE html>
<html lang="en" dir="ltr" xmlns:content="http://purl.org/rss/1.0/modules/content/" xmlns:dc="http://purl.org/dc/terms/" xmlns:foaf="http://xmlns.com/foaf/0.1/" xmlns:og="http://ogp.me/ns#" xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#" xmlns:sioc="http://rdfs.org/sioc/ns#" xmlns:sioct="http://rdfs.org/sioc/types#" xmlns:skos="http://www.w3.org/2004/02/skos/core#" xmlns:xsd="http://www.w3.org/2001/XMLSchema#">
<head profile="http://www.w3.org/1999/xhtml/vocab">
<meta name="viewport" content="width=device-width, initial-scale=1" />
<style>

#block-search-form {
display: none; 
}

</style>
<!--[if IE]><![endif]-->
<link rel="dns-prefetch" href="//www.google-analytics.com" />
<link rel="preconnect" href="//www.google-analytics.com" />
<link rel="dns-prefetch" href="//stats.g.doubleclick.net" />
<link rel="preconnect" href="//stats.g.doubleclick.net" />
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<meta name="description" content="Braains.io is a team-based io game where you&#039;re either on the zombie side or human one. As you may of guessed from the title Braains is a zombie survival game and its a bunch of fun! Each server can have up to 50 players, 1 starts as the zombie and his objectives is to spread the infections by tagging the humans. The humans objective of course have to survive the whole match" />
<meta name="generator" content="Drupal 7 (https://www.drupal.org)" />
<link rel="canonical" href="https://iogames.space/braains-io" />
<title>Braains.io | Play Braains.io on iogames.space</title>
<link type="text/css" rel="stylesheet" href="/sites/default/files/advagg_css/css__VnxOn2akQ4eC6wT1neAs2s8xWhpd7uAylil8Daf0gCw__osN5W9-_vewGhl4mgLKl_YdgKobXhsdtyMzxxlu_SVU__-Z3jLCAXWvOfhb4bE7OgVzv8x6PNmjpR01221X0K6B8.css" media="all" />
<script type="0b9b5a1623c31d5af04f02e5-text/javascript" src="/sites/default/files/advagg_js/js__Bs0sbGJrZcVWU22RYaTAndCbeDs8PiDKXg-6wwviiw4__SNFScsrQljCobR5n9RxyMg9s8dP4ZpgVQj3sRrHY4gI__-Z3jLCAXWvOfhb4bE7OgVzv8x6PNmjpR01221X0K6B8.js"></script>
<script type="0b9b5a1623c31d5af04f02e5-text/javascript">
<!--//--><![CDATA[//><!--
(function(i,s,o,g,r,a,m){i["GoogleAnalyticsObject"]=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,"script","//www.google-analytics.com/analytics.js","ga");ga("create", "UA-77565304-1", {"cookieDomain":"auto"});ga("set", "anonymizeIp", true);ga("send", "pageview");
//--><!]]>
</script>
<script type="0b9b5a1623c31d5af04f02e5-text/javascript" src="/sites/default/files/advagg_js/js__tna780n2VQEPaF2oehLGkUCDPl0zRiGbor8Qyrlr7PQ__AGNpXc1NWNUMB7c7EDDiX5O-dfhvGMg-mR7Dl5kTmHE__-Z3jLCAXWvOfhb4bE7OgVzv8x6PNmjpR01221X0K6B8.js"></script>
<script type="0b9b5a1623c31d5af04f02e5-text/javascript">
<!--//--><![CDATA[//><!--
jQuery.extend(Drupal.settings,{"basePath":"\/","pathPrefix":"","ajaxPageState":{"theme":"starkish","theme_token":"ct_ursm3P85JC2yIqVkMji9cXF7yZnKZcJ2-28qTNnA","jquery_version":"1.10","css":{"modules\/system\/system.base.css":1,"modules\/system\/system.menus.css":1,"modules\/system\/system.messages.css":1,"modules\/system\/system.theme.css":1,"misc\/ui\/jquery.ui.core.css":1,"misc\/ui\/jquery.ui.theme.css":1,"misc\/ui\/jquery.ui.menu.css":1,"misc\/ui\/jquery.ui.autocomplete.css":1,"modules\/comment\/comment.css":1,"sites\/all\/modules\/date\/date_api\/date.css":1,"sites\/all\/modules\/date\/date_popup\/themes\/datepicker.1.7.css":1,"modules\/field\/theme\/field.css":1,"sites\/all\/modules\/logintoboggan\/logintoboggan.css":1,"modules\/node\/node.css":1,"modules\/search\/search.css":1,"sites\/all\/modules\/ubercart\/uc_order\/uc_order.css":1,"sites\/all\/modules\/ubercart\/uc_product\/uc_product.css":1,"sites\/all\/modules\/ubercart\/uc_store\/uc_store.css":1,"modules\/user\/user.css":1,"sites\/all\/modules\/youtube\/css\/youtube.css":1,"modules\/forum\/forum.css":1,"sites\/all\/modules\/views\/css\/views.css":1,"sites\/all\/modules\/ckeditor\/css\/ckeditor.css":1,"sites\/all\/modules\/ctools\/css\/ctools.css":1,"sites\/all\/modules\/custompage\/custompage.css":1,"sites\/all\/modules\/panels\/css\/panels.css":1,"sites\/all\/modules\/vote_up_down\/widgets\/thumbs\/thumbs.css":1,"sites\/all\/modules\/nice_menus\/css\/nice_menus.css":1,"sites\/all\/modules\/nice_menus\/css\/nice_menus_default.css":1,"sites\/all\/modules\/search_autocomplete\/css\/themes\/basic-green.css":1,"sites\/all\/modules\/field_group\/field_group.css":1,"sites\/all\/modules\/responsive_dropdown_menus\/theme\/responsive-dropdown-menus.css":1,"sites\/all\/themes\/starkish\/css\/style.css":1,"sites\/all\/themes\/starkish\/css\/print.css":1},"js":{"sites\/all\/modules\/jquery_update\/replace\/jquery\/1.10\/jquery.min.js":1,"misc\/jquery.once.js":1,"misc\/drupal.js":1,"sites\/all\/modules\/jquery_update\/replace\/ui\/ui\/minified\/jquery.ui.core.min.js":1,"sites\/all\/modules\/jquery_update\/replace\/ui\/ui\/minified\/jquery.ui.widget.min.js":1,"sites\/all\/modules\/jquery_update\/replace\/ui\/ui\/minified\/jquery.ui.position.min.js":1,"sites\/all\/modules\/jquery_update\/replace\/ui\/ui\/minified\/jquery.ui.menu.min.js":1,"sites\/all\/modules\/jquery_update\/replace\/ui\/ui\/minified\/jquery.ui.autocomplete.min.js":1,"misc\/ajax.js":1,"sites\/all\/modules\/jquery_update\/js\/jquery_update.js":1,"misc\/progress.js":1,"sites\/all\/modules\/ctools\/js\/ajax-responder.js":1,"sites\/all\/modules\/vote_up_down\/widgets\/thumbs\/thumbs.js":1,"sites\/all\/modules\/search_autocomplete\/js\/jquery.autocomplete.js":1,"sites\/all\/modules\/google_analytics\/googleanalytics.js":1,"sites\/all\/modules\/field_group\/field_group.js":1,"sites\/all\/modules\/responsive_dropdown_menus\/theme\/responsive-dropdown-menus.js":1,"sites\/all\/themes\/starkish\/js\/theme.js":1}},"search_autocomplete":{"form1":{"selector":"#search-form[action=\u0022\/search\/node\u0022] #edit-keys","minChars":"1","max_sug":"10","type":"internal","datas":"https:\/\/iogames.space\/search_autocomplete\/autocomplete\/1\/","fid":"1","theme":"basic-green","auto_submit":"1","auto_redirect":"1"},"form3":{"selector":"#edit-search-block-form--2","minChars":"3","max_sug":"10","type":"internal","datas":"https:\/\/iogames.space\/search_autocomplete\/autocomplete\/3\/","fid":"3","theme":"basic-green","auto_submit":"1","auto_redirect":"1"}},"googleanalytics":{"trackOutbound":1,"trackMailto":1,"trackDownload":1,"trackDownloadExtensions":"7z|aac|arc|arj|asf|asx|avi|bin|csv|doc(x|m)?|dot(x|m)?|exe|flv|gif|gz|gzip|hqx|jar|jpe?g|js|mp(2|3|4|e?g)|mov(ie)?|msi|msp|pdf|phps|png|ppt(x|m)?|pot(x|m)?|pps(x|m)?|ppam|sld(x|m)?|thmx|qtm?|ra(m|r)?|sea|sit|tar|tgz|torrent|txt|wav|wma|wmv|wpd|xls(x|m|b)?|xlt(x|m)|xlam|xml|z|zip"},"urlIsAjaxTrusted":{"\/braains-io":true},"field_group":{"div":"full"},"responsive_dropdown_menus":{"menu-developer":"Developer","devel":"Development","features":"Features","menu-footer-links":"Footer Links","main-menu":"Main menu","management":"Management","navigation":"Navigation","menu-quick-links":"Quick links","menu-top-right":"Top Right","menu-top-strip":"Top Strip","user-menu":"User menu"}});
//--><!]]>
</script>
<script type="0b9b5a1623c31d5af04f02e5-text/javascript" src="https://portal.cdn.yollamedia.com/storage/tag/ps36b86672399699726d34c38747d69d93c49f92a5.js"></script>
</head>
<body class="html not-front not-logged-in two-sidebars page-node page-node- page-node-7114 node-type-game" itemscope="itemscope" itemtype="http://schema.org/WebPage">

<div id="menu_bar">
<div class="region region-menu-bar">
<div id="block-block-10" class="block block-block block-odd first clearfix">
<p><a href="/" title="io games logo"><img alt="io games logo" title="io games logo" src="/sites/default/files/iogames-logo.png" style="width: 292px; height: 50px;" /></a></p>
<div class="colors">
<div class="v2-theme-gradient">&nbsp;</div>
</div>
</div> 
<div id="block-search-form" class="block block-search block-even clearfix">
 <form action="/braains-io" method="post" id="search-block-form" accept-charset="UTF-8"><div><div class="container-inline">
<h2 class="element-invisible">Search form</h2>
<div class="form-item form-type-textfield form-item-search-block-form">
<label class="element-invisible" for="edit-search-block-form--2">Search </label>
<input title="Enter the terms you wish to search for." type="text" id="edit-search-block-form--2" name="search_block_form" value="" size="15" maxlength="128" class="form-text" />
</div>
<div class="form-actions form-wrapper" id="edit-actions"><input type="submit" id="edit-submit" name="op" value="Search" class="form-submit" /></div><input type="hidden" name="form_build_id" value="form-Zs0A6g8armungrMX0pQcAPQyCXANQ3poiWUSuSgsyEY" />
<input type="hidden" name="form_id" value="search_block_form" />
</div>
</div></form></div> 
<div id="block-nice_menus-1" class="block block-nice-menus block-odd clearfix">
<ul class="nice-menu nice-menu-down nice-menu-menu-top-right" id="nice-menu-1"><li class="menu-1664 menu-path-developer first odd  developers mid-1664"><a href="/developer" rel="nofollow">Developers</a></li>
<li class="menu-1689 menu-path-iogamesspace-account-register  even  register mid-1689"><a href="http://iogames.space/account/register" rel="nofollow">Register</a></li>
<li class="menu-1692 menu-path-iogamesspace-account  odd  login mid-1692"><a href="http://iogames.space/account" rel="nofollow">Login</a></li>
<li class="menu-1547 menu-path-front  even last home mid-1547"><a href="/" title="all io games">Home</a></li>
</ul>
</div> 
<div id="block-menu-menu-top-strip" class="block block-menu block-even clearfix">
<ul class="menu"><li class="first leaf io-games mid-1833"><a href="/" title="all io games">io Games</a></li>
<li class="leaf new mid-1835"><a href="https://iogames.space/new" title="New IO games">New</a></li>
<li class="leaf top mid-1834"><a href="/top-rated" title="All the best, top rated IO games! ">Top</a></li>
<li class="leaf popular mid-2190"><a href="/popular" title="popular io games">Popular</a></li>
<li class="leaf shooter mid-1828"><a href="/category/2d-shooter" title="shooter io games">Shooter</a></li>
<li class="leaf battle-royale mid-2182"><a href="/category/battle-royale-games" title="all of the best free online battle royale games">Battle Royale</a></li>
<li class="leaf moomoo mid-1826"><a href="/category/moomoo-style" title="Moomoo-style iogames">Moomoo</a></li>
<li class="leaf team mid-1812"><a href="/category/team" title="">Team</a></li>
<li class="leaf free-for-all mid-1820"><a href="/category/free-for-all" title="">Free-For-All</a></li>
<li class="leaf upgrades mid-1811"><a href="/category/upgrades" title="">Upgrades</a></li>
<li class="leaf slither mid-1818"><a href="/category/slither-style" title="Slither-style io games">Slither</a></li>
<li class="leaf agario mid-1823"><a href="/category/agario-style" title="Agario-style io games">Agario</a></li>
<li class="leaf power-ups mid-1830"><a href="/category/power-ups" title="Power-ups io games">Power-ups</a></li>
<li class="leaf tank mid-1813"><a href="/category/tank" title="">Tank</a></li>
<li class="leaf zombies mid-1816"><a href="/category/zombies" title="">Zombies</a></li>
<li class="leaf diep mid-1819"><a href="/category/diep-style" title="Diep style io games">Diep</a></li>
<li class="leaf rpg mid-1827"><a href="/category/rpg" title="">RPG</a></li>
<li class="leaf racing mid-1829"><a href="/category/racing" title="">Racing</a></li>
<li class="leaf classic mid-1821"><a href="/category/classic" title="">Classic</a></li>
<li class="leaf space mid-1832"><a href="/category/space" title="">Space</a></li>
<li class="leaf asteroids mid-1824"><a href="/category/asteroids" title="">Asteroids</a></li>
<li class="leaf shuffle mid-2006"><a href="/Shuffle" title="Shuffle random io games">Shuffle</a></li>
<li class="leaf splix mid-1817"><a href="/category/splix-style" title="Splix-style io games">Splix</a></li>
<li class="leaf tower mid-1810"><a href="/category/tower-defense" title="Tower defense io games">Tower</a></li>
<li class="leaf maze mid-1825"><a href="/category/maze" title="">Maze</a></li>
<li class="leaf sports mid-1814"><a href="/category/sports" title="">Sports</a></li>
<li class="leaf ocean mid-1831"><a href="/category/ocean" title="">Ocean</a></li>
<li class="last leaf strategy mid-1815"><a href="/category/strategy" title="">Strategy</a></li>
</ul></div> 
</div>
</div>
<div class="recent-games__wrapper"></div>
<div class="main-wrapper">
<div id="main">
<div id="main_inner">
<div class="region region-sidebar-first">
<div id="block-views-home_list-block_32" class="block block-views block-odd first clearfix">
<div class="view view-home-list view-id-home_list view-display-id-block_32 view-dom-id-7b442e18936e1caa611ba4888973032b">
<div class="view-header">

<div style="text-align: center; margin-left: auto;margin-right: auto">
<div style="margin-left: auto;margin-right: auto" class="ympb_target" data-type="desktop-medrec-template" data-subtype="300x250"></div>
</div> </div>
<div class="view-content">
<div class="views-responsive-grid views-responsive-grid-horizontal views-columns-1">
<div class="views-row views-row-1 views-row-first">
<div class="views-column views-column-1 views-column-first">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/footballwars-io.mp4"><a href="/footballwars-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/Construct2_2020-09-16_12-36-07.png?itok=feOmDVrC" width="275" height="157" alt="" title="Footballwars" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/footballwars-io">Football</a></span> </div> </div>
<div class="views-column views-column-2">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/solitaire_30.mp4"><a href="/shrek-fun"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/shrekgame.jpg?itok=yGS24xMu" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/shrek-fun">Shrek.fun</a></span> </div> </div>
<div class="views-column views-column-3">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/battlestick-codec-updated.mp4"><a href="/battlesticknet"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/capsule_616x353.png?itok=w5_Y2y_r" width="275" height="157" alt="" title="Play BattleStick.net" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/battlesticknet">Battlestick.net</a></span> </div> </div>
<div class="views-column views-column-4">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/sharkattaack.mp4"><a href="/shark-attack-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/sharkio2.png?itok=Oa3ahJGL" width="275" height="157" alt="Play Shark Attack.io" title="Play Shark Attack.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/shark-attack-io">Shark Attack.io</a></span> </div> </div>
<div class="views-column views-column-5">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/unfairmaze.mp4"><a href="/unfair-mazes"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/unfair275x157.png?itok=xeEL8AFo" width="275" height="157" alt="" title="Play Unfair Mazes" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/unfair-mazes">Unfair Mazes</a></span> </div> </div>
<div class="views-column views-column-6">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/satelite-io.mp4"><a href="/satelite-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/sm-275x157.png?itok=MO9GiFm9" width="275" height="157" alt="Satelite.io" title="Play Satelite.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/satelite-io">Satelite.io</a></span> </div> </div>
<div class="views-column views-column-7">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/aquapark-io_0.mp4"><a href="/aquapark-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/aquaparkio.png?itok=ApE1vTFS" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/aquapark-io">Aquapark.io</a></span> </div> </div>
<div class="views-column views-column-8">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/dattank_0.mp4"><a href="/dat-tank-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/49673885_2045263865553805_6417629778240602112_o1.png?itok=35Nz5Gps" width="275" height="157" alt="DATTANK-IO" title="DATTANK-IO" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/dat-tank-io">DatTank.IO</a></span> </div> </div>
<div class="views-column views-column-9">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/video_0.mp4"><a href="/UFOz-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/imgcover.png?itok=cjWUfeWA" width="275" height="157" alt="" title="UFOz" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/UFOz-io">UFOz</a></span> </div> </div>
<div class="views-column views-column-10">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/shooters.mp4"><a href="/shooters-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/Shooters_web_thumbnail_1_kck.png?itok=S2QHr4ba" width="275" height="157" alt="" title="Play Shooters.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/shooters-io">Shooters.io</a></span> </div> </div>
<div class="views-column views-column-11">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/outgun-io.mp4"><a href="/outgun-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/logo.jpg?itok=x-HjVFyu" width="275" height="157" alt="" title="Play Outgun.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/outgun-io">outgun.io</a></span> </div> </div>
<div class="views-column views-column-12">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/facepunch.mp4"><a href="/facepunch-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/FACEpunch-thumb.jpg?itok=yO87P24F" width="275" height="157" alt="" title="Play FacePunch.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/facepunch-io">Facepunch.io</a></span> </div> </div>
<div class="views-column views-column-13">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/solitaire_19.mp4"><a href="/clashblade-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/Logo%20ClashBlade%20-%203.png?itok=FTCl7pNO" width="275" height="157" alt="" title="ClashBlade IO" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/clashblade-io">ClashBlade IO</a></span> </div> </div>
<div class="views-column views-column-14">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/bullettown.mp4"><a href="/Bullet-town-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/bulletTown_iogamesspace_275x157.png?itok=3jIBbAvF" width="275" height="157" alt="Bullet Town" title="Bullet Town: Shoot em Up, Collect Cash &amp; Become Mayor" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/Bullet-town-io">Bullet Town</a></span> </div> </div>
<div class="views-column views-column-15">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/yorg-io_0.mp4"><a href="/yorg-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/iogames_space_thumb2.png?itok=e-r8gVIg" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/yorg-io">YORG.io</a></span> </div> </div>
<div class="views-column views-column-16">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/draw-and-gues-updated_0.mp4"><a href="/draw-and-guess-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/draw-guess-big.jpg?itok=78bHWk6a" width="275" height="157" alt="Draw and Guess" title="Play Draw and Guess" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/draw-and-guess-io">Draw and Guess</a></span> </div> </div>
</div>
</div>
</div>
</div></div> 
</div>

<div class="region region-content">
<div id="block-system-main" class="block block-system block-odd first last clearfix">
<script type="application/ld+json">
[{
  "@context": "https://schema.org/",
  "@type": "WebApplication",
  "name": "Braains.io",
  "image": "https://iogames.space/sites/default/files/braains%20cover.jpg",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": 3.8,
    "ratingCount": 23107,
    "bestRating": 5,
    "worstRating": 1
  },
  "applicationCategory": "Game",
        "applicationSubCategory": "io Game",
    "description": "Braains is a team-based io game where you're either on the zombie side or human one.",
  "offers": {
    "@type": "Offer",
    "availability": "http://schema.org/InStock",
    "price": "0",
    "priceCurrency": "USD"
  },
  
 "creator": {
    "@type": "Organization",
    "name": "m0dE"
  },   "operatingSystem": "Windows, Linux, MacOS, any, iOS",
  "screenshot": {
    "@type": "ImageObject",
    "thumbnailUrl": "https://iogames.space/sites/default/files/braains%20cover.jpg"
  }
},{
        "@context": "https://schema.org",
        "@type": "BreadcrumbList",
        "itemListElement": [
            {
                "@type": "ListItem",
                "position": 1,
                "item": {
                    "@type": "Thing",
                    "@id": "https://iogames.space",
                    "name": "io Games"
                }
            },
            {
                "@type": "ListItem",
                "position": 2,
                "item": {
                    "@type": "Thing",
                    "@id": "https://iogames.space/category/team",
                    "name": "Team"
                }
            }
            
        ]
}]
</script>
<div id="node-7114" class="node node-game node-promoted">
<div class="group-main field-group-div"><div class="group-game-container field-group-div"><div class="field field-name-field-link field-type-text field-label-hidden"><div class="field-items"><div class="field-item even"><iframe data-game="https://modd.io/play/two-houses" src="about:blank" frameborder="0" height="660" width="100%" id="game_iframe_window"></iframe><div id="load_screen"><img src="/sites/default/files/pre-branding-md-opti.png" /><div id="load_bar_cont"><div id="load_bar"></div></div><div id="load_sense" style="width:728px;margin-left: auto;margin-right:auto;"></div></div></div></div></div><div class="group-under-game-display field-group-div"><div class="field field-name-title-field field-type-text field-label-hidden"><div class="field-items"><div class="field-item even"><h1>Braains.io</h1>
</div></div></div><div class="field field-name-field-ratingb field-type-number-integer field-label-hidden"><div class="field-items"><div class="field-item even">75</div></div></div><div class="field field-name-field-vote field-type-vud-field field-label-hidden"><div class="field-items"><div class="field-item even"><div class="vud-widget vud-widget-thumbs" id="widget-node-7114">
<div class="up-score clear-block">
<a href="/vote/node/7114/1/vote/thumbs/kNoITugsE2Nf7UxBm-OcXNZ-u-uDrLqEM225ay7ODgc/nojs" rel="nofollow" class="vud-link-up use-ajax" title="Vote up!">
<div class="vote-thumb up-inactive" title="Vote up!"></div>
<div class="element-invisible">Vote up!</div>
</a>
</div>
<div class="down-score clear-block">
<a href="/vote/node/7114/-1/vote/thumbs/O-ZSPZNZw6j11nLHJjb9c3XzfMyFGQ-uKw76_I8yGYQ/nojs" rel="nofollow" class="vud-link-down use-ajax" title="Vote down!">
<div class="vote-thumb down-inactive" title="Vote down!"></div>
<div class="element-invisible">Vote down!</div>
</a>
</div>
<p class="vote-current-score">Points: <strong>2722</strong></p>
</div>
</div></div></div></div></div><div class="group-right field-group-div"><div class="group-left-cont field-group-div"><div class="collapsible group-gdcont field-group-div speed-fast effect-none">
<h3><span class="field-group-format-toggler"></span></h3>
<div class="field-group-format-wrapper" style="display: block;"><div class="field field-name-field-category field-type-taxonomy-term-reference field-label-hidden"><div class="field-items"><div class="field-item even"><a href="/category/team" typeof="skos:Concept" property="rdfs:label skos:prefLabel" datatype="">Team</a></div><div class="field-item odd"><a href="/category/zombies" typeof="skos:Concept" property="rdfs:label skos:prefLabel" datatype="">Zombies</a></div><div class="field-item even"><a href="/category/free-for-all" typeof="skos:Concept" property="rdfs:label skos:prefLabel" datatype="">Free For All</a></div></div></div><div class="field field-name-field-thumbnail field-type-image field-label-hidden"><div class="field-items"><div class="field-item even"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/braains%20cover.jpg" width="275" height="157" alt="" /></div></div></div><div class="field field-name-body field-type-text-with-summary field-label-hidden"><div class="field-items"><div class="field-item even" property="content:encoded"><p>Braains.io is a team-based io game where you're either on the&nbsp;zombie side&nbsp;or human one.</p>
<p>As you may of guessed from the title Braains is a zombie survival game and its a bunch of fun! Each server can have up to 50 players, 1 starts as the zombie and his objectives is to spread the infections by tagging the humans. The humans objective of course have to survive the whole match duration without being tagged, its hard to out run them however so it is recommended to barricade yourself somewhere safe with other players.</p>
<h2>How to play</h2>
<p>Braains is an awesome io version of zombie tag, if you start as the zombie your goal is to tag humans and turn them into zombies so you’re not alone. Once you have infected others they will assist you in the hunt to infect all humans. Within the map is several buildings with entrances and debris to block those entrances with, bare this in mind and try not to accidentally doom your teammates that are sitting safely in houses with barricades as they wont be too happy. To be successful in this game teamwork is a must, if you have multiple people cooperating and blocking off an entrance you have a lot better chance of survival so bare this in mind!</p>
<h2>Controls</h2>
<p>Since Braains.io is a big game of tag, there is no need for attacks or any fancy powers ups, your character is controlled using the WASD keys and to tag people simply walk into them.</p>
</div></div></div></div></div></div></div></div><div class="field field-name-field-video-thumbnail field-type-file field-label-hidden"><div class="field-items"><div class="field-item even"><span class="file"><img class="file-icon" alt="File" title="video/mp4" src="/modules/file/icons/video-x-generic.png" /> <a href="https://iogames.space/sites/default/files/Braains-io-1.mp4" type="video/mp4; length=428417">Braains-io-1.mp4</a></span></div></div></div>
<ul class="links inline"><li class="comment_forbidden first last"><span><a href="/account/login?destination=node/7114%23comment-form">Log in</a> or <a href="/account/register?destination=node/7114%23comment-form">register</a> to post comments</span></li>
</ul>
</div> 

<script type="0b9b5a1623c31d5af04f02e5-text/javascript">
console.log('prevent scrolling');
window.addEventListener("keydown", function(e) {
    // space and arrow keys
    if([32, 37, 38, 39, 40].indexOf(e.keyCode) > -1) {
        e.preventDefault();
    }
}, false);

</script></div> 
<div id="block-views-developer-block_2" class="block block-views block-even clearfix">
<div class="view view-developer view-id-developer view-display-id-block_2 view-dom-id-6b421f4738c5df2942cad0f572e7e56e">
<div class="view-header">
<h3>Discover more games from <a href="/users/394">m0dE</a> ➔</h3> </div>
<div class="view-content">
<div class="views-responsive-grid views-responsive-grid-horizontal views-columns-2">
<div class="views-row views-row-1 views-row-first">
<div class="views-column views-column-1 views-column-first">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><a href="/farmer"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/farmerz.png?itok=ujGb8cr6" width="275" height="157" alt="" title="Play farmerz" /></a></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/farmer">Farmerz</a></span> </div> </div>
<div class="views-column views-column-2 views-column-last">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><a href="/fakemonclub-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/fakemon_0.png?itok=xdT9rCM_" width="275" height="157" alt="" title="Play Fakemon Club" /></a></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/fakemonclub-io">Fakemon Club</a></span> </div> </div>
</div>
<div class="views-row views-row-2 views-row-last">
<div class="views-column views-column-1 views-column-first">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><a href="/braains-ioact-ionedit-ion"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/cover.png?itok=-e98ow-3" width="275" height="157" alt="" title="Play Braains.io Action Edition" /></a></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/braains-ioact-ionedit-ion">Braains.io Action...</a></span> </div> </div>
<div class="views-column views-column-2 views-column-last">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><a href="/braains-io" class="active"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/braains%20cover.jpg?itok=sc9fpLsM" width="275" height="157" alt="" /></a></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/braains-io" class="active">Braains.io</a></span> </div> </div>
</div>
</div>
</div>
</div></div> 
<div id="block-views-home_list-block_34" class="block block-views block-odd clearfix">
<div class="view view-home-list view-id-home_list view-display-id-block_34 view-dom-id-dca67a4411130317f94b1c28b5bed992">
<div class="view-header">
<h2>Discover more io games!</h2> </div>
<div class="view-content">
<div class="views-responsive-grid views-responsive-grid-horizontal views-columns-5">
<div class="views-row views-row-1 views-row-first">
<div class="views-column views-column-1 views-column-first">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/holeio.mp4"><a href="/hole-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/hole-io-thumb.jpg?itok=i-2Cdi0p" width="275" height="157" alt="Hole.io" title="Play Hole.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/hole-io">Hole.io</a></span> </div> </div>
<div class="views-column views-column-2">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/warcall275x157_1.mp4"><a href="/warcall-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/Warcall_banner_IO_gamespace_ok.png?itok=jsPYpC6D" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/warcall-io">WarCall.io</a></span> </div>
<div class="views-field views-field-field-featured"> <div class="field-content">1</div> </div> </div>
<div class="views-column views-column-3">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/pieai.mp4"><a href="/pieai"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/icon_1.png?itok=_H4c1c2v" width="275" height="157" alt="" title="Play Pie.ai" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/pieai">Pie.ai</a></span> </div> </div>
<div class="views-column views-column-4">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/rugbyio.mp4"><a href="/Rugby-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/275_0.jpg?itok=rUAisWVl" width="275" height="157" alt="Play Rugby.io" title="Play Rugby.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/Rugby-io">Rugby.io</a></span> </div> </div>
<div class="views-column views-column-5 views-column-last">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/repuls-halo-multiplayer-battleroyale_2.mp4"><a href="/repuls"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/repul_thumb_275x157_04.jpg?itok=Vfx5VF1i" width="275" height="157" alt="Halo-like First Person Shooter" title="Play Repuls" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/repuls">REPULS</a></span> </div> </div>
</div>
<div class="views-row views-row-2">
<div class="views-column views-column-1 views-column-first">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/Flyordie.mp4"><a href="/flyordie-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/banner_flyordie2.png?itok=w2ki7PxV" width="275" height="157" alt="flyordie.io" title="Play FlyOrDie.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/flyordie-io">FlyOrDie.io</a></span> </div> </div>
<div class="views-column views-column-2">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/spingame_0.mp4"><a href="/fisp-space"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/fisp.jpg?itok=1eAgR9sa" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/fisp-space">Fisp.space</a></span> </div> </div>
<div class="views-column views-column-3">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/IOGAMESthumb.mp4"><a href="/ducklings-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/iogamesSpaceThumb.jpg?itok=p-4k01f2" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/ducklings-io">Ducklings</a></span> </div> </div>
<div class="views-column views-column-4">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/wormate.io_.mp4"><a href="/wormateio"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/wormate.jpg?itok=UjcmcOYY" width="275" height="157" alt="Play WormAte.io" title="Play WormAte.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/wormateio">Wormate.io</a></span> </div> </div>
<div class="views-column views-column-5 views-column-last">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/Gif_Sequence_4.mp4"><a href="/SuperCTF"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/iogames_key.png?itok=OJS5hbJg" width="275" height="157" alt="Action scene of SuperCTF with player shooting eachother" title="SuperCTF Action Shot" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/SuperCTF">SuperCTF</a></span> </div> </div>
</div>
<div class="views-row views-row-3">
<div class="views-column views-column-1 views-column-first">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/lordz_0.mp4"><a href="/lordz-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/LRZ_IOGS_Thumb_22062018.png?itok=wYkfTHa6" width="275" height="157" alt="Assemble the biggest army ever!" title="Play Lordz.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/lordz-io">Lordz.io</a></span> </div> </div>
<div class="views-column views-column-2">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/prerender-iogamesspace.mp4"><a href="/shapez-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/thumb_11.png?itok=eyh8SY-u" width="275" height="157" alt="shapezio | Factorio &quot;Zen Mode&quot;" title="shapezio | Factorio &quot;Zen Mode&quot;" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/shapez-io">shapez.io</a></span> </div>
<div class="views-field views-field-field-featured"> <div class="field-content">1</div> </div> </div>
<div class="views-column views-column-3">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/robostorm_0.mp4"><a href="/robostorm-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/minisize.png?itok=QChOK98g" width="275" height="157" alt="" title="Play RoboStorm" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/robostorm-io">Robostorm.io</a></span> </div> </div>
<div class="views-column views-column-4">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/superhex_0.mp4"><a href="/superhex-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/1200x675_bis.png?itok=hocSFNA4" width="275" height="157" alt="" title="Play Superhex.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/superhex-io">Superhex.io</a></span> </div> </div>
<div class="views-column views-column-5 views-column-last">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/SmashKartVid_v11.mp4"><a href="/smash-karts-io-game"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/SmashKartsIOGameSpace_v4.png?itok=c4_KT3fi" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/smash-karts-io-game">Smash Karts</a></span> </div> </div>
</div>
<div class="views-row views-row-4 views-row-last">
<div class="views-column views-column-1 views-column-first">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/devast_0.mp4"><a href="/devast-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/devastio-275x157_0.png?itok=NAZMRWOu" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/devast-io">Devast.io</a></span> </div> </div>
<div class="views-column views-column-2">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/ezgif-3-e47cd10a4c3f.mp4"><a href="/farmrun-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/banner%20851x486.jpg?itok=1dSove_z" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/farmrun-io">FarmRun.io</a></span> </div> </div>
<div class="views-column views-column-3">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/gunkill.mp4"><a href="/shooterz-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/275_5.jpg?itok=TiEKJ0ja" width="275" height="157" alt="Play Shooterz.io" title="Play Shooterz.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/shooterz-io">Shooterz.io</a></span> </div> </div>
<div class="views-column views-column-4">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/gats-io.mp4"><a href="/gats-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/thumb_thumb_Gatsio_teamupdate.jpg?itok=bnJ3_n1W" width="275" height="157" alt="" title="Play Gats.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/gats-io">Gats.io</a></span> </div> </div>
<div class="views-column views-column-5 views-column-last">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/creatur.mp4"><a href="/creatur-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/Crea-iogames.png?itok=WkPaWKqt" width="275" height="157" alt="" title="Play Creatur.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/creatur-io">Creatur.io</a></span> </div> </div>
</div>
</div>
</div>
</div></div> 
</div>
<div class="region region-sidebar-second">
<div id="block-views-home_list-block_1" class="block block-views block-odd first clearfix">
<div class="view view-home-list view-id-home_list view-display-id-block_1 view-dom-id-3efa3e60f8480ae0395d0e0edf492d61">
<div class="view-header">

<div style="text-align: center; margin-left: auto;margin-right: auto">
<div style="margin-left: auto;margin-right: auto" class="ympb_target" data-type="desktop-medrec-template" data-subtype="300x250"></div>
<br />
<br />
<div style="margin-left: auto;margin-right: auto" class="ympb_target" data-type="desktop-medrec-template" data-subtype="300x250"></div>
</div> </div>
<div class="view-content">
<div class="views-responsive-grid views-responsive-grid-horizontal views-columns-1">
<div class="views-row views-row-1 views-row-first">
<div class="views-column views-column-1 views-column-first">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/warcall275x157_1.mp4"><a href="/warcall-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/Warcall_banner_IO_gamespace_ok.png?itok=jsPYpC6D" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/warcall-io">WarCall.io</a></span> </div>
<div class="views-field views-field-field-featured"> <div class="field-content">1</div> </div> </div>
<div class="views-column views-column-2">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/prerender-iogamesspace.mp4"><a href="/shapez-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/thumb_11.png?itok=eyh8SY-u" width="275" height="157" alt="shapezio | Factorio &quot;Zen Mode&quot;" title="shapezio | Factorio &quot;Zen Mode&quot;" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/shapez-io">shapez.io</a></span> </div>
<div class="views-field views-field-field-featured"> <div class="field-content">1</div> </div> </div>
<div class="views-column views-column-3">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/good-game-empire.mp4"><a href="/good-game-empire"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/em_arrows_275x157_logo.jpg?itok=J4mo1wfh" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/good-game-empire">Goodgame Empire</a></span> </div>
<div class="views-field views-field-field-featured"> <div class="field-content">1</div> </div> </div>
<div class="views-column views-column-4">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/big-farm-game.mp4"><a href="/big-farm-game"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/bf_harvester_275x157_logo.jpg?itok=gLp2e2Kq" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/big-farm-game">Big Farm</a></span> </div>
<div class="views-field views-field-field-featured"> <div class="field-content">1</div> </div> </div>
<div class="views-column views-column-5">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/taming-preview.mp4"><a href="/taming-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/banner-275x157_1.png?itok=9IYo8tpP" width="275" height="157" alt="Play Taming.io" title="Taming.io | Craft - Tame - Evolve |" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/taming-io">Taming.io</a></span> </div>
<div class="views-field views-field-field-featured"> <div class="field-content">1</div> </div> </div>
<div class="views-column views-column-6">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/skribbl-io.mp4"><a href="/skribbl-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/thumbnail_13.png?itok=y0LBTEBB" width="275" height="157" alt="" title="Play Skribbl.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/skribbl-io">Skribbl.io</a></span> </div> </div>
<div class="views-column views-column-7">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/moomoo-io.mp4"><a href="/moomoo-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/moomoo-io.png?itok=SFdO5unf" width="275" height="157" alt="" title="Play MooMoo.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/moomoo-io">Moomoo.io</a></span> </div> </div>
<div class="views-column views-column-8">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/mope.mp4"><a href="/mope-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/mope257_0.jpg?itok=MCMM19_L" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/mope-io">Mope.io</a></span> </div> </div>
<div class="views-column views-column-9">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/starveio.mp4"><a href="/starve-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/starveio-275x157.png?itok=vxNUBYhu" width="275" height="157" alt="" title="Survive on the Starve.io Universe!" /></a> </div></div> </div> 
<div class="views-field views-field-title"> <span class="field-content"><a href="/starve-io">Starve.io</a></span> </div> </div>
<div class="views-column views-column-10">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/brutal.mp4"><a href="/brutal-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/banner_iogames.png?itok=G4y0pHh1" width="275" height="157" alt="" title="Play Brutal.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/brutal-io">Brutal.io</a></span> </div> </div>
<div class="views-column views-column-11">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/superhex_0.mp4"><a href="/superhex-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/1200x675_bis.png?itok=hocSFNA4" width="275" height="157" alt="" title="Play Superhex.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/superhex-io">Superhex.io</a></span> </div> </div>
<div class="views-column views-column-12">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/Braains-io-1.mp4"><a href="/braains-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/braains%20cover.jpg?itok=sc9fpLsM" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/braains-io">Braains.io</a></span> </div> </div>
<div class="views-column views-column-13">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/starblast_0.mp4"><a href="/starblast-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/starblast.png?itok=GwKD-K_e" width="275" height="157" alt="" title="Play StarBlast.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/starblast-io">Starblast.io</a></span> </div> </div>
<div class="views-column views-column-14">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/squadd_0.mp4"><a href="/squadd-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/Squaddio_444x287.jpg?itok=MKOMTLFr" width="275" height="157" alt="" title="Play Squadd.io" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/squadd-io">Squadd.io</a></span> </div> </div>
<div class="views-column views-column-15">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/kugeln-io.mp4"><a href="/kugeln-io"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/kugeln.jpg?itok=r5clR8wL" width="275" height="157" alt="" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/kugeln-io">Kugeln.io</a></span> </div> </div>
<div class="views-column views-column-16">
<div class="views-field views-field-field-thumbnail"> <div class="field-content"><div class="video_thumb_cont" data-video="https://iogames.space/sites/default/files/battlestick-codec-updated.mp4"><a href="/battlesticknet"><img typeof="foaf:Image" src="https://iogames.space/sites/default/files/styles/iogames_thumbs2/public/capsule_616x353.png?itok=w5_Y2y_r" width="275" height="157" alt="" title="Play BattleStick.net" /></a> </div></div> </div>
<div class="views-field views-field-title"> <span class="field-content"><a href="/battlesticknet">Battlestick.net</a></span> </div> </div>
</div>
</div>
</div>
</div></div> 
</div>

<div style="clear:both;"></div>
</div>
</div>
</div>
<div id="footer_menu_bar">
<div class="region region-footer">
<div id="block-block-11" class="block block-block block-odd first clearfix">
<div class="colors">
<div class="v2-theme-gradient">&nbsp;</div>
</div>
<p style="padding:0;margin:0;"><a href="/" id="logo_footer"><img alt="" src="/sites/default/files/iogames-logo.png" style="width: 292px; height: 50px; float: left;" /></a></p>
<p id="footer_p">© 2020 iogames.space. All Rights Reserved.</p>
</div> 
<div id="block-menu-menu-footer-links" class="block block-menu block-even clearfix">
<ul class="menu"><li class="first leaf get-your-game-featured mid-2020"><a href="/feature-your-io-game" title="feature your io game">Get Your Game Featured</a></li>
<li class="leaf contact mid-787"><a href="/contact-us" title="">Contact</a></li>
<li class="leaf terms mid-1125"><a href="/terms-and-conditions" title="">Terms</a></li>
<li class="last leaf privacy mid-1124"><a href="/privacy-policy" title="">Privacy</a></li>
</ul></div> 
</div>
</div>
<div id="main_buttons">
<div id="button_twitter" class="button_twitter">
<iframe name="iframe" src="/frames/twitter.html">
        </iframe>
</div>
</div>
<div class="ympb_target" data-type="desktop-adhesion" id="dhesion"></div>
<script src="https://ajax.cloudflare.com/cdn-cgi/scripts/7089c43e/cloudflare-static/rocket-loader.min.js" data-cf-settings="0b9b5a1623c31d5af04f02e5-|49" defer=""></script></body>
</html>
