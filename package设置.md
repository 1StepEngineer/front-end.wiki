{
  "name": "corwd-test",
  "description": "crowd test platform",
  "author": "",
  "private": true,
  "scripts": {
    "dev": "webpack-dev-server --inline --hot --env.dev",
    "build": "rimraf dist && webpack -p --progress --hide-modules"
  },
  "dependencies": {
    "animate.css": "^3.5.2",
    "babel-preset-stage-2": "^6.24.1",
    "element-ui": "^1.1.2",
    "express": "^4.15.2",
    "jquery": "^2.2.4",
    "tween.js": "^16.6.0",
    "vue": "^2.1.8",
    "vue-focus": "^2.1.0",
    "vuex": "^2.3.1"
  },
  "engines": {
    "node": ">=6"
  },
  "devDependencies": {
    "@kazupon/vue-i18n-loader": "^0.1.1",
    "autoprefixer": "^6.6.0",
    "babel-core": "^6.24.1",
    "babel-loader": "^6.4.0",
    "babel-preset-es2015": "^6.13.2",
    "bootstrap": "^3.3.7",
    "css-loader": "^0.27.0",
    "eslint": "^3.12.2",
    "eslint-config-enough": "^0.2.2",
    "eslint-loader": "^1.6.3",
    "file-loader": "^0.10.1",
    "html-loader": "^0.4.5",
    "html-webpack-plugin": "^2.24.1",
    "html2canvas": "^0.5.0-beta4",
    "lodash": "^4.17.4",
    "mockjs": "^1.0.1-beta3",
    "postcss-loader": "^1.3.3",
    "rimraf": "^2.5.4",
    "style-loader": "^0.13.2",
    "url-loader": "^0.5.8",
    "vue-echarts": "^2.3.8",
    "vue-html5-editor": "^1.1.1",
    "vue-loader": "^11.1.4",
    "vue-template-compiler": "^2.1.8",
    "webpack": "^2.2.0-rc.4",
    "webpack-dev-server": "beta"
  }
}



***
const {
    resolve
} = require('path')
const webpack = require('webpack')
const HtmlWebpackPlugin = require('html-webpack-plugin')
const ExtractTextPlugin = require('extract-text-webpack-plugin')
const url = require('url')
const publicPath = '/etwcrowdtestservice/'
const version = new Date().toLocaleDateString()

module.exports = (options = {}) => ({
    entry: {
        vendor: './src/vendor',
        index: './src/main'
    },
    output: {
        path: resolve(__dirname, 'dist'),
        filename: options.dev ? '[name].js' : '[name]-[chunkhash]-' + version + '.js',
        chunkFilename: 'js/[id]-[chunkhash]-' + version + '.js',
        publicPath: options.dev ? '/assets/' : publicPath
    },
    module: {
        rules: [
            {
                test: /\.vue$/, 
                use: [
                    {
                        loader: 'vue-loader',
                        options: {
                            loaders: {
                                css: ExtractTextPlugin.extract({fallback:'vue-style-loader', use:'css-loader',publicPath: '/etwcrowdtestservice/css/'}),
                                less: ExtractTextPlugin.extract({fallback:'vue-style-loader', use:'css-loader!less-loader',
                                    publicPath: '/etwcrowdtestservice/css/'}),
                                i18n: '@kazupon/vue-i18n-loader'
                            }
                        }
                    }
                ],
            },
            {
                test: /\.(css|less)$/,
                use: ExtractTextPlugin.extract({
                    fallback: 'style-loader', 
                    use: 'css-loader!postcss-loader!less-loader',
                    publicPath: '/etwcrowdtestservice/css/'
                })
            },
            {
                test: /\.js$/,
                use: ['babel-loader'],
                exclude: /node_modules/
            },
            {
                test: /\.html$/,
                use: [{
                    loader: 'html-loader',
                    options: {
                        root: resolve(__dirname, 'src'),
                        attrs: ['img:src', 'link:href']
                    }
                }]
            },
            {
                test: /favicon\.png$/,
                use: [{
                    loader: 'file-loader',
                    options: {
                        name: '[name]-[hash].[ext]'
                    }
                }]
            },
            {
                test: /\.(png|jpg|jpeg|gif|eot|ttf|woff|woff2|svg|svgz)(\?.+)?$/,
                exclude: /favicon\.png$/,
                use: [{
                    loader: 'url-loader',
                    options: {
                        limit: 10000,
                        name: options.dev ? 'img/[name].[ext]' : 'img/[name]-[hash].[ext]',
                        publicPath: options.dev ? '/assets/' : '/etwcrowdtestservice/'
                    }
                }]
            }
        ],
        noParse: [/html2canvas/]
    },
    plugins: [
        new webpack.optimize.CommonsChunkPlugin({
            names: ['vendor', 'manifest']
        }),
        new HtmlWebpackPlugin({
            template: 'src/index.html'
        }),
        new ExtractTextPlugin({
            filename: 'css/[name].css', 
            allChunks: true
        })
    ],
    resolve: {
        alias: {
            '~': resolve(__dirname, 'src'),
            vue: 'vue/dist/vue.common.js'
        }
    },
    devServer: {
        host: '0.0.0.0',
        port: 8011,
        proxy: {
            '/rest/*': {
                target: 'http://127.0.0.1:3000',
                changeOrigin: true,
                pathRewrite: {
                    '^/rest': ''
                }
            }
        },
        historyApiFallback: {
            index: url.parse(options.dev ? '/assets/' : publicPath).pathname
        }
    },
    devtool: options.dev ? '#eval-source-map' : ''
})