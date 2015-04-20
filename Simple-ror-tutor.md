* [MVC](https://www.railstutorial.org/book/toy_app#sec-mvc_in_action)
M:model V:view C:controller
* In order to create MVC, use:
`rails generate (or'g') scaffold "name"`
* If you just had made a mistake, and want to undo scaffold or undo db:migrate[UNDO someting](https://www.railstutorial.org/book/static_pages#cha-3_footnote-ref-2)


  ` $ rails generate controller StaticPages home help`


  `$ rails destroy  controller StaticPages home help`
* test integration (https://www.railstutorial.org/book/filling_in_the_layout#sec-layout_link_tests)

  `$ rails generate integration_test site_layout`

  `$ bundle exec rake test:integration`
* In order to reset your database
  `bundle exec rake db:migrate:reset`