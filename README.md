-- Carregar biblioteca de UI Rayfield (interface bonita e profissional)
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- Criar janela
local Window = Rayfield:CreateWindow({
    Name = "Teleport & Kill",
    LoadingTitle = "Carregando...",
    LoadingSubtitle = "by AI",
    ConfigurationSaving = {
        Enabled = false,
    },
})

-- Criar aba
local MainTab = Window:CreateTab("Principal", 4483362458) -- Ícone

-- =====================
-- Lógica principal
-- =====================

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- Obter todos os inimigos (Boss / Monstros)
-- Nota: Aqui assume-se que os inimigos estão em workspace.Enemies ou são todos os Models em Workspace exceto o jogador
local function GetAllEnemies()
    local enemies = {}
    
    -- Prioridade 1: Procurar pasta chamada Enemies
    local enemyFolder = workspace:FindFirstChild("Enemies")
    if enemyFolder then
        for _, v in pairs(enemyFolder:GetChildren()) do
            if v:IsA("Model") and v:FindFirstChild("Humanoid") and v:FindFirstChild("HumanoidRootPart") then
                table.insert(enemies, v)
            end
        end
        return enemies
    end
    
    -- Prioridade 2: Se não houver pasta Enemies, percorrer todo o Workspace
    for _, v in pairs(workspace:GetChildren()) do
        if v:IsA("Model") and v ~= LocalPlayer.Character then
            local hum = v:FindFirstChild("Humanoid")
            local hrp = v:FindFirstChild("HumanoidRootPart")
            -- Excluir outros jogadores (se quiser atacar jogadores, remova esta verificação)
            if hum and hrp and hum.Health > 0 and not Players:GetPlayerFromCharacter(v) then
                table.insert(enemies, v)
            end
        end
    end
    
    return enemies
end

-- Encontrar inimigo mais próximo
local function GetClosestEnemy()
    local enemies = GetAllEnemies()
    local myChar = LocalPlayer.Character
    if not myChar then return nil end
    local myHRP = myChar:FindFirstChild("HumanoidRootPart")
    if not myHRP then return nil end
    
    local closest = nil
    local minDist = math.huge
    
    for _, enemy in pairs(enemies) do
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

-- Criar botão
MainTab:CreateButton({
    Name = "T - Teleportar para Inimigo",
    Callback = function()
        local myChar = LocalPlayer.Character
        if not myChar then return end
        local myHRP = myChar:FindFirstChild("HumanoidRootPart")
        if not myHRP then return end
        
        local target = GetClosestEnemy()
        if target then
            local targetHRP = target:FindFirstChild("HumanoidRootPart")
            if targetHRP then
                -- Teleportar para 3 studs à frente do inimigo
                local newCFrame = targetHRP.CFrame * CFrame.new(0, 0, 3)
                myHRP.CFrame = newCFrame
                Rayfield:Notify({
                    Title = "Sucesso",
                    Content = "Teleportado para: " .. target.Name,
                    Duration = 2,
                })
            end
        else
            Rayfield:Notify({
                Title = "Falha",
                Content = "Nenhum inimigo encontrado",
                Duration = 2,
            })
        end
    end,
})

MainTab:CreateButton({
    Name = "Insta Kill (Inimigo Mais Próximo)",
    Callback = function()
        local target = GetClosestEnemy()
        if target then
            local hum = target:FindFirstChild("Humanoid")
            if hum then
                hum.Health = 0
                Rayfield:Notify({
                    Title = "Insta Kill",
                    Content = "Matou: " .. target.Name,
                    Duration = 2,
                })
            end
        else
            Rayfield:Notify({
                Title = "Falha",
                Content = "Nenhum inimigo encontrado",
                Duration = 2,
            })
        end
    end,
})

-- Atalho de teclado: pressionar T para teleportar
game:GetService("UserInputService").InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.T then
        local myChar = LocalPlayer.Character
        if not myChar then return end
        local myHRP = myChar:FindFirstChild("HumanoidRootPart")
        if not myHRP then return end
        
        local target = GetClosestEnemy()
        if target then
            local targetHRP = target:FindFirstChild("HumanoidRootPart")
            if targetHRP then
                myHRP.CFrame = targetHRP.CFrame * CFrame.new(0, 0, 3)
            end
        end
    end
end)
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
    Name = "Auto Farm",
    LoadingTitle = "Carregando...",
    LoadingSubtitle = "by AI",
    ConfigurationSaving = { Enabled = false },
})

local MainTab = Window:CreateTab("Farm", 4483362458)
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- =====================
-- Variáveis configuráveis
-- =====================
local teleportEnabled = false
local distanceZ = 3        -- distância horizontal (positivo = frente, negativo = atrás)
local distanceY = -10      -- profundidade (negativo = embaixo da terra)

-- =====================
-- Buscar inimigos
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
-- Slider: distância horizontal (Z)
-- =====================
MainTab:CreateSlider({
    Name = "Distância (frente/atrás)",
    Range = {-20, 20},
    Increment = 1,
    Suffix = " studs",
    CurrentValue = 3,
    Flag = "DistanceZ",
    Callback = function(value)
        distanceZ = value
    end,
})

-- =====================
-- Slider: profundidade (Y)
-- =====================
MainTab:CreateSlider({
    Name = "Profundidade (embaixo da terra)",
    Range = {-50, 10},
    Increment = 1,
    Suffix = " studs",
    CurrentValue = -10,
    Flag = "DistanceY",
    Callback = function(value)
        distanceY = value
    end,
})

-- =====================
-- Toggle: Auto Farm
-- =====================
MainTab:CreateToggle({
    Name = "Auto Farm (Teleporte + Kill)",
    CurrentValue = false,
    Flag = "FarmToggle",
    Callback = function(value)
        teleportEnabled = value
    end,
})

-- =====================
-- Loop principal
-- =====================
task.spawn(function()
    while true do
        task.wait(0.1)
        if not teleportEnabled then continue end

        local myChar = LocalPlayer.Character
        if not myChar then continue end
        local myHRP = myChar:FindFirstChild("HumanoidRootPart")
        if not myHRP then continue end

        local target = GetClosestEnemy()
        if target and target:FindFirstChild("HumanoidRootPart") then
            -- Teleporta para baixo do inimigo com distância configurável
            local offset = CFrame.new(0, distanceY, distanceZ)
            myHRP.CFrame = target.HumanoidRootPart.CFrame * offset

            -- Mata o inimigo
            local hum = target:FindFirstChildOfClass("Humanoid")
            if hum and hum.Health > 0 then
                hum.Health = 0
            end
        end
    end
end)

Rayfield:Notify({Title = "Carregado", Content = "Ajuste os sliders e ative o Auto Farm", Duration = 3})
-- Notificação de carregamento concluído
Rayfield:Notify({
    Title = "Script Carregado",
    Content = "Pressione T para teleportar",
    Duration = 3,
})
