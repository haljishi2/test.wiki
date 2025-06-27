{
  "name": "My workflow edited",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "dashboard-Material-Link",
        "options": {}
      },
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [
        0,
        60
      ],
      "id": "23195020-75ef-4ebc-b777-3ddb43c1c6a0",
      "name": "Webhook",
      "webhookId": "54b619c8-e472-4a03-a8b1-6993584683fd",
      "notesInFlow": false
    },
    {
      "parameters": {
        "jsCode": "// 1. Grab the single webhook payload\nconst allItems = $input.all();\nconst data = allItems[0]?.json?.body?.data?.rows?.[0]; // Current row of data\nconst previousData = allItems[0]?.json?.body?.data?.previous_rows?.[0]; // Previous row of data\n\nconsole.log('Current Data Object:', data); // Debugging log\nconsole.log('Previous Data Object:', previousData); // Debugging log\n\n// 2. Define the mapping (now includes linkFieldId)\nconst mapping = [\n  { pnField: 'Packer PN#', linkField: 'packer_link', linkFieldId: 'cgopublliyo8e2x' },\n  { pnField: 'UT Pump PN#', linkField: 'UT_ Pump_PN_link', linkFieldId: 'ctw4ddkjn7c904l' },\n  { pnField: 'LT Pump PN#', linkField: 'LT_ Pump PN_link', linkFieldId: 'cnu42bekxctg5if' },\n  { pnField: 'Motor PN', linkField: 'motor_link', linkFieldId: 'cgv39buprul37cp' },\n  { pnField: 'Intake PN #', linkField: 'intake_link', linkFieldId: 'c9sqn5ysrojci4d' },\n  { pnField: 'UT SEAL PN#', linkField: 'UT_ SEAL_link', linkFieldId: 'c5h4c0fnb7wyam1' },\n    { pnField: 'LT SEAL PN#', linkField: 'LT_ SEAL_link', linkFieldId: 'ctu7d3lxce0xywt' },\n      { pnField: 'Sensor PN#', linkField: 'sensor_link', linkFieldId: 'cg8vxkhy0h6y5v8' },\n     { pnField: 'Main cable PN#', linkField: 'main_cable_link', linkFieldId: 'conesv031g0l7su' },\n       { pnField: 'MLE PN#', linkField: 'MLE_Link', linkFieldId: 'celav2uiqx9o1be' },\n  \n  \n];\nconsole.log('Mapping Array:', mapping); // Debugging log\n\n// 3. Detect which field has changed\nconst changedMapping = mapping.filter(m => {\n  const currentValue = data[m.pnField];\n  const previousValue = previousData?.[m.pnField];\n  console.log(`Checking field: ${m.pnField}, Current: ${currentValue}, Previous: ${previousValue}`);\n  return currentValue !== previousValue; // Only include fields that have changed\n});\nconsole.log('Changed Mapping:', changedMapping); // Debugging log\n\n// 4. Map the output for the changed field (now includes linkFieldId)\nconst output = changedMapping.map(m => ({\n  json: {\n    dashId: data.Id, // Dashboard record ID\n    pnValue: data[m.pnField], // Changed value\n    linkField: m.linkField, // Corresponding link field\n    linkFieldId: m.linkFieldId, // Corresponding link field ID\n  },\n}));\nconsole.log('Output:', output); // Debugging log\n\n// 5. Return the output\nreturn output;"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        220,
        60
      ],
      "id": "0c11c8ae-5dfb-4f2c-94ec-3f0a153af96d",
      "name": "Code",
      "alwaysOutputData": false
    },
    {
      "parameters": {
        "url": "http://nocodb:8080/api/v2/tables/m585te8v7k1qtgy/records",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "nocoDbApiToken",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [
            {
              "name": "where",
              "value": "=(Material P/N,eq,{{ $('Code').item.json.pnValue }}) "
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        1100,
        60
      ],
      "id": "ded38a69-5cb6-48ea-80e6-fe8c7f942ca8",
      "name": "Lookup Material",
      "credentials": {
        "nocoDb": {
          "id": "Rli8EDRzSW51bzZW",
          "name": "NocoDB account"
        },
        "nocoDbApiToken": {
          "id": "RR50FFsWmN6wEHyz",
          "name": "NocoDB Token account 2"
        }
      }
    },
    {
      "parameters": {
        "method": "POST",
        "url": "=http://nocodb:8080/api/v2/tables/mb2kt5i9g00ptv7/links/{{ $('Code').item.json.linkFieldId }}/records/{{ $('Code').item.json.dashId }}",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "nocoDbApiToken",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "=[{{ $json.materialId }}]",
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        1540,
        60
      ],
      "id": "5462a77d-2f19-4b03-9ec9-0c61c7d9e88f",
      "name": "Update Part Link",
      "credentials": {
        "nocoDb": {
          "id": "Rli8EDRzSW51bzZW",
          "name": "NocoDB account"
        },
        "nocoDbApiToken": {
          "id": "RR50FFsWmN6wEHyz",
          "name": "NocoDB Token account 2"
        }
      }
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "64e5df35-224a-4daa-9dd2-a2ff9915b8d8",
              "name": "materialId",
              "value": "={{ $json.list[0].Id }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        1320,
        60
      ],
      "id": "8f490495-ce18-4667-9be3-f0ac665a1495",
      "name": "Set Material ID"
    },
    {
      "parameters": {
        "url": "=http://nocodb:8080/api/v2/tables/mb2kt5i9g00ptv7/links/{{ $('Code').item.json.linkFieldId }}/records/{{ $('Code').item.json.dashId }}",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "nocoDbApiToken",
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        440,
        60
      ],
      "id": "2d6a99b8-9926-4444-80f0-5d3d7ed60122",
      "name": "Gell all links",
      "credentials": {
        "nocoDbApiToken": {
          "id": "RR50FFsWmN6wEHyz",
          "name": "NocoDB Token account 2"
        }
      }
    },
    {
      "parameters": {
        "method": "DELETE",
        "url": "=http://nocodb:8080/api/v2/tables/mb2kt5i9g00ptv7/links/{{ $('Code').item.json.linkFieldId }}/records/{{ $('Code').item.json.dashId }}",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "nocoDbApiToken",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={{ $json.linkedRecordIds }}",
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        880,
        60
      ],
      "id": "b002fccc-8ebd-4327-b606-b399fa942930",
      "name": "Delete all links",
      "credentials": {
        "nocoDbApiToken": {
          "id": "RR50FFsWmN6wEHyz",
          "name": "NocoDB Token account 2"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "// Extract the \"list\" array from the previous step\nconst linkedRecords = $json[\"list\"];\n\n// Map to extract only the \"Id\" values\nconst linkedRecordIds = linkedRecords?.length > 0 ? linkedRecords.map(record => record.Id) : [];\n\n// Return the extracted IDs for the next step\nreturn [\n  {\n    json: {\n      linkedRecordIds, // Array of IDs (e.g., [160, 181])\n    },\n  },\n];"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        660,
        60
      ],
      "id": "7ef56ab4-92e3-4e64-8bea-5ef695f98a12",
      "name": "Code1"
    }
  ],
  "pinData": {
    "Code": [
      {
        "json": {
          "name": "First item",
          "code": 1
        }
      },
      {
        "json": {
          "name": "Second item",
          "code": 2
        }
      }
    ]
  },
  "connections": {
    "Webhook": {
      "main": [
        [
          {
            "node": "Code",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code": {
      "main": [
        [
          {
            "node": "Gell all links",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Lookup Material": {
      "main": [
        [
          {
            "node": "Set Material ID",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Set Material ID": {
      "main": [
        [
          {
            "node": "Update Part Link",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Gell all links": {
      "main": [
        [
          {
            "node": "Code1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code1": {
      "main": [
        [
          {
            "node": "Delete all links",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Delete all links": {
      "main": [
        [
          {
            "node": "Lookup Material",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": true,
  "settings": {
    "executionOrder": "v1"
  },
  "versionId": "acf234aa-3adc-4d9f-ac4f-fa02592355ce",
  "meta": {
    "instanceId": "5c7db561ab707d7d1f937ce2362dab6e8d9ce09683862d522d082f78649a362e"
  },
  "id": "lh759Gkl86PJTkNX",
  "tags": []
}