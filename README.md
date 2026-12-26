```bash
# ===== Project Environment Lock =====
# Change these paths to match your installed versions

# 1️⃣ Java
export JAVA_HOME="$HOME/.linuxbrew/opt/openjdk@21"
export PATH="$JAVA_HOME/bin:$PATH"

# 2️⃣ Maven
export M2_HOME="$HOME/.linuxbrew/opt/maven"
export PATH="$M2_HOME/bin:$PATH"

# 3️⃣ Optional: Gradle (if used)
export GRADLE_HOME="$HOME/.linuxbrew/opt/gradle"
export PATH="$GRADLE_HOME/bin:$PATH"

# ✅ Optional: Print versions to confirm
java -version
javac -version
mvn -version
gradle -version  # if you use Gradle
```

```bash
# ===== JDK Switcher =====
# Add this to ~/.bashrc or ~/.zshrc


function usejdk() {
  local brew_prefix="/home/linuxbrew/.linuxbrew"
  local jdk_path=""
  local version="${1:-latest}"

  case "$version" in
    latest) jdk_path="$brew_prefix/opt/openjdk" ;;
    21)     jdk_path="$brew_prefix/opt/openjdk@21" ;;
    25)     jdk_path="$brew_prefix/opt/openjdk@25" ;;
    27)     jdk_path="$brew_prefix/opt/openjdk@27" ;;
    *)
      echo "Unknown JDK version: $version"
      echo "Usage: usejdk [21|25|27]"
      return 1
      ;;
  esac

  if [ ! -x "$jdk_path/bin/java" ]; then
    echo "JDK not found at $jdk_path"
    return 1
  fi

  export JAVA_HOME="$jdk_path"

  # Link all JDK executables
  for cmd in "$jdk_path"/bin/*; do
    [ -x "$cmd" ] || continue
    ln -sf "$cmd" "$brew_prefix/bin/$(basename "$cmd")"
  done

  # Remove other Homebrew JDK paths
  export PATH="$JAVA_HOME/bin:$(echo "$PATH" | tr ':' '\n' | grep -v "$brew_prefix/opt/openjdk" | paste -sd ':' -)"

  hash -r

  echo "Switched to JDK $version"
  echo "JAVA_HOME=$JAVA_HOME"
  which java
  java -version
  javac -version
}

```

# Reload bashrc

```bash
source ~/.bashrc
```

### Switch to version

```bash
usejdk      # switch to latest installed JDK
usejdk 21   # switch to JDK 21
usejdk 25   # switch to JDK 25
usejdk 27   # switch to JDK 27
```
