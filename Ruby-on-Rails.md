#Instalar Rails com proxy
gem install rails --http-proxy=http://ip:porta

#Resolver problema de proxy com o comando Bundle install
set HTTP_PROXY=http://ip:porta

#CRUD em Ruby on Rails
* rails new appwebexemplo
* cd appwebexemplo
* bundle install
* rails server
* rails generate scaffold appwebexemp nome:string endereco:string
* rake db:migrate

#Tutorial de Ruby do GURU-SP
http://guru-sp.github.io/tutorial_ruby/