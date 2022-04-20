Welcome to the velocyto-loom-bug wiki!
by default, velocyto count mt counts by searching chrMT, not chrM, which is the same in ref gtf...
refer:
https://github.com/velocyto-team/velocyto.py/issues/318


when you need splice infor, just copy them from loom to the matrix:

ldata = scv.read(filename.loom, cache=True)
adata = scv.utils.merge(adata, ldata)
