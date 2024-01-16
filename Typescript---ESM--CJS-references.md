
[Nextjs fails to detect ESM modules correctly when using exports in package.json](https://github.com/vercel/next.js/issues/39375#top)


Ran into problem with tsup generating d.ts files with incorrect export section ```export default blah``` vs ```export = blah```.

arethetypeswrong reported this as [FalseExportDefault](https://github.com/arethetypeswrong/arethetypeswrong.github.io/blob/main/docs/problems/FalseExportDefault.md)

Found a workaround in this tsup issue https://github.com/egoist/tsup/issues/572#issuecomment-1680153238 We may be able to remove "--cjsInterop --splitting" once that is addressed.

[AreTheTypesWrong with Andrew Branch](https://www.youtube.com/watch?v=8pOi1ccd280)

[The Modern Guide to Packaging your JavaScript library](https://github.com/frehner/modern-guide-to-packaging-js-library)


[Import named default is typed differently than default import (with moduleResolution: node16))](https://github.com/microsoft/TypeScript/issues/49567)

[What’s confusing about modules?](https://github.com/microsoft/TypeScript/issues/51876)