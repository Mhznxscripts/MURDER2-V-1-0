-- MhznxScripts - Murder Mystery 2 (Delta Executor / Luau)
-- Atualizado: Quadrado/cubo vermelho visível do HITBOX (3D BoxHandleAdornment no HRP)

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

local ALLOWED_PLACE_IDS = {
	[142823291] = true, -- Murder Mystery 2
}

if not ALLOWED_PLACE_IDS[game.PlaceId] then
	pcall(function()
		LocalPlayer:Kick("MhznxScripts:Jogo não autorizado")
	end)
	return
end

local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local CoreGui = game:GetService("CoreGui")

local Camera = Workspace.CurrentCamera
local HITBOX_RED = Color3.fromRGB(255, 45, 45)

local HITBOX_SIZES = {
	1, 2, 3, 4, 5, 6, 7, 8, 9, 10,
	11, 12, 13, 14, 15, 16, 17, 18, 19, 20,
}

local MhznxScripts = {
	Name = "MhznxScripts",
	Author = "MhznxScripts",
	Owner = "MhznxScripts",
	TikTok = "Mhznx_edits",
	MinimizeImageId = "rbxassetid://0",
	Config = {
		ESP = {
			Box = false,
			Line = false,
			Skeleton = false,
			Name = false,
			Murder = false,
			Sheriff = false,
			Hero = false,
		},
		Aimbot = {
			Enabled = false,
			OnlyWithGun = true,
			MaxDistance = 250,
			Hitbox = false,
			HitboxLevel = 9,
			HitboxTransparency = 0.75,
		},
		AutoArm = {
			Enabled = false,
			ReturnDelay = 0.65,
			Cooldown = 3.0,
		},
		Graficos = {
			AntiLag = false,
			ClearDriveGraphics = false,
		},
		GUI = {
			Noclip = false,
			Fly = false,
			FlySpeed = 55,
			WalkSpeed = 16,
			InfiniteJump = false,
		},
	},
}

local function getGuiParent()
	local ok, hui = pcall(function() return gethui and gethui() end)
	if ok and hui then return hui end
	return CoreGui
end

---------------------------------------------------------------------
-- 0. GRÁFICOS (ANTI LAG & CLEAR DRIVE GRAPHICS)
---------------------------------------------------------------------
local GraphicsBackup = {
	Saved = false,
	GlobalShadows = nil,
	Brightness = nil,
	ExposureCompensation = nil,
	Ambient = nil,
	OutdoorAmbient = nil,
	FogEnd = nil,
	FogStart = nil,
	Materials = {},
	EffectsDisabled = {},
}

local function backupGraphicsOnce()
	if GraphicsBackup.Saved then return end
	GraphicsBackup.Saved = true

	pcall(function() GraphicsBackup.GlobalShadows = Lighting.GlobalShadows end)
	pcall(function() GraphicsBackup.Brightness = Lighting.Brightness end)
	pcall(function() GraphicsBackup.ExposureCompensation = Lighting.ExposureCompensation end)
	pcall(function() GraphicsBackup.Ambient = Lighting.Ambient end)
	pcall(function() GraphicsBackup.OutdoorAmbient = Lighting.OutdoorAmbient end)
	pcall(function() GraphicsBackup.FogEnd = Lighting.FogEnd end)
	pcall(function() GraphicsBackup.FogStart = Lighting.FogStart end)
end

local function applyAntiLag(enabled)
	backupGraphicsOnce()
	if enabled then
		pcall(function() Lighting.GlobalShadows = false end)
		pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)

		for _, obj in ipairs(Workspace:GetDescendants()) do
			if obj:IsA("BasePart") then
				if GraphicsBackup.Materials[obj] == nil then
					GraphicsBackup.Materials[obj] = obj.Material
				end
				obj.Material = Enum.Material.SmoothPlastic
				obj.CastShadow = false
			elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") or obj:IsA("Fire") or obj:IsA("Smoke") or obj:IsA("Sparkles") then
				if GraphicsBackup.EffectsDisabled[obj] == nil then
					GraphicsBackup.EffectsDisabled[obj] = obj.Enabled
				end
				obj.Enabled = false
			end
		end
	else
		pcall(function()
			if GraphicsBackup.GlobalShadows ~= nil then Lighting.GlobalShadows = GraphicsBackup.GlobalShadows end
		end)
		for obj, mat in pairs(GraphicsBackup.Materials) do
			if obj and obj.Parent then pcall(function() obj.Material = mat end) end
		end
		for obj, wasEnabled in pairs(GraphicsBackup.EffectsDisabled) do
			if obj and obj.Parent then pcall(function() obj.Enabled = wasEnabled end) end
		end
	end
end

local function applyClearDriveGraphics(enabled)
	backupGraphicsOnce()
	if enabled then
		pcall(function()
			Lighting.GlobalShadows = false
			Lighting.Brightness = 3.2
			Lighting.ExposureCompensation = 0.45
			Lighting.Ambient = Color3.fromRGB(190, 205, 225)
			Lighting.OutdoorAmbient = Color3.fromRGB(205, 220, 240)
			Lighting.FogStart = 1e6
			Lighting.FogEnd = 1e6
		end)
		for _, obj in ipairs(Lighting:GetChildren()) do
			if obj:IsA("ColorCorrectionEffect") then
				obj.Brightness = 0.14
				obj.Contrast = 0.08
				obj.Saturation = 0.05
			elseif obj:IsA("Atmosphere") then
				obj.Density = 0
			elseif obj:IsA("BlurEffect") or obj:IsA("SunRaysEffect") then
				obj.Enabled = false
			end
		end
	else
		pcall(function()
			if GraphicsBackup.GlobalShadows ~= nil then Lighting.GlobalShadows = GraphicsBackup.GlobalShadows end
			if GraphicsBackup.Brightness ~= nil then Lighting.Brightness = GraphicsBackup.Brightness end
			if GraphicsBackup.ExposureCompensation ~= nil then Lighting.ExposureCompensation = GraphicsBackup.ExposureCompensation end
			if GraphicsBackup.Ambient ~= nil then Lighting.Ambient = GraphicsBackup.Ambient end
			if GraphicsBackup.OutdoorAmbient ~= nil then Lighting.OutdoorAmbient = GraphicsBackup.OutdoorAmbient end
			if GraphicsBackup.FogStart ~= nil then Lighting.FogStart = GraphicsBackup.FogStart end
			if GraphicsBackup.FogEnd ~= nil then Lighting.FogEnd = GraphicsBackup.FogEnd end
		end)
	end
end

---------------------------------------------------------------------
-- 1. DETECÇÃO DE PAPÉIS E ARMAS (MM2)
---------------------------------------------------------------------
local RoleTracker = {
	DroppedGunPart = nil,
	LastHeroUserId = nil,
	LockedPlayer = nil,
	IsTeleportingGun = false,
	LastAutoArmTime = 0,
}

local function getCharacter(player)
	return player and player.Character
end

local function getHRP(player)
	local char = getCharacter(player)
	return char and char:FindFirstChild("HumanoidRootPart")
end

local function hasToolNamed(player, names)
	local containers = {}
	if player:FindFirstChild("Backpack") then table.insert(containers, player.Backpack) end
	local char = getCharacter(player)
	if char then table.insert(containers, char) end

	for _, container in ipairs(containers) do
		for _, item in ipairs(container:GetChildren()) do
			if item:IsA("Tool") then
				local lower = string.lower(item.Name)
				for _, target in ipairs(names) do
					if string.find(lower, target, 1, true) then
						return true, item
					end
				end
			end
		end
	end
	return false, nil
end

local function localPlayerHasGun()
	local char = getCharacter(LocalPlayer)
	if not char then return false, nil end
	for _, item in ipairs(char:GetChildren()) do
		if item:IsA("Tool") then
			local n = string.lower(item.Name)
			if string.find(n, "gun", 1, true) or string.find(n, "revolver", 1, true) or string.find(n, "sheriff", 1, true) or string.find(n, "raygun", 1, true) or string.find(n, "blaster", 1, true) then
				return true, item
			end
		end
	end
	return false, nil
end

local function findGunDrop()
	local gun = Workspace:FindFirstChild("GunDrop", true)
	if gun and gun:IsA("BasePart") then return gun end
	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj:IsA("BasePart") and string.find(string.lower(obj.Name), "gundrop", 1, true) then
			return obj
		end
	end
	return nil
end

local function scanDroppedGun()
	RoleTracker.DroppedGunPart = findGunDrop()
end

local function tpGunAndReturn(returnDelay)
	if RoleTracker.IsTeleportingGun then return false end
	local hrp = getHRP(LocalPlayer)
	local gun = findGunDrop()
	if not hrp or not gun then return false end

	RoleTracker.IsTeleportingGun = true
	local savedCFrame = hrp.CFrame
	hrp.CFrame = gun.CFrame * CFrame.new(0, 2.5, 0)

	task.delay(returnDelay or MhznxScripts.Config.AutoArm.ReturnDelay, function()
		local currentHRP = getHRP(LocalPlayer)
		if currentHRP and savedCFrame then
			currentHRP.CFrame = savedCFrame
		end
		RoleTracker.IsTeleportingGun = false
	end)
	return true
end

local function getPlayerRole(player)
	if not player then return "Innocent" end
	local attrRole = player:GetAttribute("Role")
	if type(attrRole) == "string" then
		local lower = string.lower(attrRole)
		if lower == "murderer" or lower == "murder" then return "Murder" end
		if lower == "sheriff" then return "Sheriff" end
		if lower == "hero" then return "Hero" end
	end
	local isMurder = hasToolNamed(player, { "knife", "blade", "dagger", "cleaver", "scythe" })
	local isSheriff = hasToolNamed(player, { "gun", "revolver", "pistol", "blaster", "raygun" })
	if isMurder then return "Murder" end
	if isSheriff then
		if RoleTracker.LastHeroUserId == player.UserId then return "Hero" end
		return "Sheriff"
	end
	if RoleTracker.LastHeroUserId == player.UserId then return "Hero" end
	return "Innocent"
end

local function updateHeroTracking()
	scanDroppedGun()
	local currentSheriffExists = false
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local hasGun = hasToolNamed(plr, { "gun", "revolver", "pistol", "blaster", "raygun" })
			local hasKnife = hasToolNamed(plr, { "knife", "blade", "dagger", "cleaver", "scythe" })
			if hasGun and not hasKnife then currentSheriffExists = true end
		end
	end
	if RoleTracker.DroppedGunPart then
		local gunPos = RoleTracker.DroppedGunPart.Position
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= LocalPlayer then
				local hrp = getHRP(plr)
				if hrp and (hrp.Position - gunPos).Magnitude < 12 then
					local isMurder = hasToolNamed(plr, { "knife", "blade", "dagger", "cleaver", "scythe" })
					if not isMurder then RoleTracker.LastHeroUserId = plr.UserId end
				end
			end
		end
	elseif not currentSheriffExists and RoleTracker.LastHeroUserId then
		local heroPlr = Players:GetPlayerByUserId(RoleTracker.LastHeroUserId)
		if heroPlr and not hasToolNamed(heroPlr, { "gun", "revolver", "pistol", "blaster", "raygun" }) then
			RoleTracker.LastHeroUserId = nil
		end
	end
end

local ROLE_COLORS = {
	Murder = Color3.fromRGB(255, 45, 45),
	Sheriff = Color3.fromRGB(45, 130, 255),
	Hero = Color3.fromRGB(255, 220, 45),
	Innocent = Color3.fromRGB(220, 220, 220),
}

local function getRoleColor(role)
	if role == "Murder" and MhznxScripts.Config.ESP.Murder then return ROLE_COLORS.Murder end
	if role == "Sheriff" and MhznxScripts.Config.ESP.Sheriff then return ROLE_COLORS.Sheriff end
	if role == "Hero" and MhznxScripts.Config.ESP.Hero then return ROLE_COLORS.Hero end
	return ROLE_COLORS.Innocent
end

---------------------------------------------------------------------
-- 2. VISUAIS (ESP BOX, LINE, ESQUELETO, NOME, ROLES)
---------------------------------------------------------------------
local DrawingAvailable = (type(Drawing) == "table" and type(Drawing.new) == "function")
local ESPObjects = {}

local SKELETON_PAIRS_R15 = {
	{ "Head", "UpperTorso" }, { "UpperTorso", "LowerTorso" },
	{ "UpperTorso", "LeftUpperArm" }, { "LeftUpperArm", "LeftLowerArm" }, { "LeftLowerArm", "LeftHand" },
	{ "UpperTorso", "RightUpperArm" }, { "RightUpperArm", "RightLowerArm" }, { "RightLowerArm", "RightHand" },
	{ "LowerTorso", "LeftUpperLeg" }, { "LeftUpperLeg", "LeftLowerLeg" }, { "LeftLowerLeg", "LeftFoot" },
	{ "LowerTorso", "RightUpperLeg" }, { "RightUpperLeg", "RightLowerLeg" }, { "RightLowerLeg", "RightFoot" },
}

local SKELETON_PAIRS_R6 = {
	{ "Head", "Torso" }, { "Torso", "Left Arm" }, { "Torso", "Right Arm" },
	{ "Torso", "Left Leg" }, { "Torso", "Right Leg" },
}

local function getCharacterScreenBox(hrp, head)
	local topWorld = head.Position + Vector3.new(0, head.Size.Y * 0.5 + 0.35, 0)
	local bottomWorld = hrp.Position - Vector3.new(0, 3.0, 0)

	local topScreen, topOk = Camera:WorldToViewportPoint(topWorld)
	local bottomScreen, botOk = Camera:WorldToViewportPoint(bottomWorld)
	local centerScreen, centerOk = Camera:WorldToViewportPoint(hrp.Position)

	if centerScreen.Z <= 0 and topScreen.Z <= 0 and bottomScreen.Z <= 0 then
		return nil
	end

	local height = math.abs(bottomScreen.Y - topScreen.Y)
	if height < 10 then
		local dist = math.max(1, (Camera.CFrame.Position - hrp.Position).Magnitude)
		height = math.clamp((1 / dist) * 320, 14, 600)
	end

	local width = height * 0.56
	local centerX = centerOk and centerScreen.X or ((topScreen.X + bottomScreen.X) * 0.5)
	local topY = topOk and topScreen.Y or (centerScreen.Y - height * 0.5)
	local bottomY = botOk and bottomScreen.Y or (topY + height)

	return Vector2.new(centerX - width * 0.5, topY), Vector2.new(width, math.max(10, bottomY - topY)), Vector2.new(centerX, bottomY)
end

local function createESP(player)
	if player == LocalPlayer or ESPObjects[player] then return end
	local entry = { Box = nil, Line = nil, Bones = {}, Highlight = nil, Billboard = nil, NameLabel = nil }
	if DrawingAvailable then
		entry.Box = Drawing.new("Square")
		entry.Box.Thickness = 1.6
		entry.Box.Filled = false
		entry.Box.Visible = false

		entry.Line = Drawing.new("Line")
		entry.Line.Thickness = 1.4
		entry.Line.Visible = false

		for i = 1, #SKELETON_PAIRS_R15 do
			local bone = Drawing.new("Line")
			bone.Thickness = 1.4
			bone.Visible = false
			entry.Bones[i] = bone
		end
	end
	ESPObjects[player] = entry
end

local function ensureNameBillboard(player, entry, head, role, color)
	if not MhznxScripts.Config.ESP.Name then
		if entry.Billboard then entry.Billboard.Enabled = false end
		return
	end
	if not entry.Billboard then
		local bb = Instance.new("BillboardGui")
		bb.Name = "MhznxNameESP"
		bb.AlwaysOnTop = true
		bb.Size = UDim2.fromOffset(160, 26)
		bb.StudsOffset = Vector3.new(0, 2.3, 0)

		local lbl = Instance.new("TextLabel")
		lbl.Size = UDim2.fromScale(1, 1)
		lbl.BackgroundTransparency = 1
		lbl.Font = Enum.Font.GothamBold
		lbl.TextSize = 13
		lbl.TextStrokeTransparency = 0.25
		lbl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
		lbl.Parent = bb

		entry.Billboard = bb
		entry.NameLabel = lbl
	end
	if entry.Billboard.Adornee ~= head then entry.Billboard.Adornee = head end
	local parent = getGuiParent()
	if entry.Billboard.Parent ~= parent then entry.Billboard.Parent = parent end
	entry.NameLabel.Text = string.format("%s [%s]", player.DisplayName, role)
	entry.NameLabel.TextColor3 = color
	entry.Billboard.Enabled = true
end

local function hideESP(entry)
	if not entry then return end
	if entry.Box then entry.Box.Visible = false end
	if entry.Line then entry.Line.Visible = false end
	for _, bone in ipairs(entry.Bones) do bone.Visible = false end
	if entry.Highlight then entry.Highlight.Enabled = false end
	if entry.Billboard then entry.Billboard.Enabled = false end
end

local function removeESP(player)
	local entry = ESPObjects[player]
	if not entry then return end
	pcall(function()
		if entry.Box then entry.Box:Remove() end
		if entry.Line then entry.Line:Remove() end
		for _, bone in ipairs(entry.Bones) do bone:Remove() end
		if entry.Highlight then entry.Highlight:Destroy() end
		if entry.Billboard then entry.Billboard:Destroy() end
	end)
	ESPObjects[player] = nil
end

for _, plr in ipairs(Players:GetPlayers()) do createESP(plr) end
Players.PlayerAdded:Connect(createESP)
Players.PlayerRemoving:Connect(removeESP)

local function ensureRoleHighlight(player, entry, role, color)
	local char = getCharacter(player)
	if not char then
		if entry.Highlight then entry.Highlight.Enabled = false end
		return
	end
	local shouldHighlight =
		(role == "Murder" and MhznxScripts.Config.ESP.Murder)
		or (role == "Sheriff" and MhznxScripts.Config.ESP.Sheriff)
		or (role == "Hero" and MhznxScripts.Config.ESP.Hero)

	if not shouldHighlight then
		if entry.Highlight then entry.Highlight.Enabled = false end
		return
	end
	if not entry.Highlight then
		local hl = Instance.new("Highlight")
		hl.Name = "MhznxRoleHighlight"
		hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		hl.FillTransparency = 0.55
		hl.OutlineTransparency = 0
		hl.Parent = char
		entry.Highlight = hl
	elseif entry.Highlight.Parent ~= char then
		entry.Highlight.Parent = char
	end
	entry.Highlight.FillColor = color
	entry.Highlight.OutlineColor = color
	entry.Highlight.Enabled = true
end

local function updateESP()
	updateHeroTracking()
	local viewport = Camera.ViewportSize
	local bottomCenter = Vector2.new(viewport.X * 0.5, viewport.Y)

	for player, entry in pairs(ESPObjects) do
		local char = getCharacter(player)
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		local head = char and char:FindFirstChild("Head")

		if not char or not hum or hum.Health <= 0 or not hrp or not head then
			hideESP(entry)
			continue
		end

		local role = getPlayerRole(player)
		local color = getRoleColor(role)
		ensureRoleHighlight(player, entry, role, color)
		ensureNameBillboard(player, entry, head, role, color)
		if not DrawingAvailable then continue end

		local boxPos, boxSize, footCenter = getCharacterScreenBox(hrp, head)
		if not boxPos then
			hideESP(entry)
			continue
		end

		if entry.Box then
			entry.Box.Visible = MhznxScripts.Config.ESP.Box
			if MhznxScripts.Config.ESP.Box then
				entry.Box.Color = color
				entry.Box.Position = boxPos
				entry.Box.Size = boxSize
			end
		end

		if entry.Line then
			entry.Line.Visible = MhznxScripts.Config.ESP.Line
			if MhznxScripts.Config.ESP.Line then
				entry.Line.Color = color
				entry.Line.From = bottomCenter
				entry.Line.To = footCenter
			end
		end

		local pairsList = (hum.RigType == Enum.HumanoidRigType.R15) and SKELETON_PAIRS_R15 or SKELETON_PAIRS_R6
		for i, bone in ipairs(entry.Bones) do
			if MhznxScripts.Config.ESP.Skeleton and i <= #pairsList then
				local pA = char:FindFirstChild(pairsList[i][1])
				local pB = char:FindFirstChild(pairsList[i][2])
				if pA and pB and pA:IsA("BasePart") and pB:IsA("BasePart") then
					local vA, okA = Camera:WorldToViewportPoint(pA.Position)
					local vB, okB = Camera:WorldToViewportPoint(pB.Position)
					if okA and okB then
						bone.Color = color
						bone.From = Vector2.new(vA.X, vA.Y)
						bone.To = Vector2.new(vB.X, vB.Y)
						bone.Visible = true
					else
						bone.Visible = false
					end
				else
					bone.Visible = false
				end
			else
				bone.Visible = false
			end
		end
	end
end

---------------------------------------------------------------------
-- 3. AIMBOT + HITBOX MM2 (1 A 20 + CUBO VERMELHO VISÍVEL)
---------------------------------------------------------------------
local HitboxBackup = {}
local HitboxVisuals = {}

local function clearHitboxVisual(hrp)
	local box = HitboxVisuals[hrp]
	if box then
		pcall(function() box:Destroy() end)
		HitboxVisuals[hrp] = nil
	end
end

local function restoreHitboxForHRP(hrp)
	clearHitboxVisual(hrp)
	local data = HitboxBackup[hrp]
	if data and hrp and hrp.Parent then
		pcall(function()
			hrp.Size = data.Size
			hrp.Transparency = data.Transparency
			hrp.CanCollide = data.CanCollide
			hrp.Massless = data.Massless
		end)
	end
	HitboxBackup[hrp] = nil
end

local function restoreHitboxes()
	for hrp in pairs(HitboxBackup) do restoreHitboxForHRP(hrp) end
	for hrp in pairs(HitboxVisuals) do clearHitboxVisual(hrp) end
	table.clear(HitboxBackup)
	table.clear(HitboxVisuals)
end

local function isMM2HitboxTarget(plr)
	if not plr or plr == LocalPlayer then return false end
	local role = getPlayerRole(plr)
	if role ~= "Murder" and role ~= "Sheriff" and role ~= "Hero" then return false end
	local char = getCharacter(plr)
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	return char and hum and hum.Health > 0
end

local function ensureHitboxBox(hrp, sizeVec)
	local box = HitboxVisuals[hrp]
	if not box or not box.Parent then
		box = Instance.new("BoxHandleAdornment")
		box.Name = "MhznxHitboxBox"
		box.AlwaysOnTop = true
		box.ZIndex = 10
		box.Adornee = hrp
		box.Color3 = HITBOX_RED
		box.Transparency = 0.65
		box.Parent = getGuiParent()
		HitboxVisuals[hrp] = box
	end
	box.Size = sizeVec
	box.Visible = true
end

local function updateHitbox()
	if not MhznxScripts.Config.Aimbot.Hitbox then
		if next(HitboxBackup) ~= nil or next(HitboxVisuals) ~= nil then
			restoreHitboxes()
		end
		return
	end
	local level = math.clamp(math.floor(tonumber(MhznxScripts.Config.Aimbot.HitboxLevel) or 9), 1, #HITBOX_SIZES)
	local sizeVal = HITBOX_SIZES[level]
	local targetSize = Vector3.new(sizeVal, sizeVal, sizeVal)
	local transVal = math.clamp(MhznxScripts.Config.Aimbot.HitboxTransparency or 0.75, 0, 1)

	for hrp, data in pairs(HitboxBackup) do
		if not hrp or not hrp.Parent or (data.Owner and not isMM2HitboxTarget(data.Owner)) then
			restoreHitboxForHRP(hrp)
		end
	end

	for _, plr in ipairs(Players:GetPlayers()) do
		if isMM2HitboxTarget(plr) then
			local hrp = getHRP(plr)
			if hrp then
				if not HitboxBackup[hrp] then
					HitboxBackup[hrp] = {
						Owner = plr,
						Size = hrp.Size,
						Transparency = hrp.Transparency,
						CanCollide = hrp.CanCollide,
						Massless = hrp.Massless,
					}
				end
				pcall(function()
					hrp.Size = targetSize
					hrp.Transparency = transVal
					hrp.CanCollide = false
					hrp.Massless = true
				end)
				ensureHitboxBox(hrp, targetSize)
			end
		end
	end
end

Players.PlayerRemoving:Connect(function(plr)
	local hrp = getHRP(plr)
	if hrp then
		HitboxBackup[hrp] = nil
		clearHitboxVisual(hrp)
	end
end)

local function isValidLockTarget(plr)
	if not plr or plr == LocalPlayer then return false end
	local role = getPlayerRole(plr)
	if role ~= "Murder" and role ~= "Sheriff" and role ~= "Hero" then return false end
	local char = getCharacter(plr)
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	local part = char and (char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Head"))
	if not char or not hum or hum.Health <= 0 or not part then return false end
	local myHRP = getHRP(LocalPlayer)
	if myHRP and (part.Position - myHRP.Position).Magnitude > MhznxScripts.Config.Aimbot.MaxDistance then return false end
	return part
end

local function pickLockTarget()
	if isValidLockTarget(RoleTracker.LockedPlayer) then
		return RoleTracker.LockedPlayer, isValidLockTarget(RoleTracker.LockedPlayer)
	end
	RoleTracker.LockedPlayer = nil
	local center = Vector2.new(Camera.ViewportSize.X * 0.5, Camera.ViewportSize.Y * 0.5)
	local bestPlr, bestPart, bestDist = nil, nil, math.huge
	for _, plr in ipairs(Players:GetPlayers()) do
		local part = isValidLockTarget(plr)
		if part then
			local screenPos, onScreen = Camera:WorldToViewportPoint(part.Position)
			if onScreen then
				local d = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
				if d < bestDist then bestDist = d; bestPlr = plr; bestPart = part end
			end
		end
	end
	RoleTracker.LockedPlayer = bestPlr
	return bestPlr, bestPart
end

local function updateAimbot()
	if not MhznxScripts.Config.Aimbot.Enabled then RoleTracker.LockedPlayer = nil; return end
	if MhznxScripts.Config.Aimbot.OnlyWithGun and not localPlayerHasGun() then RoleTracker.LockedPlayer = nil; return end
	local _, targetPart = pickLockTarget()
	if targetPart then Camera.CFrame = CFrame.lookAt(Camera.CFrame.Position, targetPart.Position) end
end

---------------------------------------------------------------------
-- 4. MOVIMENTAÇÃO
---------------------------------------------------------------------
local flyBodyVel, flyBodyGyro

local function setFlyState(enabled)
	local char = getCharacter(LocalPlayer)
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if enabled and hrp and hum then
		hum.PlatformStand = true
		if not flyBodyVel then
			flyBodyVel = Instance.new("BodyVelocity")
			flyBodyVel.MaxForce = Vector3.new(1e5, 1e5, 1e5)
			flyBodyVel.Parent = hrp
		end
		if not flyBodyGyro then
			flyBodyGyro = Instance.new("BodyGyro")
			flyBodyGyro.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
			flyBodyGyro.P = 9e4
			flyBodyGyro.Parent = hrp
		end
	else
		if flyBodyVel then flyBodyVel:Destroy(); flyBodyVel = nil end
		if flyBodyGyro then flyBodyGyro:Destroy(); flyBodyGyro = nil end
		if hum then hum.PlatformStand = false end
	end
end

RunService.Stepped:Connect(function()
	local char = getCharacter(LocalPlayer)
	if not char then return end
	if MhznxScripts.Config.GUI.Noclip then
		for _, part in ipairs(char:GetDescendants()) do
			if part:IsA("BasePart") then part.CanCollide = false end
		end
	end
	local hum = char:FindFirstChildOfClass("Humanoid")
	if hum and hum.WalkSpeed ~= MhznxScripts.Config.GUI.WalkSpeed then
		hum.WalkSpeed = MhznxScripts.Config.GUI.WalkSpeed
	end
end)

UserInputService.JumpRequest:Connect(function()
	if not MhznxScripts.Config.GUI.InfiniteJump then return end
	local char = getCharacter(LocalPlayer)
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
end)

local function updateFly()
	if not MhznxScripts.Config.GUI.Fly then
		if flyBodyVel or flyBodyGyro then setFlyState(false) end
		return
	end
	local char = getCharacter(LocalPlayer)
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if not hrp or not hum then return end
	if not flyBodyVel or not flyBodyGyro then setFlyState(true) end
	local moveDir = hum.MoveDirection
	local vertical = 0
	if UserInputService:IsKeyDown(Enum.KeyCode.Space) then vertical += 1 end
	if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then vertical -= 1 end
	local vel = Vector3.zero
	if moveDir.Magnitude > 0 then
		local right = Camera.CFrame.RightVector
		local side = moveDir:Dot(right)
		vel = (Camera.CFrame.LookVector * moveDir:Dot(Camera.CFrame.LookVector) + right * side)
		if vel.Magnitude > 0 then vel = vel.Unit * MhznxScripts.Config.GUI.FlySpeed end
	end
	vel += Vector3.new(0, vertical * MhznxScripts.Config.GUI.FlySpeed, 0)
	flyBodyVel.Velocity = vel
	flyBodyGyro.CFrame = Camera.CFrame
end

---------------------------------------------------------------------
-- 5. INTERFACE
---------------------------------------------------------------------
local function addBlueStroke(instance, thickness)
	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(35, 130, 255)
	stroke.Thickness = thickness or 2
	stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	stroke.Parent = instance
end

local function buildUI()
	local parentGui = getGuiParent()
	local old = parentGui:FindFirstChild("MhznxScripts_MM2")
	if old then old:Destroy() end

	local gui = Instance.new("ScreenGui")
	gui.Name = "MhznxScripts_MM2"
	gui.ResetOnSpawn = false
	gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	gui.Parent = parentGui

	local main = Instance.new("Frame")
	main.Size = UDim2.fromOffset(485, 340)
	main.Position = UDim2.fromScale(0.5, 0.5)
	main.AnchorPoint = Vector2.new(0.5, 0.5)
	main.BackgroundColor3 = Color3.fromRGB(12, 24, 46)
	main.BorderSizePixel = 0
	main.Active = true
	main.Draggable = true
	main.ZIndex = 5
	main.Parent = gui
	Instance.new("UICorner", main).CornerRadius = UDim.new(0, 22)
	addBlueStroke(main, 3)

	local topbar = Instance.new("Frame")
	topbar.Size = UDim2.new(1, 0, 0, 44)
	topbar.BackgroundColor3 = Color3.fromRGB(18, 42, 82)
	topbar.BorderSizePixel = 0
	topbar.ZIndex = 6
	topbar.Parent = main
	Instance.new("UICorner", topbar).CornerRadius = UDim.new(0, 22)
	addBlueStroke(topbar, 1.5)

	local title = Instance.new("TextLabel")
	title.Size = UDim2.new(1, -96, 1, 0)
	title.Position = UDim2.fromOffset(16, 0)
	title.BackgroundTransparency = 1
	title.Text = "MhznxScripts  |  Murder Mystery 2"
	title.TextColor3 = Color3.fromRGB(220, 240, 255)
	title.Font = Enum.Font.GothamBold
	title.TextSize = 14
	title.TextXAlignment = Enum.TextXAlignment.Left
	title.ZIndex = 7
	title.Parent = topbar

	local minimizeBtn = Instance.new("TextButton")
	minimizeBtn.Size = UDim2.fromOffset(72, 28)
	minimizeBtn.Position = UDim2.new(1, -84, 0.5, -14)
	minimizeBtn.BackgroundColor3 = Color3.fromRGB(28, 95, 205)
	minimizeBtn.Text = "Minimizar"
	minimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	minimizeBtn.Font = Enum.Font.GothamBold
	minimizeBtn.TextSize = 11
	minimizeBtn.ZIndex = 8
	minimizeBtn.Parent = topbar
	Instance.new("UICorner", minimizeBtn).CornerRadius = UDim.new(1, 0)

	local sidebar = Instance.new("Frame")
	sidebar.Size = UDim2.new(0, 134, 1, -56)
	sidebar.Position = UDim2.fromOffset(10, 50)
	sidebar.BackgroundColor3 = Color3.fromRGB(15, 33, 64)
	sidebar.BorderSizePixel = 0
	sidebar.ZIndex = 6
	sidebar.Parent = main
	Instance.new("UICorner", sidebar).CornerRadius = UDim.new(0, 16)
	addBlueStroke(sidebar, 1.5)

	local contentArea = Instance.new("Frame")
	contentArea.Size = UDim2.new(1, -158, 1, -56)
	contentArea.Position = UDim2.fromOffset(150, 50)
	contentArea.BackgroundTransparency = 1
	contentArea.ZIndex = 6
	contentArea.Parent = main

	local tabs, tabButtons = {}, {}

	local function createTabPage(name)
		local page = Instance.new("ScrollingFrame")
		page.Name = name .. "_Page"
		page.Size = UDim2.new(1, -8, 1, -8)
		page.Position = UDim2.fromOffset(4, 4)
		page.BackgroundTransparency = 1
		page.ScrollBarThickness = 4
		page.Visible = false
		page.ZIndex = 7
		page.Parent = contentArea
		local layout = Instance.new("UIListLayout")
		layout.Padding = UDim.new(0, 8)
		layout.Parent = page
		return page
	end

	local homePage = createTabPage("Home")
	local visualsPage = createTabPage("Visuais")
	local aimbotPage = createTabPage("Aimbot")
	local autoArmPage = createTabPage("Auto Arm")
	local graficosPage = createTabPage("Gráficos")
	local guiPage = createTabPage("GUI")

	local function selectTab(name)
		for k, page in pairs(tabs) do page.Visible = (k == name) end
		for k, btn in pairs(tabButtons) do
			btn.BackgroundColor3 = (k == name) and Color3.fromRGB(35, 115, 235) or Color3.fromRGB(22, 48, 92)
		end
	end

	local function addTabButton(name, orderY, page)
		tabs[name] = page
		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(1, -16, 0, 34)
		btn.Position = UDim2.fromOffset(8, orderY)
		btn.BackgroundColor3 = Color3.fromRGB(22, 48, 92)
		btn.Text = name
		btn.TextColor3 = Color3.fromRGB(255, 255, 255)
		btn.Font = Enum.Font.GothamBold
		btn.TextSize = 13
		btn.BorderSizePixel = 0
		btn.ZIndex = 7
		btn.Parent = sidebar
		Instance.new("UICorner", btn).CornerRadius = UDim.new(1, 0)
		addBlueStroke(btn, 1)
		tabButtons[name] = btn
		btn.MouseButton1Click:Connect(function() selectTab(name) end)
	end

	addTabButton("Home", 8, homePage)
	addTabButton("Visuais", 48, visualsPage)
	addTabButton("Aimbot", 88, aimbotPage)
	addTabButton("Auto Arm", 128, autoArmPage)
	addTabButton("Gráficos", 168, graficosPage)
	addTabButton("GUI", 208, guiPage)

	local homeCard = Instance.new("Frame")
	homeCard.Size = UDim2.new(1, 0, 0, 136)
	homeCard.BackgroundColor3 = Color3.fromRGB(18, 42, 82)
	homeCard.BorderSizePixel = 0
	homeCard.ZIndex = 8
	homeCard.Parent = homePage
	Instance.new("UICorner", homeCard).CornerRadius = UDim.new(0, 14)
	addBlueStroke(homeCard, 1.5)

	local homeText = Instance.new("TextLabel")
	homeText.Size = UDim2.new(1, -16, 1, -16)
	homeText.Position = UDim2.fromOffset(8, 8)
	homeText.BackgroundTransparency = 1
	homeText.TextXAlignment = Enum.TextXAlignment.Left
	homeText.TextYAlignment = Enum.TextYAlignment.Top
	homeText.TextColor3 = Color3.fromRGB(230, 245, 255)
	homeText.Font = Enum.Font.GothamMedium
	homeText.TextSize = 14
	homeText.ZIndex = 9
	homeText.Text = table.concat({
		"Criado por:MhznxScripts",
		"Dono:MhznxScripts",
		"Tiktok:Mhznx_edits",
		"",
		"Jogo: Murder Mystery 2",
	}, "\n")
	homeText.Parent = homeCard

	local function addToggle(parent, labelText, subText, initial, onChanged)
		local row = Instance.new("Frame")
		row.Size = UDim2.new(1, 0, 0, subText and 54 or 40)
		row.BackgroundColor3 = Color3.fromRGB(18, 42, 82)
		row.BorderSizePixel = 0
		row.ZIndex = 8
		row.Parent = parent
		Instance.new("UICorner", row).CornerRadius = UDim.new(0, 14)
		addBlueStroke(row, 1.2)

		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(1, -12, 1, -8)
		btn.Position = UDim2.fromOffset(6, 4)
		btn.BackgroundColor3 = initial and Color3.fromRGB(25, 130, 235) or Color3.fromRGB(24, 52, 98)
		btn.TextColor3 = Color3.fromRGB(255, 255, 255)
		btn.Font = Enum.Font.GothamBold
		btn.TextSize = 13
		btn.TextXAlignment = Enum.TextXAlignment.Left
		btn.BorderSizePixel = 0
		btn.ZIndex = 9
		btn.Parent = row
		Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 12)

		local state = initial
		local function refreshText()
			local status = state and "[ON]" or "[OFF]"
			btn.Text = subText and string.format("  %s  %s\n  %s", status, labelText, subText) or string.format("  %s  %s", status, labelText)
			btn.BackgroundColor3 = state and Color3.fromRGB(25, 130, 235) or Color3.fromRGB(24, 52, 98)
		end
		refreshText()
		btn.MouseButton1Click:Connect(function()
			state = not state
			refreshText()
			onChanged(state)
		end)
	end

	local function addActionButton(parent, labelText, subText, onClick)
		local row = Instance.new("Frame")
		row.Size = UDim2.new(1, 0, 0, subText and 54 or 42)
		row.BackgroundColor3 = Color3.fromRGB(18, 42, 82)
		row.BorderSizePixel = 0
		row.ZIndex = 8
		row.Parent = parent
		Instance.new("UICorner", row).CornerRadius = UDim.new(0, 14)
		addBlueStroke(row, 1.2)

		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(1, -12, 1, -8)
		btn.Position = UDim2.fromOffset(6, 4)
		btn.BackgroundColor3 = Color3.fromRGB(28, 95, 205)
		btn.TextColor3 = Color3.fromRGB(255, 255, 255)
		btn.Font = Enum.Font.GothamBold
		btn.TextSize = 13
		btn.TextXAlignment = Enum.TextXAlignment.Left
		btn.BorderSizePixel = 0
		btn.ZIndex = 9
		btn.Text = subText and string.format("  %s\n  %s", labelText, subText) or ("  " .. labelText)
		btn.Parent = row
		Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 12)
		btn.MouseButton1Click:Connect(onClick)
	end

	addToggle(visualsPage, "ESP Box", nil, false, function(v) MhznxScripts.Config.ESP.Box = v end)
	addToggle(visualsPage, "ESP Line", nil, false, function(v) MhznxScripts.Config.ESP.Line = v end)
	addToggle(visualsPage, "ESP Esqueleto", nil, false, function(v) MhznxScripts.Config.ESP.Skeleton = v end)
	addToggle(visualsPage, "ESP Nome", "nome acima da cabeça", false, function(v) MhznxScripts.Config.ESP.Name = v end)
	addToggle(visualsPage, "ESP Murder (Vermelho)", nil, false, function(v) MhznxScripts.Config.ESP.Murder = v end)
	addToggle(visualsPage, "ESP Sheriff (Azul)", nil, false, function(v) MhznxScripts.Config.ESP.Sheriff = v end)
	addToggle(visualsPage, "ESP Hero (Amarelo - arma)", nil, false, function(v) MhznxScripts.Config.ESP.Hero = v end)

	addToggle(aimbotPage, "Aimbot", "obs: apenas se estiver com a arma", false, function(v) MhznxScripts.Config.Aimbot.Enabled = v end)
	addToggle(aimbotPage, "Hitbox MM2", "cubo vermelho nos Murder, Sheriff e Hero", false, function(v)
		MhznxScripts.Config.Aimbot.Hitbox = v
		if not v then restoreHitboxes() end
	end)

	local hbRow = Instance.new("Frame")
	hbRow.Size = UDim2.new(1, 0, 0, 44)
	hbRow.BackgroundColor3 = Color3.fromRGB(18, 42, 82)
	hbRow.BorderSizePixel = 0
	hbRow.ZIndex = 8
	hbRow.Parent = aimbotPage
	Instance.new("UICorner", hbRow).CornerRadius = UDim.new(0, 14)
	addBlueStroke(hbRow, 1.2)

	local hbLabel = Instance.new("TextLabel")
	hbLabel.Size = UDim2.new(1, -108, 1, 0)
	hbLabel.Position = UDim2.fromOffset(14, 0)
	hbLabel.BackgroundTransparency = 1
	hbLabel.Text = "Hitbox (1-20)"
	hbLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
	hbLabel.Font = Enum.Font.GothamBold
	hbLabel.TextSize = 13
	hbLabel.TextXAlignment = Enum.TextXAlignment.Left
	hbLabel.ZIndex = 9
	hbLabel.Parent = hbRow

	local hbInput = Instance.new("TextBox")
	hbInput.Size = UDim2.fromOffset(86, 30)
	hbInput.Position = UDim2.new(1, -96, 0.5, -15)
	hbInput.BackgroundColor3 = Color3.fromRGB(12, 26, 52)
	hbInput.Text = tostring(MhznxScripts.Config.Aimbot.HitboxLevel)
	hbInput.PlaceholderText = "1-20"
	hbInput.TextColor3 = Color3.fromRGB(255, 255, 255)
	hbInput.Font = Enum.Font.GothamBold
	hbInput.TextSize = 13
	hbInput.ClearTextOnFocus = false
	hbInput.ZIndex = 9
	hbInput.Parent = hbRow
	Instance.new("UICorner", hbInput).CornerRadius = UDim.new(0, 10)
	addBlueStroke(hbInput, 1.2)

	hbInput.FocusLost:Connect(function()
		local num = tonumber(hbInput.Text)
		if num then
			num = math.clamp(math.floor(num), 1, #HITBOX_SIZES)
			MhznxScripts.Config.Aimbot.HitboxLevel = num
			hbInput.Text = tostring(num)
		else
			hbInput.Text = tostring(MhznxScripts.Config.Aimbot.HitboxLevel)
		end
	end)

	addActionButton(autoArmPage, "TP Arma e Voltar", "vai em cima da GunDrop e volta", function()
		tpGunAndReturn(MhznxScripts.Config.AutoArm.ReturnDelay)
	end)
	addToggle(autoArmPage, "Auto Arm", "puxa na arma quando cair no chão", false, function(v)
		MhznxScripts.Config.AutoArm.Enabled = v
	end)

	addToggle(graficosPage, "Anti Lag", "deixa mais feio e reduz travamentos", false, function(v)
		MhznxScripts.Config.Graficos.AntiLag = v
		applyAntiLag(v)
	end)
	addToggle(graficosPage, "Clear Drive Graphics", "deixa o jogo mais claro e limpo", false, function(v)
		MhznxScripts.Config.Graficos.ClearDriveGraphics = v
		applyClearDriveGraphics(v)
	end)

	addToggle(guiPage, "Noclip", "atravessar parede", false, function(v) MhznxScripts.Config.GUI.Noclip = v end)
	addToggle(guiPage, "Fly", "voar", false, function(v)
		MhznxScripts.Config.GUI.Fly = v
		setFlyState(v)
	end)

	local speedRow = Instance.new("Frame")
	speedRow.Size = UDim2.new(1, 0, 0, 44)
	speedRow.BackgroundColor3 = Color3.fromRGB(18, 42, 82)
	speedRow.BorderSizePixel = 0
	speedRow.ZIndex = 8
	speedRow.Parent = guiPage
	Instance.new("UICorner", speedRow).CornerRadius = UDim.new(0, 14)
	addBlueStroke(speedRow, 1.2)

	local speedLabel = Instance.new("TextLabel")
	speedLabel.Size = UDim2.new(1, -108, 1, 0)
	speedLabel.Position = UDim2.fromOffset(14, 0)
	speedLabel.BackgroundTransparency = 1
	speedLabel.Text = "Velocidade"
	speedLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
	speedLabel.Font = Enum.Font.GothamBold
	speedLabel.TextSize = 13
	speedLabel.TextXAlignment = Enum.TextXAlignment.Left
	speedLabel.ZIndex = 9
	speedLabel.Parent = speedRow

	local speedInput = Instance.new("TextBox")
	speedInput.Size = UDim2.fromOffset(86, 30)
	speedInput.Position = UDim2.new(1, -96, 0.5, -15)
	speedInput.BackgroundColor3 = Color3.fromRGB(12, 26, 52)
	speedInput.Text = tostring(MhznxScripts.Config.GUI.WalkSpeed)
	speedInput.PlaceholderText = "16"
	speedInput.TextColor3 = Color3.fromRGB(255, 255, 255)
	speedInput.Font = Enum.Font.GothamBold
	speedInput.TextSize = 13
	speedInput.ClearTextOnFocus = false
	speedInput.ZIndex = 9
	speedInput.Parent = speedRow
	Instance.new("UICorner", speedInput).CornerRadius = UDim.new(0, 10)
	addBlueStroke(speedInput, 1.2)

	speedInput.FocusLost:Connect(function()
		local num = tonumber(speedInput.Text)
		if num then
			num = math.clamp(num, 0, 250)
			MhznxScripts.Config.GUI.WalkSpeed = num
			speedInput.Text = tostring(num)
			local hum = getCharacter(LocalPlayer) and getCharacter(LocalPlayer):FindFirstChildOfClass("Humanoid")
			if hum then hum.WalkSpeed = num end
		else
			speedInput.Text = tostring(MhznxScripts.Config.GUI.WalkSpeed)
		end
	end)

	addToggle(guiPage, "Infinite Jump", "pula infinito", false, function(v) MhznxScripts.Config.GUI.InfiniteJump = v end)

	local minimizedBtn = Instance.new("ImageButton")
	minimizedBtn.Size = UDim2.fromOffset(66, 66)
	minimizedBtn.Position = UDim2.fromScale(0.04, 0.22)
	minimizedBtn.BackgroundColor3 = Color3.fromRGB(18, 42, 82)
	minimizedBtn.Image = MhznxScripts.MinimizeImageId
	minimizedBtn.ScaleType = Enum.ScaleType.Crop
	minimizedBtn.Active = true
	minimizedBtn.Selectable = true
	minimizedBtn.Visible = false
	minimizedBtn.ZIndex = 50
	minimizedBtn.Parent = gui
	Instance.new("UICorner", minimizedBtn).CornerRadius = UDim.new(1, 0)
	addBlueStroke(minimizedBtn, 3)

	local letterM = Instance.new("TextLabel")
	letterM.Size = UDim2.fromScale(1, 1)
	letterM.BackgroundTransparency = 1
	letterM.Text = "M"
	letterM.TextColor3 = Color3.fromRGB(255, 255, 255)
	letterM.TextStrokeTransparency = 0.25
	letterM.TextStrokeColor3 = Color3.fromRGB(12, 24, 46)
	letterM.Font = Enum.Font.GothamBlack
	letterM.TextSize = 28
	letterM.ZIndex = 51
	letterM.Parent = minimizedBtn

	local function setMinimized(state)
		main.Visible = not state
		minimizedBtn.Visible = state
	end
	minimizeBtn.MouseButton1Click:Connect(function() setMinimized(true) end)

	local dragging, dragMoved, dragInput = false, false, nil
	local dragStart, startPos = Vector2.zero, UDim2.new()
	minimizedBtn.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true; dragMoved = false; dragInput = input
			dragStart = Vector2.new(input.Position.X, input.Position.Y)
			startPos = minimizedBtn.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then dragging = false; dragInput = nil end
			end)
		end
	end)
	minimizedBtn.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end)
	UserInputService.InputChanged:Connect(function(input)
		if dragging and input == dragInput then
			local delta = Vector2.new(input.Position.X, input.Position.Y) - dragStart
			if delta.Magnitude > 8 then dragMoved = true end
			minimizedBtn.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		end
	end)
	minimizedBtn.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			if not dragMoved then setMinimized(false) end
			dragging = false; dragMoved = false; dragInput = nil
		end
	end)

	selectTab("Home")
end

local function updateAutoArm()
	if not MhznxScripts.Config.AutoArm.Enabled then return end
	if RoleTracker.IsTeleportingGun then return end
	if localPlayerHasGun() then return end
	if not findGunDrop() then return end
	local now = os.clock()
	if now - RoleTracker.LastAutoArmTime < MhznxScripts.Config.AutoArm.Cooldown then return end
	RoleTracker.LastAutoArmTime = now
	tpGunAndReturn(MhznxScripts.Config.AutoArm.ReturnDelay)
end

buildUI()

RunService.RenderStepped:Connect(function()
	pcall(updateESP)
	pcall(updateAimbot)
	pcall(updateHitbox)
	pcall(updateAutoArm)
	pcall(updateFly)
end)
