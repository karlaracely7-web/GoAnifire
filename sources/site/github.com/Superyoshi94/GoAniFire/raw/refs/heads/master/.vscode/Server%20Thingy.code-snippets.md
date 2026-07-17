# Source: https://github.com/Superyoshi94/GoAniFire/raw/refs/heads/master/.vscode/Server%20Thingy.code-snippets

{ "Server Thingy": { "scope": "javascript,typescript", "prefix": "xxx", "body": \[ "module.exports = function (req, res, url) {", "if (req.method != '$1' || url.path != '$2') return;", "return true;", "}" \], "description": "Log output to console" } }