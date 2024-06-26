For a table, the ideal Pelican Markdown settings are:

```markdown
| col1 | col2 | col3 |
|------+------+------|
| row1 | data | data |
| row2 | data | data |
```

Should produce
<table>
<tbody>
<tr>
<th>col1</td>
<th>col2</td>
<th>col3</td>
</tr>
<tr>
<td>row1</td>
<td>data</td>
<td>data</td>
</tr>
<tr>
<td>row1</td>
<td>data</td>
<td>data</td>
</tr>
</tbody>
</table>

Complete with 

```markdown
| col1 | col2 | col3 |
|------+------+------|
| row1 | data | data |
| row2 | data | data |
```

== `<table>` modifier ==

Should produce
<table class="text" style="color:red">
<tbody>
<tr>
<th>col1</td>
<th>col2</td>
<th>col3</td>
</tr>
<tr>
<td>row1</td>
<td>data</td>
<td>data</td>
</tr>
<tr>
<td>row1</td>
<td>data</td>
<td>data</td>
</tr>
</tbody>
</table>

Complete with 