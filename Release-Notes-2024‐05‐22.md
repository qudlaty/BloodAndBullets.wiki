New Features: 
- All Inventory Lists now have an `X` close button in top-right corner
- An Info Panel has been added, which shows Item or Entity details, including description and stats 
  - Info Panel Switch Button has also been added to Items and Entities. This button `ⓘ` opens the Info Panel
- All Items and Entities have been given a description 
- Some Entities gained a customizable military `rank`
- A new weapon: `G17` has been added
- All weapons have had their stats fine-tuned to offer better variety
- When trying to attack without an equipped weapon, a cursor message now appears, saying "No Weapon Equipped"
- Stories have been added for components [EntityCard](https://qudlaty.github.io/BloodAndBullets/storybook-static/?path=/story/components-entitycard--default), [InventoryItem](https://qudlaty.github.io/BloodAndBullets/storybook-static/?path=/story/components-inventoryitem--m-37-custom-interact-button-text), [InfoPanel](https://qudlaty.github.io/BloodAndBullets/storybook-static/?path=/story/components-infopanel--m-40-info-without-title), [InfoPanelSwitchButton](https://qudlaty.github.io/BloodAndBullets/storybook-static/iframe.html?args=&id=components-infopanelswitchbutton--m-40-info-without-title&viewMode=story)
  - InventoryItem and EntityCard have been refactored to make them work better in isolation

Fixes: 
- Rechargeable energy weapon will now regain the amount of charges according to it's recharge power, instead of always recharging 1
- Minor issues with Inventory Item buttons positioning have been fixed
