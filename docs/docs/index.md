# Swiggy-recommendation-system documentation!

## Description

This is a recommendation system of swiggy which works on 3 pillars i.e content based reco , user based reco and item based reco

## Commands

The Makefile contains the central entry points for common tasks related to this project.

### Syncing data to cloud storage

* `make sync_data_up` will use `aws s3 sync` to recursively sync files in `data/` up to `s3://swiggy-bucket/data/`.
* `make sync_data_down` will use `aws s3 sync` to recursively sync files from `s3://swiggy-bucket/data/` to `data/`.


