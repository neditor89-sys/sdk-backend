const express = require("express");

const app = express();

const PORT = process.env.PORT || 10000;

app.get("/", (req, res) => {
  res.json({
    service: "SDK Recharge",
    status: "online"
  });
});

app.get("/health", (req, res) => {
  res.send("OK");
});

app.listen(PORT, "0.0.0.0", () => {
  console.log("SDK Recharge backend démarré");
  console.log("Port :", PORT);
});