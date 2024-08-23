**Written by DaviDMRR**

![count1a](https://github.com/user-attachments/assets/31228b69-7301-4cdf-bc09-25978bca3502)
![count2a](https://github.com/user-attachments/assets/87e3d2cc-9156-4984-908b-4ec29945a3e2)

This counter displays the ammo available for the weapon being wielded. If the ammunition is infinite it displays "infinite".

**This part of code can be inserted at the end, under the functions .ON**

**The AddCallback function will cause the values of the munitions to update automatically**

```lua
--customization--
local color = Color(0, 255, 128)
local x = 1.8
local y = 6.2
local text = 'Ammo:'
----
local halfwayX, halfwayY = PercentToScreen(x, y)
local ammoMessage = DisplayString('', halfwayX, halfwayY, color, false)
LevelFuncs.__ShowAmmoCounter = function()
    if Lara:GetHandStatus() == 4 then
        if not (Lara:GetAmmoCount() == -1) then
            ammoMessage:SetKey(text .. ' ' .. Lara:GetAmmoCount())
        else
            ammoMessage:SetKey(text .. ' Infinite')
        end
        ShowString(ammoMessage)
    else
        HideString(ammoMessage)
    end
end
AddCallback(TEN.Logic.CallbackPoint.POSTCONTROLPHASE, LevelFuncs.__ShowAmmoCounter)
```
**Customize Counter**

It is possible to customize the counter: 

**Color**

it is possible to change the 3 numbers inside the brackets that represent the color of the counter (R,G,B).
One can use RGB color picker https://www.rapidtables.com/web/color/RGB_Color.html
to select the color and copy the values (R,G,B)

![rgb2](https://github.com/user-attachments/assets/f3d3fc94-66fd-4b58-b14f-06145ef44846)
![local_color](https://github.com/user-attachments/assets/9476a503-4a67-4723-a917-1840f6de11dd)

**Position**
it is possible to change the (x,y) position of the counter.
- Position (0,0) is the upper left corner
- Position (100,100) is the lower right corner

![x-y_copia](https://github.com/user-attachments/assets/8325d588-f2ac-4043-af93-0b0a905fb3dd)
![posizione2](https://github.com/user-attachments/assets/412bb4da-bf3c-4293-a388-ab2e2474a7fb)

**Text**
it is possible to change the text inside the superscripts

![testo](https://github.com/user-attachments/assets/0c515e87-c105-4d5a-8169-87343b354ab9)

**Examples of customization**

![customization2](https://github.com/user-attachments/assets/16fb3921-9d8d-4c91-a903-34868b742196)
![customization1](https://github.com/user-attachments/assets/a36de99a-ed81-41a7-a27f-ae3e739b9d2e)

