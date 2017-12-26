@solvaholic's Chrony troubleshooting notes.

# Chrony not using sources

`chronyc sources` says it has the configured sources, but doesn't reach them:

```
210 Number of sources = 2

  .-- Source mode  '^' = server, '=' = peer, '#' = local clock.
 / .- Source state '*' = current synced, '+' = combined , '-' = not combined,
| /   '?' = unreachable, 'x' = time may be in error, '~' = time too variable.
||                                                 .- xxxx [ yyyy ] +/- zzzz
||                                                /   xxxx = adjusted offset,
||         Log2(Polling interval) -.             |    yyyy = measured offset,
||                                  \            |    zzzz = estimated error.
||                                   |           |                         
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^? some-server-name-listed-h     0  10     0   10y     +0ns[   +0ns] +/-    0ns
^? some-other-name-listed-he     0  10     0   10y     +0ns[   +0ns] +/-    0ns
```

Notice the `?`, the Stratum `0`, the LastRx `10y`, and all those zeroes.

## But where's it getting its time?!

Use `chronyc tracking` to see where it gets its time. For example:

```
Reference ID    : 127.127.1.1 ()
Stratum         : 10
Ref time (UTC)  : Wed Dec 20 18:31:00 2017
System time     : 0.000000000 seconds fast of NTP time
Last offset     : +0.000000000 seconds
RMS offset      : 0.000000000 seconds
Frequency       : 500.000 ppm fast
Residual freq   : +0.000 ppm
Skew            : 0.000 ppm
Root delay      : 0.000000 seconds
Root dispersion : 0.000001 seconds
Update interval : 0.0 seconds
Leap status     : Not synchronised
```

Notice Stratum `10` and that local address. `127.127.1.1` is how chrony addresses the local, reference clock.

## Test access to configured sources

Run `mtr` against each address `dig` returns for each configured pool or server name. Log the outputs to a file.

```
outpath="/tmp"
for i in $( egrep "^(pool|server)" /etc/chrony/chrony.conf | awk '{print $2}' ); do
  outfile="$outpath/mtr-$i.txt"
  echo -e "Checking $i..." > $outfile
  for j in $( dig +short "$i" ); do
    echo -e "\n === $j === \n"
    mtr -n -c 3 -w -u -P 123 "$j"
  done >> $outfile
done
```
