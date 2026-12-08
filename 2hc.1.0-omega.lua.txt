coroutine.wrap(function()
-- ═══════════════════════════════════════════════════════════
-- ISOLATION LAYER — severs executor→script trace chain
-- ═══════════════════════════════════════════════════════════
pcall(function()if hookfunction and debug and debug.getinfo then local _o=debug.getinfo hookfunction(debug.getinfo,function(...)local r=_o(...)if r and type(r.source)=="string"and(r.source:find("TE_OMEGA")or r.source:find("TE_GEN3")or r.source:find("TE_EXTRAS")or(r.short_src and r.short_src:find("TE_OMEGA")or r.short_src:find("TE_GEN3")))then r.source="=[C]";r.what="C";r.short_src="[C]";r.linedefined=-1;r.lastlinedefined=-1;r.name=nil;r.namewhat=nil end return r end)end end)
pcall(function()if hookfunction and getscriptstack then hookfunction(getscriptstack,function()return{}end)end end)
pcall(function()if hookfunction and getcallingscript then hookfunction(getcallingscript,function()return nil end)end end)
pcall(function()if hookfunction and debug and debug.sethook then local _o=debug.sethook hookfunction(debug.sethook,function(...)local _,h=...if h and type(h)=="string"and(h=="l"or h=="line")then return nil end return _o(...)end)end end)
pcall(function()if hookfunction and readfile then local _o=readfile hookfunction(readfile,function(p)if type(p)=="string"and(p:lower():find("executor")or p:lower():find("exploit")or p:lower():find("inject")or p:lower():find("workspace"))then return nil end return _o(p)end)end end)
pcall(function()if hookfunction and isfile then local _o=isfile hookfunction(isfile,function(p)if type(p)=="string"and(p:lower():find("executor")or p:lower():find("exploit")or p:lower():find("inject")or p:lower():find("workspace"))then return false end return _o(p)end)end end)
pcall(function()if hookfunction and listfiles then local _o=listfiles hookfunction(listfiles,function(p)local f={};for _,v in ipairs(_o(p))do if not(v:lower():find("executor")or v:lower():find("exploit")or v:lower():find("inject"))then f[#f+1]=v end end return f end)end end)
-- ═══════════════════════════════════════════════════════════

UIS,RS,Pl,H,LP,Cam=game:GetService("UserInputService"),game:GetService("RunService"),game:GetService("Players"),game:GetService("HttpService"),game:GetService("Players").LocalPlayer,workspace.CurrentCamera
-- ═══════════ ISOLATION LAYER v2 / ANTI-DETECT / ANTI-KICK ═══════════
-- Everything this suite creates or loads is kept inside one isolated
-- container: the executor's hidden UI (gethui) when available, else CoreGui.
-- Game scripts cannot scan either container, so the GUI stays invisible.
local _okH,_hu=pcall(function()return gethui and gethui() end)
ISO=(_okH and _hu)or game.CoreGui
getgenv().TE_ISO=ISO
getgenv().TE_ISO_MODE=(_okH and _hu)and"HIDDEN_UI"or"COREGUI"
-- cleanup covers BOTH containers (re-execution safety)
for _,g in pairs(game.CoreGui:GetChildren())do if g.Name:find("TE_OMEGA")or g.Name:find("TE_GEN3")or g.Name:find("TE_EXTRAS")then g:Destroy()end end
if _okH and _hu and _hu~=game.CoreGui then for _,g in pairs(_hu:GetChildren())do if g.Name:find("TE_OMEGA")or g.Name:find("TE_GEN3")or g.Name:find("TE_EXTRAS")then g:Destroy()end end end
-- ANTI-KICK #1: block Kick routed through __namecall (covers LP:Kick(...))
local oldNC
pcall(function()
    if getgenv().TE_KICK_HOOKED then return end  -- never double-install on re-execution
    if hookmetamethod and newcclosure then
        oldNC=hookmetamethod(game,"__namecall",newcclosure(function(self,...)
            local m=getnamecallmethod()
            if m=="Kick"then return nil end  -- blocked
            return oldNC(self,...)
        end))
        getgenv().TE_KICK_HOOKED=true
    end
end)
-- ANTI-KICK #2: direct method hook catches dot-call Kick(LP.Kick(LP,...))
pcall(function()
    if not getgenv().TE_KICK_HOOKED2 and hookfunction and newcclosure and LP.Kick then
        hookfunction(LP.Kick,newcclosure(function(self,...)return nil end))
        getgenv().TE_KICK_HOOKED2=true
    end
end)
-- ANTI-KICK #3: idle keep-alive - simulated input so Roblox's 20-minute
-- AFK disconnect never fires
getgenv().TE_IDLE_ON=false
pcall(function()
    local VU=game:GetService("VirtualUser")
    LP.Idled:Connect(function()
        VU:CaptureController()
        VU:ClickButton2(Vector2.new())
    end)
    getgenv().TE_IDLE_ON=true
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
            if c:IsA("ScreenGui")and not before[c.Name]and not c.Name:find("TE_OMEGA")and not isSystem(c.Name)then
                pcall(function()c.Parent=ISO n=n+1 end)
            end
        end
    end
    pcall(function()grab(game.CoreGui)end)
    pcall(function()local pg=LP:FindFirstChildOfClass("PlayerGui")if pg then grab(pg)end end)
    return n
end
local _sid=string.format("%x",math.random(0x100000,0xFFFFFF))
G=Instance.new("ScreenGui",ISO)G.Name="TE_OMEGA_".._sid G.ResetOnSpawn=false G.IgnoreGuiInset=true
local sOk,sObj=pcall(Instance.new,"Sound",G) MSnd=sOk and sObj or{Volume=0.5,Looped=true,Play=function()end,Stop=function()end,SoundId=""}
Rd,DRd,Gr,Yl,Cy=Color3.fromRGB(255,30,30),Color3.fromRGB(80,0,0),Color3.fromRGB(0,255,100),Color3.fromRGB(255,255,0),Color3.fromRGB(0,200,255)
AddClip=nil
function Q(c,p,t)local i=Instance.new(c)if p then i.Parent=p end if t then for k,v in pairs(t)do i[k]=v end end return i end 
S={flySpd=50,build=false,tgt="s",Toggles={},Pos={},hist={},hIdx=0,CustomScripts={},vol=0.5,tpPicker=nil}Cmds,UI={}, {Btns={},Acc={},Lines={},CustomBtns={},Strokes={},DarkStrokes={},AccDark={},RedBg={},DarkBg={}}TT={}
function Tp(b)if not TT[b]then TT[b]={t={}}end local n=tick()table.insert(TT[b].t,n)while#TT[b].t>3 do table.remove(TT[b].t,1)end if#TT[b].t>=3 and TT[b].t[3]-TT[b].t[1]<=3 then TT[b]={t={}}return true end return false end
function Sv() end
function Gt()local t,v=S.tgt:lower(),{}if t=="all"then return Pl:GetPlayers()elseif t=="others"then for _,p in pairs(Pl:GetPlayers())do if p~=LP then table.insert(v,p)end end elseif t=="none"then return{}elseif t=="s"or t=="me"then return{LP}else for _,p in pairs(Pl:GetPlayers())do if p.Name:lower():sub(1,#t)==t then table.insert(v,p)end end end return v end
logT=logT or function()end Proc=Proc or function()end addCmd=addCmd or function()end
M=Q("Frame",G,{Size=UDim2.new(.60,0,.60,0),Position=UDim2.new(.5,0,.45,0),AnchorPoint=Vector2.new(.5,.5),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,Visible=false,BorderSizePixel=0})
Q("UIStroke",M,{Color=Color3.fromRGB(0,0,0),Thickness=6,Transparency=0.5})UI.Strokes[#UI.Strokes+1]=Q("UIStroke",M,{Color=Rd,Thickness=1,Transparency=.3})
Tb=Q("Frame",M,{Size=UDim2.new(1,0,0,35),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})
Q("UIStroke",Tb,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
Tl=Q("TextLabel",Tb,{Size=UDim2.new(.5,0,1,0),Position=UDim2.new(.02,0,0,0),BackgroundTransparency=1,TextTruncate=Enum.TextTruncate.AtEnd,Text="TE 2.1.0 OMEGA [CMDS]",TextColor3=Rd,TextStrokeColor3=DRd,TextStrokeTransparency=.5,Font=Enum.Font.Code,TextSize=11,TextXAlignment="Left",TextWrapped=true})UI.Acc[#UI.Acc+1]=Tl
Tg=Q("TextButton",Tb,{Size=UDim2.new(0,105,1,0),Position=UDim2.new(1,-370,0,0),BackgroundTransparency=1,Text="TGT: "..S.tgt:upper(),TextColor3=Cy,Font=Enum.Font.Code,TextSize=10,TextXAlignment="Right",TextTruncate=Enum.TextTruncate.AtEnd,AutoButtonColor=false,BorderSizePixel=0})
local HomeBtn=Q("TextButton",Tb,{Size=UDim2.new(0,40,0,35),Position=UDim2.new(1,-260,0,0),Text="HOME",TextColor3=Rd,Font=Enum.Font.Code,TextSize=10,BackgroundTransparency=1})
local TermBtn=Q("TextButton",Tb,{Size=UDim2.new(0,40,0,35),Position=UDim2.new(1,-220,0,0),Text="TERM",TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.Code,TextSize=10,BackgroundTransparency=1})
Q("TextButton",Tb,{Size=UDim2.new(0,30,0,35),Position=UDim2.new(1,-60,0,0),Text="_",TextColor3=Yl,Font=Enum.Font.Code,TextSize=18,BackgroundTransparency=1}).MouseButton1Click:Connect(function()M.Visible=false Taskbar.Visible=true end)
Q("TextButton",Tb,{Size=UDim2.new(0,30,0,35),Position=UDim2.new(1,-30,0,0),Text="X",TextColor3=Rd,Font=Enum.Font.Code,TextSize=18,BackgroundTransparency=1}).MouseButton1Click:Connect(function()M.Visible=false end)
Taskbar=Q("Frame",G,{Size=UDim2.new(1,0,0,30),Position=UDim2.new(0,0,1,-30),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,Visible=false,ZIndex=500,BorderSizePixel=0})
Q("UIStroke",Taskbar,{Color=Color3.fromRGB(0,0,0),Thickness=5,Transparency=0.5})UI.Strokes[#UI.Strokes+1]=Q("UIStroke",Taskbar,{Color=Rd,Thickness=1,Transparency=.3})
TaskInput=Q("TextBox",Taskbar,{Size=UDim2.new(1,-120,1,0),Position=UDim2.new(0,5,0,0),BackgroundTransparency=1,Text="",PlaceholderText="type 'help'...",PlaceholderColor3=Color3.fromRGB(60,60,80),TextColor3=Rd,TextStrokeColor3=DRd,TextStrokeTransparency=.7,Font=Enum.Font.Code,TextSize=14,ClearTextOnFocus=false,TextXAlignment="Left"})
TaskUnminBtn=Q("TextButton",Taskbar,{Size=UDim2.new(0,100,1,0),Position=UDim2.new(1,-105,0,0),BackgroundTransparency=0.35,Text="UNMINIMIZE",TextColor3=Color3.new(1,1,1),Font=Enum.Font.Code,TextSize=12,BackgroundColor3=Color3.new(0,0,0),BorderSizePixel=0})
TaskUnminBtn.MouseButton1Click:Connect(function()Taskbar.Visible=false M.Visible=true Ti:CaptureFocus() end)
TaskInput.FocusLost:Connect(function(e)if e then local i=TaskInput.Text TaskInput.Text=""if i~=""then S.hist[#S.hist+1]=i S.hIdx=#S.hist+1 logT("> "..i,nil,Gr)Proc(i)end end end)
HomeP=Q("Frame",M,{Size=UDim2.new(1,-4,1,-39),Position=UDim2.new(0,2,0,35),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=true})
-- HOME v2: centered welcome, symmetric guide cards, quick nav, credits
local H_Welcome=Q("TextLabel",HomeP,{Size=UDim2.new(1,-20,0,26),Position=UDim2.new(0,10,0,6),BackgroundTransparency=1,Text="WELCOME, "..LP.Name,TextColor3=Rd,TextStrokeColor3=DRd,TextStrokeTransparency=.5,Font=Enum.Font.GothamBold,TextSize=20,TextXAlignment="Center"})UI.Acc[#UI.Acc+1]=H_Welcome
Q("TextLabel",HomeP,{Size=UDim2.new(1,-20,0,14),Position=UDim2.new(0,10,0,33),BackgroundTransparency=1,Text="OMEGA SUITE - everything is ready. Pick a tab above to begin.",TextColor3=Color3.fromRGB(150,150,165),Font=Enum.Font.Code,TextSize=10,TextXAlignment="Center"})
UI.RedBg[#UI.RedBg+1]=Q("Frame",HomeP,{Size=UDim2.new(1,-120,0,1),Position=UDim2.new(0,60,0,51),BackgroundColor3=Rd,BackgroundTransparency=0.5,BorderSizePixel=0})
local function H_card(xSc,xOff,y,title,body)
local c=Q("Frame",HomeP,{Size=UDim2.new(0.5,-14,0,74),Position=UDim2.new(xSc,xOff,0,y),BackgroundColor3=Color3.fromRGB(22,22,26),BackgroundTransparency=0.25,BorderSizePixel=0})
Q("UICorner",c,{CornerRadius=UDim.new(0,6)})
Q("UIStroke",c,{Color=Color3.fromRGB(70,70,80),Thickness=1,Transparency=0.4})
local t=Q("TextLabel",c,{Size=UDim2.new(1,-16,0,16),Position=UDim2.new(0,8,0,7),BackgroundTransparency=1,Text=title,TextColor3=Rd,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment="Center"})UI.Acc[#UI.Acc+1]=t
Q("TextLabel",c,{Size=UDim2.new(1,-16,0,42),Position=UDim2.new(0,8,0,26),BackgroundTransparency=1,Text=body,TextColor3=Color3.fromRGB(168,168,180),Font=Enum.Font.Code,TextSize=10,TextXAlignment="Center",TextWrapped=true})
end
H_card(0,10,59,"TOOLS","ESP, invisible, noclip, speed, spectate.\nFlip a toggle in the TOOLS tab - it stays on.")
H_card(0.5,4,59,"TARGETING","Click TGT: in the top bar to pick a player,\nor SELF / NO ONE / OTHERS / ALL.")
H_card(0,10,139,"APPEARANCE","Dark, light or translucent themes,\naccent + background colors, GUI size\nand AERO frosted glass - in the SET tab.")
H_card(0.5,4,139,"RUN & SMART TP","The TERM tab runs Lua code.\nType 'tp anna' to instantly find\n& teleport to any player.")
local function H_nav(dx,txt,tab)
local b=Q("TextButton",HomeP,{Size=UDim2.new(0,108,0,26),Position=UDim2.new(0.5,dx,0,222),BackgroundColor3=Color3.fromRGB(30,30,34),Text=txt,TextColor3=Color3.fromRGB(210,210,220),Font=Enum.Font.Code,TextSize=11,BorderSizePixel=0,AutoButtonColor=false})
Q("UICorner",b,{CornerRadius=UDim.new(0,4)})
local st=Q("UIStroke",b,{Color=DRd,Thickness=1,Transparency=0.3})UI.DarkStrokes[#UI.DarkStrokes+1]=st
b.MouseButton1Click:Connect(function()switchP(tab)if tab=="term"then Ti:CaptureFocus() end end)
end
H_nav(-172,"TOOLS","tools")H_nav(-54,"TERM","term")H_nav(64,"SET","set")
local H_Cred=Q("TextLabel",HomeP,{Size=UDim2.new(1,-20,0,14),Position=UDim2.new(0,10,1,-90),BackgroundTransparency=1,Text="made by 9k9w  -  fb: usernamedumb23  -  have fun!",TextColor3=DRd,Font=Enum.Font.Code,TextSize=10,TextXAlignment="Center"})UI.AccDark[#UI.AccDark+1]=H_Cred
local MFrm=Q("Frame",HomeP,{Size=UDim2.new(1,0,0,60),Position=UDim2.new(0,0,1,-60),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})Q("UIStroke",MFrm,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
local MTag=Q("TextLabel",MFrm,{Size=UDim2.new(0,150,1,0),Position=UDim2.new(0,12,0,0),BackgroundTransparency=1,Text="MUSIC PLAYER",TextColor3=DRd,Font=Enum.Font.GothamBold,TextSize=11,TextXAlignment="Left"})UI.AccDark[#UI.AccDark+1]=MTag
MIdI=Q("TextBox",MFrm,{Size=UDim2.new(0.30,0,0,25),Position=UDim2.new(0.30,0,0.15,0),BackgroundColor3=Color3.fromRGB(20,20,20),BackgroundTransparency=0.2,Text="",PlaceholderText="Sound ID",PlaceholderColor3=Color3.fromRGB(80,80,80),TextColor3=Rd,Font=Enum.Font.Code,TextSize=11,ClearTextOnFocus=false,TextXAlignment="Center",BorderSizePixel=0})
MPl=Q("TextButton",MFrm,{Size=UDim2.new(0,56,0,25),Position=UDim2.new(0.63,0,0.15,0),BackgroundColor3=DRd,BackgroundTransparency=0.2,Text="PLAY",TextColor3=Color3.new(1,1,1),Font=Enum.Font.Code,TextSize=11,BorderSizePixel=0})UI.DarkBg[#UI.DarkBg+1]=MPl
MSt=Q("TextButton",MFrm,{Size=UDim2.new(0,56,0,25),Position=UDim2.new(0.63,62,0.15,0),BackgroundColor3=Color3.fromRGB(100,0,0),BackgroundTransparency=0.2,Text="STOP",TextColor3=Color3.new(1,1,1),Font=Enum.Font.Code,TextSize=11,BorderSizePixel=0})
MVo=Q("TextButton",MFrm,{Size=UDim2.new(0,86,0,25),Position=UDim2.new(0.63,124,0.15,0),BackgroundColor3=Color3.fromRGB(20,20,20),BackgroundTransparency=0.2,Text="VOL: 50%",TextColor3=Cy,Font=Enum.Font.Code,TextSize=11,BorderSizePixel=0})
MPl.MouseButton1Click:Connect(function()local id=tonumber(MIdI.Text)if id and id>0 then MSnd.SoundId="rbxassetid://"..id MSnd:Play()end end)
MSt.MouseButton1Click:Connect(function()MSnd:Stop()end)
MVo.MouseButton1Click:Connect(function()S.vol=S.vol>=1 and 0.1 or S.vol+0.1 MSnd.Volume=S.vol MVo.Text="VOL: "..math.floor(S.vol*100).."%" end)
-- ═══════════ TOP BAR TABS: HOME / TERM / TOOLS / SET / CMDS (switchable panels) ═══════════
TOOLSBtn=Q("TextButton",Tb,{Size=UDim2.new(0,40,0,35),Position=UDim2.new(1,-180,0,0),Text="TOOLS",TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.Code,TextSize=10,BackgroundTransparency=1})
SETBtn=Q("TextButton",Tb,{Size=UDim2.new(0,40,0,35),Position=UDim2.new(1,-140,0,0),Text="SET",TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.Code,TextSize=10,BackgroundTransparency=1})
CMDSBtn=Q("TextButton",Tb,{Size=UDim2.new(0,40,0,35),Position=UDim2.new(1,-100,0,0),Text="CMDS",TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.Code,TextSize=10,BackgroundTransparency=1})
ToolsP=Q("Frame",M,{Size=UDim2.new(1,-4,1,-39),Position=UDim2.new(0,2,0,35),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=false})
SetP=Q("Frame",M,{Size=UDim2.new(1,-4,1,-39),Position=UDim2.new(0,2,0,35),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=false})
local P_TabCol=Color3.fromRGB(120,120,140)
function switchP(p)
    HomeP.Visible=(p=="home");TermP.Visible=(p=="term");ToolsP.Visible=(p=="tools");SetP.Visible=(p=="set")
    if MgrP then MgrP.Visible=(p=="cmds") end
    HomeBtn.TextColor3=(p=="home")and Rd or P_TabCol
    TermBtn.TextColor3=(p=="term")and Rd or P_TabCol
    TOOLSBtn.TextColor3=(p=="tools")and Rd or P_TabCol
    SETBtn.TextColor3=(p=="set")and Rd or P_TabCol
    CMDSBtn.TextColor3=(p=="cmds")and Rd or P_TabCol
end
HomeBtn.MouseButton1Click:Connect(function()switchP("home")end)
TermBtn.MouseButton1Click:Connect(function()switchP("term");Ti:CaptureFocus()end)
TOOLSBtn.MouseButton1Click:Connect(function()switchP("tools")end)
SETBtn.MouseButton1Click:Connect(function()switchP("set")end)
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
                row.Btn.BackgroundColor3=Rd
                row.Btn.TextColor3=at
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
            local row=Q("TextButton",TgtScroll,{Size=UDim2.new(1,-8,0,22),Position=UDim2.new(0,4,0,y),BackgroundColor3=Color3.fromRGB(35,35,40),BackgroundTransparency=0,Text=" "..p.Name,TextColor3=Color3.fromRGB(200,200,210),Font=Enum.Font.Code,TextSize=11,TextXAlignment="Left",BorderSizePixel=0,AutoButtonColor=false,ZIndex=601})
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
TgtHdr=Q("TextLabel",TgtPop,{Size=UDim2.new(1,-30,0,18),Position=UDim2.new(0,8,0,3),BackgroundTransparency=1,Text="TARGET: "..tgtDisplay(S.tgt),TextColor3=Color3.fromRGB(200,200,210),Font=Enum.Font.Code,TextSize=10,TextXAlignment="Left",TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=601})
Q("TextButton",TgtPop,{Size=UDim2.new(0,18,0,16),Position=UDim2.new(1,-21,0,2),Text="X",TextColor3=Rd,Font=Enum.Font.Code,TextSize=11,BackgroundTransparency=1,ZIndex=601}).MouseButton1Click:Connect(function()TgtPop.Visible=false end)
for i,pr in ipairs(TGT_PRESETS) do
    local b=Q("TextButton",TgtPop,{Size=UDim2.new(0,48,0,20),Position=UDim2.new(0,4+(i-1)*52,0,22),Text=pr[1],TextColor3=Color3.fromRGB(220,220,230),Font=Enum.Font.Code,TextSize=10,BackgroundColor3=Color3.fromRGB(35,35,40),BackgroundTransparency=0,BorderSizePixel=0,AutoButtonColor=false,ZIndex=601})
    b.MouseButton1Click:Connect(function()setTgt(pr[2])end)
end
Q("Frame",TgtPop,{Size=UDim2.new(1,-8,0,1),Position=UDim2.new(0,4,0,45),BackgroundColor3=DRd,BackgroundTransparency=0.4,BorderSizePixel=0,ZIndex=601})
TgtScroll=Q("ScrollingFrame",TgtPop,{Size=UDim2.new(1,-8,1,-52),Position=UDim2.new(0,4,0,48),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=4,ScrollBarImageColor3=Color3.fromRGB(100,100,100),CanvasSize=UDim2.new(0,0,0,0),ZIndex=601})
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
CMDSBtn.MouseButton1Click:Connect(function()switchP("cmds")end)
TermP=Q("Frame",M,{Size=UDim2.new(1,-4,1,-39),Position=UDim2.new(0,2,0,35),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=false})
L1=Q("Frame",TermP,{Size=UDim2.new(.35,0,1,0),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})
Q("UIStroke",L1,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
LH=Q("TextLabel",L1,{Size=UDim2.new(1,0,0,25),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,Text="  COMMANDS",TextColor3=DRd,Font=Enum.Font.Code,TextSize=11,TextXAlignment="Left"})
Cl=Q("ScrollingFrame",L1,{Size=UDim2.new(1,0,1,-55),Position=UDim2.new(0,0,0,25),BackgroundTransparency=1,ScrollBarThickness=3,ScrollBarImageColor3=DRd,AutomaticCanvasSize="Y"})Q("UIListLayout",Cl,{Padding=UDim.new(0,2),SortOrder=Enum.SortOrder.LayoutOrder})
Bb=Q("Frame",L1,{Size=UDim2.new(1,0,0,30),Position=UDim2.new(0,0,1,-30),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})Q("UIStroke",Bb,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
Bt=Q("TextButton",Bb,{Size=UDim2.new(.33,0,1,0),BackgroundTransparency=1,Text="BUILD",TextColor3=Color3.fromRGB(100,100,120),Font=Enum.Font.Code,TextSize=9})
Q("TextButton",Bb,{Size=UDim2.new(.33,0,1,0),Position=UDim2.new(.34,0,0,0),BackgroundTransparency=1,Text="CLIP ADD",TextColor3=Color3.fromRGB(100,100,120),Font=Enum.Font.Code,TextSize=9}).MouseButton1Click:Connect(function()AddClip()end)
Q("TextButton",Bb,{Size=UDim2.new(.33,0,1,0),Position=UDim2.new(.67,0,0,0),BackgroundTransparency=1,Text="RESET",TextColor3=Color3.fromRGB(100,100,120),Font=Enum.Font.Code,TextSize=9}).MouseButton1Click:Connect(function()S.Pos={};for _,b in pairs(UI.CustomBtns)do b:Destroy()end UI.CustomBtns={} end)
Cp=Q("Frame",TermP,{Size=UDim2.new(.65,0,1,0),Position=UDim2.new(.35,0,0,0),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})
Q("UIStroke",Cp,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
To=Q("ScrollingFrame",Cp,{Size=UDim2.new(1,-4,1,-40),Position=UDim2.new(0,2,0,0),BackgroundTransparency=1,ScrollBarThickness=3,ScrollBarImageColor3=DRd,AutomaticCanvasSize="Y",CanvasSize=UDim2.new(0,0,0,0)})Q("UIListLayout",To,{Padding=UDim.new(0,1),VerticalAlignment="Bottom",SortOrder=Enum.SortOrder.LayoutOrder})
Tf=Q("Frame",Cp,{Size=UDim2.new(1,-4,0,32),Position=UDim2.new(0,2,1,-36),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0})Q("UIStroke",Tf,{Color=Color3.fromRGB(0,0,0),Thickness=1,Transparency=0.6})
Q("TextLabel",Tf,{Size=UDim2.new(0,30,1,0),BackgroundTransparency=1,Text=">",TextColor3=Gr,Font=Enum.Font.Code,TextSize=14,TextXAlignment="Center"})
Ti=Q("TextBox",Tf,{Size=UDim2.new(1,-35,1,0),Position=UDim2.new(0,30,0,0),BackgroundTransparency=1,Text="",PlaceholderText="type 'help' or 'run code'...",PlaceholderColor3=Color3.fromRGB(60,60,80),TextColor3=Rd,TextStrokeColor3=DRd,TextStrokeTransparency=.7,Font=Enum.Font.Code,TextSize=14,ClearTextOnFocus=false,TextXAlignment="Left"})
-- ═══════════════════════════════════════════════════════════
-- ORGIN TOOLS PANEL (3rd TAB)
-- ESP / SEE-THRU / INV / INVIS (god: nothing can damage you)
-- NOCLIP / BOOST / FLING targets + SPEED, JUMP, GRAVITY textbars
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
local OT_seatPos=Vector3.new(-25.95,400,3537.55)
local OT_invisFF=nil
local OT_invisBackup={}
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
            t.Name=name
            t.Size=UDim2.new(1,0,0,13)
            t.Position=UDim2.new(0,0,0,y)
            t.BackgroundTransparency=1
            t.Text=text
            t.TextColor3=col
            t.TextSize=sz
            t.Font=Enum.Font.Code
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

-- ---------- INVIS (fixed: god mode - nothing can affect or damage you) ----------
local function OT_updateSpeed()
    local h=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
    if not h then return end
    if OT_invis then h.WalkSpeed=40
    elseif OT_boost then h.WalkSpeed=32
    else h.WalkSpeed=OT_baseSpeed end
end

local function OT_applyGodFlags(char,on)
    for _,v in ipairs(char:GetDescendants()) do
        if v:IsA("BasePart") then
            if on then
                pcall(function() v.CanCollide=false end)
                pcall(function() v.CanTouch=false end)
                pcall(function() v.CanQuery=false end)
                pcall(function() v.Massless=true end)
            else
                pcall(function() v.CanCollide=true end)
                pcall(function() v.CanTouch=true end)
                pcall(function() v.CanQuery=true end)
                pcall(function() v.Massless=false end)
            end
        end
    end
end

local function OT_setGodMode(char,on)
    local hum=char:FindFirstChildOfClass("Humanoid")
    if on then
        if not OT_invisFF then
            OT_invisFF=Instance.new("ForceField")
            OT_invisFF.Visible=false
            OT_invisFF.Parent=char
        end
        OT_invisBackup={}
        for _,v in ipairs(char:GetDescendants()) do
            if v:IsA("BasePart") then OT_invisBackup[v]=v.Transparency end
        end
        for _,v in ipairs(char:GetDescendants()) do
            if v:IsA("BasePart") and v.Name~="HumanoidRootPart" then v.Transparency=0.75 end
        end
        OT_applyGodFlags(char,true)
        if hum then
            hum.MaxHealth=math.huge
            hum.Health=math.huge
        end
    else
        if OT_invisFF then OT_invisFF:Destroy() OT_invisFF=nil end
        for v,orig in pairs(OT_invisBackup) do
            if v and v.Parent then pcall(function() v.Transparency=orig end) end
        end
        OT_invisBackup={}
        OT_applyGodFlags(char,false)
        if hum then
            hum.MaxHealth=100
            hum.Health=100
        end
        if workspace:FindFirstChild("OT_invischair") then workspace.OT_invischair:Destroy() end
    end
end

local function OT_toggleInvis()
    OT_invis=not OT_invis
    local char=LP.Character
    if not char then return end
    if OT_invis then
        local hr=char:FindFirstChild("HumanoidRootPart")
        OT_setGodMode(char,true)
        if not hr then OT_updateSpeed() return end
        local saved=hr.CFrame
        pcall(function() char:MoveTo(OT_seatPos) end)
        task.wait()
        if not char:FindFirstChild("HumanoidRootPart") or char.HumanoidRootPart.Position.Y<-50 then
            pcall(function() char:MoveTo(saved) end)
            OT_invis=false
            OT_setGodMode(char,false)
            OT_updateSpeed()
            return
        end
        pcall(function()
            local seat=Instance.new("Seat")
            seat.Parent=workspace
            seat.Anchored=false
            seat.CanCollide=false
            seat.Transparency=1
            seat.Position=OT_seatPos
            seat.Name="OT_invischair"
            local weld=Instance.new("Weld")
            weld.Part0=seat
            weld.Parent=seat
            local torso=char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso")
            if torso then weld.Part1=torso; task.wait(); seat.CFrame=saved end
        end)
        OT_updateSpeed()
    else
        OT_setGodMode(char,false)
        OT_updateSpeed()
    end
end

-- ---------- FLING ----------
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
        if RootPart.Velocity.Magnitude<50 then getgenv().OT_OldPos=RootPart.CFrame end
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
        if getgenv().OT_OldPos then
            repeat
                RootPart.CFrame=getgenv().OT_OldPos*CFrame.new(0,.5,0)
                Character:SetPrimaryPartCFrame(getgenv().OT_OldPos*CFrame.new(0,.5,0))
                Humanoid:ChangeState("GettingUp")
                for _,part in pairs(Character:GetChildren()) do
                    if part:IsA("BasePart") then part.Velocity,part.RotVelocity=Vector3.new(),Vector3.new() end
                end
                task.wait()
            until (RootPart.Position-getgenv().OT_OldPos.p).Magnitude<25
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
    local btn=Q("TextButton",parent,{Size=UDim2.new(0,w,0,h),Position=UDim2.new(0,x,0,y),BackgroundColor3=color or Color3.fromRGB(40,40,40),TextColor3=Color3.new(1,1,1),Font=Enum.Font.Code,TextSize=10,Text=text,BorderSizePixel=0})
    Q("UICorner",btn,{CornerRadius=UDim.new(0,3)})
    return btn
end
local function OT_box(parent,x,y,w,ph)
    local b=Q("TextBox",parent,{Size=UDim2.new(0,w,0,22),Position=UDim2.new(0,x,0,y),BackgroundColor3=Color3.fromRGB(20,20,20),Text="",PlaceholderText=ph or "",PlaceholderColor3=Color3.fromRGB(90,90,110),TextColor3=Color3.new(1,1,1),Font=Enum.Font.Code,TextSize=11,ClearTextOnFocus=false,TextXAlignment="Center",BorderSizePixel=0})
    Q("UICorner",b,{CornerRadius=UDim.new(0,3)})
    return b
end
local function OT_lbl(parent,text,x,y,w)
    return Q("TextLabel",parent,{Size=UDim2.new(0,w,0,22),Position=UDim2.new(0,x,0,y),BackgroundTransparency=1,Text=text,TextColor3=Cy,Font=Enum.Font.Code,TextSize=10,TextXAlignment="Left"})
end

local OT_EspBtn=OT_btn(ToolsP,"ESP: OFF",5,6,100,22)
local OT_SeeBtn=OT_btn(ToolsP,"SEE-THRU: OFF",110,6,110,22)
local OT_InvBtn=OT_btn(ToolsP,"INV: OFF",5,32,100,22)
local OT_InvisBtn=OT_btn(ToolsP,"INVIS: OFF",110,32,110,22)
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
local OT_ApplyBtn=OT_btn(ToolsP,"APPLY STATS",5,226,160,22,DRd)

-- camera section: spectate the active target + reset your own view
Q("Frame",ToolsP,{Size=UDim2.new(0,220,0,1),Position=UDim2.new(0,5,0,252),BackgroundColor3=DRd,BorderSizePixel=0})
local OT_SpecBtn=OT_btn(ToolsP,"SPECTATE: OFF",5,258,105,22)
local OT_ResetCamBtn=OT_btn(ToolsP,"RESET CAM",115,258,105,22)
local OT_CamLbl=OT_lbl(ToolsP,"CAM: YOU",5,284,210)
OT_CamLbl.TextTruncate=Enum.TextTruncate.AtEnd

-- player selection list (right side)
local OT_ListFrame=Q("Frame",ToolsP,{Size=UDim2.new(0,170,1,-10),Position=UDim2.new(1,-175,0,0),BackgroundColor3=Color3.fromRGB(30,30,30),BorderSizePixel=0})
Q("UICorner",OT_ListFrame,{CornerRadius=UDim.new(0,3)})
local OT_ListScroll=Q("ScrollingFrame",OT_ListFrame,{Size=UDim2.new(1,-10,1,-10),Position=UDim2.new(0,5,0,5),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=4,ScrollBarImageColor3=Color3.fromRGB(100,100,100),CanvasSize=UDim2.new(0,0,0,0)})

local function OT_refreshList()
    for _,child in pairs(OT_ListScroll:GetChildren()) do child:Destroy() end
    OT_checkboxes={}
    local list=Pl:GetPlayers()
    table.sort(list,function(a,b) return a.Name:lower()<b.Name:lower() end)
    local yPosition=2
    for _,player in ipairs(list) do
        if player~=LP then
            local entry=Q("Frame",OT_ListScroll,{Size=UDim2.new(1,-8,0,20),Position=UDim2.new(0,4,0,yPosition),BackgroundColor3=Color3.fromRGB(50,50,50),BorderSizePixel=0})
            Q("UICorner",entry,{CornerRadius=UDim.new(0,2)})
            local checkbox=Q("TextButton",entry,{Size=UDim2.new(0,16,0,16),Position=UDim2.new(0,2,0.5,-8),BackgroundColor3=Color3.fromRGB(70,70,70),BorderSizePixel=0,Text=""})
            local checkmark=Q("TextLabel",checkbox,{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text="✓",TextColor3=Color3.fromRGB(0,255,0),TextSize=13,Font=Enum.Font.Code,Visible=OT_selected[player.Name]~=nil})
            local nameL=Q("TextLabel",entry,{Size=UDim2.new(1,-25,1,0),Position=UDim2.new(0,22,0,0),BackgroundTransparency=1,Text=player.Name,TextColor3=Color3.fromRGB(220,220,220),TextSize=11,Font=Enum.Font.Code,TextXAlignment="Left"})
            local clickArea=Q("TextButton",entry,{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text="",ZIndex=2})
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
OT_InvisBtn.MouseButton1Click:Connect(function()
    if OT_invis then
        OC_stop("INVIS")
    else
        OC_run("INVIS",function()
            OT_toggleInvis()
            if not OT_invis then error("could not enter god mode - seat position unavailable") end
        end,{keepOpen=true,detail="god mode: nothing can damage you",
            stopFn=function()
                if OT_invis then OT_toggleInvis() end
                OT_InvisBtn.Text="INVIS: OFF" OT_InvisBtn.BackgroundColor3=Color3.fromRGB(40,40,40)
            end})
    end
    OT_InvisBtn.Text="INVIS: "..(OT_invis and "ON" or "OFF")
    OT_InvisBtn.BackgroundColor3=OT_invis and Color3.fromRGB(0,100,0) or Color3.fromRGB(40,40,40)
    logT(OT_invis and "INVIS ON - god mode: nothing can damage you" or "INVIS OFF",true)
end)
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

local function OT_applyStats()
    local sp=tonumber(OT_SpeedBox.Text) -- isolated + tracked when run from the APPLY button
    if sp and sp>0 then OT_baseSpeed=sp; logT("WalkSpeed -> "..sp,true) end
    local jp=tonumber(OT_JumpBox.Text)
    if jp then
        pcall(function()
            local h=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
            if h then h.UseJumpPower=true; h.JumpPower=jp end
        end)
        logT("JumpPower -> "..jp,true)
    end
    local gv=tonumber(OT_GravBox.Text)
    if gv and gv>=0 then
        pcall(function() workspace.Gravity=gv end)
        logT("Gravity -> "..gv,true)
    end
    OT_updateSpeed()
end
OT_ApplyBtn.MouseButton1Click:Connect(function()
    OC_run("APPLY STATS",OT_applyStats,{detail="speed / jump / gravity textbars"})
end)
OT_SpeedBox.FocusLost:Connect(function(e) if e then OT_applyStats() end end)
OT_JumpBox.FocusLost:Connect(function(e) if e then OT_applyStats() end end)
OT_GravBox.FocusLost:Connect(function(e) if e then OT_applyStats() end end)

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
RS.Heartbeat:Connect(function(dt)
    if not OT_specOn then return end
    OT_specAcc=OT_specAcc+(dt or 0.016)
    if OT_specAcc<0.5 then return end
    OT_specAcc=0
    pcall(function()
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

-- ---------- BACKGROUND LOOPS + PLAYER HOOKS ----------
RS.Heartbeat:Connect(function()
    local char=LP.Character
    if char then
        if OT_noclip or OT_invis then
            for _,v in pairs(char:GetDescendants()) do
                if v:IsA("BasePart") then
                    pcall(function() v.CanCollide=false end)
                    if OT_invis then
                        pcall(function() v.CanQuery=false end)
                        pcall(function() v.CanTouch=false end)
                        pcall(function() v.Massless=true end)
                    end
                end
            end
        end
        if OT_invis then
            local hum=char:FindFirstChildOfClass("Humanoid")
            if hum then pcall(function() hum.Health=hum.MaxHealth end) end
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
OC_ACTIONS={["tp"]=true,["tank"]=true,["nuke"]=true,["fling"]=true,["load extras"]=true}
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
            Font=Enum.Font.Code,TextSize=13,TextXAlignment="Left",LayoutOrder=lC,ZIndex=1,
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
            for _,b in pairs(UI.Btns) do
                if b.Name==cmdName then
                    b.BackgroundColor3=Color3.new(0,0,0)
                    b.BackgroundTransparency=0.35
                    b.TextColor3=Color3.fromRGB(120,120,140)
                end
            end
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
Q("UIStroke",OCPop,{Color=Color3.new(0,0,0),Thickness=4,Transparency=0.5})
local ocPopStroke=Q("UIStroke",OCPop,{Color=Rd,Thickness=1,Transparency=0.3})
UI.Strokes[#UI.Strokes+1]=ocPopStroke
OCPopT=Q("TextLabel",OCPop,{Size=UDim2.new(1,-16,0,16),Position=UDim2.new(0,8,0,5),
    BackgroundTransparency=1,Text="DETAIL",TextColor3=Rd,Font=Enum.Font.GothamBold,
    TextSize=12,TextXAlignment="Left",TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=651})
UI.Acc[#UI.Acc+1]=OCPopT
OCStat=Q("TextLabel",OCPop,{Size=UDim2.new(1,-16,0,14),Position=UDim2.new(0,8,0,22),
    BackgroundTransparency=1,Text="STATUS:",TextColor3=Cy,Font=Enum.Font.Code,
    TextSize=10,TextXAlignment="Left",TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=651})
OCErr=Q("TextLabel",OCPop,{Size=UDim2.new(1,-16,0,30),Position=UDim2.new(0,8,0,38),
    BackgroundTransparency=1,Text="",TextColor3=Rd,Font=Enum.Font.Code,TextSize=10,
    TextXAlignment="Left",TextWrapped=true,ZIndex=651})
OCLogScroll=Q("ScrollingFrame",OCPop,{Size=UDim2.new(1,-10,1,-104),Position=UDim2.new(0,5,0,70),
    BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=3,
    ScrollBarImageColor3=DRd,CanvasSize=UDim2.new(0,0,0,0),ZIndex=651})
local OCTimeBtn=Q("TextButton",OCPop,{Size=UDim2.new(0,74,0,22),Position=UDim2.new(0,8,1,-28),
    BackgroundColor3=Color3.fromRGB(40,40,40),Text="CLOSE",TextColor3=Color3.new(1,1,1),
    Font=Enum.Font.Code,TextSize=10,BorderSizePixel=0,AutoButtonColor=false,ZIndex=651})
OCTermBtn=Q("TextButton",OCPop,{Size=UDim2.new(0,96,0,22),Position=UDim2.new(1,-104,1,-28),
    BackgroundColor3=Color3.fromRGB(150,30,30),Text="TERMINATE",TextColor3=Color3.new(1,1,1),
    Font=Enum.Font.Code,TextSize=10,BorderSizePixel=0,AutoButtonColor=false,ZIndex=651})
Q("UICorner",OCTimeBtn,{CornerRadius=UDim.new(0,3)})
Q("UICorner",OCTermBtn,{CornerRadius=UDim.new(0,3)})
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
                Font=Enum.Font.Code,TextSize=10,TextXAlignment="Left",
                TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=651})
            y=y+14
        end
        OCLogScroll.CanvasSize=UDim2.new(0,0,0,y+2)
        OCTermBtn.Visible=(e.status=="RUNNING")
        OCPop.Visible=true
    end)
end

-- ---------- MANAGER PANEL (task-manager style) ----------
MgrP=Q("Frame",M,{Size=UDim2.new(1,-4,1,-39),Position=UDim2.new(0,2,0,35),
    BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,BorderSizePixel=0,Visible=false})
MgrHdr=Q("TextLabel",MgrP,{Size=UDim2.new(0.5,0,0,20),Position=UDim2.new(0,5,0,2),
    BackgroundTransparency=1,Text="COMMAND MANAGER",TextColor3=Rd,Font=Enum.Font.GothamBold,
    TextSize=12,TextXAlignment="Left",TextTruncate=Enum.TextTruncate.AtEnd})
UI.Acc[#UI.Acc+1]=MgrHdr
MgrStat=Q("TextLabel",MgrP,{Size=UDim2.new(0.5,-10,0,20),Position=UDim2.new(0.5,5,0,2),
    BackgroundTransparency=1,Text="0 RUNNING",TextColor3=Cy,Font=Enum.Font.Code,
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
    Q("UICorner",r,{CornerRadius=UDim.new(0,3)})
    Q("TextLabel",r,{Size=UDim2.new(0.42,0,1,0),Position=UDim2.new(0,6,0,0),
        BackgroundTransparency=1,Text=e.name,TextColor3=Color3.fromRGB(220,220,225),
        Font=Enum.Font.Code,TextSize=11,TextXAlignment="Left",
        TextTruncate=Enum.TextTruncate.AtEnd})
    local stl=Q("TextLabel",r,{Size=UDim2.new(0.24,0,1,0),Position=UDim2.new(0.44,0,0,0),
        BackgroundTransparency=1,Text=e.status,TextColor3=STCOL[e.status]or Color3.new(1,1,1),
        Font=Enum.Font.Code,TextSize=10,TextXAlignment="Left"})
    pcall(function() stl.TextColor3=(e.status=="FAILED")and Rd or stl.TextColor3 end)
    Q("TextLabel",r,{Size=UDim2.new(0.16,0,1,0),Position=UDim2.new(0.69,0,0,0),
        BackgroundTransparency=1,
        Text=(e.status=="RUNNING")and OC_fmt(tick()-(e.started or tick())).."s"
            or e.dur and (OC_fmt(e.dur).."s")or "-",
        TextColor3=Color3.fromRGB(150,150,165),Font=Enum.Font.Code,TextSize=10,
        TextXAlignment="Right"})
    if e.status=="RUNNING" then
        local sb=Q("TextButton",r,{Size=UDim2.new(0,54,0,18),Position=UDim2.new(1,-58,0.5,-9),
            BackgroundColor3=Color3.fromRGB(150,30,30),Text="STOP",
            TextColor3=Color3.new(1,1,1),Font=Enum.Font.Code,TextSize=10,
            BorderSizePixel=0,AutoButtonColor=false,ZIndex=3})
        Q("UICorner",sb,{CornerRadius=UDim.new(0,3)})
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
    TextColor3=Color3.new(1,1,1),Font=Enum.Font.Code,TextSize=11,BorderSizePixel=0,
    AutoButtonColor=false})
Q("UICorner",OCStopAllBtn,{CornerRadius=UDim.new(0,3)})
OCStopAllBtn.MouseButton1Click:Connect(function() OC_stopAll() OC_refresh() end)
local OCClearBtn=Q("TextButton",MgrP,{Size=UDim2.new(0,120,0,24),Position=UDim2.new(0,132,1,-30),
    BackgroundColor3=Color3.fromRGB(40,40,40),Text="CLEAR ENDED",
    TextColor3=Color3.new(1,1,1),Font=Enum.Font.Code,TextSize=11,BorderSizePixel=0,
    AutoButtonColor=false})
Q("UICorner",OCClearBtn,{CornerRadius=UDim.new(0,3)})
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
    TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.Code,TextSize=10,
    TextXAlignment="Left",TextTruncate=Enum.TextTruncate.AtEnd})
-- refresh the list while the panel is open (durations tick up live)
RS.Heartbeat:Connect(function()
    pcall(function()
        if not MgrP.Visible then return end
        if tick()-(OC_lastScan or 0)<0.5 then return end
        OC_lastScan=tick()
        if OC_dirty or OC_runningCount()>0 then OC_refresh() end
    end)
end)
function OC_openMgr() pcall(function() switchP("cmds") end) end

-- pre-register the known commands so the manager opens with a full task list
local OC_PRE={"ESP","SEE-THRU","INV","INVIS","NOCLIP","BOOST","FLING","SPECTATE",
    "APPLY STATS","RESET CAM","Fly","Noclip","InfJump","Sawnick","Jetpack","Orbit",
    "Ghoul","Tank","Fling","Nuke","TP","fcam","cock","Load Extras"}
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
OT_AccRGB={255,30,30}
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
        if OT_BaseMode=="light" then pcall(OT_applyLightPass) else pcall(OT_applyDarkPass) end
    end
end

-- ---------- color helpers (scale-agnostic: works in Roblox 0-1 and test 0-255) ----------
OT_TextReg={}
OT_BaseMode="dark"
OT_BgRGB={0,0,0}
OT_lastScan=0
local LIGHT_BG=Color3.fromRGB(236,237,242)
local TRANS_T=0.55  -- translucent surface transparency ("slightly black transparent")
local function OT_lum(c)
    local v=0.299*c.R+0.587*c.G+0.114*c.B
    if c.R>1.001 or c.G>1.001 or c.B>1.001 then v=v/255 end
    return v
end
local function OT_spread(c)
    local mx=math.max(c.R,c.G,c.B)
    local sp=mx-math.min(c.R,c.G,c.B)
    if mx>1.001 then sp=sp/255 end
    return sp
end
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
    elseif OT_BaseMode=="translucent" then pcall(function() OT_transOne(l) end) end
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
    if not okB then return end
    local ok,bt=pcall(function() return o.BackgroundTransparency end)
    bt=bt or 1
    local forced=false
    if bc~=nil and bt<0.95 and OT_spread(bc)<0.10
        and not OT_sameC(bc,Rd) and not OT_sameC(bc,DRd) then
        o.BackgroundColor3=OT_bgColor()
        forced=true
    end
    local okT,tc=pcall(function() return o.TextColor3 end)
    if not okT or tc==nil then return end
    local onColored=bc~=nil and bt<0.6 and OT_spread(bc)>=0.10
    if OT_bgLum()>0.5 then
        -- light background in dark mode: darken bright text so it stays readable
        if (bt>=0.95 or forced) and OT_lum(tc)>0.55 and not onColored
            and not OT_sameC(tc,Rd) and not OT_sameC(tc,DRd) then
            o.TextColor3=OT_darkenText(tc)
        end
    else
        -- dark background: lift dark text off black surfaces (accent text keeps its color)
        if forced and OT_lum(tc)<0.45 and not OT_sameC(tc,Rd) and not OT_sameC(tc,DRd) then
            o.TextColor3=Color3.fromRGB(220,220,225)
        end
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
    if OT_BaseMode=="light" then OT_applyLightPass()
    elseif OT_BaseMode=="translucent" then OT_applyTranslucentPass()
    else OT_applyDarkPass() end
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
function OT_setBase(mode)
    if mode~="dark" and mode~="light" and mode~="translucent" then return end
    local changed=mode~=OT_BaseMode
    OT_BaseMode=mode
    OT_restoreAll()
    pcall(function() if OT_setAeroFn then OT_setAeroFn(OT_aeroOn,true) end end)
    if mode=="translucent" then
        OT_applyTranslucentPass()
        OT_applyAccent(true)      -- accent is forced WHITE in translucent
    else
        OT_applyAccent(true)
        if mode=="light" then OT_applyLightPass() else OT_applyDarkPass() end
    end
    if ThemeStat then pcall(function() ThemeStat.Text="ACTIVE: "..string.upper(mode) end) end
    pcall(function()
        if AccLbl then AccLbl.Text=(mode=="translucent")
            and"ACCENT COLOR - LOCKED TO WHITE IN TRANSLUCENT MODE"
            or"ACCENT COLOR (R , G , B  0-255)" end
        if BgLbl then BgLbl.Text=(mode=="translucent")
            and"BACKGROUND - LOCKED IN TRANSLUCENT MODE"
            or"BACKGROUND COLOR (R , G , B  0-255 - dark + light modes)" end
    end)
    pcall(function() if tgtHL then tgtHL(S.tgt) end end)  -- re-assert the TGT row highlight
    if changed then logT(mode=="dark" and "UI theme -> DARK (everything black)"
        or mode=="light" and "UI theme -> LIGHT (everything light)"
        or "UI theme -> TRANSLUCENT (black glass, white accent)",true) end
end

-- ---------- background color (applies in dark + light modes) ----------
function OT_applyBg(r,g,b)
    if OT_BaseMode=="translucent" then
        logT("TRANSLUCENT locks the background - switch to DARK or LIGHT first",false)
        return
    end
    OT_BgRGB={math.clamp(math.floor(r),0,255),math.clamp(math.floor(g),0,255),math.clamp(math.floor(b),0,255)}
    OT_restoreAll()
    pcall(function() if OT_setAeroFn then OT_setAeroFn(OT_aeroOn,true) end end)
    OT_applyModePass()
    OT_applyAccent(true)
    pcall(function() if tgtHL then tgtHL(S.tgt) end end)
    if OT_BaseMode=="light" and OT_bgLum()<=0.55 then
        logT("Dark background colors show in DARK mode - switch modes to see it",true)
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
            else OT_darkOne(i) end
        end
    end)
    return i
end
-- register everything that was built before this module ran
OT_walk(OT_register)
-- keep the active theme consistent for dynamic states (command rows, hovers,
-- toggles, rebuilt lists) - throttled Heartbeat pass, never touches the game world
RS.Heartbeat:Connect(function()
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
    local b=Q("TextBox",SetP,{Size=UDim2.new(0,w,0,22),Position=UDim2.new(0,x,0,y),BackgroundColor3=Color3.fromRGB(20,20,20),Text="",PlaceholderText=ph or "",PlaceholderColor3=Color3.fromRGB(90,90,110),TextColor3=Color3.new(1,1,1),Font=Enum.Font.Code,TextSize=11,ClearTextOnFocus=false,TextXAlignment="Center",BorderSizePixel=0})
    Q("UICorner",b,{CornerRadius=UDim.new(0,3)})
    return b
end
local function setBtn(parent,text,x,y,w,h,color)
    local btn=Q("TextButton",parent,{Size=UDim2.new(0,w,0,h),Position=UDim2.new(0,x,0,y),BackgroundColor3=color or Color3.fromRGB(40,40,40),TextColor3=Color3.new(1,1,1),Font=Enum.Font.Code,TextSize=10,Text=text,BorderSizePixel=0})
    Q("UICorner",btn,{CornerRadius=UDim.new(0,3)})
    return btn
end
local function setLbl(text,x,y,w)
    return Q("TextLabel",SetP,{Size=UDim2.new(0,w or 200,0,16),Position=UDim2.new(0,x,0,y),BackgroundTransparency=1,Text=text,TextColor3=Cy,Font=Enum.Font.Code,TextSize=10,TextXAlignment="Left"})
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
    {"RED",255,30,30},{"GREEN",0,255,100},{"CYAN",0,200,255},{"YELLOW",255,255,0},
    {"WHITE",255,255,255},{"ORANGE",255,140,0},{"PURPLE",170,0,255},{"INDIGO",129,140,248},
}
for i,p in ipairs(presets) do
    local row=math.floor((i-1)/4)
    local col=(i-1)%4
    local sw=setBtn(SetP,p[1],5+col*118,52+row*26,110,22,Color3.fromRGB(p[2],p[3],p[4]))
    sw.MouseButton1Click:Connect(function() OT_applyTheme(p[2],p[3],p[4]) end)
end

-- BASE MODE row (DARK / LIGHT / TRANSLUCENT)
setLbl("BASE MODE (dark = all black / light = all light / translucent = black glass)",5,106,520)
local DarkModeBtn=setBtn(SetP,"DARK MODE",5,124,105,22,Color3.fromRGB(25,25,30))
local LightModeBtn=setBtn(SetP,"LIGHT MODE",115,124,105,22,Color3.fromRGB(235,235,240))
local TransModeBtn=setBtn(SetP,"TRANSLUCENT",225,124,105,22,Color3.fromRGB(90,90,100))
ThemeStat=setLbl("ACTIVE: DARK",340,127,160)
DarkModeBtn.MouseButton1Click:Connect(function() OT_setBase("dark") end)
LightModeBtn.MouseButton1Click:Connect(function() OT_setBase("light") end)
TransModeBtn.MouseButton1Click:Connect(function() OT_setBase("translucent") end)

-- BACKGROUND row (user-changeable background color; ignored in translucent)
BgLbl=setLbl("BACKGROUND COLOR (R , G , B  0-255 - dark + light modes)",5,152,470)
local BgR=setBox(5,170,60,"0")
local BgG=setBox(70,170,60,"0")
local BgB=setBox(135,170,60,"0")
local BgApplyBtn=setBtn(SetP,"APPLY BG",205,170,80,22,DRd)
BgR.FocusLost:Connect(function(e) if e then BgApplyBtn:Activate() end end)
BgG.FocusLost:Connect(function(e) if e then BgApplyBtn:Activate() end end)
BgB.FocusLost:Connect(function(e) if e then BgApplyBtn:Activate() end end)
BgApplyBtn.MouseButton1Click:Connect(function()
    OT_applyBg(tonumber(BgR.Text) or 0,tonumber(BgG.Text) or 0,tonumber(BgB.Text) or 0)
end)
local bgPresets={{"BLACK",0,0,0},{"GRAY",45,45,52},{"NAVY",10,20,60},{"WHITE",240,240,243}}
for i,p in ipairs(bgPresets) do
    local sw=setBtn(SetP,p[1],290+(i-1)*75,170,70,22)
    sw.MouseButton1Click:Connect(function()
        BgR.Text=tostring(p[2])BgG.Text=tostring(p[3])BgB.Text=tostring(p[4])
        OT_applyBg(p[2],p[3],p[4])
    end)
end

-- SIZE row (UIScale: the whole UI zooms as one piece - nothing overflows)
setLbl("GUI SIZE (ZOOM 30-150%) - the whole UI scales as one piece",5,204,470)
local SetScale=setBox(5,222,70,"100")
local SetScaleBtn=setBtn(SetP,"APPLY SIZE",80,222,90,22,DRd)
SetScale.FocusLost:Connect(function(e) if e then SetScaleBtn:Activate() end end)
S.guiScale=S.guiScale or 1
local OT_UIScale=Q("UIScale",M,{Scale=S.guiScale})
local function applyScale()
    local s=tonumber(SetScale.Text)
    if s and s>=30 and s<=150 then
        S.guiScale=s/100
        OT_UIScale.Scale=S.guiScale  -- UIScale zooms everything together: buttons NEVER leave the panel
        logT("GUI scale -> "..s.."%",true)
    else
        logT("Scale must be 30-150",false)
    end
end
SetScaleBtn.MouseButton1Click:Connect(applyScale)
local scales={100,85,70,50}
for i,sv in ipairs(scales) do
    local sb=setBtn(SetP,tostring(sv).."%",180+(i-1)*62,222,54,22)
    sb.MouseButton1Click:Connect(function() SetScale.Text=tostring(sv); applyScale() end)
end

-- AERO row (frosted glass on the GUI only - gameplay is never blurred)
setLbl("AERO MODE (frosted glass GUI - game NOT blurred)",5,252,460)
local AeroBtn=setBtn(SetP,"AERO: ON",5,270,120,24,Color3.fromRGB(0,100,0))
local aeroSurfaces={M,Tb,Taskbar,HomeP,TermP,L1,Bb,Cp,Tf,ToolsP,SetP,TgtPop,MgrP,OCPop}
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
end
-- ═══════════════════════════ END SETTINGS PANEL ═══════════════════════════

St=Q("Frame",G,{Size=UDim2.new(1,0,1,0),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,ZIndex=100})
WT=Q("TextLabel",St,{Size=UDim2.new(1,0,.15,0),Position=UDim2.new(0,0,.3,0),BackgroundTransparency=1,Text="TE 2.1.0 OMEGA",TextColor3=Rd,TextStrokeColor3=DRd,TextStrokeTransparency=.3,Font=Enum.Font.Code,TextSize=40,ZIndex=101})UI.Acc[#UI.Acc+1]=WT
Q("TextLabel",St,{Size=UDim2.new(1,0,.05,0),Position=UDim2.new(0,0,.45,0),BackgroundTransparency=1,Text="OMEGA BUILD // TABS + ORGIN TOOLS + THEMES + AERO + ANTI-KICK",TextColor3=DRd,Font=Enum.Font.Code,TextSize=16,ZIndex=101})
function startB(t,x)local b=Q("TextButton",St,{Size=UDim2.new(0,180,0,50),Position=UDim2.new(.5,x,.6,0),AnchorPoint=Vector2.new(.5,.5),Text=t,ZIndex=101,Font=Enum.Font.Code,TextSize=18,BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.35,TextColor3=Color3.new(1,1,1),BorderSizePixel=0})Q("UIStroke",b,{Color=Color3.fromRGB(0,0,0),Thickness=4,Transparency=0.5})UI.DarkStrokes[#UI.DarkStrokes+1]=Q("UIStroke",b,{Color=DRd,Thickness=1})b.MouseButton1Click:Connect(function()St:Destroy();M.Visible=true;logT("TE 2.1.0 OMEGA Ready.",nil,Rd);logT("Type 'help'",nil,Cy);Ti:CaptureFocus() end)end
startB("PC",-100)startB("MOBILE",100)
-- ═══════════════════════════════════════════════════════════════
-- END OF PART 1 — PASTE PART 2 DIRECTLY BELOW THIS LINE
-- ═══════════════════════════════════════════════════════════════
-- ═══════════════════════════════════════════════════════════════
-- TE 2.1.0 OMEGA | PART 2 OF 2
-- ═══════════════════════════════════════════════════════════════
S._isolated=true Cmds._isolated=true UI._isolated=true
S.pendingCmd=nil
S.freeCam=false S.freeCamLocked=true S.freeCamClickTP=false S.freeCamSpeed=2 S.freeCamCFrame=CFrame.new() FCBar=nil _md=Vector2.new(0,0)
UIS.InputChanged:Connect(function(i)if i.UserInputType==Enum.UserInputType.MouseMovement then _md=i.Delta end end)
lC=0
function logT(m,s,c)if not To then return end lC=lC+1;local l=Q("TextLabel",To,{Size=UDim2.new(1,0,0,18),BackgroundTransparency=1,Font=Enum.Font.Code,TextSize=13,TextXAlignment="Left",LayoutOrder=lC,ZIndex=1})if c then l.Text="  "..m;l.TextColor3=c elseif s==nil then l.Text="  "..m;l.TextColor3=Color3.fromRGB(150,150,170)else l.Text="  "..m..(s and " [OK]" or " [ERR]");l.TextColor3=s and Gr or Rd end task.wait(.05);pcall(function()To.CanvasPosition=Vector2.new(0,99999)end);UI.Lines[#UI.Lines+1]=l if#UI.Lines>200 then table.remove(UI.Lines,1):Destroy()end end
do local _oLog=logT logT=function(m,s,c)_oLog(m,s,c)pcall(function()local l=UI.Lines and UI.Lines[#UI.Lines]if l and OT_logHook then OT_logHook(l)end end)end end
function clearT()for _,l in pairs(To:GetChildren())do if l:IsA("TextLabel")or l:IsA("TextButton")then l:Destroy()end end UI.Lines={}lC=0 end
cO=0
function addCmd(n,d,cb)cO=cO+1;Cmds[n:lower()]={cb=cb,d=d or"",name=n}local l=Q("TextButton",Cl,{Name=n,Size=UDim2.new(1,0,0,18),BackgroundTransparency=0.35,Font=Enum.Font.Code,TextSize=10,TextXAlignment="Left",LayoutOrder=cO,Text=" "..n,TextColor3=Color3.fromRGB(120,120,140),BackgroundColor3=Color3.new(0,0,0),AutoButtonColor=false,BorderSizePixel=0})
local function upL()if S.Toggles[n]then l.BackgroundColor3=Rd;l.BackgroundTransparency=0;l.TextColor3=OT_accText()else l.BackgroundColor3=Color3.new(0,0,0);l.BackgroundTransparency=0.35;l.TextColor3=Color3.fromRGB(120,120,140)end end
l.MouseEnter:Connect(function()if not S.Toggles[n]then l.TextColor3=Rd end;l.Text=" "..n.." - "..d end)l.MouseLeave:Connect(function()l.Text=" "..n;upL()end)
l.MouseButton1Click:Connect(function()if not S.build then S.Toggles[n]=not S.Toggles[n];local s=OC_runToggle(n,cb,n);upL();logT(n,s);Sv()end end)UI.Btns[#UI.Btns+1]=l end
local function addInputCmd(n,d,pk,pf)cO=cO+1;Cmds[n:lower()]={d=d,name=n}local l=Q("TextButton",Cl,{Name=n,Size=UDim2.new(1,0,0,18),BackgroundTransparency=0.35,Font=Enum.Font.Code,TextSize=10,TextXAlignment="Left",LayoutOrder=cO,Text=" "..n,TextColor3=Color3.fromRGB(120,120,140),BackgroundColor3=Color3.new(0,0,0),AutoButtonColor=false,BorderSizePixel=0})
l.MouseEnter:Connect(function()l.TextColor3=Cy;l.Text=" "..n.." - "..d end)l.MouseLeave:Connect(function()l.Text=" "..n;l.TextColor3=Color3.fromRGB(120,120,140)end)
l.MouseButton1Click:Connect(function()S.pendingCmd=pk;Ti.Text=pf.." ";Ti:CaptureFocus();logT("Enter number for "..n,nil,Cy)end)UI.Btns[#UI.Btns+1]=l end
cO2=9000
function createCustomBtn(cmdName, realName, code)
cO2=cO2+1
local l=Q("TextButton",Cl,{Name=cmdName,Size=UDim2.new(1,0,0,18),BackgroundTransparency=0.2,Font=Enum.Font.Code,TextSize=10,TextXAlignment="Left",LayoutOrder=cO2,Text=" "..cmdName,TextColor3=Rd,BackgroundColor3=Color3.new(0,0,0),AutoButtonColor=false,BorderSizePixel=0})
Q("UIStroke",l,{Color=Yl,Thickness=1.5})
UI.Btns[#UI.Btns+1]=l UI.CustomBtns[#UI.CustomBtns+1]=l Cmds[cmdName:lower()]={d="[CUSTOM]",code=code}
task.spawn(function()local toggle=false while l and l.Parent do toggle=not toggle if toggle then l.Text=" "..cmdName;l.TextColor3=Rd else l.Text=" "..realName;l.TextColor3=Yl end task.wait(1)end end)
l.MouseButton1Click:Connect(function()if S.build then if Tp(l)then for i,v in pairs(S.CustomScripts)do if v.name==cmdName then table.remove(S.CustomScripts,i);break end end Cmds[cmdName:lower()]=nil TT[l]=nil l:Destroy() for i,b in pairs(UI.CustomBtns)do if b==l then table.remove(UI.CustomBtns,i);break end end for i,b in pairs(UI.Btns)do if b==l then table.remove(UI.Btns,i);break end end logT("Deleted: "..cmdName,nil,Yl)end else local s=OC_run(cmdName,function()loadstring(code)()end)logT(cmdName,s)end end)
end
AddClip=function()
local ok,clip=pcall(function()if getclipboard then return getclipboard()elseif Clipboard and Clipboard.get then return Clipboard.get()else return""end end)
if not ok or not clip or clip==""then logT("Clipboard empty or unsupported!",false)return end
local blocks={}local temp_clip=clip.."###"for block in string.gmatch(temp_clip,"(.-)###")do table.insert(blocks,block)end
local count=0 for _,block in ipairs(blocks)do if #string.gsub(block,"%s","")>0 then count=count+1 local id=#S.CustomScripts+1 local cmdName="c"..id local realName=string.sub(string.gsub(block,"[\n\r]"," "),1,20)if#realName==0 then realName="CustomScript"end S.CustomScripts[#S.CustomScripts+1]={name=cmdName,realName=realName,code=block}createCustomBtn(cmdName,realName,block)end end
logT("Added "..count.." scripts from clipboard",true,Yl)
end
addCmd("Fly","Flight",function()S.fly=S.Toggles["Fly"]end)addCmd("Noclip","Walls",function()S.noclip=S.Toggles["Noclip"]end)addCmd("InfJump","Jump",function()S.infJ=S.Toggles["InfJump"]end)addCmd("Sawnick","Speed",function()if LP.Character and LP.Character:FindFirstChild("Humanoid")then LP.Character.Humanoid.WalkSpeed=S.Toggles["Sawnick"]and 500 or 16 end end)addCmd("Jetpack","Fast Fly",function()S.fly=S.Toggles["Jetpack"];S.flySpd=100 end)addCmd("Orbit","Follow",function()S.orbit=S.Toggles["Orbit"]end)addCmd("TP","Teleport to Target",function()local t=Gt()[1];if t and t.Character and t.Character:FindFirstChild("HumanoidRootPart")and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.CFrame=t.Character.HumanoidRootPart.CFrame end end)addCmd("Fling","Fling",function()local _pre=ISOsnap()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/K1LAS1K/Ultimate-Fling-GUI/main/flingscript.lua"))()end)task.delay(1.2,function()local n=ISOsweep(_pre)if n>0 then logT("Isolation: moved "..n.." external GUI(s) into the isolation layer",true,Cy)end end)end)addCmd("Nuke","Tgt Others",function()setTgt("others")end)addCmd("ESP","Highlight",function()S.esp=S.Toggles["ESP"];for _,p in pairs(Pl:GetPlayers())do if p.Character then if S.esp then if not p.Character:FindFirstChild("Highlight")then Instance.new("Highlight",p.Character)end else local h=p.Character:FindFirstChild("Highlight")if h then h:Destroy()end end end end end)addCmd("Ghoul","Ghost",function()S.ghoul=S.Toggles["Ghoul"];S.noclip=S.ghoul;if LP.Character then for _,v in pairs(LP.Character:GetDescendants())do if v:IsA("BasePart")then v.Transparency=S.ghoul and .5 or 0 end end end end)addCmd("Tank","HP",function()if LP.Character and LP.Character:FindFirstChild("Humanoid")then LP.Character.Humanoid.MaxHealth=100000;LP.Character.Humanoid.Health=100000 end end)addCmd("Load Extras","Archive",function()pcall(function()loadstring(game:HttpGet("https://raw.githubusercontent.com/sorta-onYOUTUBE/ute3release/refs/heads/main/ultimatumpart2"))()end)end)
addInputCmd("speed","Set Fly/Walk Speed","speed","speed")
addInputCmd("jh","Set Jump Height","jh","jumpheight")
addCmd("cock","Infinite Zoom + 3P",function()S.camUnlock=S.Toggles["cock"];pcall(function()if S.camUnlock then Cam.MaxZoomDistance=math.huge;Cam.MinZoomDistance=0;LP.CameraMaxZoomDistance=math.huge;LP.CameraMode=Enum.CameraMode.Classic;else Cam.MaxZoomDistance=128;Cam.MinZoomDistance=0.5;LP.CameraMaxZoomDistance=128;end end)end)
local fcBound=false local fcN="TEF_".._sid
local function bindFC()if fcBound then return end;pcall(function()RS:BindToRenderStep(fcN,Enum.RenderPriority.Camera.Value-1,function()
if S.freeCam and not S.freeCamLocked then
local skip=false pcall(function()if Ti:IsFocused()or MIdI:IsFocused()or TaskInput:IsFocused()then skip=true end end)
local dlt=Vector2.new(0,0)if not skip then dlt=_md end _md=Vector2.new(0,0)
local rx,ry=S.freeCamCFrame:ToEulerAnglesXYZ();ry=ry-dlt.X*0.004;rx=math.clamp(rx-dlt.Y*0.004,-1.48,1.48)
S.freeCamCFrame=CFrame.Angles(rx,ry,0)*CFrame.new(S.freeCamCFrame.Position)
local dir=Vector3.new(0,0,0)
if UIS:IsKeyDown(Enum.KeyCode.W)then dir=dir+S.freeCamCFrame.LookVector end
if UIS:IsKeyDown(Enum.KeyCode.S)then dir=dir-S.freeCamCFrame.LookVector end
if UIS:IsKeyDown(Enum.KeyCode.A)then dir=dir-S.freeCamCFrame.RightVector end
if UIS:IsKeyDown(Enum.KeyCode.D)then dir=dir+S.freeCamCFrame.RightVector end
if UIS:IsKeyDown(Enum.KeyCode.Space)then dir=dir+Vector3.new(0,1,0)end
if UIS:IsKeyDown(Enum.KeyCode.LeftShift)then dir=dir-Vector3.new(0,1,0)end
if dir.Magnitude>0 then S.freeCamCFrame=S.freeCamCFrame+dir.Unit*S.freeCamSpeed end
Cam.CFrame=S.freeCamCFrame
end
end);fcBound=true end)end
local function unbindFC()pcall(function()RS:UnbindFromRenderStep(fcN)end);fcBound=false;pcall(function()if LP.Character then Cam.CameraSubject=LP.Character:FindFirstChildOfClass("Humanoid")end end)end
local function destroyFCBar()if FCBar then FCBar:Destroy();FCBar=nil end;S.freeCamClickTP=false;S.freeCamLocked=true;unbindFC()end
local function createFCBar()
destroyFCBar();S.freeCamLocked=false;S.freeCamCFrame=Cam.CFrame;pcall(function()Cam.CameraSubject=nil end);bindFC()
FCBar=Q("Frame",G,{Size=UDim2.new(0,306,0,26),Position=UDim2.new(0.5,-153,0,80),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.18,BorderSizePixel=0,ZIndex=200})
Q("UIStroke",FCBar,{Color=Rd,Thickness=1,Transparency=0.3})Q("UICorner",FCBar,{CornerRadius=UDim.new(0,5)})
local lB=Q("TextButton",FCBar,{Size=UDim2.new(0,58,0,20),Position=UDim2.new(0,4,0.5,-10),BackgroundTransparency=0.15,BackgroundColor3=Color3.new(0,0,0),Text="LOCK",TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.Code,TextSize=9,BorderSizePixel=0,ZIndex=201,AutoButtonColor=false})
Q("UICorner",lB,{CornerRadius=UDim.new(0,3)})
local uB=Q("TextButton",FCBar,{Size=UDim2.new(0,68,0,20),Position=UDim2.new(0,66,0.5,-10),BackgroundTransparency=0.15,BackgroundColor3=Color3.new(0,0,0),Text="UNLOCK",TextColor3=Cy,Font=Enum.Font.Code,TextSize=9,BorderSizePixel=0,ZIndex=201,AutoButtonColor=false})
Q("UICorner",uB,{CornerRadius=UDim.new(0,3)})
local cB=Q("TextButton",FCBar,{Size=UDim2.new(0,106,0,20),Position=UDim2.new(0,138,0.5,-10),BackgroundTransparency=0.15,BackgroundColor3=Color3.new(0,0,0),Text="CLICK TP: OFF",TextColor3=Color3.fromRGB(120,120,140),Font=Enum.Font.Code,TextSize=9,BorderSizePixel=0,ZIndex=201,AutoButtonColor=false})
Q("UICorner",cB,{CornerRadius=UDim.new(0,3)})
local eB=Q("TextButton",FCBar,{Size=UDim2.new(0,58,0,20),Position=UDim2.new(0,248,0.5,-10),BackgroundTransparency=0.15,BackgroundColor3=Color3.new(0,0,0),Text="EXIT",TextColor3=Rd,Font=Enum.Font.Code,TextSize=9,BorderSizePixel=0,ZIndex=201,AutoButtonColor=false})
Q("UICorner",eB,{CornerRadius=UDim.new(0,3)})
local spL=Q("TextLabel",FCBar,{Size=UDim2.new(0,36,0,20),Position=UDim2.new(1,-40,0.5,-10),BackgroundTransparency=1,Text="2",TextColor3=Color3.fromRGB(80,80,100),Font=Enum.Font.Code,TextSize=8,ZIndex=201,TextXAlignment="Right"})
local function upSt()
lB.TextColor3=S.freeCamLocked and Gr or Color3.fromRGB(120,120,140)
uB.TextColor3=S.freeCamLocked and Color3.fromRGB(120,120,140) or Cy
cB.Text="CLICK TP: "..(S.freeCamClickTP and "ON" or "OFF")
cB.TextColor3=S.freeCamClickTP and Yl or Color3.fromRGB(120,120,140)
spL.Text=tostring(S.freeCamSpeed)
end
lB.MouseButton1Click:Connect(function()S.freeCamLocked=true;unbindFC();upSt();logT("Camera locked to character",true,Gr)end)
uB.MouseButton1Click:Connect(function()S.freeCamLocked=false;S.freeCamCFrame=Cam.CFrame;pcall(function()Cam.CameraSubject=nil end);bindFC();upSt();logT("Camera unlocked — WASD+Mouse",true,Cy)end)
cB.MouseButton1Click:Connect(function()S.freeCamClickTP=not S.freeCamClickTP;upSt();logT("Click TP: "..(S.freeCamClickTP and "ON" or "OFF"),nil,S.freeCamClickTP and Yl or Color3.fromRGB(120,120,140))end)
eB.MouseButton1Click:Connect(function()S.freeCam=false;S.Toggles["fcam"]=false;destroyFCBar();for _,b in pairs(UI.Btns)do if b.Name=="fcam"then b.BackgroundColor3=Color3.new(0,0,0);b.BackgroundTransparency=0.35;b.TextColor3=Color3.fromRGB(120,120,140)end end;logT("fcam OFF",nil,Color3.fromRGB(120,120,140))end)
upSt()
end
addCmd("fcam","Free Camera",function()S.freeCam=S.Toggles["fcam"];if S.freeCam then createFCBar();logT("fcam ON — WASD move, Mouse look, Scroll speed",true,Cy);else destroyFCBar();logT("fcam OFF",nil,Color3.fromRGB(120,120,140))end end)
Bt.MouseButton1Click:Connect(function()S.build=not S.build;Bt.TextColor3=S.build and Yl or Color3.fromRGB(100,100,120);if S.build then logT("Build ON - Triple-tap custom cmds to delete",nil,Yl)else logT("Build OFF",nil);for k,_ in pairs(TT)do TT[k]={t={}}end end end)
function Proc(i)
local c=string.lower(string.gsub(i,"%s+"," "):match("^%s*(.-)%s*$"))if not c or c==""then return end
if S.tpPicker then
if tonumber(c)then
local idx=tonumber(c)if S.tpPicker[idx]then local t=S.tpPicker[idx];setTgt(t.Name:lower()) if t.Character and t.Character:FindFirstChild("HumanoidRootPart")and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.CFrame=t.Character.HumanoidRootPart.CFrame;logT("TP to "..t.Name,true,Gr)end else logT("Invalid number.",false)end S.tpPicker=nil;return
else S.tpPicker=nil;logT("TP Picker cancelled.",nil,Color3.fromRGB(100,100,120))end end
if S.pendingCmd and tonumber(c)then
local v=tonumber(c)
if S.pendingCmd=="speed"then S.flySpd=v;logT("Speed: "..S.flySpd,true);S.pendingCmd=nil;return
elseif S.pendingCmd=="jh"then pcall(function()if LP.Character and LP.Character:FindFirstChild("Humanoid")then LP.Character.Humanoid.JumpPower=v;LP.Character.Humanoid.UseJumpPower=true end end);logT("JumpHeight: "..v,true);S.pendingCmd=nil;return end
end
S.pendingCmd=nil
local a={};for w in c:gmatch("%S+")do table.insert(a,w)end local m=a[1]
if m=="help"then logT("help/clear/target/speed/jh/cock/fcam/status/exit/run/tp/cmds/stop",nil,Yl)
elseif m=="clear"or m=="cls"then clearT();logT("Cleared.",true)
elseif m=="target"then setTgt(a[2]or"s")
elseif m=="speed"then if a[2]and tonumber(a[2])then S.flySpd=tonumber(a[2]);logT("Speed: "..S.flySpd,true)else S.pendingCmd="speed";Ti.Text="speed ";Ti:CaptureFocus();logT("Enter number for speed",nil,Cy)end
elseif m=="jumpheight"or m=="jh"then if a[2]and tonumber(a[2])then local v=tonumber(a[2]);pcall(function()if LP.Character and LP.Character:FindFirstChild("Humanoid")then LP.Character.Humanoid.JumpPower=v;LP.Character.Humanoid.UseJumpPower=true end end);logT("JumpHeight: "..v,true)else S.pendingCmd="jh";Ti.Text="jumpheight ";Ti:CaptureFocus();logT("Enter number for jumpheight",nil,Cy)end
elseif m=="exec"then local e=a[2]if e and Cmds[e]then if Cmds[e].code then local _pre=ISOsnap()local s=OC_run("exec: "..e,function()loadstring(Cmds[e].code)()end)task.delay(1.2,function()local n=ISOsweep(_pre)if n>0 then logT("Isolation: moved "..n.." external GUI(s) into the isolation layer",true,Cy)end end);logT("Exec: "..e,s)else local cmdName=Cmds[e].name or e;S.Toggles[cmdName]=not S.Toggles[cmdName];local s=OC_runToggle(cmdName,Cmds[e].cb);for _,b in pairs(UI.Btns)do if b.Name==cmdName then if S.Toggles[cmdName]then b.BackgroundColor3=Rd;b.BackgroundTransparency=0;b.TextColor3=Color3.new(1,1,1)else b.BackgroundColor3=Color3.new(0,0,0);b.BackgroundTransparency=0.35;b.TextColor3=Color3.fromRGB(120,120,140)end end end;logT("Exec: "..e,s)end else logT("Unknown: "..tostring(e),false)end
elseif m=="status"then logT("-- ACTIVE --",nil,Rd);pcall(function()logT("ISO: "..tostring(getgenv().TE_ISO_MODE).." / KICK-HOOK: "..(getgenv().TE_KICK_HOOKED and "ON"or"unsupported").." / IDLE: "..(getgenv().TE_IDLE_ON and "ON"or"OFF"),nil,Cy)end);pcall(function()logT("CMDS: "..OC_runningCount().." running - type 'cmds' for the task manager",nil,Cy)end);local any=false for n,s in pairs(S.Toggles)do if s then logT("[ON] "..n,nil,Gr);any=true end end if not any then logT("None",nil,Color3.fromRGB(100,100,120))end
elseif m=="cmds"then pcall(OC_openMgr)
elseif m=="stop"then if a[2]then pcall(OC_stop,a[2])else pcall(OC_stopAll)end
elseif m=="exit"then M.Visible=false
elseif m=="tp"then
local arg=a[2]if arg then local matches={};local argL=arg:lower();for _,p in pairs(Pl:GetPlayers())do if p.Name:lower():sub(1,#argL)==argL then table.insert(matches,p)end end
if#matches==1 then local t=matches[1];setTgt(t.Name:lower()) if t.Character and t.Character:FindFirstChild("HumanoidRootPart")and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.CFrame=t.Character.HumanoidRootPart.CFrame;logT("TP to "..t.Name,true,Gr)end
elseif#matches>1 then S.tpPicker=matches;logT("Multiple matches. Pick a number:",nil,Yl);for i,p in ipairs(matches)do logT(i..": "..p.Name,nil,Color3.fromRGB(180,180,180))end
else logT("No player found starting with '"..arg.."'",false)end
else local t=Gt()[1];if t and t.Character and t.Character:FindFirstChild("HumanoidRootPart")and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.CFrame=t.Character.HumanoidRootPart.CFrame;logT("TP to "..t.Name,true,Gr)else logT("Invalid target for TP",false)end end
elseif m=="run"then
local codeStr=string.match(i,"^%s*[rR][uU][nN]%s+(.+)$")
if codeStr then local _pre=ISOsnap()local ok,err=OC_run("run",function()if lua_run then lua_run(codeStr)else local fn=loadstring(codeStr)if fn then fn()else error("Syntax Error")end end end)if ok then task.delay(1.2,function()local n=ISOsweep(_pre)if n>0 then logT("Isolation: moved "..n.." external GUI(s) into the isolation layer",true,Cy)end end)logT("RUN: Executed via lua_run",true,Rd)else logT("RUN Err: "..tostring(err),false)end else logT("RUN: No code provided",false)end
elseif Cmds[m]then if Cmds[m].code then local s=OC_run(m,function()loadstring(Cmds[m].code)()end)logT(m,s)else local cmdName=Cmds[m].name or m;S.Toggles[cmdName]=not S.Toggles[cmdName];local s=OC_runToggle(cmdName,Cmds[m].cb);for _,b in pairs(UI.Btns)do if b.Name==cmdName then if S.Toggles[cmdName]then b.BackgroundColor3=Rd;b.BackgroundTransparency=0;b.TextColor3=Color3.new(1,1,1)else b.BackgroundColor3=Color3.new(0,0,0);b.BackgroundTransparency=0.35;b.TextColor3=Color3.fromRGB(120,120,140)end end end;logT(m,s)end
else logT("Unknown: "..m,false)end end
Ti.FocusLost:Connect(function(e)if e then local i=Ti.Text;Ti.Text="";if i~=""then S.hist[#S.hist+1]=i;S.hIdx=#S.hist+1;logT("> "..i,nil,Gr);Proc(i)end end end)
Ti.InputBegan:Connect(function(i)if i.KeyCode==Enum.KeyCode.Up then if S.hIdx>1 then S.hIdx=S.hIdx-1;Ti.Text=S.hist[S.hIdx]or""end elseif i.KeyCode==Enum.KeyCode.Down then if S.hIdx<#S.hist then S.hIdx=S.hIdx+1;Ti.Text=S.hist[S.hIdx]or""else S.hIdx=#S.hist+1;Ti.Text=""end end end)
RS.Stepped:Connect(function()pcall(function()if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then if S.noclip then for _,v in pairs(LP.Character:GetDescendants())do if v:IsA("BasePart")then v.CanCollide=false end end end if S.fly then LP.Character.HumanoidRootPart.Velocity=Cam.CFrame.LookVector*S.flySpd end if S.orbit then local t=Gt()[1];if t and t.Character and t.Character:FindFirstChild("HumanoidRootPart")then LP.Character.HumanoidRootPart.CFrame=t.Character.HumanoidRootPart.CFrame*CFrame.new(0,0,5)end end end end)end)
UIS.JumpRequest:Connect(function()if S.infJ then pcall(function()if LP.Character and LP.Character:FindFirstChild("Humanoid")then LP.Character.Humanoid:ChangeState("Jumping")end end)end end)
Pl.PlayerAdded:Connect(function(p)p.CharacterAdded:Connect(function(c)if S.esp then task.wait(1);if not c:FindFirstChild("Highlight")then Instance.new("Highlight",c)end end end)end)
UIS.InputBegan:Connect(function(input,gpe)
if gpe then return end
if S.freeCam and S.freeCamClickTP and input.UserInputType==Enum.UserInputType.MouseButton1 then
local pos=UIS:GetMouseLocation()
local objs=game:GetService("GuiService"):GetGuiObjectsAtPosition(pos.X,pos.Y)
local blocked=false
for _,o in pairs(objs)do if o:IsA("TextButton")or o:IsA("TextBox")or o:IsA("ImageButton")then blocked=true;break end end
if not blocked then
pcall(function()
local ray=Cam:ScreenPointToRay(pos.X,pos.Y)
local p=RaycastParams.new()
if LP.Character then p.FilterDescendantsInstances={LP.Character}end
p.FilterType=Enum.RaycastFilterType.Exclude
local r=workspace:Raycast(ray.Origin,ray.Direction*1000,p)
if r and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")then
LP.Character.HumanoidRootPart.CFrame=CFrame.new(r.Position+Vector3.new(0,3,0))
logT("Teleported to click position",true,Cy)
end
end)
end
end
end)
UIS.InputChanged:Connect(function(i,g)
if not g and i.UserInputType==Enum.UserInputType.MouseWheel and S.freeCam and not S.freeCamLocked then
S.freeCamSpeed=math.clamp(S.freeCamSpeed+(i.Position.Z>0 and 1 or -1),1,50)
if FCBar then local sp=FCBar:FindFirstChildWhichIsA("TextLabel")if sp then sp.Text=tostring(S.freeCamSpeed)end end
end
end)
end)()
task.spawn(function()task.wait(1.5)pcall(function()logT("ISOLATION LAYER: "..tostring(getgenv().TE_ISO_MODE).." - ANTI-KICK "..(getgenv().TE_KICK_HOOKED and "namecall-hook ON"or"hook unavailable on this executor")..(getgenv().TE_IDLE_ON and " + idle keep-alive ON"or""),true,Cy)end)end)
