Eventually, this page should hold the formulas for calculating each tank stat (hp, shields, RoF, damage, etc). For now, I'm just going to dump the Hull Strength formula here. 

***
### Terms:  
• **Base**: Tank's default stat  
• **Au**: Augment bonus  
• **Pr**: Prism bonus (combined)  
• **Rb**: Region bonus  
• **P1**: First Pod bonus  
• **P2**: Second Pod bonus  
• **St**: Stim bonus  
• **Ce**: Cell bonus  
• **Dr**: Drip bonus  
• **Mo**: Mod bonus (combined?)  
_Notes: All percent bonuses in decimal form. Lone wolf bonus is not included. Stim placement in HP function is speculative, for now._

### Formulas:

• **Hull Strength** = (**Base** • (1 + **Au** + **Pr** + **Rb**) • (1 + **P1**) • (1 + **P2**) • (1 + **St**) • (1 + **Ce**))  
_E.g. 2643 = (700 • (1 + 0.12 + 0.394 + 0.5) • (1 + 0.25) • (1 + 0.2) • (1 + 0) • (1 + 0.25))_