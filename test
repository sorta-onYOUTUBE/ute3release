coroutine.wrap(function()
-- ═══════════════════════════════════════════════════════════
-- ISOLATION LAYER — severs executor→script trace chain
-- ═══════════════════════════════════════════════════════════
-- ═══════════════════════════════════════════════════════════

UIS,RS,Pl,H,LP,Cam=game:GetService("UserInputService"),game:GetService("RunService"),game:GetService("Players"),game:GetService("HttpService"),game:GetService("Players").LocalPlayer,workspace.CurrentCamera
-- ═══════════ ISOLATION LAYER v2.1 / ZERO-HOOK / PASSIVE STEALTH ═══════════
-- Everything this suite creates or loads is kept inside one isolated
-- container: the executor's hidden UI (gethui) when available, else CoreGui,
-- else the local PlayerGui. NOTHING is hooked in this edition - protection is
-- passive: GUI names are encrypted every second, metatables stay empty and
-- every top-level GUI keeps moving.
local _okH,_hu=pcall(function()return gethui and gethui() end)
ISO=(_okH and _hu)or nil
ISO_MODE=(_okH and _hu)and"HIDDEN_UI"or nil
if not ISO then -- write-test CoreGui before trusting it (some executors block it)
    local okC=pcall(function()local _t=Instance.new("Folder")_t.Parent=game.CoreGui _t:Destroy()end)
    if okC then ISO=game.CoreGui ISO_MODE="COREGUI" end
end
if not ISO then
    local _pg=LP:FindFirstChildOfClass("PlayerGui") or LP:WaitForChild("PlayerGui")
    ISO=_pg ISO_MODE="PLAYERGUI"
end
-- cleanup covers every container (re-execution safety; the V2.1 handle below
-- wipes the previous run even when its GUI names were already encrypted)
for _,g in pairs(game.CoreGui:GetChildren())do if g.Name:find("TE_OMEGA")or g.Name:find("TE_GEN3")or g.Name:find("TE_EXTRAS")then g:Destroy()end end
if ISO and ISO~=game.CoreGui then for _,g in pairs(ISO:GetChildren())do if g.Name:find("TE_OMEGA")or g.Name:find("TE_GEN3")or g.Name:find("TE_EXTRAS")then g:Destroy()end end end
-- ═══════════ ISOLATION V2.1 CORE: manifest + zero-hook primitives ═══════════
ISO_DEAD=false -- every loop checks this; SHUT DOWN flips it
ISO_IDLE=false -- idle keep-alive state (flips true once the Idled hookup lands)
local ISO21={reg={},rec={},byReal={},pub={},top={},amp=3,on=true,_ctr=0} -- manifest: closure-local, NEVER a getgenv key
local _hkey="k7Q2mXw9dR4tV21" -- opaque per-build re-execution handle key (no TE_ strings)
if type(getgenv())=="table" and type(getgenv()[_hkey])=="function" then pcall(getgenv()[_hkey]) end -- re-exec: wipe the previous run's leftovers first
local _B36="ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789"
local _LET="ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
function OT_ciphName(key,ctr) -- keyed pseudo-random Roblox-valid name, no stable prefix
    local s=tostring(key).."|"..tostring(ctr)
    local h1,h2=5381,52711
    for i=1,#s do local c=s:byte(i) h1=(h1*33+c)%2147483647 h2=(h2*31+c+i)%2147483647 end
    local ln=10+(h1%13)
    local out={}
    for i=1,ln do
        h1=(h1*1103515245+12345)%2147483647
        h2=(h2*22695477+1)%2147483647
        local pool=(i==1) and _LET or _B36
        out[i]=pool:sub((h1%#pool)+1,(h1%#pool)+1)
    end
    return table.concat(out)
end
function ISO21_add(inst,top) -- register one of our GUIs (top=true: GHOST moves it)
    if inst==nil then return end
    local r=ISO21.rec[inst]
    if r then -- already known via Q/DescendantAdded: just promote it to a GHOST target
        if top and not r.top then
            r.top=true
            pcall(function() r.home=inst.Position end)
            ISO21.top[#ISO21.top+1]=r
        end
        return
    end
    local real=tostring(inst.Name)
    r={inst=inst,real=real,top=top and true or false}
    if r.top then r.home=inst.Position end
    ISO21.rec[inst]=r
    ISO21.reg[#ISO21.reg+1]=r
    if r.top then ISO21.top[#ISO21.top+1]=r end
    if ISO21.byReal[real]==nil then ISO21.byReal[real]=inst end
end
function ISO21_realOf(inst) local r=ISO21.rec[inst] return r and r.real or tostring(inst.Name) end
function ISO21_eachReal(real,fn) -- name-based lookups never read public Names
    for i=1,#ISO21.reg do
        local r=ISO21.reg[i]
        if r.real==real and r.inst.Parent then fn(r.inst) end
    end
end
function ISO21_own(inst) return ISO21.rec[inst]~=nil end
function isoMove(inst,pos) -- every logical move of a top-level GUI routes here so GHOST knows the home
    pcall(function()
        inst.Position=pos
        local r=ISO21.rec[inst]
        if r and r.top then r.home=pos end
    end)
end
function ISO21_wipe() -- SHUT DOWN: restore the real names, clear the manifest, disarm the handle
    for i=1,#ISO21.reg do
        local r=ISO21.reg[i]
        pcall(function() r.inst.Name=r.real end)
    end
    ISO21.reg={} ISO21.rec={} ISO21.byReal={} ISO21.pub={} ISO21.top={}
    if type(getgenv())=="table" then getgenv()[_hkey]=nil end
end
if type(getgenv())=="table" then getgenv()[_hkey]=function() pcall(function() if G then G:Destroy() end end) pcall(ISO21_wipe) end end
-- HEARTBEAT SUBSTITUTE: no RunService.Heartbeat connections anywhere in this
-- script. Background loops are self-driven frame loops: OT_loopWait is plain
-- task.wait on a real executor (one frame per call); the test harness swaps in
-- a yielding wait so the loops tick exactly when the harness pumps time.
if HARNESS_LOOP_WAIT then OT_loopWait=HARNESS_LOOP_WAIT else OT_loopWait=task.wait end
function OT_frameLoop(fn) -- per-frame driver: replaces every RunService heartbeat listener
    task.spawn(function()
        while not ISO_DEAD do
            pcall(fn)
            OT_loopWait()
        end
    end)
end
-- idle keep-alive: simulated input so Roblox's 20-minute AFK disconnect never
-- fires (an event hookup - NOT a hook - so it stays in the zero-hook edition)
pcall(function()
    local VU=game:GetService("VirtualUser")
    LP.Idled:Connect(function()
        if ISO_DEAD then return end
        VU:CaptureController()
        VU:ClickButton2(Vector2.new())
    end)
    ISO_IDLE=true
end)
-- Isolation sweep: GUIs created by external loads (Fling GUI, run/exec code)
-- are pulled into the isolated container so nothing escapes the layer.
-- Roblox system UIs are name-filtered and never touched.
function ISOsnap()
    local t={}
    pcall(function()for _,c in pairs(ISO:GetChildren())do if c:IsA("ScreenGui")then t[c.Name]=true end end end)
    pcall(function()local pg=LP:FindFirstChildOfClass("PlayerGui")if pg then for _,c in pairs(pg:GetChildren())do if c:IsA("ScreenGui")then t[c.Name]=true end end end end)
    return t
end
function ISOsweep(before)
    local n=0
    local function isSystem(name)
        if name:find("Roblox")then return true end
        for _,s in ipairs({"Chat","PlayerList","Backpack","Health","DevConsoleUI","TeamCreate","Purchase","Notif","Badge","Toast"})do
            if name:find(s)then return true end
        end
        return false
    end
    local function grab(container)
        for _,c in pairs(container:GetChildren())do
            if c:IsA("ScreenGui")and not before[c.Name]and not c.Name:find("TE_OMEGA")and not isSystem(c.Name)and not ISO21_own(c)then
                pcall(function()c.Parent=ISO n=n+1 end)
            end
        end
    end
    pcall(function()grab(game.CoreGui)end)
    pcall(function()local pg=LP:FindFirstChildOfClass("PlayerGui")if pg then grab(pg)end end)
    return n
end
local _sid=string.format("%x",math.random(0x100000,0xFFFFFF))
G=Instance.new("ScreenGui",ISO)G.Name="TE_OMEGA_".._sid G.ResetOnSpawn=false G.IgnoreGuiInset=true ISO21_add(G) pcall(function() G.DescendantAdded:Connect(function(d) ISO21_add(d) end) end)
local sOk,sObj=pcall(Instance.new,"Sound",G) MSnd=sOk and sObj or{Volume=0.5,Looped=true,Play=function()end,Stop=function()end,SoundId=""}
Rd,DRd,Gr,Yl,Cy=Color3.fromRGB(255,30,30),Color3.fromRGB(80,0,0),Color3.fromRGB(0,255,100),Color3.fromRGB(255,255,0),Color3.fromRGB(0,200,255)
AddClip=nil
-- OTE_ NAMESPACE: every GUI element this hub builds gets a unique OTE_ name so
-- nothing inside the hub can ever share a Name with other scripts' GUIs (UTE
-- troll em builds like Trollem10/MainFrame, exec'd code, Roblox system UI).
-- Explicit names get the OTE_ prefix; unnamed ones get OTE_<class>_<counter>
-- so no two elements of the hub share a name. TE_OMEGA_* (the hub ScreenGui)
-- and already-prefixed names are left untouched.
local _qN=0
function Q(c,p,t)local i=Instance.new(c)if p then i.Parent=p end if t then for k,v in pairs(t)do i[k]=v end end local nm=i.Name or c if nm:sub(1,4)~="OTE_"and nm:sub(1,9)~="TE_OMEGA"then if t and t.Name then i.Name="OTE_"..nm else _qN=_qN+1 i.Name="OTE_"..c.."_".._qN end end ISO21_add(i) return i end 
S={flySpd=50,build=false,tgt="s",Toggles={},Pos={},hist={},hIdx=0,CustomScripts={},vol=0.5,tpPicker=nil}Cmds,UI={}, {Btns={},Acc={},Lines={},CustomBtns={},Strokes={},DarkStrokes={},AccDark={},RedBg={},DarkBg={}}TT={}
function Tp(b)if not TT[b]then TT[b]={t={}}end local n=tick()table.insert(TT[b].t,n)while#TT[b].t>3 do table.remove(TT[b].t,1)end if#TT[b].t>=3 and TT[b].t[3]-TT[b].t[1]<=3 then TT[b]={t={}}return true end return false end
function Sv() end
function Gt()local t,v=S.tgt:lower(),{}if t=="all"then return Pl:GetPlayers()elseif t=="others"then for _,p in pairs(Pl:GetPlayers())do if p~=LP then table.insert(v,p)end end elseif t=="none"then return{}elseif t=="s"or t=="me"then return{LP}else for _,p in pairs(Pl:GetPlayers())do if p.Name:lower():sub(1,#t)==t then table.insert(v,p)end end end return v end
logT=logT or function()end Proc=Proc or function()end addCmd=addCmd or function()end
-- FONT: Roblox does not ship Segoe UI - the SourceSans family is the
-- Segoe-style closest match, so the whole UI uses it (no monospace left).
M=Q("Frame",G,{Name="ControlPanel",Size=UDim2.new(.6,0,.6,0),Position=UDim2.new(.5,0,.45,0),AnchorPoint=Vector2.new(.5,.5),BackgroundColor3=Color3.fromRGB(30,42,56),BackgroundTransparency=0.35,Visible=false,BorderSizePixel=0})ISO21_add(M,true)
Q("UIStroke",M,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.5})UI.Strokes[#UI.Strokes+1]=Q("UIStroke",M,{Color=Rd,Thickness=1,Transparency=.3})
Tb=Q("Frame",M,{Size=UDim2.new(1,0,0,35),BackgroundColor3=Color3.fromRGB(0,120,215),BackgroundTransparency=0.35,BorderSizePixel=0})
Q("UIStroke",Tb,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
-- Simplified window: the application name is CENTERED in the title bar.
Tl=Q("TextLabel",Tb,{Size=UDim2.new(1,-70,1,0),Position=UDim2.new(0,35,0,0),BackgroundTransparency=1,TextTruncate=Enum.TextTruncate.AtEnd,Text="hello, "..(LP.Name or "player").."  //  9K9W SPECIALS 2.s.1",TextColor3=Rd,TextStrokeColor3=DRd,TextStrokeTransparency=.5,Font=Enum.Font.SourceSans,TextSize=12,TextXAlignment="Center",TextWrapped=true})UI.Acc[#UI.Acc+1]=Tl
-- Responsive window bounds and titlebar drag (mouse + touch).
Q("UISizeConstraint",M,{MinSize=Vector2.new(320,260),MaxSize=Vector2.new(4000,2500)})
local dragActive=false
local dragStart,windowStart
Tb.InputBegan:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
        dragActive=true dragStart=input.Position windowStart=M.Position
    end
end)
UIS.InputEnded:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then dragActive=false end
end)
UIS.InputChanged:Connect(function(input)
    if dragActive and (input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch) then
        local delta=input.Position-dragStart
        isoMove(M,UDim2.new(windowStart.X.Scale,windowStart.X.Offset+delta.X,windowStart.Y.Scale,windowStart.Y.Offset+delta.Y))
    end
end)
Tg=Q("TextButton",Tb,{Size=UDim2.new(0,170,1,0),Position=UDim2.new(1,-235,0,0),BackgroundTransparency=1,Text="TGT: "..S.tgt:upper(),TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=10,TextXAlignment="Right",TextTruncate=Enum.TextTruncate.AtEnd,AutoButtonColor=false,BorderSizePixel=0})
-- Tabs are gone: TERMINAL / SETTINGS / TOOLS live in their own windows now.
-- CMDS launcher sits in the title bar: the command manager is a CONTROL PANEL
-- feature (CMDs built in), so it keeps a home here even without the app tiles.
local CmdsTbBtn=Q("TextButton",Tb,{Name="CpCmdsBtn",Size=UDim2.new(0,44,0,24),Position=UDim2.new(0,4,0,5),Text="CMDS",TextColor3=Color3.fromRGB(205,205,215),Font=Enum.Font.SourceSans,TextSize=10,BackgroundColor3=Color3.fromRGB(38,55,72),BackgroundTransparency=0.35,BorderSizePixel=0,AutoButtonColor=false,ZIndex=2})
CmdsTbBtn.MouseButton1Click:Connect(function()
        if MgrP and MgrP.Visible then
                OT_winHide(MgrP) HomeP.Visible=true
                pcall(function() if OT_cpSync then OT_cpSync() end end)
        else
                switchP("cmds")
        end
end)
Q("TextButton",Tb,{Size=UDim2.new(0,30,0,35),Position=UDim2.new(1,-60,0,0),Text="_",TextColor3=Yl,Font=Enum.Font.SourceSans,TextSize=18,BackgroundTransparency=1}).MouseButton1Click:Connect(function()OT_winHide(M) end) -- taskbar stays on
local CloseWindowBtn=Q("TextButton",Tb,{Name="CloseWindow",Size=UDim2.new(0,30,0,35),Position=UDim2.new(1,-30,0,0),Text="X",TextColor3=Color3.new(1,1,1),Font=Enum.Font.SourceSansBold,TextSize=16,BackgroundColor3=Color3.fromRGB(190,45,55),BackgroundTransparency=0,BorderSizePixel=0})
-- X just closes the window: no confirmation dialog, the taskbar stays on
CloseWindowBtn.MouseButton1Click:Connect(function()OT_winHide(M) end)
-- ═══════════════════════════════════════════════════════════
-- APP WINDOWS: TERMINAL / SETTINGS / TOOLS each live in their OWN simplified
-- translucent window - a glass box with the application name CENTERED in the
-- title bar and just a close (X) + minimize (_) button. No tabs anywhere:
-- the CONTROL PANEL (M) launches them, every panel and button is translucent.
-- ═══════════════════════════════════════════════════════════
OT_barH=30
OT_MinTargets={} -- panel name -> its window frame (the taskbar strip restores these)
function OT_mkWin(name,title,pos,size,minSz)
    local w=Q("Frame",G,{Name=name,Size=size or UDim2.new(0.6,0,0.6,0),Position=pos or UDim2.new(0.5,0,0.45,0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,Visible=false,BorderSizePixel=0})
    Q("UIStroke",w,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.5})
    UI.Strokes[#UI.Strokes+1]=Q("UIStroke",w,{Color=Rd,Thickness=1,Transparency=.3})
    Q("UISizeConstraint",w,{MinSize=minSz or Vector2.new(300,220),MaxSize=Vector2.new(4000,2500)})
    local bar=Q("Frame",w,{Size=UDim2.new(1,0,0,OT_barH),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})
    local ttl=Q("TextLabel",bar,{Size=UDim2.new(1,-70,1,0),Position=UDim2.new(0,35,0,0),BackgroundTransparency=1,Text=title,TextColor3=Rd,Font=Enum.Font.SourceSans,TextSize=12,TextXAlignment="Center",TextTruncate=Enum.TextTruncate.AtEnd})UI.Acc[#UI.Acc+1]=ttl
    OT_MinTargets[name]=w -- the taskbar strip knows what to restore
    ISO21_add(w,true) -- GHOST tracks this window
    local mn=Q("TextButton",bar,{Size=UDim2.new(0,30,0,OT_barH),Position=UDim2.new(1,-60,0,0),BackgroundTransparency=1,Text="_",TextColor3=Yl,Font=Enum.Font.SourceSans,TextSize=18,BorderSizePixel=0})
    local cx=Q("TextButton",bar,{Size=UDim2.new(0,30,0,OT_barH),Position=UDim2.new(1,-30,0,0),BackgroundTransparency=1,Text="X",TextColor3=Color3.new(1,1,1),Font=Enum.Font.SourceSansBold,TextSize=14,BorderSizePixel=0})
    -- X just closes THIS window (a minimized button is dropped too - closing is
    -- not minimizing); the minimize button parks the panel as a taskbar button,
    -- Windows-style. Clones stack: every panel owns exactly ONE strip button.
    cx.MouseButton1Click:Connect(function()OT_winHide(w) if OT_minDrop then OT_minDrop(name) end end)
    mn.MouseButton1Click:Connect(function()OT_winHide(w) if OT_minWin then OT_minWin(name,title) end end) -- taskbar stays on
    -- titlebar drag (mouse + touch), same scheme as the control panel
    local da=false
    local ds,ws
    bar.InputBegan:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
            da=true ds=input.Position ws=w.Position
        end
    end)
    UIS.InputEnded:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then da=false end
    end)
    UIS.InputChanged:Connect(function(input)
        if da and (input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch) then
            local delta=input.Position-ds
            isoMove(w,UDim2.new(ws.X.Scale,ws.X.Offset+delta.X,ws.Y.Scale,ws.Y.Offset+delta.Y))
        end
    end)
    return w
end
-- WINDOW FADE: windows glide in when they open and glide out when they close.
-- Visible always ends up EXACT (the glide runs inside task.spawn and in the
-- harness it finishes before the click returns), and a per-window token makes
-- the NEWEST fade win when a window is opened and closed in quick succession.
-- Settled transparencies are snapshotted so every fade restores the exact
-- glass values the theme set.
OT_fadeTok={}
OT_fadeTgt={}
function OT_fadeSurfs(w)
    local out={}
    pcall(function()
        local function walk(p)
            for _,c in ipairs(p:GetChildren()) do
                if c:IsA("GuiObject") then
                    if c.BackgroundTransparency<1 then out[#out+1]=c end
                    walk(c)
                end
            end
        end
        walk(w)
    end)
    return out
end
function OT_winFade(w,dir) -- dir=true: fade in (shown); dir=false: fade out then hide
    if not w or not w.Parent then return end
    OT_fadeTok[w]=(OT_fadeTok[w] or 0)+1
    local myTok=OT_fadeTok[w]
    local save={}
    for _,o in ipairs(OT_fadeSurfs(w)) do
        save[o]=o.BackgroundTransparency
        if OT_fadeTgt[w] and OT_fadeTgt[w][o] then save[o]=OT_fadeTgt[w][o] end
    end
    if dir then
        OT_fadeTgt[w]=save
        for o,_ in pairs(save) do pcall(function() o.BackgroundTransparency=math.min(o.BackgroundTransparency+0.45,1) end) end
        task.spawn(function()
            for i=1,5 do
                if OT_fadeTok[w]~=myTok then return end
                local a=i/5
                for o,t in pairs(save) do pcall(function() local cur=o.BackgroundTransparency o.BackgroundTransparency=cur+(t-cur)*a end) end
                task.wait(0.03)
            end
            if OT_fadeTok[w]==myTok then
                for o,t in pairs(save) do pcall(function() o.BackgroundTransparency=t end) end
                OT_fadeTgt[w]=nil
            end
        end)
    else
        task.spawn(function()
            for i=1,4 do
                if OT_fadeTok[w]~=myTok then
                    for o,t in pairs(save) do pcall(function() o.BackgroundTransparency=t end) end
                    return
                end
                local a=i/4
                for _,o in ipairs(OT_fadeSurfs(w)) do
                    pcall(function() o.BackgroundTransparency=o.BackgroundTransparency+(1-o.BackgroundTransparency)*a*0.5 end)
                end
                task.wait(0.03)
            end
            if OT_fadeTok[w]==myTok then
                w.Visible=false
                for o,t in pairs(save) do pcall(function() o.BackgroundTransparency=t end) end
                OT_fadeTgt[w]=nil
            end
        end)
    end
end
function OT_winShow(w) -- open a window with a fade-in (no fade when already open)
    if not w then return end
    local was=w.Visible
    w.Visible=true
    if not was then OT_winFade(w,true) end
end
function OT_winHide(w) -- close a window with a fade-out (Visible=false at the end)
    if not w then return end
    if w.Visible then OT_winFade(w,false) end
end
WinTerm=OT_mkWin("WinTerm","TERMINAL",UDim2.new(0.5,70,0.45,-10))
WinTools=OT_mkWin("WinTools","TOOLS",UDim2.new(0.52,-60,0.5,20))
WinSet=OT_mkWin("WinSet","SETTINGS",UDim2.new(0.48,50,0.4,-30))
WinMusic=OT_mkWin("WinMusic","MUSIC PLAYER",UDim2.new(0.62,0,0.56,0),UDim2.new(0.2,0,0.2,0),Vector2.new(220,160)) -- compact 20% player
MusicP=Q("Frame",WinMusic,{Name="MusicP",Size=UDim2.new(1,-4,1,-34),Position=UDim2.new(0,2,0,30),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=true})
-- Shared vertical movement state is declared before taskbar handlers so FCAM and FLY buttons update the same local value.
local OT_flyUD=0
-- 50% shorter strip; switched ON the moment the splash is dismissed and never hidden again
Taskbar=Q("Frame",G,{Size=UDim2.new(1,0,0,16),Position=UDim2.new(0,0,1,-16),BackgroundColor3=Color3.fromRGB(24,32,42),BackgroundTransparency=1,Visible=false,ZIndex=500,BorderSizePixel=0})ISO21_add(Taskbar,true)
Q("UIStroke",Taskbar,{Color=Color3.fromRGB(8,14,22),Thickness=2,Transparency=1})
TaskInput=Q("TextBox",Taskbar,{Size=UDim2.new(1,-330,1,-2),Position=UDim2.new(0,96,0,1),BackgroundColor3=Color3.fromRGB(15,22,30),BackgroundTransparency=0.05,Text="",PlaceholderText="type 'help'...",PlaceholderColor3=Color3.fromRGB(125,145,165),TextColor3=Rd,Font=Enum.Font.SourceSans,TextSize=10,ClearTextOnFocus=false,TextXAlignment="Left",BorderSizePixel=0})
-- the CONTROL PANEL button sits on the LEFT side of the taskbar
TaskUnminBtn=Q("TextButton",Taskbar,{Name="ControlPanelButton",Size=UDim2.new(0,84,1,-2),Position=UDim2.new(0,6,0,1),BackgroundColor3=Color3.fromRGB(0,120,215),BackgroundTransparency=0,Text="CONTROL PANEL",TextColor3=Color3.new(1,1,1),Font=Enum.Font.SourceSansSemibold,TextSize=8,TextWrapped=true,BorderSizePixel=0,AutoButtonColor=true})
TaskUnminBtn.MouseButton1Click:Connect(function()switchP("home")end)
-- MINIMIZED PANELS strip: Windows-style taskbar buttons. The minimize button
-- parks a window here as a small button that opens it again; X drops it.
-- Clones of the same panel stack into exactly ONE button (panels are single).
OT_MinStrip=Q("Frame",Taskbar,{Name="MinStrip",Size=UDim2.new(0,1,1,-2),Position=UDim2.new(0,94,0,1),BackgroundTransparency=1,BorderSizePixel=0})
Q("UIListLayout",OT_MinStrip,{Padding=UDim.new(0,3),FillDirection="Horizontal",SortOrder=Enum.SortOrder.LayoutOrder})
OT_MinBtns=OT_MinBtns or {} -- name -> strip button (registry: CIPHER renames instances, so lookups never read Names)
function OT_minDrop(name) -- X: close = the strip button goes away too
    pcall(function()
        local b=OT_MinBtns[name]
        if b then b:Destroy() OT_MinBtns[name]=nil end
    end)
end
function OT_minWin(name,title) -- minimize: ONE strip button per panel, ever
    if not OT_MinStrip then return end
    if OT_MinBtns[name] then return end
    pcall(function()
        local b=Q("TextButton",OT_MinStrip,{Name="OTE_MinBtn_"..name,Size=UDim2.new(0,52,1,0),Text=title or name,TextColor3=Color3.fromRGB(205,212,222),Font=Enum.Font.SourceSans,TextSize=8,BackgroundColor3=Color3.fromRGB(38,55,72),BackgroundTransparency=0.35,BorderSizePixel=0,AutoButtonColor=true,TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=531})
        OT_MinBtns[name]=b
        b.MouseButton1Click:Connect(function()
            b:Destroy() OT_MinBtns[name]=nil
            local w=OT_MinTargets and OT_MinTargets[name]
            if w then OT_winShow(w) end
        end)
    end)
end
-- Existing task actions are kept intact; only their presentation is grouped below.
TaskFlyBtn=Q("TextButton",Taskbar,{Name="TaskFly",Size=UDim2.new(0,52,1,-2),Position=UDim2.new(1,-708,0,1),BackgroundTransparency=0,Text="FLY: OFF",TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskFlyBtn.MouseButton1Click:Connect(function()if OT_flyToggle then OT_flyToggle() end end)
TaskFcamBtn=Q("TextButton",Taskbar,{Name="TaskFcam",Size=UDim2.new(0,56,1,-2),Position=UDim2.new(1,-652,0,1),BackgroundTransparency=0,Text="FCAM: OFF",TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskFcamBtn.MouseButton1Click:Connect(function()if OT_fcamToggle then OT_fcamToggle() end end)
TaskFcamOrigBtn=Q("TextButton",Taskbar,{Name="TaskFcamOrig",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-594,0,1),BackgroundTransparency=0,Text="FC>ORIG",TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskFcamOrigBtn.MouseButton1Click:Connect(function()OC_run("FCAM > ORIGINAL",function()if not(OT_fcamGotoHome and OT_fcamGotoHome())then error("FCAM is OFF - flip FCAM on first")end end,{detail="fly the FCAM part back to your original spot"})end)
TaskFcamInvisBtn=Q("TextButton",Taskbar,{Name="TaskFcamInvis",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-540,0,1),BackgroundTransparency=0,Text="FC>INVIS",TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskFcamInvisBtn.MouseButton1Click:Connect(function()OC_run("FCAM > INVIS SPOT",function()if not(OT_fcamGotoSpec and OT_fcamGotoSpec())then error("FCAM is OFF - flip FCAM on first")end end,{detail="fly the FCAM part to the invisible 1M,1M,1M spot"})end)
TaskFcamTpBtn=Q("TextButton",Taskbar,{Name="TaskFcamTp",Size=UDim2.new(0,56,1,-2),Position=UDim2.new(1,-486,0,1),BackgroundTransparency=0,Text="TP FCAM",TextColor3=Yl,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskFcamTpBtn.MouseButton1Click:Connect(function()OC_run("TELEPORT WHERE FCAM IS",function()if not(OT_fcamTpMe and OT_fcamTpMe())then error("FCAM is OFF - nothing to teleport to")end end,{detail="teleport your body to where the FCAM part is and lock the camera back to you"})end)
TaskFcamUpBtn=Q("TextButton",Taskbar,{Name="TaskFcamUp",Size=UDim2.new(0,52,1,-2),Position=UDim2.new(1,-430,0,1),BackgroundTransparency=0,Text="FCAM UP",TextColor3=Gr,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskFcamDownBtn=Q("TextButton",Taskbar,{Name="TaskFcamDown",Size=UDim2.new(0,56,1,-2),Position=UDim2.new(1,-376,0,1),BackgroundTransparency=0,Text="FCAM DOWN",TextColor3=Rd,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
-- FCAM UP/DOWN mirror the FLY section controls and share their movement state.
TaskFcamUpBtn.MouseButton1Down:Connect(function() OT_flyUD=1 end)
TaskFcamUpBtn.MouseButton1Up:Connect(function() OT_flyUD=0 end)
TaskFcamUpBtn.MouseLeave:Connect(function() OT_flyUD=0 end)
TaskFcamDownBtn.MouseButton1Down:Connect(function() OT_flyUD=-1 end)
TaskFcamDownBtn.MouseButton1Up:Connect(function() OT_flyUD=0 end)
TaskFcamDownBtn.MouseLeave:Connect(function() OT_flyUD=0 end)
-- SPECTATOR MODE lives in the FCAM group too (ON/OFF, same entry as TOOLS)
TaskSpecBtn=Q("TextButton",Taskbar,{Name="TaskSpectator",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-590,0,1),BackgroundTransparency=0,Text="SPECTATOR MODE: OFF",TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0,TextWrapped=true})
TaskSpecBtn.MouseButton1Click:Connect(function()if OT_specModeToggle then OT_specModeToggle() end end)
-- PANELS group launchers: TERM / TOOLS / SET / MUSIC PLAYER - opening one
-- never closes the others (independent windows)
TaskPanTermBtn=Q("TextButton",Taskbar,{Name="TaskPanelTerm",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-640,0,1),BackgroundTransparency=0,Text="TERM",TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskPanTermBtn.MouseButton1Click:Connect(function()switchP("term")end)
TaskPanToolsBtn=Q("TextButton",Taskbar,{Name="TaskPanelTools",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-690,0,1),BackgroundTransparency=0,Text="TOOLS",TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskPanToolsBtn.MouseButton1Click:Connect(function()switchP("tools")end)
TaskPanSetBtn=Q("TextButton",Taskbar,{Name="TaskPanelSet",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-740,0,1),BackgroundTransparency=0,Text="SET",TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskPanSetBtn.MouseButton1Click:Connect(function()switchP("set")end)
TaskPanMusicBtn=Q("TextButton",Taskbar,{Name="TaskPanelMusic",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-790,0,1),BackgroundTransparency=0,Text="MUSIC PLAYER",TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0,TextWrapped=true})
TaskPanMusicBtn.MouseButton1Click:Connect(function()switchP("music")end)
-- FLY SPEED changer lives in the FLY group too: the same xN step as the TOOLS
-- fly section - one shared OT_flyMultStep bridge keeps both labels in sync
TaskFlyMinusBtn=Q("TextButton",Taskbar,{Name="TaskFlyMinus",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-198,0,1),BackgroundTransparency=0,Text="-",TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskFlySpdLbl=Q("TextLabel",Taskbar,{Name="TaskFlySpd",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-148,0,1),BackgroundTransparency=0,Text="FLY SPEED",TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskFlyMultLbl=Q("TextLabel",Taskbar,{Name="TaskFlyMult",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-98,0,1),BackgroundTransparency=0,Text="x1",TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskFlyPlusBtn=Q("TextButton",Taskbar,{Name="TaskFlyPlus",Size=UDim2.new(0,50,1,-2),Position=UDim2.new(1,-48,0,1),BackgroundTransparency=0,Text="+",TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=9,BackgroundColor3=Color3.fromRGB(15,22,30),BorderSizePixel=0})
TaskFlyMinusBtn.MouseButton1Click:Connect(function()if OT_flyMultStep then OT_flyMultStep(-1) end end)
TaskFlyPlusBtn.MouseButton1Click:Connect(function()if OT_flyMultStep then OT_flyMultStep(1) end end)
-- Tabs are gone everywhere: no HOME/TERM/TOOLS/SET/CMDS dock buttons on the taskbar.
-- Compact collapsible taskbar groups; the original action buttons are reparented, not rewritten.
local function taskGroup(title,right,width,height)
    local panel=Q("Frame",Taskbar,{Name="TaskGroup_"..title,Size=UDim2.new(0,width,0,height),Position=UDim2.new(1,-(right+width-54),0,-height-4),BackgroundColor3=Color3.fromRGB(25,36,49),BackgroundTransparency=0,BorderSizePixel=0,Visible=false,ZIndex=520,ClipsDescendants=true}) OT_GroupPanels=OT_GroupPanels or {} OT_GroupPanels[#OT_GroupPanels+1]=panel
    Q("UIStroke",panel,{Color=Color3.fromRGB(0,120,215),Thickness=1,Transparency=0.1})
    local layout=Q("UIListLayout",panel,{Padding=UDim.new(0,2),SortOrder=Enum.SortOrder.LayoutOrder})
    layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        local contentH=layout.AbsoluteContentSize.Y+4
        panel.Size=UDim2.new(0,width,0,math.max(height,contentH))
        panel.Position=UDim2.new(1,-(right+width-54),0,-math.max(height,contentH)-4)
    end)
    local toggle=Q("TextButton",Taskbar,{Name="TaskGroupButton_"..title,Size=UDim2.new(0,54,1,-2),Position=UDim2.new(1,-right,0,1),BackgroundColor3=Color3.fromRGB(38,55,72),Text=title,TextColor3=Color3.fromRGB(235,242,250),Font=Enum.Font.SourceSansSemibold,TextSize=8,BorderSizePixel=0,ZIndex=530})
    toggle.MouseButton1Click:Connect(function()
        local show=not panel.Visible
        for _,child in ipairs(OT_GroupPanels or {})do if child~=panel and child.Parent then child.Visible=false end end
        panel.Visible=show
    end)
    return panel
end
local FcamGroup=taskGroup("FCAM",254,166,200)
local FlyGroup=taskGroup("FLY",198,166,58)
local PanelsGroup=taskGroup("PANELS",310,166,110)
local function groupItem(button,parent,order)
    button.Parent=parent
    button.Position=UDim2.new(0,0,0,0)
    button.Size=UDim2.new(1,-4,0,25)
    button.TextWrapped=true
    button.TextScaled=false
    button.LayoutOrder=order or 1
    button.ZIndex=521
    button.BackgroundColor3=Color3.fromRGB(38,55,72)
    button.TextSize=10
end
groupItem(TaskSpecBtn,FcamGroup,0) -- SPECTATOR MODE first in the FCAM group
groupItem(TaskFcamBtn,FcamGroup,1)groupItem(TaskFcamOrigBtn,FcamGroup,2)groupItem(TaskFcamInvisBtn,FcamGroup,3)groupItem(TaskFcamTpBtn,FcamGroup,4)groupItem(TaskFcamUpBtn,FcamGroup,5)groupItem(TaskFcamDownBtn,FcamGroup,6)
groupItem(TaskFlyBtn,FlyGroup,1)groupItem(TaskFlySpdLbl,FlyGroup,2)groupItem(TaskFlyMinusBtn,FlyGroup,3)groupItem(TaskFlyMultLbl,FlyGroup,4)groupItem(TaskFlyPlusBtn,FlyGroup,5)
groupItem(TaskPanTermBtn,PanelsGroup,1)groupItem(TaskPanToolsBtn,PanelsGroup,2)groupItem(TaskPanSetBtn,PanelsGroup,3)groupItem(TaskPanMusicBtn,PanelsGroup,4)
TaskInput.FocusLost:Connect(function(e)if e then local i=TaskInput.Text TaskInput.Text=""if i~=""then S.hist[#S.hist+1]=i S.hIdx=#S.hist+1 logT("> "..i,nil,Gr)Proc(i)end end end)
-- ═══════════════════════════════════════════════════════════
-- CONTROL PANEL HOME: the command list mirrored as metro-squared tiles that
-- cover the WHOLE panel. No hello tile (the greeting moved onto the window
-- title bar), no app tiles (PANELS in the taskbar opens every window), and
-- no music band (the music player got its own window). Everything translucent.
-- ═══════════════════════════════════════════════════════════
HomeP=Q("Frame",M,{Name="HomeP",Size=UDim2.new(1,-4,1,-39),Position=UDim2.new(0,2,0,35),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=true})
local CP_MG,CP_GG,CP_SID=10,8,76 -- CP_SID: sidebar width + gaps (the grid starts right of it)
local function CP_tileClr() return Color3.fromRGB(28,28,32) end
local function CP_txtClr() return Color3.fromRGB(205,205,215) end
local function CP_tileT() return 0.5 end
-- COMMAND TILE GRID: every command from the list as a square tile - it fills
-- the whole home area right of the launcher sidebar (no hello tile, no app tiles)
local CPGRID=Q("ScrollingFrame",HomeP,{Name="CpCmdGrid",BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.45,BorderSizePixel=0,ScrollBarThickness=3,ScrollBarImageColor3=DRd,CanvasSize=UDim2.new(0,0,0,0),AutomaticCanvasSize="Y"})
Q("UIPadding",CPGRID,{Name="OTE_CpGridPad",PaddingLeft=UDim.new(0,4),PaddingRight=UDim.new(0,4),PaddingTop=UDim.new(0,4),PaddingBottom=UDim.new(0,4)})
-- CONTROL PANEL SIDEBAR: four flat translucent launchers pinned to the left edge
-- of the home - TOOLS / TERM / SET / MUSIC PLAYER each open their own window
-- without closing anything else (same multi-window rule as the taskbar PANELS group).
CP_SIDE=Q("Frame",HomeP,{Name="CpSide",Position=UDim2.new(0,4,0,4),Size=UDim2.new(0,66,1,-8),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.45,BorderSizePixel=0,ZIndex=1})
Q("UIPadding",CP_SIDE,{Name="OTE_CpSidePad",PaddingLeft=UDim.new(0,3),PaddingRight=UDim.new(0,3),PaddingTop=UDim.new(0,3),PaddingBottom=UDim.new(0,3)})
Q("UIListLayout",CP_SIDE,{Padding=UDim.new(0,4),SortOrder=Enum.SortOrder.LayoutOrder})
local function CP_sideBtn(txt,ord,cb)
    local b=Q("TextButton",CP_SIDE,{Name="Side_"..txt,Size=UDim2.new(1,0,0.25,-7),BackgroundColor3=CP_tileClr(),BackgroundTransparency=CP_tileT(),TextColor3=CP_txtClr(),Font=Enum.Font.SourceSans,TextSize=10,Text=txt,TextWrapped=true,BorderSizePixel=0,AutoButtonColor=false,LayoutOrder=ord,ZIndex=1})
    b.MouseButton1Click:Connect(cb)
    return b
end
CP_sideBtn("TOOLS",1,function()switchP("tools")end)
CP_sideBtn("TERM",2,function()switchP("term")end)
CP_sideBtn("SET",3,function()switchP("set")end)
CP_sideBtn("MUSIC PLAYER",4,function()switchP("music")end)
local CPGRIDLayout=Instance.new("UIGridLayout")
CPGRIDLayout.Name="OTE_CpCmdGridLayout"
CPGRIDLayout.CellSize=UDim2.new(0,56,0,56) -- smaller command tiles
CPGRIDLayout.CellPadding=UDim2.new(0,CP_GG,0,CP_GG)
CPGRIDLayout.SortOrder=Enum.SortOrder.LayoutOrder
CPGRIDLayout.Parent=CPGRID
local CP_INPUT={speed={"speed","speed"},jh={"jh","jumpheight"}}
local function CP_paintTile(tile,name)
    if not tile then return end
    pcall(function()
        if S.Toggles[name] then
            tile.BackgroundColor3=Rd tile.BackgroundTransparency=0.35
            tile.TextColor3=(OT_accText and OT_accText()) or Color3.new(0,0,0)
        else
            tile.BackgroundColor3=CP_tileClr() tile.BackgroundTransparency=CP_tileT()
            tile.TextColor3=CP_txtClr()
        end
    end)
end
local function CP_runTile(name,tile)
    local info=Cmds[name:lower()]
    if not info then return end
    if info.code then
        local s=OC_run(name,function()loadstring(info.code)()end)
        logT(name,s)
    elseif info.cb then
        S.Toggles[name]=not S.Toggles[name]
        local s=OC_runToggle(name,info.cb,name)
        logT(name,s)
        Sv()
        CP_paintTile(tile,name)
        pcall(function()
            ISO21_eachReal("OTE_"..name,function(b)
                if S.Toggles[name] then
                    b.BackgroundColor3=Rd b.BackgroundTransparency=0.35 b.TextColor3=(OT_accText and OT_accText()) or Color3.new(1,1,1)
                else
                    b.BackgroundColor3=Color3.new(0,0,0) b.BackgroundTransparency=0.35
                    b.TextColor3=Color3.fromRGB(120,120,140)
                end
            end)
        end)
    else
        local pk=CP_INPUT[name:lower()]
        if pk then
            S.pendingCmd=pk[1]
            pcall(function() if Ti then Ti.Text=pk[2].." " end end)
            switchP("term")
            pcall(function() if Ti then Ti:CaptureFocus() end end)
            logT("Enter number for "..name,nil,Cy)
        else
            logT("No action bound for "..name,false)
        end
    end
end
function OT_cpRefreshGrid()
    pcall(function()
        for _,c in pairs(CPGRID:GetChildren()) do
            if c:IsA("TextButton") then c:Destroy() end
        end
        local i=0
        for _,row in ipairs(UI.Btns) do
            local nm=string.gsub(row.Name,"^OTE_","",1)
            if nm and Cmds[nm:lower()] then
                i=i+1
                local info=Cmds[nm:lower()]
                local label=nm
                if info.d=="[CUSTOM]" then
                    for _,v in ipairs(S.CustomScripts) do
                        if v.name==nm then
                            label=(v.realName and #v.realName>0) and v.realName or nm
                            break
                        end
                    end
                end
                local t=Q("TextButton",CPGRID,{Name=nm,Text=label,Font=Enum.Font.SourceSans,TextSize=10,TextWrapped=true,TextXAlignment="Left",TextYAlignment="Bottom",BackgroundColor3=CP_tileClr(),BackgroundTransparency=CP_tileT(),TextColor3=CP_txtClr(),BorderSizePixel=0,AutoButtonColor=false,LayoutOrder=i,ZIndex=1})
                do local p=Instance.new("UIPadding") p.Name="OTE_TilePad" p.PaddingLeft=UDim.new(0,5) p.PaddingBottom=UDim.new(0,4) p.PaddingTop=UDim.new(0,3) p.PaddingRight=UDim.new(0,4) p.Parent=t end
                t.MouseButton1Click:Connect(function()CP_runTile(nm,t)end)
            end
        end
    end)
end
-- MUSIC PLAYER (its own window): the full classic player lives in WinMusic -
-- a fluid content column that stretches with the compact 20% window
local CPmusic=Q("Frame",MusicP,{Name="CpMusicContent",Size=UDim2.new(1,-16,1,-16),Position=UDim2.new(0.5,0,0,8),AnchorPoint=Vector2.new(0.5,0),BackgroundTransparency=1,BorderSizePixel=0})
MStat=Q("TextLabel",CPmusic,{Size=UDim2.new(1,-16,0,16),Position=UDim2.new(0,10,0,8),BackgroundTransparency=1,Text="STOPPED",TextColor3=Rd,TextStrokeColor3=DRd,TextStrokeTransparency=0.6,Font=Enum.Font.SourceSans,TextSize=12,TextXAlignment="Left"})UI.Acc[#UI.Acc+1]=MStat
do local tag=Q("TextLabel",CPmusic,{Size=UDim2.new(0,110,0,11),Position=UDim2.new(0,10,0,25),BackgroundTransparency=1,Text="MUSIC PLAYER",TextColor3=DRd,Font=Enum.Font.SourceSans,TextSize=9,TextXAlignment="Left"})UI.AccDark[#UI.AccDark+1]=tag end
do local cred=Q("TextLabel",CPmusic,{Size=UDim2.new(1,-20,0,14),Position=UDim2.new(0,10,0,38),BackgroundTransparency=1,Text="made by 9k9w  -  fb: usernamedumb23  -  have fun!",TextColor3=DRd,Font=Enum.Font.SourceSans,TextScaled=true,MaxTextSize=9,TextXAlignment="Left"})UI.AccDark[#UI.AccDark+1]=cred end
local CP_PL={
    {id="rbxasset://sounds/electronicpingshort.wav",name="PING ANTHEM"},
    {id="rbxasset://sounds/uuhhh.mp3",name="OOF CLASSICS"},
    {id="rbxasset://sounds/swoosh.wav",name="SWOOSH WAVES"},
    {id="rbxasset://sounds/impact_water.mp3",name="AQUA IMPACT"},
    {id="rbxasset://sounds/action_jump.mp3",name="JUMPCORE"},
}
local CP_idx=1
local function CP_stat(t) pcall(function() MStat.Text=t end) end
local function CP_playCustom()
    local id=tonumber((tostring(MIdBox and MIdBox.Text or ""):gsub("^rbxassetid://",""):gsub("%D","")))
    if id and id>0 then
        pcall(function()
            MSnd:Stop()
            MSnd.SoundId="rbxassetid://"..id
            MSnd.Looped=true
            MSnd.Volume=S.vol or 0.5
            MSnd:Play()
        end)
        CP_stat("PLAYING  CUSTOM #"..id)
        return true
    end
    return false
end
local function CP_playIdx(i)
    local n=#CP_PL if n==0 then return end
    CP_idx=((i-1)%n)+1
    local tr=CP_PL[CP_idx]
    pcall(function()
        MSnd:Stop()
        MSnd.SoundId=tr.id
        MSnd.Looped=true
        MSnd.Volume=S.vol or 0.5
        MSnd:Play()
    end)
    CP_stat("PLAYING  "..tr.name)
end
local function CP_mBtn(txt,sx,sw,cb,bg)
    local b=Q("TextButton",CPmusic,{Size=UDim2.new(sw,0,0,24),Position=UDim2.new(sx,0,0,54),BackgroundColor3=bg or CP_tileClr(),BackgroundTransparency=0.35,TextColor3=(txt=="PLAY") and Color3.new(1,1,1) or CP_txtClr(),Font=Enum.Font.SourceSans,TextSize=11,Text=txt,TextTruncate=Enum.TextTruncate.AtEnd,BorderSizePixel=0,AutoButtonColor=false})
    b.MouseButton1Click:Connect(cb)
    return b
end
CP_mBtn("<",0.00,0.12,function() CP_playIdx(CP_idx-1) end)
MPlayBtn=CP_mBtn("PLAY",0.13,0.20,function()
    if not CP_playCustom() then CP_playIdx(CP_idx) end
end,DRd)
MSt=CP_mBtn("STOP",0.34,0.18,function() pcall(function() MSnd:Stop() end) CP_stat("STOPPED") end,Color3.fromRGB(100,0,0))
CP_mBtn(">",0.53,0.12,function() CP_playIdx(CP_idx+1) end)
MVo=CP_mBtn("VOL: "..math.floor((S.vol or 0.5)*100).."%",0.66,0.34,function()
    S.vol=(S.vol or 0.5)>=1 and 0.1 or math.min((S.vol or 0.5)+0.1,1)
    pcall(function() MSnd.Volume=S.vol end)
    pcall(function() MVo.Text="VOL: "..math.floor((S.vol or 0.5)*100).."%" end)
    CP_stat("VOLUME "..math.floor((S.vol or 0.5)*100).."%")
end)
MIdBox=Q("TextBox",CPmusic,{Name="MIdBox",Size=UDim2.new(0.38,-10,0,24),Position=UDim2.new(0,10,1,-30),BackgroundColor3=CP_tileClr(),BackgroundTransparency=0.35,Text="",PlaceholderText="Sound ID",PlaceholderColor3=Color3.fromRGB(90,90,110),TextColor3=CP_txtClr(),Font=Enum.Font.SourceSans,TextSize=11,ClearTextOnFocus=false,BorderSizePixel=0,TextXAlignment="Left"})
local CPloadB=Q("TextButton",CPmusic,{Size=UDim2.new(0.18,-6,0,24),Position=UDim2.new(0.40,6,1,-30),BackgroundColor3=CP_tileClr(),BackgroundTransparency=0.35,TextColor3=CP_txtClr(),Font=Enum.Font.SourceSans,TextSize=11,Text="LOAD",BorderSizePixel=0,AutoButtonColor=false})
CPloadB.MouseButton1Click:Connect(function()
    if not CP_playCustom() then logT("Bad sound id (paste numbers or rbxassetid://..)",false) end
end)
-- perfectly-square geometry: tiles + grid + music band recompute from the
-- real panel size (fires on resize and is re-asserted whenever home shows)
local function CP_sync()
    local okW,W=pcall(function() return HomeP.AbsoluteSize.X end)
    local okH,H=pcall(function() return HomeP.AbsoluteSize.Y end)
    if not okW or not okH or not W or not H or W<=0 or H<=0 then return end
    -- tiles take up the WHOLE control panel right of the launcher sidebar
    pcall(function()
        CPGRID.Position=UDim2.new(0,CP_SID,0,CP_MG)
        CPGRID.Size=UDim2.new(1,-(CP_SID+CP_MG),1,-2*CP_MG)
        local cw=math.floor((W-CP_SID-CP_MG-8-7*CP_GG)/8) -- 8 columns of smaller tiles
        if cw<30 then cw=30 end
        CPGRIDLayout.CellSize=UDim2.new(0,cw,0,cw)
        CPGRIDLayout.CellPadding=UDim2.new(0,CP_GG,0,CP_GG)
    end)
end
function OT_cpSync() pcall(CP_sync) end
pcall(function() HomeP:GetPropertyChangedSignal("AbsoluteSize"):Connect(function()OT_cpSync()end) end)
-- ═══════════ SEPARATE APP WINDOWS host the old tab pages ═══════════
ToolsP=Q("Frame",WinTools,{Name="ToolsP",Size=UDim2.new(1,-4,1,-34),Position=UDim2.new(0,2,0,30),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=true})
SetP=Q("Frame",WinSet,{Name="SetP",Size=UDim2.new(1,-4,1,-34),Position=UDim2.new(0,2,0,30),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=true})
function switchP(p)
    -- MULTI-WINDOW: opening one app never closes the previous ones anymore -
    -- every window shows/hides independently and the taskbar is ALWAYS on.
    -- Opening a window also clears its minimize strip button (it is open again).
    if p=="home" then
        OT_winShow(M)
        HomeP.Visible=true
        if MgrP and MgrP.Visible then OT_winHide(MgrP) end
        pcall(function() if OT_cpSync then OT_cpSync() end if OT_cpRefreshGrid then OT_cpRefreshGrid() end end)
    elseif p=="cmds" then
        OT_winShow(M)
        HomeP.Visible=false
        if MgrP then OT_winShow(MgrP) end
    elseif p=="term" then if WinTerm then OT_winShow(WinTerm) if OT_minDrop then OT_minDrop("WinTerm") end end
    elseif p=="tools" then if WinTools then OT_winShow(WinTools) if OT_minDrop then OT_minDrop("WinTools") end end
    elseif p=="set" then if WinSet then OT_winShow(WinSet) if OT_minDrop then OT_minDrop("WinSet") end end
    elseif p=="music" then if WinMusic then OT_winShow(WinMusic) if OT_minDrop then OT_minDrop("WinMusic") end end
    end
end
-- ═══════════════════════════════════════════════════════════
-- TGT PICKER: click "TGT:" in the top bar -> player submenu
-- Lists every player in the server plus SELF / NO ONE / OTHERS / ALL
-- presets. Clicking a player makes them the active target. Players who
-- leave vanish from the list automatically (and a leaving target falls
-- back to SELF). Pure GUI - never touches the game world.
-- ═══════════════════════════════════════════════════════════
do
local TGT_W,TGT_ROW=210,24
local TGT_PRESETS={{"SELF","s"},{"NO ONE","none"},{"OTHERS","others"},{"ALL","all"}}
TgtRows={}
function tgtDisplay(t)
    t=(t or S.tgt or "s"):lower()
    if t=="s"or t=="me"then return"SELF"end
    if t=="none"then return"NO ONE"end
    if t=="others"then return"OTHERS"end
    if t=="all"then return"ALL"end
    return t:upper()
end
-- re-paint one row to match the ACTIVE base mode (dark/light/translucent)
local function tgtModeFix(o)
    pcall(function()
        if OT_BaseMode=="light"and OT_lightOne then OT_lightOne(o)
        elseif OT_BaseMode=="translucent"and OT_transOne then OT_transOne(o)
        elseif OT_BaseMode=="metro"and OT_darkOne then OT_darkOne(o)
        elseif OT_darkOne then OT_darkOne(o) end
    end)
end
-- re-paint which row is the active target (accent bg + white text)
function tgtHL(t)
    t=(t or S.tgt or "s"):lower()
    local at=Color3.new(1,1,1)
    pcall(function() if OT_accText then at=OT_accText() end end)  -- black text on bright/white accents
    for name,row in pairs(TgtRows) do
        pcall(function()
            if name==t then
                -- The active target in the submenu is highlighted in white.
                row.Btn.BackgroundColor3=Color3.new(1,1,1)
                row.Btn.TextColor3=Color3.fromRGB(25,35,48)
            else
                row.Btn.BackgroundColor3=Color3.fromRGB(35,35,40)
                row.Btn.TextColor3=Color3.fromRGB(200,200,210)
                tgtModeFix(row.Btn)
            end
        end)
    end
    if TgtHdr then pcall(function() TgtHdr.Text="TARGET: "..tgtDisplay(t) end) end
end
-- single source of truth for target changes (terminal, tp picker, menu)
function setTgt(t,quiet)
    t=(t or "s"):lower()
    S.tgt=t
    Tg.Text="TGT: "..tgtDisplay(t)
    tgtHL(t)
    if not quiet then logT("Target -> "..tgtDisplay(t),true) end
end
-- rebuild the player rows (excl = a player that is mid-leave and must be skipped)
function tgtRefresh(excl)
    if not TgtScroll then return end
    for _,c in pairs(TgtScroll:GetChildren()) do pcall(function() c:Destroy() end) end
    TgtRows={}
    local list={}
    for _,p in ipairs(Pl:GetPlayers()) do table.insert(list,p) end  -- sort a copy, never the live table
    table.sort(list,function(a,b)return a.Name:lower()<b.Name:lower()end)
    local y=2
    for _,p in ipairs(list) do
        if p~=excl then
            local row=Q("TextButton",TgtScroll,{Size=UDim2.new(1,-8,0,22),Position=UDim2.new(0,4,0,y),BackgroundColor3=Color3.fromRGB(35,35,40),BackgroundTransparency=0,Text=" "..p.Name,TextColor3=Color3.fromRGB(200,200,210),Font=Enum.Font.SourceSans,TextSize=11,TextXAlignment="Left",BorderSizePixel=0,AutoButtonColor=false,Active=false,ZIndex=601})
            row.MouseButton1Click:Connect(function()setTgt(p.Name:lower())end)
            TgtRows[p.Name:lower()]={Btn=row}
            y=y+TGT_ROW
        end
    end
    TgtScroll.CanvasSize=UDim2.new(0,0,0,y)
    TgtPop.Size=UDim2.new(0,TGT_W,0,math.min(math.max(52+y,76),252))
    tgtHL(S.tgt)
end
-- popup frame (global so the settings module can put it on the AERO list)
TgtPop=Q("Frame",M,{Size=UDim2.new(0,TGT_W,0,76),Position=UDim2.new(1,-267,0,36),AnchorPoint=Vector2.new(1,0),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=false,ZIndex=600})
Q("UIStroke",TgtPop,{Color=Rd,Thickness=1,Transparency=.3})UI.Strokes[#UI.Strokes+1]=Q("UIStroke",TgtPop,{Color=Rd,Thickness=1,Transparency=.3})
TgtHdr=Q("TextLabel",TgtPop,{Size=UDim2.new(1,-30,0,18),Position=UDim2.new(0,8,0,3),BackgroundTransparency=1,Text="TARGET: "..tgtDisplay(S.tgt),TextColor3=Color3.fromRGB(200,200,210),Font=Enum.Font.SourceSans,TextSize=10,TextXAlignment="Left",TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=601})
Q("TextButton",TgtPop,{Size=UDim2.new(0,18,0,16),Position=UDim2.new(1,-21,0,2),Text="X",TextColor3=Rd,Font=Enum.Font.SourceSans,TextSize=11,BackgroundTransparency=1,ZIndex=601}).MouseButton1Click:Connect(function()TgtPop.Visible=false end)
for i,pr in ipairs(TGT_PRESETS) do
    local b=Q("TextButton",TgtPop,{Size=UDim2.new(0,48,0,20),Position=UDim2.new(0,4+(i-1)*52,0,22),Text=pr[1],TextColor3=Color3.fromRGB(220,220,230),Font=Enum.Font.SourceSans,TextSize=10,BackgroundColor3=Color3.fromRGB(35,35,40),BackgroundTransparency=0,BorderSizePixel=0,AutoButtonColor=false,ZIndex=601})
    b.MouseButton1Click:Connect(function()setTgt(pr[2])end)
end
Q("Frame",TgtPop,{Size=UDim2.new(1,-8,0,1),Position=UDim2.new(0,4,0,45),BackgroundColor3=DRd,BackgroundTransparency=0.4,BorderSizePixel=0,ZIndex=601})
TgtScroll=Q("ScrollingFrame",TgtPop,{Size=UDim2.new(1,-8,1,-52),Position=UDim2.new(0,4,0,48),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=4,ScrollBarImageColor3=DRd,CanvasSize=UDim2.new(0,0,0,0),ScrollingDirection="Y",Active=true,ZIndex=601})
-- the TGT label itself opens / closes the submenu
Tg.MouseButton1Click:Connect(function()
    if TgtPop.Visible then TgtPop.Visible=false
    else tgtRefresh() TgtPop.Visible=true end
end)
-- switching tabs dismisses the popup
local oSP=switchP
switchP=function(p)oSP(p)TgtPop.Visible=false end
-- minimizing / closing the panel also dismisses it
for _,c in pairs(Tb:GetChildren()) do
    pcall(function()
        if c.Text=="_"or c.Text=="X"then
            c.MouseButton1Click:Connect(function()TgtPop.Visible=false end)
        end
    end)
end
-- live list: joins appear, leaves vanish (a leaving target falls back to SELF)
Pl.PlayerAdded:Connect(function()tgtRefresh()end)
Pl.PlayerRemoving:Connect(function(p)
    tgtRefresh(p)
    if S.tgt==p.Name:lower()then
        setTgt("s",true)
        logT("Target left - back to SELF",true,Yl)
    end
end)
-- normalize the top-bar label ("TGT: S" -> "TGT: SELF") without logging
setTgt(S.tgt or "s",true)
end
-- ═══════════════════════════ END TGT PICKER ═══════════════════════════
TermP=Q("Frame",WinTerm,{Name="TermP",Size=UDim2.new(1,-4,1,-34),Position=UDim2.new(0,2,0,30),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=true})
L1=Q("Frame",TermP,{Size=UDim2.new(.35,0,1,0),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})
Q("UIStroke",L1,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
LH=Q("TextLabel",L1,{Size=UDim2.new(1,0,0,25),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,Text="  COMMANDS",TextColor3=DRd,Font=Enum.Font.SourceSans,TextSize=11,TextXAlignment="Left"})
Cl=Q("ScrollingFrame",L1,{Size=UDim2.new(1,0,1,-55),Position=UDim2.new(0,0,0,25),BackgroundTransparency=1,ScrollBarThickness=3,ScrollBarImageColor3=DRd,AutomaticCanvasSize="Y"})Q("UIListLayout",Cl,{Padding=UDim.new(0,2),SortOrder=Enum.SortOrder.LayoutOrder})
Bb=Q("Frame",L1,{Size=UDim2.new(1,0,0,30),Position=UDim2.new(0,0,1,-30),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})Q("UIStroke",Bb,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
Bt=Q("TextButton",Bb,{Size=UDim2.new(.33,0,1,0),BackgroundTransparency=1,Text="BUILD",TextColor3=Color3.fromRGB(100,100,120),Font=Enum.Font.SourceSans,TextSize=9})
Q("TextButton",Bb,{Size=UDim2.new(.33,0,1,0),Position=UDim2.new(.34,0,0,0),BackgroundTransparency=1,Text="CLIP ADD",TextColor3=Color3.fromRGB(100,100,120),Font=Enum.Font.SourceSans,TextSize=9}).MouseButton1Click:Connect(function()AddClip()end)
Q("TextButton",Bb,{Size=UDim2.new(.33,0,1,0),Position=UDim2.new(.67,0,0,0),BackgroundTransparency=1,Text="RESET",TextColor3=Color3.fromRGB(100,100,120),Font=Enum.Font.SourceSans,TextSize=9}).MouseButton1Click:Connect(function()S.Pos={};for _,b in pairs(UI.CustomBtns)do b:Destroy()end UI.CustomBtns={} end)
Cp=Q("Frame",TermP,{Size=UDim2.new(.65,0,1,0),Position=UDim2.new(.35,0,0,0),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})
Q("UIStroke",Cp,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
To=Q("ScrollingFrame",Cp,{Size=UDim2.new(1,-4,1,-40),Position=UDim2.new(0,2,0,0),BackgroundTransparency=1,ScrollBarThickness=3,ScrollBarImageColor3=DRd,AutomaticCanvasSize="Y",CanvasSize=UDim2.new(0,0,0,0)})Q("UIListLayout",To,{Padding=UDim.new(0,1),VerticalAlignment="Bottom",SortOrder=Enum.SortOrder.LayoutOrder})
Tf=Q("Frame",Cp,{Size=UDim2.new(1,-4,0,32),Position=UDim2.new(0,2,1,-36),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})Q("UIStroke",Tf,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
Q("TextLabel",Tf,{Size=UDim2.new(0,30,1,0),BackgroundTransparency=1,Text=">",TextColor3=Gr,Font=Enum.Font.SourceSans,TextSize=14,TextXAlignment="Center"})
Ti=Q("TextBox",Tf,{Size=UDim2.new(1,-35,1,0),Position=UDim2.new(0,30,0,0),BackgroundTransparency=1,Text="",PlaceholderText="type 'help' or 'run code'...",PlaceholderColor3=Color3.fromRGB(60,60,80),TextColor3=Rd,TextStrokeColor3=DRd,TextStrokeTransparency=.7,Font=Enum.Font.SourceSans,TextSize=14,ClearTextOnFocus=false,TextXAlignment="Left"})
-- ═══════════════════════════════════════════════════════════
-- ORGIN TOOLS PANEL (3rd TAB)
-- ESP / SEE-THRU / INV / INVIS (SPECTATOR MODE: walk to 1M,1M,1M @ 1B speed, invisible, no collision, inf HP)
-- CHOOSE PLAYER TO SPECTATE / NOCLIP / BOOST / FLY (GUI V3 method) / FLING targets + SPEED, JUMP, GRAVITY textbars
-- ═══════════════════════════════════════════════════════════
do
local OT_espEnabled=false
local OT_seeThrough=false
local OT_invCheck=false
local OT_espConn=nil
local OT_descConn=nil
local OT_tracers={}
local OT_distCache={}
local OT_transparencyBackup={}
local OT_invis=false
local OT_noclip=false
local OT_boost=false
local OT_baseSpeed=16
-- SPECTATOR MODE (INVIS): your body WALKS to the invisible 1M,1M,1M spot at
-- 1 BILLION speed with noclip on, so the server registers real movement
-- (no raw teleport). A heartbeat drive keeps pushing you there and, once
-- arrived, pins the spot every frame (respawn-proof). Fully invisible (no
-- trace), no collision, inf HP, camera-only spectate.
local OT_specPos=Vector3.new(1000000,1000000,1000000) -- 1M,1M,1M studs
local OT_specSpeed=1000000000 -- 1 BILLION: WalkSpeed for the walk over
local OT_specArrive=25 -- studs: inside this ring you count as arrived
local OT_specPhase="idle" -- "idle" | "walk" | "hold"
local OT_specChar=nil -- character the mode is riding (respawn detection)
local OT_specBusy=false -- true while a RESPAWN kill is pending (pauses inf HP)
local OT_specBackup=nil -- per-part snapshot; OFF restores it exactly (no trace)
local OT_specSaved=nil -- original CFrame, restored on OFF
local OT_specSavedHP=nil -- original {max,hp}, restored on OFF
local OT_specPlat=nil -- float platform spawned under the body once the destination is reached
local OT_specTarget=nil -- player being watched
local OT_specKill=nil -- hook: stop normal SPECTATE (wired in the camera section)
local OT_specWatch=nil -- hook: aim camera at a player (wired in the camera section)
local OT_specHome=nil -- hook: reset camera back to you (wired in the camera section)
local OT_selected={}
local OT_checkboxes={}
local OT_flingActive=false
local OT_FPDH=workspace.FallenPartsDestroyHeight

-- ---------- helpers ----------
local function OT_getTeamColor(player)
    local myTeam=LP.Team
    local theirTeam=player.Team
    if not theirTeam or not myTeam then return Color3.fromRGB(255,230,0) end
    if myTeam==theirTeam then return Color3.fromRGB(0,255,100) end
    if theirTeam.TeamColor then return theirTeam.TeamColor.Color end
    return Color3.fromRGB(255,60,60)
end

local function OT_getStuds(character)
    local myChar=LP.Character
    if not myChar or not character then return nil end
    local myPos=myChar:FindFirstChild("HumanoidRootPart")
    if not myPos or not myPos:IsA("BasePart") then
        local s,p=pcall(function() return myChar:GetPivot().Position end)
        if not s or not p or p.Magnitude<1 then return nil end
        myPos={Position=p}
    end
    local theirPos=character:FindFirstChild("HumanoidRootPart")
    if not theirPos or not theirPos:IsA("BasePart") then
        local s,p=pcall(function() return character:GetPivot().Position end)
        if not s or not p or p.Magnitude<1 then return nil end
        theirPos={Position=p}
    end
    local dist=math.floor((myPos.Position-theirPos.Position).Magnitude)
    if dist==0 then return nil end
    return dist
end

local function OT_getInventoryString(player)
    local items={}
    if player.Character then
        for _,item in ipairs(player.Character:GetChildren()) do
            if item:IsA("Tool") then table.insert(items,item.Name) end
        end
    end
    if player.Backpack then
        for _,item in ipairs(player.Backpack:GetChildren()) do
            if item:IsA("Tool") then table.insert(items,item.Name) end
        end
    end
    if #items==0 then return nil end
    local str=table.concat(items,", ")
    if #str>50 then str=string.sub(str,1,50).."..." end
    return str
end

-- ---------- ESP ----------
local function OT_createForPlayer(player)
    if player==LP then return end
    local char=player.Character
    if not char then return end
    if char:FindFirstChild("OTESP_Done") then return end
    local marker=Instance.new("BoolValue")
    marker.Name="OTESP_Done"
    marker.Parent=char
    local color=OT_getTeamColor(player)
    for _,desc in ipairs(char:GetDescendants()) do
        if desc:IsA("BasePart") and desc.Size.Magnitude>=0.5 then
            local box=Instance.new("BoxHandleAdornment")
            box.Name="OTESP_Box"
            box.Adornee=desc
            box.Size=desc.Size+Vector3.new(0.06,0.06,0.06)
            box.Color3=color
            box.Transparency=0.45
            box.AlwaysOnTop=true
            box.ZIndex=10
            box.Visible=true
            box.Parent=desc
        end
    end
    local root=char:FindFirstChild("HumanoidRootPart")
    if root then
        local bb=Instance.new("BillboardGui")
        bb.Name="OTESP_BB_"..player.UserId
        bb.Adornee=root
        bb.Size=UDim2.new(0,200,0,80)
        bb.StudsOffset=Vector3.new(0,4,0)
        bb.AlwaysOnTop=true
        bb.Parent=G
        local function lbl(name,text,y,col,sz)
            local t=Instance.new("TextLabel",bb)
            t.Name="OTE_"..name
            t.Size=UDim2.new(1,0,0,13)
            t.Position=UDim2.new(0,0,0,y)
            t.BackgroundTransparency=1
            t.Text=text
            t.TextColor3=col
            t.TextSize=sz
            t.Font=Enum.Font.SourceSans
            t.TextXAlignment="Center"
            t.TextStrokeTransparency=0.5
            t.TextStrokeColor3=Color3.fromRGB(0,0,0)
            t.TextWrapped=true
            return t
        end
        local displayName=player.DisplayName
        local username=player.Name
        local nameText=displayName~=username and (displayName.." (@"..username..")") or displayName
        lbl("Name",nameText,0,color,11)
        lbl("Dist","0 studs",14,Color3.fromRGB(200,200,200),10)
        lbl("Health","100 HP",26,Color3.fromRGB(100,255,100),10)
        local teamL=lbl("Team",player.Team and player.Team.Name or "",38,color,10)
        teamL.Visible=(player.Team~=nil)
        lbl("Inv","",50,Color3.fromRGB(180,180,255),9).Visible=false
    end
    if not OT_tracers[player] then
        local success,tracer=pcall(function()
            local t=Drawing.new("Line")
            t.Thickness=1
            t.Transparency=0.5
            t.Color=color
            t.Visible=true
            return t
        end)
        if success and tracer then OT_tracers[player]=tracer end
    end
end

local function OT_removeForCharacter(char,player)
    if not char then return end
    local marker=char:FindFirstChild("OTESP_Done")
    if marker then marker:Destroy() end
    for _,box in ipairs(char:GetDescendants()) do
        if box.Name=="OTESP_Box" and box:IsA("BoxHandleAdornment") then box:Destroy() end
    end
    local bb=G:FindFirstChild("OTESP_BB_"..player.UserId)
    if bb then bb:Destroy() end
end

local function OT_removeAllESP()
    for _,player in ipairs(Pl:GetPlayers()) do
        OT_removeForCharacter(player.Character,player)
        if OT_tracers[player] then pcall(function() OT_tracers[player]:Remove() end) OT_tracers[player]=nil end
    end
    OT_distCache={}
end

local function OT_startRenderLoop()
    if OT_espConn then return end
    OT_espConn=RS.RenderStepped:Connect(function()
        if ISO_DEAD then return end
        if not OT_espEnabled then
            if OT_espConn then OT_espConn:Disconnect() OT_espConn=nil end
            return
        end
        local myChar=LP.Character
        local myRoot=myChar and (myChar:FindFirstChild("HumanoidRootPart") or myChar:FindFirstChild("Torso"))
        local myScreenPos=nil
        if myRoot then
            local s,p=pcall(function() return Cam:WorldToViewportPoint(myRoot.Position) end)
            if s then myScreenPos=p end
        end
        for _,player in ipairs(Pl:GetPlayers()) do
            if player~=LP and player.Character and player.Character:FindFirstChild("OTESP_Done") then
                local color=OT_getTeamColor(player)
                local char=player.Character
                for _,box in ipairs(char:GetDescendants()) do
                    if box:IsA("BoxHandleAdornment") and box.Name=="OTESP_Box" then box.Color3=color end
                end
                local bb=G:FindFirstChild("OTESP_BB_"..player.UserId)
                if bb then
                    local root=char:FindFirstChild("HumanoidRootPart")
                    if root then bb.Adornee=root end
                    local nameL=bb:FindFirstChild("Name")
                    local distL=bb:FindFirstChild("Dist")
                    local healthL=bb:FindFirstChild("Health")
                    local teamL=bb:FindFirstChild("Team")
                    local invL=bb:FindFirstChild("Inv")
                    if nameL then
                        nameL.Text=player.DisplayName~=player.Name and (player.DisplayName.." (@"..player.Name..")") or player.DisplayName
                        nameL.TextColor3=color
                    end
                    local dist=OT_getStuds(char)
                    if dist and dist>0 then OT_distCache[player]=dist end
                    if distL then distL.Text=(OT_distCache[player] or 0).." studs" end
                    if healthL then
                        local hum=char:FindFirstChildOfClass("Humanoid")
                        if hum then
                            local hp=math.floor(hum.Health)
                            healthL.Text=hp.." HP"
                            if hp>60 then healthL.TextColor3=Color3.fromRGB(100,255,100)
                            elseif hp>30 then healthL.TextColor3=Color3.fromRGB(255,200,80)
                            else healthL.TextColor3=Color3.fromRGB(255,80,80) end
                        end
                    end
                    if teamL then
                        if player.Team then teamL.Text=player.Team.Name; teamL.TextColor3=color; teamL.Visible=true
                        else teamL.Visible=false end
                    end
                    if invL then
                        if OT_invCheck then
                            local invStr=OT_getInventoryString(player)
                            if invStr then invL.Text=invStr; invL.Visible=true else invL.Visible=false end
                        else invL.Visible=false end
                    end
                end
                if OT_tracers[player] and myScreenPos then
                    local theirRoot=char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso")
                    if theirRoot then
                        local s,theirScreenPos=pcall(function() return Cam:WorldToViewportPoint(theirRoot.Position) end)
                        if s and theirScreenPos.Z>0 then
                            OT_tracers[player].From=Vector2.new(myScreenPos.X,myScreenPos.Y)
                            OT_tracers[player].To=Vector2.new(theirScreenPos.X,theirScreenPos.Y)
                            OT_tracers[player].Color=color
                            OT_tracers[player].Visible=true
                        else OT_tracers[player].Visible=false end
                    else OT_tracers[player].Visible=false end
                elseif OT_tracers[player] then OT_tracers[player].Visible=false end
            end
        end
    end)
end

local function OT_enableESP()
    OT_espEnabled=true
    for _,player in ipairs(Pl:GetPlayers()) do OT_createForPlayer(player) end
    OT_startRenderLoop()
end
local function OT_disableESP()
    OT_espEnabled=false
    if OT_espConn then OT_espConn:Disconnect() OT_espConn=nil end
    OT_removeAllESP()
end

-- ---------- SEE-THROUGH ----------
local function OT_seeThroughOn()
    OT_seeThrough=true
    OT_transparencyBackup={}
    local function apply(obj)
        if (obj:IsA("BasePart") or obj:IsA("Decal") or obj:IsA("Texture")) then
            if obj.Transparency<0.5 then OT_transparencyBackup[obj]=obj.Transparency; obj.Transparency=0.5 end
        end
    end
    for _,obj in ipairs(workspace:GetDescendants()) do apply(obj) end
    if OT_descConn then OT_descConn:Disconnect() end
    OT_descConn=workspace.DescendantAdded:Connect(function(obj)
        if not OT_seeThrough then return end
        task.wait()
        apply(obj)
    end)
end
local function OT_seeThroughOff()
    OT_seeThrough=false
    if OT_descConn then OT_descConn:Disconnect() OT_descConn=nil end
    for obj,orig in pairs(OT_transparencyBackup) do
        if obj and obj.Parent then pcall(function() obj.Transparency=orig end) end
    end
    OT_transparencyBackup={}
end

-- ---------- INVIS = SPECTATOR MODE ----------
-- walk-over spectate: your body WALKS to an invisible spot 1,000,000 studs
-- out at 1 BILLION speed with noclip on - real movement the server registers,
-- not a raw teleport. Fully invisible (no trace left behind), no collision,
-- infinite health. A heartbeat drive pushes the walk forward and, once
-- arrived, pins the spot every frame - so respawns re-walk automatically and
-- nothing drags the body off the point. Only the camera follows a random
-- player (SWITCH cycles), and only AFTER the walk arrives. OFF returns you
-- to your exact original coordinates and restores every property it touched:
-- transparency, collisions, walk speed, health, camera.
function OT_taskSpectate(name)
    pcall(function()
        if name then
            TaskInput.PlaceholderText="SPECTATOR MODE - watching "..name
        else
            TaskInput.PlaceholderText="SPECTATOR MODE"
        end
        TaskInput.PlaceholderColor3=Color3.fromRGB(255,90,90)
    end)
end
function OT_taskRestore()
    pcall(function()
        TaskInput.PlaceholderText="type 'help'..."
        TaskInput.PlaceholderColor3=Color3.fromRGB(60,60,80)
    end)
end
local function OT_updateSpeed()
    local h=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
    if not h then return end
    if OT_boost then h.WalkSpeed=32 else h.WalkSpeed=OT_baseSpeed end
end

-- destination reached = a translucent platform snaps in UNDER the parked body
-- so the player literally FLOATS on it at 1M,1M,1M: physics-supported, kept
-- alive by the hold phase (re-spawned if the game eats it), destroyed on OFF
-- so nothing is ever left behind.
local function OT_specPlatEnsure()
    if OT_specPlat and OT_specPlat.Parent then return end
    pcall(function()
        OT_specPlat=Instance.new("Part")
        OT_specPlat.Name="OTE_SpecPlatform"
        OT_specPlat.Size=Vector3.new(8,1,8)
        OT_specPlat.Anchored=true -- the body floats: the platform never falls
        OT_specPlat.CanCollide=true
        OT_specPlat.Material=Enum.Material.SmoothPlastic
        OT_specPlat.Color=Color3.fromRGB(255,60,60)
        OT_specPlat.Transparency=0.6
        OT_specPlat.CFrame=CFrame.new(OT_specPos.X,OT_specPos.Y-3.5,OT_specPos.Z)
        OT_specPlat.Position=Vector3.new(OT_specPos.X,OT_specPos.Y-3.5,OT_specPos.Z)
        OT_specPlat.Parent=workspace
    end)
end

-- the walk engine, run every heartbeat: in "walk" phase the body is driven
-- toward the invisible 1M spot - Humanoid:MoveTo at 1 BILLION WalkSpeed (the
-- movement the server registers) plus a velocity push that covers the climb
-- walking alone cannot do. Inside the arrival ring the phase flips to "hold":
-- the heartbeat pins the exact spot every frame (char:MoveTo), so gravity,
-- game scripts or physics cannot drag the body away - and the camera finally
-- switches to the watched player. Respawns re-enter "walk" automatically.
local function OT_specDrive(char)
    local hum=char:FindFirstChildOfClass("Humanoid")
    local hr=char:FindFirstChild("HumanoidRootPart")
    if not hum or not hr then return end
    if OT_specPhase=="walk" then
        local delta=OT_specPos-hr.Position
        local dist=delta.Magnitude
        if dist>OT_specArrive then
            pcall(function() hum:MoveTo(OT_specPos) end) -- registered walk @ 1B speed
            pcall(function() -- velocity push: sized to land inside the ring, never past it
                local spd=math.min(OT_specSpeed,dist*60)
                hr.AssemblyLinearVelocity=Vector3.new(delta.X/dist*spd,delta.Y/dist*spd,delta.Z/dist*spd)
            end)
        else
            OT_specPhase="hold" -- arrived: park the body, THEN switch cameras
            pcall(function() hr.AssemblyLinearVelocity=Vector3.new(0,0,0) end)
            pcall(function() char:MoveTo(OT_specPos) end)
            OT_specPlatEnsure() -- destination reached: platform under the player, you float on it
            if OT_specTarget then
                if OT_specWatch then OT_specWatch(OT_specTarget) end -- camera only - body stays parked
                if OT_taskSpectate then OT_taskSpectate(OT_specTarget.Name) end
                logT("SPECTATOR: arrived at 1M,1M,1M - camera on "..OT_specTarget.Name,true)
            else
                logT("SPECTATOR: body parked at 1M,1M,1M - the FCAM part is your camera",true)
            end
        end
    elseif OT_specPhase=="hold" then
        pcall(function() char:MoveTo(OT_specPos) end) -- heartbeat keeps you there, respawn-proof
        pcall(function() hr.AssemblyLinearVelocity=Vector3.new(0,0,0) end)
        OT_specPlatEnsure() -- the float platform stays alive the whole hold
    end
end

-- snapshot every BasePart/Decal once, then force it fully invisible. OFF
-- restores the snapshot, so the body returns to the exact pre-mode state -
-- same transparency, same collisions. Nothing is left behind.
local function OT_specHide(char)
    for _,v in pairs(char:GetDescendants()) do
        if v:IsA("BasePart") or v:IsA("Decal") then
            if OT_specBackup[v]==nil then
                OT_specBackup[v]={
                    t=v.Transparency,
                    c=(v:IsA("BasePart"))and v.CanCollide or nil,
                }
            end
            pcall(function()
                v.Transparency=1 -- fully invisible: nothing marks where you went
                if v:IsA("BasePart") then
                    v.CanCollide=false -- no collision: the walk goes straight through walls
                end
            end)
        end
    end
end

-- put every touched property back exactly the way it was (no trace)
local function OT_specRestore()
    for v,rec in pairs(OT_specBackup or {}) do
        pcall(function()
            v.Transparency=rec.t
            if rec.c~=nil then v.CanCollide=rec.c end
        end)
    end
    OT_specBackup={}
end

-- random spectator target: another player, never yourself, prefer live characters
local function OT_specPick(exclude)
    local list=Pl:GetPlayers()
    local cands={}
    for _,p in ipairs(list) do
        if p~=LP and p~=exclude and p.Character and p.Character:FindFirstChildOfClass("Humanoid") then
            table.insert(cands,p)
        end
    end
    if #cands==0 then
        for _,p in ipairs(list) do
            if p~=LP and p~=exclude then table.insert(cands,p) end
        end
    end
    if #cands==0 then return nil end
    return cands[math.random(#cands)]
end

local function OT_toggleInvis()
    OT_invis=not OT_invis
    local char=LP.Character
    if not char then OT_invis=false return end
    local hum=char:FindFirstChildOfClass("Humanoid")
    if OT_invis then
        local hr0=char:FindFirstChild("HumanoidRootPart")
        if not hr0 then OT_invis=false return end
        OT_specSaved=hr0.CFrame -- 1) remember home - OFF returns exactly here
        OT_specSavedHP=hum and {m=hum.MaxHealth,h=hum.Health} or nil
        OT_specBackup={} -- 2) snapshot taken by the hide pass below
        OT_specChar=char -- respawn detection rides on this
        OT_specPhase="walk" -- 3) the walk starts on the next heartbeat
        OT_specHide(char) -- 4) fully invisible + no collision (no trace)
        if hum then
            hum.MaxHealth=math.huge hum.Health=math.huge -- 5) inf HP
            hum.WalkSpeed=OT_specSpeed -- 6) 1 BILLION speed for the walk over
        end
        OT_specTarget=nil -- no random spectate: the FCAM at your original spot IS the camera
        if OT_specKill then OT_specKill() end -- 7) take the camera from normal SPECTATE
        pcall(function() -- 8) trigger FCAM at your ORIGINAL spot: the camera stays
            if OT_fcamSet then OT_fcamSet(true,OT_specSaved.Position,true) end -- home while the body walks away
        end)
        if OT_taskSpectate then OT_taskSpectate(nil) end
        logT("SPECTATOR MODE ON - walking to 1M,1M,1M @ 1B speed (noclip, invisible, inf HP) - FCAM flies at your original spot",true)
    else
        OT_specPhase="idle"
        OT_specChar=nil
        OT_specBusy=false
        pcall(function() if OT_specPlat then OT_specPlat:Destroy() end end)
        OT_specPlat=nil -- float platform picked up: no trace
        OT_specRestore() -- 1) original transparency / collisions back (no trace)
        if hum and OT_specSavedHP then hum.MaxHealth=OT_specSavedHP.m hum.Health=OT_specSavedHP.h end -- 2) original health back
        local hr=char:FindFirstChild("HumanoidRootPart")
        if hr then
            pcall(function() hr.AssemblyLinearVelocity=Vector3.new(0,0,0) end)
            if hum then OT_updateSpeed() end -- walk speed back to normal (boost-aware)
        end
        if hr and OT_specSaved then
            pcall(function() hr.CFrame=OT_specSaved end) -- 3) exact original coordinates
            pcall(function() char:MoveTo(OT_specSaved.Position) end) -- and a MoveTo in case the game hooks CFrame
        end
        OT_specTarget=nil
        pcall(function() if OT_fcam and OT_fcamSet then OT_fcamSet(false) end end) -- release the fcam the mode owns
        if OT_specHome then OT_specHome() end -- 4) camera back to you
        if OT_taskRestore then OT_taskRestore() end -- 5) taskbar back to normal
        logT("SPECTATOR MODE OFF - back at your original spot, nothing left behind",true)
    end
    if OT_specTaskSync then pcall(OT_specTaskSync) end -- taskbar FCAM group mirrors the state
end

-- CHOOSE PLAYER TO SPECTATE: pin the spectator camera to one explicit player
-- instead of the random pick. Shared by the TOOLS button and the
-- terminal / taskbar 'choose <player>' command.
function OT_specChoose(pl)
    if not OT_invis then
        logT("CHOOSE PLAYER TO SPECTATE: SPECTATOR MODE is OFF - flip SPECTATOR first",false)
        return false
    end
    if not pl or pl==LP then
        logT("CHOOSE PLAYER TO SPECTATE: pick another player (not you)",false)
        return false
    end
    OT_specTarget=pl
    if OT_specPhase=="hold" and OT_specWatch then OT_specWatch(pl) end -- parked: move the camera now
    if OT_taskSpectate then OT_taskSpectate(pl.Name) end -- taskbar shows who is watched
    logT("CHOOSE PLAYER TO SPECTATE: now watching "..pl.Name
        ..(OT_specPhase=="walk" and " (camera locks in on arrival)" or ""),true)
    return true
end

-- ---------- FLING ----------
local OT_AntiFlingPos=nil -- was getgenv().OT_OldPos: V2.1 keeps getgenv empty
local function OT_SkidFling(TargetPlayer)
    local Character=LP.Character
    local Humanoid=Character and Character:FindFirstChildOfClass("Humanoid")
    local RootPart=Humanoid and Humanoid.RootPart
    local TCharacter=TargetPlayer.Character
    if not TCharacter then return end
    local THumanoid=TCharacter:FindFirstChildOfClass("Humanoid")
    local TRootPart=THumanoid and THumanoid.RootPart
    local THead=TCharacter:FindFirstChild("Head")
    local Accessory=TCharacter:FindFirstChildOfClass("Accessory")
    local Handle=Accessory and Accessory:FindFirstChild("Handle")
    if Character and Humanoid and RootPart then
        if RootPart.Velocity.Magnitude<50 then OT_AntiFlingPos=RootPart.CFrame end
        if THumanoid and THumanoid.Sit then return end
        if THead then Cam.CameraSubject=THead
        elseif Handle then Cam.CameraSubject=Handle
        elseif THumanoid then Cam.CameraSubject=THumanoid end
        if not TCharacter:FindFirstChildWhichIsA("BasePart") then return end
        local FPos=function(BasePart,Pos,Ang)
            RootPart.CFrame=CFrame.new(BasePart.Position)*Pos*Ang
            Character:SetPrimaryPartCFrame(CFrame.new(BasePart.Position)*Pos*Ang)
            RootPart.Velocity=Vector3.new(9e7,9e7*10,9e7)
            RootPart.RotVelocity=Vector3.new(9e8,9e8,9e8)
        end
        local SFBasePart=function(BasePart)
            local TimeToWait=2
            local Time=tick()
            local Angle=0
            repeat
                if RootPart and THumanoid then
                    if BasePart.Velocity.Magnitude<50 then
                        Angle=Angle+100
                        FPos(BasePart,CFrame.new(0,1.5,0)+THumanoid.MoveDirection*BasePart.Velocity.Magnitude/1.25,CFrame.Angles(math.rad(Angle),0,0))
                        task.wait()
                        FPos(BasePart,CFrame.new(0,-1.5,0)+THumanoid.MoveDirection*BasePart.Velocity.Magnitude/1.25,CFrame.Angles(math.rad(Angle),0,0))
                        task.wait()
                    else
                        FPos(BasePart,CFrame.new(0,1.5,THumanoid.WalkSpeed),CFrame.Angles(math.rad(90),0,0))
                        task.wait()
                        FPos(BasePart,CFrame.new(0,-1.5,-THumanoid.WalkSpeed),CFrame.Angles(0,0,0))
                        task.wait()
                    end
                end
            until Time+TimeToWait<tick() or not OT_flingActive
        end
        workspace.FallenPartsDestroyHeight=0/0
        local BV=Instance.new("BodyVelocity")
        BV.Parent=RootPart
        BV.Velocity=Vector3.new(0,0,0)
        BV.MaxForce=Vector3.new(9e9,9e9,9e9)
        Humanoid:SetStateEnabled(Enum.HumanoidStateType.Seated,false)
        if TRootPart then SFBasePart(TRootPart)
        elseif THead then SFBasePart(THead)
        elseif Handle then SFBasePart(Handle) end
        BV:Destroy()
        Humanoid:SetStateEnabled(Enum.HumanoidStateType.Seated,true)
        Cam.CameraSubject=Humanoid
        if OT_AntiFlingPos then
            repeat
                RootPart.CFrame=OT_AntiFlingPos*CFrame.new(0,.5,0)
                Character:SetPrimaryPartCFrame(OT_AntiFlingPos*CFrame.new(0,.5,0))
                Humanoid:ChangeState("GettingUp")
                for _,part in pairs(Character:GetChildren()) do
                    if part:IsA("BasePart") then part.Velocity,part.RotVelocity=Vector3.new(),Vector3.new() end
                end
                task.wait()
            until (RootPart.Position-OT_AntiFlingPos.p).Magnitude<25
            workspace.FallenPartsDestroyHeight=OT_FPDH
        end
    end
end

local function OT_startFling()
    if OT_flingActive then return end
    local count=0
    for _ in pairs(OT_selected) do count=count+1 end
    if count==0 then logT("FLING: no targets selected.",false) return end
    OT_flingActive=true
    logT("FLING started on "..count.." target(s).",true)
    spawn(function()
        while OT_flingActive do
            local validTargets={}
            for name,player in pairs(OT_selected) do
                if player and player.Parent then validTargets[name]=player
                else OT_selected[name]=nil end
            end
            for _,player in pairs(validTargets) do
                if OT_flingActive then OT_SkidFling(player); task.wait(0.1) else break end
            end
            task.wait(0.5)
        end
    end)
end
local function OT_stopFling()
    if OT_flingActive then OT_flingActive=false; logT("FLING stopped.",true)
        pcall(function() OC_markStopped("FLING","stopped by user") end) end
end

-- ---------- PANEL UI ----------
local function OT_btn(parent,text,x,y,w,h,color)
    local btn=Q("TextButton",parent,{Size=UDim2.new(0,w,0,h),Position=UDim2.new(0,x,0,y),BackgroundColor3=color or Color3.fromRGB(40,40,40),TextColor3=Color3.new(1,1,1),Font=Enum.Font.SourceSans,TextSize=10,Text=text,BorderSizePixel=0})
    return btn
end
local function OT_box(parent,x,y,w,ph)
    local b=Q("TextBox",parent,{Size=UDim2.new(0,w,0,22),Position=UDim2.new(0,x,0,y),BackgroundColor3=Color3.fromRGB(20,20,20),Text="",PlaceholderText=ph or "",PlaceholderColor3=Color3.fromRGB(90,90,110),TextColor3=Color3.new(1,1,1),Font=Enum.Font.SourceSans,TextSize=11,ClearTextOnFocus=false,TextXAlignment="Center",BorderSizePixel=0})
    return b
end
local function OT_lbl(parent,text,x,y,w)
    return Q("TextLabel",parent,{Size=UDim2.new(0,w,0,22),Position=UDim2.new(0,x,0,y),BackgroundTransparency=1,Text=text,TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=10,TextXAlignment="Left"})
end

local OT_EspBtn=OT_btn(ToolsP,"ESP: OFF",5,6,100,22)
local OT_SeeBtn=OT_btn(ToolsP,"SEE-THRU: OFF",110,6,110,22)
local OT_InvBtn=OT_btn(ToolsP,"INV: OFF",5,32,100,22)
local OT_SpecModeBtn=OT_btn(ToolsP,"SPECTATOR: OFF",110,32,110,22)
local OT_NoclipBtn=OT_btn(ToolsP,"NOCLIP: OFF",5,58,100,22)
local OT_BoostBtn=OT_btn(ToolsP,"BOOST: OFF",110,58,110,22)
local OT_AllBtn=OT_btn(ToolsP,"SELECT ALL",5,84,100,22)
local OT_NoneBtn=OT_btn(ToolsP,"DESELECT ALL",110,84,110,22)
local OT_FlingStartBtn=OT_btn(ToolsP,"START FLING",5,110,100,22,Color3.fromRGB(0,160,0))
local OT_FlingStopBtn=OT_btn(ToolsP,"STOP FLING",110,110,110,22,DRd)

Q("Frame",ToolsP,{Size=UDim2.new(0,220,0,1),Position=UDim2.new(0,5,0,138),BackgroundColor3=DRd,BorderSizePixel=0})
OT_lbl(ToolsP,"SPEED",5,146,45)
local OT_SpeedBox=OT_box(ToolsP,55,146,70,"16")
OT_lbl(ToolsP,"JUMP",5,172,45)
local OT_JumpBox=OT_box(ToolsP,55,172,70,"50")
OT_lbl(ToolsP,"GRAVITY",5,198,55)
local OT_GravBox=OT_box(ToolsP,65,198,60,"196.2")
-- per-stat ON/OFF replaces the old APPLY STATS button: ON = the heartbeat
-- pins the typed value every frame, OFF = the stat goes straight back to
-- normal. Everything lives inside ONE local (OT_statPin): the script main
-- chunk sits close to the 200-local executor limit, so no new top-level
-- locals may be introduced here.
local OT_statPin={sp=nil,jp=nil,gv=nil,said=false}
OT_statPin.hum=function()
    return LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
end
OT_statPin.say=function()
    if not OT_statPin.said then
        OT_statPin.said=true
        logT("STATS: ON = heartbeated every frame, OFF = back to normal",true)
    end
end
OT_statPin.tglS=OT_btn(ToolsP,"SPEED: OFF",130,146,90,22)
OT_statPin.tglJ=OT_btn(ToolsP,"JUMP: OFF",130,172,90,22)
OT_statPin.tglG=OT_btn(ToolsP,"GRAVITY: OFF",130,198,90,22)

-- camera section: spectate the active target + reset your own view
Q("Frame",ToolsP,{Size=UDim2.new(0,220,0,1),Position=UDim2.new(0,5,0,252),BackgroundColor3=DRd,BorderSizePixel=0})
local OT_SpecBtn=OT_btn(ToolsP,"SPECTATE: OFF",5,258,105,22)
local OT_ResetCamBtn=OT_btn(ToolsP,"RESET CAM",115,258,105,22)
local OT_CamLbl=OT_lbl(ToolsP,"CAM: YOU",5,284,130)
OT_CamLbl.TextTruncate=Enum.TextTruncate.AtEnd
local OT_SwitchBtn=OT_btn(ToolsP,"SWITCH",140,284,75,22,DRd)
local OT_RespawnBtn=OT_btn(ToolsP,"RESPAWN",5,310,210,22,DRd)
local OT_ChooseBtn=OT_btn(ToolsP,"CHOOSE PLAYER TO SPECTATE",5,336,210,22,DRd)
Q("Frame",ToolsP,{Size=UDim2.new(0,220,0,1),Position=UDim2.new(0,5,0,362),BackgroundColor3=DRd,BorderSizePixel=0})
local OT_FlyBtn=OT_btn(ToolsP,"FLY: OFF",5,368,100,22)
local OT_FlyUpBtn=OT_btn(ToolsP,"UP",110,368,50,22)
local OT_FlyDnBtn=OT_btn(ToolsP,"DOWN",165,368,50,22)
local OT_FlyMinusBtn=OT_btn(ToolsP,"-",5,394,30,22)
local OT_FlyMultLbl=Q("TextLabel",ToolsP,{Size=UDim2.new(0,40,0,22),Position=UDim2.new(0,40,0,394),BackgroundTransparency=1,Text="x1",TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=11,TextXAlignment="Center"})
local OT_FlyPlusBtn=OT_btn(ToolsP,"+",85,394,30,22)
OT_lbl(ToolsP,"walk-fly speed",125,394,90)
-- FCAM: the fly, but a red 90%-transparent PART flies and the camera rides it
Q("Frame",ToolsP,{Size=UDim2.new(0,220,0,1),Position=UDim2.new(0,5,0,420),BackgroundColor3=DRd,BorderSizePixel=0})
local OT_FcamBtn=OT_btn(ToolsP,"FCAM: OFF",5,426,100,22)
local OT_FcamOrigBtn=OT_btn(ToolsP,"FCAM>ORIGINAL",110,426,110,22)
local OT_FcamInvisBtn=OT_btn(ToolsP,"FCAM>INVIS SPOT",5,452,105,22)
local OT_FcamClickBtn=OT_btn(ToolsP,"FCAM CLICK TP: OFF",115,452,105,22)
local OT_FcamTpBtn=OT_btn(ToolsP,"TELEPORT WHERE FCAM IS",5,478,210,22)
OT_SwitchBtn.MouseButton1Click:Connect(function()
    OC_run("SWITCH SPEC",function()
        if not OT_invis then logT("SPECTATOR MODE is OFF - flip SPECTATOR first",false) return end
        local nxt=OT_specPick(OT_specTarget)
        if not nxt then logT("SPECTATOR: no other player to switch to",false) return end
        OT_specTarget=nxt
        if OT_specPhase=="hold" then -- already parked: the camera can move now
            if OT_specWatch then OT_specWatch(nxt) end
            if OT_taskSpectate then OT_taskSpectate(nxt.Name) end
        end
        logT("SPECTATOR: watching "..nxt.Name..(OT_specPhase=="walk" and " (camera locks in on arrival)" or ""),true)
    end,{detail="cycle spectator camera to another random player"})
end)

-- player selection list (right side)
local OT_ListFrame=Q("Frame",ToolsP,{Size=UDim2.new(0,170,1,-10),Position=UDim2.new(1,-175,0,0),BackgroundColor3=Color3.fromRGB(30,30,30),BorderSizePixel=0})
-- FLING target list: rows below use Active=false so touch drags reach this ScrollingFrame (mobile scroll)
local OT_ListScroll=Q("ScrollingFrame",OT_ListFrame,{Size=UDim2.new(1,-10,1,-10),Position=UDim2.new(0,5,0,5),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=4,ScrollBarImageColor3=DRd,CanvasSize=UDim2.new(0,0,0,0),ScrollingDirection="Y",Active=true})

local function OT_refreshList()
    for _,child in pairs(OT_ListScroll:GetChildren()) do child:Destroy() end
    OT_checkboxes={}
    local list=Pl:GetPlayers()
    table.sort(list,function(a,b) return a.Name:lower()<b.Name:lower() end)
    local yPosition=2
    for _,player in ipairs(list) do
        if player~=LP then
            local entry=Q("Frame",OT_ListScroll,{Size=UDim2.new(1,-8,0,20),Position=UDim2.new(0,4,0,yPosition),BackgroundColor3=Color3.fromRGB(50,50,50),BorderSizePixel=0})
            local checkbox=Q("TextButton",entry,{Size=UDim2.new(0,16,0,16),Position=UDim2.new(0,2,0.5,-8),BackgroundColor3=Color3.fromRGB(70,70,70),BorderSizePixel=0,Text="",Active=false})
            local checkmark=Q("TextLabel",checkbox,{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text="✓",TextColor3=Color3.fromRGB(0,255,0),TextSize=13,Font=Enum.Font.SourceSans,Visible=OT_selected[player.Name]~=nil})
            local nameL=Q("TextLabel",entry,{Size=UDim2.new(1,-25,1,0),Position=UDim2.new(0,22,0,0),BackgroundTransparency=1,Text=player.Name,TextColor3=Color3.fromRGB(220,220,220),TextSize=11,Font=Enum.Font.SourceSans,TextXAlignment="Left"})
            local clickArea=Q("TextButton",entry,{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text="",ZIndex=2,Active=false})
            clickArea.MouseButton1Click:Connect(function()
                if OT_selected[player.Name] then
                    OT_selected[player.Name]=nil
                    checkmark.Visible=false
                else
                    OT_selected[player.Name]=player
                    checkmark.Visible=true
                end
            end)
            OT_checkboxes[player.Name]={Entry=entry,Checkmark=checkmark}
            yPosition=yPosition+23
        end
    end
    OT_ListScroll.CanvasSize=UDim2.new(0,0,0,yPosition+2)
end

local function OT_selectAll(on)
    for _,player in ipairs(Pl:GetPlayers()) do
        if player~=LP then
            local cd=OT_checkboxes[player.Name]
            if cd then
                if on then OT_selected[player.Name]=player; cd.Checkmark.Visible=true
                else OT_selected[player.Name]=nil; cd.Checkmark.Visible=false end
            end
        end
    end
end

-- ---------- BUTTON CONNECTIONS ----------
OT_EspBtn.MouseButton1Click:Connect(function()
    if OT_espEnabled then
        OC_stop("ESP")  -- manager marks STOPPED + runs the stop switch
    else
        OC_run("ESP",function()
            OT_espEnabled=true
            OT_enableESP()
        end,{keepOpen=true,detail="box ESP + tracers + billboards",
            stopFn=function()
                OT_disableESP()
                OT_EspBtn.Text="ESP: OFF" OT_EspBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
            end})
    end
    OT_EspBtn.Text="ESP: "..(OT_espEnabled and "ON" or "OFF")
    OT_EspBtn.BackgroundColor3=OT_espEnabled and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    logT("ESP "..(OT_espEnabled and "ON" or "OFF"),true)
end)
OT_SeeBtn.MouseButton1Click:Connect(function()
    if OT_seeThrough then
        OC_stop("SEE-THRU")
    else
        OC_run("SEE-THRU",function()
            OT_seeThroughOn()
        end,{keepOpen=true,detail="walls fade to 50% transparent",
            stopFn=function()
                OT_seeThroughOff()
                OT_SeeBtn.Text="SEE-THRU: OFF" OT_SeeBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
            end})
    end
    OT_SeeBtn.Text="SEE-THRU: "..(OT_seeThrough and "ON" or "OFF")
    OT_SeeBtn.BackgroundColor3=OT_seeThrough and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    logT("See-through "..(OT_seeThrough and "ON" or "OFF"),true)
end)
OT_InvBtn.MouseButton1Click:Connect(function()
    if OT_invCheck then
        OC_stop("INV")
    else
        OC_run("INV",function()
            OT_invCheck=true
        end,{keepOpen=true,detail="shows target inventories inside ESP",
            stopFn=function()
                OT_invCheck=false
                OT_InvBtn.Text="INV: OFF" OT_InvBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
            end})
    end
    OT_InvBtn.Text="INV: "..(OT_invCheck and "ON" or "OFF")
    OT_InvBtn.BackgroundColor3=OT_invCheck and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    logT("Inventory check "..(OT_invCheck and "ON" or "OFF"),true)
end)
function OT_specTaskSync() -- the taskbar FCAM group mirrors SPECTATOR MODE
    pcall(function()
        if TaskSpecBtn then
            TaskSpecBtn.Text="SPECTATOR MODE: "..(OT_invis and "ON" or "OFF")
            TaskSpecBtn.TextColor3=OT_invis and Color3.fromRGB(90,255,140) or Color3.fromRGB(120,120,140)
        end
    end)
end
function OT_specModeToggle() -- one entry shared by the TOOLS button + the taskbar FCAM group
    if OT_invis then
        OC_stop("SPECTATOR")
    else
        OC_run("SPECTATOR",function()
            OT_toggleInvis()
            if not OT_invis then error("could not enter spectator mode - no other player to watch") end
        end,{keepOpen=true,detail="SPECTATOR MODE: walk to 1M,1M,1M @ 1B speed (noclip, invisible, inf HP), camera-only spectate",
            stopFn=function()
                if OT_invis then OT_toggleInvis() end
                OT_SpecModeBtn.Text="SPECTATOR: OFF" OT_SpecModeBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
                if OT_specTaskSync then pcall(OT_specTaskSync) end
            end})
    end
    OT_SpecModeBtn.Text="SPECTATOR: "..(OT_invis and "ON" or "OFF")
    OT_SpecModeBtn.BackgroundColor3=OT_invis and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    if OT_specTaskSync then pcall(OT_specTaskSync) end
    logT(OT_invis and "SPECTATOR: ON" or "SPECTATOR: OFF",true)
end
OT_SpecModeBtn.MouseButton1Click:Connect(function()OT_specModeToggle()end)
OT_NoclipBtn.MouseButton1Click:Connect(function()
    if OT_noclip then
        OC_stop("NOCLIP")
    else
        OC_run("NOCLIP",function()
            OT_noclip=true
        end,{keepOpen=true,detail="walls off, enforced every heartbeat",
            stopFn=function()
                OT_noclip=false
                OT_NoclipBtn.Text="NOCLIP: OFF" OT_NoclipBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
            end})
    end
    OT_NoclipBtn.Text="NOCLIP: "..(OT_noclip and "ON" or "OFF")
    OT_NoclipBtn.BackgroundColor3=OT_noclip and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    logT("Noclip "..(OT_noclip and "ON" or "OFF"),true)
end)
OT_BoostBtn.MouseButton1Click:Connect(function()
    if OT_boost then
        OC_stop("BOOST")
    else
        OC_run("BOOST",function()
            OT_boost=true
            OT_updateSpeed()
        end,{keepOpen=true,detail="walk speed forced to 32",
            stopFn=function()
                OT_boost=false
                OT_updateSpeed()
                OT_BoostBtn.Text="BOOST: OFF" OT_BoostBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
            end})
    end
    OT_BoostBtn.Text="BOOST: "..(OT_boost and "ON" or "OFF")
    OT_BoostBtn.BackgroundColor3=OT_boost and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    logT("Boost "..(OT_boost and "ON (speed 32)" or "OFF"),true)
end)
OT_AllBtn.MouseButton1Click:Connect(function() OT_selectAll(true) end)
OT_NoneBtn.MouseButton1Click:Connect(function() OT_selectAll(false) end)
OT_FlingStartBtn.MouseButton1Click:Connect(function()
    if OT_flingActive then return end
    local cnt=0
    for _ in pairs(OT_selected) do cnt=cnt+1 end
    if cnt==0 then logT("FLING: no targets selected.",false) return end
    OC_run("FLING",function()
        OT_startFling()
    end,{keepOpen=true,detail="physics fling on "..cnt.." selected target(s)",
        stopFn=function() OT_stopFling() end})
end)
OT_FlingStopBtn.MouseButton1Click:Connect(OT_stopFling)

-- heartbeated stats: each row has its own ON/OFF. ON arms the typed value
-- and the ORGIN heartbeat re-applies it EVERY frame - game scripts, respawns
-- and anti-cheats cannot quietly reset it. OFF stops the pin and puts the
-- stat straight back to normal: WalkSpeed 16 (boost-aware), JumpPower 50,
-- Gravity 196.2. The buttons + helpers live on OT_statPin (see the stats UI
-- above) - one local for the whole feature.
OT_statPin.tglS.MouseButton1Click:Connect(function()
    if OT_statPin.sp then
        OC_stop("SPEED")
    else
        local sp=tonumber(OT_SpeedBox.Text)
        if not sp or sp<=0 then logT("SPEED: type a number in the box first",false) return end
        OC_run("SPEED",function()
            OT_baseSpeed=sp OT_statPin.sp=sp OT_updateSpeed()
        end,{keepOpen=true,detail="WalkSpeed "..sp.." heartbeated every frame",
            stopFn=function()
                OT_statPin.sp=nil
                OT_baseSpeed=16 -- OFF: straight back to normal
                OT_updateSpeed()
                OT_statPin.tglS.Text="SPEED: OFF" OT_statPin.tglS.BackgroundColor3=Color3.fromRGB(40,40,40)
            end})
    end
    OT_statPin.tglS.Text="SPEED: "..(OT_statPin.sp and "ON" or "OFF")
    OT_statPin.tglS.BackgroundColor3=OT_statPin.sp and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    if OT_statPin.sp then OT_statPin.say() end
    logT(OT_statPin.sp and ("SPEED ON - WalkSpeed "..OT_statPin.sp.." every frame")
        or "SPEED OFF - WalkSpeed back to normal",true)
end)
OT_statPin.tglJ.MouseButton1Click:Connect(function()
    if OT_statPin.jp then
        OC_stop("JUMP")
    else
        local jp=tonumber(OT_JumpBox.Text)
        if not jp then logT("JUMP: type a number in the box first",false) return end
        OC_run("JUMP",function()
            pcall(function()
                local h=OT_statPin.hum()
                if h then h.UseJumpPower=true; h.JumpPower=jp end
            end)
            OT_statPin.jp=jp
        end,{keepOpen=true,detail="JumpPower "..jp.." heartbeated every frame",
            stopFn=function()
                OT_statPin.jp=nil
                pcall(function()
                    local h=OT_statPin.hum()
                    if h then h.UseJumpPower=true; h.JumpPower=50 end -- back to normal
                end)
                OT_statPin.tglJ.Text="JUMP: OFF" OT_statPin.tglJ.BackgroundColor3=Color3.fromRGB(40,40,40)
            end})
    end
    OT_statPin.tglJ.Text="JUMP: "..(OT_statPin.jp and "ON" or "OFF")
    OT_statPin.tglJ.BackgroundColor3=OT_statPin.jp and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    if OT_statPin.jp then OT_statPin.say() end
    logT(OT_statPin.jp and ("JUMP ON - JumpPower "..OT_statPin.jp.." every frame")
        or "JUMP OFF - JumpPower back to 50",true)
end)
OT_statPin.tglG.MouseButton1Click:Connect(function()
    if OT_statPin.gv then
        OC_stop("GRAVITY")
    else
        local gv=tonumber(OT_GravBox.Text)
        if not gv or gv<0 then logT("GRAVITY: type a number in the box first",false) return end
        OC_run("GRAVITY",function()
            pcall(function() workspace.Gravity=gv end)
            OT_statPin.gv=gv
        end,{keepOpen=true,detail="Gravity "..gv.." heartbeated every frame",
            stopFn=function()
                OT_statPin.gv=nil
                pcall(function() workspace.Gravity=196.2 end) -- back to normal
                OT_statPin.tglG.Text="GRAVITY: OFF" OT_statPin.tglG.BackgroundColor3=Color3.fromRGB(40,40,40)
            end})
    end
    OT_statPin.tglG.Text="GRAVITY: "..(OT_statPin.gv and "ON" or "OFF")
    OT_statPin.tglG.BackgroundColor3=OT_statPin.gv and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    if OT_statPin.gv then OT_statPin.say() end
    logT(OT_statPin.gv and ("GRAVITY ON - Gravity "..OT_statPin.gv.." every frame")
        or "GRAVITY OFF - back to 196.2",true)
end)
-- typing a new number + Enter while a stat is ON re-pins it without re-toggling
OT_SpeedBox.FocusLost:Connect(function(e)
    if not e or not OT_statPin.sp then return end
    local sp=tonumber(OT_SpeedBox.Text)
    if sp and sp>0 then
        OT_baseSpeed=sp OT_statPin.sp=sp OT_updateSpeed()
        logT("SPEED -> "..sp.." (still ON, heartbeated)",true)
    end
end)
OT_JumpBox.FocusLost:Connect(function(e)
    if not e or not OT_statPin.jp then return end
    local jp=tonumber(OT_JumpBox.Text)
    if jp then
        pcall(function()
            local h=OT_statPin.hum()
            if h then h.UseJumpPower=true; h.JumpPower=jp end
        end)
        OT_statPin.jp=jp
        logT("JUMP -> "..jp.." (still ON, heartbeated)",true)
    end
end)
OT_GravBox.FocusLost:Connect(function(e)
    if not e or not OT_statPin.gv then return end
    local gv=tonumber(OT_GravBox.Text)
    if gv and gv>=0 then
        pcall(function() workspace.Gravity=gv end)
        OT_statPin.gv=gv
        logT("GRAVITY -> "..gv.." (still ON, heartbeated)",true)
    end
end)

-- ---------- SPECTATE + CAMERA RESET (watches the active TGT) ----------
-- Pure client-side camera work: sets workspace.CurrentCamera.CameraSubject
-- to the target's Humanoid. Never touches the game world, no physics,
-- no remotes - same thing the built-in Roblox camera does every frame.
local OT_specOn=false
local OT_specWho=nil
local OT_specAcc=0

local function OT_cam()
    -- CurrentCamera can be replaced on respawn: always resolve it live
    local ok,c=pcall(function() return workspace.CurrentCamera end)
    if ok and c then return c end
    return Cam
end

local function OT_resetCam(quiet)
    pcall(function()
        local c=OT_cam()
        local hum=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
        if c and hum then
            c.CameraSubject=hum
            c.CameraType=Enum.CameraType.Custom
        end
    end)
    OT_CamLbl.Text="CAM: YOU"
    if not quiet then logT("Camera reset - back to your character",true) end
end

-- pick a concrete player from the active TGT selection (never yourself)
local function OT_specResolve()
    local t=(S.tgt or "s"):lower()
    if t=="s"or t=="me" then return nil,"target is SELF - pick a player in the TGT menu" end
    local ok,list=pcall(Gt)
    if not ok or type(list)~="table" then return nil,"target not resolvable" end
    for _,p in ipairs(list) do
        if p~=LP and p.Character and p.Character:FindFirstChildOfClass("Humanoid") then return p end
    end
    for _,p in ipairs(list) do
        if p~=LP then return p end
    end
    return nil,(t=="none")and"target is NO ONE - pick a player in the TGT menu"or"target not in server"
end

local function OT_specAttach(pl)
    local ok=false
    pcall(function()
        local hum=pl.Character and pl.Character:FindFirstChildOfClass("Humanoid")
        if hum then
            local c=OT_cam()
            c.CameraSubject=hum
            c.CameraType=Enum.CameraType.Custom
            ok=true
        end
    end)
    return ok
end

local function OT_specMark(pl)
    if OT_specWho~=pl then
        OT_specWho=pl
        OT_CamLbl.Text="CAM: "..tostring(pl.Name or "?"):upper()
        logT("Spectating "..tostring(pl.Name),true)
    end
end

local function OT_specStop(quiet)
    OT_specOn=false
    OT_specWho=nil
    OT_resetCam(true)
    OT_SpecBtn.Text="SPECTATE: OFF"
    OT_SpecBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
    pcall(function() OC_markStopped("SPECTATE") end)
    if not quiet then logT("SPECTATE OFF - camera reset",true) end
end

-- spectator mode (INVIS) camera hooks - wired here where the camera helpers live
OT_specKill=function()
    if OT_specOn then OT_specStop(true) end -- take the camera from normal SPECTATE
end
OT_specWatch=function(pl)
    if not pl then return end
    pcall(function() -- a player is taking the camera: the flying FCAM part releases it
        if OT_fcam and OT_fcamSet then OT_fcamSet(false) end
    end)
    pcall(function() OT_specAttach(pl) end) -- attach now if their character exists
    OT_specMark(pl) -- label + lock; the heartbeat below retries the attach
end
OT_specHome=function()
    OT_specStop(true) -- quiet reset: camera back to your own character
end

-- any TGT change (submenu, presets, terminal `target`, tp picker) re-follows instantly
do
    local oSetTgt=setTgt
    setTgt=function(t,quiet)
        oSetTgt(t,quiet)
        pcall(function()
            if not OT_specOn then return end
            local p=OT_specResolve()
            if p and OT_specAttach(p) then
                OT_specMark(p)
            else
                OT_specStop(true)
                logT("SPECTATE stopped - target unavailable",true,Yl)
            end
        end)
    end
end

-- keep the lock alive through respawns / camera swaps (0.5s throttled pass)
OT_frameLoop(function()
    if ISO_DEAD then return end
    if not OT_specOn and not OT_specTarget then return end
    if tick()-(OT_specLast or 0)<0.5 then return end
    OT_specLast=tick()
    pcall(function()
        if OT_specTarget then -- spectator mode: keep the random target locked
            if OT_specPhase~="hold" then return end -- camera switches only AFTER the walk arrives
            local p=OT_specTarget
            if p.Parent and p.Character and p.Character:FindFirstChildOfClass("Humanoid") then
                if OT_specAttach(p) then OT_specMark(p) end
            else
                local nxt=OT_specPick(p) -- watched player left: hop to another random
                if nxt then
                    OT_specTarget=nxt
                    if OT_specWatch then OT_specWatch(nxt) end
                else
                    OT_specTarget=nil
                    OT_specStop(true)
                    logT("SPECTATOR: no players left to watch",true,Yl)
                end
            end
            return
        end
        local p=OT_specResolve()
        if not p then
            OT_specStop(true)
            logT("SPECTATE stopped - target gone",true,Yl)
            return
        end
        if OT_specAttach(p) then OT_specMark(p) end
    end)
end)

OT_SpecBtn.MouseButton1Click:Connect(function()
    if OT_fcam and OT_fcamSet then pcall(function() OT_fcamSet(false) end) end -- spectating takes the camera back
    if OT_specOn then OC_stop("SPECTATE","toggled off") return end
    local p,err=OT_specResolve()
    if not p then logT("SPECTATE: "..err,true,Yl) return end
    OC_run("SPECTATE",function()
        if not OT_specAttach(p) then error("target has no character yet") end
        OT_specOn=true
        OT_specWho=p
        OT_SpecBtn.Text="SPECTATE: ON"
        OT_SpecBtn.BackgroundColor3=Color3.fromRGB(0,100,0)
        OT_CamLbl.Text="CAM: "..tostring(p.Name or "?"):upper()
    end,{keepOpen=true,detail="watching "..tostring(p.Name).." (follows TGT changes)",
        stopFn=function()
            OT_specStop(true)
            OT_SpecBtn.Text="SPECTATE: OFF" OT_SpecBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
        end})
    logT("SPECTATE ON - watching "..tostring(p.Name).." (follows TGT changes)",true)
end)
OT_ResetCamBtn.MouseButton1Click:Connect(function()
    OC_run("RESET CAM",function()
        OT_specStop(true)
        OT_resetCam(false)
    end,{detail="camera back to your character"})
end)
OT_RespawnBtn.MouseButton1Click:Connect(function()
    OC_run("RESPAWN",function()
        if OT_invis then OT_specBusy=true end -- pause inf HP so the kill actually lands
        local ok=pcall(function() LP:LoadCharacter() end) -- instant respawn where the executor allows it
        if not ok then
            local chr=LP.Character
            local hum=chr and chr:FindFirstChildOfClass("Humanoid")
            if hum then pcall(function() hum.Health=0 end) end -- kill: the game respawns you
            pcall(function() if chr.BreakJoints then chr:BreakJoints() end end)
        end
        logT("RESPAWN - reloading your character"..(OT_invis and " (spectator re-walks to the spot)" or ""),true)
    end,{detail="reload your character at the spawn point"})
end)
OT_ChooseBtn.MouseButton1Click:Connect(function()
    OC_run("CHOOSE PLAYER TO SPECTATE",function()
        local pick=nil
        for _,pl in pairs(Pl:GetPlayers()) do
            if OT_selected[pl.Name] then pick=pl break end -- first ticked row wins
        end
        if not pick then error("no player ticked in the list - tick one, then CHOOSE") end
        if not OT_specChoose(pick) then error("could not choose that player - see log") end
    end,{detail="pin the spectator camera to a player ticked in the list"})
end)

-- ---------- FLY (FLY GUI V3 method, ported from the XNEO fly gui) ----------
-- Hover = BodyVelocity (maxForce 9e9) + BodyGyro locked to the camera with
-- the humanoid states disabled and walk animations frozen - exactly like the
-- GUI. Movement = the GUI's tpwalking trick: every heartbeat the whole
-- character is TranslateBy'd along Humanoid.MoveDirection (an xN multiplier
-- instead of N parallel loops), UP / DOWN hold buttons climb or sink 1 stud
-- per frame. OFF re-enables every state, unfreezes the animations, drops
-- PlatformStand and destroys the flight parts - nothing left behind.
local OT_fly=false
local OT_flyMult=1
-- OT_flyUD is declared above the taskbar so both taskbar and FLY controls share it.
local OT_flyBV=nil
local OT_flyBG=nil
local OT_flyParts=nil
local OT_flyStates={"Climbing","FallingDown","Flying","Freefall","GettingUp","Jumping",
    "Landed","Physics","PlatformStanding","Ragdoll","Running","RunningNoPhysics","Seated",
    "StrafingNoPhysics","Swimming"}
local function OT_flyRide(char)
    local hum=char and char:FindFirstChildOfClass("Humanoid")
    local torso=char and (char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso")
        or (hum and hum.RootPart))
    return hum,torso
end
local function OT_flyRig(char,hum,torso)
    pcall(function()
        local anim=char:FindFirstChild("Animate")
        if anim then anim.Disabled=true end -- freeze the walk anims (GUI trick)
    end)
    pcall(function()
        local tracks=hum.GetPlayingAnimationTracks and hum:GetPlayingAnimationTracks()
        for _,tr in pairs(tracks or {}) do pcall(function() tr:AdjustSpeed(0) end) end
    end)
    for _,st in ipairs(OT_flyStates) do
        pcall(function() hum:SetStateEnabled(Enum.HumanoidStateType[st],false) end)
    end
    pcall(function() hum:ChangeState(Enum.HumanoidStateType.Swimming) end)
    pcall(function() hum.PlatformStand=true end)
    OT_flyBV=Instance.new("BodyVelocity")
    OT_flyBV.Velocity=Vector3.new(0,0.1,0)
    OT_flyBV.MaxForce=Vector3.new(9e9,9e9,9e9)
    OT_flyBV.Parent=torso
    OT_flyBG=Instance.new("BodyGyro")
    OT_flyBG.P=9e4
    OT_flyBG.MaxTorque=Vector3.new(9e9,9e9,9e9)
    OT_flyBG.CFrame=torso.CFrame
    OT_flyBG.Parent=torso
    OT_flyParts={char=char,hum=hum,torso=torso}
end
function OT_flySet(on) -- global: the TERM 'legacy fly' / taskbar / FCAM drive this too
    if on==OT_fly then return end
    if on and OT_fcam and OT_fcamSet then pcall(function() OT_fcamSet(false) end) end -- one flyer at a time: the fcam part releases the camera
    local char=LP.Character
    local hum,torso=OT_flyRide(char)
    if on and (not char or not hum or not torso) then
        OT_fly=false
        S.Toggles["legacy fly"]=false
        logT("FLY: no character / torso to fly with",false)
        error("FLY: no character / torso to fly with")
    end
    OT_fly=on
    S.Toggles["legacy fly"]=OT_fly -- keep the TERM 'legacy fly' row in sync
    if on then
        OT_flyRig(char,hum,torso) -- hover rig up immediately, same as the GUI's click
    else
        OT_flyUD=0
        pcall(function() if OT_flyBV then OT_flyBV:Destroy() end end)
        pcall(function() if OT_flyBG then OT_flyBG:Destroy() end end)
        OT_flyBV=nil OT_flyBG=nil OT_flyParts=nil
        if hum then
            for _,st in ipairs(OT_flyStates) do
                pcall(function() hum:SetStateEnabled(Enum.HumanoidStateType[st],true) end)
            end
            pcall(function() hum:ChangeState(Enum.HumanoidStateType.RunningNoPhysics) end)
            pcall(function() hum.PlatformStand=false end)
        end
        pcall(function()
            local anim=char and char:FindFirstChild("Animate")
            if anim then anim.Disabled=false end
        end)
    end
    pcall(function() -- taskbar state line (spectator owns the taskbar while that mode is on)
        if not OT_invis then
            TaskInput.PlaceholderText=on and "FLY: ON" or "FLY: OFF"
            TaskInput.PlaceholderColor3=on and Color3.fromRGB(90,255,140) or Color3.fromRGB(60,60,80)
        end
    end)
    pcall(function() -- keep the TOOLS button + the taskbar FLY button in sync no matter who toggled
        OT_FlyBtn.Text="FLY: "..(on and "ON" or "OFF")
        OT_FlyBtn.BackgroundColor3=on and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
        TaskFlyBtn.Text="FLY: "..(on and "ON" or "OFF")
        TaskFlyBtn.TextColor3=on and Color3.fromRGB(90,255,140) or Color3.fromRGB(120,120,140)
    end)
    logT("FLY: "..(on and "ON - hover on, UP/DOWN climb, +/- walk-fly speed" or "OFF"),true)
end
OT_FlyUpBtn.MouseButton1Down:Connect(function() OT_flyUD=1 end)
OT_FlyUpBtn.MouseButton1Up:Connect(function() OT_flyUD=0 end)
OT_FlyUpBtn.MouseLeave:Connect(function() OT_flyUD=0 end)
OT_FlyDnBtn.MouseButton1Down:Connect(function() OT_flyUD=-1 end)
OT_FlyDnBtn.MouseButton1Up:Connect(function() OT_flyUD=0 end)
OT_FlyDnBtn.MouseLeave:Connect(function() OT_flyUD=0 end)
-- FCAM KEYBOARD VERTICAL CONTROLS
local FCAM_KeyUp = false
local FCAM_KeyDown = false

local function FCAM_UpdateVertical()
    if FCAM_KeyUp and not FCAM_KeyDown then
        OT_flyUD = 1
    elseif FCAM_KeyDown and not FCAM_KeyUp then
        OT_flyUD = -1
    else
        OT_flyUD = 0
    end
end

UIS.InputBegan:Connect(function(input, processed)
    if processed or UIS:GetFocusedTextBox() then return end

    if input.KeyCode == Enum.KeyCode.E then
        FCAM_KeyUp = true
        FCAM_UpdateVertical()
    elseif input.KeyCode == Enum.KeyCode.Q then
        FCAM_KeyDown = true
        FCAM_UpdateVertical()
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.E then
        FCAM_KeyUp = false
        FCAM_UpdateVertical()
    elseif input.KeyCode == Enum.KeyCode.Q then
        FCAM_KeyDown = false
        FCAM_UpdateVertical()
    end
end)

local function OT_flyMultShow()
    OT_FlyMultLbl.Text="x"..OT_flyMult
    pcall(function() if TaskFlyMultLbl then TaskFlyMultLbl.Text="x"..OT_flyMult end end) -- taskbar FLY group stays in sync
    logT("FLY walk-fly speed x"..OT_flyMult,true)
end
-- one shared changer: the TOOLS -/+ buttons and the taskbar FLY group step the
-- SAME walk-fly multiplier (x1..x10) through this bridge
function OT_flyMultStep(d)
    d=(d or 0)
    if d>0 then
        if OT_flyMult>=10 then logT("FLY walk-fly speed: max x10",true) return end
        OT_flyMult=OT_flyMult+1 OT_flyMultShow()
    elseif d<0 then
        if OT_flyMult<=1 then OT_FlyMultLbl.Text="x1" pcall(function() if TaskFlyMultLbl then TaskFlyMultLbl.Text="x1" end end) logT("FLY walk-fly speed: minimum x1",true) return end
        OT_flyMult=OT_flyMult-1 OT_flyMultShow()
    end
end
OT_FlyPlusBtn.MouseButton1Click:Connect(function() OT_flyMultStep(1) end)
OT_FlyMinusBtn.MouseButton1Click:Connect(function() OT_flyMultStep(-1) end)
function OT_flyToggle() -- one entry shared by the TOOLS button + the taskbar 'FLY: OFF/ON'
    if OT_fly then
        if not OC_stop("FLY") and OT_flySet then pcall(function() OT_flySet(false) end) end
    else
        OC_run("FLY",function()
            OT_flySet(true)
            if not OT_fly then error("could not start fly - no character") end
        end,{keepOpen=true,detail="FLY GUI V3 method: hover rig + walk-fly translation, UP/DOWN climb",
            stopFn=function()
                OT_flySet(false)
                pcall(function() OT_FlyBtn.Text="FLY: OFF" OT_FlyBtn.BackgroundColor3=Color3.fromRGB(40,40,40) end)
            end})
    end
    pcall(function()
        OT_FlyBtn.Text="FLY: "..(OT_fly and "ON" or "OFF")
        OT_FlyBtn.BackgroundColor3=OT_fly and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    end)
end
OT_FlyBtn.MouseButton1Click:Connect(function() OT_flyToggle() end)

-- ---------- FCAM: the TOOLS fly, but a PART flies and the camera rides it ----------
-- A red 90%-transparent part is spawned and flown with the EXACT same movement
-- as the player fly (Humanoid.MoveDirection walk-fly translation + UP/DOWN
-- climb, same xN multiplier, same 1 stud per frame). It does NOT hover: no
-- BodyVelocity / BodyGyro on it - the part is anchored, so it never drifts or
-- falls and only ever moves when the fly movement moves it. The camera's
-- CameraSubject is locked onto the part, so the view rides it while the body
-- stays put (hover rig on the body only). If the camera was spectating a
-- player, the part spawns exactly where the camera was left and follows NO ONE
-- anymore. SPECTATOR MODE triggers it at your original spot. FCAM > ORIGINAL /
-- FCAM > INVIS SPOT fly the part to those places, TELEPORT WHERE FCAM IS puts
-- your body there and locks the camera back to your character.
OT_fcam=false -- global: OT_flySet / the SPECTATOR block read it too
OT_fcamPart=nil
OT_fcamOrigin=nil -- CFrame of your original spot (fcam start, or the spectator home)
OT_fcamClickTP=false
local OT_fcamBodyBV=nil -- hover rig on the body (only when FCAM rigs it)
local OT_fcamBodyBG=nil
local OT_fcamBodyRig=false
local OT_fcamBodyChar=nil
local function OT_fcamPlace(pos) -- park the flying part somewhere (CFrame + Position in sync)
    if not OT_fcamPart then return end
    pcall(function()
        OT_fcamPart.CFrame=CFrame.new(pos.X,pos.Y,pos.Z)
        OT_fcamPart.Position=Vector3.new(pos.X,pos.Y,pos.Z)
    end)
end
local function OT_fcamRigBody(char,hum,torso) -- body hovers while the part flies (fcam-owned copy of the fly rig)
    OT_fcamBodyRig=true
    OT_fcamBodyChar=char
    pcall(function()
        local anim=char:FindFirstChild("Animate")
        if anim then anim.Disabled=true end
    end)
    pcall(function()
        local tracks=hum.GetPlayingAnimationTracks and hum:GetPlayingAnimationTracks()
        for _,tr in pairs(tracks or {}) do pcall(function() tr:AdjustSpeed(0) end) end
    end)
    for _,st in ipairs(OT_flyStates) do
        pcall(function() hum:SetStateEnabled(Enum.HumanoidStateType[st],false) end)
    end
    pcall(function() hum:ChangeState(Enum.HumanoidStateType.Swimming) end)
    pcall(function() hum.PlatformStand=true end)
    OT_fcamBodyBV=Instance.new("BodyVelocity")
    OT_fcamBodyBV.Velocity=Vector3.new(0,0.1,0)
    OT_fcamBodyBV.MaxForce=Vector3.new(9e9,9e9,9e9)
    OT_fcamBodyBV.Parent=torso
    OT_fcamBodyBG=Instance.new("BodyGyro")
    OT_fcamBodyBG.P=9e4
    OT_fcamBodyBG.MaxTorque=Vector3.new(9e9,9e9,9e9)
    OT_fcamBodyBG.CFrame=torso.CFrame
    OT_fcamBodyBG.Parent=torso
end
local function OT_fcamUnrigBody() -- undo exactly what OT_fcamRigBody did (nothing left behind)
    if not OT_fcamBodyRig then return end
    OT_fcamBodyRig=false
    local char=LP.Character
    local hum=char and char:FindFirstChildOfClass("Humanoid")
    pcall(function() if OT_fcamBodyBV then OT_fcamBodyBV:Destroy() end end)
    pcall(function() if OT_fcamBodyBG then OT_fcamBodyBG:Destroy() end end)
    OT_fcamBodyBV=nil OT_fcamBodyBG=nil OT_fcamBodyChar=nil
    if hum then
        for _,st in ipairs(OT_flyStates) do
            pcall(function() hum:SetStateEnabled(Enum.HumanoidStateType[st],true) end)
        end
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.RunningNoPhysics) end)
        pcall(function() hum.PlatformStand=false end)
    end
    pcall(function()
        local anim=char and char:FindFirstChild("Animate")
        if anim then anim.Disabled=false end
    end)
end
local OT_ctrlMod=nil -- PlayerModule controls: raw WASD that works even when the humanoid ignores input
local function OT_ctrlVec() -- camera-relative WASD -> world walk direction (what MoveDirection means)
    local out=Vector3.new()
    pcall(function()
        if not OT_ctrlMod then
            local pm=require(LP:WaitForChild("PlayerScripts"):WaitForChild("PlayerModule"))
            OT_ctrlMod=pm:GetControls()
        end
        if OT_ctrlMod and OT_ctrlMod.GetMoveVector then
            local v=OT_ctrlMod:GetMoveVector()
            if v and v.Magnitude>0 then
                local cam=OT_cam()
                if cam and cam.CFrame then
                    local w=cam.CFrame:VectorToWorldSpace(v)
                    w=Vector3.new(w.X,0,w.Z) -- walk input is horizontal, same as MoveDirection
                    if w.Magnitude>0 then out=w.Unit end
                end
            end
        end
    end)
    return out
end
local function OT_fcamInput() -- the movement vector for the flying part: Humanoid.MoveDirection
    -- like the player fly - but during SPECTATOR MODE the heartbeat MoveTo pin owns
    -- MoveDirection (it reads ~0 while the body is parked), so fall back to the raw
    -- control-module WASD or the part would only rotate, never fly
    local char=LP.Character
    local hum=char and char:FindFirstChildOfClass("Humanoid")
    if hum and hum.MoveDirection.Magnitude>0 then return hum.MoveDirection end
    return OT_ctrlVec()
end
function OT_fcamSet(on,atPos,force) -- global: SPECTATOR MODE + TOOLS + taskbar all drive this
    if on==OT_fcam then
        if on and force and atPos and OT_fcamPart then -- spectator re-trigger: fly home to the original spot
            OT_fcamOrigin=CFrame.new(atPos.X,atPos.Y,atPos.Z)
            OT_fcamPlace(atPos)
            OT_fcamUnrigBody() -- the spectator walk owns the body now
        end
        return
    end
    local cam=OT_cam()
    if on then
        if OT_fly then -- FCAM replaces the body fly: same movement, different flyer
            local stopped=false
            pcall(function() stopped=(OC_stop("FLY")==true) end)
            if OT_fly and OT_flySet then pcall(function() OT_flySet(false) end) end
        end
        local char=LP.Character
        local hr=char and char:FindFirstChild("HumanoidRootPart")
        if not char or not hr or not cam then
            logT("FCAM: no character / camera to fly with",false)
            error("FCAM: no character / camera to fly with")
        end
        -- where the part starts: the original spot when SPECTATOR MODE triggers
        -- it, otherwise exactly where the camera was left (spectating included)
        local startPos=atPos or (cam.CFrame and cam.CFrame.Position or hr.Position)
        OT_fcamOrigin=atPos and CFrame.new(atPos.X,atPos.Y,atPos.Z) or hr.CFrame
        OT_fcam=true
        local part=Instance.new("Part")
        part.Name="OT_fcamPart"
        part.Size=Vector3.new(2,2,2)
        part.Color=Color3.fromRGB(255,0,0)
        part.Material=Enum.Material.Neon
        part.Transparency=0.9 -- 90% transparent: a faint red ghost camera
        part.CanCollide=false
        part.Anchored=true -- no hover rig, no drift: parked until the fly movement moves it
        part.CanQuery=false
        part.CanTouch=false
        part.CFrame=CFrame.new(startPos.X,startPos.Y,startPos.Z)
        pcall(function() part.Position=Vector3.new(startPos.X,startPos.Y,startPos.Z) end)
        part.Parent=workspace
        OT_fcamPart=part -- no rig on the part: anchored, it moves exactly like
        -- the player fly does (MoveDirection xN + UP/DOWN), never on its own
        -- release any spectate lock first: the camera belongs to the part now
        if OT_specOn and OT_specStop then pcall(function() OT_specStop(true) end) end
        OT_specTarget=nil -- and no spectator random-pick lock either
        pcall(function() -- camera rides the part - not following anyone
            cam.CameraSubject=part
            cam.CameraType=Enum.CameraType.Custom
        end)
        pcall(function() if OT_CamLbl then OT_CamLbl.Text="CAM: FCAM" end end)
        if not OT_invis then -- body hovers (spectator holds the body itself, no rig)
            local hum,torso=OT_flyRide(char)
            if hum and torso then OT_fcamRigBody(char,hum,torso) end
        end
        if not (OC_R and OC_R["FCAM"] and OC_R["FCAM"].status=="RUNNING") then
            OC_run("FCAM",function() end,{keepOpen=true,
                detail="FCAM: a red 90%-transparent part flies, the camera rides it, fly movement moves it",
                stopFn=function() OT_fcamSet(false) end})
        end
        pcall(function()
            OT_FcamBtn.Text="FCAM: ON" OT_FcamBtn.BackgroundColor3=Color3.fromRGB(0,100,0)
            TaskFcamBtn.Text="FCAM: ON" TaskFcamBtn.TextColor3=Color3.fromRGB(90,255,140)
        end)
        logT("FCAM: ON - red part flying (no hover, moves exactly like the fly), camera on it"..(OT_invis and "" or " (body held in place)"),true)
    else
        OT_fcam=false
        pcall(function() if OT_fcamPart then OT_fcamPart:Destroy() end end)
        OT_fcamPart=nil
        OT_fcamUnrigBody()
        pcall(function() -- camera locks back to your character
            local hum=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
            if cam and hum then
                cam.CameraSubject=hum
                cam.CameraType=Enum.CameraType.Custom
            end
        end)
        pcall(function() if OT_CamLbl then OT_CamLbl.Text="CAM: YOU" end end)
        pcall(function() OC_markStopped("FCAM","toggled off") end)
        pcall(function()
            OT_FcamBtn.Text="FCAM: OFF" OT_FcamBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
            TaskFcamBtn.Text="FCAM: OFF" TaskFcamBtn.TextColor3=Color3.fromRGB(120,120,140)
        end)
        logT("FCAM: OFF - camera locked back to your character",true)
    end
end
function OT_fcamToggle() -- one entry shared by the TOOLS button + the taskbar 'FCAM: OFF/ON'
    if OT_fcam then
        if not OC_stop("FCAM") and OT_fcamSet then pcall(function() OT_fcamSet(false) end) end
    else
        OC_run("FCAM",function()
            OT_fcamSet(true)
            if not OT_fcam then error("could not start FCAM - no character / camera") end
        end,{keepOpen=true,detail="FCAM: red 90%-transparent part flies, camera rides it, fly movement moves it",
            stopFn=function() OT_fcamSet(false) end})
    end
    pcall(function()
        OT_FcamBtn.Text="FCAM: "..(OT_fcam and "ON" or "OFF")
        OT_FcamBtn.BackgroundColor3=OT_fcam and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    end)
end
function OT_fcamGotoHome() -- FCAM > ORIGINAL: fly the part back to your original spot
    if not OT_fcam or not OT_fcamPart then
        logT("FCAM > ORIGINAL: FCAM is OFF - flip FCAM on first",false)
        return false
    end
    -- While SPECTATOR is active, use the exact character position captured
    -- immediately before spectator mode began, not a later FCAM origin value.
    local original=(OT_invis and OT_specSaved) or OT_fcamOrigin
    if not original then
        logT("FCAM > ORIGINAL: no original spot saved yet",false)
        return false
    end
    OT_fcamOrigin=original
    OT_fcamPlace(original.Position)
    logT("FCAM > ORIGINAL - camera returned to the position from before SPECTATOR MODE",true)
    return true
end
function OT_fcamGotoSpec() -- FCAM > INVIS SPOT: fly the part to the invisible 1M,1M,1M spot
    if not OT_fcam or not OT_fcamPart then
        logT("FCAM > INVIS SPOT: FCAM is OFF - flip FCAM on first",false)
        return false
    end
    OT_fcamPlace(OT_specPos)
    logT("FCAM > INVIS SPOT - camera at the invisible 1M,1M,1M spot",true)
    return true
end
function OT_fcamTpMe() -- TELEPORT WHERE FCAM IS: body to the part, camera back to you
    if not OT_fcam or not OT_fcamPart then
        logT("TELEPORT WHERE FCAM IS: FCAM is OFF - nothing to teleport to",false)
        return false
    end
    local char=LP.Character
    local hr=char and char:FindFirstChild("HumanoidRootPart")
    if not char or not hr then
        logT("TELEPORT WHERE FCAM IS: no character",false)
        return false
    end
    local p=OT_fcamPart.Position
    if OT_invis then -- leave spectator, but land on the fcam spot instead of the old home
        OT_invis=false
        OT_specPhase="idle"
        OT_specChar=nil
        OT_specBusy=false
        OT_specRestore() -- original transparency / collisions back (no trace)
        local hum=char:FindFirstChildOfClass("Humanoid")
        if hum and OT_specSavedHP then
            pcall(function() hum.MaxHealth=OT_specSavedHP.m hum.Health=OT_specSavedHP.h end) -- original health back
        end
        OT_specSavedHP=nil
        if hum then OT_updateSpeed() end -- walk speed back to normal (boost-aware)
        OT_specTarget=nil
        if OT_taskRestore then OT_taskRestore() end -- taskbar back to normal
        pcall(function() OC_markStopped("SPECTATOR","TELEPORT WHERE FCAM IS - landed on the fcam spot") end)
        pcall(function()
            OT_SpecModeBtn.Text="SPECTATOR: OFF" OT_SpecModeBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
        end)
        logT("SPECTATOR MODE OFF - you landed where the FCAM was, nothing left behind",true)
    end
    pcall(function()
        hr.AssemblyLinearVelocity=Vector3.new(0,0,0)
        hr.CFrame=CFrame.new(p.X,p.Y+3,p.Z) -- land just above the part
        hr.Position=Vector3.new(p.X,p.Y+3,p.Z)
    end)
    pcall(function() char:PivotTo(CFrame.new(p.X,p.Y+3,p.Z)) end)
    OT_fcamSet(false) -- destroys the part + camera locks back to your character
    logT("TELEPORT WHERE FCAM IS - body at the fcam spot, camera locked back to you",true)
    return true
end
OT_FcamBtn.MouseButton1Click:Connect(function() OT_fcamToggle() end)
OT_FcamOrigBtn.MouseButton1Click:Connect(function()
    OC_run("FCAM > ORIGINAL",function()
        if not OT_fcamGotoHome() then error("FCAM is OFF - flip FCAM on first") end
    end,{detail="fly the FCAM part back to your original spot"})
end)
OT_FcamInvisBtn.MouseButton1Click:Connect(function()
    OC_run("FCAM > INVIS SPOT",function()
        if not OT_fcamGotoSpec() then error("FCAM is OFF - flip FCAM on first") end
    end,{detail="fly the FCAM part to the invisible 1M,1M,1M spot"})
end)
OT_FcamTpBtn.MouseButton1Click:Connect(function()
    OC_run("TELEPORT WHERE FCAM IS",function()
        if not OT_fcamTpMe() then error("FCAM is OFF - nothing to teleport to") end
    end,{detail="teleport your body to the FCAM part and lock the camera back to you"})
end)
OT_FcamClickBtn.MouseButton1Click:Connect(function()
    OT_fcamClickTP=not OT_fcamClickTP
    OT_FcamClickBtn.Text="FCAM CLICK TP: "..(OT_fcamClickTP and "ON" or "OFF")
    OT_FcamClickBtn.BackgroundColor3=OT_fcamClickTP and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    logT("FCAM CLICK TP "..(OT_fcamClickTP and "ON - click the world to teleport your body there" or "OFF"),true)
end)

-- ---------- BACKGROUND LOOPS (self-driven frame loops - no Heartbeat) ----------
OT_frameLoop(function()
    if ISO_DEAD then return end
    local char=LP.Character
    if char and OT_fcam then
        -- the fly movement drives the PART: while the spectator walk owns
        -- MoveDirection the camera part stays parked at the original spot
        if not OT_invis then
            local hum,torso=OT_flyRide(char)
            if hum and torso then
                if not OT_fcamBodyBV or OT_fcamBodyBV.Parent==nil or OT_fcamBodyChar~=char then
                    pcall(function() if OT_fcamBodyBV then OT_fcamBodyBV:Destroy() end end)
                    pcall(function() if OT_fcamBodyBG then OT_fcamBodyBG:Destroy() end end)
                    OT_fcamRigBody(char,hum,torso) -- respawned / rig lost: rebuild on the new body
                end
            end
        end
        if OT_fcamPart and OT_fcamPart.Parent then
            local hum=char:FindFirstChildOfClass("Humanoid")
            -- FCAM remains independently controllable throughout SPECTATOR's
            -- initial walk and hold phases; the body-positioning loop must not
            -- gate camera-part movement while it is moving to the hidden spot.
            if hum then
                local mv=OT_fcamInput()*OT_flyMult -- MoveDirection, or raw WASD while spectator controls the body
                if mv.Magnitude>0 then
                    pcall(function()
                        OT_fcamPart.CFrame=OT_fcamPart.CFrame+mv
                        OT_fcamPart.Position=OT_fcamPart.Position+mv
                    end)
                end
            end
            if OT_flyUD~=0 then -- UP / DOWN hold climbs / sinks the camera part
                pcall(function()
                    OT_fcamPart.CFrame=OT_fcamPart.CFrame+Vector3.new(0,OT_flyUD,0)
                    OT_fcamPart.Position=OT_fcamPart.Position+Vector3.new(0,OT_flyUD,0)
                end)
            end
            pcall(function() if Cam.CameraSubject~=OT_fcamPart then Cam.CameraSubject=OT_fcamPart end end)
        else
            pcall(function() OT_fcamSet(false) end) -- the game destroyed the part: end cleanly
        end
    end
    if char and OT_invis then
        if char~=OT_specChar then -- respawned: ride the new body, re-walk to the spot
            OT_specChar=char
            OT_specPhase="walk" -- the heartbeat walk makes you there again
            OT_specBusy=false -- fresh body: inf HP resumes
            OT_specBackup={} -- new parts, fresh snapshot (no trace on the old one)
            local h=char:FindFirstChildOfClass("Humanoid")
            if h then h.WalkSpeed=OT_specSpeed end -- 1B speed again for the re-walk
        end
        OT_specHide(char) -- stays fully invisible (respawn-proof), snapshots new parts too
        local hum=char:FindFirstChildOfClass("Humanoid")
        if hum and not OT_specBusy then
            pcall(function() hum.MaxHealth=math.huge hum.Health=math.huge end) -- inf HP (respawn-proof)
        end
        OT_specDrive(char) -- walk @ 1B speed, then hold the 1M spot every frame
    end
    if char and OT_noclip then
        for _,v in pairs(char:GetDescendants()) do
            if v:IsA("BasePart") then
                pcall(function() v.CanCollide=false end)
            end
        end
    end
    if char and OT_fly then
        local hum,torso=OT_flyRide(char)
        if hum and torso then
            if not OT_flyParts or OT_flyParts.char~=char or not OT_flyBV or OT_flyBV.Parent==nil then
                pcall(function() if OT_flyBV then OT_flyBV:Destroy() end end)
                pcall(function() if OT_flyBG then OT_flyBG:Destroy() end end)
                OT_flyRig(char,hum,torso) -- respawned / rig lost: rebuild on the new body
            end
            if hum.MoveDirection.Magnitude>0 then -- the GUI tpwalking pass, xN
                -- TOOLS SPEED also drives the fly speed: the walk-fly step
                -- scales with the armed SPEED pin (xN stays relative).
                -- SPEED OFF = normal 16 base, so the step is xN exactly.
                pcall(function() char:TranslateBy(hum.MoveDirection*OT_flyMult*((OT_statPin.sp or 16)/16)) end)
            end
            if OT_flyUD~=0 then -- UP / DOWN hold: 1 stud per frame
                local rt=char:FindFirstChild("HumanoidRootPart") or torso
                pcall(function()
                    local p=rt.Position
                    local np=Vector3.new(p.X,p.Y+OT_flyUD,p.Z)
                    rt.Position=np
                    rt.CFrame=CFrame.new(np.X,np.Y,np.Z)
                end)
            end
            pcall(function() OT_flyBG.CFrame=Cam.CFrame*CFrame.Angles(0,0,0) end) -- body faces the camera
            pcall(function() OT_flyBV.Velocity=Vector3.new(0,0,0) end) -- hover
        end
    end
    -- heartbeated TOOLS stats: every frame re-apply the armed speed / jump /
    -- gravity so respawns, game scripts and anti-cheats cannot quietly take
    -- them back. Stand-downs: SPECTATOR MODE owns WalkSpeed while the body
    -- walks to the 1M spot (1 BILLION), and the Sawnick toggle owns it at 500
    -- - both get the speed pin back once they hand it over. BOOST keeps
    -- priority through OT_updateSpeed (boost-aware 32).
    if not OT_invis and (OT_statPin.sp or OT_statPin.jp or OT_statPin.gv) then
        if OT_statPin.sp and not S.Toggles["Sawnick"] then OT_updateSpeed() end
        if OT_statPin.jp then
            pcall(function()
                local h=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
                if h then h.UseJumpPower=true; h.JumpPower=OT_statPin.jp end
            end)
        end
        if OT_statPin.gv then
            pcall(function() workspace.Gravity=OT_statPin.gv end)
        end
    end
end)

Pl.PlayerAdded:Connect(function(player)
    player.CharacterRemoving:Connect(function(oldChar) OT_removeForCharacter(oldChar,player) end)
    player.CharacterAdded:Connect(function(char)
        task.wait(1.2)
        if OT_espEnabled then OT_createForPlayer(player) end
    end)
    task.wait(1)
    if OT_espEnabled then OT_createForPlayer(player) end
    OT_refreshList()
end)
Pl.PlayerRemoving:Connect(function(player)
    OT_removeForCharacter(player.Character,player)
    if OT_tracers[player] then pcall(function() OT_tracers[player]:Remove() end) OT_tracers[player]=nil end
    OT_distCache[player]=nil
    if OT_selected[player.Name] then OT_selected[player.Name]=nil end
    OT_refreshList()
end)
for _,player in ipairs(Pl:GetPlayers()) do
    if player~=LP then
        player.CharacterRemoving:Connect(function(oldChar) OT_removeForCharacter(oldChar,player) end)
        player.CharacterAdded:Connect(function(char)
            task.wait(1.2)
            if OT_espEnabled then OT_createForPlayer(player) end
        end)
    end
end
LP.CharacterAdded:Connect(function()
    task.wait(2)
    if OT_espEnabled then OT_disableESP(); OT_enableESP() end
    OT_updateSpeed()
end)

OT_refreshList()
end
-- ═════════════════════════════ END ORGIN TOOLS PANEL ═════════════════════════════

-- ═══════════════════════════════════════════════════════════
-- COMMAND MANAGER (5th TAB) — every command runs in its own
-- isolation layer: pcall-walled, self-logging, independently
-- stoppable from the manager panel OR by clicking its line in
-- the terminal. Failures never take the suite down: the command
-- is marked FAILED (with the error captured), everything else
-- keeps running. Successes and failures write their full detail
-- into the Roblox log (F9 developer console) via print/warn.
-- ═══════════════════════════════════════════════════════════
do
OC_R={}      -- command name -> latest entry (task-manager view)
OC_Hist={}   -- chronological history (capped)
OC_ACTIONS={["tp"]=true,["tank"]=true,["nuke"]=true,["fling"]=true,
    ["plasma"]=true,
    ["invisible"]=true,["admin"]=true,["infyield"]=true,["dex"]=true,["spy"]=true,
    ["master"]=true,["search"]=true,
    ["1.1.0"]=true,["1.1.1"]=true,["1.1.2"]=true,["1.2.0.0.0"]=true,["1.2.0.3.5"]=true,
    ["1.3.0.0"]=true,["1.3.0.1"]=true,["1.4.0-l"]=true,["1.4.0-r"]=true,["1.4.0-x"]=true,
    ["1.5.0-r"]=true,["2.6.0.0"]=true,["2.6.0.1.0"]=true,["2.6.0.1.1"]=true,["2.6.0.1.1b"]=true,
    ["2h-srh-beta"]=true,["2h-indigo-old"]=true,["2hb-devtest"]=true,["2hb-omega"]=true,
    ["mainupdate"]=true,["ultimatum2"]=true,["auto-update"]=true,
    ["list-fling"]=true,["list-tools"]=true,["list-esp"]=true,["list-inv"]=true,["safeinv"]=true}
OC_dirty=true
OC_lastScan=0

local function OC_clampHist() while #OC_Hist>40 do table.remove(OC_Hist,1) end end
local function OC_fmt(n) return string.format("%.2f",n or 0) end

-- ---------- registry core ----------
function OC_begin(name,detail)
    local e={name=name,status="RUNNING",started=tick(),ended=nil,dur=nil,err=nil,
        detail=detail or "",log={},stopFn=nil}
    e.lg=function(t) e.log[#e.log+1]=tostring(t) if #e.log>40 then table.remove(e.log,1) end end
    e.lg("start"..((detail~="")and(" - "..detail)or""))
    OC_R[name]=e
    OC_Hist[#OC_Hist+1]=e OC_clampHist()
    OC_dirty=true
    return e
end

function OC_note(who,line)
    local e=(type(who)=="table")and who or OC_R[who]
    if e and e.lg then e.lg(line) OC_dirty=true end
end

-- ---------- F9 mirror: full detail into the Roblox developer console ----------
function OC_f9(e,verdict)
    pcall(function()
        local t={"[OMEGA] CMD '"..e.name.."' "..verdict}
        for _,ln in ipairs(e.log) do t[#t+1]="[OMEGA]   "..ln end
        local msg=table.concat(t,"\n")
        if e.status=="FAILED" then warn(msg) else print(msg) end
    end)
end

-- ---------- clickable terminal lines ----------
function OC_line(e,text,color)
    pcall(function()
        if not To then return end
        lC=lC+1
        local l=Q("TextButton",To,{Size=UDim2.new(1,0,0,18),BackgroundTransparency=1,
            Font=Enum.Font.SourceSans,TextSize=13,TextXAlignment="Left",LayoutOrder=lC,ZIndex=1,
            Text="  "..text,TextColor3=color or Color3.fromRGB(150,150,170),
            AutoButtonColor=false,BorderSizePixel=0})
        l.MouseButton1Click:Connect(function()
            if e.status=="RUNNING" then OC_stop(e,"clicked in terminal")
            else OC_openDetail(e) end
        end)
        UI.Lines[#UI.Lines+1]=l
        if #UI.Lines>200 then table.remove(UI.Lines,1):Destroy() end
        pcall(function() To.CanvasPosition=Vector2.new(0,99999) end)
    end)
end

function OC_end(e,ok,errMsg)
    if e==nil or e.status~="RUNNING" then return end
    e.ended=tick() e.dur=e.ended-(e.started or e.ended)
    if ok then
        e.status="DONE"
        e.lg("done in "..OC_fmt(e.dur).."s")
        OC_line(e,"DONE: "..e.name.." ("..OC_fmt(e.dur).."s) - click for detail",
            Color3.fromRGB(80,200,120))
        OC_f9(e,"DONE in "..OC_fmt(e.dur).."s")
    else
        e.status="FAILED"
        e.err=tostring(errMsg or "unknown error")
        e.lg("FAILED: "..e.err)
        pcall(function() if debug and debug.traceback then e.lg(debug.traceback("",2)) end end)
        OC_line(e,"FAILED: "..e.name.." ("..OC_fmt(e.dur).."s) - click for detail (full trace in F9)",Rd)
        OC_f9(e,"FAILED in "..OC_fmt(e.dur).."s | error: "..e.err)
    end
    OC_dirty=true
end

function OC_setStop(e,fn) if e then e.stopFn=fn OC_dirty=true end end

-- user stop: manager STOP button, terminal line click, `stop <name>`
function OC_stop(who,reason)
    local e=who
    if type(who)=="string" then
        e=OC_R[who]
        if not e then for n,cand in pairs(OC_R) do if n:lower()==who:lower() then e=cand break end end end
    end
    if not e or e.status~="RUNNING" then
        if type(who)=="string" then logT("CMD not running: "..who,false) end
        return false
    end
    e.lg("stopped by user"..(reason and (" - "..reason) or ""))
    e.status="STOPPING"  -- inner self-stop hooks must not double-mark
    local ok,err=pcall(function() if e.stopFn then e.stopFn() end end)
    e.ended=tick() e.dur=e.ended-(e.started or e.ended)
    if ok then
        e.status="STOPPED"
        OC_line(e,"STOPPED: "..e.name.." ("..OC_fmt(e.dur).."s) - click for detail",Yl)
        OC_f9(e,"STOPPED by user after "..OC_fmt(e.dur).."s")
    else
        e.status="FAILED" e.err=tostring(err)
        e.lg("stop function error: "..e.err)
        OC_line(e,"STOP FAILED: "..e.name.." - click for detail",Rd)
        OC_f9(e,"FAILED during stop | error: "..e.err)
    end
    OC_dirty=true
    return true
end

-- feature self-stop (spectate target gone, fling finished, ...)
function OC_markStopped(name,reason)
    local e=OC_R[name]
    if e and e.status=="RUNNING" then
        e.lg("auto-stopped"..(reason and (" - "..reason) or ""))
        e.ended=tick() e.dur=e.ended-(e.started or e.ended)
        e.status="STOPPED"
        OC_line(e,"STOPPED: "..e.name.." ("..OC_fmt(e.dur).."s) - "
            ..(reason or "auto-stopped").." - click for detail",Yl)
        OC_f9(e,"STOPPED after "..OC_fmt(e.dur).."s"..(reason and (" | "..reason) or ""))
        OC_dirty=true
    end
end

function OC_stopAll()
    local n=0
    for _,e in pairs(OC_R) do
        if e.status=="RUNNING" then if OC_stop(e) then n=n+1 end end
    end
    if n>0 then logT("COMMAND MANAGER: stopped "..n.." running command(s)",true) end
    return n
end

function OC_runningCount()
    local n=0
    for _,e in pairs(OC_R) do if e.status=="RUNNING" then n=n+1 end end
    return n
end

-- ---------- isolation wrappers ----------
-- one-shot: begin -> pcall(fn) -> end. Returns ok, err.
function OC_run(name,fn,opts)
    opts=opts or {}
    local e=OC_begin(name,opts.detail or "")
    local ok,err=pcall(fn)
    if ok and opts.keepOpen then
        OC_setStop(e,opts.stopFn)
        e.lg("persistent command - runs until stopped")
        OC_line(e,"RUNNING: "..e.name.." - click to stop",Color3.fromRGB(90,255,140))
        OC_dirty=true
        return true,nil
    end
    if ok then e.lg(opts.doneNote or "finished") end
    OC_end(e,ok,err)
    return ok,err
end

-- base toggle: caller already flipped S.Toggles[cmdName]; this isolates the
-- callback, rolls the flip back on failure and registers the stop switch.
function OC_runToggle(cmdName,cb)
    local prev=S.Toggles[cmdName]
    local e=OC_begin(cmdName,prev and "OFF" or "ON")
    local ok,err=pcall(cb)
    if not ok then
        S.Toggles[cmdName]=not prev  -- a failed command never half-applies
        OC_end(e,false,err)
        return false,err
    end
    if OC_ACTIONS[tostring(cmdName):lower()] or not S.Toggles[cmdName] then
        e.lg("finished (no persistent state)")
        OC_end(e,true)
        return true,nil
    end
    OC_setStop(e,function()
        S.Toggles[cmdName]=false
        pcall(cb)
        pcall(function()
            ISO21_eachReal("OTE_"..cmdName,function(b)
                b.BackgroundColor3=Color3.new(0,0,0)
                b.BackgroundTransparency=0.35
                b.TextColor3=Color3.fromRGB(120,120,140)
            end)
        end)
    end)
    e.lg("persistent command - runs until stopped")
    OC_line(e,"RUNNING: "..e.name.." - click to stop",Color3.fromRGB(90,255,140))
    OC_dirty=true
    return true,nil
end

-- ---------- DETAIL POPUP (what happened, in full) ----------
OCPop=Q("Frame",M,{Size=UDim2.new(0,262,0,208),Position=UDim2.new(0.5,0,0.5,0),
    AnchorPoint=Vector2.new(0.5,0.5),BackgroundColor3=Color3.new(0,0,0),
    BackgroundTransparency=0.15,BorderSizePixel=0,Visible=false,ZIndex=650})
Q("UIStroke",OCPop,{Color=Color3.new(0,0,0),Thickness=1,Transparency=0.5})
local ocPopStroke=Q("UIStroke",OCPop,{Color=Rd,Thickness=1,Transparency=0.3})
UI.Strokes[#UI.Strokes+1]=ocPopStroke
OCPopT=Q("TextLabel",OCPop,{Size=UDim2.new(1,-16,0,16),Position=UDim2.new(0,8,0,5),
    BackgroundTransparency=1,Text="DETAIL",TextColor3=Rd,Font=Enum.Font.SourceSansBold,
    TextSize=12,TextXAlignment="Left",TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=651})
UI.Acc[#UI.Acc+1]=OCPopT
OCStat=Q("TextLabel",OCPop,{Size=UDim2.new(1,-16,0,14),Position=UDim2.new(0,8,0,22),
    BackgroundTransparency=1,Text="STATUS:",TextColor3=Cy,Font=Enum.Font.SourceSans,
    TextSize=10,TextXAlignment="Left",TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=651})
OCErr=Q("TextLabel",OCPop,{Size=UDim2.new(1,-16,0,30),Position=UDim2.new(0,8,0,38),
    BackgroundTransparency=1,Text="",TextColor3=Rd,Font=Enum.Font.SourceSans,TextSize=10,
    TextXAlignment="Left",TextWrapped=true,ZIndex=651})
OCLogScroll=Q("ScrollingFrame",OCPop,{Size=UDim2.new(1,-10,1,-104),Position=UDim2.new(0,5,0,70),
    BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=3,
    ScrollBarImageColor3=DRd,CanvasSize=UDim2.new(0,0,0,0),ZIndex=651})
local OCTimeBtn=Q("TextButton",OCPop,{Size=UDim2.new(0,74,0,22),Position=UDim2.new(0,8,1,-28),
    BackgroundColor3=Color3.fromRGB(40,40,40),Text="CLOSE",TextColor3=Color3.new(1,1,1),
    Font=Enum.Font.SourceSans,TextSize=10,BorderSizePixel=0,AutoButtonColor=false,ZIndex=651})
OCTermBtn=Q("TextButton",OCPop,{Size=UDim2.new(0,96,0,22),Position=UDim2.new(1,-104,1,-28),
    BackgroundColor3=Color3.fromRGB(150,30,30),Text="TERMINATE",TextColor3=Color3.new(1,1,1),
    Font=Enum.Font.SourceSans,TextSize=10,BorderSizePixel=0,AutoButtonColor=false,ZIndex=651})
OCTimeBtn.MouseButton1Click:Connect(function() OCPop.Visible=false end)
local OC_CurE=nil
OCTermBtn.MouseButton1Click:Connect(function()
    if OC_CurE then OC_stop(OC_CurE,"terminated from detail") end
    if OC_CurE then OC_openDetail(OC_CurE) end
end)
function OC_openDetail(e)
    pcall(function()
        OC_CurE=e
        OCPopT.Text=e.name.." - DETAIL"
        local st
        if e.status=="RUNNING" then
            st="RUNNING ("..OC_fmt(tick()-(e.started or tick())).."s)"
        elseif e.status=="IDLE" then
            st="IDLE - not run yet"
        else
            st=e.status.." ("..OC_fmt(e.dur).."s)"
        end
        if e.detail~="" then st=st.." | "..e.detail end
        OCStat.Text="STATUS: "..st
        OCErr.Visible=e.err~=nil
        OCErr.Text=e.err and ("ERROR: "..e.err) or ""
        for _,c in pairs(OCLogScroll:GetChildren()) do pcall(function() c:Destroy() end) end
        local y=2
        for _,ln in ipairs(e.log) do
            Q("TextLabel",OCLogScroll,{Size=UDim2.new(1,-8,0,14),Position=UDim2.new(0,3,0,y),
                BackgroundTransparency=1,Text=tostring(ln),TextColor3=Color3.fromRGB(190,190,200),
                Font=Enum.Font.SourceSans,TextSize=10,TextXAlignment="Left",
                TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=651})
            y=y+14
        end
        OCLogScroll.CanvasSize=UDim2.new(0,0,0,y+2)
        OCTermBtn.Visible=(e.status=="RUNNING")
        OCPop.Visible=true
    end)
end

-- ---------- MANAGER PANEL (task-manager style, overlay of the CONTROL PANEL) ----------
MgrP=Q("Frame",M,{Name="MgrP",Size=UDim2.new(1,-4,1,-39),Position=UDim2.new(0,2,0,35),
    BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=false})
MgrHdr=Q("TextLabel",MgrP,{Size=UDim2.new(0.5,0,0,20),Position=UDim2.new(0,5,0,2),
    BackgroundTransparency=1,Text="COMMAND MANAGER",TextColor3=Rd,Font=Enum.Font.SourceSansBold,
    TextSize=12,TextXAlignment="Left",TextTruncate=Enum.TextTruncate.AtEnd})
UI.Acc[#UI.Acc+1]=MgrHdr
local MgrBack=Q("TextButton",MgrP,{Name="MgrBack",Size=UDim2.new(0,22,0,18),Position=UDim2.new(1,-24,0,2),
    BackgroundTransparency=1,Text="X",TextColor3=Rd,Font=Enum.Font.SourceSansBold,TextSize=13,BorderSizePixel=0})
MgrBack.MouseButton1Click:Connect(function()OT_winHide(MgrP) HomeP.Visible=true end)
MgrStat=Q("TextLabel",MgrP,{Size=UDim2.new(0.5,-40,0,20),Position=UDim2.new(0.5,5,0,2),
    BackgroundTransparency=1,Text="0 RUNNING",TextColor3=Cy,Font=Enum.Font.SourceSans,
    TextSize=10,TextXAlignment="Right",TextTruncate=Enum.TextTruncate.AtEnd})
Q("Frame",MgrP,{Size=UDim2.new(1,-8,0,1),Position=UDim2.new(0,4,0,24),
    BackgroundColor3=DRd,BorderSizePixel=0})
OCMgrScroll=Q("ScrollingFrame",MgrP,{Size=UDim2.new(1,-8,1,-88),Position=UDim2.new(0,4,0,28),
    BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=3,
    ScrollBarImageColor3=DRd,CanvasSize=UDim2.new(0,0,0,0)})
local STCOL={RUNNING=Color3.fromRGB(90,255,140),STOPPED=Color3.fromRGB(150,150,170),
    FAILED=Color3.fromRGB(255,80,80),DONE=Color3.fromRGB(120,180,255),
    IDLE=Color3.fromRGB(110,110,125)}
local STRANK={RUNNING=1,FAILED=2,STOPPED=3,DONE=4,IDLE=5}
local function OC_row(e,y)
    local r=Q("TextButton",OCMgrScroll,{Size=UDim2.new(1,-8,0,24),Position=UDim2.new(0,2,0,y),
        BackgroundColor3=Color3.fromRGB(30,30,34),BorderSizePixel=0,Text="",
        AutoButtonColor=false})
    Q("TextLabel",r,{Size=UDim2.new(0.42,0,1,0),Position=UDim2.new(0,6,0,0),
        BackgroundTransparency=1,Text=e.name,TextColor3=Color3.fromRGB(220,220,225),
        Font=Enum.Font.SourceSans,TextSize=11,TextXAlignment="Left",
        TextTruncate=Enum.TextTruncate.AtEnd})
    local stl=Q("TextLabel",r,{Size=UDim2.new(0.24,0,1,0),Position=UDim2.new(0.44,0,0,0),
        BackgroundTransparency=1,Text=e.status,TextColor3=STCOL[e.status]or Color3.new(1,1,1),
        Font=Enum.Font.SourceSans,TextSize=10,TextXAlignment="Left"})
    pcall(function() stl.TextColor3=(e.status=="FAILED")and Rd or stl.TextColor3 end)
    Q("TextLabel",r,{Size=UDim2.new(0.16,0,1,0),Position=UDim2.new(0.69,0,0,0),
        BackgroundTransparency=1,
        Text=(e.status=="RUNNING")and OC_fmt(tick()-(e.started or tick())).."s"
            or e.dur and (OC_fmt(e.dur).."s")or "-",
        TextColor3=Color3.fromRGB(150,150,165),Font=Enum.Font.SourceSans,TextSize=10,
        TextXAlignment="Right"})
    if e.status=="RUNNING" then
        local sb=Q("TextButton",r,{Size=UDim2.new(0,54,0,18),Position=UDim2.new(1,-58,0.5,-9),
            BackgroundColor3=Color3.fromRGB(150,30,30),Text="STOP",
            TextColor3=Color3.new(1,1,1),Font=Enum.Font.SourceSans,TextSize=10,
            BorderSizePixel=0,AutoButtonColor=false,ZIndex=3})
        sb.MouseButton1Click:Connect(function()
            OC_stop(e)
            OC_refresh()
        end)
    end
    r.MouseButton1Click:Connect(function() OC_openDetail(e) end)
    return r
end
function OC_refresh()
    pcall(function()
        for _,c in pairs(OCMgrScroll:GetChildren()) do pcall(function() c:Destroy() end) end
        local list={}
        local total=0
        for _,e in pairs(OC_R) do total=total+1 list[#list+1]=e end
        table.sort(list,function(a,b)
            local ra,rb=STRANK[a.status]or 9,STRANK[b.status]or 9
            if ra~=rb then return ra<rb end
            local ta=(a.status=="RUNNING")and (a.started or 0)or(a.ended or 0)
            local tb=(b.status=="RUNNING")and (b.started or 0)or(b.ended or 0)
            if ta~=tb then return ta>tb end
            return a.name<b.name
        end)
        local y=2
        for _,e in ipairs(list) do
            OC_row(e,y) y=y+26
        end
        OCMgrScroll.CanvasSize=UDim2.new(0,0,0,y+2)
        MgrStat.Text=OC_runningCount().." RUNNING / "..total.." TRACKED"
        OC_dirty=false
    end)
end
local OCStopAllBtn=Q("TextButton",MgrP,{Size=UDim2.new(0,120,0,24),Position=UDim2.new(0,6,1,-30),
    BackgroundColor3=Color3.fromRGB(150,30,30),Text="STOP ALL",
    TextColor3=Color3.new(1,1,1),Font=Enum.Font.SourceSans,TextSize=11,BorderSizePixel=0,
    AutoButtonColor=false})
OCStopAllBtn.MouseButton1Click:Connect(function() OC_stopAll() OC_refresh() end)
local OCClearBtn=Q("TextButton",MgrP,{Size=UDim2.new(0,120,0,24),Position=UDim2.new(0,132,1,-30),
    BackgroundColor3=Color3.fromRGB(40,40,40),Text="CLEAR ENDED",
    TextColor3=Color3.new(1,1,1),Font=Enum.Font.SourceSans,TextSize=11,BorderSizePixel=0,
    AutoButtonColor=false})
OCClearBtn.MouseButton1Click:Connect(function()
    for name,e in pairs(OC_R) do
        if e.status~="RUNNING" and e.status~="IDLE" then OC_R[name]=nil end
    end
    OC_Hist={}
    OC_dirty=true
    OC_refresh()
    logT("COMMAND MANAGER: cleared ended entries",true)
end)
Q("TextLabel",MgrP,{Size=UDim2.new(1,-260,0,24),Position=UDim2.new(0,258,1,-30),
    BackgroundTransparency=1,
    Text="click a row or a terminal line for full detail",
    TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.SourceSans,TextSize=10,
    TextXAlignment="Left",TextTruncate=Enum.TextTruncate.AtEnd})
-- refresh the list while the panel is open (durations tick up live)
OT_frameLoop(function()
    if ISO_DEAD then return end
    pcall(function()
        if not MgrP.Visible then return end
        if tick()-(OC_lastScan or 0)<0.5 then return end
        OC_lastScan=tick()
        if OC_dirty or OC_runningCount()>0 then OC_refresh() end
    end)
end)
function OC_openMgr() pcall(function() switchP("cmds") end) end

-- pre-register the known commands so the manager opens with a full task list
local OC_PRE={"ESP","SEE-THRU","INV","SPECTATOR","NOCLIP","BOOST","FLING","SPECTATE",
    "SPEED","JUMP","GRAVITY","RESET CAM","SWITCH SPEC","CHOOSE PLAYER TO SPECTATE","FLY","legacy fly","FCAM","FCAM > ORIGINAL","FCAM > INVIS SPOT","TELEPORT WHERE FCAM IS","FCAM CLICK TP","Noclip","InfJump","Sawnick","Jetpack","Orbit",
    "Ghoul","Tank","Fling","Nuke","TP","cock",
    "PLASMA","Invisible","Admin","InfYield","Dex","Spy","Master","Search",
    "1.1.0","1.1.1","1.1.2","1.2.0.0.0","1.2.0.3.5","1.3.0.0","1.3.0.1",
    "1.4.0-L","1.4.0-R","1.4.0-X","1.5.0-R","2.6.0.0","2.6.0.1.0","2.6.0.1.1","2.6.0.1.1b",
    "2h-srh-beta","2h-indigo-old","2hb-devtest","2hb-omega","mainupdate",
    "ULTIMATUM2","AUTO-UPDATE","LIST-FLING","LIST-TOOLS","LIST-ESP","LIST-INV","SAFEINV"}
for _,n in ipairs(OC_PRE) do
    if not OC_R[n] then
        OC_R[n]={name=n,status="IDLE",log={},detail="idle - not run yet this session",
            started=nil,ended=nil,dur=nil,err=nil}
    end
end
OC_dirty=true
end
-- ═══════════════════════ END COMMAND MANAGER ═══════════════════════

-- ═══════════════════════════════════════════════════════════
-- SETTINGS PANEL (4th TAB) — BASE MODES / ACCENT / BACKGROUND / GUI SIZE / AERO
-- Modes: DARK (everything black) / LIGHT (everything light) /
--        TRANSLUCENT (everything slightly-black-transparent, white accent only)
-- Background color is user-changeable in dark + light modes.
-- GUI size uses a UIScale so the whole UI zooms as ONE piece - buttons can
-- never overflow the panel at any zoom level.
-- ═══════════════════════════════════════════════════════════
do
-- ---------- accent theme engine (recolors every tracked accent) ----------
OT_AccRGB={0,120,215}
function OT_applyAccent(quiet)
    if OT_BaseMode=="translucent" then
        -- translucent locks the accent: everything white / gray
        Rd=Color3.new(1,1,1)
        DRd=Color3.fromRGB(90,90,90)
    else
        local r,g,b=OT_AccRGB[1],OT_AccRGB[2],OT_AccRGB[3]
        Rd=Color3.fromRGB(r,g,b)
        DRd=Color3.fromRGB(math.floor(r*0.45),math.floor(g*0.45),math.floor(b*0.45))
    end
    -- The title bar uses a darker shade of the active accent in DARK mode.
    pcall(function()
        if Tb then
            if OT_BaseMode=="dark" then
                local ar,ag,ab=OT_n1(Rd)
                Tb.BackgroundColor3=Color3.new(ar*0.28,ag*0.28,ab*0.28)
            else
                Tb.BackgroundColor3=Rd
            end
        end
    end)
    -- Taskbar remains fully transparent; its controls retain their own surfaces.
    pcall(function()
        if Taskbar then Taskbar.BackgroundColor3=Rd; Taskbar.BackgroundTransparency=1 end
    end)
    for _,o in ipairs(UI.Acc) do
        pcall(function() o.TextColor3=Rd; o.TextStrokeColor3=DRd end)
    end
    for _,s in ipairs(UI.Strokes) do
        pcall(function() s.Color=Rd end)
    end
    for _,s in ipairs(UI.DarkStrokes) do
        pcall(function() s.Color=DRd end)
    end
    for _,o in ipairs(UI.AccDark) do
        pcall(function() o.TextColor3=DRd end)
    end
    for _,o in ipairs(UI.RedBg) do
        pcall(function() o.BackgroundColor3=Rd end)
    end
    for _,o in ipairs(UI.DarkBg) do
        pcall(function() o.BackgroundColor3=DRd end)
    end
    pcall(function() if tgtHL then tgtHL(S.tgt) end end)  -- selected TGT row follows the accent
    if not quiet then
        if OT_BaseMode=="translucent" then logT("TRANSLUCENT: accent locked to WHITE",true)
        else logT("Theme -> "..OT_AccRGB[1]..","..OT_AccRGB[2]..","..OT_AccRGB[3],true) end
    end
end
function OT_applyTheme(r,g,b)
    OT_AccRGB={math.clamp(math.floor(r),0,255),math.clamp(math.floor(g),0,255),math.clamp(math.floor(b),0,255)}
    if OT_BaseMode=="translucent" then
        -- neutralize surfaces first, then paint the locked white accent on top
        pcall(OT_applyTranslucentPass)
        OT_applyAccent(false)
    else
        OT_applyAccent(false)
        if OT_BaseMode=="metro" and OT_applyMetroPass then pcall(OT_applyMetroPass)
        elseif OT_BaseMode=="light" then pcall(OT_applyLightPass) else pcall(OT_applyDarkPass) end
    end
end

-- ---------- color helpers (scale-agnostic: works in Roblox 0-1 and test 0-255) ----------
OT_TextReg={}
OT_BaseMode="light"
OT_BgRGB={236,237,242}
OT_lastScan=0
local LIGHT_BG=Color3.fromRGB(236,237,242)
local TRANS_T=0.55  -- translucent surface transparency ("slightly black transparent")
local function OT_lum(c)
    local v=0.299*c.R+0.587*c.G+0.114*c.B
    if c.R>1.001 or c.G>1.001 or c.B>1.001 then v=v/255 end
    return v
end
OT_lum=OT_lum  -- expose globally: the METRO module (sibling do-block) repaints with it
local function OT_spread(c)
    local mx=math.max(c.R,c.G,c.B)
    local sp=mx-math.min(c.R,c.G,c.B)
    if mx>1.001 then sp=sp/255 end
    return sp
end
OT_spread=OT_spread  -- expose globally: used by OT_metroOne outside this block
local function OT_n1(c)
    local m=math.max(c.R or 0,c.G or 0,c.B or 0)
    if m>1.001 then return (c.R or 0)/255,(c.G or 0)/255,(c.B or 0)/255 end
    return c.R or 0,c.G or 0,c.B or 0
end
function OT_sameC(a,b)
    if a==nil or b==nil then return false end
    local r1,g1,b1=OT_n1(a) local r2,g2,b2=OT_n1(b)
    return math.abs(r1-r2)<0.02 and math.abs(g1-g2)<0.02 and math.abs(b1-b2)<0.02
end
local function OT_darkenText(c)
    local f=0.32/math.max(OT_lum(c),0.001)
    if f>1 then f=1 end
    return Color3.new(c.R*f,c.G*f,c.B*f)
end
function OT_bgColor()
    return Color3.fromRGB(OT_BgRGB[1],OT_BgRGB[2],OT_BgRGB[3])
end
function OT_bgLum()
    local ok,v=pcall(function() return OT_lum(OT_bgColor()) end)
    return ok and v or 0
end
-- text color that stays readable on the accent (black text on bright accents)
function OT_accText()
    local ok,v=pcall(function()
        local l=0.299*Rd.R+0.587*Rd.G+0.114*Rd.B
        if Rd.R>1.001 or Rd.G>1.001 or Rd.B>1.001 then l=l/255 end
        return l
    end)
    if ok and v and v>0.5 then return Color3.new(0,0,0) end
    return Color3.new(1,1,1)
end

-- ---------- registry (original colors + transparency for full restore) ----------
function OT_register(o)
    if o==nil or OT_TextReg[o]~=nil then return end
    local ok1,isGui=pcall(function() return o:IsA("GuiObject") end)
    if not ok1 or not isGui then return end
    -- Frames have no TextColor3 (unreadable in real Roblox), TextBoxes created
    -- without a BackgroundColor3 report nil in test harnesses: store what is
    -- actually there and only restore properties that existed originally.
    local okT,tc=pcall(function() return o.TextColor3 end)
    local okB,bc=pcall(function() return o.BackgroundColor3 end)
    if not okT and not okB then return end
    if tc==nil and bc==nil then return end
    local okR,bt=pcall(function() return o.BackgroundTransparency end)
    OT_TextReg[o]={tc=tc,bc=bc,hasT=(tc~=nil),hasB=(bc~=nil),bt=(bc~=nil and okR)and bt or nil}
end
function OT_restoreAll()
    OT_walk(function(o)
        local d=OT_TextReg[o]
        if d then pcall(function()
            if d.hasT then o.TextColor3=d.tc end
            if d.hasB then o.BackgroundColor3=d.bc end
            if d.hasB and d.bt~=nil then o.BackgroundTransparency=d.bt end
        end) end
    end)
end
function OT_logHook(l)
    OT_register(l)
    if OT_BaseMode=="light" then pcall(function() OT_lightOne(l) end)
    elseif OT_BaseMode=="translucent" then pcall(function() OT_transOne(l) end)
    elseif OT_BaseMode=="metro" then pcall(function() OT_darkOne(l) end) end
end

-- ---------- LIGHT pass: neutral dark surfaces -> light bg, bright text darkened ----------
function OT_lightOne(o)
    local bc=o.BackgroundColor3
    local bt=1
    pcall(function() bt=o.BackgroundTransparency end)
    bt=bt or 1
    -- a user background color is honored in LIGHT mode only if it is light
    local customLight=OT_bgLum()>0.55
    local target=customLight and OT_bgColor() or LIGHT_BG
    local neutral=bc~=nil and OT_spread(bc)<0.10
    if bc~=nil and bt<0.95 and neutral and (OT_lum(bc)<0.5 or customLight) then
        o.BackgroundColor3=target
    end
    local keepWhite=bc~=nil and OT_spread(bc)>=0.10 and OT_lum(bc)<0.55 and bt<0.6
    local tc=o.TextColor3
    if tc and OT_lum(tc)>0.55 and not keepWhite then o.TextColor3=OT_darkenText(tc) end
end
function OT_applyLightPass()
    OT_walk(function(o) pcall(OT_lightOne,o) end)
end

-- ---------- DARK pass: neutral surfaces -> chosen bg (default = everything black) ----------
function OT_darkOne(o)
    local okB,bc=pcall(function() return o.BackgroundColor3 end)
    local ok,bt=pcall(function() return o.BackgroundTransparency end)
    bt=bt or 1

    -- DARK mode uses dark surfaces throughout, including controls that were
    -- previously accent-filled. The title bar is the sole accent-tinted surface.
    if okB and bc~=nil and bt<0.95 then
        if o==Tb then
            local ar,ag,ab=OT_n1(Rd)
            o.BackgroundColor3=Color3.new(ar*0.28,ag*0.28,ab*0.28)
        else
            o.BackgroundColor3=Color3.fromRGB(16,18,22)
        end
    end

    local okT,tc=pcall(function() return o.TextColor3 end)
    if okT and tc~=nil then
        -- Brighten the active accent by blending it toward white so text
        -- remains vivid and readable regardless of the selected accent.
        local ar,ag,ab=OT_n1(Rd)
        o.TextColor3=Color3.new(ar*0.35+0.65,ag*0.35+0.65,ab*0.35+0.65)
    end
end
function OT_applyDarkPass()
    OT_walk(function(o) pcall(OT_darkOne,o) end)
end

-- ---------- TRANSLUCENT pass: everything slightly-black-transparent, uncolored ----------
function OT_transOne(o)
    local okB,bc=pcall(function() return o.BackgroundColor3 end)
    local ok,bt=pcall(function() return o.BackgroundTransparency end)
    bt=bt or 1
    if okB and bc~=nil and bt<0.95 and not OT_sameC(bc,Rd) then
        o.BackgroundColor3=Color3.new(0,0,0)
        o.BackgroundTransparency=math.max(bt,TRANS_T)
    end
    local okT,tc=pcall(function() return o.TextColor3 end)
    if not okT or tc==nil then return end
    local onAccent=bc~=nil and bt<0.95 and (OT_sameC(bc,Rd) or OT_sameC(bc,DRd))
    if onAccent then return end
    if OT_spread(tc)>=0.15 then
        o.TextColor3=Color3.new(1,1,1)          -- colored text -> white
    elseif OT_lum(tc)<0.45 then
        o.TextColor3=Color3.fromRGB(220,220,225) -- dark text -> light gray
    end
end
function OT_applyTranslucentPass()
    OT_walk(function(o) pcall(OT_transOne,o) end)
end

function OT_applyModePass()
    pcall(function()
        if Tb then
            if OT_BaseMode=="dark" then
                local ar,ag,ab=OT_n1(Rd)
                Tb.BackgroundColor3=Color3.new(ar*0.28,ag*0.28,ab*0.28)
            else
                Tb.BackgroundColor3=Rd
            end
        end
        if Taskbar then Taskbar.BackgroundColor3=Rd; Taskbar.BackgroundTransparency=1 end
    end)
    if OT_BaseMode=="light" then OT_applyLightPass()
    elseif OT_BaseMode=="translucent" then OT_applyTranslucentPass()
    elseif OT_BaseMode=="metro" then if OT_applyMetroPass then pcall(OT_applyMetroPass) end
    else OT_applyDarkPass() end
    pcall(function()
        if Tb then
            if OT_BaseMode=="dark" then
                local ar,ag,ab=OT_n1(Rd)
                Tb.BackgroundColor3=Color3.new(ar*0.28,ag*0.28,ab*0.28)
            else
                Tb.BackgroundColor3=Rd
            end
        end
        if Taskbar then Taskbar.BackgroundColor3=Rd; Taskbar.BackgroundTransparency=1 end
    end)
end

function OT_walk(fn)
    local function rec(p)
        local ok,children=pcall(function() return p:GetChildren() end)
        if not ok or type(children)~="table" then return end
        for _,o in ipairs(children) do
            local isGui=false
            pcall(function() isGui=o:IsA("GuiObject") end)
            if isGui then fn(o); rec(o) end
        end
    end
    rec(G)
end

-- ---------- mode switch: restore originals -> re-assert AERO -> mode pass -> accent ----------
local OT_aeroOn=true      -- hoisted so mode switches can re-assert the glass state
local OT_setAeroFn=nil    -- assigned when the AERO section below runs
OT_baseDebounce=0         -- kills touch double-taps that instantly re-toggle METRO
OT_MetroLight=false       -- METRO palette variant (false = metro-dark, true = metro-light)
OT_MetroGlass=false       -- METRO glass variant (frosted translucent tiles - from TRANSLUCENT)
function OT_setBase(mode,forceClassic)
    if mode~="dark" and mode~="light" and mode~="translucent" and mode~="metro" then return end
    -- debounce: a second tap within 0.3s is a touch bounce, never a real switch
    if tick()-(OT_baseDebounce or 0)<0.30 then return end
    OT_baseDebounce=tick()
    local changed=mode~=OT_BaseMode
    local wasMetro=(OT_BaseMode=="metro")
    if mode=="dark" or mode=="light" or mode=="translucent" then S.lastBase=mode end
    -- METRO stays on when DARK/LIGHT is pressed: re-theme metro instead of leaving it
    if wasMetro and not forceClassic and (mode=="dark" or mode=="light") and OT_metroSetVariant then
        OT_metroSetVariant(mode=="light")
        if ThemeStat then pcall(function() ThemeStat.Text="ACTIVE: METRO-"..string.upper(mode) end) end
        pcall(function()
            if MetroStat then MetroStat.Text=(mode=="light")
                and"ON - METRO-LIGHT: light tiles + tile grids + metro home"
                or"ON - METRO-DARK: flat tiles + tile grids + metro home" end
        end)
        if changed then logT("METRO re-themed -> METRO-"..string.upper(mode),true,Cy) end
        pcall(function() if tgtHL then tgtHL(S.tgt) end end)
        return
    end
    -- METRO stays on when TRANSLUCENT is pressed: frosted-glass metro variant
    if wasMetro and not forceClassic and mode=="translucent" and OT_metroSetGlass then
        OT_metroSetGlass(true)
        if ThemeStat then pcall(function() ThemeStat.Text="ACTIVE: METRO-GLASS" end) end
        pcall(function()
            if MetroStat then MetroStat.Text="ON - METRO-GLASS: frosted tiles + tile grids + metro home" end
        end)
        if changed then logT("METRO re-themed -> METRO-GLASS",true,Cy) end
        pcall(function() if tgtHL then tgtHL(S.tgt) end end)
        return
    end
    OT_BaseMode=mode
    OT_restoreAll()
    pcall(function() if OT_setAeroFn then OT_setAeroFn(OT_aeroOn,true) end end)
    if mode=="metro" then
        if OT_metroEnable then pcall(OT_metroEnable) end
        OT_applyAccent(true)
        if OT_applyMetroPass then pcall(OT_applyMetroPass) end
    else
        if wasMetro and OT_metroDisable then pcall(OT_metroDisable) end
        if mode=="translucent" then
            OT_applyTranslucentPass()
            OT_applyAccent(true)      -- accent is forced WHITE in translucent
        else
            OT_applyAccent(true)
            if mode=="light" then OT_applyLightPass() else OT_applyDarkPass() end
        end
    end
    if wasMetro and not (mode=="metro") then
        -- belt and braces: the classic home MUST be back on top, always
        pcall(function() if METRO and METRO.ReassertClassic then METRO.ReassertClassic() end end)
    end
    if ThemeStat then pcall(function() ThemeStat.Text="ACTIVE: "..string.upper(mode) end) end
    pcall(function()
        if MetroModeBtn then
            MetroModeBtn.Text="METRO: "..(mode=="metro" and "ON" or "OFF")
            MetroModeBtn.BackgroundColor3=(mode=="metro") and Rd or Color3.fromRGB(40,40,40)
        end
        if MetroStat then
            MetroStat.Text=(mode=="metro") and "ON - flat tiles + tile grids + metro home"
                or "OFF - classic architecture"
        end
    end)
    pcall(function()
        if AccLbl then AccLbl.Text=(mode=="translucent")
            and"ACCENT COLOR - LOCKED TO WHITE IN TRANSLUCENT MODE"
            or"ACCENT COLOR (R , G , B  0-255)" end
        if BgLbl then BgLbl.Text=(mode=="translucent")
            and"BACKGROUND - LOCKED IN TRANSLUCENT MODE"
            or"BACKGROUND COLOR (R , G , B  0-255 - dark + light + metro modes)" end
    end)
    pcall(function() if tgtHL then tgtHL(S.tgt) end end)  -- re-assert the TGT row highlight
    if changed then logT(mode=="dark" and "UI theme -> DARK (everything black)"
        or mode=="light" and "UI theme -> LIGHT (everything light)"
        or mode=="metro" and "UI theme -> METRO (tiles + tile grids - whole GUI)"
        or "UI theme -> TRANSLUCENT (black glass, white accent)",true) end
end
-- METRO toggle-off route (goes back to the base you came from)
function OT_exitMetro()
    if OT_BaseMode~="metro" then return end
    -- no debounce stamp here: OT_setBase owns the debounce, a second quick
    -- tap re-enters this handler and is swallowed by OT_setBase's guard
    local target=S.lastBase or "dark"
    if target~="dark" and target~="light" and target~="translucent" then target="dark" end
    OT_setBase(target,true)
end

-- ---------- background color (applies in dark + light + metro modes) ----------
function OT_applyBg(r,g,b)
    if OT_BaseMode=="translucent" then
        logT("TRANSLUCENT locks the background - switch to DARK or LIGHT first",false)
        return
    end
    OT_BgRGB={math.clamp(math.floor(r),0,255),math.clamp(math.floor(g),0,255),math.clamp(math.floor(b),0,255)}
    OT_restoreAll()
    pcall(function() if OT_setAeroFn then OT_setAeroFn(OT_aeroOn,true) end end)
    if OT_BaseMode=="metro" and OT_metroRepaintSurfaces then
        pcall(OT_metroRepaintSurfaces)   -- metro surfaces follow the chosen background
    else
        OT_applyModePass()
    end
    OT_applyAccent(true)
    pcall(function() if tgtHL then tgtHL(S.tgt) end end)
    if OT_BaseMode=="light" and OT_bgLum()<=0.55 then
        logT("Dark background colors show in DARK mode - switch modes to see it",true)
    elseif OT_BaseMode=="metro" then
        logT("Background -> "..OT_BgRGB[1]..","..OT_BgRGB[2]..","..OT_BgRGB[3]
            .." (METRO-"..(OT_MetroLight and "LIGHT" or "DARK")..")",true)
    else
        logT("Background -> "..OT_BgRGB[1]..","..OT_BgRGB[2]..","..OT_BgRGB[3],true)
    end
end

-- wrap Q so every element created from now on is registered and immediately
-- recolored to the active mode (log lines, pickers, rebuilt lists, etc.)
local oQ=Q
Q=function(c,p,t)
    local i=oQ(c,p,t)
    pcall(function()
        if i:IsA("GuiObject") then
            OT_register(i)
            if OT_BaseMode=="light" then OT_lightOne(i)
            elseif OT_BaseMode=="translucent" then OT_transOne(i)
            elseif OT_BaseMode=="metro" and OT_metroOne then OT_metroOne(i)
            else OT_darkOne(i) end
        end
    end)
    return i
end
-- register everything that was built before this module ran
OT_walk(OT_register)
-- keep the active theme consistent for dynamic states (command rows, hovers,
-- toggles, rebuilt lists) - throttled frame pass, never touches the game world
OT_frameLoop(function()
    if ISO_DEAD then return end
    if tick()-(OT_lastScan or 0)<0.5 then return end
    OT_lastScan=tick()
    pcall(OT_applyModePass)
    -- drop destroyed instances (cleared log lines etc.) from the registry
    pcall(function()
        for o in pairs(OT_TextReg) do
            if o.Parent==nil then OT_TextReg[o]=nil end
        end
    end)
end)

-- ---------- settings UI helpers ----------
local function setBox(x,y,w,ph)
    local b=Q("TextBox",SetP,{Size=UDim2.new(0,w,0,22),Position=UDim2.new(0,x,0,y),BackgroundColor3=Color3.fromRGB(20,20,20),Text="",PlaceholderText=ph or "",PlaceholderColor3=Color3.fromRGB(90,90,110),TextColor3=Color3.new(1,1,1),Font=Enum.Font.SourceSans,TextSize=11,ClearTextOnFocus=false,TextXAlignment="Center",BorderSizePixel=0})
    return b
end
local function setBtn(parent,text,x,y,w,h,color)
    local btn=Q("TextButton",parent,{Size=UDim2.new(0,w,0,h),Position=UDim2.new(0,x,0,y),BackgroundColor3=color or Color3.fromRGB(40,40,40),TextColor3=Color3.new(1,1,1),Font=Enum.Font.SourceSans,TextSize=10,Text=text,BorderSizePixel=0})
    return btn
end
local function setLbl(text,x,y,w)
    return Q("TextLabel",SetP,{Size=UDim2.new(0,w or 200,0,16),Position=UDim2.new(0,x,0,y),BackgroundTransparency=1,Text=text,TextColor3=Cy,Font=Enum.Font.SourceSans,TextSize=10,TextXAlignment="Left"})
end

-- ACCENT row (theme color - locked to WHITE while translucent)
AccLbl=setLbl("ACCENT COLOR (R , G , B  0-255)",5,6,460)
local SetR=setBox(5,24,60,"255")
local SetG=setBox(70,24,60,"30")
local SetB=setBox(135,24,60,"30")
local SetApplyBtn=setBtn(SetP,"APPLY COLOR",205,24,90,22,DRd)
SetR.FocusLost:Connect(function(e) if e then SetApplyBtn:Activate() end end)
SetG.FocusLost:Connect(function(e) if e then SetApplyBtn:Activate() end end)
SetB.FocusLost:Connect(function(e) if e then SetApplyBtn:Activate() end end)
SetApplyBtn.MouseButton1Click:Connect(function()
    local r=tonumber(SetR.Text) or 255
    local g=tonumber(SetG.Text) or 30
    local b=tonumber(SetB.Text) or 30
    OT_applyTheme(r,g,b)
end)

-- ACCENT presets (2 rows of 4)
local presets={
    {"DEFAULT",0,120,215},{"RED",255,30,30},{"GREEN",0,255,100},
    {"CYAN",0,200,255},{"YELLOW",255,255,0},{"WHITE",255,255,255},
    {"ORANGE",255,140,0},{"PURPLE",170,0,255},{"INDIGO",129,140,248},
}
for i,p in ipairs(presets) do
    local row=math.floor((i-1)/3)
    local col=(i-1)%3
    local sw=setBtn(SetP,p[1],5+col*118,52+row*26,110,22,Color3.fromRGB(p[2],p[3],p[4]))
    sw.MouseButton1Click:Connect(function() OT_applyTheme(p[2],p[3],p[4]) end)
end

-- BASE MODE row (DARK / LIGHT / TRANSLUCENT)
setLbl("BASE MODE (dark = all black / light = all light / translucent = black glass)",5,132,520)
local DarkModeBtn=setBtn(SetP,"DARK MODE",5,150,105,22,Color3.fromRGB(25,25,30))
local LightModeBtn=setBtn(SetP,"LIGHT MODE",115,150,105,22,Color3.fromRGB(235,235,240))
local TransModeBtn=setBtn(SetP,"TRANSLUCENT",225,150,105,22,Color3.fromRGB(90,90,100))
ThemeStat=setLbl("ACTIVE: TRANSLUCENT",340,153,160)
DarkModeBtn.MouseButton1Click:Connect(function() OT_setBase("dark") end)
LightModeBtn.MouseButton1Click:Connect(function() OT_setBase("light") end)
TransModeBtn.MouseButton1Click:Connect(function() OT_setBase("translucent") end)

-- METRO UI row (tile architecture - the WHOLE GUI: flat tiles, lists -> tile grids, metro home)
setLbl("METRO UI (tile architecture - whole GUI: tiles, tile grids, metro home)",5,176,470)
MetroModeBtn=setBtn(SetP,"METRO: OFF",5,194,120,24,Color3.fromRGB(40,40,40))
MetroStat=setLbl("OFF - classic architecture",135,197,340)
MetroModeBtn.MouseButton1Click:Connect(function()
    if OT_BaseMode=="metro" then OT_exitMetro()
    else S.lastBase=OT_BaseMode; OT_setBase("metro") end
end)

-- BACKGROUND row (user-changeable background color; ignored in translucent)
BgLbl=setLbl("BACKGROUND COLOR (R , G , B  0-255 - dark + light + metro modes)",5,222,470)
local BgR=setBox(5,240,60,"236")
local BgG=setBox(70,240,60,"237")
local BgB=setBox(135,240,60,"242")
local BgApplyBtn=setBtn(SetP,"APPLY BG",205,240,80,22,DRd)
BgR.FocusLost:Connect(function(e) if e then BgApplyBtn:Activate() end end)
BgG.FocusLost:Connect(function(e) if e then BgApplyBtn:Activate() end end)
BgB.FocusLost:Connect(function(e) if e then BgApplyBtn:Activate() end end)
BgApplyBtn.MouseButton1Click:Connect(function()
    OT_applyBg(tonumber(BgR.Text) or 0,tonumber(BgG.Text) or 0,tonumber(BgB.Text) or 0)
end)
local bgPresets={{"BLACK",0,0,0},{"GRAY",45,45,52},{"NAVY",10,20,60},{"WHITE",240,240,243}}
for i,p in ipairs(bgPresets) do
    local sw=setBtn(SetP,p[1],290+(i-1)*75,240,70,22)
    sw.MouseButton1Click:Connect(function()
        BgR.Text=tostring(p[2])BgG.Text=tostring(p[3])BgB.Text=tostring(p[4])
        OT_applyBg(p[2],p[3],p[4])
    end)
end

-- SIZE row (UIScale: the whole UI zooms as one piece - nothing overflows)
setLbl("GUI SIZE (ZOOM 30-150%) - the whole UI scales as one piece",5,274,470)
local SetScale=setBox(5,292,70,"100")
local SetScaleBtn=setBtn(SetP,"APPLY SIZE",80,292,90,22,DRd)
SetScale.FocusLost:Connect(function(e) if e then SetScaleBtn:Activate() end end)
S.guiScale=S.guiScale or 1
-- the whole UI zooms as one piece: the control panel AND the three app windows
local OT_UIScales={{M},{WinTerm},{WinTools},{WinSet},{WinMusic}}
for _,e in ipairs(OT_UIScales) do table.insert(e,Q("UIScale",e[1],{Scale=S.guiScale})) end
local function applyScale()
    local s=tonumber(SetScale.Text)
    if s and s>=30 and s<=150 then
        S.guiScale=s/100
        for _,e in ipairs(OT_UIScales) do e[2].Scale=S.guiScale end -- every window zooms together
        logT("GUI scale -> "..s.."%",true)
    else
        logT("Scale must be 30-150",false)
    end
end
SetScaleBtn.MouseButton1Click:Connect(applyScale)
local scales={100,85,70,50}
for i,sv in ipairs(scales) do
    local sb=setBtn(SetP,tostring(sv).."%",180+(i-1)*62,292,54,22)
    sb.MouseButton1Click:Connect(function() SetScale.Text=tostring(sv); applyScale() end)
end

-- AERO row (frosted glass on the GUI only - gameplay is never blurred)
setLbl("AERO MODE (frosted glass GUI - game NOT blurred)",5,322,460)
local AeroBtn=setBtn(SetP,"AERO: ON",5,340,120,24,Color3.fromRGB(0,100,0))
-- every window + panel is a translucent surface (the app windows included)
local aeroSurfaces={M,Tb,Taskbar,HomeP,TermP,L1,Bb,Cp,Tf,ToolsP,SetP,TgtPop,MgrP,OCPop,WinTerm,WinTools,WinSet,WinMusic,MusicP}
local function setAero(on,quiet)
    OT_aeroOn=on
    for _,f in ipairs(aeroSurfaces) do
        pcall(function() f.BackgroundTransparency=on and 0.35 or 0 end)
    end
    AeroBtn.Text="AERO: "..(on and "ON" or "OFF")
    AeroBtn.BackgroundColor3=on and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    OT_TextReg[AeroBtn]=nil OT_register(AeroBtn)  -- retag so restore keeps the current state
    if not quiet then
        logT(on and "AERO ON - frosted GUI glass (no game blur)" or "AERO OFF - solid GUI surfaces",true)
    end
end
OT_setAeroFn=setAero
AeroBtn.MouseButton1Click:Connect(function() setAero(not OT_aeroOn) end)

-- PERFORMANCE row (strips shaders, textures + mesh smoothing for max FPS)
setLbl("PERFORMANCE MODE (strips shaders/textures + mesh smoothing - FPS boost)",5,370,470)
PerfBtn=setBtn(SetP,"PERFORMANCE: OFF",5,388,124,24,Color3.fromRGB(40,40,40))
PerfStat=setLbl("OFF - full graphics",139,391,340)
PerfBtn.MouseButton1Click:Connect(function()
    if OT_perfToggle then OT_perfToggle() end
end)
-- SHUT DOWN row: one switch that stops every running command, restores the
-- default stats and then kills the whole script (loops flagged dead, anti-kick
-- unhooked and the whole GUI destroyed - nothing left behind).
setLbl("SHUT DOWN (stops every command, then kills the whole script)",5,416,470)
local ShutDownBtn=setBtn(SetP,"SHUT DOWN",5,436,124,24,Color3.fromRGB(150,30,35))
ShutDownBtn.MouseButton1Click:Connect(function()
    if OT_shutdown then OC_run("SHUT DOWN",function()OT_shutdown()end,{detail="stop every command + shut the whole script down"}) end
end)
-- ISOLATION V2.1 row: the 3 passive engines (names encrypted 1x/sec, GUIs
-- moved 3x/sec, metatables evacuated) - one switch pauses/resumes them all
setLbl("ISOLATION V2.1 (names encrypt 1x/sec, GUIs move 3x/sec, zero hooks)",5,464,470)
IsoBtn=setBtn(SetP,"ISOLATION: ON",5,482,124,24,Color3.fromRGB(0,100,0))
IsoStat=setLbl("3 engines running",139,485,340)
IsoBtn.MouseButton1Click:Connect(function()
    ISO21.on=not ISO21.on
    IsoBtn.Text="ISOLATION: "..(ISO21.on and "ON" or "OFF")
    IsoBtn.BackgroundColor3=ISO21.on and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    IsoStat.Text=ISO21.on and "3 engines running" or "engines paused"
    logT("ISOLATION V2.1 "..(ISO21.on and "ON - 3 engines running" or "OFF - engines paused"),true)
end)
-- Startup defaults: TRANSLUCENT base (black glass, white accent) + AERO -
-- every panel, window and button renders translucent out of the box.
OT_applyAccent(true)
OT_setBase("translucent",true)
end
-- ═══════════════════════════ END SETTINGS PANEL ═══════════════════════════

St=Q("Frame",G,{Size=UDim2.new(1,0,1,0),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,ZIndex=100})ISO21_add(St,true)
WT=Q("TextLabel",St,{Size=UDim2.new(1,0,.15,0),Position=UDim2.new(0,0,.3,0),BackgroundTransparency=1,Text="9K9W SPECIALS",TextColor3=Rd,TextStrokeColor3=DRd,TextStrokeTransparency=.3,Font=Enum.Font.SourceSans,TextSize=40,ZIndex=101})UI.Acc[#UI.Acc+1]=WT
Q("TextLabel",St,{Size=UDim2.new(1,0,.05,0),Position=UDim2.new(0,0,.45,0),BackgroundTransparency=1,Text="9K9W SPECIALS // VERSION 2.s.1 // CONTROL PANEL + TERMINAL + SETTINGS + TOOLS + ANTI-KICK",TextColor3=DRd,Font=Enum.Font.SourceSans,TextSize=16,ZIndex=101})
function startB(t,x)local b=Q("TextButton",St,{Size=UDim2.new(0,180,0,50),Position=UDim2.new(.5,x,.6,0),AnchorPoint=Vector2.new(.5,.5),Text=t,ZIndex=101,Font=Enum.Font.SourceSans,TextSize=18,BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,TextColor3=Color3.new(1,1,1),BorderSizePixel=0})Q("UIStroke",b,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.5})UI.DarkStrokes[#UI.DarkStrokes+1]=Q("UIStroke",b,{Color=DRd,Thickness=1})b.MouseButton1Click:Connect(function()St:Destroy();Taskbar.Visible=true;switchP("home");logT("9K9W SPECIALS 2.s.1 Ready.",nil,Rd);logT("Type 'help'",nil,Cy) end)end -- taskbar switched ON at startup and never hidden again
startB("START",0) -- one flat start button: the script never asks PC or MOBILE anymore
-- ═══════════════════════════════════════════════════════════════
-- END OF PART 1 — PASTE PART 2 DIRECTLY BELOW THIS LINE
-- ═══════════════════════════════════════════════════════════════
-- ═══════════════════════════════════════════════════════════════
-- 9K9W SPECIALS 2.s.1 | PART 2 OF 2
-- ═══════════════════════════════════════════════════════════════
S._isolated=true Cmds._isolated=true UI._isolated=true
S.pendingCmd=nil
lC=0
function logT(m,s,c)if not To then return end lC=lC+1;local l=Q("TextLabel",To,{Size=UDim2.new(1,0,0,18),BackgroundTransparency=1,Font=Enum.Font.SourceSans,TextSize=13,TextXAlignment="Left",LayoutOrder=lC,ZIndex=1})if c then l.Text="  "..m;l.TextColor3=c elseif s==nil then l.Text="  "..m;l.TextColor3=Color3.fromRGB(150,150,170)else l.Text="  "..m..(s and " [OK]" or " [ERR]");l.TextColor3=s and Gr or Rd end task.wait(.05);pcall(function()To.CanvasPosition=Vector2.new(0,99999)end);UI.Lines[#UI.Lines+1]=l if#UI.Lines>200 then table.remove(UI.Lines,1):Destroy()end end
do local _oLog=logT logT=function(m,s,c)_oLog(m,s,c)pcall(function()local l=UI.Lines and UI.Lines[#UI.Lines]if l and OT_logHook then OT_logHook(l)end end)end end
function clearT()for _,l in pairs(To:GetChildren())do if l:IsA("TextLabel")or l:IsA("TextButton")then l:Destroy()end end UI.Lines={}lC=0 end
cO=0
function addCmd(n,d,cb)cO=cO+1;Cmds[n:lower()]={cb=cb,d=d or"",name=n}local l=Q("TextButton",Cl,{Name=n,Size=UDim2.new(1,0,0,18),BackgroundTransparency=0.35,Font=Enum.Font.SourceSans,TextSize=10,TextXAlignment="Left",LayoutOrder=cO,Text=" "..n,TextColor3=Color3.fromRGB(120,120,140),BackgroundColor3=Color3.new(0,0,0),AutoButtonColor=false,BorderSizePixel=0})
local function upL()if S.Toggles[n]then l.BackgroundColor3=Rd;l.BackgroundTransparency=0.35;l.TextColor3=OT_accText()else l.BackgroundColor3=Color3.new(0,0,0);l.BackgroundTransparency=0.35;l.TextColor3=Color3.fromRGB(120,120,140)end end
l.MouseEnter:Connect(function()l.Text=" "..n.." - "..d end)l.MouseLeave:Connect(function()l.Text=" "..n;upL()end) -- no glow: the row color NEVER changes on hover
l.MouseButton1Click:Connect(function()if not S.build then S.Toggles[n]=not S.Toggles[n];local s=OC_runToggle(n,cb,n);upL();logT(n,s);Sv()end end)UI.Btns[#UI.Btns+1]=l end
local function addInputCmd(n,d,pk,pf)cO=cO+1;Cmds[n:lower()]={d=d,name=n}local l=Q("TextButton",Cl,{Name=n,Size=UDim2.new(1,0,0,18),BackgroundTransparency=0.35,Font=Enum.Font.SourceSans,TextSize=10,TextXAlignment="Left",LayoutOrder=cO,Text=" "..n,TextColor3=Color3.fromRGB(120,120,140),BackgroundColor3=Color3.new(0,0,0),AutoButtonColor=false,BorderSizePixel=0})
l.MouseEnter:Connect(function()l.Text=" "..n.." - "..d end)l.MouseLeave:Connect(function()l.Text=" "..n end) -- no glow on the input rows either
l.MouseButton1Click:Connect(function()S.pendingCmd=pk;Ti.Text=pf.." ";Ti:CaptureFocus();logT("Enter number for "..n,nil,Cy)end)UI.Btns[#UI.Btns+1]=l end
cO2=9000
function createCustomBtn(cmdName, realName, code)
cO2=cO2+1
local l=Q("TextButton",Cl,{Name=cmdName,Size=UDim2.new(1,0,0,18),BackgroundTransparency=0.35,Font=Enum.Font.SourceSans,TextSize=10,TextXAlignment="Left",LayoutOrder=cO2,Text=" "..cmdName,TextColor3=Rd,BackgroundColor3=Color3.new(0,0,0),AutoButtonColor=false,BorderSizePixel=0}) -- no glow stroke on the custom rows
UI.Btns[#UI.Btns+1]=l UI.CustomBtns[#UI.CustomBtns+1]=l Cmds[cmdName:lower()]={d="[CUSTOM]",code=code}
task.spawn(function()local toggle=false while l and l.Parent do toggle=not toggle pcall(function()if toggle then l.Text=" "..cmdName else l.Text=" "..realName end end)task.wait(1)end end) -- name cycle keeps ONE color: no glow blink
l.MouseButton1Click:Connect(function()if S.build then if Tp(l)then for i,v in pairs(S.CustomScripts)do if v.name==cmdName then table.remove(S.CustomScripts,i);break end end Cmds[cmdName:lower()]=nil TT[l]=nil l:Destroy() for i,b in pairs(UI.CustomBtns)do if b==l then table.remove(UI.CustomBtns,i);break end end for i,b in pairs(UI.Btns)do if b==l then table.remove(UI.Btns,i);break end end logT("Deleted: "..cmdName,nil,Yl)end else local s=OC_run(cmdName,function()loadstring(code)()end)logT(cmdName,s)end end)
end
AddClip=function()
local ok,clip=pcall(function()if getclipboard then return getclipboard()elseif Clipboard and Clipboard.get then return Clipboard.get()else return""end end)
if not ok or not clip or clip==""then logT("Clipboard empty or unsupported!",false)return end
local blocks={}local temp_clip=clip.."###"for block in string.gmatch(temp_clip,"(.-)###")do table.insert(blocks,block)end
local count=0 for _,block in ipairs(blocks)do if #string.gsub(block,"%s","")>0 then count=count+1 local id=#S.CustomScripts+1 local cmdName="c"..id local realName=string.sub(string.gsub(block,"[\n\r]"," "),1,20)if#realName==0 then realName="CustomScript"end S.CustomScripts[#S.CustomScripts+1]={name=cmdName,realName=realName,code=block}createCustomBtn(cmdName,realName,block)end end
logT("Added "..count.." scripts from clipboard",true,Yl)
end
addCmd("legacy fly","Legacy fly (drives the TOOLS FLY - FLY GUI V3 method)",function()if S.Toggles["legacy fly"] then OT_flySet(true)else OT_flySet(false)end end)Cmds["lfly"]=Cmds["legacy fly"]addCmd("Noclip","Walls",function()S.noclip=S.Toggles["Noclip"]end)addCmd("InfJump","Jump",function()S.infJ=S.Toggles["InfJump"]end)addCmd("Sawnick","Speed",function()pcall(function()if LP.Character and LP.Character:FindFirstChild("Humanoid")then LP.Character.Humanoid.WalkSpeed=S.Toggles["Sawnick"]and 500 or 16 end end)end)addCmd("Jetpack","Fast Fly",function()S.fly=S.Toggles["Jetpack"];S.flySpd=100 end)addCmd("Orbit","Follow",function()S.orbit=S.Toggles["Orbit"]end)addCmd("TP","Teleport to Target",function()pcall(function()local t=Gt()[1];if t and t.Character and t.Character:FindFirstChild("HumanoidRootPart")and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.CFrame=t.Character.HumanoidRootPart.CFrame end end)end)addCmd("Nuke","Tgt Others",function()setTgt("others")end)addCmd("Ghoul","Ghost",function()S.ghoul=S.Toggles["Ghoul"];S.noclip=S.ghoul;if LP.Character then for _,v in pairs(LP.Character:GetDescendants())do pcall(function()if v:IsA("BasePart")then v.Transparency=S.ghoul and .5 or 0 end end)end end end)addCmd("Tank","HP",function()pcall(function()if LP.Character and LP.Character:FindFirstChild("Humanoid")then LP.Character.Humanoid.MaxHealth=100000;LP.Character.Humanoid.Health=100000 end end)end)
-- ---- UTE3 REPO LOADERS (github.com/sorta-onYOUTUBE/ute3release) ----
-- Every lua file of the repo is one TERM command now: click the row (or type
-- 'exec <name>') and its raw link runs, then the row marks DONE in the command
-- manager. This replaces the old P1-P5 / Load Extras / MiniTroll buttons with
-- the full archive - ultimatumpart2 (the old TE_EXTRAS terminal GUI, aka Load
-- Extras) is 'ULTIMATUM2'. NOTE: the repo no longer hosts list-1.3.0.1.lua
-- (old P3) or list-plasma-6-0 (PLASMA) - those two raw links are dead until
-- the files return. Not loaded: README.md and 2hc.1.0-omega.lua.txt (the
-- suite itself - re-running it from inside would downgrade the session).
addCmd("PLASMA","Plasma list 6.0 (UTE3)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/list-plasma-6-0"))()end)end)
addCmd("1.1.0","UTE3 build 1.1.0 (raw .lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.1.0.lua"))()end)end)
addCmd("1.1.1","UTE3 build 1.1.1 (raw .lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.1.1.lua"))()end)end)
addCmd("1.1.2","UTE3 build 1.1.2 (raw .lua - was P1)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.1.2.lua"))()end)end)
addCmd("1.2.0.0.0","UTE3 build 1.2.0.0.0 (raw .lua - was P2)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.2.0.0.0.lua"))()end)end)
addCmd("1.2.0.3.5","UTE3 build 1.2.0.3.5 (raw .lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.2.0.3.5.lua"))()end)end)
addCmd("1.3.0.0","UTE3 build 1.3.0.0 (raw .lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.3.0.0.lua"))()end)end)
addCmd("1.3.0.1","UTE3 build 1.3.0.1 (raw .lua - was P3; list-1.3.0.1.lua no longer exists)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.3.0.1.lua"))()end)end)
addCmd("1.4.0-L","UTE3 build 1.4.0-L (raw .lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.4.0-L.lua"))()end)end)
addCmd("1.4.0-R","UTE3 build 1.4.0-R (raw .lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.4.0-R.lua"))()end)end)
addCmd("1.4.0-X","UTE3 build 1.4.0-X (raw .lua - was P4)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.4.0-X.lua"))()end)end)
addCmd("1.5.0-R","UTE3 build 1.5.0-R (raw .lua - was P5)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/1.5.0-R.lua"))()end)end)
addCmd("2.6.0.0","UTE3 build 2.6.0.0 (raw .lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/2.6.0.0.lua"))()end)end)
addCmd("2.6.0.1.0","UTE3 build 2.6.0.1.0 (raw .lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/2.6.0.1.0.lua"))()end)end)
addCmd("2.6.0.1.1","UTE3 build 2.6.0.1.1 (raw .lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/2.6.0.1.1.lua"))()end)end)
addCmd("2.6.0.1.1b","UTE3 build 2.6.0.1.1b (raw .lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/2.6.0.1.1b.lua"))()end)end)
addCmd("2h-srh-beta","UTE3 2h.6.0.5-SRH (beta and buggy)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/2h.6.0.5-SRH%20(beta%20and%20buggy).lua"))()end)end)
addCmd("2h-indigo-old","UTE3 2h.6.0.5-SRH-indigo (abandoned)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/2h.6.0.5-SRH-indigo(abandoned).lua"))()end)end)
addCmd("2hb-devtest","UTE3 2hb.1.0-omega-devtest",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/2hb.1.0-omega-devtest.lua"))()end)end)
addCmd("2hb-omega","UTE3 2hb.1.0-omega",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/2hb.1.0-omega.lua"))()end)end)
addCmd("mainupdate","UTE3 main updater (Rayfield LATEST TROLL EMs LOADER)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/mainupdate.lua"))()end)end)
addCmd("ULTIMATUM2","UTE3 extras terminal GUI (old Load Extras - ultimatumpart2)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/ultimatumpart2"))()end)end)
addCmd("AUTO-UPDATE","UTE3 auto-updating loader (pulls mainupdate.lua)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/auto-update"))()end)end)
addCmd("LIST-FLING","UTE3 list - KILASIK multi-target fling (modified)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/list-modifiedkilasikfling"))()end)end)
addCmd("LIST-TOOLS","UTE3 list - ORGIN panels (tools)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/list-orgin-tools"))()end)end)
addCmd("LIST-ESP","UTE3 list - ORGIN ESP",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/list-orgins-esp"))()end)end)
addCmd("LIST-INV","UTE3 list - ORGIN invisibility",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/list-orgins-inv"))()end)end)
addCmd("SAFEINV","UTE3 safe invisibility (obfuscated)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/safeinv"))()end)end)
addCmd("Invisible","Invisible V1 BY MU (remote copy - TOOLS INVIS is the ported one)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/Mohamedguguu/invisible-V1-BY-MU/refs/heads/main/Maincode",true))()end)end)
addCmd("Admin","Admin script (someunknowndude)",function()pcall(function()loadstring(game:HttpGet("https://gist.github.com/someunknowndude/38cecea5be9d75cb743eac8b1eaf6758/raw"))()end)end)
addCmd("InfYield","Infinite Yield",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/DarkNetworks/Infinite-Yield/refs/heads/main/latest.lua"))()end)end)
addCmd("Dex","Dex Explorer",function()pcall(function()loadstring(game:HttpGet("https://obj.wearedevs.net/2/scripts/Dex%20Explorer.lua"))()end)end)
addCmd("Spy","SimpleSpy Beta",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/78n/SimpleSpy/main/SimpleSpyBeta.lua"))()end)end)
addCmd("Master","SimpleSpy V2 (master)",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/exxtremestuffs/SimpleSpyV2/master/simple-spy-v3.lua"))()end)end)
addCmd("Search","Search script (pastefy)",function()pcall(function()loadstring(game:HttpGet("https://pastefy.app/cIrUcSTO/raw"))()end)end)
addInputCmd("speed","Set Fly/Walk Speed","speed","speed")
addInputCmd("jh","Set Jump Height","jh","jumpheight")
addCmd("cock","Infinite Zoom + 3P",function()S.camUnlock=S.Toggles["cock"];pcall(function()if S.camUnlock then Cam.MaxZoomDistance=math.huge;Cam.MinZoomDistance=0;LP.CameraMaxZoomDistance=math.huge;LP.CameraMode=Enum.CameraMode.Classic;else Cam.MaxZoomDistance=128;Cam.MinZoomDistance=0.5;LP.CameraMaxZoomDistance=128;end end)end)
-- ---- FCAM now lives in TOOLS + the taskbar ----
-- The old free-camera bar with touch joysticks (fcam) was removed. FCAM is
-- now the TOOLS fly with a red 90%-transparent PART flying instead of the
-- player, camera riding it - driven entirely by OT_fcamSet in the TOOLS
-- section: FCAM: OFF/ON, FCAM>ORIGINAL, FCAM>INVIS SPOT,
-- TELEPORT WHERE FCAM IS, FCAM CLICK TP (TOOLS + taskbar buttons).

Bt.MouseButton1Click:Connect(function()S.build=not S.build;Bt.TextColor3=S.build and Yl or Color3.fromRGB(100,100,120);if S.build then logT("Build ON - Triple-tap custom cmds to delete",nil,Yl)else logT("Build OFF",nil);for k,_ in pairs(TT)do TT[k]={t={}}end end end)
function Proc(i)
local c=string.lower(string.gsub(i,"%s+"," "):match("^%s*(.-)%s*$"))if not c or c==""then return end
if S.tpPicker then
if tonumber(c)then
local idx=tonumber(c)if S.tpPicker[idx]then local t=S.tpPicker[idx];setTgt(t.Name:lower()) if t.Character and t.Character:FindFirstChild("HumanoidRootPart")and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.CFrame=t.Character.HumanoidRootPart.CFrame;logT("TP to "..t.Name,true,Gr)end else logT("Invalid number.",false)end S.tpPicker=nil;return
else S.tpPicker=nil;logT("TP Picker cancelled.",nil,Color3.fromRGB(100,100,120))end end
if S.pendingCmd and tonumber(c)then
local v=tonumber(c)
if S.pendingCmd=="speed"then S.flySpd=math.clamp(v,0,1000);logT("Speed: "..S.flySpd,true);S.pendingCmd=nil;return
elseif S.pendingCmd=="jh"then pcall(function()if LP.Character and LP.Character:FindFirstChild("Humanoid")then LP.Character.Humanoid.JumpPower=v;LP.Character.Humanoid.UseJumpPower=true end end);logT("JumpHeight: "..v,true);S.pendingCmd=nil;return end
end
S.pendingCmd=nil
local a={};for w in c:gmatch("%S+")do table.insert(a,w)end local m=a[1]
if m=="help"then logT("help/clear/target/choose/speed/jh/cock/perf/status/exit/run/tp/cmds/stop",nil,Yl)
elseif m=="clear"or m=="cls"then clearT();logT("Cleared.",true)
elseif m=="target"then setTgt(a[2]or"s")
elseif m=="speed"then if a[2]and tonumber(a[2])then S.flySpd=math.clamp(tonumber(a[2]),0,1000);logT("Speed: "..S.flySpd,true)else S.pendingCmd="speed";Ti.Text="speed ";Ti:CaptureFocus();logT("Enter number for speed",nil,Cy)end
elseif m=="jumpheight"or m=="jh"then if a[2]and tonumber(a[2])then local v=tonumber(a[2]);pcall(function()if LP.Character and LP.Character:FindFirstChild("Humanoid")then LP.Character.Humanoid.JumpPower=v;LP.Character.Humanoid.UseJumpPower=true end end);logT("JumpHeight: "..v,true)else S.pendingCmd="jh";Ti.Text="jumpheight ";Ti:CaptureFocus();logT("Enter number for jumpheight",nil,Cy)end
elseif m=="exec"then local e=a[2]if e and Cmds[e]then if Cmds[e].code then local _pre=ISOsnap()local s=OC_run("exec: "..e,function()loadstring(Cmds[e].code)()end)task.delay(1.2,function()local n=ISOsweep(_pre)if n>0 then logT("Isolation: moved "..n.." external GUI(s) into the isolation layer",true,Cy)end end);logT("Exec: "..e,s)else local cmdName=Cmds[e].name or e;S.Toggles[cmdName]=not S.Toggles[cmdName];local s=OC_runToggle(cmdName,Cmds[e].cb);ISO21_eachReal("OTE_"..cmdName,function(b)if S.Toggles[cmdName]then b.BackgroundColor3=Rd;b.BackgroundTransparency=0.35;b.TextColor3=Color3.new(1,1,1)else b.BackgroundColor3=Color3.new(0,0,0);b.BackgroundTransparency=0.35;b.TextColor3=Color3.fromRGB(120,120,140)end end);logT("Exec: "..e,s)end else logT("Unknown: "..tostring(e),false)end
elseif m=="status"then logT("-- ACTIVE --",nil,Rd);pcall(function()logT("ISO: V2.1 "..tostring(ISO_MODE).." - 3 engines, 0 hooks - names encrypting, GUIs moving / IDLE: "..(ISO_IDLE and "ON"or"OFF"),nil,Cy)end);pcall(function()logT("CMDS: "..OC_runningCount().." running - type 'cmds' for the task manager",nil,Cy)end);local any=false for n,s in pairs(S.Toggles)do if s then logT("[ON] "..n,nil,Gr);any=true end end if not any then logT("None",nil,Color3.fromRGB(100,100,120))end
elseif m=="cmds"then pcall(OC_openMgr)
elseif m=="perf"then if OT_perfToggle then local on=OT_perfToggle()logT("Performance mode "..(on and "ON - shaders/textures/smoothing stripped" or "OFF - full graphics restored"),true,on and Gr or Color3.fromRGB(120,120,140))end
elseif m=="stop"then if a[2]then pcall(OC_stop,a[2])else pcall(OC_stopAll)end
elseif m=="exit"then OT_winHide(M)
elseif m=="tp"then
local arg=a[2]if arg then local matches={};local argL=arg:lower();for _,p in pairs(Pl:GetPlayers())do if p.Name:lower():sub(1,#argL)==argL then table.insert(matches,p)end end
if#matches==1 then local t=matches[1];setTgt(t.Name:lower()) if t.Character and t.Character:FindFirstChild("HumanoidRootPart")and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.CFrame=t.Character.HumanoidRootPart.CFrame;logT("TP to "..t.Name,true,Gr)end
elseif#matches>1 then S.tpPicker=matches;logT("Multiple matches. Pick a number:",nil,Yl);for i,p in ipairs(matches)do logT(i..": "..p.Name,nil,Color3.fromRGB(180,180,180))end
else logT("No player found starting with '"..arg.."'",false)end
else local t=Gt()[1];if t and t.Character and t.Character:FindFirstChild("HumanoidRootPart")and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.CFrame=t.Character.HumanoidRootPart.CFrame;logT("TP to "..t.Name,true,Gr)else logT("Invalid target for TP",false)end end
elseif m=="choose"then
local arg=a[2]
if not arg then logT("choose <player> - pin the spectator camera on a player",nil,Cy)
else
local matches={}local argL=arg:lower()
for _,p in pairs(Pl:GetPlayers())do if p~=LP and p.Name:lower():sub(1,#argL)==argL then table.insert(matches,p)end end
if #matches==1 then if OT_specChoose then OT_specChoose(matches[1])else logT("Tools not loaded yet",false)end
elseif #matches>1 then logT("Multiple matches - be more specific:",nil,Yl)for i,p in ipairs(matches)do logT(i..": "..p.Name,nil,Color3.fromRGB(180,180,180))end
else logT("No player found starting with '"..arg.."'",false)end
end
elseif m=="run"then
local codeStr=string.match(i,"^%s*[rR][uU][nN]%s+(.+)$")
if codeStr then local _pre=ISOsnap()local ok,err=OC_run("run",function()if lua_run then lua_run(codeStr)else local fn=loadstring(codeStr)if fn then fn()else error("Syntax Error")end end end)if ok then task.delay(1.2,function()local n=ISOsweep(_pre)if n>0 then logT("Isolation: moved "..n.." external GUI(s) into the isolation layer",true,Cy)end end)logT("RUN: Executed via lua_run",true,Rd)else logT("RUN Err: "..tostring(err),false)end else logT("RUN: No code provided",false)end
elseif Cmds[m]then if Cmds[m].code then local s=OC_run(m,function()loadstring(Cmds[m].code)()end)logT(m,s)else local cmdName=Cmds[m].name or m;S.Toggles[cmdName]=not S.Toggles[cmdName];local s=OC_runToggle(cmdName,Cmds[m].cb);ISO21_eachReal("OTE_"..cmdName,function(b)if S.Toggles[cmdName]then b.BackgroundColor3=Rd;b.BackgroundTransparency=0.35;b.TextColor3=Color3.new(1,1,1)else b.BackgroundColor3=Color3.new(0,0,0);b.BackgroundTransparency=0.35;b.TextColor3=Color3.fromRGB(120,120,140)end end);logT(m,s)end
else logT("Unknown: "..m,false)end end
Ti.FocusLost:Connect(function(e)if e then local i=Ti.Text;Ti.Text="";if i~=""then S.hist[#S.hist+1]=i;S.hIdx=#S.hist+1;logT("> "..i,nil,Gr);Proc(i)end end end)
Ti.InputBegan:Connect(function(i)if i.KeyCode==Enum.KeyCode.Up then if S.hIdx>1 then S.hIdx=S.hIdx-1;Ti.Text=S.hist[S.hIdx]or""end elseif i.KeyCode==Enum.KeyCode.Down then if S.hIdx<#S.hist then S.hIdx=S.hIdx+1;Ti.Text=S.hist[S.hIdx]or""else S.hIdx=#S.hist+1;Ti.Text=""end end end)
RS.Stepped:Connect(function()pcall(function()if S.noclip and LP.Character then for _,v in pairs(LP.Character:GetDescendants())do pcall(function()if v:IsA("BasePart")then v.CanCollide=false end end)end end end)pcall(function()if S.fly and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.Velocity=Cam.CFrame.LookVector*S.flySpd end end)pcall(function()if S.orbit and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then local t=Gt()[1];if t and t.Character and t.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.CFrame=t.Character.HumanoidRootPart.CFrame*CFrame.new(0,0,5)end end end)end)
UIS.JumpRequest:Connect(function()if S.infJ then pcall(function()if LP.Character and LP.Character:FindFirstChild("Humanoid")then LP.Character.Humanoid:ChangeState("Jumping")end end)end end)
Pl.PlayerAdded:Connect(function(p)p.CharacterAdded:Connect(function(c)pcall(function()task.wait(1)if S.esp and c.Parent and not c:FindFirstChild("Highlight")then Instance.new("Highlight",c)end end)end)end)
UIS.InputBegan:Connect(function(input,gpe)
if gpe then return end
if OT_fcam and OT_fcamClickTP and input.UserInputType==Enum.UserInputType.MouseButton1 then
local pos=UIS:GetMouseLocation()
local objs=game:GetService("GuiService"):GetGuiObjectsAtPosition(pos.X,pos.Y)
local blocked=false
for _,o in pairs(objs)do if o:IsA("TextButton")or o:IsA("TextBox")or o:IsA("ImageButton")then blocked=true;break end if OT_fcamPart and o==OT_fcamPart then blocked=true;break end end
if not blocked then
pcall(function()
local ray=Cam:ScreenPointToRay(pos.X,pos.Y)
local p=RaycastParams.new()
if LP.Character then p.FilterDescendantsInstances={LP.Character}end
p.FilterType=Enum.RaycastFilterType.Exclude
local r=workspace:Raycast(ray.Origin,ray.Direction*1000,p)
if r and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then
LP.Character.HumanoidRootPart.CFrame=CFrame.new(r.Position+Vector3.new(0,3,0))
logT("FCAM CLICK TP - body teleported to the clicked position",true,Cy)
end
end)
end
end
end)
UIS.InputChanged:Connect(function(i,g)
if not g and i.UserInputType==Enum.UserInputType.MouseWheel and OT_fcam then
OT_flyMult=math.clamp(OT_flyMult+(i.Position.Z>0 and 1 or -1),1,10)
pcall(function() OT_FlyMultLbl.Text="x"..OT_flyMult end)
logT("FCAM fly speed x"..OT_flyMult,true)
end
end)
-- ═══════════════════════════════════════════════════════════════
-- METRO UI ARCHITECTURE (SET tab option) — the WHOLE GUI goes metro:
-- every button is a flat tile, the command list becomes a tile grid,
-- and HOME gets the metro home screen: wide "hello, (username)" tile
-- on top, live command tile grid in the middle, music player tile on
-- the bottom quarter. Toggle METRO: ON/OFF in SET to switch back.
-- ═══════════════════════════════════════════════════════════════
METRO={On=false,Home=nil,Grid=nil,Hello=nil,ReassertClassic=nil,SyncSquare=nil}
do
local MGRAY_D=Color3.fromRGB(28,28,32)
local MINPUT_D=Color3.fromRGB(16,16,20)
local IDLE_D=Color3.fromRGB(205,205,215)
local MGRAY_L=Color3.fromRGB(219,220,228)
local MINPUT_L=Color3.fromRGB(245,245,250)
local IDLE_L=Color3.fromRGB(45,45,54)
local LIGHT_SURF=Color3.fromRGB(236,237,242)
-- variant-aware palette (OT_MetroLight: false = metro-dark, true = metro-light)
local function MT_tileClr() if OT_MetroGlass then return Color3.new(0,0,0) end return OT_MetroLight and MGRAY_L or MGRAY_D end
local function MT_inputClr() if OT_MetroGlass then return Color3.new(0,0,0) end return OT_MetroLight and MINPUT_L or MINPUT_D end
local function MT_txtClr() if OT_MetroGlass then return IDLE_D end return OT_MetroLight and IDLE_L or IDLE_D end
local function MT_tileT() return OT_MetroGlass and 0.5 or 0.22 end
local function MT_surfClr()
    if OT_MetroGlass then
        if OT_bgColor then return OT_bgColor() end
        return Color3.new(0,0,0)
    end
    if OT_MetroLight then
        local ok,v=pcall(function() return OT_bgLum()>0.55 end)
        if ok and v and OT_bgColor then return OT_bgColor() end
        return LIGHT_SURF
    end
    if OT_bgColor then return OT_bgColor() end
    return Color3.new(0,0,0)
end
local MT_RowFix,MT_Corner,MT_SurfFix,MT_AccTiles={},{},{},{}
local MT_MetroSurfSet={}
local MT_DynSurf={}
local BtnMap={}
local MT_TileCmd={}
local MT_NAV={}
local MT_MusicTile=nil
local MetroOn=false
local HomeClassic,MetroHome,MGRID
local MStat,MPlayBtn,MVolBtn,MIdBox
local MT_lastW,MT_lastH=0,0
local refreshMetroGrid,MT_syncSquare
local ClList=Cl and Cl:FindFirstChildOfClass("UIListLayout") or nil
local ClGrid=nil
local MT_INPUT={speed={"speed","speed"},jh={"jh","jumpheight"}}
local MPL={
    {id="rbxasset://sounds/electronicpingshort.wav",name="PING ANTHEM"},
    {id="rbxasset://sounds/uuhhh.mp3",name="OOF CLASSICS"},
    {id="rbxasset://sounds/swoosh.wav",name="SWOOSH WAVES"},
    {id="rbxasset://sounds/impact_water.mp3",name="AQUA IMPACT"},
    {id="rbxasset://sounds/action_jump.mp3",name="JUMPCORE"},
}
local mIdx=1
local mPlaying=false

local function regSurf(o,t) if o then MT_MetroSurfSet[o]=t end end
regSurf(M,0.1) regSurf(Tb,0.1) regSurf(Taskbar,0.1) regSurf(HomeP,0.1)
regSurf(TermP,0.1) regSurf(L1,0.1) regSurf(Bb,0.1) regSurf(Cp,0.1)
regSurf(Tf,0.1) regSurf(ToolsP,0.1) regSurf(SetP,0.1) regSurf(TgtPop,0.1)
regSurf(MgrP,0.1) regSurf(OCPop,0.1) regSurf(MusicP,0.1)

local function flatCorner(c)
    -- Remove corner modifiers entirely rather than merely setting their radius to zero.
    pcall(function() c:Destroy() end)
end
local function flattenCorners(root)
    if not root then return end
    local ok,kids=pcall(function() return root:GetChildren() end)
    if ok and kids then
        for _,c in ipairs(kids) do
            if c:IsA("UICorner") then flatCorner(c) else flattenCorners(c) end
        end
    end
end
-- Remove all existing and newly-added rounded-corner modifiers.
G.DescendantAdded:Connect(function(o)
    if o:IsA("UICorner") then flatCorner(o) end
end)
flattenCorners(G)

-- Keep every taskbar surface at 25% opacity (75% Roblox transparency),
-- including controls and popup group panels, even when themes update their colors.
local function setTaskbarOpacity(o)
    if not o then return end
    if o:IsA("GuiObject") then
        pcall(function() o.BackgroundTransparency=0.75 end)
        o:GetPropertyChangedSignal("BackgroundTransparency"):Connect(function()
            if o.Parent and o.BackgroundTransparency~=0.75 then
                pcall(function() o.BackgroundTransparency=0.75 end)
            end
        end)
    elseif o:IsA("UIStroke") then
        pcall(function() o.Transparency=0.75 end)
        o:GetPropertyChangedSignal("Transparency"):Connect(function()
            if o.Parent and o.Transparency~=0.75 then
                pcall(function() o.Transparency=0.75 end)
            end
        end)
    end
end
setTaskbarOpacity(Taskbar)
for _,o in ipairs(Taskbar:GetDescendants()) do setTaskbarOpacity(o) end
Taskbar.DescendantAdded:Connect(setTaskbarOpacity)
local function refreshMap()
    for k in pairs(BtnMap) do BtnMap[k]=nil end
    pcall(function() for _,b in ipairs(UI.Btns) do BtnMap[b]=true end end)
end

-- per-object metro repaint (driven by OT_applyModePass / frame pass / Q)
function OT_metroOne(o)
    if o:IsA("TextButton") then
        local inTgt=false
        pcall(function() inTgt=(TgtPop~=nil and o:IsDescendantOf(TgtPop)==true) end)
        if inTgt then return end -- TGT popup keeps tgtHL's accent logic
        local tn=MT_TileCmd[o] or (BtnMap[o] and string.gsub(o.Name,"^OTE_","",1) or nil)
        if tn then
            if S.Toggles[tn] then
                o.BackgroundColor3=Rd o.BackgroundTransparency=MT_tileT()
                pcall(function() o.TextColor3=OT_accText() end)
            else
                o.BackgroundColor3=MT_tileClr() o.BackgroundTransparency=MT_tileT()
                pcall(function()
                    local tc=o.TextColor3
                    if OT_MetroLight and not OT_MetroGlass then
                        if OT_lum(tc)>0.6 and not OT_sameC(tc,Rd) then o.TextColor3=IDLE_L end
                    else
                        if OT_lum(tc)<0.35 and not OT_sameC(tc,Rd) then o.TextColor3=IDLE_D end
                    end
                end)
            end
        else
            local bc,bt
            pcall(function() bc=o.BackgroundColor3 bt=o.BackgroundTransparency end)
            bt=bt or 1
            -- state-colored buttons keep their color (colored tiles are metro too)
            if bc~=nil and bt<0.7 and OT_spread(bc)>=0.10 then
                local c=o:FindFirstChildOfClass("UICorner") if c then flatCorner(c) end
                return
            end
            -- invisible click-catchers (player-list rows etc.) must stay invisible
            if bt>=0.95 and (o.Text==nil or o.Text=="") then return end
            o.BackgroundColor3=MT_tileClr() o.BackgroundTransparency=MT_tileT()
            pcall(function()
                local tc=o.TextColor3
                if OT_MetroLight and not OT_MetroGlass then
                    if OT_lum(tc)>0.6 and not OT_sameC(tc,Rd) then o.TextColor3=IDLE_L end
                else
                    if OT_lum(tc)<0.35 and not OT_sameC(tc,Rd) then o.TextColor3=IDLE_D end
                end
            end)
        end
        local c=o:FindFirstChildOfClass("UICorner") if c then flatCorner(c) end
        if BtnMap[o] then
            if MT_RowFix[o]==nil then
                local y,w
                pcall(function() y=o.TextYAlignment w=o.TextWrapped end)
                MT_RowFix[o]={y=y,w=w}
            end
            pcall(function() o.TextYAlignment=Enum.TextYAlignment.Bottom o.TextWrapped=true end)
            OT_RowPads=OT_RowPads or {}
            local p=OT_RowPads[o]
            if not p then
                p=Instance.new("UIPadding") p.Name="OTE_RowPad"
                p.PaddingLeft=UDim.new(0,5) p.PaddingBottom=UDim.new(0,4)
                p.PaddingTop=UDim.new(0,3) p.PaddingRight=UDim.new(0,4)
                p.Parent=o
                OT_RowPads[o]=p
            end
        end
        return
    end
    if o:IsA("TextBox") then
        pcall(function()
            o.BackgroundColor3=MT_inputClr() o.BackgroundTransparency=OT_MetroGlass and 0.35 or 0
            local c=o:FindFirstChildOfClass("UICorner") if c then flatCorner(c) end
        end)
        return
    end
    if o:IsA("Frame") and MT_MetroSurfSet[o]~=nil then
        if MT_SurfFix[o]==nil then
            local c,t
            pcall(function() c=o.BackgroundColor3 t=o.BackgroundTransparency end)
            MT_SurfFix[o]={c=c,t=t}
        end
        pcall(function()
            o.BackgroundColor3=MT_surfClr()
            o.BackgroundTransparency=math.max(MT_MetroSurfSet[o] or 0,OT_MetroGlass and 0.45 or 0)
        end)
        return
    end
end

function OT_applyMetroPass()
    refreshMap()
    flattenCorners(G)
    OT_walk(function(o)
        pcall(function()
            if o:IsA("TextLabel") then
                if OT_MetroLight and OT_lightOne then OT_lightOne(o) else OT_darkOne(o) end
            else OT_metroOne(o) end
        end)
    end)
    for o,_ in pairs(MT_AccTiles) do
        pcall(function() o.BackgroundColor3=Rd o.BackgroundTransparency=OT_MetroGlass and 0.35 or 0.05 o.TextColor3=OT_accText() end)
    end
    pcall(function() if MT_syncSquare then MT_syncSquare() end end)
end

-- ---- CMDS list -> tile grid ("if it is a list make it a tile grid") ----
-- square the CMDS tab tile grid (4 columns, clamped) - callable on its own
local function MT_syncCmdsGrid()
    pcall(function()
        if ClGrid then
            local okC,CW=pcall(function() return Cl.AbsoluteSize.X end)
            if okC and CW and CW>0 then
                local GG=8
                local cw2=math.floor((CW-3*GG)/4)
                if cw2>150 then cw2=150 end
                if cw2<70 then cw2=70 end
                ClGrid.CellSize=UDim2.new(0,cw2,0,cw2)
                ClGrid.CellPadding=UDim2.new(0,GG,0,GG)
            end
        end
    end)
end
local function setCmdsGrid(on)
    if not Cl then return end
    if on then
        if ClList then ClList.Enabled=false end
        if not ClGrid then
            ClGrid=Instance.new("UIGridLayout")
            ClGrid.Name="OTE_CmdListGrid"
            ClGrid.CellSize=UDim2.new(0.25,-8,0,90)
            ClGrid.CellPadding=UDim2.new(0,8,0,8)
            ClGrid.SortOrder=Enum.SortOrder.LayoutOrder
            ClGrid.Parent=Cl
        end
        ClGrid.Enabled=true
        MT_syncCmdsGrid()
    else
        if ClGrid then ClGrid.Enabled=false end
        if ClList then ClList.Enabled=true end
    end
end

-- ---- metro music engine (shares MSnd + S.vol with the classic player) ----
local function setMStat(txt) if MStat then pcall(function() MStat.Text=txt end) end end
local function mMark()
    if MPlayBtn then pcall(function() MPlayBtn.Text=mPlaying and "PAUSE" or "PLAY" end) end
end
local function mLoad(i,autoplay)
    local n=#MPL if n==0 then return end
    mIdx=((i-1)%n)+1
    local tr=MPL[mIdx]
    pcall(function()
        MSnd:Stop()
        MSnd.SoundId=tr.id
        MSnd.Looped=true
        MSnd.Volume=S.vol or 0.5
    end)
    mPlaying=autoplay and true or false
    if mPlaying then pcall(function() MSnd:Play() end) end
    mMark()
    setMStat((mPlaying and "PLAYING  " or "LOADED  ")..tr.name)
end
local function mToggle()
    if mPlaying then
        pcall(function() MSnd:Pause() end)
        mPlaying=false
        mMark()
        setMStat("PAUSED")
    else
        pcall(function()
            if MSnd.SoundId==nil or MSnd.SoundId=="" then
                MSnd.SoundId=MPL[mIdx].id MSnd.Looped=true MSnd.Volume=S.vol or 0.5
            end
            MSnd:Play()
        end)
        mPlaying=true
        mMark()
        setMStat("PLAYING  "..(MPL[mIdx] and MPL[mIdx].name or "CUSTOM"))
    end
end
local function mStop()
    pcall(function() MSnd:Stop() end)
    mPlaying=false
    mMark()
    setMStat("STOPPED")
end
local function mVol()
    S.vol=(S.vol or 0.5)>=1 and 0.1 or math.min((S.vol or 0.5)+0.1,1)
    pcall(function() MSnd.Volume=S.vol end)
    if MVolBtn then pcall(function() MVolBtn.Text="VOL "..math.floor((S.vol or 0.5)*100+0.5).."%" end) end
    setMStat("VOLUME "..math.floor((S.vol or 0.5)*100+0.5).."%")
end
local function mCustom()
    local txt=(MIdBox and MIdBox.Text) or ""
    local id=tonumber((tostring(txt):gsub("^rbxassetid://",""):gsub("%D","")))
    if id and id>0 then
        pcall(function()
            MSnd:Stop()
            MSnd.SoundId="rbxassetid://"..id
            MSnd.Looped=true
            MSnd.Volume=S.vol or 0.5
            MSnd:Play()
        end)
        mPlaying=true
        mMark()
        setMStat("PLAYING  CUSTOM #"..id)
        logT("Metro music -> custom #"..id,true,Cy)
    else
        logT("Bad sound id (paste numbers or rbxassetid://..)",false)
    end
end

-- ---- command tile actions (same routes as the CMDS list rows) ----
local function runTile(name,tile)
    local info=Cmds[name:lower()]
    if not info then return end
    if S.build and info.code and Tp and Tp(tile) then
        for i,v in pairs(S.CustomScripts) do
            if v.name==name then table.remove(S.CustomScripts,i) break end
        end
        Cmds[name:lower()]=nil
        pcall(function() TT[tile]=nil end)
        for i,b in pairs(UI.Btns) do
            if ISO21_realOf(b)=="OTE_"..name then b:Destroy() table.remove(UI.Btns,i) break end
        end
        for i,b in pairs(UI.CustomBtns) do
            if ISO21_realOf(b)=="OTE_"..name then table.remove(UI.CustomBtns,i) break end
        end
        refreshMetroGrid()
        logT("Deleted: "..name,nil,Yl)
        return
    end
    if info.code then
        local s=OC_run(name,function() loadstring(info.code)() end)
        logT(name,s)
    elseif info.cb then
        S.Toggles[name]=not S.Toggles[name]
        local s=OC_runToggle(name,info.cb,name)
        logT(name,s)
        Sv()
        pcall(function()
            if tile then
                tile.BackgroundColor3=S.Toggles[name] and Rd or MT_tileClr()
                tile.TextColor3=S.Toggles[name] and OT_accText() or tile.TextColor3
            end
            ISO21_eachReal("OTE_"..name,function(b)
                if S.Toggles[name] then
                    b.BackgroundColor3=Rd b.BackgroundTransparency=0 b.TextColor3=OT_accText()
                else
                    b.BackgroundColor3=Color3.new(0,0,0) b.BackgroundTransparency=0.35
                    b.TextColor3=Color3.fromRGB(120,120,140)
                end
            end)
        end)
    else
        local pk=MT_INPUT[name:lower()]
        if pk then
            S.pendingCmd=pk[1]
            pcall(function() if Ti then Ti.Text=pk[2].." " end end)
            switchP("term")
            pcall(function() if Ti then Ti:CaptureFocus() end end)
            logT("Enter number for "..name,nil,Cy)
        else
            logT("No action bound for "..name,false)
        end
    end
end

refreshMetroGrid=function()
    if not (MetroHome and MGRID) then return end
    pcall(function()
        for _,c in pairs(MGRID:GetChildren()) do
            if c:IsA("TextButton") then c:Destroy() end
        end
    end)
    MT_TileCmd={}
    local i=0
    pcall(function()
        for _,row in ipairs(UI.Btns) do
            local nm=string.gsub(row.Name,"^OTE_","",1)
            if nm and Cmds[nm:lower()] then
                i=i+1
                local info=Cmds[nm:lower()]
                local label=nm
                if info.d=="[CUSTOM]" then
                    for _,v in ipairs(S.CustomScripts) do
                        if v.name==nm then
                            label=(v.realName and #v.realName>0) and v.realName or nm
                            break
                        end
                    end
                end
                local t=Q("TextButton",MGRID,{Name=nm,Text=label,Font=Enum.Font.SourceSans,TextSize=10,TextWrapped=true,TextXAlignment="Left",TextYAlignment="Bottom",BackgroundColor3=MT_tileClr(),BackgroundTransparency=0,TextColor3=MT_txtClr(),BorderSizePixel=0,AutoButtonColor=false,LayoutOrder=i,ZIndex=1})
                local p=Instance.new("UIPadding")
                p.Name="OTE_TilePad"
                p.PaddingLeft=UDim.new(0,5) p.PaddingBottom=UDim.new(0,4)
                p.PaddingTop=UDim.new(0,3) p.PaddingRight=UDim.new(0,4)
                p.Parent=t
                MT_TileCmd[t]=nm
                t.MouseButton1Click:Connect(function() runTile(nm,t) end)
            end
        end
    end)
end

-- ---- metro home screen: hello tile / square nav tiles / cmd tile grid / music tile ----
local function buildMetroHome()
    if MetroHome then MetroHome:Destroy() MetroHome=nil end
    for _,o in ipairs(MT_DynSurf) do MT_MetroSurfSet[o]=nil end
    MT_DynSurf={}
    MT_AccTiles={}
    MT_NAV={}
    MT_MusicTile=nil
    -- spacing constants: outer margin + gutter between tiles
    local MG=10
    local GG=8
    MetroHome=Q("Frame",HomeP,{Name="OTE_MetroHome",Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,BorderSizePixel=0,Visible=false})
    -- hello tile / nav tiles / music tile are GONE: the command tile grid
    -- covers the WHOLE metro home (greeting lives on the window title bar,
    -- the music player is its own window, panels launch from the taskbar)
    METRO.Hello=nil
    -- COMMAND TILE GRID (the whole panel, perfectly square cells)
    MGRID=Q("ScrollingFrame",MetroHome,{Name="OTE_CmdGrid",Size=UDim2.new(1,-2*MG,1,-2*MG),Position=UDim2.new(0,MG,0,MG),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.08,BorderSizePixel=0,ScrollBarThickness=3,ScrollBarImageColor3=DRd,CanvasSize=UDim2.new(0,0,0,0),AutomaticCanvasSize="Y"})
    MT_MetroSurfSet[MGRID]=0.08; table.insert(MT_DynSurf,MGRID)
    local gl=Instance.new("UIGridLayout")
    gl.Name="OTE_CmdGridLayout"
    gl.CellSize=UDim2.new(0,56,0,56) -- smaller metro command tiles
    gl.CellPadding=UDim2.new(0,GG,0,GG)
    gl.SortOrder=Enum.SortOrder.LayoutOrder
    gl.Parent=MGRID
    Q("UIPadding",MGRID,{Name="OTE_CmdGridPad",PaddingLeft=UDim.new(0,4),PaddingRight=UDim.new(0,4),PaddingTop=UDim.new(0,4),PaddingBottom=UDim.new(0,4)})
    METRO.Grid=MGRID
    METRO.Home=MetroHome
    refreshMetroGrid()
    pcall(MT_syncSquare)
end

-- perfectly-square geometry: nav tiles + grid cells + music tile recompute from
-- the real panel size (also fires on AbsoluteSize changes and every metro pass)
MT_syncSquare=function()
    if not MetroOn or not MetroHome then return end
    local okW,W=pcall(function() return HomeP.AbsoluteSize.X end)
    local okH,H=pcall(function() return HomeP.AbsoluteSize.Y end)
    if not okW or not okH or not W or not H or W<=0 or H<=0 then return end
    if W==MT_lastW and H==MT_lastH then return end
    MT_lastW,MT_lastH=W,H
    local MG=10
    local GG=8
    -- the grid IS the metro home now (no hello / nav / music tiles to dodge)
    pcall(function()
        if MGRID then
            MGRID.Position=UDim2.new(0,MG,0,MG)
            MGRID.Size=UDim2.new(1,-2*MG,1,-2*MG)
            local g=MGRID:FindFirstChildOfClass("UIGridLayout")
            if g then
                local cw=math.floor((W-2*MG-8-7*GG)/8) -- 8 columns of smaller tiles
                if cw<30 then cw=30 end
                g.CellSize=UDim2.new(0,cw,0,cw)
                g.CellPadding=UDim2.new(0,GG,0,GG)
            end
        end
    end)
    -- CMDS tab tile grid: square cells too (4 columns, clamped)
    MT_syncCmdsGrid()
end
METRO.SyncSquare=MT_syncSquare

function OT_metroSetVariant(light)
    OT_MetroLight=light and true or false
    OT_MetroGlass=false
    if OT_applyMetroPass then pcall(OT_applyMetroPass) end
    logT("METRO palette -> "..(OT_MetroLight and "LIGHT" or "DARK"),true,Cy)
end
OT_metroRepaintSurfaces=OT_metroSetVariant
function OT_metroSetGlass(on)
    OT_MetroGlass=on and true or false
    if OT_applyMetroPass then pcall(OT_applyMetroPass) end
    logT("METRO palette -> "..(OT_MetroGlass and "GLASS" or (OT_MetroLight and "LIGHT" or "DARK")),true,Cy)
end

function OT_metroEnable()
    if MetroOn then return end
    MetroOn=true
    METRO.On=true
    OT_MetroGlass=(S.lastBase=="translucent") and true or false
    if OT_MetroGlass then logT("METRO-GLASS: frosted tiles on translucent base",true,Cy) end
    if HomeP then
        if not HomeClassic then
            HomeClassic=Q("Frame",HomeP,{Name="OTE_ClassicHome",Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,BorderSizePixel=0})
            local kids={}
            for _,c in ipairs(HomeP:GetChildren()) do
                if c~=HomeClassic then table.insert(kids,c) end
            end
            for _,c in ipairs(kids) do pcall(function() c.Parent=HomeClassic end) end
        end
        HomeClassic.Visible=false
        buildMetroHome()
        if MetroHome then MetroHome.Visible=true end
        pcall(MT_syncSquare)
    end
    setCmdsGrid(true)
    if switchP then pcall(switchP,"home") end
end

function OT_metroDisable()
    if not MetroOn then return end
    MetroOn=false
    METRO.On=false
    setCmdsGrid(false)
    if MetroHome then MetroHome:Destroy() MetroHome=nil end
    MGRID=nil MStat=nil MPlayBtn=nil MVolBtn=nil MIdBox=nil
    METRO.Home=nil METRO.Grid=nil METRO.Hello=nil
    MT_AccTiles={} MT_TileCmd={} MT_NAV={} MT_MusicTile=nil
    MT_lastW,MT_lastH=0,0
    if HomeClassic then HomeClassic.Visible=true end
    for o,d in pairs(MT_RowFix) do
        pcall(function()
            o.TextYAlignment=d.y or Enum.TextYAlignment.Center
            if d.w~=nil then o.TextWrapped=d.w end
            local p=OT_RowPads and OT_RowPads[o] if p then p:Destroy() OT_RowPads[o]=nil end
        end)
    end
    MT_RowFix={}
    for c,r in pairs(MT_Corner) do pcall(function() c.CornerRadius=r end) end
    MT_Corner={}
    for o,d in pairs(MT_SurfFix) do
        pcall(function()
            if d.c then o.BackgroundColor3=d.c end
            if d.t then o.BackgroundTransparency=d.t end
        end)
    end
    MT_SurfFix={}
end

-- re-assert classic home (called by OT_setBase after leaving metro - belt and braces)
METRO.ReassertClassic=function()
    if MetroOn then return end
    pcall(function() setCmdsGrid(false) end)
    pcall(function() if MetroHome then MetroHome:Destroy() MetroHome=nil end end)
    pcall(function() if HomeClassic then HomeClassic.Visible=true end end)
end
-- live geometry: re-square the home when the panel size changes
pcall(function()
    HomeP:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() pcall(MT_syncSquare) end)
end)

-- rebuild the metro grid whenever the home tab is opened (picks up new custom cmds)
if switchP then
    local oSW=switchP
    switchP=function(p)
        oSW(p)
        pcall(function() if MetroOn and p=="home" and MGRID then refreshMetroGrid() end end)
    end
end
-- custom scripts added from the clipboard land as metro tiles too
if createCustomBtn then
    local oCCB=createCustomBtn
    createCustomBtn=function(...)
        local r={oCCB(...)}
        pcall(function() if MetroOn and MGRID then refreshMetroGrid() end end)
        pcall(function() if OT_cpRefreshGrid then OT_cpRefreshGrid() end end)
        return unpack(r)
    end
end
end
-- ═══════════ ISOLATION V2.1 — THE 3 ISOLATION ENGINES ═══════════
-- Three interchangeable engine coroutines each own one duty slot; a watchdog
-- force-runs a stalled duty and rotates it onto the healthiest engine. All
-- timing is OT_loopWait (Heartbeat-free), periods carry +/-15% jitter so no
-- fixed cadence is fingerprintable, and _G.__ISO21_HOLD (set by the test
-- harness) pauses all three without stopping them.
function OT_cipherTick() -- CIPHER: re-encrypt every GUI name with a fresh key
    local key=tostring(tick()).."|"..tostring(math.random())
    for i=#ISO21.reg,1,-1 do
        local r=ISO21.reg[i]
        local inst=r.inst
        local alive=false
        pcall(function() alive=inst.Parent~=nil and inst:IsDescendantOf(G) end)
        if not alive then
            table.remove(ISO21.reg,i)
            if r.top then for j=1,#ISO21.top do if ISO21.top[j]==r then table.remove(ISO21.top,j) break end end end
            ISO21.rec[inst]=nil
            if ISO21.byReal[r.real]==inst then ISO21.byReal[r.real]=nil end
            ISO21.pub[inst]=nil
        else
            ISO21._ctr=ISO21._ctr+1
            local nm=OT_ciphName(key,ISO21._ctr)
            pcall(function() inst.Name=nm end)
            ISO21.pub[inst]=nm
        end
    end
end
function OT_vaultAudit() -- VAULT: move everything out of metatables (flatten + strip)
    local tabs={ISO21,ISO21.rec,ISO21.byReal,ISO21.pub,S,UI,Cmds,TT,OT_MinTargets,OT_MinBtns,OT_GroupPanels}
    if OT_RowPads then tabs[#tabs+1]=OT_RowPads end
    for _,t in ipairs(tabs) do
        if type(t)=="table" then
            local mt=getmetatable(t)
            if mt then
                if type(mt)=="table" and type(mt.__index)=="table" then
                    for k,v in pairs(mt.__index) do if rawget(t,k)==nil then t[k]=v end end
                end
                pcall(function() setmetatable(t,nil) end)
            end
        end
    end
end
function OT_ghostTick() -- GHOST: move every top-level GUI 3x per second around its home
    local amp=ISO21.amp or 3
    for i=1,#ISO21.top do
        local r=ISO21.top[i]
        if r.home and r.inst.Parent then
            local jx=math.random(-amp,amp) local jy=math.random(-amp,amp)
            pcall(function() r.inst.Position=UDim2.new(r.home.X.Scale,r.home.X.Offset+jx,r.home.Y.Scale,r.home.Y.Offset+jy) end)
        end
    end
end
ISO21.dutyFn={
    CIPHER=function() if ISO21.on and not _G.__ISO21_HOLD then OT_cipherTick() end end,
    VAULT=function() if ISO21.on and not _G.__ISO21_HOLD then OT_vaultAudit() end end,
    GHOST=function() if ISO21.on and not _G.__ISO21_HOLD then OT_ghostTick() end end,
}
ISO21.period={CIPHER=1.0,VAULT=0.5,GHOST=0.333}
ISO21.stamp={CIPHER=0,VAULT=0,GHOST=0}
ISO21.duty={"CIPHER","VAULT","GHOST"}
for _ei=1,3 do -- THE 3 ISOLATION ENGINES: any engine can run any duty
    task.spawn(function()
        while not ISO_DEAD do
            local d=ISO21.duty[_ei]
            pcall(ISO21.dutyFn[d])
            ISO21.stamp[d]=tick()
            OT_loopWait(ISO21.period[d]*(0.85+math.random()*0.3))
        end
    end)
end
task.spawn(function() -- watchdog: revives stalled duties, rotates them between engines
    while not ISO_DEAD do
        OT_loopWait(2)
        if ISO21.on then
            for _,d in ipairs(ISO21.duty) do
                if tick()-ISO21.stamp[d]>ISO21.period[d]*4 then
                    if not _G.__ISO21_HOLD then pcall(ISO21.dutyFn[d]) end
                    ISO21.stamp[d]=tick()
                end
            end
        end
    end
end)

end)()
-- ═══════════════════════════════════════════════════════════════
-- PERFORMANCE MODE (SET tab / terminal 'perf') — FPS boost for the game ONLY:
-- strips shaders (post effects + shadows), textures (decals, mesh textures,
-- SurfaceAppearance = normal-map model smoothing) and forces flat cheap
-- materials. Our own GUI and Roblox system UI are never touched.
-- Toggle again to restore everything from the snapshot.
-- ═══════════════════════════════════════════════════════════════
do
local PERF_Snap={}
local PERF_Stash={}
local PERF_Conn=nil
local PERF_On=false
local FX_CLASSES={BloomEffect=true,SunRaysEffect=true,ColorCorrectionEffect=true,DepthOfFieldEffect=true,BlurEffect=true,Atmosphere=true}
local EMITTERS={ParticleEmitter=true,Trail=true,Beam=true,Smoke=true,Fire=true,Sparkles=true}
local function ourGui(o) local ok,r=pcall(function() return o:IsDescendantOf(G) end) return ok and r or false end
local function snap(o,vals) table.insert(PERF_Snap,{o=o,vals=vals}) end
local function stripOne(o,noSnap)
    if ourGui(o) then return end
    pcall(function()
        local cls=o.ClassName
        if FX_CLASSES[cls] or EMITTERS[cls] or cls=="Highlight" then
            local ok,en=pcall(function() return o.Enabled end)
            if ok then
                if not noSnap then snap(o,{Enabled=en}) end
                o.Enabled=false
            end
        elseif cls=="Decal" or cls=="Texture" then
            if not noSnap then snap(o,{Transparency=o.Transparency}) end
            o.Transparency=1
        elseif cls=="SurfaceAppearance" then
            -- SurfaceAppearance carries normal/roughness maps = the model's smoothing
            if not noSnap then table.insert(PERF_Stash,{o=o,parent=o.Parent}) end
            o.Parent=nil
        elseif cls=="MeshPart" then
            if not noSnap then snap(o,{TextureID=o.TextureID,Material=o.Material,CastShadow=o.CastShadow}) end
            o.TextureID=""
            o.Material=Enum.Material.SmoothPlastic
            pcall(function() o.CastShadow=false end)
            pcall(function() o.RenderFidelity=Enum.RenderFidelity.Performance end)
        elseif cls=="UnionOperation" then
            if not noSnap then snap(o,{Material=o.Material,CastShadow=o.CastShadow}) end
            o.Material=Enum.Material.SmoothPlastic
            pcall(function() o.CastShadow=false end)
            pcall(function() o.RenderFidelity=Enum.RenderFidelity.Performance end)
        elseif o:IsA("BasePart") then
            if not noSnap then snap(o,{Material=o.Material,Reflectance=o.Reflectance,CastShadow=o.CastShadow}) end
            o.Material=Enum.Material.SmoothPlastic
            o.Reflectance=0
            pcall(function() o.CastShadow=false end)
        end
    end)
end
local function perfOn()
    PERF_Snap={}
    PERF_Stash={}
    -- lighting = the shader pipeline
    pcall(function()
        local L=game:GetService("Lighting")
        if L then
            snap(L,{GlobalShadows=L.GlobalShadows,EnvironmentDiffuseScale=L.EnvironmentDiffuseScale,EnvironmentSpecularScale=L.EnvironmentSpecularScale,ShadowSoftness=L.ShadowSoftness})
            L.GlobalShadows=false
            pcall(function() L.EnvironmentDiffuseScale=0 end)
            pcall(function() L.EnvironmentSpecularScale=0 end)
            pcall(function() L.ShadowSoftness=0 end)
            for _,e in ipairs(L:GetChildren()) do stripOne(e,false) end
        end
    end)
    pcall(function()
        if Cam then for _,e in ipairs(Cam:GetChildren()) do stripOne(e,false) end end
    end)
    pcall(function()
        local T=workspace:FindFirstChildOfClass("Terrain")
        if T then
            snap(T,{Decoration=T.Decoration,WaterWaveSize=T.WaterWaveSize,WaterWaveSpeed=T.WaterWaveSpeed,WaterReflectance=T.WaterReflectance,WaterTransparency=T.WaterTransparency})
            T.Decoration=false
            pcall(function() T.WaterWaveSize=0 end)
            pcall(function() T.WaterWaveSpeed=0 end)
            pcall(function() T.WaterReflectance=0 end)
            pcall(function() T.WaterTransparency=1 end)
        end
    end)
    -- the whole world: parts, meshes, decals, emitters
    pcall(function()
        for _,o in ipairs(workspace:GetDescendants()) do stripOne(o,false) end
    end)
    -- anything streamed in while the mode is on gets stripped too
    pcall(function()
        PERF_Conn=workspace.DescendantAdded:Connect(function(o) stripOne(o,true) end)
    end)
    PERF_On=true
    logT("PERFORMANCE ON - shaders/textures/model smoothing stripped (toggle again to restore)",true,Gr)
end
local function perfOff()
    pcall(function() if PERF_Conn then PERF_Conn:Disconnect() PERF_Conn=nil end end)
    for i=#PERF_Snap,1,-1 do
        local e=PERF_Snap[i]
        pcall(function()
            for k,v in pairs(e.vals) do e.o[k]=v end
        end)
    end
    for _,e in ipairs(PERF_Stash) do
        pcall(function() if e.o then e.o.Parent=e.parent end end)
    end
    PERF_Snap={}
    PERF_Stash={}
    PERF_On=false
    logT("PERFORMANCE OFF - full graphics restored",true,Gr)
end
function OT_perfToggle()
    if PERF_On then perfOff() else perfOn() end
    pcall(function()
        if PerfBtn then
            PerfBtn.Text="PERFORMANCE: "..(PERF_On and "ON" or "OFF")
            PerfBtn.BackgroundColor3=PERF_On and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
        end
        if PerfStat then
            PerfStat.Text=PERF_On and "ON - shadows/effects/textures/smoothing stripped"
                or "OFF - full graphics"
        end
    end)
    return PERF_On
end
function OT_perfIsOn() return PERF_On end
end
-- everything is registered now: fill the CONTROL PANEL command tiles + squares
pcall(function() if OT_cpRefreshGrid then OT_cpRefreshGrid() end end)
pcall(function() if OT_cpSync then OT_cpSync() end end)
task.spawn(function()task.wait(1.5)pcall(function()logT("ISOLATION V2.1: "..tostring(ISO_MODE).." - 3 isolation engines ON (GUI names encrypted every second, GUIs moved 3x/sec, zero hooks)"..(ISO_IDLE and " + idle keep-alive ON"or""),true,Cy)end)end)

-- ═══════════════════════════════════════════════════════════════
-- SHUT DOWN (SETTINGS button): closes ONLY what belongs to this suite.
-- 1) the DEAD flag makes every background loop bail out on the next tick
-- 2) the command manager stops every RUNNING task (their stop fns restore
--    fly / fcam / spectator / esp / boost ... exactly like the stop buttons)
-- 3) every remaining toggle is flipped OFF through its own callback
-- 4) the stats pins are released - each pin's own stop fn restores its stat
--    (no global 16/50/196.2 reset: shut down only closes its OWN commands)
-- 5) ISOLATION V2.1 wipes: engines stop, every GUI name is restored to its
--    real name, the manifest + the re-execution handle are cleared
-- 6) the whole own GUI (taskbar, windows, popups, hub) is destroyed - nothing
--    left behind; foreign GUIs inside the isolation layer always survive
-- ═══════════════════════════════════════════════════════════════
function OT_shutdown()
    ISO_DEAD=true -- every loop checks this first: engine stops
    pcall(function() if OC_stopAll then OC_stopAll() end end) -- stop tracked tasks
    pcall(function() if OT_flySet then OT_flySet(false) end end) -- direct off-switches
    pcall(function() if OT_fcamSet then OT_fcamSet(false) end end)
    pcall(function() if OT_specStop then OT_specStop(true) end end)
    pcall(function() if OT_espConn then OT_espConn:Disconnect() OT_espConn=nil end end)
    for n,v in pairs(S.Toggles) do -- every remaining toggle OFF via its own callback
        if v then
            local info=Cmds[tostring(n):lower()]
            if info and info.cb then
                S.Toggles[n]=false
                pcall(info.cb)
            end
        end
    end
    pcall(function() OT_statPin.sp=nil OT_statPin.jp=nil OT_statPin.gv=nil end) -- stats pins cleared (each pin's stop fn already restored its stat)
    ISO_IDLE=false -- idle keep-alive disarmed with the rest of the suite
    pcall(function() ISO21_wipe() end) -- ISOLATION V2.1 down: engines stop, real names restored, manifest + re-exec handle cleared
    logT("SHUT DOWN: every command stopped - 9K9W SPECIALS 2.s.1 killed.",true)
    pcall(function() if G then G:Destroy() end end) -- the own UI goes away
    -- the isolation CONTAINER itself (gethui / CoreGui) is SHARED with every
    -- other script: it is NEVER destroyed. Shutdown only lifts this suite's
    -- own traces (TE_OMEGA / TE_GEN3 / TE_EXTRAS) out of the layer, so foreign
    -- GUIs that were swept in for hiding always survive.
    pcall(function()
        local iso=ISO
        if iso then
            for _,g in pairs(iso:GetChildren()) do
                pcall(function()
                    local nm=tostring(g.Name)
                    if nm:find("TE_OMEGA")or nm:find("TE_GEN3")or nm:find("TE_EXTRAS")then g:Destroy() end
                end)
            end
        end
    end)
    pcall(function()
        for _,g in pairs(game.CoreGui:GetChildren()) do
            pcall(function()
                local nm=tostring(g.Name)
                if nm:find("TE_OMEGA")or nm:find("TE_GEN3")or nm:find("TE_EXTRAS")then g:Destroy() end
            end)
        end
    end)
end
