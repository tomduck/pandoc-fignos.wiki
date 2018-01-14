
Development
===========

This page should be used for documentation in support of Issue discussions.


Docx Output
-----------

As per [Issue #34](https://github.com/tomduck/pandoc-fignos/issues/34), docx's native capabilities should be used for figures, captions and numbering.  Pandoc-fignos should take an approach similar to what it does for LaTeX and html output.

Note: I (@tomduck) am not a Word user.  I'm going to need good advice from users to come up with a solution to this problem.

### Output from Pandoc ###

Consider a very simple document, represented in markdown as follows:

    ![Caption.](plot.png){#fig:1}
    
    Ref to +@fig:1.

I processed this document with pandoc 2.1 and the pandoc-fignos filter, producing a docx file.  The OOXML can be viewed by unziping the docx file (into a new directory, otherwise it will spam your current one) and look at `word/document.xml`.  Here is the result, formatted for easy viewing:

~~~
<?xml version="1.0" encoding="UTF-8"?>
<w:document xmlns:w="http://schemas.openxmlformats.org/wordprocessingml/2006/main" xmlns:m="http://schemas.openxmlformats.org/officeDocument/2006/math" xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:v="urn:schemas-microsoft-com:vml" xmlns:w10="urn:schemas-microsoft-com:office:word" xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main" xmlns:pic="http://schemas.openxmlformats.org/drawingml/2006/picture" xmlns:wp="http://schemas.openxmlformats.org/drawingml/2006/wordprocessingDrawing">
  <w:body>
    
    <w:p><w:bookmarkStart w:id="0" w:name="fig:1" /><w:r><w:t /></w:r></w:p>
    
    <w:p>
      <w:pPr><w:pStyle w:val="CaptionedFigure" /></w:pPr>
      <w:r>
        <w:drawing>
          <wp:inline>
            <wp:extent cx="1473200" cy="1460500" />
            <wp:effectExtent b="0" l="0" r="0" t="0" />
            <wp:docPr descr="Figure 1: Caption." title="" id="1" name="Picture" />
            <a:graphic>
              <a:graphicData uri="http://schemas.openxmlformats.org/drawingml/2006/picture">
                <pic:pic>
                  <pic:nvPicPr>
                    <pic:cNvPr descr="plot.png" id="0" name="Picture" />
                    <pic:cNvPicPr><a:picLocks noChangeArrowheads="1" noChangeAspect="1" /></pic:cNvPicPr>
                  </pic:nvPicPr>
                  <pic:blipFill><a:blip r:embed="rId21" /><a:stretch><a:fillRect /></a:stretch></pic:blipFill>
                  <pic:spPr bwMode="auto">
                    <a:xfrm><a:off x="0" y="0" /><a:ext cx="1473200" cy="1460500" /></a:xfrm>
                    <a:prstGeom prst="rect"><a:avLst /></a:prstGeom>
                    <a:noFill />
                    <a:ln w="9525"><a:noFill /><a:headEnd /><a:tailEnd /></a:ln>
                  </pic:spPr>
                </pic:pic>
              </a:graphicData>
            </a:graphic>  
          </wp:inline>
        </w:drawing>
      </w:r>
    </w:p>
    
    <w:p>
      <w:pPr><w:pStyle w:val="ImageCaption" /></w:pPr>
      <w:r><w:t xml:space="preserve">Figure 1: Caption.</w:t></w:r>
    </w:p>
 
    <w:bookmarkEnd w:id="0" />
      
    <w:p>
      <w:pPr><w:pStyle w:val="BodyText" /></w:pPr>
      <w:r><w:t xml:space="preserve">Ref to fig.</w:t></w:r>
      <w:r><w:t xml:space="preserve"> </w:t></w:r>
      <w:hyperlink w:anchor="fig:1">
        <w:r><w:rPr><w:rStyle w:val="Hyperlink" /></w:rPr><w:t xml:space="preserve">1</w:t></w:r>
      </w:hyperlink>
      <w:r><w:t xml:space="preserve">.</w:t></w:r>
    </w:p>
    
    <w:sectPr />
    
  </w:body>
</w:document>
~~~

There are four paragraph elements, encapsulated in `<w:p>...</w:p>` tags.  They are:

 1. The bookmark start;
 2. The figure;
 3. The figure caption; and
 4. The "Ref to Fig. 1." text and link.

Between paragraphs 3 and 4 is a bookmark end tag.

### Questions ###

The following questions need to be answered; discuss in [Issue #34](https://github.com/tomduck/pandoc-fignos/issues/34), please.

 1. Is the bookmarking done correctly?  (Note to self: Why aren't the bookmark start and end encapsulated in a single paragraph?  What I have coded in `pandoc_fignos.py` seems to come out differently.)

 2. Is the figure ooxml in paragraph 2 correct?  I know there are various ways of writing the ooxml to embed a figure.  What is best?  I will likely need to override pandoc's implementation in any case.

 3. How should the figure number be written into the caption?  At present the number is hard-coded.  Docx's native capabilities should be used instead (i.e., something equivalent to LaTeX's `\label` macro).

 4. How should the reference number be written into paragraph 4?  At present the number is hard-coded.  Docx's native capabilities should be used instead (i.e., something equivalent to LaTeX's `\ref` macro).


### To do ###

The answers to the above questions can presumably be obtained by creating a Word document and unpacking the document.xml file.  The Word document should be as close as possible to the markdown document I give above.  Please note the Word version.