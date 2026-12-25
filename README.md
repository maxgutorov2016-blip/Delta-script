
--[[
    VOID WARE
    Version: 1.0
    Roblox Studio Edition
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

local Purple = Color3.fromRGB(160, 70, 255)
local Dark = Color3.fromRGB(15, 13, 24)
local White = Color3.fromRGB(245, 245, 255)

local GUI = Instance.new("ScreenGui")
GUI.Name = "VOID_WARE"
GUI.ResetOnSpawn = false
GUI.Parent = PlayerGui

local Main = Instance.new("Frame")
Main.Size = UDim2.fromOffset(340, 420)
Main.Position = UDim2.new(0.5, -170, 0.5, -210)
Main.BackgroundColor3 = Dark
Main.BorderSizePixel = 0
Main.Parent = GUI

Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 14)

local Border = Instance.new("UIStroke")
Border.Color = Purple
Border.Thickness = 2
Border.Parent = Main

local Header = Instance.new("TextLabel")
Header.Size = UDim2.new(1, 0, 0, 55)
Header.BackgroundColor3 = Color3.fromRGB(35, 20, 55)
Header.Text = "✦ VOID WARE"
Header.TextColor3 = White
Header.Font = Enum.Font.GothamBold
Header.TextSize = 23
Header.Parent = Main

local Content = Instance.new("ScrollingFrame")
Content.Position = UDim2.fromOffset(12, 68)
Content.Size = UDim2.new(1, -24, 1, -80)
Content.BackgroundTransparency = 1
Content.BorderSizePixel = 0
Content.ScrollBarThickness = 3
Content.CanvasSize = UDim2.new(0, 0, 0, 500)
Content.Parent = Main

local Layout = Instance.new("UIListLayout")
Layout.Padding = UDim.new(0, 9)
Layout.Parent = Content

local function AddSection(name)
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, -5, 0, 30)
    Label.BackgroundTransparency = 1
    Label.Text = "— " .. name .. " —"
    Label.TextColor3 = Purple
    Label.Font = Enum.Font.GothamBold
    Label.TextSize = 15
    Label.Parent = Content
end

local function AddButton(name, callback)
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, -5, 0, 42)
    Button.BackgroundColor3 = Color3.fromRGB(38, 29, 55)
    Button.TextColor3 = White
    Button.Text = name
    Button.Font = Enum.Font.GothamBold
    Button.TextSize = 14
    Button.Parent = Content

    Instance.new("UICorner", Button).CornerRadius = UDim.new(0, 9)

    Button.MouseButton1Click:Connect(callback)

    return Button
end

local function AddInput(placeholder)
    local Input = Instance.new("TextBox")
    Input.Size = UDim2.new(1, -5, 0, 40)
    Input.BackgroundColor3 = Color3.fromRGB(30, 25, 43)
    Input.TextColor3 = White
    Input.PlaceholderText = placeholder
    Input.Font = Enum.Font.Gotham
    Input.TextSize = 14
    Input.Parent = Content

    Instance.new("UICorner", Input).CornerRadius = UDim.new(0, 8)

    return Input
end

local function GetCharacter()
    return Player.Character
end

local function GetHumanoid()
    local Character = GetCharacter()
    return Character and Character:FindFirstChildOfClass("Humanoid")
end

-- PLAYER

AddSection("PLAYER")

local SpeedInput = AddInput("Speed: 16-100")
SpeedInput.Text = "16"

AddButton("Apply Speed", function()
    local Humanoid = GetHumanoid()
    local Value = tonumber(SpeedInput.Text)

    if Humanoid and Value then
        Humanoid.WalkSpeed = math.clamp(Value, 16, 100)
    end
end)

-- JUMP

local InfiniteJump = false

AddButton("Infinite Jump: ON/OFF", function()
    InfiniteJump = not InfiniteJump
end)

UIS.JumpRequest:Connect(function()
    if InfiniteJump then
        local Humanoid = GetHumanoid()
        if Humanoid then
            Humanoid:ChangeState(
                Enum.HumanoidStateType.Jumping
            )
        end
    end
end)

-- VISUALS: own-game player highlights

AddSection("VISUALS")

local ESP = false
local Highlights = {}

local function UpdateESP()
    for _, Other in ipairs(Players:GetPlayers()) do
        if Other ~= Player then
            if Highlights[Other] then
                Highlights[Other]:Destroy()
                Highlights[Other] = nil
            end

            if ESP and Other.Character then
                local Highlight = Instance.new("Highlight")
                Highlight.FillColor = Purple
                Highlight.OutlineColor = White
                Highlight.Parent = Other.Character
                Highlights[Other] = Highlight
            end
        end
    end
end

AddButton("Player ESP: ON/OFF", function()
    ESP = not ESP
    UpdateESP()
end)

Players.PlayerAdded:Connect(function(Other)
    Other.CharacterAdded:Connect(function()
        task.wait(1)
        UpdateESP()
    end)
end)

-- ADMIN

AddSection("ADMIN")

local TargetInput = AddInput("Player username")

AddButton("Teleport to selected player", function()
    local Character = GetCharacter()
    local Root = Character and Character:FindFirstChild("HumanoidRootPart")

    if not Root then return end

    for _, Other in ipairs(Players:GetPlayers()) do
        if Other.Name:lower() == TargetInput.Text:lower() then
            local OtherCharacter = Other.Character
            local OtherRoot = OtherCharacter and OtherCharacter:FindFirstChild("HumanoidRootPart")

            if OtherRoot then
                Root.CFrame = OtherRoot.CFrame * CFrame.new(0, 0, 4)
            end
        end
    end
end)

-- SETTINGS

AddSection("SETTINGS")

AddButton("Hide / Show VOID WARE", function()
    Main.Visible = not Main.Visible
end)

-- DRAG WINDOW

local Dragging = false
local DragStart
local StartPosition

Header.InputBegan:Connect(function(Input)
    if Input.UserInputType == Enum.UserInputType.MouseButton1
    or Input.UserInputType == Enum.UserInputType.Touch then

        Dragging = true
        DragStart = Input.Position
        StartPosition = Main.Position
    end
end)

UIS.InputChanged:Connect(function(Input)
    if Dragging and (
        Input.UserInputType == Enum.UserInputType.MouseMovement
        or Input.UserInputType == Enum.UserInputType.Touch
    ) then

        local Delta = Input.Position - DragStart

        Main.Position = UDim2.new(
            StartPosition.X.Scale,
            StartPosition.X.Offset + Delta.X,
            StartPosition.Y.Scale,
            StartPosition.Y.Offset + Delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(Input)
    if Input.UserInputType == Enum.UserInputType.MouseButton1
    or Input.UserInputType == Enum.UserInputType.Touch then
        Dragging = false
    end
end)

print("VOID WARE loaded successfully!")
