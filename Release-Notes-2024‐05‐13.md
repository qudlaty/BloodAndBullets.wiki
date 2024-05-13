New Features:

- Added a new energy weapon type `RechargeableWeapon`
  - Rechargeable Weapons can't be manually reloaded, so they don't have a reload button
  - Each shot takes one charge
  - They recharge over time - gaining one new charge at the end of every turn
  - Recharging works whether the weapon is equipped, or stored in the inventory
  - Recharging does not work when the weapon is dropped on the ground
  - CAUTION: Do not attempt to fire the weapon with zero (0) charges, it will short circuit and stop charging!

- Added a first weapon of this type: `R40 Rechargeable Laser`
  - It has been issued to `Robot` entity
  - This weapon starts with just one charge

- Further enhanced both the component and stories for [FancyButton](https://qudlaty.github.io/BloodAndBullets/storybook-static/?path=/story/components-fancybutton--default)
