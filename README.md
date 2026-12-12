# Reflexão

**Quais as vantagens e desvantagens de usar Tailwind CSS em vez de arquivos CSS tradicionais na componentização do React?**

Vantagens: o estilo fica junto do componente, então não é preciso ficar trocando de arquivo nem inventando nomes de classe. Fica fácil criar variações com props, só trocando as classes. E o Tailwind gera só as classes que foram usadas, deixando o CSS final pequeno.

Desvantagens: o JSX fica cheio de classes e mais difícil de ler. É preciso aprender os nomes das classes do Tailwind. E classes montadas dinamicamente, como `bg-${cor}-500`, não funcionam porque o Tailwind não consegue encontrá-las no código, então é melhor deixar as classes completas escritas.
