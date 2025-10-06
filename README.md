# piskvorky
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Piškvorky vs Chytrý Bot</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            background-color: #f0f0f0;
        }
        
        h1 {
            color: #333;
            margin-bottom: 20px;
        }
        
        #game {
            border: 2px solid #333;
            background-color: white;
            margin: 20px 0;
        }
        
        .row {
            display: flex;
        }
        
        .cell {
            width: 100px;
            height: 100px;
            border: 1px solid #333;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 36px;
            font-weight: bold;
            cursor: pointer;
            background-color: white;
            transition: background-color 0.2s;
        }
        
        .cell:hover {
            background-color: #e0e0e0;
        }
        
        #status {
            font-size: 18px;
            font-weight: bold;
            margin: 20px 0;
            color: #333;
        }
        
        button {
            font-size: 16px;
            padding: 10px 20px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.2s;
        }
        
        button:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>
    <h1>Piškvorky vs Chytrý Bot</h1>
    <div id="status">Jsi na tahu!</div>
    <div id="game"></div>
    <button onclick="restart()">Nová hra</button>
    
    <script src="piskvorky.js"></script>
</body>
</html>
