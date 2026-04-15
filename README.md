# DUDA.CO-TWITCH
Integration with HTML widget

### DUDA > TWITCH > INTEGRACION LIVESTREEM > 
````
<div id="twitch-embed">
 </div>
 <script src="https://embed.twitch.tv/embed/v1.js">
 </script>
 <script type="text/javascript">
  new Twitch.Embed("twitch-embed", {
    width: "100%",
    height: "100%",
    channel: "yourchannell",
    layout: "video",
    parent: ["www.example", "www.optinonal"]
  });
 </script>
 <style>
  #twitch-embed {
    position: relative;
    width: 100%;
    padding-bottom: 56.25%; /* Relación 16:9 */
    height: 0;
    overflow: hidden;
  }
  #twitch-embed iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
  }
 </style>
````
