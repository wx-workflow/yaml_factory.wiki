## Best Practices
1. An indentation of 2 spaces must be used (no tabs, no more or no less)
2. For Booleans, only `true` and `false` are allowed (no on/off, yes/no, True/False, TRUE/FALSE)
3. Comments:    
- Adding comments to blocks of YAML can really help the reader understand the YAML files.    
- The indentation level of the comment must match the current indentation level. The comment should be written above the line/block the comment applies to, with an exception that one wants to comment out a YAML block for future usage (but the indentation level should still be kept consistent).    
- Comments should have a space between the comment hash # and the start of the comment.
4. Sequences (or lists) have two styles: block style and flow style.     
- Flow style sequences have space after each comma , and no white space before opening and closing.
- Block style sequences need to be indented under the key they belong to.    
- As what style to be preferred, a thumb of rule is to choose the best readable one, usually the flow style for simple or short sequences (lists); while the block style for complicated or very long sequences.
```
example: [1, 2, 3]

state variables:
  - water_vapor_mixing_ratio_wrt_moist_air
  - air_pressure_at_surface
  - air_temperature
  - northward_wind
  - eastward_wind
  - air_potential_temperature
  - dry_air_density
  - u
  - water_vapor_mixing_ratio_wrt_dry_air
  - air_pressure
  - landmask
  - seaice_fraction
```




## References
- [yamlint Rules](https://yamllint.readthedocs.io/en/stable/rules.html)
- [An example YAML style guide](https://developers.home-assistant.io/docs/documenting/yaml-style-guide/)