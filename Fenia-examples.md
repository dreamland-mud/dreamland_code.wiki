Свалка примеров, как выполнить ту или иную задачу на Фене.

## Повесить аффект, изменяющий особенности оружия, например, winters touch
Этот аффект сделает оружие обмораживающим на 10 тиков.

```javascript
var af;

af.type = "winters touch";
af.where = .tables.affwhere_flags.weapon;
af.level = 50;
af.duration = 10;
af.bitvector = .tables.weapon_type2.frost;

obj.affectAdd(af);
```

Предварительно неплохо бы проверить, не обладает ли оружие уже какими-то необычными свойствами:
```javascript
if (obj.hasWeaponFlag("flaming shocking frost"))
    return;
```

## Повесить простой аффект на персонажа, например, backguard

Этот аффект ничего не изменяет (не задействованы поля `location`, `modifier` и т.д.), но на него есть проверка из умений `blackjack` и ему подобных.

```javascript
var af;

af.type = "backguard";
af.level = ch.modifyLevel;
af.duration = 2;
ch.affectAdd(af);
```

Более компактная запись:
```javascript
// Создать и повесить на персонажа аффект на 2 тика.
ch.affectAdd(
         .Affect("backguard", ch.modifyLevel, 2));
```
