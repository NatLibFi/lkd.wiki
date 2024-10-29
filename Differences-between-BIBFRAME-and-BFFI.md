# Separating Expressions from Works

Arguably the most notable difference to the original BIBFRAME data model is that BFFI adheres to the WEMI model employed by RDA content description rules. Accordingly, we have split bf:Work into two disjoint classes bffi:Work and bffi:Expression. This also required the division of subclasses and properties of bf:Work similarly. In our initial testing, the approach seems robust and the conversion back to regular BIBFRAME is simple.

Several of the bf:Work subclasses required a corresponding subclass for both work and expression level. However, some of the subclasses are only present in one of them: Dataset, MixedMaterial, Kit, Object, StillImage and Multimedia are subclasses of bffi:Expression while Integrating and Manuscript are subclasses of bffi:Work only. (See Image 1)

![bffiWorkExpressionSubclasses](https://github.com/user-attachments/assets/22b2b15b-c920-4694-82d6-c7c6751362cb)

# Differences in identifiers and labels

We have mainly used identifiers and English labels in accordance with BIBFRAME. However, in some cases RDA takes priority. An example of this is the class bffi:Manifestation which is set as equivalent with the BIBFRAME class bf:Instance. Another example is bf:genreForm whose label in BIBFRAME is "Genre/form" while we went with the RDA version of "category of work".

For the Finnish labels, we have mostly used labels from the RDA registry or from a corresponding field or subfield of the Finnish translation of the MARC format. We also plan to add Swedish labels at a later date.

TO BE CONTINUED