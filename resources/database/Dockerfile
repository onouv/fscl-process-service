# dockerhub postgres image
FROM postgres:17

# arguments to inject secrets at runtime (note: unsafe practice, demo only !)
# docker build --build-arg db_user_name="myuser" --build-arg db_user_pw="mypwd"
ARG db_name=process
ARG db_user_name=process
ARG db_user_pw

# set standard environment
ENV POSTGRES_DB=$db_name
ENV POSTGRES_USER=$db_user_name
ENV POSTGRES_PW=$db_user_pw

# expose std postgresql port from container
expose 5432