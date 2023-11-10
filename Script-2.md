plr:GetAttributeChangedSignal("LV"):Connect(function()
			
			local newxprequired = x.div(x.mul(plr:GetAttribute("LV"),x.pow(10,x.sqrt(92)),5),divi)
			local newdamage = x.sqrt(plr:GetAttribute("LV"))
			
			plr:SetAttribute("XP_REQUIRED",x.toString(newxprequired)) --((n*10^sqrt(92))*5)
			plr:SetAttribute("DAMAGE",x.toString())
			plr:SetAttribute("XP",x.toString(0))

		end)

	end)

end)
script 5
[“bread”] = { – just the name of the product
[“hunger Filled”] = 80 – the amount of hunger filled out of 100
[“Price”] = 20 – just the price
[“Edible Times”] = 3 – that basically means the player can sort of chew it 2 times
}
[“bread”] = { – just the name of the product
[“hunger Filled”] = 80 – the amount of hunger filled out of 100
[“Price”] = 20 – just the price
[“Edible Times”] = 3 – that basically means the player can sort of chew it 2 times
}
return {
    ["bread"] = {
        ["hungerFilled"] = 80,
        ["price"] = 20,
        ["edibleTimes"] = 3
    },
    -- Add more product data here
}
local productData = require(game.ServerScriptService.ProductModule)

local function createTool(productName, productAttributes)
    local tool = Instance.new("Tool")
    tool.Name = productName

    for attributeName, attributeValue in pairs(productAttributes) do
        local attribute = Instance.new("IntValue")
        attribute.Name = attributeName
        attribute.Value = attributeValue
        attribute.Parent = tool
    end

    return tool
end

for productName, productAttributes in pairs(productData) do
    local tool = createTool(productName, productAttributes)
    tool.Parent = game.ServerStorage -- or wherever you want to store the tools
end
Script 6
local Sword = script.Parent
local Player = game.Players.LocalPlayer
local Character = Player.Character or Player.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local Animator = Humanoid:WaitForChild("Animator")
local Animate = Character:WaitForChild("Animate")

Sword.Equipped:Connect(function()

	Animate.run.RunAnim.AnimationId = "rbxassetid://15144877556"

end)

Sword.Unequipped:Connect(function()

	Animate.run.RunAnim.AnimationId = "rbxassetid://913376220"

end)
local Sword = script.Parent
local Player = game.Players.LocalPlayer
local Character = Player.Character or Player.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local Animate = Character:WaitForChild("Animate")

local runAnimationId = "rbxassetid://15144877556"

local isRunning = false

local function playRunningAnimation()
    Animate.run.RunAnim.AnimationId = runAnimationId
end

local function stopRunningAnimation()
    Animate.run.RunAnim.AnimationId = ""
end

local function checkRunning()
    if Humanoid:GetState() == Enum.HumanoidStateType.Running then
        if not isRunning then
            isRunning = true
            playRunningAnimation()
        end
    else
        if isRunning then
            isRunning = false
            stopRunningAnimation()
        end
    end
end

Sword.Equipped:Connect(function()
    checkRunning()
end)

Sword.Unequipped:Connect(function()
    if isRunning then
        isRunning = false
        stopRunningAnimation()
    end
end)

Character:WaitForChild("Humanoid").Running:Connect(checkRunning)
local Sword = script.Parent
local Player = game.Players.LocalPlayer
local Character = Player.Character or Player.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local Animate = Character:WaitForChild("Animate")
local runAnimationId = "rbxassetid://15144877556"

local isRunning = false

local function playRunningAnimation()
	Animate.run.RunAnim.AnimationId = runAnimationId
end

local function stopRunningAnimation()
	Animate.run.RunAnim.AnimationId = "rbxassetid://913376220"
end

local function checkRunning()
	if Humanoid:GetState() == Enum.HumanoidStateType.Running then
		if not isRunning then
			if Character:WaitForChild("Sword") then -- this is what i added
				isRunning = true
			playRunningAnimation()
			end	
		end
	else
		if isRunning then
			if Character:WaitForChild("Sword") then -- this is what i added
					isRunning = false
			stopRunningAnimation()
			end
		end
	end
end

Sword.Equipped:Connect(function()
	checkRunning()
end)

Sword.Unequipped:Connect(function()
	if isRunning then
		isRunning = false
		stopRunningAnimation()
	end
end)

Character:WaitForChild("Humanoid").Running:Connect(checkRunning)
Script 7
-- Variables --
local SScript = game:GetService("ServerScriptService")
local RStorage = game:GetService("ReplicatedStorage")
local EndingsManager = require(SScript.Ending.EndingSettings)
local TweenService = game:GetService("TweenService")
local Audio = require(SScript.ModuleCode.SoundModule)
local AudioData = require(RStorage.ClientModules.GameData)

local Module = {}

-- Event functions for each ending
local events = {
	Pandemic = function(player)
        end,
	UnsuccessfulEvasion = function(player)
		
	end,
	ForbiddenSnack = function(player)
		local frame = player.PlayerGui.UI.EndingUI.MainFrame
		-- Event logic for the ForbiddenSnack ending
		-- Obtain necessary information from the EndingsManager
		local endingData = EndingsManager.endings.ForbiddenSnack
		local badgeId = endingData.badgeId
		local kickMessage = endingData.kickMessage
		local endingName = endingData.endingName

		-- Perform actions specific to the ForbiddenSnack ending
		-- Cutscene
		local character = player.Character
		local humanoid = character and character:FindFirstChildOfClass("Humanoid")
		local humanoidRootPart = character and character:FindFirstChild("HumanoidRootPart")

		if not humanoid or not humanoidRootPart then
			warn("Character or HumanoidRootPart not found for player: " .. player.Name)
			return
		end
		
		-- Additional Functionalities
		workspace.GameContainer.Audio.StomachGrowl:Play()
		task.wait(3)
		Audio.PlaySound(AudioData.SkibiBomb, 1, character.Torso, false)
		workspace.GameContainer.Audio.StomachGrowl:Stop()
		task.wait(1.1)
		local explosion = Instance.new("Explosion")
		explosion.Parent = workspace.TemporaryFX
		explosion.Position = humanoidRootPart.Position
		game.Debris:AddItem(explosion, 3)
		task.wait(2)
		workspace.GameContainer.Audio.Announcer_Defeat:Play()
			frame.Visible = true
			-- Initial position
			local startPos = UDim2.new(0.5, 0, -0.9, 0)

			-- Final position after bounce
			local endPos = UDim2.new(0.5, 0, 0.5, 0)

			-- Create the tween info for the bounce
			local bounceInfo = TweenInfo.new(
				2,              -- Duration of the tween (5 seconds)
				Enum.EasingStyle.Bounce,   -- Bouncing easing style
				Enum.EasingDirection.Out,  -- Outward direction
				0,              -- Number of times to repeat (0 means no repeat)
				false,          -- Reverses the tween when repeating
				0               -- Delay before starting the tween (in seconds)
			)

		-- Create the tween
		local bounceTween = TweenService:Create(frame, bounceInfo, {Position = endPos})
		bounceTween:Play()
		task.wait(3) --- where the error starts
		print("test test")
	end,
	-- Add more events for different endings here...
}

-- Function to trigger an ending event
function Module.TriggerEnding(player, endingName)
	local event = events[endingName]
	if event then
		event(player)
	else
		warn("No event found for the ending: " .. endingName)
	end
end
local SScript = game:GetService("ServerScriptService")
local RStorage = game:GetService("ReplicatedStorage")
local EndingsManager = require(SScript.Ending.EndingSettings)
local TweenService = game:GetService("TweenService")
local Audio = require(SScript.ModuleCode.SoundModule)
local AudioData = require(RStorage.ClientModules.GameData)

local Module = {}

function Module.TriggerEnding(player, endingName)
    local event = events[endingName]
    if event then
        event(player)
    else
        warn("No event found for the ending: " .. endingName)
    end
end

local events = {
    Pandemic = function(player)
        -- add your logic for the Pandemic ending here
    end,
    UnsuccessfulEvasion = function(player)
        -- add your logic for the UnsuccessfulEvasion ending here
    end,
    ForbiddenSnack = function(player)
        -- add your logic for the ForbiddenSnack ending here
        local frame = player.PlayerGui.UI.EndingUI.MainFrame

        -- event logic for the ForbiddenSnack ending
        local endingData = EndingsManager.endings.ForbiddenSnack
        local badgeId = endingData.badgeId
        local kickMessage = endingData.kickMessage
        local endingName = endingData.endingName

        -- perform actions specific to the ForbiddenSnack ending
        local character = player.Character
        local humanoid = character and character:FindFirstChildOfClass("Humanoid")
        local humanoidRootPart = character and character:FindFirstChild("HumanoidRootPart")

        if not humanoid or not humanoidRootPart then
            warn("Character or HumanoidRootPart not found for player: " .. player.Name)
            return
        end

        workspace.GameContainer.Audio.StomachGrowl:Play()
        wait(3) -- wait for 3 seconds
        Audio.PlaySound(AudioData.SkibiBomb, 1, character.Torso, false)
        workspace.GameContainer.Audio.StomachGrowl:Stop()
        wait(1.1) -- wait for 1.1 seconds
        local explosion = Instance.new("Explosion")
        explosion.Parent = workspace.TemporaryFX
        explosion.Position = humanoidRootPart.Position
        game.Debris:AddItem(explosion, 3)
        wait(2) -- wait for 2 seconds
        workspace.GameContainer.Audio.Announcer_Defeat:Play()
        frame.Visible = true

        local startPos = UDim2.new(0.5, 0, -0.9, 0)

        local endPos = UDim2.new(0.5, 0, 0.5, 0)

        local bounceInfo = TweenInfo.new(
            2,              -- duration of the tween (2 seconds)
            Enum.EasingStyle.Bounce,   -- Bouncing easing style
            Enum.EasingDirection.Out,  -- Outward direction
            0,              -- number of times to repeat (0 means no repeat)
            false,          -- reverses the tween when repeating
            0               -- delay before starting the tween (in seconds)
        )

        local bounceTween = TweenService:Create(frame, bounceInfo, {Position = endPos})
        bounceTween:Play()
        wait(3) -- wait for 3 seconds
        print("test test") -- this line will execute after the 3-second delay
    end,
    -- add whatever you want for different endings here.
}

return Module
local SScript = game:GetService("ServerScriptService")
local RStorage = game:GetService("ReplicatedStorage")
local EndingsManager = require(SScript.Ending.EndingSettings)
