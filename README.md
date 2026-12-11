# MLS virtual staging disclosure rules: ARMLS, CRMLS, CVR MLS

A small, machine-readable copy of the disclosure requirements for virtually staged and other digitally altered listing photos at three US MLSs, plus the state-level advertising rules that sit above them. It is meant for agents, photographers, and developers who need the same questions answered for each board: what goes on the image, whether the original photo has to travel with it, and where the disclosure lives.

**Checked December 8, 2026. Not legal advice. Rules change; verify with your MLS and broker.**

## Files

| File | Contents |
|---|---|
| `boards.csv` / `rules.json` | One row per board: rule citation, label requirement, original-photo requirement, other requirements, and the board's own source page |
| `states.csv` | State advertising rules and statutes for ten states, as summarized from public sources |

## Board tracker

| Board | On the image | Original photo | Also required | Source |
|---|---|---|---|---|
| ARMLS (Arizona), Rule 8.23 | The Flexmls "Digitally Altered" watermark is required on the photo. The older ARMLS "Virtually Staged" watermark is no longer approved. | Yes. Upload the original directly before or after the watermarked version. | Videos and virtual tours need the ARMLS watermark or "Digitally Altered" in the description. A violation is a $200 fine; fines were waived during the June-November 2026 education phase and are enforced from December 2026. | [ARMLS, Digitally Altered Media](https://armls.com/digitally-altered-media) |
| CRMLS (California), Rule 11.5.2 | "Photo Modified," "Virtually Staged," "Digitally Altered," "AI Altered," or a similar term, visible on the image. | Yes. Display the unaltered image immediately before or after the altered one. | Effective January 1, 2026, after AB 723. Real-property elements (walls, windows, cabinetry, flooring, paint, hardscape, landscape, façade, fixtures, floor plans) cannot be altered unless the property will be improved to match at close as part of the listed price. | [CRMLS](https://www.crmls.org) |
| CVR MLS (Virginia), Section 5.8.2 | "VIRTUALLY STAGED" or similar language, clearly and conspicuously on the photograph. | Yes. Include an unaltered photograph of substantially the same view. | Disclose it in the REMARKS field. An altered photo may not conceal a material defect, misstate the property's dimensions, show an impossible condition, or change elements outside the owner's control, including off-site structures and the actual view. | [CVR MLS 5.8.2](https://resourcecenter.cvrmls.com/article-5-listing-procedures/5-8-2-virtual-staging/) |

## How to read a board's rule that is not listed

Almost every virtual staging rule answers four questions. Find the board's rule page, search it for "altered," and read the answers.

1. **What counts as an alteration?** Adding furniture, removing items, swapping the sky, changing landscaping, lighting a fireplace: altered. Brightness, contrast, color, cropping, straightening, sharpening: adjustments, not alterations.
2. **Is there a required label?** Some rules name the words (CRMLS lists four). Some require the board's own watermark (ARMLS). Some say "or similar" (CVR MLS). When the board names a term, use that term.
3. **Does the original have to be there?** At all three boards above, yes. And "somewhere in the file" is not the same as "displayed beside the altered image."
4. **Where does the disclosure live?** On the image, in a structured field, in public remarks, in private remarks, or several at once.

## State rules

Two states address altered listing images in statute. California's applies to advertising beyond the MLS, so a listing that satisfies CRMLS does not automatically make a website ad compliant. Wisconsin's law takes effect in 2027 and turns on whether the ad misleads, not on a required phrase. The other states in the table rely on their commission's advertising rule ("truthful and not misleading") and the NAR Code of Ethics (Article 12, SOP 12-10). See `states.csv` for the citations.

## Primary sources

- ARMLS, *Digitally Altered Media* (Rule 8.23): https://armls.com/digitally-altered-media
- ARMLS Rules and Regulations (PDF): https://www.armls.com/docs/armls-rules-regulations.pdf
- CRMLS: https://www.crmls.org
- CRMLS Knowledgebase, *Digitally Altered Image Guidance & FAQs*: https://kb.crmls.org/knowledgebase/digitally-altered-image-guidance-faqs/
- CVR MLS Resource Center, Section 5.8.2 Virtual Staging: https://resourcecenter.cvrmls.com/article-5-listing-procedures/5-8-2-virtual-staging/
- California Business and Professions Code §10140.8 (AB 723): https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=10140.8.

## More detail

The same tracker, with the four questions explained and a disclosure line you can adapt, is maintained here: [MLS virtual staging rules tracker](https://usvirtualstaging.com/mls-virtual-staging-rules).
