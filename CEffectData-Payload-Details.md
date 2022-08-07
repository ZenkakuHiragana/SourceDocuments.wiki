
CEffectData is a return value of [EffectData()](https://wiki.facepunch.com/gmod/Global.EffectData), that can be used to create effects.  
It can send various values such as its origin and scale, but some caveats are applied due to network optimization.  

This article describes what can be sent with their `Set*` functions.

| Function name        | Data type | Bit width | Min. value (inclusive) | Max. value (exclusive) | Remarks |
| ---                  | ---       | ---       | ---                    | ---                    | ---     |
| [Angles][ang]        | Angle     | 7 * 3     | 0                      | 360                    | Fixed point float; each bit corresponds to +180, +90, +45, +22.5, +11.25, +5.625, +2.8125. |
| [Attachment][att]    | Integer   | 5         | 0                      | 32                     |         |
| [Color][col]         | Integer   | 8         | 0                      | 255                    |         |
| [DamageType][dmt]    | Integer   | 32        | 0                      | 0x100000000            | Estimated from [DMG_][dmg] enum |
| [Entity][ent]        | Entity    | 14        |                        |                        | Bit width is estimated from [max. entity limit][lim] (16384) |
| [Flags][flg]         | Integer   | 8         | 0                      | 0b11111111             |         |
| [HitBox][htb]        | Integer   | 11        | 0                      | 2048                   |         |
| [Magnitude][mag]     | Float     | 12        | 0                      | 1024                   | Precision is unknown |
| [MaterialIndex][mat] | Integer   | 12        | 0                      | 4096                   |         |
| [Normal][nrm]        | Vector    | 12 * 3    | -1                     | +1                     | Must be normalized, internal representation refers to [this comment][int] |
| [Origin][org]        | Vector    | 17 * 3    | -16384                 | +16384                 | Wiki says it has poor presicion |
| [Radius][rad]        | Float     | 10        | 0                      | 1024                   | Precision is unknown |
| [Scale][sca]         | Float     | ?         | ?                      | ?                      | Wiki says nothing about its range |
| [Start][sta]         | Vector    | 17 * 3    | -16384                 | +16384                 | Wiki says it has poor precision |
| [SurfaceProp][sup]   | Integer   | 8         | -1                     | 254                    |         |

[ang]: https://wiki.facepunch.com/gmod/CEffectData:SetAngles
[att]: https://wiki.facepunch.com/gmod/CEffectData:SetAttachment
[col]: https://wiki.facepunch.com/gmod/CEffectData:SetColor
[dmt]: https://wiki.facepunch.com/gmod/CEffectData:SetDamageType
[ent]: https://wiki.facepunch.com/gmod/CEffectData:SetEntity
[flg]: https://wiki.facepunch.com/gmod/CEffectData:SetFlags
[htb]: https://wiki.facepunch.com/gmod/CEffectData:SetHitBox
[mag]: https://wiki.facepunch.com/gmod/CEffectData:SetMagnitude
[mat]: https://wiki.facepunch.com/gmod/CEffectData:SetMaterialIndex
[nrm]: https://wiki.facepunch.com/gmod/CEffectData:SetNormal
[org]: https://wiki.facepunch.com/gmod/CEffectData:SetOrigin
[rad]: https://wiki.facepunch.com/gmod/CEffectData:SetRadius
[sca]: https://wiki.facepunch.com/gmod/CEffectData:SetScale
[sta]: https://wiki.facepunch.com/gmod/CEffectData:SetStart
[sup]: https://wiki.facepunch.com/gmod/CEffectData:SetSurfaceProp
[dmg]: https://wiki.facepunch.com/gmod/Enums/DMG
[lim]: https://developer.valvesoftware.com/wiki/Entity_limit
[int]: https://github.com/Facepunch/garrysmod-issues/issues/741#issuecomment-33407233
