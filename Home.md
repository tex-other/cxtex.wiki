CXTeX from <http://www.metatex.org/cxtex/>

Mentioned there as “A hand-converted C version of TeX”

See also Taco Hoekwater's article [De CXTeX distributie](http://www.metatex.org/docs/maps30-paper.pdf)

And <https://tex.stackexchange.com/questions/385490/how-to-run-cxtex>

Something I wrote earlier and now I don't understand, just dumping here:

```
mkdir cxtex && cd cxtex
wget http://metatex.org/cxtex/cxtex-source-0.51.tar.gz
tar xvfz cxtex-source-0.51.tar.gz
cd cxtex-0.51/

- In `cpdfetex/pdftex/writet1.c` globally rename `cs_count` to some other name (I used `cs_count_here`). Reason: There's a conflict between

    EXTERN int cs_count; /* total number of known identifiers */

on line 29 of `cpdfetex/hash.h`, and `cpdfetex/pdftex/writet1.c` which has

    static int cs_count, cs_size, cs_size_pos;

on line 238, besides other mentions of `cs_count`.

- In `texutil/perlemu.h` and `texutil/perlemu.c` and `texutil/texexec.c`, globally rename `strndup` to some other name consistently (I used `strndup_here`). Reason: there's a standard function called `strndup` in libc. (Note: You may also be able to just get rid of the definition in `strndup` in the files `texutil/perlemu.{h,c}`, so that that `texutil/texexec.c` uses the standard libc function. It will probably work, but I haven't tried this.)


- Edit `cpdfetex/types.h` to change

    typedef long int integer;

to

    typedef int integer;

Reason: When dumping format files, `dump_int` (in uses type `integer`, while `undump_int` seems to be often called with something of type `int`. When I was compiling it, for my combination of compiler and machine architecture, we had `integer` being 8 bytes and `int` being 4 bytes, which is incompatible. There may be other and better solutions to this problem, but this is what I did.

In Makefile (the top-level one, inside `cxtex/cxtex-0.51`), remove the mentions of the `.exe` files: change

    all:
    	cd texk/kpathsea && $(MAKE)
    	cd cpdfetex && $(MAKE)         && cp cpdfetex.exe cpdfetex ../built
    	cd texutil  && $(MAKE) texutil && cp texutil.exe  texutil  ../built
    	cd texutil  && $(MAKE) texexec && cp texexec.exe  texexec  ../built

to

    all:
    	cd texk/kpathsea && $(MAKE)
    	cd cpdfetex && $(MAKE)         && cp cpdfetex ../built
    	cd texutil  && $(MAKE) texutil && cp texutil  ../built
    	cd texutil  && $(MAKE) texexec && cp texexec  ../built

Reason: We aren't building on Windows, so there won't be any `.exe` files.

With these changes, we are ready to compile:

    make

Note that there are lots of warnings, including warnings of undefined behaviour and array out-of-bounds accesses. This indicates the codebase isn't quite perfect. When `make` is done, three binaries are created in `built/`: `cpdfetex`,  `texexec`, and `texutil`. There's still some work before they can be used.

Move to a particular directory -- I just went up one level, to my `cxtex` directory:

    cd ..

Create a pdftex.cfg file:

    touch pdftex.cfg

Copy plain.tex:

    cp /usr/share/texlive/texmf-dist/tex/plain/base/plain.tex .

Copy all the files it references (fonts and hyphenation):

    cp /usr/share/texlive/texmf-dist/fonts/tfm/public/cm/{cmr{10,9,8,7,6,5},cmmi{10,9,8,7,6,5},cmsy{10,9,8,7,6,5},cmex10,cmss10,cmssq8,cmssi10,cmssqi8,cmbx{10,9,8,7,6,5},cmtt{10,9,8},cmsltt10,cmsl{10,9,8},cmti{10,9,8,7},cmu10,cmmib10,cmbsy10,cmcsc10,cmssbx10,cmdunh10}.tfm .
    cp /usr/share/texlive/texmf-dist/fonts/tfm/public/knuth-lib/manfnt.tfm .
    cp /usr/share/texlive/texmf-dist/tex/generic/hyphen/hyphen.tex .

Dump format file:

    ./cxtex-0.51/built/cpdfetex -ini plain.tex '\dump'

This creates a file called `plain.efm`. And now cxtex is usable!

Create a test file:

    echo "hello \bye" > hello.tex

and run it through TeX!

    ./cxtex-0.51/built/cpdfetex -efm=plain hello.tex

I've tried this with a few example plain-TeX files like "story.tex" and even "xii.tex", it works.

But when I tried `gentle.tex`, it only got through four pages (one of them happens to be an empty page) before failing with:

    ! This can't happen (mlist4).
    \Big ...eft #1\vbox to11.5\p@ {}\right .\n@space $
                                                      }}
    l.477 \line{4.~$\Bigl\{
                           $Groups, $\bigl\{$Groups, $\{$and More%


Trying to get LaTeX working: copy these files: `texmf-dist/tex/latex/base/*` and `texmf-dist/fonts/tfm/public/latex-fonts/*.tfm`

    ./cxtex-0.51/built/cpdfetex -ini

and hit *

then

\input latex.ltx
```