### Flux

The json format is:

```javascript
{"reaction-id1": 0.200, "reaction-id2": 0.450}
```

### Using SimPheny maps

If you are using maps imported from SimPheny with a version of Escher < v0.3.2, then you may encounter a bug ([#25](https://github.com/zakandrewking/escher/issues/25)) where flux colors do not appear on the arrows, but the fluxes do appear in the reaction text.

This is a known issue with Simpheny maps. The solution is to add new entries to the flux object, where the keys are the reaction *names* and values are the fluxes. For this case, you would have:

```javascript
{ "ACONTa": 7.0,
  "ACONTb": 7.0,
  "aconitase (half-reaction A, Citrate hydro-lyase)": 7.0,
  "aconitase (half-reaction B, Isocitrate hydro-lyase)": 7.0}
```

That hack will fix your map. This will be fixed in the next release, v0.4.0.