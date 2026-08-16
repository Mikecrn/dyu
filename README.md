local Players = game:GetService("Players")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local gui = Instance.new("ScreenGui")
gui.Name = "ImageTest"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local image = Instance.new("ImageLabel")
image.Size = UDim2.fromScale(1, 1)
image.Position = UDim2.fromScale(0, 0)

image.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
image.BorderSizePixel = 0

image.Image = "rbxassetid://7229442422"

image.ScaleType = Enum.ScaleType.Fit
image.Parent = gui
