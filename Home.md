# MeerKAT-related info

## Open a session on commissioning machines.
com1, com2, com3, com4 have all an individual fast SSD /scratch folder and a common spinning /scratch2 folder. You can use ssh to log in or, if you want to have a screen-like x-session:

### Open xpra shell on one of the coms
nnn is a random port number, don't use 112

```
ssh -X kat@com4.kat.ac.za
xpra start :nnn --start-child=roxterm
```

on client side then:

```
xpra attach ssh:kat@192.168.1.54:nnn
```
### Docker image of all software
To get access to preinstalled software use port 2222 when logging in (e.g. ssh -p2222 bla@com4)

## Download data from archive
In a browser use the archive browser:

```
kat-archive.kat.ac.za:8080/archive_search
```

Specify your source (IC 5264) as target, select newest to oldest as sort order and search. Copy-paste the corresponding h5 file address <pathtofile>.

On one of the coms, one of the scratch's (create subdirectory) type something like:

```
ln -s <pathtofile>
```

which will result in a <filename> in your current directory.

```
h5toms.py <h5name> --no-auto --flags '' --channel-range 20873 21639 -o "IC5264.ms" --dumptime=30
```

will then result in your IC5264.ms

## Test data sets
Location:

```
/var/kat/archive2/data/MeerKATAR1/telescope_products/2017/04/06/1491463063.h5
/var/kat/archive2/data/MeerKATAR1/telescope_products/2017/04/06/1491480644.h5
```

Manual download:

```
ln -s /var/kat/archive2/data/MeerKATAR1/telescope_products/2017/04/06/1491463063.h5
ln -s /var/kat/archive2/data/MeerKATAR1/telescope_products/2017/04/06/1491480644.h5
h5toms.py  -f --no-auto --flags '' --channel-range 20873,21639 -o "IC5264.ms" 1491463063.h5 1491480644.h5
```

## Issues and solutions

###Calculating channel ranges

Assume that the shell command calc calculates an expression and you are working in tcsh.

```
set v = 1940000
set nu_cent = `calc "1.420405752E6/(1+${v}/c)"`
set chwid = `calc 856000/32768`
set ch_cent = `calc "($nu_cent-856000)/$chwid"`
set tenmhz = `calc 10000/$chwid`
set startchan = `calc $ch_cent-$tenmhz`
set endchan = `calc $ch_cent+$tenmhz`
echo $startchan $endchan
```

This of course neglects Doppler tracking.

### Remove all calibration tables

filename.ms is the measurement set used.

```
    clearcal('<filename.ms>')
```

### Flipping uvw coordinates to the South.

The uvw coordinates have to be corrected before using CASA. In CASA:

filename.ms is the measurement set used.

```
    fixvis(vis='<filename.ms>', reuse=False)
```

### Doppler correction

In CASA (I think):
```
tb.open('<filename.ms>' + '/SPECTRAL_WINDOW', nomodify=False)
tb.putcell('REF_FREQUENCY', 0, <hydrogenfrequency>)
tb.close()
```

```
cvel(vis='<filename.ms>',
outputvis='<filename_cvel.ms>',
mode='velocity',
interpolation='linear',
outframe='bary',
restfreq= str(<hydrogenfrequency>) + 'Hz' )
```