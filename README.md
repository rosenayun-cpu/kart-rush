# kart-rush
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>카트 러쉬 온라인 · 트랙 선택 멀티 레이싱</title>
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
      touch-action: none;
    }

    body {
      background: #090d16;
      color: #f8fafc;
      font-family: "Pretendard", "Apple SD Gothic Neo", sans-serif;
      overflow: hidden;
      width: 100vw;
      height: 100dvh;
    }

    .screen {
      position: fixed;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at top, #1e293b, #090d16);
      padding: 16px;
      z-index: 20;
      overflow-y: auto;
      touch-action: pan-y;
    }

    .card {
      width: 100%;
      max-width: 460px;
      background: rgba(15, 23, 42, 0.95);
      border: 1px solid rgba(148, 163, 184, 0.25);
      border-radius: 22px;
      padding: 22px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65);
    }

    .title {
      font-size: 24px;
      font-weight: 900;
      text-align: center;
      margin-bottom: 4px;
      background: linear-gradient(90deg, #38bdf8, #34d399, #fbbf24);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .subtitle {
      text-align: center;
      font-size: 13px;
      color: #94a3b8;
      margin-bottom: 16px;
    }

    .field {
      margin-bottom: 13px;
    }

    .field label {
      display: block;
      font-size: 12px;
      color: #cbd5e1;
      margin-bottom: 6px;
      font-weight: 700;
    }

    input[type="text"],
    select {
      width: 100%;
      padding: 11px 13px;
      border-radius: 12px;
      border: 1px solid #334155;
      background: #0f172a;
      color: #f8fafc;
      font-size: 14.5px;
      touch-action: manipulation;
      user-select: text;
      -webkit-user-select: text;
    }

    .color-row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .color-btn {
      width: 34px;
      height: 34px;
      border-radius: 999px;
      border: 3px solid transparent;
      cursor: pointer;
      touch-action: manipulation;
    }

    .color-btn.active {
      border-color: #ffffff;
      transform: scale(1.1);
    }

    .track-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .track-btn {
      padding: 10px 6px;
      border-radius: 12px;
      border: 1.5px solid #334155;
      background: #1e293b;
      color: #e2e8f0;
      font-size: 11.5px;
      font-weight: 800;
      text-align: center;
      cursor: pointer;
      touch-action: manipulation;
      line-height: 1.35;
    }

    .track-btn.active {
      border-color: #38bdf8;
      background: rgba(56, 189, 248, 0.2);
      color: #ffffff;
    }

    .btn {
      width: 100%;
      padding: 13px;
      border: none;
      border-radius: 14px;
      font-size: 15.5px;
      font-weight: 800;
      cursor: pointer;
      touch-action: manipulation;
      margin-top: 8px;
    }

    .btn-primary {
      background: linear-gradient(90deg, #10b981, #06b6d4);
      color: #042f2e;
    }

    .btn-secondary {
      background: #1e293b;
      color: #e2e8f0;
      border: 1px solid #334155;
    }

    .btn-ghost {
      background: transparent;
      color: #94a3b8;
      font-size: 13px;
      padding: 8px;
    }

    .divider {
      text-align: center;
      font-size: 12px;
      color: #64748b;
      margin: 12px 0 6px;
    }

    .join-row {
      display: flex;
      gap: 8px;
    }

    .join-row input {
      text-transform: uppercase;
      letter-spacing: 2px;
      font-weight: 800;
      text-align: center;
    }

    .join-row button {
      width: 108px;
      margin-top: 0;
      flex-shrink: 0;
    }

    .room-banner {
      background: rgba(6, 182, 212, 0.12);
      border: 1px solid rgba(34, 211, 238, 0.35);
      border-radius: 14px;
      padding: 14px;
      text-align: center;
      margin-bottom: 14px;
    }

    .room-code {
      font-size: 28px;
      font-weight: 900;
      letter-spacing: 4px;
      color: #38bdf8;
      margin: 4px 0 10px;
    }

    .player-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 14px;
    }

    .player-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: #1e293b;
      padding: 10px 14px;
      border-radius: 12px;
      font-size: 14px;
      font-weight: 700;
    }

    .dot {
      width: 13px;
      height: 13px;
      border-radius: 999px;
      display: inline-block;
      margin-right: 8px;
    }

    .status-msg {
      text-align: center;
      font-size: 12px;
      color: #fbbf24;
      margin-top: 8px;
      min-height: 18px;
    }

    .game-wrap {
      position: relative;
      width: 100vw;
      height: 100dvh;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }

    .hud-top {
      position: absolute;
      top: max(12px, env(safe-area-inset-top));
      left: 12px;
      right: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      pointer-events: none;
    }

    .pill {
      background: rgba(15, 23, 42, 0.82);
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 999px;
      padding: 7px 14px;
      font-size: 12.5px;
      font-weight: 800;
    }

    .nitro-hud {
      position: absolute;
      top: calc(max(12px, env(safe-area-inset-top)) + 44px);
      left: 50%;
      transform: translateX(-50%);
      width: min(260px, 72vw);
      background: rgba(15, 23, 42, 0.84);
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 12px;
      padding: 7px 12px;
      pointer-events: none;
    }

    .nitro-row {
      display: flex;
      justify-content: space-between;
      font-size: 11.5px;
      font-weight: 800;
      color: #38bdf8;
      margin-bottom: 4px;
    }

    .bar-bg {
      width: 100%;
      height: 9px;
      background: #1e293b;
      border-radius: 999px;
      overflow: hidden;
    }

    .bar-fill {
      width: 0%;
      height: 100%;
      background: linear-gradient(90deg, #38bdf8, #22d3ee, #fde047);
      transition: width 0.06s linear;
    }

    .mobile-controls {
      position: absolute;
      bottom: max(18px, env(safe-area-inset-bottom));
      left: 14px;
      right: 14px;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      pointer-events: none;
      z-index: 12;
    }

    .ctrl-group {
      display: flex;
      gap: 12px;
      pointer-events: auto;
    }

    .m-btn {
      width: 72px;
      height: 72px;
      border-radius: 20px;
      border: 2px solid rgba(255, 255, 255, 0.25);
      background: rgba(15, 23, 42, 0.72);
      color: #f8fafc;
      font-size: 18px;
      font-weight: 900;
      display: flex;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(6px);
    }

    .m-btn.pressed {
      transform: scale(0.93);
      background: rgba(56, 189, 248, 0.45);
      border-color: #38bdf8;
    }

    .m-btn.drift {
      background: rgba(245, 158, 11, 0.28);
      border-color: rgba(251, 191, 36, 0.65);
      font-size: 14px;
    }

    .m-btn.nitro {
      background: rgba(6, 182, 212, 0.25);
      border-color: rgba(34, 211, 238, 0.6);
      font-size: 14px;
    }

    .m-btn.nitro.ready {
      background: linear-gradient(135deg, #06b6d4, #22c55e);
      color: #042f2e;
      border-color: #a7f3d0;
      box-shadow: 0 0 20px rgba(34, 211, 238, 0.6);
    }

    .countdown {
      position: fixed;
      inset: 0;
      display: none;
      align-items: center;
      justify-content: center;
      font-size: 84px;
      font-weight: 900;
      color: #fde047;
      text-shadow: 0 8px 28px rgba(0, 0, 0, 0.85);
      pointer-events: none;
      z-index: 18;
    }

    .result-box {
      background: rgba(30, 41, 59, 0.75);
      border-radius: 14px;
      padding: 14px;
      margin: 14px 0 18px;
      font-size: 14px;
      line-height: 1.9;
    }
  </style>
</head>
<body>
  <div class="screen" id="homeScreen">
    <div class="card">
      <div class="title">카트 러쉬 온라인</div>
      <p class="subtitle">트랙을 고르고 초대 링크로 친구와 실시간 대결!</p>

      <div class="field">
        <label for="nickInput">내 닉네임</label>
        <input type="text" id="nickInput" maxlength="10" placeholder="닉네임 입력" value="라이더" />
      </div>

      <div class="field">
        <label>트랙 선택</label>
        <div class="track-grid" id="trackPicker">
          <button type="button" class="track-btn active" data-track="village">빌리지<br/>고가의 질주</button>
          <button type="button" class="track-btn" data-track="neon">네온<br/>아우토반</button>
          <button type="button" class="track-btn" data-track="desert">사막 빙하<br/>크로스</button>
        </div>
      </div>

      <div class="field">
        <label>카트 색상</label>
        <div class="color-row" id="colorPicker"></div>
      </div>

      <button class="btn btn-primary" id="createRoomBtn">온라인 방 만들기 (친구 초대)</button>

      <div class="divider">또는 친구에게 받은 방 코드 입력</div>
      <div class="join-row">
        <input type="text" id="roomCodeInput" maxlength="5" placeholder="코드 5자리" />
        <button class="btn btn-secondary" id="joinRoomBtn">참여하기</button>
      </div>

      <button class="btn btn-ghost" id="soloPracticeBtn">AI 라이벌과 바로 대결하기</button>
      <div class="status-msg" id="homeStatus"></div>
    </div>
  </div>

  <div class="screen" id="waitingScreen" style="display: none;">
    <div class="card">
      <div class="title">멀티플레이 대기실</div>
      <p class="subtitle" id="waitingTrackLabel">선택 트랙: 빌리지 고가의 질주</p>

      <div class="room-banner">
        <div style="font-size: 12px; color: #94a3b8;">방 코드</div>
        <div class="room-code" id="displayRoomCode">-----</div>
        <button class="btn btn-secondary" id="copyLinkBtn" style="padding: 10px; font-size: 14px;">
          초대 링크 복사하기
        </button>
      </div>

      <div class="field" id="hostOptionsWrap">
        <label for="lapSelect">목표 랩 수</label>
        <select id="lapSelect">
          <option value="1">1 랩 (스피드전)</option>
          <option value="2" selected>2 랩 (기본)</option>
          <option value="3">3 랩 (지구력전)</option>
        </select>
      </div>

      <div class="player-list" id="playerList"></div>

      <button class="btn btn-primary" id="hostStartBtn" style="display: none;">레이스 시작!</button>
      <p class="subtitle" id="guestWaitText" style="display: none; margin-top: 10px;">
        방장이 레이스를 시작할 때까지 기다리는 중...
      </p>
      <button class="btn btn-ghost" id="leaveRoomBtn">나가기</button>
      <div class="status-msg" id="waitStatus"></div>
    </div>
  </div>

  <div class="screen" id="resultScreen" style="display: none;">
    <div class="card" style="text-align: center;">
      <div class="title" id="resultTitle">레이스 종료!</div>
      <div class="result-box" id="resultSummary"></div>
      <button class="btn btn-primary" id="againBtn">한 판 더 하기</button>
      <button class="btn btn-ghost" id="backHomeBtn">처음으로</button>
    </div>
  </div>

  <div class="countdown" id="countdown">3</div>

  <div class="game-wrap">
    <canvas id="gameCanvas"></canvas>

    <div class="hud-top">
      <div class="pill" id="hudRank">1위 · 1/2랩</div>
      <div class="pill" id="hudSpeed">0 km/h</div>
    </div>

    <div class="nitro-hud">
      <div class="nitro-row">
        <span>NITRO</span>
        <span id="nitroPctText">0%</span>
      </div>
      <div class="bar-bg">
        <div class="bar-fill" id="nitroFill"></div>
      </div>
    </div>

    <div class="mobile-controls">
      <div class="ctrl-group">
        <button type="button" class="m-btn" data-act="left">◀</button>
        <button type="button" class="m-btn" data-act="right">▶</button>
      </div>
      <div class="ctrl-group">
        <button type="button" class="m-btn drift" data-act="drift">DRIFT</button>
        <button type="button" class="m-btn nitro" id="nitroBtn" data-act="nitro">NITRO</button>
      </div>
    </div>
  </div>

  <script>
    const TRACKS = {
      village: {
        name: "빌리지 고가의 질주",
        skyTop: "#0284c7",
        skyBot: "#bae6fd",
        ground: "#4ade80",
        road: "#334155",
        curbA: "#ef4444",
        curbB: "#f8fafc",
        pillar: "#f8fafc",
        curveFreq: 2,
        curveAmp: 0.42,
        botSpeed: 695
      },
      neon: {
        name: "네온 아우토반",
        skyTop: "#090d16",
        skyBot: "#311042",
        ground: "#0f172a",
        road: "#1e293b",
        curbA: "#22d3ee",
        curbB: "#e879f9",
        pillar: "#22d3ee",
        curveFreq: 3,
        curveAmp: 0.56,
        botSpeed: 720
      },
      desert: {
        name: "사막 빙하 크로스",
        skyTop: "#c2410c",
        skyBot: "#fde68a",
        ground: "#e2e8f0",
        road: "#78350f",
        curbA: "#f59e0b",
        curbB: "#38bdf8",
        pillar: "#fbbf24",
        curveFreq: 4,
        curveAmp: 0.5,
        botSpeed: 710
      }
    };

    const PALETTE = ["#ef4444", "#3b82f6", "#f59e0b", "#10b981", "#a855f7", "#ec4899"];
    let selectedTrack = "village";
    let myColor = PALETTE[1];
    let myNick = "라이더";

    document.querySelectorAll(".track-btn").forEach((btn) => {
      btn.onclick = () => {
        document.querySelectorAll(".track-btn").forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        selectedTrack = btn.dataset.track;
        document.getElementById("waitingTrackLabel").textContent = `선택 트랙: ${TRACKS[selectedTrack].name}`;
      };
    });

    const colorPicker = document.getElementById("colorPicker");
    PALETTE.forEach((hex) => {
      const b = document.createElement("button");
      b.type = "button";
      b.className = "color-btn" + (hex === myColor ? " active" : "");
      b.style.background = hex;
      b.onclick = () => {
        document.querySelectorAll(".color-btn").forEach((el) => el.classList.remove("active"));
        b.classList.add("active");
        myColor = hex;
      };
      colorPicker.appendChild(b);
    });

    const urlParams = new URLSearchParams(window.location.search);
    const invitedRoom = urlParams.get("room");
    if (invitedRoom) {
      document.getElementById("roomCodeInput").value = invitedRoom.toUpperCase();
      document.getElementById("homeStatus").textContent = `초대받은 방 코드(${invitedRoom.toUpperCase()})가 입력되었어요! 참여하기를 누르세요.`;
    }

    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");

    function resize() {
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = window.innerWidth * dpr;
      canvas.height = window.innerHeight * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }
    window.addEventListener("resize", resize);
    resize();

    const ctrl = { left: false, right: false, drift: false };
    const activeTouches = new Map();

    function syncTouches() {
      ctrl.left = false;
      ctrl.right = false;
      ctrl.drift = false;
      document.querySelectorAll(".m-btn").forEach((b) => b.classList.remove("pressed"));
      activeTouches.forEach(({ act, el }) => {
        el.classList.add("pressed");
        if (act === "left" || act === "right" || act === "drift") ctrl[act] = true;
      });
    }

    document.querySelectorAll(".m-btn").forEach((btn) => {
      const act = btn.dataset.act;
      btn.addEventListener(
        "touchstart",
        (e) => {
          e.preventDefault();
          for (const t of e.changedTouches) {
            activeTouches.set(t.identifier, { act, el: btn });
            if (act === "nitro" && phase === "racing") triggerNitro();
          }
          syncTouches();
        },
        { passive: false }
      );
      const endTouch = (e) => {
        e.preventDefault();
        for (const t of e.changedTouches) activeTouches.delete(t.identifier);
        syncTouches();
      };
      btn.addEventListener("touchend", endTouch, { passive: false });
      btn.addEventListener("touchcancel", endTouch, { passive: false });

      btn.addEventListener("mousedown", () => {
        if (act === "nitro" && phase === "racing") triggerNitro();
        else if (act in ctrl) {
          ctrl[act] = true;
          btn.classList.add("pressed");
        }
      });
      btn.addEventListener("mouseup", () => {
        if (act in ctrl) {
          ctrl[act] = false;
          btn.classList.remove("pressed");
        }
      });
    });

    window.addEventListener("keydown", (e) => {
      if (e.code === "ArrowLeft" || e.code === "KeyA") ctrl.left = true;
      if (e.code === "ArrowRight" || e.code === "KeyD") ctrl.right = true;
      if (e.code === "ShiftLeft" || e.code === "ShiftRight") ctrl.drift = true;
      if (e.code === "Space" && phase === "racing") triggerNitro();
    });
    window.addEventListener("keyup", (e) => {
      if (e.code === "ArrowLeft" || e.code === "KeyA") ctrl.left = false;
      if (e.code === "ArrowRight" || e.code === "KeyD") ctrl.right = false;
      if (e.code === "ShiftLeft" || e.code === "ShiftRight") ctrl.drift = false;
    });

    let peer = null;
    let isHost = false;
    let roomCode = "";
    let connections = [];
    let hostConn = null;
    let mode = "solo";
    let lobbyPlayers = [];
    let remoteStates = {};

    function genCode() {
      const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
      let s = "";
      for (let i = 0; i < 5; i++) s += chars[Math.floor(Math.random() * chars.length)];
      return s;
    }

    function renderWaitingRoom() {
      document.getElementById("displayRoomCode").textContent = roomCode;
      document.getElementById("waitingTrackLabel").textContent = `선택 트랙: ${TRACKS[selectedTrack].name}`;
      const list = document.getElementById("playerList");
      list.innerHTML = "";
      lobbyPlayers.forEach((p) => {
        const div = document.createElement("div");
        div.className = "player-item";
        div.innerHTML = `<span><i class="dot" style="background:${p.color}"></i>${p.nick}</span><span style="font-size:12px;color:#94a3b8;">${p.isHost ? "방장" : "참가자"}</span>`;
        list.appendChild(div);
      });
      document.getElementById("hostOptionsWrap").style.display = isHost ? "block" : "none";
      document.getElementById("hostStartBtn").style.display = isHost ? "block" : "none";
      document.getElementById("guestWaitText").style.display = isHost ? "none" : "block";
    }

    function broadcast(msg) {
      connections.forEach((c) => {
        if (c.open) c.send(msg);
      });
    }

    document.getElementById("createRoomBtn").onclick = () => {
      myNick = document.getElementById("nickInput").value.trim() || "방장";
      roomCode = genCode();
      isHost = true;
      mode = "online";
      document.getElementById("homeStatus").textContent = "방을 생성하는 중...";

      peer = new Peer("KART-" + roomCode);
      peer.on("open", () => {
        lobbyPlayers = [{ id: peer.id, nick: myNick, color: myColor, isHost: true }];
        document.getElementById("homeScreen").style.display = "none";
        document.getElementById("waitingScreen").style.display = "flex";
        renderWaitingRoom();
      });

      peer.on("connection", (conn) => {
        connections.push(conn);
        conn.on("data", (data) => {
          if (data.type === "join") {
            lobbyPlayers.push({ id: conn.peer, nick: data.nick, color: data.color, isHost: false });
            renderWaitingRoom();
            broadcast({ type: "lobby", players: lobbyPlayers, track: selectedTrack });
          } else if (data.type === "state") {
            remoteStates[conn.peer] = data.state;
            broadcast({ type: "state", id: conn.peer, state: data.state });
          }
        });
        conn.on("close", () => {
          lobbyPlayers = lobbyPlayers.filter((p) => p.id !== conn.peer);
          delete remoteStates[conn.peer];
          renderWaitingRoom();
          broadcast({ type: "lobby", players: lobbyPlayers, track: selectedTrack });
        });
      });

      peer.on("error", (err) => {
        document.getElementById("homeStatus").textContent = "연결 오류: " + err.type;
      });
    };

    document.getElementById("joinRoomBtn").onclick = () => {
      const code = document.getElementById("roomCodeInput").value.trim().toUpperCase();
      if (code.length < 4) {
        document.getElementById("homeStatus").textContent = "방 코드 5자리를 입력해 주세요.";
        return;
      }
      myNick = document.getElementById("nickInput").value.trim() || "친구";
      roomCode = code;
      isHost = false;
      mode = "online";
      document.getElementById("homeStatus").textContent = "방에 접속 중...";

      peer = new Peer();
      peer.on("open", () => {
        hostConn = peer.connect("KART-" + roomCode);
        hostConn.on("open", () => {
          hostConn.send({ type: "join", nick: myNick, color: myColor });
          document.getElementById("homeScreen").style.display = "none";
          document.getElementById("waitingScreen").style.display = "flex";
          renderWaitingRoom();
        });
        hostConn.on("data", (data) => {
          if (data.type === "lobby") {
            lobbyPlayers = data.players;
            if (data.track && TRACKS[data.track]) selectedTrack = data.track;
            renderWaitingRoom();
          } else if (data.type === "start") {
            totalLaps = data.laps;
            trackSeed = data.seed;
            if (data.track && TRACKS[data.track]) selectedTrack = data.track;
            beginCountdown();
          } else if (data.type === "state") {
            if (data.id !== peer.id) remoteStates[data.id] = data.state;
          }
        });
        hostConn.on("close", () => {
          alert("방장과의 연결이 종료되었습니다.");
          location.reload();
        });
      });
    };

    document.getElementById("copyLinkBtn").onclick = async () => {
      const shareUrl = `${window.location.origin}${window.location.pathname}?room=${roomCode}`;
      try {
        await navigator.clipboard.writeText(shareUrl);
        document.getElementById("waitStatus").textContent = "초대 링크가 복사되었어요! 친구에게 보내세요.";
      } catch {
        prompt("아래 링크를 복사해서 친구에게 보내세요:", shareUrl);
      }
    };

    document.getElementById("hostStartBtn").onclick = () => {
      totalLaps = parseInt(document.getElementById("lapSelect").value, 10);
      trackSeed = Math.floor(Math.random() * 99999);
      broadcast({ type: "start", laps: totalLaps, seed: trackSeed, track: selectedTrack });
      beginCountdown();
    };

    document.getElementById("soloPracticeBtn").onclick = () => {
      myNick = document.getElementById("nickInput").value.trim() || "라이더";
      mode = "solo";
      isHost = true;
      totalLaps = 2;
      trackSeed = 12345;
      document.getElementById("homeScreen").style.display = "none";
      beginCountdown();
    };

    document.getElementById("leaveRoomBtn").onclick = () => location.reload();
    document.getElementById("backHomeBtn").onclick = () => location.reload();
    document.getElementById("againBtn").onclick = () => {
      document.getElementById("resultScreen").style.display = "none";
      if (mode === "solo") beginCountdown();
      else document.getElementById("waitingScreen").style.display = "flex";
    };

    const LAP_LENGTH = 5200;
    let totalLaps = 2;
    let trackSeed = 12345;
    let phase = "idle";
    let raceTime = 0;
    let trackObjects = [];
    let me = null;
    let syncTimer = 0;

    function buildObjects(seed) {
      const objs = [];
      for (let dist = 480; dist < LAP_LENGTH - 320; dist += 300) {
        const hash = (dist * 17 + seed * 31) % 100;
        const lane = ((hash % 5) - 2) * 0.32;
        if (hash < 34) objs.push({ dist, lane, type: "boost" });
        else if (hash < 66) objs.push({ dist, lane, type: "item" });
        else objs.push({ dist, lane, type: "obstacle" });
      }
      return objs;
    }

    function triggerNitro() {
      if (me && me.nitro >= 100 && me.boosterTimer <= 0) {
        me.nitro = 0;
        me.boosterTimer = 1.4;
      }
    }

    function beginCountdown() {
      trackObjects = buildObjects(trackSeed);
      remoteStates = {};
      raceTime = 0;
      me = {
        nick: myNick,
        color: myColor,
        x: 0,
        speed: 0,
        lap: 1,
        distance: 0,
        totalDistance: 0,
        nitro: 0,
        boosterTimer: 0,
        shield: false,
        driftDir: 0,
        finishedTime: null
      };

      if (mode === "solo") {
        remoteStates["bot1"] = { nick: "다오봇", color: "#ef4444", x: 0.25, totalDistance: 0, finishedTime: null };
        remoteStates["bot2"] = { nick: "배찌봇", color: "#f59e0b", x: -0.25, totalDistance: 0, finishedTime: null };
      }

      document.getElementById("waitingScreen").style.display = "none";
      document.getElementById("resultScreen").style.display = "none";
      phase = "countdown";

      const cd = document.getElementById("countdown");
      cd.style.display = "flex";
      const seq = ["3", "2", "1", "GO!"];
      let idx = 0;
      cd.textContent = seq[0];

      const iv = setInterval(() => {
        idx++;
        if (idx < seq.length) {
          cd.textContent = seq[idx];
        } else {
          clearInterval(iv);
          cd.style.display = "none";
          phase = "racing";
        }
      }, 750);
    }

    function getCurve(dist) {
      const cfg = TRACKS[selectedTrack] || TRACKS.village;
      return Math.sin((dist / LAP_LENGTH) * Math.PI * 2 * cfg.curveFreq) * cfg.curveAmp;
    }

    function updateRace(dt) {
      raceTime += dt;
      const cfg = TRACKS[selectedTrack] || TRACKS.village;

      if (mode === "solo") {
        if (remoteStates["bot1"] && remoteStates["bot1"].finishedTime === null) {
          remoteStates["bot1"].totalDistance += cfg.botSpeed * dt;
          remoteStates["bot1"].x = Math.sin(raceTime * 1.5) * 0.45;
          if (remoteStates["bot1"].totalDistance >= LAP_LENGTH * totalLaps) remoteStates["bot1"].finishedTime = raceTime;
        }
        if (remoteStates["bot2"] && remoteStates["bot2"].finishedTime === null) {
          remoteStates["bot2"].totalDistance += (cfg.botSpeed - 22) * dt;
          remoteStates["bot2"].x = Math.cos(raceTime * 1.2) * 0.45;
          if (remoteStates["bot2"].totalDistance >= LAP_LENGTH * totalLaps) remoteStates["bot2"].finishedTime = raceTime;
        }
      }

      if (me.finishedTime !== null) {
        me.speed = Math.max(0, me.speed - 550 * dt);
        me.distance += me.speed * dt;
        me.totalDistance += me.speed * dt;
      } else {
        let steer = 0;
        if (ctrl.left) steer -= 1;
        if (ctrl.right) steer += 1;

        const accel = me.boosterTimer > 0 ? 1180 : 640;
        const maxSpd = me.boosterTimer > 0 ? 1080 : 770;
        me.speed = Math.min(maxSpd, me.speed + accel * dt);

        if (me.boosterTimer > 0) me.boosterTimer = Math.max(0, me.boosterTimer - dt);

        if (ctrl.drift && steer !== 0 && me.speed > 260) {
          me.driftDir = steer;
          me.x += steer * 1.5 * dt;
          me.nitro = Math.min(100, me.nitro + 36 * dt);
        } else {
          me.driftDir = 0;
          me.x += steer * 1.2 * dt;
        }

        me.x -= getCurve(me.distance) * (me.speed / 920) * 0.34 * dt;
        if (Math.abs(me.x) > 1.05) {
          me.x = Math.sign(me.x) * 1.05;
          me.speed = Math.max(280, me.speed - 420 * dt);
        }

        const prev = me.distance;
        me.distance += me.speed * dt;
        me.totalDistance += me.speed * dt;

        for (const obj of trackObjects) {
          const hit =
            (prev <= obj.dist && me.distance >= obj.dist) ||
            (me.distance >= LAP_LENGTH && obj.dist <= me.distance - LAP_LENGTH);
          if (hit && Math.abs(me.x - obj.lane) < 0.25) {
            if (obj.type === "boost") {
              me.boosterTimer = Math.max(me.boosterTimer, 0.9);
              me.nitro = Math.min(100, me.nitro + 22);
            } else if (obj.type === "item") {
              if (Math.random() < 0.6) me.nitro = Math.min(100, me.nitro + 48);
              else me.shield = true;
            } else {
              if (me.boosterTimer > 0) {
              } else if (me.shield) {
                me.shield = false;
              } else {
                me.speed = Math.max(220, me.speed * 0.58);
              }
            }
          }
        }

        if (me.distance >= LAP_LENGTH) {
          me.distance -= LAP_LENGTH;
          if (me.lap >= totalLaps) {
            me.finishedTime = raceTime;
          } else {
            me.lap += 1;
          }
        }
      }

      syncTimer += dt;
      if (mode === "online" && syncTimer >= 0.05) {
        syncTimer = 0;
        const payload = {
          nick: me.nick,
          color: me.color,
          x: me.x,
          totalDistance: me.totalDistance,
          finishedTime: me.finishedTime
        };
        if (isHost) broadcast({ type: "state", id: peer.id, state: payload });
        else if (hostConn && hostConn.open) hostConn.send({ type: "state", state: payload });
      }

      const allRiders = [me, ...Object.values(remoteStates)];
      if (allRiders.every((r) => r.finishedTime !== null)) {
        phase = "finished";
        allRiders.sort((a, b) => a.finishedTime - b.finishedTime);
        document.getElementById("resultTitle").textContent =
          allRiders[0].nick === me.nick ? "1위 우승!" : `${allRiders[0].nick} 우승!`;
        document.getElementById("resultSummary").innerHTML = allRiders
          .map((r, i) => `${i + 1}위 · <b>${r.nick}</b> : ${r.finishedTime.toFixed(2)}초`)
          .join("<br/>");
        document.getElementById("resultScreen").style.display = "flex";
      }
    }

    function draw() {
      const w = window.innerWidth;
      const h = window.innerHeight;
      const horizonY = h * 0.34;
      const cfg = TRACKS[selectedTrack] || TRACKS.village;

      const sky = ctx.createLinearGradient(0, 0, 0, horizonY);
      sky.addColorStop(0, cfg.skyTop);
      sky.addColorStop(1, cfg.skyBot);
      ctx.fillStyle = cfg.ground;
      ctx.fillRect(0, 0, w, h);
      ctx.fillStyle = sky;
      ctx.fillRect(0, 0, w, horizonY);

      if (!me) return;

      const segs = 50;
      for (let i = segs; i >= 1; i--) {
        const t1 = i / segs;
        const t2 = (i - 1) / segs;
        const y1 = horizonY + (h - horizonY) * Math.pow(t1, 1.55);
        const y2 = horizonY + (h - horizonY) * Math.pow(t2, 1.55);

        const rw1 = w * (0.16 + 0.8 * Math.pow(t1, 1.4));
        const rw2 = w * (0.16 + 0.8 * Math.pow(t2, 1.4));

        const d1 = me.distance + i * 24;
        const d2 = me.distance + (i - 1) * 24;
        const c1 = getCurve(d1) * 190 * (1 - t1) - me.x * rw1 * 0.42;
        const c2 = getCurve(d2) * 190 * (1 - t2) - me.x * rw2 * 0.42;

        // 도로
        ctx.fillStyle = cfg.road;
        ctx.beginPath();
        ctx.moveTo(w * 0.5 + c1 - rw1 * 0.5, y1);
        ctx.lineTo(w * 0.5 + c1 + rw1 * 0.5, y1);
        ctx.lineTo(w * 0.5 + c2 + rw2 * 0.5, y2);
        ctx.lineTo(w * 0.5 + c2 - rw2 * 0.5, y2);
        ctx.closePath();
        ctx.fill();

        // 카트라이더풍 좌우 연석(커브 스트라이프)
        const stripeColor = Math.floor(d1 / 140) % 2 === 0 ? cfg.curbA : cfg.curbB;
        const curbW1 = rw1 * 0.06;
        const curbW2 = rw2 * 0.06;
        ctx.fillStyle = stripeColor;
        ctx.beginPath();
        ctx.moveTo(w * 0.5 + c1 - rw1 * 0.5 - curbW1, y1);
        ctx.lineTo(w * 0.5 + c1 - rw1 * 0.5, y1);
        ctx.lineTo(w * 0.5 + c2 - rw2 * 0.5, y2);
        ctx.lineTo(w * 0.5 + c2 - rw2 * 0.5 - curbW2, y2);
        ctx.closePath();
        ctx.fill();

        ctx.beginPath();
        ctx.moveTo(w * 0.5 + c1 + rw1 * 0.5, y1);
        ctx.lineTo(w * 0.5 + c1 + rw1 * 0.5 + curbW1, y1);
        ctx.lineTo(w * 0.5 + c2 + rw2 * 0.5 + curbW2, y2);
        ctx.lineTo(w * 0.5 + c2 + rw2 * 0.5, y2);
        ctx.closePath();
        ctx.fill();

        // 중앙선
        if (Math.floor(d1 / 120) % 2 === 0) {
          ctx.strokeStyle = "#facc15";
          ctx.lineWidth = Math.max(2, 6 * t1);
          ctx.beginPath();
          ctx.moveTo(w * 0.5 + c1, y1);
          ctx.lineTo(w * 0.5 + c2, y2);
          ctx.stroke();
        }

        // 도로변 기둥/조명 오브젝트
        if (i % 7 === 0 && i > 6) {
          const ph = Math.max(12, 75 * t1);
          const pw = Math.max(4, 12 * t1);
          ctx.fillStyle = cfg.pillar;
          ctx.fillRect(w * 0.5 + c1 - rw1 * 0.58 - pw, y1 - ph, pw, ph);
          ctx.fillRect(w * 0.5 + c1 + rw1 * 0.58, y1 - ph, pw, ph);
        }
      }

      for (const obj of trackObjects) {
        let rel = obj.dist - me.distance;
        if (rel < -100) rel += LAP_LENGTH;
        if (rel > 40 && rel < 1100) {
          const depth = 1 - rel / 1100;
          const sy = horizonY + (h - horizonY) * Math.pow(depth, 1.55);
          const rw = w * (0.16 + 0.8 * Math.pow(depth, 1.4));
          const shift = getCurve(obj.dist) * 190 * (1 - depth) - me.x * rw * 0.42;
          const sx = w * 0.5 + shift + obj.lane * (rw * 0.42);
          const sz = Math.max(12, 48 * depth);

          if (obj.type === "boost") {
            ctx.fillStyle = "#22d3ee";
            ctx.fillRect(sx - sz * 0.65, sy - sz * 0.25, sz * 1.3, sz * 0.5);
          } else if (obj.type === "item") {
            ctx.fillStyle = "#fde047";
            ctx.fillRect(sx - sz * 0.42, sy - sz * 0.85, sz * 0.84, sz * 0.84);
            ctx.fillStyle = "#0f172a";
            ctx.font = `bold ${Math.max(11, Math.floor(sz * 0.55))}px sans-serif`;
            ctx.textAlign = "center";
            ctx.fillText("?", sx, sy - sz * 0.22);
          } else {
            ctx.fillStyle = "#f97316";
            ctx.fillRect(sx - sz * 0.58, sy - sz * 0.48, sz * 1.16, sz * 0.48);
          }
        }
      }

      Object.values(remoteStates).forEach((op) => {
        const diff = op.totalDistance - me.totalDistance;
        if (diff > 15 && diff < 1100) {
          const depth = 1 - diff / 1100;
          const oy = horizonY + (h - horizonY) * Math.pow(depth, 1.55);
          const rw = w * (0.16 + 0.8 * Math.pow(depth, 1.4));
          const ox = w * 0.5 - me.x * rw * 0.42 + op.x * (rw * 0.42);
          const ow = Math.max(26, 94 * depth);
          const oh = Math.max(15, 52 * depth);

          ctx.fillStyle = op.color;
          ctx.beginPath();
          ctx.roundRect(ox - ow * 0.5, oy - oh, ow, oh, 8);
          ctx.fill();

          ctx.fillStyle = "#ffffff";
          ctx.font = `bold ${Math.max(11, Math.floor(16 * depth))}px sans-serif`;
          ctx.textAlign = "center";
          ctx.fillText(op.nick, ox, oy - oh - 6);
        }
      });

      const kx = w * 0.5 + me.driftDir * 16;
      const ky = h * 0.72;
      if (me.boosterTimer > 0) {
        ctx.fillStyle = "#38bdf8";
        ctx.beginPath();
        ctx.moveTo(kx - 20, ky + 8);
        ctx.lineTo(kx, ky + 40 + Math.random() * 16);
        ctx.lineTo(kx + 20, ky + 8);
        ctx.closePath();
        ctx.fill();
      }

      ctx.fillStyle = me.color;
      ctx.beginPath();
      ctx.roundRect(kx - 42, ky - 23, 84, 46, 12);
      ctx.fill();

      ctx.fillStyle = "#0f172a";
      ctx.fillRect(kx - 16, ky - 11, 32, 16);

      if (me.shield) {
        ctx.strokeStyle = "#67e8f9";
        ctx.lineWidth = 3.5;
        ctx.beginPath();
        ctx.arc(kx, ky, 58, 0, Math.PI * 2);
        ctx.stroke();
      }

      const all = [me, ...Object.values(remoteStates)].sort((a, b) => b.totalDistance - a.totalDistance);
      const rank = all.findIndex((r) => r === me) + 1;
      document.getElementById("hudRank").textContent = `${rank}위 · ${Math.min(me.lap, totalLaps)}/${totalLaps}랩`;
      document.getElementById("hudSpeed").textContent = `${Math.round(me.speed * 0.24)} km/h`;

      const pct = Math.floor(me.nitro);
      document.getElementById("nitroFill").style.width = `${pct}%`;
      document.getElementById("nitroPctText").textContent = me.nitro >= 100 ? "READY!" : `${pct}%`;
      const nb = document.getElementById("nitroBtn");
      if (me.nitro >= 100) nb.classList.add("ready");
      else nb.classList.remove("ready");
    }

    let last = 0;
    function loop(ts) {
      const dt = Math.min(0.05, (ts - (last || ts)) / 1000);
      last = ts;
      if (phase === "racing") updateRace(dt);
      draw();
      requestAnimationFrame(loop);
    }
    requestAnimationFrame(loop);
  </script>
</body>
</html>