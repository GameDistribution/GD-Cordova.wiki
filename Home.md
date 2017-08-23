Current this plugin is on test environment and not published yet. This wiki describes how to integrate plugin as relative path into a cordova app.

After downloading GDApi plugin, place it somewhere in your project so that you can access its path easily.

Inside your cordova app, open a terminal window. To able to add plugin using relative path, command is : 
   cordova plugin add "PATH_WHERE_PLUGIN_LOCATED" (direct path where plugin.xml located).

Open the terminal on cordova project folder and run the command below according to where you put plugin in order to add plugin into the project.

**cordova plugin add ~/GDApi**

### Methods
* cordova.plugins.GDApi.init(["GAME_ID","USER_ID"],successCallbackFunction,errorCallbackFunction);

* cordova.plugins.GDApi.showBanner(successCallbackFunction,errorCallbackFunction);

* cordova.plugins.GDApi.setAdListener(onEventReceivedCallbackFunction,errorCallbackFunction);

* cordova.plugins.GDApi.addTestDevice("DEVICE_ID",successCallbackFunction,errorCallbackFuntion);
If any test device is added, api will return a test ads. This requires Adx integration to be live.



### How to Use

<pre><code>//index.js which is an example javascript file handles cordova and our plugin
var app = {

    initialize: function() {
        document.addEventListener('deviceready', this.onDeviceReady.bind(this), false);
    },

    // deviceready Event Handler
    onDeviceReady: function() {
        this.receivedEvent('deviceready');
    },

    receivedEvent: function(id) {
        // Device is ready, we can init api here.
        var gameId = "853f13d525a54ce79c102a5c46b56715";
        var userId=  "82B343C2-7535-41F8-A620-C518E96DE8F6-s1";

        // Init also means requesting preroll ad if developer enables it on analytic side.
        cordova.plugins.GDApi.init([gameId,userId],this.succes,this.error);

        // This is an example usage. We request ads per two mins.
        setInterval(function() {
            cordova.plugins.GDApi.showBanner(this.succes,this.error);
        }, 120000);

        // Handling ad events such as "ad received, started, closed"
        cordova.plugins.GDApi.setAdListener(this.onBannerEvent,this.error);

    },

    succes: function(data){
      console.log(data);
    },

    error: function(data) {
      console.log(data);
    },

    onBannerEvent: function (data) {
      console.log(JSON.stringify(data));
    }
};

app.initialize();
</code></pre>


To be able to test , we need to add "GDApi.js" and "index.js" into www/index.html of our cordova project.

<pre><code>//on index.html
//our plugin path on project. It must be put after "cordova.js"
<script type="text/javascript" src="cordova.js"></script>
<script type="text/javascript" src="plugins\gd.plugin.cordova.api\www\GDApi.js"></script> 
<script type="text/javascript" src="js/index.js"></script> 
</code></pre>

