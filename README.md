local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local lp = Players.LocalPlayer

local playerGui = lp:WaitForChild("PlayerGui")
if playerGui:FindFirstChild("Menu") then playerGui["Menu"]:Destroy() end

local gui = Instance.new("ScreenGui", playerGui)
gui.Name = "Menu"
gui.ResetOnSpawn = false

local Main = Instance.new("Frame", gui)
Main.Size = UDim2.new(0, 160, 0, 150)
Main.Position = UDim2.new(0.5, -80, 0.2, 0)
Main.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
Main.Active = true
Main.Draggable = true
Instance.new("UICorner", Main)

local Input = Instance.new("TextBox", Main)
Input.Size = UDim2.new(0.9, 0, 0, 30)
Input.Position = UDim2.new(0.05, 0, 0.2, 0)
Input.PlaceholderText = "Nick do Alvo"
Input.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
Input.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner", Input)

local Button = Instance.new("TextButton", Main)
Button.Size = UDim2.new(0.9, 0, 0, 40)
Button.Position = UDim2.new(0.05, 0, 0.5, 0)
Button.Text = "GRUDAR E MATAR"
Button.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
Button.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner", Button)

local ativo = false
local alvo = nil

RunService.Stepped:Connect(function()
    if ativo and alvo and alvo.Character and lp.Character then
        local myPart = lp.Character:FindFirstChild("HumanoidRootPart")
        local tPart = alvo.Character:FindFirstChild("HumanoidRootPart")
        local myHum = lp.Character:FindFirstChildOfClass("Humanoid")

        if myPart and tPart and myHum then
            myPart.CFrame = tPart.CFrame * CFrame.new(0, 0, 0.5)
            myPart.Velocity = Vector3.new(0, -5000, 0) 
            myPart.RotVelocity = Vector3.new(10000, 10000, 10000) 
            myHum:ChangeState(Enum.HumanoidStateType.Physics)
            
            for _, v in pairs(lp.Character:GetDescendants()) do
                if v:IsA("BasePart") then v.CanCollide = false end
            end
        end
    end
end)

Button.MouseButton1Click:Connect(function()
    ativo = not ativo
    if ativo then
        local text = Input.Text:lower()
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= lp and (p.Name:lower():find(text) or p.DisplayName:lower():find(text)) then
                alvo = p
                Button.Text = "ATIVADO"
                break
            end
        end
    else
        ativo = false
        Button.Text = "GRUDAR E MATAR"
        if lp.Character and lp.Character:FindFirstChild("HumanoidRootPart") then
            lp.Character.HumanoidRootPart.Velocity = Vector3.new(0,0,0)
        end
    end
end)
