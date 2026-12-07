# CTL Overlay

Player overlay used for Collegiate Tetris League crew battles and the TETR.IO World Series. Displays player avatars in a "player select" scene, stages two players once teams have picked who they are sending in for a "players chosen" scene, and moves the players to the corners during the game.

Bundles the following additional QOL features:

- Display & export round history
- Bans
- Auto update match information (title, teams, icons)
- Integrated point inputs

Forked from the original [ctl-overlay](https://github.com/orznull/ctl-overlay) by Orz for future maintenance and new features as the CTL format changes.

## Demo

https://github.com/user-attachments/assets/437ca821-35a1-4d43-9034-f2e265f7fd13

# Setup and Usage

Refer to the [TWS production guide](https://docs.google.com/document/d/16U-F-b7rkEPf_xnpihTUOp_1UJcUuymPZ2UM1O43uo4/edit?usp=sharing) for additional setup and usage information.

## Add the Overlay

You can add the overlay as a **browser source** in OBS with the URL https://jeffrey-xue.github.io/ctl-overlay/#/overlay. Ensure that you set the correct page permissions ("Read access to user information") so the page can read the current scene, and that the width and height are set to 1920x1080.

<img width="782" height="555" alt="obs64_nk32qR5is7" src="https://github.com/user-attachments/assets/ccfcccef-890b-49d6-9c52-e09e6b957d6b" />

## Scene Setup

This overlay will respond to the scenes named `game-scene`, `players-chosen`, and `player-select`. For all other scenes, the overlay will hide the player avatars.

This overlay also writes to the following sources via obs-websocket:

- `teamnameleft` and `teamnameright`
- `scoreleft` and `scoreright`
- `crestL` and `crestR` to set country flag icons.
- the group `righttracker` to account for a OBS pixel shifting bug.

## Auto Score from the Game

With the config dock connected to OBS, paste this into the game's dev console (Ctrl+Shift+I).

```js
(() => {
  window.ctlScoreStop?.();
  const ws = new WebSocket('ws://127.0.0.1:4455');
  let ready = false;
  let scores = null;
  let sent = '';
  const flush = () => {
    if (!ready || !scores || scores.join() === sent) return;
    sent = scores.join();
    ws.send(JSON.stringify({ op: 6, d: { requestType: 'BroadcastCustomEvent', requestId: sent, requestData: { eventData: { type: 'ctl-score', scores } } } }));
  };
  const update = (next) => {
    if (next.length !== 2 || !next.every(Number.isFinite)) return;
    scores = next;
    flush();
  };
  ws.onmessage = (e) => {
    const { op } = JSON.parse(e.data);
    if (op === 0) ws.send(JSON.stringify({ op: 1, d: { rpcVersion: 1, eventSubscriptions: 0 } }));
    if (op === 2) (ready = true), flush();
  };
  const text = (selector) => document.querySelector(selector)?.innerText.trim() ?? '';
  const slide = document.getElementById('scoreslide');
  const victory = document.getElementById('victory');
  const watch = { attributes: true, attributeFilter: ['class'] };
  const scoreObserver = new MutationObserver(() => {
    if (!slide.classList.contains('pingedp1') && !slide.classList.contains('pingedp2')) return;
    update([parseInt(text('#scoreslide_duel_p1 h1')), parseInt(text('#scoreslide_duel_p2 h1'))]);
  });
  const victoryObserver = new MutationObserver(() => {
    if (victory.classList.contains('hidden')) return;
    const match = text('#victory_sub').match(/^(\d+) - (\d+) POINTS$/);
    if (!match) return;
    const [winner, loser] = [Number(match[1]), Number(match[2])];
    update(text('#victory_victor') === text('#scoreslide_duel_p1 p') ? [winner, loser] : [loser, winner]);
  });
  scoreObserver.observe(slide, watch);
  victoryObserver.observe(victory, watch);
  window.ctlScoreStop = () => (scoreObserver.disconnect(), victoryObserver.disconnect(), ws.close());
})();
```

**Note:** Because this overlay updates its input through `localStorage`, updating config will only work through the OBS dock panel.

## License

[MIT license](./LICENSE.txt)
