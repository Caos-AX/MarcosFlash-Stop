local ativo = true
local velocidade = 4 -- 2 leve | 3 bom | 4 rápido | 5+ insano

-- GUI
local ScreenGui = Instance.new("ScreenGui")
local Botao = Instance.new("TextButton")

ScreenGui.Parent = game.CoreGui
Botao.Parent = ScreenGui

Botao.Size = UDim2.new(0, 170, 0, 50)
Botao.Position = UDim2.new(0, 20, 0, 100)
Botao.Text = "FAST STOMP: ON"

Botao.MouseButton1Click:Connect(function()
    ativo = not ativo
    Botao.Text = ativo and "FAST STOMP: ON" or "FAST STOMP: OFF"
end)

local player = game.Players.LocalPlayer

local function acelerar()
    local char = player.Character
    if not char or not char:FindFirstChild("Humanoid") then return end
    
    for _,track in pairs(char.Humanoid:GetPlayingAnimationTracks()) do
        pcall(function()
            track:AdjustSpeed(velocidade)
        end)
    end
end

-- força animação rápida sempre
game:GetService("RunService").Stepped:Connect(function()
    if ativo then
        acelerar()
    end
end)

-- reseta animação no clique (melhora delay do pisão)
game:GetService("UserInputService").InputBegan:Connect(function(input, gp)
    if gp then return end
    
    if ativo and input.UserInputType == Enum.UserInputType.MouseButton1 then
        local char = player.Character
        
        if char and char:FindFirstChild("Humanoid") then
            for _,track in pairs(char.Humanoid:GetPlayingAnimationTracks()) do
                pcall(function()
                    track.TimePosition = 0
                end)
            end
        end
    end
end)

-- respawn
player.CharacterAdded:Connect(function()
    task.wait(1)
end)
