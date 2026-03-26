# PyTorch Build System Graph

```mermaid
%%{ init: { "theme": "base", "themeVariables": { "fontSize": "12px" }, "flowchart": { "nodeSpacing": 20, "rankSpacing": 35, "subGraphTitleMargin": { "top": 5, "bottom": 5 }, "defaultRenderer": "elk" } } }%%
graph TD
    %% ── Legend ──────────────────────────────────────────────────────────
    subgraph Legend
        direction LR
        leg_wf["GitHub Workflow"]:::workflow
        leg_reuse["Reusable Workflow"]:::reusable
        leg_sh["Shell / Bat Script"]:::shell
        leg_py["Python Script"]:::python
        leg_docker["Docker Image"]:::docker
        leg_config["Config / CMake"]:::config
        leg_artifact[/"Artifact"/]:::artifact
        leg_tool{{"External Tool"}}:::tool
    end

    %% ── Workflow Generation ────────────────────────────────────────────
    gen_script["Workflow Generation<br/><i>generate_ci_workflows.py<br/>+ *.yml.j2 templates<br/>+ generate_binary_build_matrix.py</i>"]:::python

    %% ── Shared nodes ────────────────────────────────────────────────
    rw_build_linux["_binary-build-linux.yml"]:::reusable
    rw_test_linux["_binary-test-linux.yml"]:::reusable
    rw_upload["_binary-upload.yml"]:::reusable

    %% ════════════════════════════════════════════════════════════════════
    %% ROW 1: Workflow nodes — all at the same depth from gen_script
    %% ════════════════════════════════════════════════════════════════════

    wf_linux["linux-binary-manywheel<br/>(x86_64, aarch64, s390x)"]:::workflow
    wf_macos["macos-arm64-binary-wheel"]:::workflow
    wf_win["windows-binary-wheel<br/>(x86_64)"]:::workflow
    wf_winlt["windows-binary-<br/>libtorch-debug"]:::workflow
    wf_winarm["windows-arm64-binary-wheel"]:::workflow
    wf_winarmlt["windows-arm64-binary-<br/>libtorch-debug"]:::workflow

    gen_script -.->|generates| wf_linux
    gen_script -.->|generates| wf_macos
    gen_script -.->|generates| wf_win
    gen_script -.->|generates| wf_winlt
    gen_script -.->|generates| wf_winarm
    gen_script -.->|generates| wf_winarmlt

    %% ════════════════════════════════════════════════════════════════════
    %% ROW 2: Platform build pipelines — side by side
    %% ════════════════════════════════════════════════════════════════════

    subgraph platform_lanes ["Platform Build Pipelines"]

    populate_env["binary_populate_env.sh<br/>.ci/pytorch/<br/>(reads version.txt,<br/>triton_version.txt)"]:::shell

    %% ── Linux ─────────────────────────────────────────────────────────
    subgraph lane_linux ["Linux"]
        direction TB

        subgraph cluster_docker ["Docker Images"]
            docker_install["install_*.sh<br/>.ci/docker/common/<br/>(mkl, cuda, openssl, ...)"]:::shell
            docker_build["build.sh<br/>.ci/docker/manywheel/"]:::shell
            docker_2_28["Dockerfile_2_28<br/>(x86_64)"]:::docker
            docker_aarch["Dockerfile_2_28_aarch64<br/>Dockerfile_cuda_aarch64"]:::docker
            docker_s390x["Dockerfile_s390x"]:::docker

            docker_build --> docker_install
            docker_build --> docker_2_28
            docker_build --> docker_aarch
            docker_build --> docker_s390x
        end

        subgraph cluster_linux_scripts ["Build Scripts"]
            mw_build["build.sh (dispatcher)<br/>.ci/manywheel/"]:::shell
            mw_cpu["build_cpu.sh"]:::shell
            mw_cuda["build_cuda.sh"]:::shell
            mw_rocm["build_rocm.sh"]:::shell
            mw_xpu["build_xpu.sh"]:::shell
            mw_common["build_common.sh<br/>(core wheel build)"]:::shell_bold
            mw_python["set_desired_python.sh"]:::shell

            mw_build --> mw_cpu
            mw_build --> mw_cuda
            mw_build --> mw_rocm
            mw_build --> mw_xpu
            mw_cpu --> mw_common
            mw_cuda --> mw_common
            mw_rocm --> mw_common
            mw_xpu --> mw_common
            mw_common --> mw_python
        end

        tool_patchelf{{"patchelf<br/>(hash-rename .so,<br/>patch RPATH, retag<br/>manylinux_2_28)"}}:::tool

        mw_common -->|post-process| tool_patchelf

        art_linux_whl[/"torch-*-manylinux*.whl<br/>(cpu, cuda, rocm, xpu)"/]:::artifact

        wf_linux --> rw_build_linux
        wf_linux --> rw_test_linux
        rw_build_linux -->|pulls image| docker_2_28
        rw_build_linux --> mw_build
    end

    %% ── macOS ─────────────────────────────────────────────────────────
    subgraph lane_macos ["macOS"]
        direction TB

        mac_libomp["install_libomp.sh<br/>.ci/wheel/"]:::shell
        mac_build["build_wheel.sh<br/>.ci/wheel/"]:::shell_bold
        mac_smoke["smoke_test.py<br/>.ci/pytorch/smoke_test/"]:::python
        tool_delocate{{"delocate-wheel<br/>(bundle .dylibs)"}}:::tool

        mac_libomp --> mac_build
        mac_build -->|post-process| tool_delocate

        art_macos_whl[/"torch-*-macosx*.whl<br/>(cpu)"/]:::artifact

        wf_macos --> mac_libomp
    end

    %% ── Windows x86_64 ───────────────────────────────────────────────
    subgraph lane_win ["Windows x86_64"]
        direction TB

        win_entry["binary_windows_build.sh<br/>.ci/pytorch/"]:::shell
        win_wheels["build_wheels.bat<br/>windows/internal/"]:::shell
        win_vc["vc_install_helper.bat"]:::shell
        win_cuda_inst["cuda_install.bat"]:::shell
        win_build_pt["build_pytorch.bat<br/>windows/"]:::shell
        win_setup_build["setup_build.bat"]:::shell
        win_install_py["install_python.bat<br/>(pip install mkl-static,<br/>mkl-include, ...)"]:::shell
        win_cpu["cpu.bat"]:::shell
        win_cuda["cuda.bat"]:::shell
        win_xpu["xpu.bat"]:::shell
        win_copy_cpu["copy_cpu.bat<br/>(libiomp5md.dll, uv.dll)"]:::shell
        win_copy["copy.bat<br/>(CUDA/cuDNN/CUPTI DLLs)"]:::shell
        win_setup["setup.bat<br/>(actual build)"]:::shell_bold

        win_entry --> win_wheels
        win_wheels --> win_vc
        win_wheels --> win_cuda_inst
        win_wheels --> win_build_pt
        win_build_pt --> win_setup_build --> win_install_py
        win_build_pt --> win_cpu
        win_build_pt --> win_cuda
        win_build_pt --> win_xpu
        win_cpu --> win_copy_cpu --> win_setup
        win_cuda --> win_copy --> win_setup
        win_xpu --> win_copy_cpu
        win_xpu --> win_setup

        art_win_whl[/"torch-*-win_amd64.whl<br/>(cpu, cuda, xpu)"/]:::artifact

        wf_win --> win_entry
        wf_winlt --> win_entry
    end

    %% ── Windows ARM64 ────────────────────────────────────────────────
    subgraph lane_winarm ["Windows ARM64"]
        direction TB

        wina_bootstrap["bootstrap_*.bat<br/>(python, apl, rust,<br/>sccache, libuv)"]:::shell
        wina_build["build_pytorch.bat<br/>windows/arm64/"]:::shell_bold
        wina_ltbuild["build_libtorch.bat<br/>windows/arm64/"]:::shell

        wina_bootstrap --> wina_build
        wina_bootstrap --> wina_ltbuild

        art_winarm_whl[/"torch-*-win_arm64.whl<br/>(cpu)"/]:::artifact

        wf_winarm --> wina_bootstrap
        wf_winarmlt --> wina_bootstrap
    end

    %% platform_lanes
    end

    %% ════════════════════════════════════════════════════════════════════
    %% ROW 3: Core Build System — all platforms converge here
    %% ════════════════════════════════════════════════════════════════════

    subgraph cluster_core ["Core Build System (all platforms)"]
        python_m_build{{"python -m build<br/>--wheel --no-isolation"}}:::tool_bold

        pyproject["pyproject.toml<br/>[build-system]<br/>scikit-build-core"]:::config_bold

        subgraph cluster_metadata ["Dynamic Metadata — tools/metadata/"]
            meta_version["version.py"]:::python
            meta_deps["dependencies.py"]:::python
        end

        gen_torch_ver["generate_torch_version.py<br/>tools/"]:::python

        subgraph cluster_cmake ["CMake Build"]
            cmake_top["CMakeLists.txt<br/>(top-level)"]:::config
            cmake_envfwd["EnvVarForwarding.cmake"]:::config
            cmake_deps["Dependencies.cmake<br/>(MKL, OpenMP, CUDA, ...)"]:::config
            cmake_caffe2["caffe2/CMakeLists.txt<br/>(torch_cpu, torch_cuda)"]:::config
            cmake_torch["torch/CMakeLists.txt<br/>(torch_python, _C)"]:::config
            cmake_c10["c10/CMakeLists.txt"]:::config
            cmake_mirror["FileMirroring.cmake"]:::config
            cmake_pkgdata["PackageData.cmake"]:::config
            cmake_post["PostBuildSteps.cmake<br/>(headers, licenses,<br/>DLL bundling, OpenMP)"]:::config_bold

            cmake_top --> cmake_envfwd
            cmake_top --> cmake_deps
            cmake_top --> cmake_caffe2
            cmake_top --> cmake_torch
            cmake_top --> cmake_c10
            cmake_top --> cmake_mirror
            cmake_top --> cmake_pkgdata
            cmake_top --> cmake_post
        end

        python_m_build --> pyproject
        pyproject --> meta_version
        pyproject --> meta_deps
        meta_version --> gen_torch_ver
        pyproject -->|"scikit-build-core<br/>invokes cmake"| cmake_top
    end

    %% Convergence edges
    mw_common ==> python_m_build
    mac_build ==> python_m_build
    win_setup ==> python_m_build
    wina_build ==> python_m_build


    %% ════════════════════════════════════════════════════════════════════
    %% ROW 4: Artifacts
    %% ════════════════════════════════════════════════════════════════════

    art_libtorch[/"libtorch-*.zip<br/>(all platforms)"/]:::artifact

    %% Core Build → Artifacts
    tool_patchelf ==> art_linux_whl
    tool_delocate ==> art_macos_whl
    win_setup -->|"no post-process"| art_win_whl
    wina_build -->|"no post-process"| art_winarm_whl

    %% ── Libtorch paths ───────────────────────────────────────────────
    build_libtorch_py["build_libtorch.py<br/>tools/<br/>(cmake -DBUILD_PYTHON=OFF)"]:::python
    extract_libtorch["extract_libtorch_from_wheel.py<br/>.ci/libtorch/"]:::python

    wina_ltbuild --> build_libtorch_py
    win_setup -.->|if libtorch| build_libtorch_py
    build_libtorch_py -.->|"cmake<br/>-DBUILD_PYTHON=OFF"| cmake_top

    wf_linux -.->|extract job| extract_libtorch
    wf_macos -.->|extract job| extract_libtorch
    wf_win -.->|extract job| extract_libtorch
    wf_winarm -.->|extract job| extract_libtorch
    art_linux_whl -.-> extract_libtorch
    art_macos_whl -.-> extract_libtorch
    art_win_whl -.-> extract_libtorch
    art_winarm_whl -.-> extract_libtorch
    extract_libtorch ==> art_libtorch
    build_libtorch_py -.-> art_libtorch

    %% ── Upload & test ────────────────────────────────────────────────
    upload_sh["binary_upload.sh<br/>.ci/pytorch/<br/>(S3 / R2)"]:::shell

    wf_linux --> rw_upload
    wf_macos --> rw_upload
    wf_win --> rw_upload
    wf_winarm --> rw_upload
    rw_upload --> upload_sh

    art_linux_whl -.-> upload_sh
    art_macos_whl -.-> upload_sh
    art_win_whl -.-> upload_sh
    art_winarm_whl -.-> upload_sh
    art_libtorch -.-> upload_sh

    rw_test_linux -.->|tests| art_linux_whl
    art_macos_whl -.-> mac_smoke

    %% ── populate_env connections ─────────────────────────────────────
    rw_build_linux --> populate_env
    wf_macos --> populate_env
    wf_win --> populate_env
    wf_winarm --> populate_env
    wf_winlt --> populate_env
    wf_winarmlt --> populate_env

    %% ── Companion Wheels (independent) ──────────────────────────────
    subgraph cluster_companion ["Companion Wheels"]
        wf_triton["build-triton-wheel.yml"]:::workflow
        wf_fa3["build-flash-attention-<br/>wheel-*.yml"]:::workflow
        wf_vllm["build-vllm-wheel.yml"]:::workflow

        sc_triton["build_triton_wheel.py<br/>.github/scripts/"]:::python
        sc_fa3["build.sh<br/>.ci/flash-attention/"]:::shell
        sc_vllm["prepare_vllm_wheels.sh<br/>.github/scripts/"]:::shell

        wf_triton --> sc_triton
        wf_fa3 --> sc_fa3
        wf_vllm --> sc_vllm

        art_triton[/"triton-*.whl"/]:::artifact
        art_fa3[/"flash-attn-*.whl"/]:::artifact
        art_vllm[/"vllm-*.whl"/]:::artifact

        sc_triton --> art_triton
        sc_fa3 --> art_fa3
        sc_vllm --> art_vllm
    end

    %% ── Styles ────────────────────────────────────────────────────────
    classDef workflow fill:#4A90D9,stroke:#3570A9,color:#fff
    classDef reusable fill:#7B68EE,stroke:#5B48CE,color:#fff
    classDef shell fill:#F5A623,stroke:#D58603,color:#000
    classDef shell_bold fill:#F5A623,stroke:#D58603,color:#000,stroke-width:3px
    classDef python fill:#50C878,stroke:#30A858,color:#000
    classDef docker fill:#E06C75,stroke:#C04C55,color:#fff
    classDef config fill:#C5B4E3,stroke:#A594C3,color:#000
    classDef config_bold fill:#C5B4E3,stroke:#A594C3,color:#000,stroke-width:3px
    classDef artifact fill:#2ECC71,stroke:#0EAC51,color:#fff
    classDef tool fill:#95A5A6,stroke:#758586,color:#fff
    classDef tool_bold fill:#95A5A6,stroke:#758586,color:#fff,stroke-width:3px

    %% ── Artifact-originating link styles (lighter) ──────────────────
    linkStyle 73 stroke:#EEEEEE,stroke-width:1px
    linkStyle 74 stroke:#EEEEEE,stroke-width:1px
    linkStyle 75 stroke:#EEEEEE,stroke-width:1px
    linkStyle 76 stroke:#EEEEEE,stroke-width:1px
    linkStyle 84 stroke:#EEEEEE,stroke-width:1px
    linkStyle 85 stroke:#EEEEEE,stroke-width:1px
    linkStyle 86 stroke:#EEEEEE,stroke-width:1px
    linkStyle 87 stroke:#EEEEEE,stroke-width:1px
    linkStyle 88 stroke:#EEEEEE,stroke-width:1px
    linkStyle 90 stroke:#EEEEEE,stroke-width:1px
```
