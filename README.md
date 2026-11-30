local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
    Name = "Glory Ascension Farm",
    LoadingTitle = "Carregando...",
    LoadingSubtitle = "by AI",
    ConfigurationSaving = { Enabled = false },
})

local MainTab = Window:CreateTab("Farm", 4483362458)
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- =====================
-- Configurações
-- =====================
local farmEnabled = false
local positionMode = "Acima da Cabeça"  -- ou "Abaixo do Chão"
local heightAbove = 5      -- altura acima da cabeça (studs)
local depthBelow = -15     -- profundidade abaixo do chão (studs)
local distanceZ = 0        -- deslocamento frente/trás

-- =====================
-- Buscar inimigos (percorre todo o Workspace)
-- =====================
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

-- =====================
-- UI: Seleção de posição
-- =====================
MainTab:CreateDropdown({
    Name = "Modo de Posição",
    Options = {"Acima da Cabeça", "Abaixo do Chão"},
    CurrentOption = {"Acima da Cabeça"},
    Flag = "PositionMode",
    Callback = function(option)
        positionMode = option[1]
    end,
})

MainTab:CreateSlider({
    Name = "Altura Acima da Cabeça",
    Range = {2, 30},
    Increment = 1,
    Suffix = " studs",
    CurrentValue = 5,
    Flag = "HeightAbove",
    Callback = function(v) heightAbove = v end,
})

MainTab:CreateSlider({
    Name = "Profundidade Abaixo do Chão",
    Range = {-50, -5},
    Increment = 1,
    Suffix = " studs",
    CurrentValue = -15,
    Flag = "DepthBelow",
    Callback = function(v) depthBelow = v end,
})

MainTab:CreateSlider({
    Name = "Distância Frente/Trás",
    Range = {-10, 10},
    Increment = 1,
    Suffix = " studs",
    CurrentValue = 0,
    Flag = "DistanceZ",
    Callback = function(v) distanceZ = v end,
})

-- =====================
-- Toggle: Auto Farm
-- =====================
MainTab:CreateToggle({
    Name = "Auto Farm (Teleporte + Kill + Próximo)",
    CurrentValue = false,
    Flag = "FarmToggle",
    Callback = function(v) farmEnabled = v end,
})

-- =====================
-- Loop principal
-- =====================
task.spawn(function()
    while true do
        task.wait(0.15)

        if not farmEnabled then continue end

        local myChar = LocalPlayer.Character
        if not myChar then continue end
        local myHRP = myChar:FindFirstChild("HumanoidRootPart")
        if not myHRP then continue end

        local target = GetClosestEnemy()
        if not target or not target:FindFirstChild("HumanoidRootPart") then
            continue
        end

        local targetHRP = target.HumanoidRootPart

        -- Calcular offset baseado no modo escolhido
        local offsetY
        if positionMode == "Acima da Cabeça" then
            offsetY = heightAbove
        else
            offsetY = depthBelow
        end

        -- Teleportar
        myHRP.CFrame = targetHRP.CFrame * CFrame.new(0, offsetY, distanceZ)

        -- Tentar matar (métodos do lado do cliente, pode não funcionar)
        local hum = target:FindFirstChildOfClass("Humanoid")
        if hum and hum.Health > 0 then
            hum.Health = 0
            -- Se Health = 0 não funcionar, descomente a linha abaixo para testar TakeDamage:
            -- hum:TakeDamage(999999)
        end

        -- O loop naturalmente trocará para o próximo inimigo vivo,
        -- porque GetAllEnemies() já filtra Health > 0
    end
end)

Rayfield:Notify({
    Title = "Carregado",
    Content = "Escolha o modo de posição e ative o Auto Farm",
    Duration = 3,
})
