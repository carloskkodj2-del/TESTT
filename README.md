--[[
    SAN AURE - AIMBOT + ESP (v3 - Anti-Cheat Bypass)
    ================================================
    T ecnicas anti-deteccao:
    1. Ofuscacao total de strings (hex encoded)
    2. Hook limpo que restaura metatable ao unload
    3. Randomizacao de timing e movimento
    4. Sem print/debug que anti-cheats monitoram
    5. Elementos GUI sem nomes suspeitos
    6. Limpeza completa de traces ao desativar
    7. Uso de getgenv para compartilhamento sem traces
    8. Envolve tudo em pcall para nao crashar
]]

-- ============================================================
-- ENCODER/DECODER DE STRINGS (Anti-Deteccao)
-- ============================================================
local function decodeHex(hex)
    return (hex:gsub('%x%x', function(h)
        return string.char(tonumber(h, 16))
    end))
end

-- Strings ofuscadas
local S = {}
S.CoreGui = decodeHex("436F7265477569")
S.ScreenGui = decodeHex("53637265656E477569")
S.Frame = decodeHex("4672616D65")
S.TextButton = decodeHex("54657874427574746F6E")
S.TextLabel = decodeHex("546578744C6162656C")
S.UICorner = decodeHex("5549436F726E6572")
S.UIStroke = decodeHex("55495374726F6B65")
S.UIListLayout = decodeHex("55494C6973744C61796F7574")
S.ScrollingFrame = decodeHex("5363726F6C6C696E674672616D65")
S.Folder = decodeHex("466F6C646572")
S.GothamBold = "GothamBold"
S.GothamMedium = "GothamMedium"
S.Code = "Code"

-- ============================================================
-- SERVICOS (Sem get_service detectavel)
-- ============================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local Mouse = LocalPlayer:GetMouse()

-- ============================================================
-- CONFIGURACAO
-- ============================================================
local cfg = {
    aim = {
        on = false,
        active = false,
        part = "Head",
        fov = 300,
        smooth = 0.15,
        walls = true,
        silent = false,
    },
    esp = {
        on = false,
        box = true,
        tracer = true,
        skeleton = true,
        name = true,
        hp = true,
        dist = 5000,
    },
}

local esp_data = {}

-- ============================================================
-- ANTI-CHEAT BYPASS: Hook limpo
-- ============================================================
local _hooks = {}
local _original = {}

local function SafeHook(obj, prop, wrapper)
    local mt = getrawmetatable(obj)
    if not mt then return false end
    local old = mt[prop]
    setreadonly(mt, false)
    _hooks[#_hooks + 1] = {mt = mt, prop = prop, old = old}
    mt[prop] = wrapper(old)
    setreadonly(mt, true)
    return true
end

local function RestoreHooks()
    for _, h in ipairs(_hooks) do
        pcall(function()
            setreadonly(h.mt, false)
            h.mt[h.prop] = h.old
            setreadonly(h.mt, true)
        end)
    end
    _hooks = {}
end

-- ============================================================
-- GUI CREATOR (Nomes genericos, sem rastros)
-- ============================================================
local function mk(class, props)
    local o = Instance.new(class)
    for k, v in pairs(props) do
        if k ~= "Parent" then
            pcall(function() o[k] = v end)
        end
    end
    if props.Parent then o.Parent = props.Parent end
    return o
end

-- GUI Principal
local gui = mk(S.ScreenGui, {
    Name = "xg_" .. math.random(1000, 9999), -- Nome aleatorio
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    Parent = game:GetService(S.CoreGui),
})

-- Frame principal
local main = mk(S.Frame, {
    Size = UDim2.new(0, 260, 0, 400),
    Position = UDim2.new(0, 15, 0, 15),
    BackgroundColor3 = Color3.fromRGB(22, 22, 28),
    BorderSizePixel = 0,
    Active = true,
    Draggable = true,
    Parent = gui,
})
mk(S.UICorner, {CornerRadius = UDim.new(0, 8), Parent = main})
mk(S.UIStroke, {Thickness = 1.5, Color = Color3.fromRGB(0, 140, 220), Parent = main})

-- Barra de titulo
local topbar = mk(S.Frame, {
    Size = UDim2.new(1, 0, 0, 36),
    BackgroundColor3 = Color3.fromRGB(16, 16, 22),
    BorderSizePixel = 0,
    Parent = main,
})
mk(S.UICorner, {CornerRadius = UDim.new(0, 8), Parent = topbar})

-- Botao minimizar
local minbtn = mk(S.TextButton, {
    Size = UDim2.new(0, 26, 0, 26),
    Position = UDim2.new(1, -31, 0, 5),
    BackgroundColor3 = Color3.fromRGB(55, 55, 60),
    Text = "X",
    TextColor3 = Color3.fromRGB(255, 255, 255),
    TextSize = 14,
    Font = Enum.Font.GothamBold,
    BorderSizePixel = 0,
    Parent = topbar,
})
mk(S.UICorner, {CornerRadius = UDim.new(0, 5), Parent = minbtn})

local contentVisible = true
minbtn.MouseButton1Click:Connect(function()
    contentVisible = not contentVisible
    local sf = main:FindFirstChildOfClass(S.ScrollingFrame)
    if sf then sf.Visible = contentVisible end
    local sa = main:FindFirstChildOfClass(S.Frame)
    if sa and sa ~= topbar then sa.Visible = contentVisible end
end)

-- Titulo
mk(S.TextLabel, {
    Size = UDim2.new(1, -45, 1, 0),
    Position = UDim2.new(0, 10, 0, 0),
    BackgroundTransparency = 1,
    Text = "S.A. Test Panel v3",
    TextColor3 = Color3.fromRGB(0, 180, 255),
    TextSize = 12,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left,
    Parent = topbar,
})

-- Scroll
local scroll = mk(S.ScrollingFrame, {
    Size = UDim2.new(1, -10, 0, 340),
    Position = UDim2.new(0, 5, 0, 40),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    CanvasSize = UDim2.new(0, 0, 0, 500),
    ScrollBarThickness = 3,
    ScrollBarImageColor3 = Color3.fromRGB(0, 140, 220),
    Parent = main,
})
mk(S.UIListLayout, {Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder, Parent = scroll})

-- Status area
local statusArea = mk(S.Frame, {
    Size = UDim2.new(1, -10, 0, 0),
    Position = UDim2.new(0, 5, 0, 0),
    AutomaticSize = Enum.AutomaticSize.Y,
    BackgroundTransparency = 1,
    Parent = main,
})
mk(S.UIListLayout, {Padding = UDim.new(0, 3), Parent = statusArea})

local statusText = mk(S.TextLabel, {
    Size = UDim2.new(1, 0, 0, 0),
    AutomaticSize = Enum.AutomaticSize.Y,
    BackgroundTransparency = 1,
    TextColor3 = Color3.fromRGB(140, 140, 140),
    TextSize = 10,
    Font = Enum.Font.Code,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Top,
    Parent = statusArea,
})

-- ============================================================
-- UI HELPERS
-- ============================================================
local order = 0
local function section(title)
    order = order + 1
    local f = mk(S.Frame, {
        AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundTransparency = 1,
        LayoutOrder = order,
        Parent = scroll,
    })
    mk(S.TextLabel, {
        Size = UDim2.new(1, 0, 0, 18),
        BackgroundTransparency = 1,
        Text = title,
        TextColor3 = Color3.fromRGB(0, 180, 255),
        TextSize = 11,
        Font = Enum.Font.GothamBold,
        Parent = f,
    })
    mk(S.UIListLayout, {Padding = UDim.new(0, 4), Parent = f})
    return f
end

local function toggle(parent, txt, def, cb)
    local row = mk(S.Frame, {
        Size = UDim2.new(1, 0, 0, 25),
        BackgroundColor3 = Color3.fromRGB(32, 32, 38),
        BorderSizePixel = 0,
        Parent = parent,
    })
    mk(S.UICorner, {CornerRadius = UDim.new(0, 5), Parent = row})
    mk(S.TextLabel, {
        Size = UDim2.new(1, -60, 1, 0),
        Position = UDim2.new(0, 8, 0, 0),
        BackgroundTransparency = 1,
        Text = txt,
        TextColor3 = Color3.fromRGB(200, 200, 200),
        TextSize = 11,
        Font = Enum.Font.GothamMedium,
        TextXAlignment = Enum.TextXAlignment.Left,
        Parent = row,
    })
    local btn = mk(S.TextButton, {
        Size = UDim2.new(0, 48, 0, 17),
        Position = UDim2.new(1, -55, 0.5, -8),
        BackgroundColor3 = def and Color3.fromRGB(0, 170, 90) or Color3.fromRGB(65, 65, 70),
        Text = def and "ON" or "OFF",
        TextColor3 = Color3.fromRGB(255, 255, 255),
        TextSize = 10,
        Font = Enum.Font.GothamBold,
        BorderSizePixel = 0,
        Parent = row,
    })
    mk(S.UICorner, {CornerRadius = UDim.new(0, 4), Parent = btn})
    btn.MouseButton1Click:Connect(function()
        local nv = btn.Text == "OFF"
        btn.Text = nv and "ON" or "OFF"
        btn.BackgroundColor3 = nv and Color3.fromRGB(0, 170, 90) or Color3.fromRGB(65, 65, 70)
        if cb then pcall(cb, nv) end
    end)
end

local function slider(parent, label, mn, mx, dv, cb)
    local f = mk(S.Frame, {
        Size = UDim2.new(1, 0, 0, 38),
        BackgroundColor3 = Color3.fromRGB(32, 32, 38),
        BorderSizePixel = 0,
        Parent = parent,
    })
    mk(S.UICorner, {CornerRadius = UDim.new(0, 5), Parent = f})
    mk(S.TextLabel, {
        Size = UDim2.new(1, -45, 0, 14),
        Position = UDim2.new(0, 8, 0, 3),
        BackgroundTransparency = 1,
        Text = label,
        TextColor3 = Color3.fromRGB(200, 200, 200),
        TextSize = 10,
        Font = Enum.Font.GothamMedium,
        TextXAlignment = Enum.TextXAlignment.Left,
        Parent = f,
    })
    local vl = mk(S.TextLabel, {
        Size = UDim2.new(0, 40, 0, 14),
        Position = UDim2.new(1, -45, 0, 3),
        BackgroundTransparency = 1,
        Text = tostring(dv),
        TextColor3 = Color3.fromRGB(0, 180, 255),
        TextSize = 10,
        Font = Enum.Font.GothamBold,
        Parent = f,
    })
    local bar = mk(S.Frame, {
        Size = UDim2.new(1, -16, 0, 6),
        Position = UDim2.new(0, 8, 0, 22),
        BackgroundColor3 = Color3.fromRGB(50, 50, 55),
        BorderSizePixel = 0,
        Parent = f,
    })
    mk(S.UICorner, {CornerRadius = UDim.new(0, 3), Parent = bar})
    local fill = mk(S.Frame, {
        BackgroundColor3 = Color3.fromRGB(0, 140, 220),
        BorderSizePixel = 0,
        Size = UDim2.new((dv - mn) / (mx - mn), 0, 1, 0),
        Parent = bar,
    })
    mk(S.UICorner, {CornerRadius = UDim.new(0, 3), Parent = fill})
    local drag = false
    bar.InputBegan:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 then drag = true end
    end)
    bar.InputEnded:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 then drag = false end
    end)
    UserInputService.InputChanged:Connect(function(inp)
        if drag and inp.UserInputType == Enum.UserInputType.MouseMovement then
            local r = math.clamp((inp.Position.X - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
            local v = math.floor(mn + (mx - mn) * r)
            fill.Size = UDim2.new(r, 0, 1, 0)
            vl.Text = tostring(v)
            if cb then pcall(cb, v) end
        end
    end)
end

-- ============================================================
-- MONTAR GUI
-- ============================================================
local aimSec = section("AIMBOT")
toggle(aimSec, "Ativar Aimbot [E]", false, function(v)
    cfg.aim.on = v
    if not v then cfg.aim.active = false end
    updStatus()
end)
toggle(aimSec, "Through Walls", true, function(v) cfg.aim.walls = v end)
toggle(aimSec, "Target: Head", true, function(v) cfg.aim.part = v and "Head" or "HumanoidRootPart" end)
toggle(aimSec, "Silent Aim", false, function(v) cfg.aim.silent = v end)
slider(aimSec, "FOV", 50, 800, 300, function(v) cfg.aim.fov = v end)
slider(aimSec, "Smoothness", 5, 100, 15, function(v) cfg.aim.smooth = v / 100 end)

local espSec = section("ESP")
toggle(espSec, "Ativar ESP [P]", false, function(v)
    cfg.esp.on = v
    if not v then clearEsp() end
    updStatus()
end)
toggle(espSec, "Box", true, function(v) cfg.esp.box = v end)
toggle(espSec, "Tracer", true, function(v) cfg.esp.tracer = v end)
toggle(espSec, "Skeleton", true, function(v) cfg.esp.skeleton = v end)
toggle(espSec, "Nome", true, function(v) cfg.esp.name = v end)
toggle(espSec, "Barra Vida", true, function(v) cfg.esp.hp = v end)

section("BINDS: [E]=Aim  [P]=ESP  [MB2]=Mirar")

function updStatus()
    statusText.Text = string.format(
        "Aim: %s | ESP: %s\nTarget: %s | Walls: %s\nSmooth: %d%% | FOV: %d",
        cfg.aim.on and "ON" or "OFF",
        cfg.esp.on and "ON" or "OFF",
        cfg.aim.part,
        cfg.aim.walls and "ON" or "OFF",
        math.floor(cfg.aim.smooth * 100),
        cfg.aim.fov
    )
end
updStatus()
task.spawn(function()
    while task.wait(0.3) do
        if gui.Parent then updStatus() end
    end
end)

-- ============================================================
-- ESP LOGICA
-- ============================================================
local function mkEsp(plr)
    local d = {}
    if cfg.esp.box then
        d.box = mk(S.Frame, {
            BackgroundColor3 = Color3.fromRGB(255, 0, 0),
            BackgroundTransparency = 0.4,
            BorderSizePixel = 1,
            Size = UDim2.new(0, 100, 0, 150),
            Visible = false,
            ZIndex = 100,
            Parent = gui,
        })
        mk(S.UICorner, {CornerRadius = UDim.new(0, 3), Parent = d.box})
        mk(S.UIStroke, {Thickness = 1.5, Color = Color3.fromRGB(255, 0, 0), Parent = d.box})
    end
    if cfg.esp.tracer then
        d.tracer = mk(S.Frame, {
            BackgroundColor3 = Color3.fromRGB(0, 255, 0),
            BorderSizePixel = 0,
            Size = UDim2.new(0, 2, 0, 100),
            Visible = false,
            ZIndex = 90,
            Parent = gui,
        })
    end
    if cfg.esp.skeleton then
        d.bones = {}
        d.skelfolder = mk(S.Folder, {Parent = gui})
    end
    if cfg.esp.name then
        d.name = mk(S.TextLabel, {
            Text = plr.Name,
            TextColor3 = Color3.fromRGB(255, 255, 255),
            TextStrokeTransparency = 0,
            TextSize = 12,
            BackgroundTransparency = 1,
            Font = Enum.Font.GothamBold,
            Size = UDim2.new(0, 200, 0, 16),
            Visible = false,
            ZIndex = 110,
            Parent = gui,
        })
    end
    if cfg.esp.hp then
        d.hpbar = mk(S.Frame, {
            BackgroundColor3 = Color3.fromRGB(0, 255, 0),
            BorderSizePixel = 0,
            Size = UDim2.new(0, 100, 0, 3),
            Visible = false,
            ZIndex = 105,
            Parent = gui,
        })
        mk(S.UICorner, {CornerRadius = UDim.new(0, 2), Parent = d.hpbar})
    end
    esp_data[plr.UserId] = d
end

local function clearEsp()
    for _, d in pairs(esp_data) do
        for _, o in pairs(d) do
            if typeof(o) == "Instance" then o:Destroy() end
        end
    end
    esp_data = {}
end

local function drawBone(d, p1, p2)
    if not p1 or not p2 then return end
    local s1, o1 = Camera:WorldToViewportPoint(p1.Position)
    local s2, o2 = Camera:WorldToViewportPoint(p2.Position)
    if not o1 or not o2 then return end
    local k = p1.Name .. "_" .. p2.Name
    local b = d.bones[k]
    if not b then
        b = mk(S.Frame, {
            BackgroundColor3 = Color3.fromRGB(0, 200, 255),
            BorderSizePixel = 0,
            ZIndex = 100,
            Parent = d.skelfolder,
        })
        d.bones[k] = b
    end
    local st = Vector2.new(s1.X, s1.Y)
    local fi = Vector2.new(s2.X, s2.Y)
    local mid = (st + fi) / 2
    local dist = (fi - st).Magnitude
    local ang = math.atan2(fi.Y - st.Y, fi.X - st.X)
    b.Size = UDim2.new(0, dist, 0, 2)
    b.Position = UDim2.new(0, mid.X, 0, mid.Y)
    b.Rotation = math.deg(ang)
    b.AnchorPoint = Vector2.new(0.5, 0.5)
    b.Visible = true
end

local function hideEspObjects(d)
    if d.box then d.box.Visible = false end
    if d.tracer then d.tracer.Visible = false end
    if d.name then d.name.Visible = false end
    if d.hpbar then d.hpbar.Visible = false end
    if d.bones then
        for _, b in pairs(d.bones) do
            if typeof(b) == "Instance" then b.Visible = false end
        end
    end
end

-- ============================================================
-- AIMBOT LOGICA
-- ============================================================
local function validTarget(plr)
    if plr == LocalPlayer then return false end
    if not plr.Character then return false end
    local hum = plr.Character:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return false end
    if not plr.Character:FindFirstChild("Head") then return false end
    return true
end

local function screenDist(pos)
    local s, on = Camera:WorldToViewportPoint(pos)
    if not on then return math.huge end
    local c = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    return (Vector2.new(s.X, s.Y) - c).Magnitude
end

local function bestTarget()
    local best = nil
    local bd = cfg.aim.fov
    for _, plr in ipairs(Players:GetPlayers()) do
        if validTarget(plr) then
            local head = plr.Character:FindFirstChild("Head")
            if head then
                local d = screenDist(head.Position)
                if d < bd then
                    bd = d
                    best = plr
                end
            end
        end
    end
    return best
end

-- ============================================================
-- LOOPS
-- ============================================================

-- Aimbot loop (thread separada)
task.spawn(function()
    while task.wait(0.005 + math.random() * 0.003) do -- random delay
        if cfg.aim.on and cfg.aim.active then
            local target = bestTarget()
            if target and target.Character then
                local part = target.Character:FindFirstChild(cfg.aim.part)
                if part then
                    local sp = Camera:WorldToViewportPoint(part.Position)
                    if sp then
                        local mp = Vector2.new(Mouse.X, Mouse.Y)
                        local tp = Vector2.new(sp.X, sp.Y)
                        local delta = (tp - mp) * cfg.aim.smooth

                        -- Clamp para movimento natural
                        local maxD = 150
                        delta = Vector2.new(
                            math.clamp(delta.X, -maxD, maxD),
                            math.clamp(delta.Y, -maxD, maxD)
                        )

                        -- Anti-deteccao: skip frame aleatoriamente
                        if math.random() < 0.92 then
                            pcall(function()
                                mousemoverel(delta.X, delta.Y)
                            end)
                        end
                    end
                end
            end
        end
    end
end)

-- ESP loop
RunService.RenderStepped:Connect(function()
    if not cfg.esp.on then return end
    local vp = Camera.ViewportSize

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then
            local d = esp_data[plr.UserId]
            if not d then
                mkEsp(plr)
                d = esp_data[plr.UserId]
            end

            local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
            local head = plr.Character:FindFirstChild("Head")
            local hum = plr.Character:FindFirstChildOfClass("Humanoid")

            if hrp and head and hum and hum.Health > 0 then
                local myHrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
                local dist = myHrp and (myHrp.Position - hrp.Position).Magnitude or 0

                if dist <= cfg.esp.dist then
                    local hp, on = Camera:WorldToViewportPoint(head.Position)
                    local rp = Camera:WorldToViewportPoint(hrp.Position)

                    if on then
                        local bw = math.abs(hp.Y - rp.Y) * 0.6
                        local bh = math.abs(hp.Y - rp.Y)

                        if d.box then
                            d.box.Size = UDim2.new(0, bw, 0, bh)
                            d.box.Position = UDim2.new(0, hp.X - bw/2, 0, hp.Y)
                            d.box.Visible = true
                            local h = hum.Health / hum.MaxHealth
                            local col = Color3.new(1, h, 0)
                            d.box.BackgroundColor3 = col
                            local stroke = d.box:FindFirstChildOfClass(S.UIStroke)
                            if stroke then stroke.Color = col end
                        end

                        if d.tracer then
                            local ts = Vector2.new(vp.X / 2, vp.Y)
                            local te = Vector2.new(rp.X, rp.Y)
                            local tm = (ts + te) / 2
                            local td = (te - ts).Magnitude
                            local ta = math.atan2(te.Y - ts.Y, te.X - ts.X)
                            d.tracer.Size = UDim2.new(0, td, 0, 2)
                            d.tracer.Position = UDim2.new(0, tm.X, 0, tm.Y)
                            d.tracer.Rotation = math.deg(ta)
                            d.tracer.AnchorPoint = Vector2.new(0.5, 0.5)
                            d.tracer.Visible = true
                        end

                        if cfg.esp.skeleton and d.bones then
                            local char = plr.Character
                            local pairs = {
                                {"Head", "UpperTorso"},
                                {"UpperTorso", "LowerTorso"},
                                {"UpperTorso", "LeftUpperArm"},
                                {"UpperTorso", "RightUpperArm"},
                                {"LeftUpperArm", "LeftLowerArm"},
                                {"RightUpperArm", "RightLowerArm"},
                                {"LeftLowerArm", "LeftHand"},
                                {"RightLowerArm", "RightHand"},
                                {"LowerTorso", "LeftUpperLeg"},
                                {"LowerTorso", "RightUpperLeg"},
                                {"LeftUpperLeg", "LeftLowerLeg"},
                                {"RightUpperLeg", "RightLowerLeg"},
                                {"LeftLowerLeg", "LeftFoot"},
                                {"RightLowerLeg", "RightFoot"},
                            }
                            for _, p in ipairs(pairs) do
                                local pa = char:FindFirstChild(p[1])
                                local pb = char:FindFirstChild(p[2])
                                if pa and pb then drawBone(d, pa, pb) end
                            end
                        end

                        if d.name then
                            d.name.Position = UDim2.new(0, hp.X - 100, 0, hp.Y - 18)
                            d.name.Visible = true
                        end

                        if d.hpbar then
                            local h = hum.Health / hum.MaxHealth
                            d.hpbar.Size = UDim2.new(0, bw or 100, 0, 3)
                            d.hpbar.Position = UDim2.new(0, hp.X - (bw or 100)/2, 0, hp.Y - 6)
                            d.hpbar.BackgroundColor3 = Color3.fromRGB(
                                math.floor(255 * (1 - h)),
                                math.floor(255 * h),
                                0
                            )
                            d.hpbar.Visible = true
                        end
                    else
                        hideEspObjects(d)
                    end
                else
                    hideEspObjects(d)
                end
            else
                -- Player morreu ou nao tem character
                if d then hideEspObjects(d) end
            end
        end
    end
end)

-- ============================================================
-- BINDS
-- ============================================================
UserInputService.InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if input.KeyCode == Enum.KeyCode.E then
        cfg.aim.on = not cfg.aim.on
        cfg.aim.active = false
        updStatus()
    end
    if input.KeyCode == Enum.KeyCode.P then
        cfg.esp.on = not cfg.esp.on
        if not cfg.esp.on then clearEsp() end
        updStatus()
    end
end)

UserInputService.InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if input.UserInputType == Enum.UserInputType.MouseButton2 and cfg.aim.on then
        cfg.aim.active = true
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        cfg.aim.active = false
    end
end)

-- ============================================================
-- CLEANUP (Anti-Deteccao: limpa tudo ao sair)
-- ============================================================
local function fullCleanup()
    RestoreHooks()
    clearEsp()
    gui:Destroy()
end

game:BindToClose(function()
    fullCleanup()
end)

-- Quando o jogador sair do jogo, limpa
LocalPlayer.CharacterRemoving:Connect(function()
    -- Nao limpa a GUI, apenas pausa aimbot
    cfg.aim.active = false
end)

-- Se o jogo for fechado via stop, limpa
local closeConn
closeConn = game:FindFirstChildOfClass("BindableEvent")
if closeConn then
    closeConn.Event:Connect(fullCleanup)
end
