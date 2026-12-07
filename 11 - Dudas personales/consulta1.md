```dataviewjs 
let paginas = dv.pages();
let huerfanas = paginas.filter(p => {
	let enlacesEntrantes = dv.pages(`[[${p.file.path}]]`);
	return enlacesEntrantes.length === 0;
});

dv.table(["Nota"], huerfanas
   .sort(p => p.file.name, 'asc') 
	.map(p => [p.file.link]) 
);
```
