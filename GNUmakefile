################################################################################
#
# GNUmakefile
#
################################################################################

%.pdf: %.md
	pandoc $< -o $@

.PHONY: all clean subdirs

MDS  := $(shell ls *md)
PDFS := $(MDS:.md=.pdf)

all: subdirs $(PDFS)

clean:
	rm -f *.pdf

subdirs:
	make -C Build
