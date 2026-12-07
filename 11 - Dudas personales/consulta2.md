``` dataviewjs
let paginas = dv.pages().array();
let enlacesRotos = new Map();

for (let p of paginas) {
    for (let enlace of p.file.outlinks) {
        let destino = enlace.path;

        if (!dv.page(destino)) {
            if (!enlacesRotos.has(destino)) {
                enlacesRotos.set(destino, []);
            }
            enlacesRotos.get(destino).push(p.file.link);
        }
    }
}

dv.table(
    ["Enlace inexistente", "Aparece en"],
    Array.from(enlacesRotos.entries())
       .sort((a, b) => a[0].localeCompare(b[0]))
       .map(([destino, notas]) => [
            `[[${destino}]]`,
            notas.join(", ")
        ])
);
```
