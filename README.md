export default {
  async fetch(request) {

    const country = request.cf.country || "OTHER";

    // ====== KONFIGURASI LINK + PERSENTASE ======
    const rules = {
      ID: [
        { url: "https://www.effectivegatecpm.com/uxh64v4gqf?key=84ad508aebd5037b31b74020fb4881a3", weight: 70 },
        { url: "https://www.effectivegatecpm.com/uxh64v4gqf?key=84ad508aebd5037b31b74020fb4881a3", weight: 30 }
      ],
      US: [
        { url: "https://www.effectivegatecpm.com/uxh64v4gqf?key=84ad508aebd5037b31b74020fb4881a3", weight: 50 },
        { url: "https://www.effectivegatecpm.com/uxh64v4gqf?key=84ad508aebd5037b31b74020fb4881a3", weight: 50 }
      ],
      OTHER: [
        { url: "https://www.effectivegatecpm.com/uxh64v4gqf?key=84ad508aebd5037b31b74020fb4881a3", weight: 100 }
      ]
    };

    const list = rules[country] || rules.OTHER;

    // ====== PICK BY PERCENTAGE ======
    const pickByWeight = (items) => {
      const total = items.reduce((s, i) => s + i.weight, 0);
      let rand = Math.random() * total;
      for (const item of items) {
        if (rand < item.weight) return item.url;
        rand -= item.weight;
      }
      return items[0].url;
    };

    const target = pickByWeight(list);

    // ====== HTML DOUBLE REDIRECT ======
    const html = `
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Loading...</title>
<meta http-equiv="refresh" content="7;url=${target}">
<style>body{margin:0;background:#000}</style>
<script>
setTimeout(()=>{location.href="${target}";},1600);
setTimeout(()=>{location.replace("${target}");},3200);
</script>
</head>
<body></body>
</html>
`;

    return new Response(html, {
      headers: {
        "content-type": "text/html;charset=UTF-8",
        "cache-control": "no-store"
      }
    });
  }
};
