# Cauldron
A container to contain water, it can contain water enough to fill up 3 glass/ potion bottles (lottpotion:glass [For normal brewing])(lottpotion:potion_bottle [For potion brewing]) You can refill it with a bucket of water.
# Potion Brewer (Create normal potions)
Combine a material & glass bottle with water & cook & create potions. Potion Brewers only works for potions and recipes for any other cooking items will not work in it. Note that you can only brew one potion at a time in the potion brewer.
## Potions
Strong Athelas Brew--> 8 hearts + Speed increase for 60 sec

Weak Athelas Brew-->  4 hearts + Speed increase for 30 sec

Strong Orc Draught  --> Remove 8 hearts

Weak Orc Draught --> Remove 4 hearts

Ent Draught --> Full health + Slower speed for 60 sec.

Limpë (Clears all speed effects for 60 sec(by overlapping them) & add 1/2 heart)

# Normal Brewer (Create alcoholic drinks)
Combine a material & glass cup with water & cook & create alcoholic drinks. Brewers only works for alcoholic drinks and recipes for any other cooking items will not work in it. Note that you can only brew miruvor & strong wine one at a time.
## Drinks that can be created
Miruvor (Heals 1/2 heart) + Speed increase for 60 sec

Beer (Heals 3 hearts)

Wine (Heals 3 hearts)

Strong Wine (Heals 8 health) but confusion for 60 sec

# Recipes
### Potions:
lottfarming:athelas 3 + lottpotion:water_bottle 1 = lottpotion:weakathelasbrew 1

lottfarming:athelas 3 + lottpotion:weakathelasbrew 1 = lottpotion:strongathelasbrew 1

bones:bones + lottpotion:water_bottle 1 = "lottpotion:weakorcdraught 1

bones:bones 6 + lottpotion:weakorcdraught 1 = lottpotion:strongorcdraught 1

default:tree 99 + lottpotion:water_bottle 1 = lottpotion:entdraught 1

lottplants:elanor 3 + lottpotion:water_bottle 1 = lottpotion:limpe 1

### Drinks:
lottfarming:berries 6 + lottpotion:wine 1 = lottpotion:strongwine 1

lottfarming:berries 5 + lottpotion:water_glass 1 = lottpotion:wine 1

farming:wheat 3 + lottpotion:water_glass 1 = lottpotion:beer 1

lottplants:niphredil_fake 3 + lottpotion:water_glass 1 = lottpotion:miruvor 1

lottplants:honey 6 + lottpotion:water_glass 1 = lottpotion:mead 1

default:apple 6 + lottpotion:water_glass 1 = lottpotion:cider 1

lottfarming:barley 6 + lottpotion:water_glass 1 = lottpotion:ale
### Crafting
lottpotion:brewer

{'group:wood', 'group:wood', 'group:wood'},

{'group:wood', '', 'group:wood'},

{'group:wood', 'default:steel_ingot', 'group:wood'},

lottpotion:cauldron_empty

{'default:steel_ingot', '', 'default:steel_ingot'},

{'default:steel_ingot', '', 'default:steel_ingot'},

{'default:steel_ingot', 'default:steel_ingot', 'default:steel_ingot'},

lottpotion:potion_brewer

{'default:steel_ingot', 'default:steel_ingot', 'default:steel_ingot'},

{'', 'default:steel_ingot', ''},

{'group:stone', 'group:stone', 'group:stone'},

'lottpotion:glass 1',

{'vessels:drinking_glass'},

'lottpotion:potion_bottle 1',

{'vessels:glass_bottle'},