--[[
    NUBANK PAINEL + BLOCKSPIN FARM
    Luau — executor-agnostic
    requires: Drawing (recommended) for ESP/skeleton/tracer
]]

local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace        = game:GetService("Workspace")
local LocalPlayer      = Players.LocalPlayer

local PALETTE = {
    Bg       = Color3.fromRGB(10, 10, 15),
    BgDeep   = Color3.fromRGB(6, 6, 10),
    BgCard   = Color3.fromRGB(20, 10, 35),
    Purple   = Color3.fromRGB(130, 10, 209),
    PurpleHi = Color3.fromRGB(160, 40, 235),
    PurpleLo = Color3.fromRGB(75, 5, 120),
    Text     = Color3.fromRGB(235, 225, 255),
    TextDim  = Color3.fromRGB(170, 150, 200),
}

-- ================== CONFIG ==================
local Config = {
    AimEnabled     = false,
    AimLock        = false,
    FOV            = 150,
    Smoothing      = 0.18,
    TeamCheck      = true,
    WallCheck      = true,
    Humanize       = true,
    ShowFOV        = true,
    TargetPart     = "Head",
    AimKey         = Enum.KeyCode.E,
    LockKey        = Enum.KeyCode.Q,
    AimlockMode    = "nearest",
    AimlockMaxDist = 500,

    RecoilControl  = false,
    RecoilStrength = 1.0,

    SpinBot        = false,
    SpinSpeed      = 720,

    EspEnabled     = false,
    EspBox         = true,
    EspLineTop     = false,
    EspLineBottom  = false,
    EspName        = true,
    EspDistance    = true,
    EspHealth      = true,
    EspSkeleton    = true,
    EspHeadDot     = true,
    EspTracer      = false,
    EspChams       = true,
    EspTeamColor   = true,

    EspColor           = PALETTE.Purple,
    EspTeamColorEnemy  = Color3.fromRGB(255, 70, 70),
    EspTeamColorAlly   = Color3.fromRGB(80, 200, 120),
}

local PARTS = { "Head", "HumanoidRootPart", "UpperTorso", "Torso" }
local partIdx = 1

-- ================== STATE ==================
local State = {
    Target      = nil,
    LastSwitch  = 0,
    MissUntil   = 0,
    IdleTime    = 0,
    SpinAngle   = 0,
    RecoilBase  = nil,
    Connections = {},
    EspEntries  = {},
    Gui         = nil,
    Ball        = nil,
    Panel       = nil,
    FovRing     = nil,
    ActiveTab   = "AIM",
}

-- ================== HELPERS ==================
local function camera() return Workspace.CurrentCamera end

local function guiParent()
    local ok, p = pcall(function()
        if gethui then return gethui() end
        return game:GetService("CoreGui")
    end)
    if ok and p then return p end
    return LocalPlayer:WaitForChild("PlayerGui")
end

local function worldToViewport(pos)
    local cam = camera()
    if not cam then return nil end
    local s, on = cam:WorldToViewportPoint(pos)
    if on and s.Z > 0 then return Vector2.new(s.X, s.Y) end
    return nil
end

local function drawing(class, props)
    if not Drawing then return nil end
    local ok, d = pcall(function() return Drawing.new(class) end)
    if not ok or not d then return nil end
    if props then
        for k, v in pairs(props) do
            pcall(function() d[k] = v end)
        end
    end
    return d
end

local function removeDrawing(d)
    if d then pcall(function() d:Remove() end) end
end

-- ================== FOV RING ==================
local function ensureFOV()
    if State.FovRing or not Drawing then return end
    State.FovRing = drawing("Circle", {
        Thickness = 1, NumSides = 64, Filled = false,
        Color = PALETTE.Purple, Transparency = 0.65,
    })
end

local function updateFOV()
    ensureFOV()
    if not State.FovRing then return end
    local cam = camera()
    if not cam then return end
    State.FovRing.Visible  = (Config.AimEnabled or Config.AimLock) and Config.ShowFOV
    State.FovRing.Position = Vector2.new(cam.ViewportSize.X/2, cam.ViewportSize.Y/2)
    State.FovRing.Radius   = Config.FOV
end

-- ================== TARGETING ==================
local function charOf(plr) return plr and plr.Character end
local function humanoidOf(plr)
    local c = charOf(plr); if not c then return nil end
    return c:FindFirstChildOfClass("Humanoid")
end

local function validTarget(plr)
    if plr == LocalPlayer then return false end
    local hum = humanoidOf(plr)
    if not hum or hum.Health <= 0 then return false end
    if Config.TeamCheck and plr.Team and LocalPlayer.Team and plr.Team == LocalPlayer.Team then
        return false
    end
    return true
end

local function targetPart(plr)
    local c = charOf(plr); if not c then return nil end
    return c:FindFirstChild(Config.TargetPart)
        or c:FindFirstChild("HumanoidRootPart")
        or c:FindFirstChild("UpperTorso")
        or c:FindFirstChild("Torso")
end

local function hasLOS(part, skipWallCheck)
    if skipWallCheck or not Config.WallCheck then return true end
    local cam = camera(); if not cam then return false end
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { LocalPlayer.Character, part.Parent }
    local hit = Workspace:Raycast(cam.CFrame.Position, part.Position - cam.CFrame.Position, params)
    return hit == nil
end

local function findBest(lockMode)
    local cam = camera(); if not cam then return nil end
    local center = Vector2.new(cam.ViewportSize.X/2, cam.ViewportSize.Y/2)

    local myChar = LocalPlayer.Character
    local myRoot = myChar and (myChar:FindFirstChild("HumanoidRootPart") or myChar:FindFirstChild("Torso") or myChar:FindFirstChild("UpperTorso"))
    local myPos  = myRoot and myRoot.Position or cam.CFrame.Position

    local best, bestScore = nil, math.huge
    local passes = lockMode and { false, true } or { false }
    for _, skipWalls in ipairs(passes) do
        for _, plr in ipairs(Players:GetPlayers()) do
            if validTarget(plr) then
                local part = targetPart(plr)
                if part then
                    local screen = worldToViewport(part.Position)
                    if screen then
                        local fovDist   = (screen - center).Magnitude
                        local worldDist = (part.Position - myPos).Magnitude
                        local okFov   = fovDist <= Config.FOV
                        local okWorld = (not lockMode) or worldDist <= Config.AimlockMaxDist
                        if okFov and okWorld and hasLOS(part, skipWalls) then
                            local score
                            if lockMode and Config.AimlockMode == "nearest" then
                                score = worldDist
                            else
                                score = fovDist
                            end
                            if score < bestScore then
                                bestScore = score
                                best = { Player = plr, Position = part.Position, Part = part, WorldDist = worldDist, FovDist = fovDist }
                            end
                        end
                    end
                end
            end
        end
        if best then break end
    end
    return best
end

-- ================== AIM ==================
local function humanSmooth(base)
    if not Config.Humanize then return base end
    return math.clamp(base * (0.85 + math.random()*0.30), 0.05, 0.95)
end

local function rollMiss()
    if not Config.Humanize then return false end
    local now = os.clock()
    if now < State.MissUntil then return true end
    if math.random() < 0.012 then
        State.MissUntil = now + 0.06 + math.random()*0.10
        return true
    end
    return false
end

local function aim(target, lockMode)
    if not target then return end
    local now = os.clock()
    local cam = camera(); if not cam then return end

    if State.Target and State.Target.Player ~= target.Player then
        local cooldown = lockMode and (0.03 + math.random()*0.05) or (0.25 + math.random()*0.20)
        if now - State.LastSwitch < cooldown then return end
        State.LastSwitch = now
    end
    State.Target = target

    if not lockMode then
        if rollMiss() then return end
        if Config.Humanize and math.random() < 0.02 then return end
    end

    local aimPos = target.Position
    if Config.Humanize and not lockMode then
        aimPos = aimPos + Vector3.new(
            (math.random()-0.5)*0.08,
            (math.random()-0.5)*0.08,
            (math.random()-0.5)*0.08
        )
    end

    local camPos  = cam.CFrame.Position
    local desired = CFrame.lookAt(camPos, camPos + (aimPos - camPos).Unit)
    if lockMode then
        cam.CFrame = cam.CFrame:Lerp(desired, math.max(Config.Smoothing, 0.75))
        cam.CFrame = cam.CFrame:Lerp(desired, math.max(Config.Smoothing, 0.85))
    else
        cam.CFrame = cam.CFrame:Lerp(desired, humanSmooth(Config.Smoothing))
    end
end

-- ================== SPINBOT ==================
local function applySpinBot(dt)
    local char = LocalPlayer.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hum or not hrp then return end
    if Config.SpinBot then
        if hum.AutoRotate then hum.AutoRotate = false end
        State.SpinAngle = State.SpinAngle + math.rad(Config.SpinSpeed) * dt
        if State.SpinAngle > math.pi * 2 then State.SpinAngle = State.SpinAngle - math.pi * 2 end
        hrp.CFrame = CFrame.new(hrp.Position) * CFrame.Angles(0, State.SpinAngle, 0)
    else
        if not hum.AutoRotate then hum.AutoRotate = true end
        State.SpinAngle = 0
    end
end

-- ================== RECOIL ==================
local function applyRecoilControl(dt)
    local cam = camera(); if not cam then return end
    if not Config.RecoilControl then State.RecoilBase = nil; return end
    local cf    = cam.CFrame
    local lookY = cf.LookVector.Y
    if not State.RecoilBase then State.RecoilBase = lookY; return end
    local alpha = 1 - math.exp(-dt * 15)
    local dev   = lookY - State.RecoilBase
    local threshold = 0.004
    if dev > threshold then
        local excess     = dev - threshold
        local clipAmount = math.clamp(excess * Config.RecoilStrength, 0, 0.5)
        local pitch      = math.asin(math.clamp(clipAmount, -1, 1))
        cam.CFrame = cf * CFrame.Angles(-pitch, 0, 0)
    end
    State.RecoilBase = State.RecoilBase + (lookY - State.RecoilBase) * alpha
end

-- ================== ESP ==================
local function espColorFor(plr)
    if Config.EspTeamColor and LocalPlayer.Team and plr.Team then
        if plr.Team == LocalPlayer.Team then return Config.EspTeamColorAlly end
        return Config.EspTeamColorEnemy
    end
    return Config.EspColor
end

local function createEspEntry(plr)
    local e = {}
    if Drawing then
        e.Box        = drawing("Square", { Thickness = 1, Filled = false })
        e.BoxOutline = drawing("Square", { Thickness = 3, Filled = false })
        e.LineTop    = drawing("Line",   { Thickness = 2 })
        e.LineBottom = drawing("Line",   { Thickness = 2 })
        e.Name       = drawing("Text",   { Size = 14, Center = true, Outline = true })
        e.Distance   = drawing("Text",   { Size = 12, Center = true, Outline = true })
        e.HealthBg   = drawing("Line",   { Thickness = 3 })
        e.HealthFg   = drawing("Line",   { Thickness = 3 })
        e.HeadDot    = drawing("Circle", { Thickness = 1, Filled = true, NumSides = 12 })
        e.Tracer     = drawing("Line",   { Thickness = 1 })
        e.Skeleton   = {}
        for i = 1, 15 do e.Skeleton[i] = drawing("Line", { Thickness = 1.5 }) end
    end
    if Config.EspChams and Instance.new then
        local ok, hl = pcall(function()
            local h = Instance.new("Highlight")
            h.Name = "nubank_esp"
            h.FillTransparency    = 0.65
            h.OutlineTransparency = 0
            h.OutlineColor        = espColorFor(plr)
            h.FillColor           = espColorFor(plr)
            h.Parent              = guiParent()
            return h
        end)
        if ok then e.Highlight = hl end
    end
    State.EspEntries[plr] = e
    return e
end

local function destroyEspEntry(plr)
    local e = State.EspEntries[plr]
    if not e then return end
    for _, v in pairs(e) do
        if type(v) == "table" then
            for _, line in ipairs(v) do removeDrawing(line) end
        elseif typeof and typeof(v) == "Instance" then
            pcall(function() v:Destroy() end)
        else
            removeDrawing(v)
        end
    end
    State.EspEntries[plr] = nil
end

local function skeletonPoints(char)
    local pts = {}
    local function g(n) return char:FindFirstChild(n) end
    local hrp = g("HumanoidRootPart") or g("Torso") or g("UpperTorso")
    if not hrp then return pts end
    pts.Root = hrp.Position
    if g("Head") then pts.Head = g("Head").Position end
    if g("UpperTorso") then pts.Chest = g("UpperTorso").Position
    elseif g("Torso") then pts.Chest = g("Torso").Position end
    local la = g("LeftHand") or g("Left Arm") or g("LeftUpperArm")
    local ra = g("RightHand") or g("Right Arm") or g("RightUpperArm")
    local ll = g("LeftFoot") or g("Left Leg") or g("LeftUpperLeg")
    local rl = g("RightFoot") or g("Right Leg") or g("RightUpperLeg")
    if la then pts.LeftHand = la.Position end
    if ra then pts.RightHand = ra.Position end
    if ll then pts.LeftFoot = ll.Position end
    if rl then pts.RightFoot = rl.Position end
    return pts
end

local function renderEspFor(plr, e)
    local char = charOf(plr)
    local hum  = humanoidOf(plr)
    if not char or not hum or hum.Health <= 0 then
        for _, v in pairs(e) do
            if type(v) ~= "table" and v and v.Visible ~= nil then v.Visible = false end
            if type(v) == "table" then for _, l in ipairs(v) do if l and l.Visible ~= nil then l.Visible = false end end end
        end
        if e.Highlight then e.Highlight.Enabled = false end
        return
    end
    local hrp = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso")
    if not hrp then return end
    local head = char:FindFirstChild("Head")
    local topPos    = (head and head.Position + Vector3.new(0, 0.9, 0)) or (hrp.Position + Vector3.new(0, 3, 0))
    local bottomPos = hrp.Position - Vector3.new(0, 3, 0)
    local top    = worldToViewport(topPos)
    local bottom = worldToViewport(bottomPos)
    local cam = camera(); if not cam then return end
    local center = Vector2.new(cam.ViewportSize.X/2, cam.ViewportSize.Y/2)
    if not (top and bottom) then
        if e.Box then e.Box.Visible = false; e.BoxOutline.Visible = false end
        if e.LineTop then e.LineTop.Visible = false end
        if e.LineBottom then e.LineBottom.Visible = false end
        if e.Name then e.Name.Visible = false end
        if e.Distance then e.Distance.Visible = false end
        if e.Skeleton then for _, l in ipairs(e.Skeleton) do if l then l.Visible = false end end end
        if e.HeadDot then e.HeadDot.Visible = false end
        if e.Tracer then e.Tracer.Visible = false end
        if e.HealthBg then e.HealthBg.Visible = false; e.HealthFg.Visible = false end
        return
    end
    local height = math.abs(bottom.Y - top.Y)
    local width  = height * 0.55
    local col    = espColorFor(plr)
    if e.Box then
        local tl = Vector2.new(top.X - width/2, top.Y)
        local sz = Vector2.new(width, height)
        e.Box.Visible = Config.EspBox
        e.Box.Color = col
        e.Box.Position = tl
        e.Box.Size = sz
        e.BoxOutline.Visible = Config.EspBox
        e.BoxOutline.Color = Color3.new(0,0,0)
        e.BoxOutline.Position = tl
        e.BoxOutline.Size = sz
    end
    if e.LineTop then
        e.LineTop.Visible = Config.EspLineTop
        if Config.EspLineTop then
            e.LineTop.From = Vector2.new(top.X - width/2, top.Y)
            e.LineTop.To   = Vector2.new(top.X + width/2, top.Y)
            e.LineTop.Color = col
        end
    end
    if e.LineBottom then
        e.LineBottom.Visible = Config.EspLineBottom
        if Config.EspLineBottom then
            e.LineBottom.From = Vector2.new(top.X - width/2, bottom.Y)
            e.LineBottom.To   = Vector2.new(top.X + width/2, bottom.Y)
            e.LineBottom.Color = col
        end
    end
    if e.Name then
        e.Name.Visible = Config.EspName
        e.Name.Text = plr.Name
        e.Name.Color = col
        e.Name.Position = Vector2.new(top.X, top.Y - 18)
    end
    if e.Distance then
        e.Distance.Visible = Config.EspDistance
        local dist = (hrp.Position - cam.CFrame.Position).Magnitude
        e.Distance.Text = string.format("%d m", math.floor(dist))
        e.Distance.Color = col
        e.Distance.Position = Vector2.new(top.X, bottom.Y + 4)
    end
    if e.HealthBg and e.HealthFg then
        local show = Config.EspHealth
        e.HealthBg.Visible = show
        e.HealthFg.Visible = show
        if show then
            local x = top.X - width/2 - 6
            e.HealthBg.From = Vector2.new(x, top.Y)
            e.HealthBg.To   = Vector2.new(x, bottom.Y)
            e.HealthBg.Color = Color3.new(0,0,0)
            local pct = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
            e.HealthFg.From = Vector2.new(x, bottom.Y - height*pct)
            e.HealthFg.To   = Vector2.new(x, bottom.Y)
            e.HealthFg.Color = Color3.fromRGB(80 + 175*pct, 80 + 175*pct*(1-pct)*2, 60)
        end
    end
    if e.HeadDot and head then
        local hs = worldToViewport(head.Position)
        if hs then
            e.HeadDot.Visible = Config.EspHeadDot
            e.HeadDot.Position = hs
            e.HeadDot.Radius = 4
            e.HeadDot.Color = col
        else
            e.HeadDot.Visible = false
        end
    end
    if e.Tracer then
        e.Tracer.Visible = Config.EspTracer
        e.Tracer.From = Vector2.new(center.X, cam.ViewportSize.Y)
        e.Tracer.To   = Vector2.new(top.X, top.Y + height/2)
        e.Tracer.Color = col
    end
    if e.Skeleton then
        local show = Config.EspSkeleton
        for _, l in ipairs(e.Skeleton) do if l then l.Visible = false end end
        if show then
            local p = skeletonPoints(char)
            local idx = 1
            local function ln(a, b)
                if not (a and b) or idx > #e.Skeleton then return end
                local sa = worldToViewport(a)
                local sb = worldToViewport(b)
                if sa and sb then
                    local line = e.Skeleton[idx]
                    if line then
                        line.Visible = true
                        line.From = sa
                        line.To = sb
                        line.Color = col
                        idx = idx + 1
                    end
                end
            end
            ln(p.Head,  p.Chest)
            ln(p.Chest, p.Root)
            ln(p.Chest, p.LeftHand)
            ln(p.Chest, p.RightHand)
            ln(p.Root,  p.LeftFoot)
            ln(p.Root,  p.RightFoot)
            local function joint(a, b)
                local la = char:FindFirstChild(a); local lb = char:FindFirstChild(b)
                if la and lb then ln(la.Position, lb.Position) end
            end
            joint("LeftUpperArm", "LeftLowerArm")
            joint("LeftLowerArm", "LeftHand")
            joint("RightUpperArm", "RightLowerArm")
            joint("RightLowerArm", "RightHand")
            joint("LeftUpperLeg", "LeftLowerLeg")
            joint("LeftLowerLeg", "LeftFoot")
            joint("RightUpperLeg", "RightLowerLeg")
            joint("RightLowerLeg", "RightFoot")
            joint("UpperTorso", "LowerTorso")
        end
    end
    if e.Highlight then
        e.Highlight.Enabled = Config.EspChams
        local c = espColorFor(plr)
        e.Highlight.FillColor = c
        e.Highlight.OutlineColor = c
    end
end

local function updateEsp()
    for _, plr in ipairs(Players:GetPlayers())
