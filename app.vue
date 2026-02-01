<template>
    <div>
        <h1>P2P</h1>

        <div style="display: flex; gap: 15px">
            <!-- КОМПЬЮТЕР 1 -->
            <div style="flex: 1; border: 2px solid blue; padding: 10px">
                <h3>💻 КОМПЬЮТЕР 1</h3>
                <button @click="startComputer1">1. Создать</button>
                <button @click="resetComputer1">🔄 Сброс</button>

                <div :class="['status', computer1.connected ? 'connected' : 'disconnected']">Статус: {{ status1 }}</div>
                <div class="debug">
                    <div v-for="(msg, index) in debug.debug1" :key="index" :class="msg.type">{{ msg.text }}</div>
                </div>

                <strong>OFFER (отправьте на Компьютер 2):</strong><br />
                <textarea rows="3" readonly v-model="offer1"></textarea><br />
                <button @click="copyText(offer1)">📋 Копировать OFFER</button>

                <strong>Вставить ANSWER от Компьютера 2:</strong><br />
                <textarea rows="3" placeholder="Вставьте ANSWER здесь..." v-model="answerInput1"></textarea><br />
                <button @click="applyAnswer1">🔗 Применить ANSWER</button>
            </div>

            <!-- КОМПЬЮТЕР 2 -->
            <div style="flex: 1; border: 2px solid green; padding: 10px">
                <h3>📱 КОМПЬЮТЕР 2</h3>
                <button @click="resetComputer2">🔄 Сброс</button>

                <div :class="['status', computer2.connected ? 'connected' : 'disconnected']">Статус: {{ status2 }}</div>

                <div class="debug">
                    <div v-for="(msg, index) in debug.debug2" :key="index" :class="msg.type">{{ msg.text }}</div>
                </div>

                <strong>Вставить OFFER от Компьютера 1:</strong><br />
                <textarea rows="3" placeholder="Вставьте OFFER здесь..." v-model="offerInput2"></textarea><br />
                <button @click="startComputer2">2. Принять</button>

                <strong>ANSWER (отправьте обратно на Компьютер 1):</strong><br />
                <textarea rows="3" readonly v-model="answer2"></textarea><br />
                <button @click="copyText(answer2)">📋 Копировать ANSWER</button>
            </div>
        </div>

        <!-- ЧАТ -->
        <div style="margin-top: 20px; border: 2px solid purple; padding: 15px">
            <h3>💬 ЧАТ</h3>
            <div class="chat" ref="chat">
                <div v-for="(msg, index) in chatMessages" :key="index" :style="chatStyle(msg.type)">
                    <strong>[{{ msg.time }}]</strong> {{ msg.text }}
                </div>
            </div>
            <input v-model="messageInput" style="width: 70%; padding: 5px" placeholder="Сообщение..." />
            <button @click="sendMessage">📤 Отправить</button>
            <div :class="['status', globalConnected ? 'connected' : 'disconnected']">
                Общий статус: {{ globalStatus }}
            </div>
        </div>

        <button @click="autoConnect">🧪 Автоподключение</button>
    </div>
</template>

<script setup>
import { ref, reactive, onMounted } from "vue";
// import SimplePeer from "simple-peer";
// Убираем: import SimplePeer from 'simple-peer';
// Вместо этого используем глобальную переменную, которая уже есть благодаря CDN:
const SimplePeer = window.SimplePeer;
// ---------- STATE ----------
const computer1 = reactive({
    peer: null,
    connected: false,
    iceCandidates: [],
    answerApplied: false,
});
const computer2 = reactive({
    peer: null,
    connected: false,
    iceCandidates: [],
    offerApplied: false,
});

const activePeer = ref(null);
const offer1 = ref("");
const answer2 = ref("");
const answerInput1 = ref("");
const offerInput2 = ref("");
const status1 = ref("Ожидание");
const status2 = ref("Ожидание");
const globalStatus = ref("Не подключено");
const globalConnected = ref(false);
const chatMessages = ref([]);
const messageInput = ref("");
const chat = ref(null);

// ---------- HELPERS ----------
const debug = reactive({
    debug1: [],
    debug2: [],
});
const log = (num, message, type = "") => {
    const entry = { text: `[${new Date().toLocaleTimeString().substring(0, 8)}] ${message}`, type };
    if (num === 1) debug.debug1.push(entry);
    else debug.debug2.push(entry);
    console.log(`Computer${num}:`, message);
};

const updateStatus = (num, message, connected = false) => {
    if (num === 1) {
        status1.value = message;
        computer1.connected = connected;
    } else {
        status2.value = message;
        computer2.connected = connected;
    }
};

const updateGlobalStatus = (message, connected = false) => {
    globalStatus.value = message;
    globalConnected.value = connected;
};

const addChatMessage = (text, type) => {
    chatMessages.value.push({
        text,
        type,
        time: new Date().toLocaleTimeString().substring(0, 8),
    });
    nextTick(() => {
        chat.value.scrollTop = chat.value.scrollHeight;
    });
};

const chatStyle = (type) => {
    return {
        margin: "5px 0",
        padding: "5px",
        borderRadius: "5px",
        background: type === "system" ? "#FFF3CD" : type === "their" ? "#F5F5F5" : "#E3F2FD",
        textAlign: type === "their" ? "left" : "right",
    };
};

const copyText = (text) => {
    if (!text.trim()) {
        alert("Сначала создайте данные!");
        return;
    }
    navigator.clipboard.writeText(text).then(() => alert("✅ Скопировано!"));
};

// ---------- PEER HANDLERS ----------
const setupPeerHandlers = (computer, num) => {
    const peer = computer.peer;
    peer.on("signal", (data) => {
        if (data.type === "offer") {
            log(num, "✅ OFFER создан!", "success");
            if (num === 1) offer1.value = JSON.stringify(data, null, 2);
            updateStatus(num, "OFFER готов. Отправьте на другой компьютер");
        }
        if (data.type === "answer") {
            log(num, "✅ ANSWER создан!", "success");
            if (num === 2) answer2.value = JSON.stringify(data, null, 2);
            updateStatus(num, "ANSWER готов. Отправьте на другой компьютер");
        }
        if (data.type === "candidate") {
            computer.iceCandidates.push(data);
        }
    });

    peer.on("connect", () => {
        log(num, "🎉 СОЕДИНЕНИЕ УСТАНОВЛЕНО!", "success");
        computer.connected = true;
        activePeer.value = peer;
        updateStatus(num, "✅ Подключено!", true);
        updateGlobalStatus("✅ P2P соединение установлено!", true);
        addChatMessage(`Система: Компьютер ${num} подключен`, "system");

        setTimeout(() => {
            if (peer.connected) peer.send(`Привет от Компьютера ${num}!`);
        }, 500);
    });

    peer.on("data", (data) => {
        addChatMessage(`Компьютер ${num === 1 ? 2 : 1}: ${data.toString()}`, "their");
    });

    peer.on("error", (err) => {
        log(num, "❌ Ошибка: " + err.message, "error");
        updateStatus(num, "Ошибка: " + err.message, false);
    });

    peer.on("close", () => {
        computer.connected = false;
        log(num, "🔒 Соединение закрыто");
        updateStatus(num, "Соединение закрыто", false);
    });
};

// ---------- COMPUTER ACTIONS ----------
const startComputer1 = () => {
    log(1, "🚀 Создаю инициатора...");
    if (computer1.peer) computer1.peer.destroy();
    computer1.iceCandidates = [];
    computer1.peer = new SimplePeer({ initiator: true, trickle: false, config: { iceServers: [] } });
    setupPeerHandlers(computer1, 1);
    updateStatus(1, "Создание OFFER...");
};

const applyAnswer1 = () => {
    if (!computer1.peer) {
        alert("Сначала создайте соединение на Компьютере 1!");
        return;
    }
    if (computer1.connected) {
        alert("Уже подключено!");
        return;
    }
    if (!answerInput1.value.trim()) {
        alert("Вставьте ANSWER от Компьютера 2!");
        return;
    }
    try {
        const data = JSON.parse(answerInput1.value);
        if (data.type !== "answer") {
            alert("Это не ANSWER!");
            return;
        }
        computer1.peer.signal(data);
        computer1.answerApplied = true;
        updateStatus(1, "ANSWER применен. Ожидание ICE кандидатов...");
    } catch (e) {
        log(1, "❌ Ошибка данных: " + e.message, "error");
    }
};

const startComputer2 = () => {
    if (!offerInput2.value.trim()) {
        alert("Вставьте OFFER от Компьютера 1!");
        return;
    }
    try {
        const offerData = JSON.parse(offerInput2.value);
        if (offerData.type !== "offer") {
            alert("Это не OFFER!");
            return;
        }
        if (computer2.peer) computer2.peer.destroy();
        computer2.iceCandidates = [];
        computer2.peer = new SimplePeer({ initiator: false, trickle: false, config: { iceServers: [] } });
        setupPeerHandlers(computer2, 2);
        computer2.peer.signal(offerData);
        computer2.offerApplied = true;
        updateStatus(2, "OFFER применен. Создание ANSWER...");
    } catch (e) {
        alert("Ошибка JSON: " + e.message);
    }
};

const resetComputer1 = () => {
    if (computer1.peer) computer1.peer.destroy();
    computer1.peer = null;
    computer1.connected = false;
    computer1.iceCandidates = [];
    computer1.answerApplied = false;
    offer1.value = "";
    answerInput1.value = "";
    debug.debug1.value = [];
    updateStatus(1, "Сброшено", false);
};

const resetComputer2 = () => {
    if (computer2.peer) computer2.peer.destroy();
    computer2.peer = null;
    computer2.connected = false;
    computer2.iceCandidates = [];
    computer2.offerApplied = false;
    offerInput2.value = "";
    answer2.value = "";
    debug.debug2.value = [];
    updateStatus(2, "Сброшено", false);
};

// ---------- CHAT ----------
const sendMessage = () => {
    if (!messageInput.value.trim()) return;
    if (activePeer.value && activePeer.value.connected) {
        activePeer.value.send(messageInput.value);
        addChatMessage(messageInput.value, "my");
        messageInput.value = "";
    } else alert("Сначала установите соединение!");
};

// ---------- AUTO CONNECT ----------
const autoConnect = async () => {
    resetComputer1();
    resetComputer2();
    startComputer1();
    await new Promise((r) => setTimeout(r, 2000));
    offerInput2.value = offer1.value;
    startComputer2();
    await new Promise((r) => setTimeout(r, 2000));
    answerInput1.value = answer2.value;
    applyAnswer1();
};

onMounted(() => {
    log(1, "Страница загружена");
    log(2, "Страница загружена");
    updateGlobalStatus("Ожидание подключения...");
});
</script>

<style scoped>
.debug {
    font-size: 11px;
    margin: 5px;
    padding: 5px;
    background: #f5f5f5;
    max-height: 150px;
    overflow-y: auto;
}
.error {
    color: red;
}
.success {
    color: green;
}
.chat {
    border: 1px solid #ccc;
    height: 200px;
    overflow-y: auto;
    margin: 10px 0;
    padding: 10px;
}
.status {
    padding: 10px;
    margin: 10px 0;
    border-radius: 5px;
}
.connected {
    background: #d4edda;
    color: #155724;
}
.disconnected {
    background: #f8d7da;
    color: #721c24;
}
textarea {
    width: 100%;
    font-family: monospace;
    font-size: 11px;
}
button {
    margin: 3px;
    padding: 8px 12px;
    cursor: pointer;
}
</style>
