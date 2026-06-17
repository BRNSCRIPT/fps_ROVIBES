-- ==========================================
-- FAKE FPS (700-999 SUAVE) COM MENU - STANDALONE
-- ==========================================
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- ==========================================
-- MENU DE CONFIGURAÇÃO FAKE FPS
-- ==========================================
local FakeSettings = {
    Enabled = true,
    IsFixed = false,
    FixedValue = 999,
    MinVar = 700,
    MaxVar = 999
}

-- Evita duplicar o menu se executar 2 vezes
if game:GetService("CoreGui"):FindFirstChild("FakeFPSMenu") then
    game:GetService("CoreGui").FakeFPSMenu:Destroy()
end

local gui = Instance.new("ScreenGui")
gui.Name = "FakeFPSMenu"
gui.ResetOnSpawn = false
gui.Parent = game:GetService("CoreGui") or LocalPlayer:WaitForChild("PlayerGui")

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 220, 0, 230)
frame.Position = UDim2.new(0.8, 0, 0.5, 0)
frame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
frame.BorderSizePixel = 2
frame.BorderColor3 = Color3.fromRGB(80, 80, 80)
frame.Active = true
frame.Draggable = true

local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1, 0, 0, 30)
title.Text = "Menu Fake FPS"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.SourceSansBold
title.TextSize = 18
title.BackgroundTransparency = 1

local toggleBtn = Instance.new("TextButton", frame)
toggleBtn.Size = UDim2.new(0.9, 0, 0, 30)
toggleBtn.Position = UDim2.new(0.05, 0, 0, 40)
toggleBtn.Text = "Fake FPS: LIGADO"
toggleBtn.BackgroundColor3 = Color3.fromRGB(50, 150, 50)
toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)

local modeBtn = Instance.new("TextButton", frame)
modeBtn.Size = UDim2.new(0.9, 0, 0, 30)
modeBtn.Position = UDim2.new(0.05, 0, 0, 80)
modeBtn.Text = "Modo: VARIÁVEL"
modeBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
modeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)

local fixedBox = Instance.new("TextBox", frame)
fixedBox.Size = UDim2.new(0.9, 0, 0, 30)
fixedBox.Position = UDim2.new(0.05, 0, 0, 120)
fixedBox.PlaceholderText = "Valor Fixo"
fixedBox.Text = tostring(FakeSettings.FixedValue)
fixedBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
fixedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
fixedBox.Visible = false

local minBox = Instance.new("TextBox", frame)
minBox.Size = UDim2.new(0.42, 0, 0, 30)
minBox.Position = UDim2.new(0.05, 0, 0, 120)
minBox.PlaceholderText = "Mínimo"
minBox.Text = tostring(FakeSettings.MinVar)
minBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
minBox.TextColor3 = Color3.fromRGB(255, 255, 255)

local maxBox = Instance.new("TextBox", frame)
maxBox.Size = UDim2.new(0.42, 0, 0, 30)
maxBox.Position = UDim2.new(0.53, 0, 0, 120)
maxBox.PlaceholderText = "Máximo"
maxBox.Text = tostring(FakeSettings.MaxVar)
maxBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
maxBox.TextColor3 = Color3.fromRGB(255, 255, 255)

local infoText = Instance.new("TextLabel", frame)
infoText.Size = UDim2.new(0.9, 0, 0, 60)
infoText.Position = UDim2.new(0.05, 0, 0, 160)
infoText.Text = "Equipe a 'FlexFPS'.\nVariação Suave Ativada."
infoText.TextColor3 = Color3.fromRGB(150, 150, 150)
infoText.TextWrapped = true
infoText.BackgroundTransparency = 1
