output:
  pdf_document:
    latex_engine: xelatex

    toc: true
    toc_depth: 5
always_allow_html: yes
mainfont: Arial
fontsize: 10pt 
geometry: margin=0.7in

params:
  data_input: "`r params$data_input`"
  year: "`r params$year`"


output file: dynamic_short.knit.md

/opt/conda/bin/pandoc +RTS -K512m -RTS dynamic_short.knit.md --to latex --from markdown+autolink_bare_uris+tex_math_single_backslash --output outputfiles_2023/blue_2023/Corn_2023p1_p4_performance_summary_pipeline_blue.tex --lua-filter /usr/local/lib/R/site-library/rmarkdown/rmarkdown/lua/pagebreak.lua --lua-filter /usr/local/lib/R/site-library/rmarkdown/rmarkdown/lua/latex-div.lua --embed-resources --standalone --table-of-contents --toc-depth 5 --highlight-style tango --pdf-engine xelatex --variable graphics --include-in-header /tmp/RtmpBrQRqt/rmarkdown-str3051436ef3f5.html --include-in-header /tmp/RtmpBrQRqt/rmarkdown-str30517297ffa.html 
! Package fontspec Error: The font "Arial" cannot be found.

! kpathsea: Running mktextfm Arial
! /usr/share/texlive/texmf-dist/web2c/mktexnam: Could not map source abbreviation A for Arial.
! /usr/share/texlive/texmf-dist/web2c/mktexnam: Need to update /usr/share/texlive/texmf-dist/fonts/map/fontname/special.map?
! mktextfm: Running mf-nowin -progname=mf \mode:=ljfour; mag:=1; nonstopmode; input Arial
! This is METAFONT, Version 2.7182818 (TeX Live 2019/Debian) (preloaded base=mf)

! /usr/share/texlive/texmf-dist/web2c/mktexnam: Could not map source abbreviation A for Arial.
! /usr/share/texlive/texmf-dist/web2c/mktexnam: Need to update /usr/share/texlive/texmf-dist/fonts/map/fontname/special.map?
! mktextfm: Running mf-nowin -progname=mf \mode:=ljfour; mag:=1; nonstopmode; input Arial
! This is METAFONT, Version 2.7182818 (TeX Live 2019/Debian) (preloaded base=mf)

! /usr/share/texlive/texmf-dist/web2c/mktexnam: Need to update /usr/share/texlive/texmf-dist/fonts/map/fontname/special.map?
! mktextfm: Running mf-nowin -progname=mf \mode:=ljfour; mag:=1; nonstopmode; input Arial
! This is METAFONT, Version 2.7182818 (TeX Live 2019/Debian) (preloaded base=mf)

! mktextfm: Running mf-nowin -progname=mf \mode:=ljfour; mag:=1; nonstopmode; input Arial
! This is METAFONT, Version 2.7182818 (TeX Live 2019/Debian) (preloaded base=mf)

! This is METAFONT, Version 2.7182818 (TeX Live 2019/Debian) (preloaded base=mf)

! kpathsea: Running mktexmf Arial

! ! I can't find file `Arial'.
! <*> ...e:=ljfour; mag:=1; nonstopmode; input Arial

! <*> ...e:=ljfour; mag:=1; nonstopmode; input Arial

! Please type another input file name
! ! Emergency stop.
! <*> ...e:=ljfour; mag:=1; nonstopmode; input Arial

! ! Emergency stop.
! <*> ...e:=ljfour; mag:=1; nonstopmode; input Arial

! <*> ...e:=ljfour; mag:=1; nonstopmode; input Arial

! Transcript written on mfput.log.

! grep: Arial.log: No such file or directory

! mktextfm: `mf-nowin -progname=mf \mode:=ljfour; mag:=1; nonstopmode; input Arial' failed to make Arial.tfm.

! kpathsea: Appending font creation commands to missfont.log.

Error: LaTeX failed to compile outputfiles_2023/blue_2023/Corn_2023p1_p4_performance_summary_pipeline_blue.tex. See https://yihui.org/tinytex/r/#debugging for debugging tips. See Corn_2023p1_p4_performance_summary_pipeline_blue.log for more info.
In addition: There were 45 warnings (use warnings() to see them)
Execution halted