# Garry's Mod Prediction

This page is a kind of my research notes about the prediction system and useful techniques for GLua coding.

## EmitSound

`Entity:EmitSound()` has some weird behavior in terms of the prediction.  

I put it in a shared hook such as `GM:Move`, and observed the following:

- `Player:GetActiveWeapon():EmitSound()` plays a sound correctly, once per call.
- `Player:EmitSound()` plays a sound **twice** per call, one for the server, the another for the client.
  - `SuppressHostEvents(ply)` doesn't work.  This is reported as a [bug #2651.](https://github.com/Facepunch/garrysmod-issues/issues/2651)
  - I think it is supposed to work fine if I write like:
    ```Lua
    if game.SinglePlayer() or IsFirstTimePredicted() then
        if SERVER then SuppressHostEvents(ply) end
        ply:EmitSound(soundname)
        if SERVER then SuppressHostEvents(NULL) end
    end
    ```
- `Entity:EmitSound()` for other entities plays twice per call as well.
  - If it is called on the server at time _t_, `LocalPlayer()` will hear the sound at _t_ + `LocalPlayer():Ping() / 1000`.
  - If it is called on the client, the sound will be heard multiple times if you don't use `IsFirstTimePredicted()`.
    Otherwise, it will be heard correctly on that client.
- I forgot the results if entities other than the player called `EmitSound()` with `SuppressHostEvents()` on.
  - Maybe it will work fine, maybe it will play twice.
    ```Lua
    if game.SinglePlayer() or IsFirstTimePredicted() then
        if SERVER then SuppressHostEvents(ply) end
        Entity(0):EmitSound(soundname)
        if SERVER then SuppressHostEvents(NULL) end
    end
    ```

### Working example?

~~I'm not sure if it actually works~~

```Lua
-- lua/autorun/test.lua
hook.Add("Move", "Prediction x EmitSound", function(ply, mv)
    -- Right click to action
    if not mv:KeyPressed(IN_ATTACK2) then return end
    -- Switch this to change behavior
    local MODE = 1
    if MODE == 1 then
        if IsFirstTimePredicted() then
            if SERVER then SuppressHostEvents(ply) end
            -- You will hear this twice in multiplayer
            ply:EmitSound "Weapon_AR2.NPC_Single"
            if SERVER then SuppressHostEvents(NULL) end
        end
    elseif MODE == 2 then
        local w = ply:GetActiveWeapon()
        -- Actually GetActiveWeapon() may return NULL if you don't have any weapons.
        if IsValid(w) then
            -- This will work fine.
            w:EmitSound "Weapon_AR2.NPC_Single"
        end
    elseif MODE == 3 then
        if IsFirstTimePredicted() then
            -- You will also hear this twice.
            sound.Play("Weapon_AR2.NPC_Single", vector_origin) 
        end
    elseif MODE == 4 then
        -- You will hear this multiple times, depending on the latency.
        game.GetWorld():EmitSound "Weapon_AR2.NPC_Single"
    end
end)
```

### So... what should I do to play sound correctly in predicted functions?

- Use player's weapon as the caller.
  - Sound channel may conflict so some sound won't be played.
  - Thus, this can be used under limited situations.
- Play sound only on the server.
  - Of course, the local player may feel lag.
- Use net messages.
  - Very complexed way, but it (probably) works.
  ```Lua
  if SERVER then
      util.AddNetworkString "EmitSoundNetMessage"
  else
      net.Receive("EmitSoundNetMessage", function()
          local ply = net.ReadEntity()
          local str = net.ReadString()
          if IsValid(ply) then
              ply:EmitSound(str)
          end
      end)
  end

  local function PlayIt(ply, soundname)
      if game.SinglePlayer() or IsFirstTimePredicted() then
          if game.SinglePlayer() or CLIENT then
              ply:EmitSound(soundname)
          else
              net.Start "EmitSoundNetMessage"
              net.WriteEntity(ply)
              net.WriteString(soundname)
              net.SendOmit(ply)
          end
      end
  end
  ```
- Use an effect entity instead.
  - You can't pass a string to that entity :/
  - But `util.Effect` seems to be good for the prediction.
  ```Lua
  -- lua/effects/EmitSound.lua
  local SOUNDNAMES = {
      "Weapon_AR2.NPC_Single",
      "Weapon_AR2.NPC_Double",
      -- ...
  }
  function EFFECT:Init(e)
      -- This returns an integer from 0 to 255
      local i = e:GetFlags()
      local ent = e:GetEntity()
      local soundname = SOUNDNAMES[i]
      if IsValid(ent) and soundname then
          ent:EmitSound(soundname)
      end
  end
  ```

  ```Lua
  -- in some predicted function.lua
  local e = EffectData()
  e:SetEntity(ply)
  e:SetFlags(0)
  util.Effect("EmitSound", e)
  ```