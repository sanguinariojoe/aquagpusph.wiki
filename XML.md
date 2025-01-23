# XML

To run simulations with AQUAgpusph a [XML](https://en.wikipedia.org/wiki/XML)
input file shall be provided.
Here the format of those XML files is described.

The AQUAgpusph XML input files have always the same basic structure:

´´´
<?xml version="1.0" ?>
<sphInput>
</sphInput>
´´´

where the payload is meant to be added between the ´<sphInput>´ and
´</sphInput>´ tags, i.e. the ´<sphInput>´ section.
The payload into such section is not parsed line by line, but it is parsed on
the following order:

 1. ´<Include>´ [elements](#Include) with the attribute ´when="begin"´ (the default option)
 2. ´<Settings>´ [section](#Settings)
 3. ´<Variable>´ [section](#Variable)
 4. ´<Definitions>´ [section](#Definitions)
 5. ´<Tools>´ [section](#Tools)
 6. ´<Reports>´ [section](#Reports)
 7. ´<Timing>´ [section](#Timing)
 8. ´<ParticlesSet>´ [section](#ParticlesSet)
 9. ´<Include>´ [elements](#Include) with the attribute ´when="end"´

## Include

## Settings

## Variable

## Definitions

## Tools

## Reports

## Timing

## ParticlesSet
