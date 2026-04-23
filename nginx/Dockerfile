FROM nginx:1.29.8-alpine

COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf

COPY frontend/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
