FROM postgres:17

ENV POSTGRES_USER=application2_user
ENV POSTGRES_PASSWORD=application2_password
ENV POSTGRES_DB=application2

COPY ./sql/init.sql /docker-entrypoint-initdb.d/

# BUILD
# docker build -t postgres-application2-db:1.0 .

# RUN
# docker run -d -p 5432:5432 --name postgres-application2-db postgres-application2-db:1.0