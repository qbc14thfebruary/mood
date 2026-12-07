<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>OmniChat — AI Copilot Demo</title>
<style>
  :root {
    --bg: #f8fafc; --panel: #ffffff; --border: #e2e8f0;
    --text: #0f172a; --muted: #64748b; --accent: #6366f1; --danger: #ef4444;
  }
  html.dark {
    --bg: #020617; --panel: #0f172a; --border: #1e293b;
    --text: #f1f5f9; --muted: #94a3b8; --accent: #818cf8;
  }
  * { box-sizing: border-box; scrollbar-width: thin; }
  html, body, #root { height: 100%; margin: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    background: var(--bg); color: var(--text); font-size: 14px;
  }
  ::-webkit-scrollbar { width: 6px; height: 6px; }
  ::-webkit-scrollbar-thumb { background: rgba(100,116,139,.4); border-radius: 3px; }
  #root { display: flex; flex-direction: column; overflow: hidden; }
  button { font: inherit; cursor: pointer; border: none; background: none; color: inherit; }
  input, textarea { font: inherit; color: inherit; }
  .app { display: flex; flex-direction: column; height: 100vh; width: 100vw; overflow: hidden; }
  .topbar {
    height: 56px; flex-shrink: 0; display: flex; align-items: center; gap: 12px;
    padding: 0 16px; border-bottom: 1px solid var(--border); background: var(--panel);
  }
  .logo { display: flex; align-items: center; gap: 8px; font-weight: 700; }
  .logo-mark { width: 28px; height: 28px; border-radius: 8px;
    background: linear-gradient(135deg, #6366f1, #d946ef); }
  .ticker { flex: 1; min-width: 0; overflow: hidden; white-space: nowrap;
    cursor: pointer; color: var(--muted); height: 32px; line-height: 32px; }
  .ticker:hover { color: var(--text); }
  .badge { font-size: 11px; padding: 3px 8px; border-radius: 999px; }
  .badge.online { background: #d1fae5; color: #047857; }
  .icon-btn { width: 32px; height: 32px; display: grid; place-items: center;
    border-radius: 6px; }
  .icon-btn:hover { background: rgba(100,116,139,.15); }
  .main { flex: 1; min-height: 0; display: flex; }
  .sidebar {
    position: relative; flex-shrink: 0; display: flex; flex-direction: column;
    background: var(--panel); border-right: 1px solid var(--border);
    transition: width .05s linear;
  }
  .sidebar nav { flex: 1; overflow-y: auto; padding: 8px 4px; }
  .platform-btn {
    width: 100%; display: flex; align-items: center; gap: 8px;
    padding: 8px 10px; border-radius: 6px; color: var(--text);
    position: relative; text-align: left; transition: background .15s;
  }
  .platform-btn:hover { background: rgba(100,116,139,.12); }
  .platform-btn.active { background: rgba(99,102,241,.12); color: var(--accent); font-weight: 500; }
  .platform-icon { width: 24px; height: 24px; display: grid; place-items: center;
    font-size: 16px; flex-shrink: 0; }
  .platform-name { flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .unread-badge { min-width: 18px; height: 18px; padding: 0 5px; border-radius: 999px;
    background: var(--danger); color: #fff; font-size: 10px; font-weight: 700;
    display: grid; place-items: center; margin-left: auto; }
  .sidebar.collapsed .unread-badge { position: absolute; top: 4px; right: 4px; margin: 0; }
  .user-box { border-top: 1px solid var(--border); padding: 10px; display: flex;
    align-items: center; gap: 8px; }
  .avatar { width: 32px; height: 32px; border-radius: 50%; background: #cbd5e1; flex-shrink: 0; object-fit: cover; }
  .avatar-sm { width: 40px; height: 40px; border-radius: 50%; object-fit: cover; flex-shrink: 0; }
  .avatar-lg { width: 80px; height: 80px; border-radius: 50%; object-fit: cover; }
  .resizer { position: absolute; top: 0; right: 0; height: 100%; width: 4px;
    cursor: col-resize; }
  .resizer:hover { background: rgba(99,102,241,.4); }
  .grid3 {
    flex: 1; min-width: 0; display: grid;
    grid-template-columns: 320px minmax(0, 1fr) 360px;
    gap: 1px; background: var(--border);
  }
  .col { background: var(--panel); min-height: 0; overflow: hidden;
    display: flex; flex-direction: column; }
  .chatlist-top { padding: 12px; border-bottom: 1px solid var(--border); flex-shrink: 0; }
  .search {
    width: 100%; height: 36px; padding: 0 12px; border-radius: 6px;
    border: 1px solid var(--border); background: transparent;
    outline: none; font-size: 13px;
  }
  .search:focus { border-color: var(--accent); }
  .filters { display: flex; gap: 4px; margin-top: 8px; }
  .filter-btn { padding: 5px 12px; border-radius: 999px; font-size: 12px;
    background: rgba(100,116,139,.12); }
  .filter-btn.active { background: var(--accent); color: #fff; }
  .conv-list { flex: 1; overflow-y: auto; }
  .conv-item {
    width: 100%; display: flex; align-items: flex-start; gap: 8px;
    padding: 12px; text-align: left; border-bottom: 1px solid var(--border);
    transition: background .15s;
  }
  .conv-item:hover { background: rgba(100,116,139,.06); }
  .conv-item.active { background: rgba(99,102,241,.08); }
  .conv-meta { flex: 1; min-width: 0; }
  .conv-row { display: flex; justify-content: space-between; gap: 8px; align-items: center; }
  .conv-name { font-size: 13px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .conv-name.unread { font-weight: 600; }
  .conv-time { font-size: 10px; color: var(--muted); flex-shrink: 0; }
  .conv-last { font-size: 12px; color: var(--muted); overflow: hidden;
    text-overflow: ellipsis; white-space: nowrap; margin-top: 2px; }
  .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--danger);
    flex-shrink: 0; margin-top: 6px; }
  .chat-header {
    height: 56px; flex-shrink: 0; display: flex; align-items: center; gap: 12px;
    padding: 0 16px; border-bottom: 1px solid var(--border);
  }
  .chat-header-info { min-width: 0; flex: 1; }
  .chat-header-name { font-weight: 600; font-size: 14px; overflow: hidden;
    text-overflow: ellipsis; white-space: nowrap; }
  .chat-header-sub { font-size: 12px; color: var(--muted); }
  .platform-tag { font-size: 11px; padding: 3px 8px; border-radius: 999px;
    color: #fff; }
  .msg-scroll { flex: 1; min-height: 0; overflow-y: auto;
    overflow-anchor: auto; padding: 12px 16px; }
  .msg-row { display: flex; margin-bottom: 8px; }
  .msg-row.mine { justify-content: flex-end; }
  .msg-wrap { max-width: 75%; position: relative; }
  .msg-quote { font-size: 10px; padding: 4px 8px; background: rgba(100,116,139,.15);
    border-left: 2px solid var(--accent); border-radius: 6px 6px 0 0;
    overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .msg-bubble {
    padding: 8px 12px; border-radius: 14px; font-size: 14px;
    white-space: pre-wrap; word-break: break-word; line-height: 1.4;
  }
  .msg-bubble.mine { background: var(--accent); color: #fff; border-bottom-right-radius: 4px; }
  .msg-bubble.other { background: rgba(100,116,139,.12); border-bottom-left-radius: 4px; }
  .msg-actions { position: absolute; top: 0; display: flex; gap: 4px; }
  .msg-actions.left { left: 100%; margin-left: 8px; }
  .msg-actions.right { right: 100%; margin-right: 8px; }
  .msg-action {
    font-size: 12px; padding: 4px 8px; border-radius: 6px;
    background: var(--panel); border: 1px solid var(--border);
  }
  .msg-action.primary { background: var(--accent); color: #fff; border-color: var(--accent); }
  .composer { border-top: 1px solid var(--border); padding: 12px; flex-shrink: 0; }
  .composer-quote { display: flex; align-items: flex-start; gap: 8px;
    background: rgba(100,116,139,.12); padding: 8px; border-radius: 6px;
    font-size: 12px; margin-bottom: 8px; }
  .composer-quote-text { flex: 1; min-width: 0; overflow: hidden;
    text-overflow: ellipsis; white-space: nowrap; }
  .composer-row { display: flex; align-items: flex-end; gap: 8px; }
  .composer textarea {
    flex: 1; min-height: 36px; max-height: 160px; padding: 8px 12px;
    border-radius: 6px; border: 1px solid var(--border);
    background: transparent; resize: none; outline: none; font-size: 14px;
  }
  .composer textarea:focus { border-color: var(--accent); }
  .btn { height: 36px; padding: 0 16px; border-radius: 6px; font-size: 13px;
    font-weight: 500; background: var(--accent); color: #fff; }
  .btn:hover { opacity: .9; }
  .btn-ghost { width: 36px; height: 36px; border-radius: 6px; display: grid;
    place-items: center; }
  .btn-ghost:hover { background: rgba(100,116,139,.15); }
  .inspector-tabs { height: 48px; flex-shrink: 0; display: flex;
    border-bottom: 1px solid var(--border); }
  .inspector-tab { flex: 1; font-size: 14px; color: var(--muted);
    border-bottom: 2px solid transparent; }
  .inspector-tab.active { color: var(--accent); border-bottom-color: var(--accent);
    font-weight: 500; }
  .info-panel { flex: 1; overflow-y: auto; padding: 16px; }
  .info-center { text-align: center; }
  .info-name { font-weight: 600; margin-top: 8px; }
  .info-id { font-size: 12px; color: var(--muted); }
  .info-row { display: flex; justify-content: space-between;
    font-size: 13px; padding: 4px 0; }
  .info-label { color: var(--muted); }
  .ai-panel { flex: 1; display: flex; flex-direction: column; min-height: 0; }
  .ai-actions { padding: 8px; display: flex; flex-wrap: wrap; gap: 4px;
    border-bottom: 1px solid var(--border); flex-shrink: 0; }
  .ai-action-btn { font-size: 12px; padding: 4px 10px; border-radius: 6px;
    background: rgba(100,116,139,.12); }
  .ai-scroll { flex: 1; min-height: 0; overflow-y: auto;
    overflow-anchor: auto; padding: 12px; font-size: 14px; }
  .ai-empty { text-align: center; color: var(--muted); font-size: 12px;
    padding: 32px 16px; }
  .ai-msg { padding: 8px; border-radius: 6px; margin-bottom: 8px;
    white-space: pre-wrap; word-break: break-word; font-size: 13px; line-height: 1.45; }
  .ai-msg.user { background: rgba(99,102,241,.1); }
  .ai-msg.assistant { background: rgba(100,116,139,.12); }
  .ai-role { font-size: 11px; color: var(--muted); margin-bottom: 4px; }
  .ai-insert-btn { margin-top: 8px; font-size: 11px; padding: 4px 10px;
    border-radius: 6px; background: var(--accent); color: #fff; }
  .ai-input-row { display: flex; gap: 8px; padding: 8px;
    border-top: 1px solid var(--border); flex-shrink: 0; }
  .ai-input { flex: 1; height: 32px; padding: 0 10px; border-radius: 6px;
    border: 1px solid var(--border); background: transparent; outline: none;
    font-size: 13px; }
  .footer { height: 32px; flex-shrink: 0; display: flex; align-items: center;
    justify-content: space-between; padding: 0 16px; font-size: 12px;
    color: var(--muted); border-top: 1px solid var(--border);
    background: var(--panel); }
  .upgrade-btn { padding: 3px 10px; border-radius: 6px; font-size: 11px;
    background: linear-gradient(135deg, #6366f1, #d946ef); color: #fff; }
  .loading { display: grid; place-items: center; height: 100vh; font-size: 14px;
    color: var(--muted); }
  .blink { display: inline-block; width: 8px; height: 16px;
    background: var(--muted); animation: blink 1s infinite; vertical-align: middle; }
  @keyframes blink { 0%,50%{opacity:1} 51%,100%{opacity:0} }
</style>
</head>
<body>
<div id="root"><div class="loading">Đang tải OmniChat…</div></div>

<script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>

<script>
(function () {
  'use strict';

  if (!window.React || !window.ReactDOM) {
    document.getElementById('root').innerHTML =
      '<div class="loading">❌ Không load được React từ CDN.<br>Kiểm tra kết nối mạng hoặc dùng Cách 2 (xem hướng dẫn).</div>';
    return;
  }

  var h = React.createElement;
  var useState = React.useState;
  var useEffect = React.useEffect;
  var useRef = React.useRef;
  var useMemo = React.useMemo;
  var useCallback = React.useCallback;
  var Fragment = React.Fragment;

  /* ============ DATA ============ */
  var PLATFORMS = [
    { id: 'zalo',     name: 'Zalo',     icon: '💬', color: '#3b82f6' },
    { id: 'facebook', name: 'Facebook', icon: '📘', color: '#6366f1' },
    { id: 'telegram', name: 'Telegram', icon: '✈️', color: '#0ea5e9' },
    { id: 'whatsapp', name: 'WhatsApp', icon: '🟢', color: '#10b981' }
  ];

  var seedConvs = {
    zalo: [
      { id: 'z1', platform: 'zalo', contactName: 'Nguyễn Văn A', contactAvatar: 'https://i.pravatar.cc/80?u=z1', lastMessage: 'Cho mình hỏi giá sản phẩm', unread: 2, updatedAt: Date.now() - 60000, presence: 'online' },
      { id: 'z2', platform: 'zalo', contactName: 'Trần Thị B',   contactAvatar: 'https://i.pravatar.cc/80?u=z2', lastMessage: 'Cảm ơn shop nhé!',        unread: 0, updatedAt: Date.now() - 3600000, presence: 'offline' },
      { id: 'z3', platform: 'zalo', contactName: 'Lê Văn C',     contactAvatar: 'https://i.pravatar.cc/80?u=z3', lastMessage: 'Giao hàng khi nào vậy?',   unread: 1, updatedAt: Date.now() - 7200000, presence: 'online' }
    ],
    facebook: [
      { id: 'f1', platform: 'facebook', contactName: 'Phạm D',   contactAvatar: 'https://i.pravatar.cc/80?u=f1', lastMessage: 'Còn hàng không ạ?',       unread: 3, updatedAt: Date.now() - 120000, presence: 'online' },
      { id: 'f2', platform: 'facebook', contactName: 'Hoàng E',  contactAvatar: 'https://i.pravatar.cc/80?u=f2', lastMessage: 'Ok shop',                  unread: 0, updatedAt: Date.now() - 5400000, presence: 'offline' }
    ],
    telegram: [
      { id: 't1', platform: 'telegram', contactName: 'Vũ F',     contactAvatar: 'https://i.pravatar.cc/80?u=t1', lastMessage: 'Ship về Hà Nội bao lâu?', unread: 1, updatedAt: Date.now() - 300000, presence: 'online' }
    ],
    whatsapp: [
      { id: 'w1', platform: 'whatsapp', contactName: 'Đỗ G',     contactAvatar: 'https://i.pravatar.cc/80?u=w1', lastMessage: 'Thanks!',                  unread: 0, updatedAt: Date.now() - 900000, presence: 'offline' }
    ]
  };

  var seedMsgs = {
    z1: [
      { id: 'm1', senderId: 'z1', type: 'text', text: 'Chào shop, mình muốn hỏi về sản phẩm X', createdAt: Date.now() - 300000 },
      { id: 'm2', senderId: 'me', type: 'text', text: 'Dạ vâng, sản phẩm X hiện có sẵn ạ', createdAt: Date.now() - 280000 },
      { id: 'm3', senderId: 'z1', type: 'text', text: 'Cho mình hỏi giá sản phẩm', createdAt: Date.now() - 60000 }
    ],
    z2: [{ id: 'm1', senderId: 'z2', type: 'text', text: 'Cảm ơn shop nhé!', createdAt: Date.now() - 3600000 }],
    z3: [{ id: 'm1', senderId: 'z3', type: 'text', text: 'Giao hàng khi nào vậy?', createdAt: Date.now() - 7200000 }],
    f1: [{ id: 'm1', senderId: 'f1', type: 'text', text: 'Còn hàng không ạ?', createdAt: Date.now() - 120000 }],
    f2: [{ id: 'm1', senderId: 'f2', type: 'text', text: 'Ok shop', createdAt: Date.now() - 5400000 }],
    t1: [{ id: 'm1', senderId: 't1', type: 'text', text: 'Ship về Hà Nội bao lâu?', createdAt: Date.now() - 300000 }],
    w1: [{ id: 'm1', senderId: 'w1', type: 'text', text: 'Thanks!', createdAt: Date.now() - 900000 }]
  };

  function fakeAI(prompt) {
    var p = prompt.toLowerCase();
    if (p.indexOf('tóm tắt') >= 0) {
      return '📋 Tóm tắt hội thoại:\n• Khách đang quan tâm đến sản phẩm X.\n• Khách hỏi về giá và thời gian giao hàng.\n• Shop đã xác nhận còn hàng và sẵn sàng tư vấn.\n\n👉 Hành động đề xuất: Gửi báo giá chi tiết + thời gian ship dự kiến để chốt đơn.';
    }
    if (p.indexOf('gợi ý') >= 0 || p.indexOf('trả lời') >= 0) {
      return '💡 Gợi ý trả lời:\n1. "Dạ sản phẩm X hiện đang có giá ưu đãi 599.000đ ạ, shop miễn phí ship cho đơn từ 500k. Anh/chị có muốn em giữ hàng không ạ?"\n2. "Dạ em gửi anh/chị bảng giá chi tiết ạ. Nếu đặt hôm nay, hàng sẽ đến trong 2-3 ngày làm việc ạ."';
    }
    return '🤖 Mình đã phân tích ngữ cảnh. Bạn có thể hỏi mình:\n• "Tóm tắt hội thoại"\n• "Gợi ý trả lời phù hợp"\n• Hoặc gửi câu hỏi bất kỳ về khách hàng này.';
  }

  function relTime(ts) {
    var d = Math.floor((Date.now() - ts) / 1000);
    if (d < 60) return d + 's';
    if (d < 3600) return Math.floor(d / 60) + 'm';
    if (d < 86400) return Math.floor(d / 3600) + 'h';
    return Math.floor(d / 86400) + 'd';
  }

  /* ============ APP ============ */
  function App() {
    var themeState = useState('light'); var theme = themeState[0]; var setTheme = themeState[1];
    var soundState = useState(true); var soundOn = soundState[0]; var setSoundOn = soundState[1];
    var activePlatformState = useState('zalo'); var activePlatform = activePlatformState[0]; var setActivePlatform = activePlatformState[1];
    var convsState = useState(seedConvs); var convs = convsState[0]; var setConvs = convsState[1];
    var activeConvState = useState({ zalo: 'z1', facebook: 'f1', telegram: 't1', whatsapp: 'w1' });
    var activeConvMap = activeConvState[0]; var setActiveConvMap = activeConvState[1];
    var msgsState = useState(seedMsgs); var msgs = msgsState[0]; var setMsgs = msgsState[1];
    var tickerState = useState([
      { platform: 'facebook', conversationId: 'f1', contactName: 'Phạm D' },
      { platform: 'zalo',     conversationId: 'z1', contactName: 'Nguyễn Văn A' },
      { platform: 'telegram', conversationId: 't1', contactName: 'Vũ F' }
    ]);
    var ticker = tickerState[0]; var setTicker = tickerState[1];
    var aiThreadsState = useState({}); var aiThreads = aiThreadsState[0]; var setAIThreads = aiThreadsState[1];
    var insertBufState = useState({}); var insertBuf = insertBufState[0]; var setInsertBuf = insertBufState[1];
    var tabState = useState('info'); var tab = tabState[0]; var setTab = tabState[1];
    var sidebarState = useState(220); var sidebarWidth = sidebarState[0]; var setSidebarWidth = sidebarState[1];

    useEffect(function () {
      document.documentElement.classList.toggle('dark', theme === 'dark');
    }, [theme]);

    var openConversation = useCallback(function (platform, convId) {
      setActivePlatform(platform);
      setActiveConvMap(function (s) { var n = Object.assign({}, s); n[platform] = convId; return n; });
      setConvs(function (s) {
        var n = Object.assign({}, s);
        n[platform] = s[platform].map(function (c) { return c.id === convId ? Object.assign({}, c, { unread: 0 }) : c; });
        return n;
      });
      setTicker(function (t) { return t.filter(function (x) { return x.conversationId !== convId; }); });
    }, []);

    var unreadByPlatform = useMemo(function () {
      var r = {};
      PLATFORMS.forEach(function (p) {
        r[p.id] = (convs[p.id] || []).reduce(function (a, c) { return a + c.unread; }, 0);
      });
      return r;
    }, [convs]);

    var totalUnread = useMemo(function () {
      return Object.keys(unreadByPlatform).reduce(function (a, k) { return a + unreadByPlatform[k]; }, 0);
    }, [unreadByPlatform]);

    var activeConvId = activeConvMap[activePlatform];
    var activeConv = (convs[activePlatform] || []).filter(function (c) { return c.id === activeConvId; })[0];

    var sendMessage = useCallback(function (convId, text, quote) {
      var msg = { id: 'm' + Date.now(), senderId: 'me', type: 'text', text: text, quote: quote, createdAt: Date.now() };
      setMsgs(function (s) {
        var n = Object.assign({}, s);
        n[convId] = (s[convId] || []).concat([msg]);
        return n;
      });
      setConvs(function (s) {
        var n = Object.assign({}, s);
        n[activePlatform] = s[activePlatform].map(function (c) {
          return c.id === convId ? Object.assign({}, c, { lastMessage: text, updatedAt: Date.now() }) : c;
        });
        return n;
      });
    }, [activePlatform]);

    var sendAI = useCallback(function (convId, prompt) {
      var userMsg = { id: 'u' + Date.now(), role: 'user', content: prompt };
      setAIThreads(function (s) {
        var t = s[convId] || { messages: [], streaming: false };
        var n = Object.assign({}, s);
        n[convId] = { messages: t.messages.concat([userMsg]), streaming: true };
        return n;
      });

      var assistantId = 'a' + Date.now();
      setAIThreads(function (s) {
        var n = Object.assign({}, s);
        n[convId] = Object.assign({}, s[convId], {
          messages: s[convId].messages.concat([{ id: assistantId, role: 'assistant', content: '' }])
        });
        return n;
      });

      var full = fakeAI(prompt);
      var i = 0;
      var timer = setInterval(function () {
        i = Math.min(full.length, i + 3);
        var acc = full.slice(0, i);
        setAIThreads(function (s) {
          var n = Object.assign({}, s);
          n[convId] = Object.assign({}, s[convId], {
            messages: s[convId].messages.map(function (m) {
              return m.id === assistantId ? Object.assign({}, m, { content: acc }) : m;
            })
          });
          return n;
        });
        if (i >= full.length) {
          clearInterval(timer);
          setAIThreads(function (s) {
            var n = Object.assign({}, s);
            n[convId] = Object.assign({}, s[convId], { streaming: false });
            return n;
          });
        }
      }, 30);
    }, []);

    var quickSuggest = useCallback(function (convId, kind) {
      var conv = (convs[activePlatform] || []).filter(function (c) { return c.id === convId; })[0];
      var list = msgs[convId] || [];
      var last = list[list.length - 1];
      var lastText = last ? last.text : '';
      var prompt = kind === 'summary'
        ? 'Tóm tắt hội thoại với ' + (conv ? conv.contactName : '') + ':\n' + list.map(function (m) { return (m.senderId === 'me' ? 'Shop: ' : 'KH: ') + (m.text || ''); }).join('\n')
        : 'Gợi ý trả lời cho: "' + lastText + '"';
      sendAI(convId, prompt);
      setTab('ai');
    }, [activePlatform, convs, msgs, sendAI]);

    return h('div', { className: 'app' },
      h(TopBar, {
        theme: theme, setTheme: setTheme, soundOn: soundOn, setSoundOn: setSoundOn,
        ticker: ticker, openConversation: openConversation
      }),
      h('div', { className: 'main' },
        h(LeftSidebar, {
          width: sidebarWidth, onResize: setSidebarWidth,
          activePlatform: activePlatform, setActivePlatform: setActivePlatform,
          unreadByPlatform: unreadByPlatform
        }),
        h('div', { className: 'grid3' },
          h('div', { className: 'col' },
            h(ChatList, {
              activePlatform: activePlatform,
              convs: convs[activePlatform] || [],
              activeConvId: activeConvId,
              openConversation: openConversation
            })
          ),
          h('div', { className: 'col' },
            activeConv
              ? h(ChatWindow, {
                  conv: activeConv, convId: activeConvId,
                  msgs: msgs[activeConvId] || [],
                  sendMessage: sendMessage, sendAI: sendAI, setTab: setTab
                })
              : h('div', { style: { display: 'grid', placeItems: 'center', height: '100%', color: 'var(--muted)', fontSize: 13 } }, 'Chọn một hội thoại')
          ),
          h('div', { className: 'col' },
            h(RightPanel, {
              tab: tab, setTab: setTab,
              conv: activeConv, convId: activeConvId,
              msgs: msgs[activeConvId] || [],
              thread: aiThreads[activeConvId],
              sendAI: sendAI, quickSuggest: quickSuggest,
              insertBuf: insertBuf, setInsertBuf: setInsertBuf
            })
          )
        )
      ),
      h(Footer, { totalUnread: totalUnread })
    );
  }

  /* ============ TOPBAR ============ */
  function TopBar(props) {
    var idxState = useState(0); var idx = idxState[0]; var setIdx = idxState[1];
    var pausedState = useState(false); var paused = pausedState[0]; var setPaused = pausedState[1];

    useEffect(function () {
      if (paused || props.ticker.length <= 1) return;
      var t = setInterval(function () { setIdx(function (i) { return (i + 1) % props.ticker.length; }); }, 3500);
      return function () { clearInterval(t); };
    }, [paused, props.ticker.length]);

    useEffect(function () {
      if (idx >= props.ticker.length) setIdx(0);
    }, [props.ticker.length, idx]);

    var item = props.ticker[idx];
    var label = item ? (PLATFORMS.filter(function (p) { return p.id === item.platform; })[0] || {}).name || item.platform : '';

    return h('header', { className: 'topbar' },
      h('div', { className: 'logo' },
        h('div', { className: 'logo-mark' }),
        h('span', null, 'OmniChat')
      ),
      h('div', {
        className: 'ticker',
        onMouseEnter: function () { setPaused(true); },
        onMouseLeave: function () { setPaused(false); },
        onClick: function () { if (item) props.openConversation(item.platform, item.conversationId); },
        title: 'Click để mở hội thoại'
      },
        item
          ? h('span', null,
              h('b', { style: { color: 'var(--accent)' } }, label),
              ' + ',
              h('span', null, item.contactName),
              h('span', { style: { color: 'var(--muted)', marginLeft: 4 } }, 'tin nhắn mới')
            )
          : h('span', { style: { color: 'var(--muted)', fontSize: 12 } }, 'Không có tin nhắn mới')
      ),
      h('span', { className: 'badge online' }, '● Online'),
      h('button', {
        className: 'icon-btn',
        onClick: function () { props.setSoundOn(!props.soundOn); },
        title: 'Âm thanh'
      }, props.soundOn ? '🔔' : '🔇'),
      h('button', {
        className: 'icon-btn',
        onClick: function () { props.setTheme(props.theme === 'dark' ? 'light' : 'dark'); },
        title: 'Theme'
      }, props.theme === 'dark' ? '☀️' : '🌙')
    );
  }

  /* ============ SIDEBAR ============ */
  function LeftSidebar(props) {
    var collapsed = props.width < 120;
    var draggingRef = useRef(false);

    function onMouseDown(e) {
      draggingRef.current = true;
      var startX = e.clientX;
      var startW = props.width;
      function onMove(ev) {
        if (!draggingRef.current) return;
        var w = Math.min(260, Math.max(68, startW + ev.clientX - startX));
        props.onResize(w);
      }
      function onUp() {
        draggingRef.current = false;
        window.removeEventListener('mousemove', onMove);
        window.removeEventListener('mouseup', onUp);
      }
      window.addEventListener('mousemove', onMove);
      window.addEventListener('mouseup', onUp);
    }

    return h('aside', {
      className: 'sidebar' + (collapsed ? ' collapsed' : ''),
      style: { width: props.width }
    },
      h('nav', null,
        PLATFORMS.map(function (p) {
          var active = props.activePlatform === p.id;
          var unread = props.unreadByPlatform[p.id] || 0;
          return h('button', {
            key: p.id,
            className: 'platform-btn' + (active ? ' active' : ''),
            onClick: function () { props.setActivePlatform(p.id); },
            title: collapsed ? p.name : undefined
          },
            h('span', { className: 'platform-icon' }, p.icon),
            !collapsed ? h('span', { className: 'platform-name' }, p.name) : null,
            unread > 0 ? h('span', { className: 'unread-badge' }, unread > 99 ? '99+' : unread) : null
          );
        })
      ),
      h('div', { className: 'user-box' },
        h('img', { className: 'avatar', src: 'https://i.pravatar.cc/80?u=me', alt: 'me' }),
        !collapsed ? h('div', { style: { flex: 1, minWidth: 0 } },
          h('div', { style: { fontSize: 12, fontWeight: 500 } }, 'Agent Minh'),
          h('div', { style: { fontSize: 10, color: '#10b981' } }, '● Đang hoạt động')
        ) : null
      ),
      h('div', { className: 'resizer', onMouseDown: onMouseDown })
    );
  }

  /* ============ CHATLIST ============ */
  function ChatList(props) {
    var qState = useState(''); var q = qState[0]; var setQ = qState[1];
    var tabState = useState('all'); var tab = tabState[0]; var setTab = tabState[1];

    var filtered = useMemo(function () {
      return props.convs
        .filter(function (c) { return tab === 'unread' ? c.unread > 0 : true; })
        .filter(function (c) {
          return c.contactName.toLowerCase().indexOf(q.toLowerCase()) >= 0 ||
                 c.lastMessage.toLowerCase().indexOf(q.toLowerCase()) >= 0;
        })
        .sort(function (a, b) { return b.updatedAt - a.updatedAt; });
    }, [props.convs, q, tab]);

    return h(Fragment, null,
      h('div', { className: 'chatlist-top' },
        h('input', {
          className: 'search',
          value: q, onChange: function (e) { setQ(e.target.value); },
          placeholder: '🔍 Tìm tên hoặc nội dung…'
        }),
        h('div', { className: 'filters' },
          [['all', 'Tất cả'], ['unread', 'Chưa đọc']].map(function (pair) {
            return h('button', {
              key: pair[0],
              className: 'filter-btn' + (tab === pair[0] ? ' active' : ''),
              onClick: function () { setTab(pair[0]); }
            }, pair[1]);
          })
        )
      ),
      h('div', { className: 'conv-list' },
        filtered.length === 0
          ? h('div', { style: { padding: 24, textAlign: 'center', color: 'var(--muted)', fontSize: 13 } }, 'Không có hội thoại')
          : filtered.map(function (c) {
              var active = c.id === props.activeConvId;
              return h('button', {
                key: c.id,
                className: 'conv-item' + (active ? ' active' : ''),
                onClick: function () { props.openConversation(props.activePlatform, c.id); }
              },
                h('img', { className: 'avatar-sm', src: c.contactAvatar, alt: '' }),
                h('div', { className: 'conv-meta' },
                  h('div', { className: 'conv-row' },
                    h('span', { className: 'conv-name' + (c.unread > 0 ? ' unread' : '') }, c.contactName),
                    h('span', { className: 'conv-time' }, relTime(c.updatedAt))
                  ),
                  h('div', { className: 'conv-last' }, c.lastMessage)
                ),
                c.unread > 0 ? h('span', { className: 'dot' }) : null
              );
            })
      )
    );
  }

  /* ============ CHATWINDOW ============ */
  function ChatWindow(props) {
    var quoteState = useState(null); var quote = quoteState[0]; var setQuote = quoteState[1];
    var scrollRef = useRef(null);

    useEffect(function () {
      var el = scrollRef.current;
      if (!el) return;
      var nearBottom = el.scrollHeight - el.scrollTop - el.clientHeight < 150;
      if (nearBottom) el.scrollTop = el.scrollHeight;
    }, [props.msgs.length]);

    var platformMeta = PLATFORMS.filter(function (p) { return p.id === props.conv.platform; })[0];

    return h(Fragment, null,
      h('header', { className: 'chat-header' },
        h('img', { className: 'avatar', src: props.conv.contactAvatar, alt: '' }),
        h('div', { className: 'chat-header-info' },
          h('div', { className: 'chat-header-name' }, props.conv.contactName),
          h('div', { className: 'chat-header-sub' },
            props.conv.presence === 'online' ? '● Đang hoạt động' : '○ Hoạt động gần đây')
        ),
        h('span', {
          className: 'platform-tag',
          style: { background: platformMeta ? platformMeta.color : '#888' }
        }, platformMeta ? platformMeta.name : '')
      ),
      h('div', { ref: scrollRef, className: 'msg-scroll' },
        props.msgs.map(function (m) {
          return h(MessageBubble, {
            key: m.id, message: m,
            onQuote: function () { setQuote({ id: m.id, preview: (m.text || '').slice(0, 60) }); },
            onAskAI: function () {
              props.sendAI(props.convId, 'Phân tích tin nhắn: "' + m.text + '" — gợi ý trả lời phù hợp.');
              props.setTab('ai');
            }
          });
        })
      ),
      h(Composer, {
        convId: props.convId, quote: quote,
        onCancelQuote: function () { setQuote(null); },
        onSend: function (text) { props.sendMessage(props.convId, text, quote); setQuote(null); },
        insertBuf: props.insertBuf, setInsertBuf: props.setInsertBuf
      })
    );
  }

  function MessageBubble(props) {
    var mine = props.message.senderId === 'me';
    var hoverState = useState(false); var hover = hoverState[0]; var setHover = hoverState[1];

    return h('div', { className: 'msg-row' + (mine ? ' mine' : '') },
      h('div', {
        className: 'msg-wrap',
        onMouseEnter: function () { setHover(true); },
        onMouseLeave: function () { setHover(false); }
      },
        props.message.quote
          ? h('div', { className: 'msg-quote' }, '↪ ' + props.message.quote.preview)
          : null,
        h('div', { className: 'msg-bubble ' + (mine ? 'mine' : 'other') }, props.message.text),
        hover
          ? h('div', { className: 'msg-actions ' + (mine ? 'right' : 'left') },
              h('button', { className: 'msg-action', onClick: props.onQuote, title: 'Trích dẫn' }, '↩'),
              h('button', { className: 'msg-action primary', onClick: props.onAskAI, title: 'Hỏi AI' }, '🤖')
            )
          : null
      )
    );
  }

  function Composer(props) {
    var textState = useState(''); var text = textState[0]; var setText = textState[1];

    useEffect(function () {
      var buf = props.insertBuf[props.convId];
      if (buf) {
        setText(function (prev) { return (prev ? prev + '\n' : '') + buf; });
        props.setInsertBuf(function (s) {
          var n = Object.assign({}, s);
          n[props.convId] = undefined;
          return n;
        });
      }
    }, [props.insertBuf, props.convId]);

    function submit() {
      if (!text.trim()) return;
      props.onSend(text);
      setText('');
    }

    return h('div', { className: 'composer' },
      props.quote
        ? h('div', { className: 'composer-quote' },
            h('div', { className: 'composer-quote-text' }, '↪ ' + props.quote.preview),
            h('button', {
              style: { color: 'var(--danger)', fontWeight: 700 },
              onClick: props.onCancelQuote
            }, '✕')
          )
        : null,
      h('div', { className: 'composer-row' },
        h('textarea', {
          value: text,
          onChange: function (e) { setText(e.target.value); },
          onKeyDown: function (e) {
            if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); submit(); }
          },
          rows: 1,
          placeholder: 'Nhập tin nhắn… (Enter gửi, Shift+Enter xuống dòng)'
        }),
        h('button', { className: 'btn-ghost' }, '📎'),
        h('button', { className: 'btn-ghost' }, '😊'),
        h('button', { className: 'btn', onClick: submit }, 'Gửi')
      )
    );
  }

  /* ============ RIGHT PANEL ============ */
  function RightPanel(props) {
    return h(Fragment, null,
      h('div', { className: 'inspector-tabs' },
        [['info', 'Thông tin'], ['ai', '🤖 Chat AI']].map(function (pair) {
          return h('button', {
            key: pair[0],
            className: 'inspector-tab' + (props.tab === pair[0] ? ' active' : ''),
            onClick: function () { props.setTab(pair[0]); }
          }, pair[1]);
        })
      ),
      props.tab === 'info' ? h(InfoTab, { conv: props.conv, msgs: props.msgs }) : h(AITab, props)
    );
  }

  function InfoTab(props) {
    var subState = useState('images'); var sub = subState[0]; var setSub = subState[1];
    if (!props.conv) return h('div', { className: 'info-panel', style: { color: 'var(--muted)' } }, 'Chưa chọn hội thoại');

    return h('div', { className: 'info-panel' },
      h('div', { className: 'info-center' },
        h('img', { className: 'avatar-lg', src: props.conv.contactAvatar, alt: '' }),
        h('div', { className: 'info-name' }, props.conv.contactName),
        h('div', { className: 'info-id' }, 'ID: ' + props.conv.id)
      ),
      h('div', { style: { marginTop: 16 } },
        h('div', { className: 'info-row' },
          h('span', { className: 'info-label' }, 'Nền tảng'),
          h('span', null, props.conv.platform)
        ),
        h('div', { className: 'info-row' },
          h('span', { className: 'info-label' }, 'Trạng thái'),
          h('span', null, props.conv.presence)
        ),
        h('div', { className: 'info-row' },
          h('span', { className: 'info-label' }, 'Số tin nhắn'),
          h('span', null, props.msgs.length)
        )
      ),
      h('div', { style: { marginTop: 16 } },
        h('div', { style: { fontSize: 11, fontWeight: 600, color: 'var(--muted)', textTransform: 'uppercase', marginBottom: 8 } }, 'Ghi chú khách hàng'),
        h('textarea', {
          placeholder: 'Thêm ghi chú…',
          style: {
            width: '100%', height: 80, padding: 8, fontSize: 12,
            borderRadius: 6, border: '1px solid var(--border)',
            background: 'transparent', outline: 'none', resize: 'vertical'
          }
        })
      ),
      h('div', { style: { marginTop: 16 } },
        h('div', { style: { display: 'flex', borderBottom: '1px solid var(--border)', marginBottom: 8 } },
          [['images', 'Ảnh'], ['files', 'File'], ['links', 'Link']].map(function (pair) {
            return h('button', {
              key: pair[0],
              onClick: function () { setSub(pair[0]); },
              style: {
                flex: 1, fontSize: 12, padding: '8px 0',
                color: sub === pair[0] ? 'var(--accent)' : 'var(--muted)',
                borderBottom: sub === pair[0] ? '2px solid var(--accent)' : '2px solid transparent'
              }
            }, pair[1]);
          })
        ),
        h('div', { style: { fontSize: 12, color: 'var(--muted)', textAlign: 'center', padding: '24px 0' } },
          'Chưa có ' + (sub === 'images' ? 'ảnh' : sub === 'files' ? 'file' : 'link') + ' nào')
      )
    );
  }

  function AITab(props) {
    var inputState = useState(''); var input = inputState[0]; var setInput = inputState[1];
    var scrollRef = useRef(null);
    var thread = props.thread;

    useEffect(function () {
      var el = scrollRef.current;
      if (!el) return;
      var nearBottom = el.scrollHeight - el.scrollTop - el.clientHeight < 100;
      if (nearBottom) el.scrollTop = el.scrollHeight;
    }, [thread ? thread.messages.length : 0]);

    if (!props.convId) return h('div', { className: 'info-panel', style: { color: 'var(--muted)' } }, 'Chọn hội thoại để dùng AI Copilot');

    return h(Fragment, null,
      h('div', { className: 'ai-actions' },
        h('button', {
          className: 'ai-action-btn',
          onClick: function () { props.quickSuggest(props.convId, 'summary'); }
        }, '📋 Tóm tắt'),
        h('button', {
          className: 'ai-action-btn',
          onClick: function () { props.quickSuggest(props.convId, 'reply'); }
        }, '💡 Gợi ý trả lời')
      ),
      h('div', { ref: scrollRef, className: 'ai-scroll' },
        (!thread || thread.messages.length === 0)
          ? h('div', { className: 'ai-empty' }, '🤖 AI Copilot', h('br'), 'Hỏi tóm tắt, gợi ý trả lời, hoặc phân tích tin nhắn')
          : thread.messages.map(function (m) {
              return h('div', { key: m.id, className: 'ai-msg ' + (m.role === 'assistant' ? 'assistant' : 'user') },
                h('div', { className: 'ai-role' }, m.role === 'assistant' ? '🤖 AI' : '👤 Bạn'),
                m.content || (thread.streaming ? h('span', { className: 'blink' }) : ''),
                m.role === 'assistant' && !thread.streaming && m.content
                  ? h('button', {
                      className: 'ai-insert-btn',
                      onClick: function () {
                        props.setInsertBuf(function (s) {
                          var n = Object.assign({}, s);
                          n[props.convId] = m.content;
                          return n;
                        });
                      }
                    }, '⤵ Chèn vào ô nhập')
                  : null
              );
            })
      ),
      h('div', { className: 'ai-input-row' },
        h('input', {
          className: 'ai-input',
          value: input,
          onChange: function (e) { setInput(e.target.value); },
          onKeyDown: function (e) {
            if (e.key === 'Enter' && input.trim()) { props.sendAI(props.convId, input); setInput(''); }
          },
          placeholder: 'Hỏi AI (không gửi ra ngoài)…'
        }),
        h('button', {
          className: 'btn',
          onClick: function () { if (input.trim()) { props.sendAI(props.convId, input); setInput(''); } }
        }, 'Gửi')
      )
    );
  }

  /* ============ FOOTER ============ */
  function Footer(props) {
    return h('footer', { className: 'footer' },
      h('span', null,
        'Chưa đọc toàn hệ thống: ',
        h('b', { style: { color: 'var(--text)' } }, props.totalUnread),
        ' · Đồng bộ ' + new Date().toLocaleTimeString('vi-VN')
      ),
      h('span', { style: { display: 'flex', alignItems: 'center', gap: 12 } },
        h('span', null, '© ' + new Date().getFullYear() + ' OmniChat'),
        h('button', { className: 'upgrade-btn' }, 'Nâng cấp gói')
      )
    );
  }

  /* ============ MOUNT ============ */
  ReactDOM.createRoot(document.getElementById('root')).render(h(App));
})();
</script>
</body>
</html>
