Somebody asked this in a reddit thread, so here's the answer for reference:

* The generated parser is much smaller than picocli, can be as small as 206 lines / 5.5kB in source form, if you define few options. For comparison, picocli is currently around 18.4k lines / 1.2MB.
* No runtime dependency.
* You can read and debug your parsing loop directly.
* I have not measured it yet, but it should be substantially faster.
* Parser configuration is validated at compile time, so that's one less thing that can go wrong.