# PROMPTS

Stack : HTML + Tailwind via Play CDN already loaded in <head>, don't change this.
Scope : edit only the <section id="features"> of the page

Complete the features section of the Mos Eisley Cantina landing page :

- A centered heading block with a small uppercase eyebrow "What you find inside" and a h2 title "A booth for every kind of trouble".
- Layout : 3 cols in md and only one in mobile with a gap-6.
- Color palette : violet, fuschia, amber and slate. NO CUSTOM COLORS.
- Each cards in the features section are <article> with an icon box with `class="size-12 rounded-xl bg-violet-500/10"`
- Cards design use `rounded-2xl, bg-white/[0.03], border border-white/10, backdrop-blur`.
- Add a nice hover effect on each card, making the card lift with a transition
- Don't forget accessibility like labels for region linked to title id or aria hidden for icons.

Copy these text exactly in the blocks:

- Live music nightly. Sunset to sunrise, loud enough to drown out a bounty hunter.
- Smugglers welcome. No questions asked. Back booths, no records kept.
- Droids: see house policy. Limits on the floor. Power-down recommended.

## CHANGES AFTER GENERATION

- Deleted the class `group` on <article> cards that does not exist in Tailwind.
