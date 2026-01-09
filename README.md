-- CONFIG
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- VARIÁVEIS
local AimbotAtivo = false
local TargetAtual = nil

-- FUNÇÃO: pegar player mais próximo
local function GetNearestPlayer()
    local nearest = nil
    local shortestDistance = math.huge

    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer
            and player.Character
            and player.Character:FindFirstChild("HumanoidRootPart")
            and player.Character:FindFirstChild("Humanoid")
            and player.Character.Humanoid.Health > 0 then

            local distance = (player.Character.HumanoidRootPart.Position - 
                              LocalPlayer.Character.HumanoidRootPart.Position).Magnitude

            if distance < shortestDistance then
                shortestDistance = distance
                nearest = player
            end
        end
    end

    return nearest
end

-- LOOP DA MIRA
RunService.RenderStepped:Connect(function()
    if AimbotAtivo and TargetAtual and TargetAtual.Character then
        local head = TargetAtual.Character:FindFirstChild("Head")
        if head then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, head.Position)
        end
    end
end)

-- GUI
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
local Button = Instance.new("TextButton", ScreenGui)

Button.Size = UDim2.new(0, 120, 0, 40)
Button.Position = UDim2.new(0.1, 0, 0.5, 0)
Button.Text = "AIM: OFF"
Button.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
Button.TextColor3 = Color3.fromRGB(255, 255, 255)
Button.BorderSizePixel = 0
Button.Active = true
Button.Draggable = true

-- CLICK
Button.MouseButton1Click:Connect(function()
    AimbotAtivo = not AimbotAtivo

    if AimbotAtivo then
        TargetAtual = GetNearestPlayer()
        Button.Text = "AIM: ON"
        Button.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
    else
        TargetAtual = nil
        Button.Text = "AIM: OFF"
        Button.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    end
end)
