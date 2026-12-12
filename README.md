local Players, RunService, PPS, VIM, VU = game:GetService("Players"), game:GetService("RunService"), game:GetService("ProximityPromptService"), game:GetService("VirtualInputManager"), game:GetService("VirtualUser")
local lp = Players.LocalPlayer or Players.PlayerAdded:Wait()
local pg = lp:WaitForChild("PlayerGui")
if pg:FindFirstChild("PlainEvidenceGui") then pg.PlainEvidenceGui:Destroy() end

local sg = Instance.new("ScreenGui")
sg.Name, sg.ResetOnSpawn, sg.Parent = "PlainEvidenceGui", false, pg

local frame = Instance.new("Frame")
frame.Size, frame.Position = UDim2.new(0, 230, 0, 290), UDim2.new(0.5, -115, 0.5, -145)
frame.BackgroundColor3, frame.BorderSizePixel, frame.Active, frame.Draggable, frame.Parent = Color3.fromRGB(25, 25, 30), 0, true, true, sg

local title = Instance.new("TextLabel")
title.Size, title.Position, title.BackgroundTransparency = UDim2.new(1, -30, 0, 26), UDim2.new(0, 8, 0, 0), 1
title.Text, title.TextColor3, title.Font, title.TextSize, title.TextXAlignment, title.Parent = "Evidence Auto", Color3.new(1, 1, 1), Enum.Font.GothamBold, 13, Enum.TextXAlignment.Left, frame

local closeBtn = Instance.new("TextButton")
closeBtn.Size, closeBtn.Position, closeBtn.BackgroundColor3 = UDim2.new(0, 22, 0, 22), UDim2.new(1, -25, 0, 2), Color3.fromRGB(170, 45, 65)
closeBtn.Text, closeBtn.TextColor3, closeBtn.Font, closeBtn.TextSize, closeBtn.Parent = "X", Color3.new(1, 1, 1), Enum.Font.GothamBold, 11, frame

local autoGather, evidenceEsp, noclipFloat, instantPP, antiAfk, antiVoid, rescuingVoid = false, false, false, false, false, false, false
local deliverPos, lastSafePos, floatY = nil, nil, nil
local savedCanCollide, savedHoldDurations = {}, {}

local function randRange(minVal, maxVal)
	return math.random(math.floor(minVal * 100), math.floor(maxVal * 100)) / 100
end

local function makeBtn(text, y)
	local b = Instance.new("TextButton")
	b.Size, b.Position, b.BackgroundColor3 = UDim2.new(1, -16, 0, 26), UDim2.new(0, 8, 0, y), Color3.fromRGB(40, 40, 48)
	b.Text, b.TextColor3, b.Font, b.TextSize, b.Parent = text, Color3.new(1, 1, 1), Enum.Font.Gotham, 11, frame
	return b
end

local gatherBtn = makeBtn("Auto Gather: OFF", 30)
local espBtn = makeBtn("Evidence ESP: OFF", 60)
local tpNextBtn = makeBtn("TP Under Next Evidence", 90)
local setDelBtn = makeBtn("Set Deliver Pos", 120)
local tpDelBtn = makeBtn("TP Deliver Pos", 150)
local afkBtn = makeBtn("Anti-AFK: OFF", 180)
local voidBtn = makeBtn("Anti-Void: OFF", 210)

local function makeLbl(text, y, col)
	local l = Instance.new("TextLabel")
	l.Size, l.Position, l.BackgroundTransparency = UDim2.new(1, -16, 0, 18), UDim2.new(0, 8, 0, y), 1
	l.Text, l.TextColor3, l.Font, l.TextSize, l.TextXAlignment, l.Parent = text, col, Enum.Font.Gotham, 10, Enum.TextXAlignment.Left, frame
	return l
end

local statusLbl = makeLbl("UUIDs: 0 | Deliver: None", 242, Color3.fromRGB(190, 190, 200))
local actionLbl = makeLbl("State: Idle", 262, Color3.fromRGB(120, 200, 255))
local function setStateText(txt) actionLbl.Text = "State: " .. tostring(txt) end

local function applyInstantToPrompt(prompt)
	if not prompt or not prompt:IsA("ProximityPrompt") then return end
	if savedHoldDurations[prompt] == nil then savedHoldDurations[prompt] = prompt.HoldDuration end
	pcall(function() prompt.HoldDuration, prompt.RequiresLineOfSight = 0, false end)
end

local function setInstantPpState(enabled)
	instantPP = enabled and true or false
	if instantPP then
		pcall(function()
			for _, d in ipairs(workspace:GetDescendants()) do
				if d:IsA("ProximityPrompt") then applyInstantToPrompt(d) end
			end
		end)
	else
		for prompt, origDur in pairs(savedHoldDurations) do
			if prompt and prompt.Parent then pcall(function() prompt.HoldDuration = origDur end) end
		end
		table.clear(savedHoldDurations)
	end
end

local promptShownConn = PPS.PromptShown:Connect(function(p) if instantPP and sg.Parent then applyInstantToPrompt(p) end end)

local function setNoclipFloatState(enabled)
	noclipFloat = enabled and true or false
	if not noclipFloat then
		for part, wasCollidable in pairs(savedCanCollide) do
			if part and part.Parent then pcall(function() part.CanCollide = wasCollidable end) end
		end
		table.clear(savedCanCollide)
		floatY = nil
	else
		local hrp = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
		if hrp then floatY, hrp.AssemblyLinearVelocity = hrp.Position.Y, Vector3.zero end
	end
end

local stepConn = RunService.Stepped:Connect(function()
	if not noclipFloat or not sg.Parent then return end
	pcall(function()
		local char = lp.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		if not char or not hrp then return end
		for _, d in ipairs(char:GetDescendants()) do
			if d:IsA("BasePart") and d.CanCollide then
				if savedCanCollide[d] == nil then savedCanCollide[d] = true end
				d.CanCollide = false
			end
		end
		if not hrp.Anchored then
			floatY = floatY or hrp.Position.Y
			if hum and hum.MoveDirection.Magnitude < 0.05 then
				local vel = hrp.AssemblyLinearVelocity
				if vel.Y < 0 then hrp.AssemblyLinearVelocity = Vector3.new(vel.X * 0.5, 0, vel.Z * 0.5) end
				if math.abs(hrp.Position.Y - floatY) > 0.15 then
					hrp.CFrame = CFrame.new(hrp.Position.X, floatY, hrp.Position.Z) * hrp.CFrame.Rotation
				end
			else
				floatY = hrp.Position.Y
			end
		end
	end)
end)

lp.Idled:Connect(function() if antiAfk then pcall(function() VU:CaptureController(); VU:ClickButton2(Vector2.zero) end) end end)
local function getBackpackCount()
	local n = nil
	pcall(function()
		for _, gui in ipairs(pg:GetChildren()) do
			if gui ~= sg then
				for _, d in ipairs(gui:GetDescendants()) do
					if d:IsA("TextLabel") or d:IsA("TextButton") then
						local cur, max = string.match(tostring(d.Text or ""), "(%d+)%s*/%s*8")
						if cur and max then n = tonumber(cur); return end
					end
				end
			end
		end
	end)
	return n
end

local function isBackpackFull8() local c = getBackpackCount(); return c ~= nil and c >= 8 end
local function getDetectiveFolder() local data = workspace:FindFirstChild("Data"); return data and data:FindFirstChild("Detective") end
local function getInstancesFolder() local det = getDetectiveFolder(); local ev = det and det:FindFirstChild("Evidence"); return ev and ev:FindFirstChild("Instances") end

local function getEvidenceItems()
	local list, inst = {}, getInstancesFolder()
	if inst then for _, child in ipairs(inst:GetChildren()) do table.insert(list, child) end end
	return list
end

local function getItemPos(item)
	if not item or not item.Parent then return nil end
	if item:IsA("BasePart") then return item.Position end
	if item:IsA("Model") then
		if item.PrimaryPart then return item.PrimaryPart.Position end
		local ok, piv = pcall(function() return item:GetPivot() end)
		if ok and typeof(piv) == "CFrame" then return piv.Position end
	end
	local part = item:FindFirstChildWhichIsA("BasePart", true)
	if part then return part.Position end
	for _, d in ipairs(item:GetDescendants()) do
		if d:IsA("Model") then
			local ok, piv = pcall(function() return d:GetPivot() end)
			if ok and typeof(piv) == "CFrame" then return piv.Position end
		end
	end
	return nil
end

local function tpTo(pos, yOffset)
	if typeof(pos) ~= "Vector3" then return end
	pcall(function()
		local char = lp.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		if char and hrp then
			local t = pos + Vector3.new(0, yOffset or 0, 0)
			hrp.Anchored, hrp.AssemblyLinearVelocity, hrp.AssemblyAngularVelocity = false, Vector3.zero, Vector3.zero
			char:PivotTo(CFrame.new(t))
			hrp.CFrame = CFrame.new(t)
			if noclipFloat then floatY = t.Y end
		end
	end)
end

local function clearEsp()
	local inst = getInstancesFolder()
	if not inst then return end
	for _, d in ipairs(inst:GetDescendants()) do
		if d.Name == "EvdEspBox" then pcall(function() d:Destroy() end) end
	end
end

local function updateEsp()
	local items = getEvidenceItems()
	local delText = deliverPos and string.format("%d,%d,%d", deliverPos.X, deliverPos.Y, deliverPos.Z) or "None"
	local bagCur = getBackpackCount()
	statusLbl.Text = "UUIDs: " .. #items .. " | Deliver: " .. delText .. (bagCur and (" | Bag: " .. bagCur .. "/8") or "")
	if not evidenceEsp then clearEsp(); return end
	for _, m in ipairs(items) do
		local target = m:IsA("Model") and m or m:FindFirstChildWhichIsA("BasePart", true) or (m:IsA("BasePart") and m or nil)
		if target and not target:FindFirstChild("EvdEspBox") then
			local hl = Instance.new("Highlight")
			hl.Name, hl.FillColor, hl.OutlineColor, hl.Parent = "EvdEspBox", Color3.fromRGB(0, 170, 255), Color3.new(1, 1, 1), target
		end
	end
end

local function firePromptInstant(prompt)
	if not prompt or not prompt:IsA("ProximityPrompt") or not prompt.Enabled then return end
	applyInstantToPrompt(prompt)
	if type(fireproximityprompt) == "function" then pcall(fireproximityprompt, prompt) end
	pcall(function() prompt:InputHoldBegin(); task.wait(randRange(0.015, 0.04)); prompt:InputHoldEnd() end)
end

local function tapKey(key)
	if not VIM then return end
	pcall(function() VIM:SendKeyEvent(true, key, false, game); task.wait(randRange(0.015, 0.04)); VIM:SendKeyEvent(false, key, false, game) end)
end

local function triggerCollectAction(container)
	local triggeredPrompt, key = false, Enum.KeyCode.E
	local function scan(root)
		if not root then return end
		for _, d in ipairs(root:GetDescendants()) do
			if d:IsA("ProximityPrompt") and d.Enabled then
				triggeredPrompt = true
				if typeof(d.KeyboardKeyCode) == "EnumItem" then key = d.KeyboardKeyCode end
				firePromptInstant(d)
			elseif d:IsA("ClickDetector") and type(fireclickdetector) == "function" then
				pcall(fireclickdetector, d, 0)
			end
		end
	end
	scan(container)
	local det = getDetectiveFolder()
	if det and det:FindFirstChild("CatchPart") then scan(det.CatchPart) end
	tapKey(key)
	if not triggeredPrompt and VIM and workspace.CurrentCamera then
		local vp = workspace.CurrentCamera.ViewportSize
		pcall(function()
			VIM:SendMouseButtonEvent(vp.X * 0.5, vp.Y * 0.5, 0, true, game, 0)
			task.wait(randRange(0.015, 0.04))
			VIM:SendMouseButtonEvent(vp.X * 0.5, vp.Y * 0.5, 0, false, game, 0)
		end)
	end
end

local function collectAtItem(item, singleOnly)
	local hrp = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
	local pos = getItemPos(item)
	if not hrp or not pos then setStateText("No pos on " .. tostring(item and item.Name)); return false end
	if hrp.Position.Y > (workspace.FallenPartsDestroyHeight + 25) then lastSafePos = hrp.Position end
	local startBag = getBackpackCount()
	tpTo(pos + Vector3.new(0, -2.5, 0), 0)
	if singleOnly then
		setStateText("TP under " .. string.sub(tostring(item.Name), 1, 8))
		task.wait(randRange(0.12, 0.22))
		triggerCollectAction(item)
		return true
	end
	local holdDur = randRange(2.2, 2.9)
	local t0 = os.clock()
	while (os.clock() - t0) < holdDur do
		if not autoGather or not sg.Parent or isBackpackFull8() then break end
		local curBag = getBackpackCount()
		if startBag ~= nil and curBag ~= nil and curBag > startBag then break end
		setStateText("Under item... (" .. string.format("%.1fs", holdDur - (os.clock() - t0)) .. ")")
		if item and item.Parent then
			local curPos = getItemPos(item)
			if curPos then tpTo(curPos + Vector3.new(0, -2.5, 0), 0) end
		end
		triggerCollectAction(item)
		task.wait(randRange(0.12, 0.22))
	end
	return true
end

local function isDepositMatch(str)
	local s = string.lower(tostring(str or ""))
	return string.find(s, "deliver", 1, true)
		or string.find(s, "deposit", 1, true)
		or string.find(s, "submit", 1, true)
		or string.find(s, "turn", 1, true)
		or string.find(s, "evidence", 1, true)
end

local function fireDelivery()
	local hrp = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
	pcall(function()
		for _, d in ipairs(workspace:GetDescendants()) do
			if d:IsA("ProximityPrompt") and d.Enabled then
				if isDepositMatch(d.Parent and d.Parent.Name) or isDepositMatch(d.ActionText) or isDepositMatch(d.ObjectText) then
					firePromptInstant(d)
				end
			elseif d:IsA("ClickDetector") and type(fireclickdetector) == "function" then
				if isDepositMatch(d.Parent and d.Parent.Name) then pcall(fireclickdetector, d, 0) end
			elseif d:IsA("TouchTransmitter") and d.Parent and d.Parent:IsA("BasePart") and hrp and type(firetouchinterest) == "function" then
				if isDepositMatch(d.Parent.Name) or (d.Parent.Parent and isDepositMatch(d.Parent.Parent.Name)) then
					pcall(firetouchinterest, hrp, d.Parent, 0)
					task.wait(randRange(0.015, 0.04))
					pcall(firetouchinterest, hrp, d.Parent, 1)
				end
			end
		end
	end)
	tapKey(Enum.KeyCode.E)
end
task.spawn(function()
	while sg.Parent do
		if antiVoid and not rescuingVoid then
			pcall(function()
				local hrp = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
				local hum = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
				if hrp and not hrp.Anchored then
					local dangerY = workspace.FallenPartsDestroyHeight + 25
					if hrp.Position.Y <= dangerY or (hum and hum:GetState() == Enum.HumanoidStateType.Dead) then
						rescuingVoid = true; setStateText("Anti-Void rescue!")
						tpTo(deliverPos or lastSafePos or Vector3.new(0, 25, 0), 0)
						task.wait(0.2); rescuingVoid = false
					elseif hrp.Position.Y > (dangerY + 20) and (not hum or hum.FloorMaterial ~= Enum.Material.Air) then
						lastSafePos = hrp.Position
					end
				end
			end)
		end
		task.wait(0.1)
	end
end)

task.spawn(function() while sg.Parent do pcall(updateEsp); task.wait(0.5) end end)

task.spawn(function()
	while sg.Parent do
		if autoGather then
			setNoclipFloatState(true); setInstantPpState(true)
			local items, count, reached8 = getEvidenceItems(), 0, isBackpackFull8()
			if not reached8 then
				for _, item in ipairs(items) do
					if not autoGather or count >= 8 or isBackpackFull8() then break end
					if item and item.Parent then
						local ok = false
						pcall(function() ok = collectAtItem(item, false) end)
						if ok then count += 1; if isBackpackFull8() or count >= 8 then reached8 = true; break end
						else task.wait(randRange(0.2, 0.35)) end
					end
				end
			end
			if (reached8 or count >= 8) and autoGather then
				local preWait = randRange(7.2, 8.4)
				setStateText(string.format("8/8 full! Waiting %.1fs...", preWait))
				task.wait(preWait)
				if autoGather then
					setNoclipFloatState(false)
					if typeof(deliverPos) == "Vector3" then
						setStateText("Noclip OFF -> TP to deposit")
						tpTo(deliverPos, 0)
						task.wait(randRange(0.25, 0.55))
						local delDur = randRange(1.8, 2.5)
						local delStart = os.clock()
						while (os.clock() - delStart) < delDur and autoGather and sg.Parent do
							setStateText("Depositing... (" .. string.format("%.1fs", delDur - (os.clock() - delStart)) .. ")")
							fireDelivery()
							task.wait(randRange(0.28, 0.52))
						end
					else
						setStateText("8/8 full - Set Deliver Pos!"); task.wait(1.5)
					end
				end
			elseif autoGather then
				setStateText("Scanning (" .. #items .. " found)")
			end
		end
		task.wait(0.25)
	end
end)

gatherBtn.MouseButton1Click:Connect(function()
	autoGather = not autoGather
	gatherBtn.Text = "Auto Gather: " .. (autoGather and "ON" or "OFF")
	setNoclipFloatState(autoGather); setInstantPpState(autoGather)
	setStateText(autoGather and "Started (Noclip+PP ON)" or "Stopped")
end)

espBtn.MouseButton1Click:Connect(function() evidenceEsp = not evidenceEsp; espBtn.Text = "Evidence ESP: " .. (evidenceEsp and "ON" or "OFF"); updateEsp() end)
tpNextBtn.MouseButton1Click:Connect(function() local items = getEvidenceItems(); if #items > 0 then pcall(collectAtItem, items[1], true) else setStateText("No UUIDs found") end end)
setDelBtn.MouseButton1Click:Connect(function()
	local hrp = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
	if hrp then local p = hrp.Position; deliverPos = Vector3.new(math.floor(p.X + 0.5), math.floor(p.Y + 0.5), math.floor(p.Z + 0.5)); lastSafePos = deliverPos; updateEsp(); setStateText("Deliver pos saved") end
end)
tpDelBtn.MouseButton1Click:Connect(function() if typeof(deliverPos) == "Vector3" then setNoclipFloatState(false); tpTo(deliverPos, 0); setStateText("TP'd to deliver") end end)
afkBtn.MouseButton1Click:Connect(function() antiAfk = not antiAfk; afkBtn.Text = "Anti-AFK: " .. (antiAfk and "ON" or "OFF") end)
voidBtn.MouseButton1Click:Connect(function() antiVoid = not antiVoid; voidBtn.Text = "Anti-Void: " .. (antiVoid and "ON" or "OFF") end)

closeBtn.MouseButton1Click:Connect(function()
	autoGather, evidenceEsp, noclipFloat, instantPP, antiAfk, antiVoid = false, false, false, false, false, false
	setInstantPpState(false); setNoclipFloatState(false); clearEsp()
	if stepConn then stepConn:Disconnect() end
	if promptShownConn then promptShownConn:Disconnect() end
	sg:Destroy()
end)
