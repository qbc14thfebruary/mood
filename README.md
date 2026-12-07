<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>OmniChat — AI Copilot Demo</title>
<script src="https://cdn.tailwindcss.com"></script>
<script>tailwind.config = { darkMode: 'class' };</script>
<script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<style>
  html, body, #root { height: 100%; margin: 0; }
  * { scrollbar-width: thin; }
  ::-webkit-scrollbar { width: 6px; height: 6px; }
  ::-webkit-scrollbar-thumb { background: rgba(100,116,139,.4); border-radius: 3px; }
  .overflow-anchor-auto { overflow-anchor: auto; }
</style>
</head>
<body class="bg-slate-50 dark:bg-slate-950">
<div id="root"></div>

<script type="text/babel" data-presets="react">
const { useState, useEffect, useRef, useMemo, useCallback, createContext, useContext } = React;

/* ========== DATA ========== */
const PLATFORMS = [
  { id: 'zalo',     name: 'Zalo',     icon: '💬', color: 'bg-blue-500' },
  { id: 'facebook', name: 'Facebook', icon: '📘', color: 'bg-indigo-500' },
  { id: 'telegram', name: 'Telegram', icon: '✈️', color: 'bg-sky-500' },
  { id: 'whatsapp', name: 'WhatsApp', icon: '🟢', color: 'bg-emerald-500' },
];

const seedConversations = {
  zalo: [
    { id: 'z1', platform: 'zalo', contactName: 'Nguyễn Văn A', contactAvatar: 'https://i.pravatar.cc/80?u=z1', lastMessage: 'Cho mình hỏi giá sản phẩm', unread: 2, updatedAt: Date.now() - 60000, presence: 'online' },
    { id: 'z2', platform: 'zalo', contactName: 'Trần Thị B',   contactAvatar: 'https://i.pravatar.cc/80?u=z2', lastMessage: 'Cảm ơn shop nhé!',        unread: 0, updatedAt: Date.now() - 3600000, presence: 'offline' },
    { id: 'z3', platform: 'zalo', contactName: 'Lê Văn C',     contactAvatar: 'https://i.pravatar.cc/80?u=z3', lastMessage: 'Giao hàng khi nào vậy?',   unread: 1, updatedAt: Date.now() - 7200000, presence: 'online' },
  ],
  facebook: [
    { id: 'f1', platform: 'facebook', contactName: 'Phạm D',   contactAvatar: 'https://i.pravatar.cc/80?u=f1', lastMessage: 'Còn hàng không ạ?',       unread: 3, updatedAt: Date.now() - 120000, presence: 'online' },
    { id: 'f2', platform: 'facebook', contactName: 'Hoàng E',  contactAvatar: 'https://i.pravatar.cc/80?u=f2', lastMessage: 'Ok shop',                  unread: 0, updatedAt: Date.now() - 5400000, presence: 'offline' },
  ],
  telegram: [
    { id: 't1', platform: 'telegram', contactName: 'Vũ F',     contactAvatar: 'https://i.pravatar.cc/80?u=t1', lastMessage: 'Ship về Hà Nội bao lâu?', unread: 1, updatedAt: Date.now() - 300000, presence: 'online' },
  ],
  whatsapp: [
    { id: 'w1', platform: 'whatsapp', contactName: 'Đỗ G',     contactAvatar: 'https://i.pravatar.cc/80?u=w1', lastMessage: 'Thanks!',                  unread: 0, updatedAt: Date.now() - 900000, presence: 'offline' },
  ],
};

const seedMessages = {
  z1: [
    { id: 'm1', senderId: 'z1', type: 'text', text: 'Chào shop, mình muốn hỏi về sản phẩm X', createdAt: Date.now() - 300000 },
    { id: 'm2', senderId: 'me', type: 'text', text: 'Dạ vâng, sản phẩm X hiện có sẵn ạ', createdAt: Date.now() - 280000 },
    { id: 'm3', senderId: 'z1', type: 'text', text: 'Cho mình hỏi giá sản phẩm', createdAt: Date.now() - 60000 },
  ],
  z2: [{ id: 'm1', senderId: 'z2', type: 'text', text: 'Cảm ơn shop nhé!', createdAt: Date.now() - 3600000 }],
  z3: [{ id: 'm1', senderId: 'z3', type: 'text', text: 'Giao hàng khi nào vậy?', createdAt: Date.now() - 7200000 }],
  f1: [{ id: 'm1', senderId: 'f1', type: 'text', text: 'Còn hàng không ạ?', createdAt: Date.now() - 120000 }],
  f2: [{ id: 'm1', senderId: 'f2', type: 'text', text: 'Ok shop', createdAt: Date.now() - 5400000 }],
  t1: [{ id: 'm1', senderId: 't1', type: 'text', text: 'Ship về Hà Nội bao lâu?', createdAt: Date.now() - 300000 }],
  w1: [{ id: 'm1', senderId: 'w1', type: 'text', text: 'Thanks!', createdAt: Date.now() - 900000 }],
};

/* ========== STORE ========== */
const StoreCtx = createContext(null);
const useStore = () => useContext(StoreCtx);

function StoreProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const [soundOn, setSoundOn] = useState(true);
  const [connection] = useState('online');
  const [activePlatform, setActivePlatform] = useState('zalo');
  const [conversationsByPlatform, setConvs] = useState(seedConversations);
  const [activeConversationByPlatform, setActiveConv] = useState({ zalo: 'z1', facebook: 'f1', telegram: 't1', whatsapp: 'w1' });
  const [messagesByConversation, setMsgs] = useState(seedMessages);
  const [tickerFeed, setTickerFeed] = useState([
    { platform: 'facebook', conversationId: 'f1', contactName: 'Phạm D', at: Date.now() },
    { platform: 'zalo',     conversationId: 'z1', contactName: 'Nguyễn Văn A', at: Date.now() },
    { platform: 'telegram', conversationId: 't1', contactName: 'Vũ F', at: Date.now() },
  ]);
  const [aiThreads, setAIThreads] = useState({});
  const [insertBuffer, setInsertBuffer] = useState({});
  const [activeTab, setActiveTab] = useState('info');

  useEffect(() => {
    document.documentElement.classList.toggle('dark', theme === 'dark');
  }, [theme]);

  const openConversation = useCallback((platform, convId) => {
    setActivePlatform(platform);
    setActiveConv((s) => ({ ...s, [platform]: convId }));
    setConvs((s) => ({
      ...s,
      [platform]: s[platform].map((c) => c.id === convId ? { ...c, unread: 0 } : c),
    }));
    setTickerFeed((s) => s.filter((t) => t.conversationId !== convId));
  }, []);

  const unreadByPlatform = useMemo(() => {
    const r = {};
    for (const p of PLATFORMS) r[p.id] = (conversationsByPlatform[p.id] || []).reduce((a, c) => a + c.unread, 0);
    return r;
  }, [conversationsByPlatform]);

  const totalUnread = useMemo(() => Object.values(unreadByPlatform).reduce((a, b) => a + b, 0), [unreadByPlatform]);

  const activeConvId = activeConversationByPlatform[activePlatform];
  const activeConv = (conversationsByPlatform[activePlatform] || []).find((c) => c.id === activeConvId);

  const sendMessage = useCallback((convId, text, quote) => {
    const msg = { id: 'm' + Date.now(), senderId: 'me', type: 'text', text, quote, createdAt: Date.now() };
    setMsgs((s) => ({ ...s, [convId]: [...(s[convId] || []), msg] }));
    setConvs((s) => ({
      ...s,
      [activePlatform]: s[activePlatform].map((c) =>
        c.id === convId ? { ...c, lastMessage: text, updatedAt: Date.now() } : c
      ),
    }));
  }, [activePlatform]);

  // AI stream giả lập 100% client-side (không cần server)
  const sendAI = useCallback(async (convId, prompt) => {
    const userMsg = { id: 'u' + Date.now(), role: 'user', content: prompt };
    setAIThreads((s) => {
      const t = s[convId] || { messages: [], streaming: false };
      return { ...s, [convId]: { ...t, messages: [...t.messages, userMsg], streaming: true } };
    });

    const assistantId = 'a' + Date.now();
    setAIThreads((s) => ({
      ...s,
      [convId]: { ...s[convId], messages: [...s[convId].messages, { id: assistantId, role: 'assistant', content: '' }] },
    }));

    const fullReply = fakeAIResponse(prompt);
    const chunks = fullReply.match(/.{1,3}/g) || [];
    let acc = '';
    for (let i = 0; i < chunks.length; i++) {
      await new Promise((r) => setTimeout(r, 25));
      acc += chunks[i];
      setAIThreads((s) => ({
        ...s,
        [convId]: {
          ...s[convId],
          messages: s[convId].messages.map((m) => m.id === assistantId ? { ...m, content: acc } : m),
        },
      }));
    }
    setAIThreads((s) => ({ ...s, [convId]: { ...s[convId], streaming: false } }));
  }, []);

  const quickSuggest = useCallback((convId, kind) => {
    const conv = (conversationsByPlatform[activePlatform] || []).find((c) => c.id === convId);
    const msgs = messagesByConversation[convId] || [];
    const lastMsg = msgs[msgs.length - 1]?.text || '';
    const prompt = kind === 'summary'
      ? `Tóm tắt hội thoại với ${conv?.contactName}:\n${msgs.map(m => (m.senderId === 'me' ? 'Shop: ' : 'KH: ') + (m.text || '')).join('\n')}`
      : `Gợi ý trả lời cho: "${lastMsg}"`;
    sendAI(convId, prompt);
    setActiveTab('ai');
  }, [activePlatform, conversationsByPlatform, messagesByConversation, sendAI]);

  const value = {
    theme, setTheme, soundOn, setSoundOn, connection,
    activePlatform, setActivePlatform,
    conversationsByPlatform, activeConversationByPlatform, activeConvId, activeConv,
    messagesByConversation,
    tickerFeed, unreadByPlatform, totalUnread,
    openConversation, sendMessage,
    aiThreads, sendAI, quickSuggest, insertBuffer, setInsertBuffer,
    activeTab, setActiveTab,
  };
  return <StoreCtx.Provider value={value}>{children}</StoreCtx.Provider>;
}

/* AI giả lập trả lời dựa vào keyword */
function fakeAIResponse(prompt) {
  const p = prompt.toLowerCase();
  if (p.includes('tóm tắt')) {
    return '📋 Tóm tắt hội thoại:\n• Khách đang quan tâm đến sản phẩm X.\n• Khách hỏi về giá và thời gian giao hàng.\n• Shop đã xác nhận còn hàng và sẵn sàng tư vấn.\n\n👉 Hành động đề xuất: Gửi báo giá chi tiết + thời gian ship dự kiến để chốt đơn.';
  }
  if (p.includes('gợi ý') || p.includes('trả lời')) {
    return '💡 Gợi ý trả lời:\n1. "Dạ sản phẩm X hiện đang có giá ưu đãi 599.000đ ạ, shop miễn phí ship cho đơn từ 500k. Anh/chị có muốn em giữ hàng không ạ?"\n2. "Dạ em gửi anh/chị bảng giá chi tiết ạ. Nếu đặt hôm nay, hàng sẽ đến trong 2-3 ngày làm việc ạ."';
  }
  return '🤖 Mình đã phân tích ngữ cảnh. Bạn có thể hỏi mình:\n• "Tóm tắt hội thoại"\n• "Gợi ý trả lời phù hợp"\n• Hoặc gửi câu hỏi bất kỳ về khách hàng này.';
}

/* ========== COMPONENTS ========== */
function TopBar() {
  const { connection, soundOn, setSoundOn, theme, setTheme, tickerFeed, openConversation } = useStore();
  const [idx, setIdx] = useState(0);
  const [paused, setPaused] = useState(false);

  useEffect(() => {
    if (paused || tickerFeed.length <= 1) return;
    const t = setInterval(() => setIdx((i) => (i + 1) % Math.max(1, tickerFeed.length)), 3500);
    return () => clearInterval(t);
  }, [paused, tickerFeed.length]);

  useEffect(() => { if (idx >= tickerFeed.length) setIdx(0); }, [tickerFeed.length, idx]);

  const item = tickerFeed[idx];
  const label = item ? (PLATFORMS.find((p) => p.id === item.platform)?.name || item.platform) : '';

  return (
    <header className="h-14 shrink-0 flex items-center gap-3 px-4 border-b border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900">
      <div className="flex items-center gap-2 font-bold text-slate-900 dark:text-white">
        <div className="w-7 h-7 rounded-lg bg-gradient-to-br from-indigo-500 to-fuchsia-500" />
        OmniChat
      </div>
      <div
        className="flex-1 min-w-0 overflow-hidden h-8 leading-8 cursor-pointer text-sm text-slate-600 dark:text-slate-300"
        onMouseEnter={() => setPaused(true)}
        onMouseLeave={() => setPaused(false)}
        onClick={() => item && openConversation(item.platform, item.conversationId)}
        title="Click để mở hội thoại"
      >
        {item ? (
          <div className="truncate">
            <span className="font-semibold text-indigo-600 dark:text-indigo-400">{label}</span>
            <span className="mx-1">+</span>
            <span>{item.contactName}</span>
            <span className="ml-1 text-slate-400">tin nhắn mới</span>
          </div>
        ) : (
          <div className="text-xs text-slate-400">Không có tin nhắn mới</div>
        )}
      </div>
      <span className={`text-xs px-2 py-1 rounded-full ${connection === 'online' ? 'bg-emerald-100 text-emerald-700' : 'bg-rose-100 text-rose-700'}`}>
        {connection === 'online' ? '● Online' : '● Offline'}
      </span>
      <button onClick={() => setSoundOn(!soundOn)} className="w-8 h-8 grid place-items-center rounded hover:bg-slate-100 dark:hover:bg-slate-800" title="Âm thanh">
        {soundOn ? '🔔' : '🔇'}
      </button>
      <button onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')} className="w-8 h-8 grid place-items-center rounded hover:bg-slate-100 dark:hover:bg-slate-800" title="Theme">
        {theme === 'dark' ? '☀️' : '🌙'}
      </button>
    </header>
  );
}

function LeftSidebar({ width, onResize }) {
  const { activePlatform, setActivePlatform, unreadByPlatform } = useStore();
  const collapsed = width < 120;
  const dragging = useRef(false);

  const onMouseDown = (e) => {
    dragging.current = true;
    const startX = e.clientX;
    const startW = width;
    const onMove = (ev) => {
      if (!dragging.current) return;
      const w = Math.min(260, Math.max(68, startW + ev.clientX - startX));
      onResize(w);
    };
    const onUp = () => {
      dragging.current = false;
      window.removeEventListener('mousemove', onMove);
      window.removeEventListener('mouseup', onUp);
    };
    window.addEventListener('mousemove', onMove);
    window.addEventListener('mouseup', onUp);
  };

  return (
    <aside style={{ width }} className="relative shrink-0 flex flex-col bg-white dark:bg-slate-900 border-r border-slate-200 dark:border-slate-800">
      <nav className="flex-1 overflow-y-auto py-2 space-y-0.5 px-1">
        {PLATFORMS.map((p) => {
          const active = activePlatform === p.id;
          const unread = unreadByPlatform[p.id] || 0;
          return (
            <button
              key={p.id}
              onClick={() => setActivePlatform(p.id)}
              className={`w-full flex items-center gap-2 px-2 py-2 text-sm rounded-md relative transition ${active ? 'bg-indigo-50 dark:bg-indigo-500/10 text-indigo-600 dark:text-indigo-400 font-medium' : 'hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-300'}`}
              title={collapsed ? p.name : undefined}
            >
              <span className="w-6 h-6 grid place-items-center text-base shrink-0">{p.icon}</span>
              {!collapsed && <span className="truncate flex-1 text-left">{p.name}</span>}
              {unread > 0 && (
                <span className={`${collapsed ? 'absolute top-1 right-1' : 'ml-auto'} min-w-[18px] h-[18px] px-1 rounded-full bg-rose-500 text-white text-[10px] font-bold grid place-items-center`}>
                  {unread > 99 ? '99+' : unread}
                </span>
              )}
            </button>
          );
        })}
      </nav>
      <div className="border-t border-slate-200 dark:border-slate-800 p-2">
        <div className="flex items-center gap-2">
          <img src="https://i.pravatar.cc/80?u=me" className="w-8 h-8 rounded-full" alt="me" />
          {!collapsed && (
            <div className="min-w-0 flex-1">
              <div className="text-xs font-medium truncate text-slate-900 dark:text-white">Agent Minh</div>
              <div className="text-[10px] text-emerald-600 flex items-center gap-1"><span>●</span>Đang hoạt động</div>
            </div>
          )}
        </div>
      </div>
      <div onMouseDown={onMouseDown} className="absolute top-0 right-0 h-full w-1 cursor-col-resize hover:bg-indigo-400/40" />
    </aside>
  );
}

function relTime(ts) {
  const d = Math.floor((Date.now() - ts) / 1000);
  if (d < 60) return d + 's';
  if (d < 3600) return Math.floor(d / 60) + 'm';
  if (d < 86400) return Math.floor(d / 3600) + 'h';
  return Math.floor(d / 86400) + 'd';
}

function ChatList() {
  const { activePlatform, conversationsByPlatform, activeConvId, openConversation } = useStore();
  const [q, setQ] = useState('');
  const [tab, setTab] = useState('all');

  const filtered = useMemo(() => {
    const list = conversationsByPlatform[activePlatform] || [];
    return list
      .filter((c) => (tab === 'unread' ? c.unread > 0 : true))
      .filter((c) => c.contactName.toLowerCase().includes(q.toLowerCase()) || c.lastMessage.toLowerCase().includes(q.toLowerCase()))
      .sort((a, b) => b.updatedAt - a.updatedAt);
  }, [conversationsByPlatform, activePlatform, q, tab]);

  return (
    <div className="h-full flex flex-col">
      <div className="p-3 border-b border-slate-200 dark:border-slate-800 space-y-2 shrink-0">
        <input
          value={q} onChange={(e) => setQ(e.target.value)}
          placeholder="🔍 Tìm tên hoặc nội dung…"
          className="w-full h-9 px-3 text-sm rounded-md border border-slate-200 dark:border-slate-700 bg-transparent outline-none focus:border-indigo-400 dark:text-white"
        />
        <div className="flex gap-1 text-xs">
          {[['all','Tất cả'],['unread','Chưa đọc']].map(([k, l]) => (
            <button key={k} onClick={() => setTab(k)} className={`px-3 h-7 rounded-full transition ${tab === k ? 'bg-indigo-500 text-white' : 'bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300'}`}>{l}</button>
          ))}
        </div>
      </div>
      <ul className="flex-1 overflow-y-auto divide-y divide-slate-100 dark:divide-slate-800">
        {filtered.length === 0 && <li className="p-6 text-center text-sm text-slate-400">Không có hội thoại</li>}
        {filtered.map((c) => {
          const active = c.id === activeConvId;
          return (
            <li key={c.id}>
              <button
                onClick={() => openConversation(activePlatform, c.id)}
                className={`w-full flex items-start gap-2 p-3 text-left transition ${active ? 'bg-indigo-50 dark:bg-indigo-500/10' : 'hover:bg-slate-50 dark:hover:bg-slate-800/50'}`}
              >
                <img src={c.contactAvatar} className="w-10 h-10 rounded-full shrink-0" alt="" />
                <div className="min-w-0 flex-1">
                  <div className="flex items-center justify-between gap-2">
                    <span className={`text-sm truncate ${c.unread > 0 ? 'font-semibold text-slate-900 dark:text-white' : 'text-slate-700 dark:text-slate-300'}`}>{c.contactName}</span>
                    <span className="text-[10px] text-slate-400 shrink-0">{relTime(c.updatedAt)}</span>
                  </div>
                  <div className="text-xs text-slate-500 truncate mt-0.5">{c.lastMessage}</div>
                </div>
                {c.unread > 0 && <span className="w-2 h-2 rounded-full bg-rose-500 shrink-0 mt-2" />}
              </button>
            </li>
          );
        })}
      </ul>
    </div>
  );
}

function MessageBubble({ message, onQuote, onAskAI }) {
  const mine = message.senderId === 'me';
  const [showActions, setShowActions] = useState(false);
  return (
    <div className={`flex ${mine ? 'justify-end' : 'justify-start'}`}>
      <div className="group relative max-w-[75%]" onMouseEnter={() => setShowActions(true)} onMouseLeave={() => setShowActions(false)}>
        {message.quote && (
          <div className="text-[10px] px-2 py-1 bg-slate-200 dark:bg-slate-700 rounded-t-md border-l-2 border-indigo-500 truncate">
            ↪ {message.quote.preview}
          </div>
        )}
        <div className={`px-3 py-2 rounded-2xl text-sm whitespace-pre-wrap break-words ${mine ? 'bg-indigo-500 text-white rounded-br-sm' : 'bg-slate-100 dark:bg-slate-800 text-slate-900 dark:text-slate-100 rounded-bl-sm'}`}>
          {message.text}
        </div>
        {showActions && (
          <div className={`absolute top-0 ${mine ? 'right-full mr-2' : 'left-full ml-2'} flex gap-1`}>
            <button onClick={onQuote} className="text-xs px-2 py-1 rounded bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 shadow" title="Trích dẫn">↩</button>
            <button onClick={onAskAI} className="text-xs px-2 py-1 rounded bg-indigo-500 text-white shadow" title="Hỏi AI">🤖</button>
          </div>
        )}
      </div>
    </div>
  );
}

function Composer({ quote, onCancelQuote, onSend }) {
  const { activeConvId, insertBuffer, setInsertBuffer } = useStore();
  const [text, setText] = useState('');

  useEffect(() => {
    const buf = insertBuffer[activeConvId];
    if (buf) {
      setText((prev) => (prev ? prev + '\n' : '') + buf);
      setInsertBuffer((s) => ({ ...s, [activeConvId]: undefined }));
    }
  }, [insertBuffer, activeConvId, setInsertBuffer]);

  const submit = () => {
    if (!text.trim()) return;
    onSend(text);
    setText('');
  };

  return (
    <div className="border-t border-slate-200 dark:border-slate-800 p-3 space-y-2 shrink-0">
      {quote && (
        <div className="flex items-start gap-2 bg-slate-100 dark:bg-slate-800 rounded p-2 text-xs dark:text-slate-200">
          <div className="flex-1 min-w-0 truncate">↪ {quote.preview}</div>
          <button onClick={onCancelQuote} className="text-rose-500 font-bold">✕</button>
        </div>
      )}
      <div className="flex items-end gap-2">
        <textarea
          value={text}
          onChange={(e) => setText(e.target.value)}
          onKeyDown={(e) => { if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); submit(); } }}
          rows={1}
          className="flex-1 resize-none max-h-40 overflow-y-auto px-3 py-2 rounded-md border border-slate-200 dark:border-slate-700 bg-transparent text-sm outline-none focus:border-indigo-400 dark:text-white"
          placeholder="Nhập tin nhắn… (Enter gửi, Shift+Enter xuống dòng)"
        />
        <button className="h-9 w-9 rounded hover:bg-slate-100 dark:hover:bg-slate-800">📎</button>
        <button className="h-9 w-9 rounded hover:bg-slate-100 dark:hover:bg-slate-800">😊</button>
        <button onClick={submit} className="h-9 px-4 rounded bg-indigo-500 hover:bg-indigo-600 text-white text-sm font-medium">Gửi</button>
      </div>
    </div>
  );
}

function ChatWindow() {
  const { activeConv, activeConvId, messagesByConversation, sendMessage, sendAI, setActiveTab } = useStore();
  const [quote, setQuote] = useState(null);
  const scrollRef = useRef(null);
  const msgs = activeConvId ? (messagesByConversation[activeConvId] || []) : [];

  useEffect(() => {
    const el = scrollRef.current;
    if (!el) return;
    const nearBottom = el.scrollHeight - el.scrollTop - el.clientHeight < 150;
    if (nearBottom) el.scrollTop = el.scrollHeight;
  }, [msgs.length]);

  if (!activeConv) return <div className="h-full grid place-items-center text-sm text-slate-400">Chọn một hội thoại để bắt đầu</div>;

  const platformMeta = PLATFORMS.find((p) => p.id === activeConv.platform);

  return (
    <div className="h-full flex flex-col">
      <header className="h-14 shrink-0 flex items-center gap-3 px-4 border-b border-slate-200 dark:border-slate-800">
        <img src={activeConv.contactAvatar} className="w-9 h-9 rounded-full" alt="" />
        <div className="min-w-0">
          <div className="font-semibold text-sm truncate text-slate-900 dark:text-white">{activeConv.contactName}</div>
          <div className="text-xs text-slate-500">{activeConv.presence === 'online' ? '● Đang hoạt động' : '○ Hoạt động gần đây'}</div>
        </div>
        <span className={`ml-auto text-xs px-2 py-1 rounded-full text-white ${platformMeta?.color}`}>{platformMeta?.name}</span>
      </header>
      <div ref={scrollRef} className="flex-1 min-h-0 overflow-y-auto overflow-anchor-auto px-4 py-3 space-y-2">
        {msgs.map((m) => (
          <MessageBubble
            key={m.id}
            message={m}
            onQuote={() => setQuote({ id: m.id, preview: (m.text || '').slice(0, 60) })}
            onAskAI={() => { sendAI(activeConvId, `Phân tích tin nhắn: "${m.text}" — gợi ý trả lời phù hợp.`); setActiveTab('ai'); }}
          />
        ))}
      </div>
      <Composer quote={quote} onCancelQuote={() => setQuote(null)} onSend={(text) => { sendMessage(activeConvId, text, quote); setQuote(null); }} />
    </div>
  );
}

function InfoTab() {
  const { activeConv, messagesByConversation, activeConvId } = useStore();
  const [subTab, setSubTab] = useState('images');
  if (!activeConv) return <div className="p-4 text-sm text-slate-400">Chưa chọn hội thoại</div>;
  const msgs = messagesByConversation[activeConvId] || [];
  return (
    <div className="h-full overflow-y-auto p-4 space-y-4">
      <div className="text-center">
        <img src={activeConv.contactAvatar} className="w-20 h-20 rounded-full mx-auto" alt="" />
        <div className="font-semibold mt-2 text-slate-900 dark:text-white">{activeConv.contactName}</div>
        <div className="text-xs text-slate-500">ID: {activeConv.id}</div>
      </div>
      <div className="space-y-2 text-sm">
        <div className="flex justify-between"><span className="text-slate-500">Nền tảng</span><span className="font-medium dark:text-white">{activeConv.platform}</span></div>
        <div className="flex justify-between"><span className="text-slate-500">Trạng thái</span><span className="dark:text-white">{activeConv.presence}</span></div>
        <div className="flex justify-between"><span className="text-slate-500">Số tin nhắn</span><span className="dark:text-white">{msgs.length}</span></div>
      </div>
      <div>
        <div className="text-xs font-semibold text-slate-500 uppercase mb-2">Ghi chú khách hàng</div>
        <textarea className="w-full h-20 p-2 text-xs rounded-md border border-slate-200 dark:border-slate-700 bg-transparent outline-none dark:text-white" placeholder="Thêm ghi chú…" />
      </div>
      <div>
        <div className="flex border-b border-slate-200 dark:border-slate-800 mb-2">
          {[['images','Ảnh'],['files','File'],['links','Link']].map(([k, l]) => (
            <button key={k} onClick={() => setSubTab(k)} className={`flex-1 text-xs py-2 ${subTab === k ? 'text-indigo-600 border-b-2 border-indigo-500 font-medium' : 'text-slate-500'}`}>{l}</button>
          ))}
        </div>
        <div className="text-xs text-slate-400 text-center py-6">Chưa có {subTab === 'images' ? 'ảnh' : subTab === 'files' ? 'file' : 'link'} nào</div>
      </div>
    </div>
  );
}

function AICopilotTab() {
  const { activeConvId, activeConv, aiThreads, sendAI, quickSuggest, setInsertBuffer } = useStore();
  const thread = activeConvId ? aiThreads[activeConvId] : null;
  const [input, setInput] = useState('');
  const scrollRef = useRef(null);

  useEffect(() => {
    const el = scrollRef.current;
    if (!el) return;
    const nearBottom = el.scrollHeight - el.scrollTop - el.clientHeight < 100;
    if (nearBottom) el.scrollTop = el.scrollHeight;
  }, [thread?.messages]);

  if (!activeConvId) return <div className="p-4 text-sm text-slate-400">Chọn hội thoại để dùng AI Copilot</div>;

  return (
    <div className="h-full flex flex-col">
      <div className="p-2 flex flex-wrap gap-1 border-b border-slate-200 dark:border-slate-800 shrink-0">
        <button onClick={() => quickSuggest(activeConvId, 'summary')} className="text-xs px-2 h-7 rounded bg-slate-100 dark:bg-slate-800 dark:text-white">📋 Tóm tắt</button>
        <button onClick={() => quickSuggest(activeConvId, 'reply')} className="text-xs px-2 h-7 rounded bg-slate-100 dark:bg-slate-800 dark:text-white">💡 Gợi ý trả lời</button>
      </div>
      <div ref={scrollRef} className="flex-1 min-h-0 overflow-y-auto overflow-anchor-auto p-3 space-y-2 text-sm">
        {(!thread || thread.messages.length === 0) && (
          <div className="text-center text-slate-400 text-xs py-8">
            🤖 AI Copilot<br />Hỏi tóm tắt, gợi ý trả lời, hoặc phân tích tin nhắn
          </div>
        )}
        {(thread?.messages || []).map((m) => (
          <div key={m.id} className={`p-2 rounded-md whitespace-pre-wrap ${m.role === 'assistant' ? 'bg-slate-100 dark:bg-slate-800 dark:text-slate-100' : 'bg-indigo-50 dark:bg-indigo-500/10 dark:text-white'}`}>
            <div className="text-[11px] text-slate-400 mb-1">{m.role === 'assistant' ? '🤖 AI' : '👤 Bạn'}</div>
            {m.content || (thread?.streaming && <span className="inline-block w-2 h-4 bg-slate-400 animate-pulse" />)}
            {m.role === 'assistant' && !thread?.streaming && m.content && (
              <button
                onClick={() => setInsertBuffer((s) => ({ ...s, [activeConvId]: m.content }))}
                className="mt-2 text-xs px-2 h-6 rounded bg-indigo-500 hover:bg-indigo-600 text-white"
              >
                ⤵ Chèn vào ô nhập
              </button>
            )}
          </div>
        ))}
      </div>
      <div className="p-2 border-t border-slate-200 dark:border-slate-800 flex gap-2 shrink-0">
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyDown={(e) => { if (e.key === 'Enter' && input.trim()) { sendAI(activeConvId, input); setInput(''); } }}
          placeholder="Hỏi AI (không gửi ra ngoài)…"
          className="flex-1 h-8 px-2 text-sm rounded border border-slate-200 dark:border-slate-700 bg-transparent outline-none dark:text-white"
        />
        <button onClick={() => { if (input.trim()) { sendAI(activeConvId, input); setInput(''); } }} className="h-8 px-3 text-sm rounded bg-indigo-500 hover:bg-indigo-600 text-white">Gửi</button>
      </div>
    </div>
  );
}

function RightInspectorPanel() {
  const { activeTab, setActiveTab } = useStore();
  return (
    <div className="h-full flex flex-col">
      <div className="h-12 shrink-0 flex border-b border-slate-200 dark:border-slate-800">
        {[['info','Thông tin'],['ai','🤖 Chat AI']].map(([k, l]) => (
          <button key={k} onClick={() => setActiveTab(k)} className={`flex-1 text-sm transition ${activeTab === k ? 'text-indigo-600 dark:text-indigo-400 font-medium border-b-2 border-indigo-500' : 'text-slate-500'}`}>{l}</button>
        ))}
      </div>
      <div className="flex-1 min-h-0">
        {activeTab === 'info' ? <InfoTab /> : <AICopilotTab />}
      </div>
    </div>
  );
}

function Footer() {
  const { totalUnread } = useStore();
  return (
    <footer className="h-8 shrink-0 flex items-center justify-between px-4 text-xs text-slate-500 border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900">
      <span>Chưa đọc toàn hệ thống: <b className="text-slate-800 dark:text-slate-200">{totalUnread}</b> · Đồng bộ {new Date().toLocaleTimeString('vi-VN')}</span>
      <span className="flex items-center gap-3">
        <span>© {new Date().getFullYear()} OmniChat</span>
        <button className="px-2 h-6 rounded bg-gradient-to-r from-indigo-500 to-fuchsia-500 text-white text-[11px]">Nâng cấp gói</button>
      </span>
    </footer>
  );
}

function AppShell() {
  const [sidebarWidth, setSidebarWidth] = useState(220);
  return (
    <div className="h-screen w-screen overflow-hidden flex flex-col bg-slate-50 dark:bg-slate-950">
      <TopBar />
      <div className="flex-1 min-h-0 flex">
        <LeftSidebar width={sidebarWidth} onResize={setSidebarWidth} />
        <main className="flex-1 min-w-0 grid grid-cols-[320px_minmax(0,1fr)_360px] gap-px bg-slate-200 dark:bg-slate-800">
          <section className="bg-white dark:bg-slate-900 min-h-0 overflow-hidden">
            <ChatList />
          </section>
          <section className="bg-white dark:bg-slate-900 min-h-0 overflow-hidden">
            <ChatWindow />
          </section>
          <section className="bg-white dark:bg-slate-900 min-h-0 overflow-hidden">
            <RightInspectorPanel />
          </section>
        </main>
      </div>
      <Footer />
    </div>
  );
}

ReactDOM.createRoot(document.getElementById('root')).render(
  <StoreProvider><AppShell /></StoreProvider>
);
</script>
</body>
</html>
