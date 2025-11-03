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

### Su uso

```typescript
// Por ser simples, su uso para un link css.

const linkcss = new Link();
const elHREF = new URL("public/css/index.css", import.meta.url);
linkcss.setLink("stytlesheet", elHREF.href, { css: "text/css" });
document.addEventListener("DOMContentLoaded", () => {
    document.head.appendChild(linkcss.getLink());
});
```

Esto consigue insertar el link en el head del documento y renderízar los estilos especificados  
¿Por qué la constante `elHREF`? Está constante es para `Parcel`
---
