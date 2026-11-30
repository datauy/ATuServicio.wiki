#File /Gemfile.rb -> gem 'activeadmin', "~> 4.0.0.beta15" 
`bundle install` 
`rails g active_admin:install` 
#File /package.json ->
`{
  "dependencies": {
    "@activeadmin/activeadmin": "4.0.0-beta15",
    "tailwindcss": "^3.4.15",
    "autoprefixer": "^10.4.20",
    "postcss": "^8.4.49"
  },
  "scripts": {
    "build:css": "tailwindcss -i ./app/assets/stylesheets/active_admin.css -o ./app/assets/builds/active_admin.css --minify -c ./tailwind-active_admin.config.js"
  }
}` 
`yarn` 
#File /app/assets/active_admin.css -> 
`@tailwind base;
@tailwind components;
@tailwind utilities;` 
`yarn build:css`
//Ver opción de watch

