-- NETHERS HUB | Loader
-- Made by Nethers

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

local KEYS_URL = "https://raw.githubusercontent.com/Nethers533/Nethers/main/keys.txt"
local CORE_URL = "https://raw.githubusercontent.com/Nethers533/Nethers/main/core.lua"

local gui = Instance.new("ScreenGui", game.CoreGui)

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0,300,0,150)
frame.Position = UDim2.new(0.5,-150,0.5,-75)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
frame.BorderSizePixel = 0

local box = Instance.new("TextBox", frame)
box.Size = UDim2.new(1,-20,0,40)
box.Position = UDim2.new(0,10,0,25)
box.PlaceholderText = "Enter Key"
box.Text = ""
box.TextColor3 = Color3.new(1,1,1)
box.BackgroundColor3 = Color3.fromRGB(35,35,35)
box.BorderSizePixel = 0

local btn = Instance.new("TextButton", frame)
btn.Size = UDim2.new(1,-20,0,40)
btn.Position = UDim2.new(0,10,0,85)
btn.Text = "Login"
btn.TextColor3 = Color3.new(1,1,1)
btn.BackgroundColor3 = Color3.fromRGB(60,60,60)
btn.BorderSizePixel = 0

local function isValidKey(input)
	local ok, data = pcall(function()
		return game:HttpGet(KEYS_URL)
	end)
	if not ok then return false end

	for key in string.gmatch(data, "[^\r\n]+") do
		if key == input then
			return true
		end
	end
	return false
end

btn.MouseButton1Click:Connect(function()
	if isValidKey(box.Text) then
		gui:Destroy()
		loadstring(game:HttpGet(CORE_URL))()
	else
		LocalPlayer:Kick("Invalid Key | Nethers Hub")
	end
end)
