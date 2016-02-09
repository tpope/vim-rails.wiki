Find here some common projection recipes for gems. For more information on how
to use them, consult `:help rails-projections`.

* [Activeadmin](#activeadmin)
* [Fabrication](#fabrication)

## Activeadmin
```viml
let g:rails_gem_projections = {
  \ "activeadmin": {
  \   "app/admin/*.rb": {
  \     "command": "admin",
  \     "affinity": "model",
  \     "alternate": "app/models/{}.rb",
  \     "template": "ActiveAdmin.register {} do\nend"}}
}
```

## Fabrication
```viml
let g:rails_gem_projections = {
  \ "fabrication": {
  \   "spec/fabricators/*_fabricator.rb": {
  \     "command": "fabricator",
  \     "affinity": "model",
  \     "alternate": "app/models/{}.rb",
  \     "related": "db/schema.rb#{plural}",
  \     "test": "spec/models/{}_spec.rb",
  \     "template": "Fabricator :{} do\nend"}}
}
```

## FactoryGirl
```viml
let g:rails_projections = {
  \ "spec/factories/*.rb": {
  \   "command": "factory",
  \   "affinity": "model"
  \ }}
```viml
