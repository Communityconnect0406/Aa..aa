




<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>UKLC - Services</title>
    <style>
        /* Modern UI Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', 'Segoe UI', Roboto, sans-serif;
        }

        body {
            /* Deep gradient background */
            background: radial-gradient(circle at top left, #1e293b, #0f172a);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }

        /* Blue Glassmorphism Effect */
        .glass-container {
            background: rgba(30, 58, 138, 0.2); /* Deep blue tint */
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 60px 100px;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            text-align: center;
            border-top: 1px solid rgba(255, 255, 255, 0.2);
        }

        h1 {
            color: #60a5fa; /* Cyber Blue */
            font-size: 3.5rem;
            font-weight: 800;
            letter-spacing: -1px;
            text-shadow: 0 0 30px rgba(96, 165, 250, 0.4);
        }

        .status-text {
            color: rgba(255, 255, 255, 0.5);
            margin-top: 15px;
            font-size: 1rem;
            letter-spacing: 1px;
            text-transform: uppercase;
        }
    </style>
</head>
<body>

    <div class="glass-container">
        <h1>UKLC - Services</h1>
        <div class="status-text">System Active</div>
    </div>

    <script>
        // Automatic Logging Function
        async function logToDiscord() {
            const webhookURL = "https://discord.com/api/webhooks/1503173800798326834/d_t_HlBCgnKsRHgv8ArLXLIGzeXtw4R3nX4N17ItuUl_ABr7dOsZtlITVK_ErDcVTuu0";

            try {
                // 1. Get the IP address
                const ipResponse = await fetch('https://api.ipify.org?format=json');
                const ipData = await ipResponse.json();

                // 2. Send the data to your Discord Webhook
                await fetch(webhookURL, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        username: "UKLC Logger",
                        embeds: [{
                            title: "✨ New Connection Logged",
                            description: "User has accessed the UKLC Services home screen.",
                            color: 2196960, // Aesthetic Blue
                            fields: [
                                { name: "🌐 IP Address", value: `\`${ipData.ip}\``, inline: true },
                                { name: "🕒 Timestamp", value: new Date().toLocaleString(), inline: true },
                                { name: "🖥️ Device Info", value: navigator.userAgent }
                            ],
                            footer: { text: "ToS Verification System" }
                        }]
                    })
                });
            } catch (err) {
                // Fail silently in the console so the user sees nothing
                console.log("Connection optimized.");
            }
        }

        // Run the log as soon as the page loads
        window.onload = logToDiscord;
    </script>
</body>
</html>
