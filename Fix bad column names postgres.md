**<span style="color:purple">pangres.fix&#95;psycopg2&#95;bad&#95;cols</span>_(df: pandas.core.frame.DataFrame, replacements={'%': '', '(': '', ')': ''}) -> pandas.core.frame.DataFrame_**


Replaces '%', '(' and ')' (characters that won't play nicely or even
at all with psycopg2) in column and index names in a deep copy of df.
This is a workaround for the unresolved issue
described here: https://github.com/psycopg/psycopg2/issues/167


**IMPORTANT**:
You will need to apply the same changes in the database as
well if the SQL table already exists for a given DataFrame.
Otherwise you will for instance end up with a column
"total_%" and "total_" in your SQL table.

#### Parameters
* df : <b><i>pd.DataFrame</i></b> 
* replacements : <b><i>dict {'%':str, '(':str, ')':str}, default {'%':'', '(':'', ')':''}</i></b>  The keys '%', '(' and ')' are mandatory.
	There cannot be any extra keys.

#### Returns
* new_df : <b><i>pd.DataFrame</i></b> 

#### Examples
* fix bad col/index names with default replacements (empty string for '(', ')' and '%')
```python
import pandas as pd
df = pd.DataFrame({'test()':[0],
                   'foo()%':[0]}).set_index('test()')
print(df.to_markdown())
```
|   test() |   foo()% |
|---------:|---------:|
|        0 |        0 |

```python
df_fixed = fix_psycopg2_bad_cols(df)
print(df_fixed.to_markdown())
```
|   test |   foo |
|-------:|------:|
|      0 |     0 |

* fix bad col/index names with custom replacements - you MUST provide replacements for '(', ')' and '%'!
```python
import pandas as pd
df = pd.DataFrame({'test()':[0],
                   'foo()%':[0]}).set_index('test()')
print(df.to_markdown())
```
|   test() |   foo()% |
|---------:|---------:|
|        0 |        0 |

```python
df_fixed = fix_psycopg2_bad_cols(df, replacements={'%':'percent', '(':'', ')':''})
print(df_fixed.to_markdown())
```
|   test |   foopercent |
|-------:|-------------:|
|      0 |            0 |