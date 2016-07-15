This page explains how we generate Open Contracting Identifier in Resourcecontract.org

Each Open Contracting Identifier includes a uniform number pattern (i.e. ocds-591adf) followed by country code, and random nine numbers then category of the document.

Here is the format for it.

`ocds-591adf-[country code][random 9 numbers][rc or olc]`

Example:

`ocds-591adf-SL5260114002RC`


In case of associated document it will contain parent Open Contracting Identifier along with contract id of associated document like below:

`[Parent OCID]-[Contract ID]`

Example:

`ocds-591adf-SL5260114002RC-1563`


Note:
- Open Contracting Identifier will be re-generate whenever country, category or parent contract get updated.

