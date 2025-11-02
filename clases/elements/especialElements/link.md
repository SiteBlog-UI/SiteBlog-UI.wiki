# `elements/especialElements/`

> ## Link

```typescript
export class Link extends CreateElement<"link"> {
    constructor() {
        super("link");
    }

    public setLink(
        rels: string,
        hrefs: string,
        linkType?: TypesLink,
        title?: string,
    ) {
        if (linkType) {
            if (linkType.atom) {
                this.setAttributesTag("rel", rels);
                this.setAttributesTag("href", hrefs);
                this.setAttributesTag("type", linkType.atom);
                this.setAttributesTag("title", title!);
            }
            if (linkType.css) {
                this.setAttributesTag("rel", rels);
                this.setAttributesTag("href", hrefs);
                this.setAttributesTag("type", linkType.css);
            }
            if (linkType.favicon) {
                this.setAttributesTag("rel", rels);
                this.setAttributesTag("href", hrefs);
                this.setAttributesTag("type", linkType.favicon);
            }
            if (linkType.manifest) {
                this.setAttributesTag("rel", rels);
                this.setAttributesTag("href", hrefs);
            }
            if (linkType.print) {
                this.setAttributesTag("rel", rels);
                this.setAttributesTag("href", hrefs);
                this.setAttributesTag("media", linkType.print);
            }
            if (linkType.rss) {
                this.setAttributesTag("rel", rels);
                this.setAttributesTag("href", hrefs);
                this.setAttributesTag("type", linkType.rss);
                this.setAttributesTag("title", title!);
            }
        }
    }

    public getLink(): Node {
        return this.getElement();
    }
}
```

---
