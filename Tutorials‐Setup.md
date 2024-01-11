# Welcome 🎉

Welcome to the project, we're glad you're here 🙂

This tutorial is going to be a short walkthrough to get your environment and development space setup.

We'll cover:

1. [Cloning the repo](#clone-the-repo)
2. [Setting up Node & NPM](#setup-node-&-npm)
3. [Installing Dependencies](#install-dependencies)
4. [Environment Variables](#environment-variables)
5. [Making sure everything works](#making-sure-everything-works)

> _**Assumptions**_
>
> In an effort to keep this tutorial as simple as possible we're going to assume a few things are already setup before starting:
>
> 1. You are developing in a "linux like" environment that is OSX, Linux or WSL.
> 2. You have appropriate password protected ssh keys setup and linked with your github account
> 3. Your github account already has access to the project (if necessary)
> 4. You have access to [Vercel](https://vercel.com/klimadao)
>
> If any of these are not the case please endeavour to resolve them before continuing

## Setting up your environment

### Clone the repo

```sh
git clone git@github.com:KlimaDAO/klimadao.git
cd klimadao
```

### Setup Node & NPM

Our project uses newer features of node and npm (namely [workspaces](https://docs.npmjs.com/cli/v7/using-npm/workspaces)). So we will need to make sure you are running the correct version. 

1. Install NVM

```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bash_profile 
```

_Note: replace `.bash_profile` with `.zshrc` or `.bashrc` as necessary, or restart your terminal_ 

2. Execute NVM

```sh
nvm
```

_We recommend using [NVM](https://github.com/nvm-sh/nvm) however if you wish to manage node versions yourself you can find the version inside `/.nvmrc` and configure it manually._


### Install Dependencies
Now that you have the right version of node lets install the project dependencies

```sh
npm install
```

### Environment Variables
All of our environment variables for the project are stored as [secrets within Vercel](https://vercel.com/docs/projects/environment-variables). In order to run the project you will need to download these. 

**Note if you do not have access to Vercel you will need to request these manually from someone in the project who does**

1. Install vercel cli 

```sh
npm install -g vercel
```

2. Link to the relevant project 
```sh
vercel link
```

3. Select the following options (We will use Carbonmark as the project for this tutorial.. you will need to type "Carbonmark" at this step)

```sh
? Set up “~/klimadao”? [Y/n] y
? Which scope should contain your project? KlimaDAO
? Link to existing project? [y/N] y
? What’s the name of your existing project? Carbonmark
```

4. Pull the environment variables

```sh
vercel env pull --environment development carbonmark/.env.local
```

You should now have downloaded the environment variables into the `/carbonmark` directory.

## Running the project

### Making sure everything works

Now it's time to make sure everything has been set up correctly

1. Launch Carbonmark

```sh
npm run dev-carbonmark
```

2. Navigate to `http://localhost:3002`

Assuming all went well you should see the following:

<img width="400" alt="image" src="https://github.com/KlimaDAO/klimadao/assets/7104689/0cbb627e-4b0b-4776-83f3-89fac949cf9e">


## Congratulations 🥂

You are now ready to [start developing](wiki/tutorials-start-developing)


