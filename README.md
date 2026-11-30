local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
    Name = "Glory Ascension - Farm & Aura",
    LoadingTitle = "Carregando...",
    LoadingSubtitle = "by AI",
    ConfigurationSaving = { Enabled = false },
})

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")

-- =====================
-- Configurações globais
-- =====================
local autoFarmEnabled = false
local killAuraEnabled = false
local positionMode = "Acima da Cabeça"
local heightAbove = 5
local depthBelow = -15
local auraRange = 30

-- =====================
-- Aba 1: Auto Farm
-- =====================
local FarmTab = Window:CreateTab("Auto Farm", 4483362458)

FarmTab:CreateSection("Posição do Personagem")

FarmTab:CreateDropdown({
    Name = "Modo de Posição",
    Options = {"Acima da Cabeça", "Abaixo do Chão"},
    CurrentOption = {"Acima da Cabeça"},
    Flag = "PositionMode",
    Callback = function(option)
        positionMode = option[1]
    end,
})

FarmTab:CreateSlider({
    Name = "Altura Acima da Cabeça",
    Range = {2, 30},
    Increment = 1,
    Suffix = " studs",
    CurrentValue = 5,
    Flag = "HeightAbove",
    Callback = function(v) heightAbove = v end,
})

FarmTab:CreateSlider({
    Name = "Profundidade Abaixo do Chão",
    Range = {-50, -5},
    Increment = 1,
    Suffix = " studs",
    CurrentValue = -15,
    Flag = "DepthBelow",
    Callback = function(v) depthBelow = v end,
})

FarmTab:CreateSection("Auto Farm")

FarmTab:CreateToggle({
    Name = "Ativar Auto Farm",
    CurrentValue = false,
    Flag = "FarmToggle",
    Callback = function(v) autoFarmEnabled = v end,
})

-- =====================
-- Aba 2: Kill Aura
-- =====================
local AuraTab = Window:CreateTab("Kill Aura", 4483362458)

AuraTab:CreateSection("Configurações da Aura")

AuraTab:CreateSlider({
    Name = "Raio da Aura",
    Range = {10, 100},
    Increment = 5,
    Suffix = " studs",
    CurrentValue = 30,
    Flag = "AuraRange",
    Callback = function(v) auraRange = v end,
})

AuraTab:CreateToggle({
    Name = "Ativar Kill Aura",
    CurrentValue = false,
    Flag = "AuraToggle",
    Callback = function(v) killAuraEnabled = v end,
})

-- =====================
-- Funções utilitárias
-- =====================

-- Encontra todos os inimigos vivos (modelos com Humanoid e HumanoidRootPart)
local function GetAllEnemies()
    local enemies = {}
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("Model") and obj ~= LocalPlayer.Character then
            local hum = obj:FindFirstChildOfClass("Humanoid")
            local hrp = obj:FindFirstChild("HumanoidRootPart")
            if hum and hrp and hum.Health > 0 then
                if not Players:GetPlayerFromCharacter(obj) then
                    table.insert(enemies, obj)
                end
            end
        end
    end
    return enemies
end

-- Encontra o inimigo mais próximo
local function GetClosestEnemy()
    local myChar = LocalPlayer.Character
    if not myChar then return nil end
    local myHRP = myChar:FindFirstChild("HumanoidRootPart")
    if not myHRP then return nil end

    local closest, minDist = nil, math.huge
    for _, enemy in pairs(GetAllEnemies()) do
        local eHRP = enemy:FindFirstChild("HumanoidRootPart")
        if eHRP then
            local dist = (eHRP.Position - myHRP.Position).Magnitude
            if dist < minDist then
                minDist = dist
                closest = enemy
            end
        end
    end
    return closest
end

-- Mata um inimigo (método do lado do cliente)
local function KillEnemy(enemy)
    local hum = enemy:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health > 0 then
        hum.Health = 0
        -- Se Health = 0 não funcionar, descomente a linha abaixo:
        -- hum:TakeDamage(999999)
    end
end

-- =====================
-- Loop do Auto Farm (teleporte + matar + próximo alvo)
-- =====================
task.spawn(function()
    while true do
        task.wait(0.15)
        if not autoFarmEnabled then continue end

        local myChar = LocalPlayer.Character
        if not myChar then continue end
        local myHRP = myChar:FindFirstChild("HumanoidRootPart")
        if not myHRP then continue end

        local target = GetClosestEnemy()
        if not target or not target:FindFirstChild("HumanoidRootPart") then
            continue
        end

        local targetHRP = target.HumanoidRootPart

        -- Calcula a posição baseada no modo escolhido
        local offsetY = (positionMode == "Acima da Cabeça") and heightAbove or depthBelow
        myHRP.CFrame = targetHRP.CFrame * CFrame.new(0, offsetY, 0)

        -- Tenta matar
        KillEnemy(target)
        -- O loop naturalmente troca de alvo porque GetAllEnemies() filtra Health > 0
    end
end)

-- =====================
-- Loop do Kill Aura (dano automático em área)
-- =====================
task.spawn(function()
    while true do
        task.wait(0.1)
        if not killAuraEnabled then continue end

        local myChar = LocalPlayer.Character
        if not myChar then continue end
        local myHRP = myChar:FindFirstChild("HumanoidRootPart")
        if not myHRP then continue end

        for _, enemy in pairs(GetAllEnemies()) do
            local eHRP = enemy:FindFirstChild("HumanoidRootPart")
            if eHRP then
                local dist = (eHRP.Position - myHRP.Position).Magnitude
                if dist <= auraRange then
                    KillEnemy(enemy)
                end
            end
        end
    end
end)

-- =====================
-- Tecla T: atalho para Auto Farm
-- =====================
game:GetService("UserInputService").InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == Enum.KeyCode.T then
        autoFarmEnabled = not autoFarmEnabled
        if Rayfield.Flags and Rayfield.Flags.FarmToggle ~= nil then
            Rayfield.Flags.FarmToggle:Set(autoFarmEnabled)
        end
        Rayfield:Notify({Title = "Auto Farm (T)", Content = autoFarmEnabled and "Ativado" or "Desativado", Duration = 1.5})
    end
end)

Rayfield:Notify({
    Title = "Carregado",
    Content = "Configure o Auto Farm e a Kill Aura nas abas",
    Duration = 3,
})
