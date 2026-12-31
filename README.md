# New-year2027
<!DOCTYPE html>
<html>
<head>
    <title>New Year 2027 Wish</title>
    <style>
        body {
            background-color: #ffe6f2; /* Light pink background */
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 80px;
        }

        .box {
            background-color: white;
            width: 350px;
            margin: auto;
            padding: 25px;
            border: 3px solid #ff4da6;
            border-radius: 15px;
        }

        h1 {
            color: #e60073;
            font-size: 26px;
        }

        p {
            color: #333333;
            font-size: 16px;
            line-height: 1.5;
            min-height: 80px;
        }

        button {
            background-color: #ff4da6;
            color: white;
            border: none;
            padding: 10px 20px;
            font-size: 16px;
            border-radius: 8px;
            cursor: pointer;
        }

        button:hover {
            background-color: #cc0066;
        }
    </style>
</head>
<body>

    <div class="box">
        <h1>✨ Welcome 2027! ✨</h1>
        
        <p id="wish">
            Wishing you 365 days of good vibes, zero drama, and endless reasons to smile! 🥂
        </p>

        <button onclick="changeWish()">Next Line 👉</button>
    </div>

    <script>
        // List of beautiful and funny lines (without using the word "Happy")
        var lines = [
            "Wishing you 365 days of good vibes, zero drama, and endless reasons to smile! 🥂",
            "May your coffee be strong, your eyeliner be even, and your bank account grow fast in 2027! ☕✨",
            "Another year of us laughing at our own jokes and surviving life's chaos together. Stay iconic! 💃",
            "Sending you a year full of glowing skin, spontaneous trips, and people who appreciate your magic. 🌟",
            "New year, same crazy you! May 2027 give you extra patience for dealing with me. 😂❤️"
        ];

        var i = 0;

        function changeWish() {
            i = i + 1;
            
            // Agar list khatam ho jaye toh wapas shuru se dikhaye
            if (i >= lines.length) {
                i = 0;
            }

            document.getElementById("wish").innerHTML = lines[i];
        }
    </script>

</body>
</html>
