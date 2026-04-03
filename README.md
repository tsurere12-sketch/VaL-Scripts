--[[
    VaL Scripter v0.1 - VERSÃO COMPLETA
    - Proprietário: VaL | Devs: iago, Leo
    - Atalhos: "U" (Ocultar) / "X" (Fechar)
]]

local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")

local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local LeftPanel = Instance.new("Frame")
local ContentFrame = Instance.new("Frame")
local Title = Instance.new("TextLabel")
local MainStroke = Instance.new("UIStroke")
local CloseButton = Instance.new("TextButton")

-- Estados Globais
local RainbowActive = false
local AntiAFKActive = false
local IsVisible = true
local DefaultAccent = Color3.fromRGB(0, 255, 150)

-- Setup Principal
ScreenGui.Name = "VaL_Master_v01"
ScreenGui.Parent = Players.LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false

MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
MainFrame.Position = UDim2.new(0.3, 0, 0.3, 0)
MainFrame.Size = UDim2.new(0, 480, 0, 300)
MainFrame.Active = true
MainFrame.Draggable = true
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 12)

MainStroke.Thickness = 2
MainStroke.Color = DefaultAccent
MainStroke.Transparency = 0.3
MainStroke.Parent = MainFrame

-- Botão de Fechar (X)
CloseButton.Parent = MainFrame
CloseButton.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
CloseButton.BackgroundTransparency = 0.8
CloseButton.Position = UDim2.new(0.93, 0, 0.03, 0)
CloseButton.Size = UDim2.new(0, 25, 0, 25)
CloseButton.Text = "X"
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.Font = Enum.Font.GothamBold
CloseButton.TextSize = 14
Instance.new("UICorner", CloseButton).CornerRadius = UDim.new(0, 6)
CloseButton.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)

-- Painel Lateral
LeftPanel.Parent = MainFrame
LeftPanel.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
LeftPanel.Size = UDim2.new(0, 130, 1, 0)
Instance.new("UICorner", LeftPanel).CornerRadius = UDim.new(0, 12)

Title.Parent = LeftPanel
Title.Size = UDim2.new(1, 0, 0, 50)
Title.Text = "VaL Scripter"
Title.TextColor3 = DefaultAccent
Title.Font = Enum.Font.GothamBold
Title.TextSize = 18
Title.BackgroundTransparency = 1

ContentFrame.Parent = MainFrame
ContentFrame.Position = UDim2.new(0.32, 0, 0.08, 0)
ContentFrame.Size = UDim2.new(0.63, 0, 0.88, 0)
ContentFrame.BackgroundTransparency = 1

-- Gerenciador de Páginas
local Pages = {}
local function CreatePage(name)
    local Page = Instance.new("ScrollingFrame")
    Page.Name = name
    Page.Parent = ContentFrame
    Page.Size = UDim2.new(1, 0, 1, 0)
    Page.BackgroundTransparency = 1
    Page.Visible = false
    Page.ScrollBarThickness = 0
    Page.CanvasSize = UDim2.new(0, 0, 1.2, 0)
    Pages[name] = Page
    return Page
end

local PagePrincipal = CreatePage("Principal")
local PageConfig = CreatePage("Configurações")
local PageCreditos = CreatePage("Créditos")
PagePrincipal.Visible = true

-- [ FUNÇÃO PARA CRIAR CHECKBOX / TOGGLE ]
local function CreateToggle(parent, text, pos, callback)
    local Lbl = Instance.new("TextLabel")
    Lbl.Parent = parent
    Lbl.Position = UDim2.new(0, 0, 0, pos)
    Lbl.Size = UDim2.new(0.7, 0, 0, 30)
    Lbl.Text = text
    Lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
    Lbl.Font = Enum.Font.GothamMedium
    Lbl.TextSize = 13
    Lbl.BackgroundTransparency = 1
    Lbl.TextXAlignment = Enum.TextXAlignment.Left

    local Btn = Instance.new("TextButton")
    Btn.Parent = parent
    Btn.Position = UDim2.new(0.8, 0, 0, pos + 4)
    Btn.Size = UDim2.new(0, 22, 0, 22)
    Btn.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
    Btn.Text = ""
    Instance.new("UICorner", Btn).CornerRadius = UDim.new(0, 5)

    local Ind = Instance.new("Frame")
    Ind.Parent = Btn
    Ind.Size = UDim2.new(0.6, 0, 0.6, 0)
    Ind.Position = UDim2.new(0.2, 0, 0.2, 0)
    Ind.BackgroundColor3 = DefaultAccent
    Ind.BackgroundTransparency = 1
    Instance.new("UICorner", Ind).CornerRadius = UDim.new(0, 4)

    Btn.MouseButton1Click:Connect(function()
        local active = Ind.BackgroundTransparency == 1
        Ind.BackgroundTransparency = active and 0 or 1
        callback(active)
    end)
    return Ind
end

-- [ CONTEÚDO CONFIGURAÇÕES ]

-- 1. Trocar Cor Manual
local ColorBtn = Instance.new("TextButton")
ColorBtn.Parent = PageConfig
ColorBtn.Size = UDim2.new(1, 0, 0, 35)
ColorBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
ColorBtn.Text = "Trocar Cor Fixa"
ColorBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ColorBtn.Font = Enum.Font.GothamSemibold
Instance.new("UICorner", ColorBtn).CornerRadius = UDim.new(0, 8)

ColorBtn.MouseButton1Click:Connect(function()
    if not RainbowActive then
        local colors = {Color3.fromRGB(0, 255, 150), Color3.fromRGB(255, 80, 80), Color3.fromRGB(100, 100, 255), Color3.fromRGB(255, 255, 255)}
        DefaultAccent = colors[math.random(1, #colors)]
        MainStroke.Color = DefaultAccent
        Title.TextColor3 = DefaultAccent
    end
end)

-- 2. Toggles (Rainbow, Anti-AFK, FPS Boost)
local RainInd = CreateToggle(PageConfig, "Modo Rainbow", 45, function(s) RainbowActive = s end)
local AFKInd = CreateToggle(PageConfig, "Anti-AFK", 80, function(s) AntiAFKActive = s end)
local FPSInd = CreateToggle(PageConfig, "Otimizar FPS", 115, function(s) 
    if s then
        for _, v in pairs(game:GetDescendants()) do
            if v:IsA("Part") or v:IsA("MeshPart") then v.Material = Enum.Material.SmoothPlastic
            elseif v:IsA("Decal") then v.Transparency = 1 end
        end
        Lighting.GlobalShadows = false
    end
end)

-- [ CONTEÚDO CRÉDITOS ]
local function AddInfo(text, pos, color, bold)
    local Lbl = Instance.new("TextLabel")
    Lbl.Parent = PageCreditos
    Lbl.Size = UDim2.new(1, 0, 0, 25)
    Lbl.Position = UDim2.new(0, 0, 0, pos)
    Lbl.Text = text
    Lbl.TextColor3 = color or Color3.fromRGB(255, 255, 255)
    Lbl.Font = bold and Enum.Font.GothamBold or Enum.Font.GothamMedium
    Lbl.TextSize = 14
    Lbl.BackgroundTransparency = 1
    Lbl.TextXAlignment = Enum.TextXAlignment.Left
    return Lbl
end

AddInfo("👑 PROPRIETÁRIO", 0, DefaultAccent, true)
AddInfo("VaL", 25, nil, false)
AddInfo("💻 DESENVOLVEDORES", 65, DefaultAccent, true)
AddInfo("• iago", 90, nil, false)
AddInfo("• Leo", 110, nil, false)

local DiscordBtn = Instance.new("TextButton")
DiscordBtn.Parent = PageCreditos
DiscordBtn.Position = UDim2.new(0, 0, 0, 160)
DiscordBtn.Size = UDim2.new(1, 0, 0, 35)
DiscordBtn.BackgroundColor3 = Color3.fromRGB(88, 101, 242)
DiscordBtn.Text = "Entrar no Discord (Copiar Link)"
DiscordBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
DiscordBtn.Font = Enum.Font.GothamBold
Instance.new("UICorner", DiscordBtn).CornerRadius = UDim.new(0, 8)
DiscordBtn.MouseButton1Click:Connect(function() setclipboard("https://discord.gg/gq8BXrfWvR") DiscordBtn.Text = "Link Copiado!" task.wait(2) DiscordBtn.Text = "Entrar no Discord" end)

-- [ SISTEMA DE ABAS ]
local function CreateTab(name, pos, page)
    local Btn = Instance.new("TextButton")
    Btn.Parent = LeftPanel
    Btn.Size = UDim2.new(0.85, 0, 0, 35)
    Btn.Position = UDim2.new(0.075, 0, 0, 60 + (pos * 42))
    Btn.BackgroundTransparency = 0.95
    Btn.Text = name
    Btn.TextColor3 = Color3.fromRGB(200, 200, 200)
    Btn.Font = Enum.Font.GothamMedium
    Btn.TextSize = 13
    Instance.new("UICorner", Btn).CornerRadius = UDim.new(0, 6)
    Btn.MouseButton1Click:Connect(function()
        for _, p in pairs(Pages) do p.Visible = false end
        page.Visible = true
    end)
end

CreateTab("Principal", 0, PagePrincipal)
CreateTab("Config", 1, PageConfig)
CreateTab("Créditos", 2, PageCreditos)

-- [ LÓGICAS FINAIS ]
UserInputService.InputBegan:Connect(function(input, gpe)
	if not gpe and input.KeyCode == Enum.KeyCode.U then
		IsVisible = not IsVisible
		MainFrame.Visible = IsVisible
	end
end)

Players.LocalPlayer.Idled:Connect(function()
    if AntiAFKActive then
        game:GetService("VirtualUser"):CaptureController()
        game:GetService("VirtualUser"):ClickButton2(Vector2.new())
    end
end)

RunService.RenderStepped:Connect(function()
    if RainbowActive then
        local color = Color3.fromHSV(tick() % 5 / 5, 0.8, 1)
        MainStroke.Color = color
        Title.TextColor3 = color
        RainInd.BackgroundColor3 = color
        AFKInd.BackgroundColor3 = color
        FPSInd.BackgroundColor3 = color
    end
end)

print("VaL Scripter v0.1 - Tudo Carregado!")
