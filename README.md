# market
// Crypto Hunter price bot for Cloudflare Workers
// Settings (set in Cloudflare, NOT in this file):
//   BOT_TOKEN  (Secret)  - bot token from BotFather
//   CHANNEL    (Variable) - e.g. @cryptohunter1_ai
//   TEST_KEY   (Secret, optional) - any password, lets you test from Safari

const COINS = {
  "Bitcoin (BTC)": "bitcoin",
  "Ethereum (ETH)": "ethereum",
  "BNB": "binancecoin",
  "Solana (SOL)": "solana",
  "Ripple (XRP)": "ripple",
  "Toncoin (TON)": "the-open-network",
};

async function getPrices() {
  const url =
    "https://api.coingecko.com/api/v3/simple/price?ids=" +
    Object.values(COINS).join(",") +
    "&vs_currencies=usd&include_24hr_change=true";
  const r = await fetch(url, { headers: { "User-Agent": "cryptohunter-bot" } });
  if (!r.ok) throw new Error("CoinGecko error " + r.status);
  return r.json();
}

function buildMessage(data) {
  const lines = ["📊 قیمت لحظه‌ای ارزهای دیجیتال", ""];
  for (const [name, id] of Object.entries(COINS)) {
    const info = data[id];
    if (!info) continue;
    const price = info.usd.toLocaleString("en-US", {
      minimumFractionDigits: 2,
      maximumFractionDigits: 2,
    });
    const change = info.usd_24h_change || 0;
    const arrow = change >= 0 ? "🟢" : "🔴";
    const sign = change >= 0 ? "+" : "";
    lines.push(`${arrow} ${name}: $${price}  (${sign}${change.toFixed(2)}%)`);
  }
  lines.push("", "تغییرات ۲۴ ساعت گذشته");
  return lines.join("\n");
}

async function postToChannel(env) {
  const text = buildMessage(await getPrices());
  const r = await fetch(
    `https://api.telegram.org/bot${env.BOT_TOKEN}/sendMessage`,
    {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ chat_id: env.CHANNEL, text }),
    }
  );
  return r.status + " " + (await r.text()).slice(0, 200);
}

export default {
  // Runs automatically on the schedule (cron trigger)
  async scheduled(event, env, ctx) {
    ctx.waitUntil(postToChannel(env).then(console.log).catch(console.error));
  },

  // Open https://YOUR-WORKER-URL/?key=TEST_KEY in Safari to test
  async fetch(request, env) {
    const key = new URL(request.url).searchParams.get("key");
    if (env.TEST_KEY && key === env.TEST_KEY) {
      try {
        return new Response(await postToChannel(env));
      } catch (e) {
        return new Response("Error: " + e.message, { status: 500 });
      }
    }
    return new Response("Crypto Hunter bot is running.");
  },
};
