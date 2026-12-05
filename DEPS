use_relative_paths = True

vars = {
  'github': 'https://github.com',

  'abseil_revision': '5641b0393e9d590ec1375366f1c77242c7ba7d37',

  'effcee_revision': '1ceeb9a96e248dd1cc457c88a5f4de5e03519ff8',

  'googletest_revision': 'd8a8cd5ba501883131dfe41e39ee33759371b6e0',

  # Use protobufs before they gained the dependency on abseil
  'protobuf_revision': 'v21.12',

  're2_revision': '2da0056814cf180480a19f5cf811e7e1c054bf6d',

  'spirv_headers_revision': 'fb7d5ab23313c09950e95d55d88366a2ce6f40c6',
}

deps = {
  'external/abseil_cpp':
      Var('github') + '/abseil/abseil-cpp.git@' + Var('abseil_revision'),

  'external/effcee':
      Var('github') + '/google/effcee.git@' + Var('effcee_revision'),

  'external/googletest':
      Var('github') + '/google/googletest.git@' + Var('googletest_revision'),

  'external/protobuf':
      Var('github') + '/protocolbuffers/protobuf.git@' + Var('protobuf_revision'),

  'external/re2':
      Var('github') + '/google/re2.git@' + Var('re2_revision'),

  'external/spirv-headers':
      Var('github') +  '/KhronosGroup/SPIRV-Headers.git@' +
          Var('spirv_headers_revision'),
}
