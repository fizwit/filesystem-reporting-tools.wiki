Feed back welcomed on approach to loading Postgresql database with pwalk output.  

Here is what I'm doing.

For starters, I found that I had to postprocess pwalk output before I could

`    copy pwalk (${PWALK_COLUMN_NAMES}) from stdin csv header escape \'\\\'
`

More specifically, with this bash function/perl one-liner:

```
function pppwalk {
  ## PURPOSE: pre-process pwalk output for postregsql csv:
  ##   - Parse csv into columns on-the-cheap using Perl negative lookbehind assertion
  ##     to not split on escaped commas embedded filenames (alas which exist). 
  ##     PERHAPS not longer needed?  c.f. 2.6.4 "postgres CSV fixes"
  ##   - Filter rows lacking 14 columns, reporting as anomaly
  ##   - Convert unix epochs to timestamps
  perl -F'(?<!\\),' -lane '
if (14 ne $#F) {warn "PPPWALK\t$.\tSKIPPED\t$#F columns\tPossible commas in filename?\t$_"; next}; 
@F[10..12] = map {scalar localtime $_} @F[10..12]; $_=join(q{,},@F); 
print;
' "$@"
}
export -f pppwalk
```

I'd love to get rid of this filter, and/or I welcome any suggestions for improvements.

Data is getting loaded into:

```
CREATE TABLE pwalk (
	root character varying NOT NULL, 
	inode bigint NOT NULL, 
	"parentInode" bigint NOT NULL, 
	"directoryDepth" int NOT NULL, 
	filename character varying NOT NULL, 
	"fileExtension" character varying, 
	"UID" bigint NOT NULL, 
	"GID" bigint NOT NULL, 
	st_size bigint NOT NULL, 
	st_blocks bigint NOT NULL, 
	st_mode bigint NOT NULL, 
	atime timestamp with time zone NOT NULL, 
	mtime timestamp with time zone NOT NULL, 
	ctime timestamp with time zone NOT NULL, 
	file_count bigint NOT NULL, 
	size_sum bigint NOT NULL,
--
       basename character varying NOT NULL DEFAULT '', --  basename(filename,'\.'||"fileExtension",'/'::bpchar),
       dirname character varying NOT NULL DEFAULT '' -- DEFAULT  dirname(filename,'/'::bpchar)
);

```

With basename and dirname being set on load by triggers:

```
CREATE OR REPLACE FUNCTION pwalk_after_iu_function() RETURNS trigger AS $$
BEGIN
UPDATE NEW
set basename =   basename(filename::text,'\.'||"fileExtension"::text,'/'::char),
    dirname  =   dirname(filename,'/'::bpchar);
    RETURN NEW;
END;
$$ language plpgsql;

CREATE TRIGGER pwalk_after_iu_trigger
AFTER INSERT OR UPDATE OF filename ON pwalk
FOR EACH STATEMENT 
EXECUTE PROCEDURE pwalk_after_iu_function();
```

What do you think?
