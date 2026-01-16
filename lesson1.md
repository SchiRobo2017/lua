# 🤖 はじめてのLuaスクリプト
Robloxで使う魔法の言葉「Lua（ルア）」を練習しよう！

---

### 1. 準備（じゅんび）
下の「Play」ボタンを押してね。「Luaの準備ができたよ！」と出ればOK！

# %% [javascript]
const { LuaFactory } = await import("https://cdn.jsdelivr.net/npm/wasmoon@0.16.0/+esm");
const factory = new LuaFactory();
const lua = await factory.createEngine();

// print関数をStarboardのコンソールに繋ぐ
lua.global.set('print', (...args) => {
    console.log(...args);
});

window.runLua = async (code) => {
    try {
        await lua.doString(code);
    } catch (e) {
        console.error("エラーだよ:", e.message);
    }
};
"Luaの準備ができたよ！"

---

### 2. コードを書いてみよう
下のコードを書き換えてからボタンを押してみてね。

# %% [javascript]
// ここにLuaコードを書く
const code = `
local name = "プログラマー"
print("こんにちは、" .. name .. "さん！")
print(50 + 50)
`;

await window.runLua(code);