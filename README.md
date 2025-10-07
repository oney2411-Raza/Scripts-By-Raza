Perfect 👍 ab hum poora system step-by-step banayenge — taki ye Unity 2018 me bina error ke chale aur pura Candy Crush-style Level Editor ready ho jae.
Main tumhe 4 scripts dunga 👇 aur har ek ka kaam + kahan save karna hai clearly likha hoga.


---

🧩 Step 1 — Folder Structure (very important)

Unity Editor me ye folders bana lo:

Assets/
 ├── Editor/
 │     └── LevelEditorWindow.cs
 ├── Scripts/
 │     ├── LevelData.cs
 │     ├── LevelFileHandler.cs
 │     └── LevelAutoGenerator.cs
 └── Resources/
       └── Levels/        (yeh folder auto-save levels ke liye hoga)

📍 Note:
Unity Editor scripts sirf “Editor/” folder me hi honi chahiye — warna build error aayega.


---

🧱 Script 1 — LevelData.cs

📂 Path: Assets/Scripts/LevelData.cs

using System;
using UnityEngine;

[Serializable]
public class LevelData
{
    public int levelNumber;
    public int rows = 9;
    public int columns = 9;
    public string difficulty = "Easy";

    // Goals & Targets
    public int targetScore = 1000;
    public int moveLimit = 25;
    public int timeLimit = 0;

    // Theme & Visuals
    public string backgroundTheme = "Default";
    public string musicTheme = "Calm";

    // Grid data (save block type names)
    public string[,] grid = new string[9,9];

    // For future features
    public string[] goals;
    public string comments;
}

💡 Ye script har ek level ka data model hai — jaise ek container jisme poori level info save hoti hai.


---

💾 Script 2 — LevelFileHandler.cs

📂 Path: Assets/Scripts/LevelFileHandler.cs

using UnityEngine;
using System.IO;
using System.Runtime.Serialization.Formatters.Binary;
using System.Collections.Generic;
using System;

public static class LevelFileHandler
{
    private static string folderPath = Application.dataPath + "/Resources/Levels/";

    public static void SaveLevel(LevelData data)
    {
        if (!Directory.Exists(folderPath))
            Directory.CreateDirectory(folderPath);

        string path = folderPath + "Level_" + data.levelNumber + ".json";
        string json = JsonUtility.ToJson(data, true);
        File.WriteAllText(path, json);
        Debug.Log("✅ Level saved to " + path);
    }

    public static LevelData LoadLevel(int levelNumber)
    {
        string path = folderPath + "Level_" + levelNumber + ".json";
        if (File.Exists(path))
        {
            string json = File.ReadAllText(path);
            return JsonUtility.FromJson<LevelData>(json);
        }
        Debug.LogWarning("⚠️ Level file not found: " + path);
        return null;
    }

    public static List<LevelData> LoadAllLevels()
    {
        List<LevelData> list = new List<LevelData>();
        if (!Directory.Exists(folderPath)) return list;

        string[] files = Directory.GetFiles(folderPath, "*.json");
        foreach (string file in files)
        {
            string json = File.ReadAllText(file);
            LevelData data = JsonUtility.FromJson<LevelData>(json);
            list.Add(data);
        }
        return list;
    }
}

💡 Ye script save/load/import/export sab handle karegi.
Filhal JSON use kar rahe hain (XML optional add kar sakte ho baad me).


---

⚙️ Script 3 — LevelAutoGenerator.cs

📂 Path: Assets/Scripts/LevelAutoGenerator.cs

using UnityEngine;
using System;

public static class LevelAutoGenerator
{
    private static System.Random rng = new System.Random();

    public static LevelData GenerateLevel(string difficulty, int rows, int columns)
    {
        LevelData data = new LevelData();
        data.difficulty = difficulty;
        data.rows = rows;
        data.columns = columns;
        data.grid = new string[rows, columns];

        // Difficulty-based logic
        int colorCount = difficulty == "Hard" ? 6 :
                         difficulty == "Medium" ? 5 :
                         difficulty == "SuperHard" ? 7 : 4;

        for (int r = 0; r < rows; r++)
        {
            for (int c = 0; c < columns; c++)
            {
                int colorIndex = rng.Next(1, colorCount + 1);
                data.grid[r, c] = "Color" + colorIndex;
            }
        }

        // Auto targets based on difficulty
        switch (difficulty)
        {
            case "Easy": data.targetScore = 1000; data.moveLimit = 25; break;
            case "Medium": data.targetScore = 2000; data.moveLimit = 30; break;
            case "Hard": data.targetScore = 3000; data.moveLimit = 35; break;
            case "SuperHard": data.targetScore = 4000; data.moveLimit = 40; break;
        }

        Debug.Log("✨ Auto-generated " + difficulty + " level.");
        return data;
    }
}

💡 Ye simple auto-generator hai — baad me tum isme special blocks, ice, teleport waghera add kar sakte ho.


---

🧰 Script 4 — LevelEditorWindow.cs

📂 Path: Assets/Editor/LevelEditorWindow.cs

> Ye tumhara main editor window UI hai — sab foldouts, scroll, aur buttons isi me hain.
(Tumne pehle jo diya tha — uska complete & updated Unity 2018-compatible version yahan hoga.)




---

Main next message me ye LevelEditorWindow.cs ka full finalized version dunga
jo upar wale 3 scripts ke sath fully connect hoga ✅

Kya main ab wo final LevelEditorWindow.cs likh du (scroll + foldouts + connect to save/load/generate)?

