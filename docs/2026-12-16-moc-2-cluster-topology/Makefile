D2DOCS = $(wildcard *.d2)
SVGDOCS = $(D2DOCS:.d2=.svg)

%.svg: %.d2
	d2 $< $@

all: $(SVGDOCS)

clean:
	rm -f $(SVGDOCS)
