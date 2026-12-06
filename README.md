# grocery-scan

A Claude skill for grocery shopping. Send a photo of a product, its ingredient
list, its nutrition label or its barcode (or just type the product name) and get:

- an ingredient score out of 100, with the math shown
- red flags: seed oils, artificial colors and sweeteners, maltodextrin, preservatives
- the macros, and whether the product fits your goal (cutting, muscle, eating healthy)

It asks two questions the first time: your goal, and what "healthy" means to you
(strict organic and non-GMO, organic preferred, or clean ingredients). After that
it remembers them. When the photo doesn't show the ingredients, it looks the
product up in Open Food Facts by barcode or name and says so on the card.

You can look a product up by name, but for the most exact result take a photo of
the ingredient list and nutrition facts: a name can match a different size,
flavor or year than the package in your hand.

## Install

Download `grocery-scan.skill` from this repo and open it in Claude, or copy the
`grocery-scan/` folder into your skills directory. Then say "grocery shopping".

## Files

- `grocery-scan/SKILL.md`: how a session runs and how the score is worked out
- `grocery-scan/references/ingredients.md`: the full watch list and points

Not medical advice and not an allergy safety tool.
