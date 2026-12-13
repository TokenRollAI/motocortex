# Interface content and localization

Help the person anticipate the effect of a control and recognize the same object across the product. Use the established glossary, including in documentation and user-facing errors.

## Make the action specific

Use a concrete label such as "Send invoice" or "Delete 3 drafts". Repeat the key verb when asking for confirmation and reporting the outcome. For a destructive choice, name what will be lost and make the safe way back clear. Keep initial focus away from unexpected destructive actions.

Place errors where the person can fix them. "Enter a date after 16 November 2026" explains which date will work. Keep their input intact and leave diagnostic codes available as secondary detail.

## Give each language room

Try longer translations, tall scripts, and narrow layouts. Let labels wrap and containers grow. Translate complete messages with named placeholders so translators control word order and agreement. With ICU MessageFormat, include the locale's plural forms and the required `other` fallback.

Keep stored values independent of presentation. Use the system's canonical formats for time and money and locale-aware formatters such as `Intl` for dates, numbers, and currencies. Check the actual currency precision and time zone.

In right-to-left layouts, mirror reading order, navigation, and directional progression. Preserve the orientation of numerals, URLs, media controls, refresh symbols, and physical objects. Let people recognize their language by its own name.
