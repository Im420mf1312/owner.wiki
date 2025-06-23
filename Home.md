
// Überarbeitete Version mit Buttons: Start, Mission, Shop und Boss-Loot
using UnityEngine;
using UnityEngine.UI;
using System.Collections.Generic;

public class GameUIManager : MonoBehaviour
{
    public Button startButton;
    public Button missionButton;
    public Button shopButton;
    public Text coinText;
    public Dropdown missionDropdown;
    public Text lootText;

    private void Start()
    {
        startButton.onClick.AddListener(OnStartClicked);
        missionButton.onClick.AddListener(OnMissionClicked);
        shopButton.onClick.AddListener(OnShopClicked);

        SetupMissionDropdown();
        Game.Instance.Init();
        UpdateCoinUI();
    }

    void SetupMissionDropdown()
    {
        missionDropdown.ClearOptions();
        var options = new List<string> {"Casual 5v5", "Hard 5v5", "Boss Hunt"};
        missionDropdown.AddOptions(options);
    }

    void OnStartClicked()
    {
        Debug.Log("Spiel gestartet.");
        Game.Instance.CollectDailyBonus();
        UpdateCoinUI();
    }

    void OnMissionClicked()
    {
        string selected = missionDropdown.options[missionDropdown.value].text;
        Debug.Log($"Mission ausgewählt: {selected}");
        string loot = Game.Instance.StartMission(selected);
        UpdateCoinUI();
        if (!string.IsNullOrEmpty(loot)) lootText.text = "Loot: " + loot;
    }

    void OnShopClicked()
    {
        Debug.Log("Shop geöffnet.");
    }

    void UpdateCoinUI()
    {
        coinText.text = "Coins: " + Game.Instance.coins.ToString();
    }
}

class Traits {
    public float damage;
    public float heal;
    public string buffType;
    public float buffValue;
    public int guardians;
    public bool stealth;
    public bool revive;
    public float reviveDelay;
    public bool revealEnemies;
}

class CharacterData {
    public string name;
    public string description;
    public Traits traits;
    public int level = 1;
}

class WorldRegion {
    public string name;
    public string type;
    public string size;
}

class WorldMapData {
    public string name = "Terra Vastum";
    public WorldRegion[] regions;
}

class Game {
    public static Game Instance = new Game();
    public string title = "Legends of Terra";
    public string platform = "Mobile";
    public string genre = "Open World Action RPG";
    public int maxLevel = 999;
    public string difficulty = "Medium";

    public CharacterData[] characters;
    public WorldMapData map;
    public int gameTick = 0;
    public int coins = 0;
    private bool dailyCollected = false;

    public void Init() {
        LoadCharacters();
        CreateWorldMap();
        CreateStoryActs();
        StartGameLoop();
    }

    void LoadCharacters() {
        characters = new CharacterData[] {
            new CharacterData {
                name = "Macht",
                description = "Herrscher mit hoher Heilung",
                traits = new Traits { damage = 0.15f, heal = 1.0f }
            },
            new CharacterData {
                name = "PEPO",
                description = "Psycho mit Zeitkraft",
                traits = new Traits { buffType = "Time Power", buffValue = 0.12f }
            }
        };
    }

    void CreateWorldMap() {
        map = new WorldMapData {
            name = "Terra Vastum",
            regions = new WorldRegion[] {
                new WorldRegion { name = "Greenvale", type = "Forest", size = "large" },
                new WorldRegion { name = "Ironpeak", type = "Mountain", size = "very large" },
                new WorldRegion { name = "Dune Hollow", type = "Desert", size = "large" },
                new WorldRegion { name = "Skyreach", type = "Floating Islands", size = "medium" }
            }
        };
    }

    void CreateStoryActs() {}

    void StartGameLoop() {
        Debug.Log($"Spiel gestartet in Welt: {map.name}");
    }

    public string StartMission(string type)
    {
        int botHP = 100;
        int earnedCoins = 200 * 2;
        string loot = "";

        if (type == "Hard 5v5") botHP = 165;
        else if (type == "Boss Hunt") {
            botHP = 500;
            earnedCoins = 200 * 3;
            loot = GenerateLoot();
        }

        coins += earnedCoins;
        Debug.Log($"{type} gestartet. Gegner-HP: {botHP}. Team-Modus: 5 vs 5. Belohnung: {earnedCoins} Coins");
        return loot;
    }

    string GenerateLoot() {
        string[] common = { "50 Coins", "Power-Up: Speed", "5x Wood", "Basic Skin" };
        string[] rare = { "Epic Sword", "250 Coins", "Character Fragment", "Rescue Drone" };
        string[] legendary = { "Legendary Weapon", "Legendary Skin", "New Character", "MiniMech Unit" };

        int roll = Random.Range(0, 100);
        if (roll < 60) return common[Random.Range(0, common.Length)];
        else if (roll < 90) return rare[Random.Range(0, rare.Length)];
        else return legendary[Random.Range(0, legendary.Length)];
    }

    public void CollectDailyBonus()
    {
        if (!dailyCollected)
        {
            coins += 2000;
            dailyCollected = true;
            Debug.Log("Täglicher Bonus eingesammelt: 2000 Coins");
        }
    }
}
