# Change_magazine
A easier way to change magazines in T2K4 for FoundryVTT

This macro is made to simplify the mag change for a Assault Rifle, You can modify the code so you can change the mag for the weapon you using at the moment-

// Define weapon type you're searching for (e.g., "Assault Rifle")
const desiredWeaponType = "Assault Rifle"; // Remove this line

// Find the equipped weapon matching the desired type
const weapon = actor.items.find(i =>
  i.type === "weapon" &&
  i.system.equipped && // Remove &&
  i.system.itemType?.toLowerCase() === desiredWeaponType.toLowerCase() // Remove this line
);

