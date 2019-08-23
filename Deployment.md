# pm2
https://stackoverflow.com/questions/45887206/using-pm2-to-do-yarn-start-gives-error-while-npm-start-works-fine

```
pm2 start ecosystem.config.js
pm2 start ecosystem.config.js --env production
ㄴ--env <env_>
pm2 start ecosystem.config.js --only mrstock --env production

pm2 restart mrstock
pm2 stop mrstock
pm2 delete mrstock

pm2 kill

pm2 monit
```
```
# ecosystem.config.js
module.exports = {
  apps : [
    {
      name      : 'mrstock',
      script    : 'C:/Program Files (x86)/Yarn/bin/yarn.js',
      args      : 'start:server',
      env: {
        NODE_ENV: "development",
      },
      env_production : {
        NODE_ENV: 'production'
      }
    },
  ]
};
```



http://pm2.keymetrics.io/docs/usage/application-declaration/

https://fkkmemi.github.io/nemv/nemv-035-pm2-deploy/


# React-Create-App (RCA) build
