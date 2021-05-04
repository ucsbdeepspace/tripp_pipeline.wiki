The easiest way to describe how the pipeline works is with an example. Here's a "standard" run, which aligns, subtracts (combining implicitly), and extracts transient candidates.

```
$ sdi read -d /path/to/fits_dir/ align subtract extract write -d /path/to/output
```

Running `sdi` alone will give you a list of commands that you can chain between `read` and `write` (you can also culminate in `display` rather than `write`, or do both in sequence).

## The Details

The pipeline is basically like a game of hot potato. The first command goes and finds a potato, and then this potato is passed from command to command, with each command making changes to the potato as necessary.

## HDULS 
Each potato is an HDUL: a list of HDUs. Each HDUL can have any number of HDUs, each of which is referred to by an 'extname'. For example, LCO fits files unpack into HDULs with a 'SCI' HDU and 'CAT' hdu. `hdul[extname]` (e.g. `hdul["CAT"]`) will give you the HDU with the corresponding extname.

## Specific Topics:

[AdaptiveBramich](https://github.com/ucsbdeepspace/sdi_pipeline/wiki/AdaptiveBramich)

[Git Basics](https://github.com/ucsbdeepspace/sdi_pipeline/wiki/Git-Basics)
