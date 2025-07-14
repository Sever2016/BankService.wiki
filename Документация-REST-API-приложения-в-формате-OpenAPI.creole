{
  "openapi": "3.1.0",
  "info": {
    "title": "OpenAPI definition",
    "version": "v0"
  },
  "servers": [
    {
      "url": "http://localhost:8080",
      "description": "Generated server url"
    }
  ],
  "paths": {
    "/dynamicRecommendations/rule": {
      "post": {
        "tags": [
          "Контролер управления динамическими правилами"
        ],
        "summary": "Добавление нового правила",
        "operationId": "addRule",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/DynamicRecommendationRuleEntity"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/DynamicRecommendationRuleEntity"
                }
              }
            }
          }
        }
      }
    },
    "/ruleStats/stats": {
      "get": {
        "tags": [
          "Контролер статистики использования"
        ],
        "summary": "Количество срабатываний каждого правила",
        "operationId": "getStats",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "object",
                  "additionalProperties": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "additionalProperties": {
                        "type": "object"
                      }
                    }
                  }
                }
              }
            }
          }
        }
      }
    },
    "/info": {
      "get": {
        "tags": [
          "Контролер версии приложения"
        ],
        "summary": "Получение названия приложения и его версии",
        "operationId": "info",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "object",
                  "additionalProperties": {
                    "type": "string"
                  }
                }
              }
            }
          }
        }
      }
    },
    "/dynamicRecommendations/{userId}": {
      "get": {
        "tags": [
          "Контролер управления динамическими правилами"
        ],
        "summary": "Получение рекомендаций",
        "operationId": "getRecommendations",
        "parameters": [
          {
            "name": "userId",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/RecommendationResponse"
                }
              }
            }
          }
        }
      }
    },
    "/dynamicRecommendations/all_Rules": {
      "get": {
        "tags": [
          "Контролер управления динамическими правилами"
        ],
        "summary": "Получение списка всех динамических правил",
        "operationId": "getAllRules",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "object",
                  "additionalProperties": {
                    "type": "array",
                    "items": {
                      "$ref": "#/components/schemas/DynamicRecommendationRuleEntity"
                    }
                  }
                }
              }
            }
          }
        }
      }
    },
    "/dynamicRecommendations/delete_rule/{productId}": {
      "delete": {
        "tags": [
          "Контролер управления динамическими правилами"
        ],
        "summary": "Удаление правила",
        "operationId": "deleteRule",
        "parameters": [
          {
            "name": "productId",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "string"
                }
              }
            }
          }
        }
      }
    },
    "/management/clear-cache": {
      "get": {
        "tags": [
          "Контролер очищения кеша"
        ],
        "summary": "Очищает кеш приложения",
        "operationId": "clearCaches",
        "responses": {
          "200": {
            "description": "OK"
          }
        }
      },
      "put": {
        "tags": [
          "Контролер очищения кеша"
        ],
        "summary": "Очищает кеш приложения",
        "operationId": "clearCaches_2",
        "responses": {
          "200": {
            "description": "OK"
          }
        }
      },
      "post": {
        "tags": [
          "Контролер очищения кеша"
        ],
        "summary": "Очищает кеш приложения",
        "operationId": "clearCaches_1",
        "responses": {
          "200": {
            "description": "OK"
          }
        }
      },
      "delete": {
        "tags": [
          "Контролер очищения кеша"
        ],
        "summary": "Очищает кеш приложения",
        "operationId": "clearCaches_3",
        "responses": {
          "200": {
            "description": "OK"
          }
        }
      },
      "options": {
        "tags": [
          "Контролер очищения кеша"
        ],
        "summary": "Очищает кеш приложения",
        "operationId": "clearCaches_6",
        "responses": {
          "200": {
            "description": "OK"
          }
        }
      },
      "head": {
        "tags": [
          "Контролер очищения кеша"
        ],
        "summary": "Очищает кеш приложения",
        "operationId": "clearCaches_5",
        "responses": {
          "200": {
            "description": "OK"
          }
        }
      },
      "patch": {
        "tags": [
          "Контролер очищения кеша"
        ],
        "summary": "Очищает кеш приложения",
        "operationId": "clearCaches_4",
        "responses": {
          "200": {
            "description": "OK"
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "DynamicRecommendationQueryEntity": {
        "type": "object",
        "properties": {
          "queryType": {
            "type": "string",
            "enum": [
              "USER_OF",
              "ACTIVE_USER_OF",
              "TRANSACTION_SUM_COMPARE",
              "TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW"
            ]
          },
          "arguments": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "negate": {
            "type": "boolean"
          }
        }
      },
      "DynamicRecommendationRuleEntity": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid"
          },
          "productName": {
            "type": "string"
          },
          "productId": {
            "type": "string",
            "format": "uuid"
          },
          "productText": {
            "type": "string"
          },
          "queries": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/DynamicRecommendationQueryEntity"
            }
          }
        }
      },
      "RecommendationDto": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid"
          },
          "name": {
            "type": "string"
          },
          "text": {
            "type": "string"
          }
        }
      },
      "RecommendationResponse": {
        "type": "object",
        "properties": {
          "userId": {
            "type": "string",
            "format": "uuid"
          },
          "recommendations": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/RecommendationDto"
            }
          }
        }
      }
    }
  }
}