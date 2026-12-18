<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>映像視聴実験</title>
<style>
body{font-family:sans-serif;max-width:800px;margin:40px auto;padding:16px;text-align:center}
#player{width:100%;aspect-ratio:16/9;min-height:200px;height:auto}
#status{margin:20px 0;color:#555}
</style>
</head>
<body>
<h1>映像視聴に関する調査</h1>
<p>動画をご視聴ください。</p>
<div id="player"></div>
<p id="status" role="status">動画を読み込んでいます。</p>
<script>
const VIDEO_ID = "WgzZRA260X0";
const PAUSE_AT = 30;
const PAUSE_DURATION = 10 * 1000;

let player;
let triggered = false;
let phase = "ready";
let timer;
let monitor;

function status(message) {
  document.getElementById("status").textContent = message;
}

function onYouTubeIframeAPIReady() {
  player = new YT.Player("player", {
    videoId: VIDEO_ID,
    playerVars: {
      playsinline: 1,
      origin: location.origin
    },
    events: {
      onReady: function () {
        status("再生ボタンを押してください。");
        monitor = setInterval(checkTime, 200);
      },
      onStateChange: function (event) {
        if (event.data === YT.PlayerState.PAUSED && phase === "requested") {
          phase = "waiting";
          status("一時停止中です。自動で再開します。");
          timer = setTimeout(function () {
            phase = "resuming";
            player.playVideo();
          }, PAUSE_DURATION);
        } else if (event.data === YT.PlayerState.PLAYING) {
          if (phase === "waiting") {
            clearTimeout(timer);
            status("中断中に手動で再開されました。");
          } else {
            status("動画を再生しています。");
          }
          phase = "playing";
        } else if (event.data === YT.PlayerState.ENDED) {
          clearTimeout(timer);
          clearInterval(monitor);
          status("動画の視聴が終了しました。");
        }
      },
      onAutoplayBlocked: function () {
        status("自動再開が制限されました。再生ボタンを押してください。");
      },
      onError: function () {
        status("動画を再生できません。");
      }
    }
  });
}

function checkTime() {
  if (!triggered &&
      player.getPlayerState() === YT.PlayerState.PLAYING &&
      player.getCurrentTime() >= PAUSE_AT) {
    triggered = true;
    phase = "requested";
    player.pauseVideo();
  }
}
</script>
<script src="https://www.youtube.com/iframe_api"></script>
</body>
</html>

