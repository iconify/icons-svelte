<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-env-28y.css';
import '../../css/r/r2biai6bn.css';
import '../../css/p/pgo29ob3e.css';
import '../../css/a/am1jwqbuj.css';
import '../../css/r/rm8zktbxw.css';
import '../../css/y/y2e_omw0a.css';
import '../../css/x/x2u48p8xz.css';
import '../../css/k/kvhm6_bun.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-env-28y"/><path class="r2biai6bn"/><path class="pgo29ob3e"/><path class="am1jwqbuj"/><path class="rm8zktbxw"/><path class="y2e_omw0a"/><path class="x2u48p8xz"/><path class="kvhm6_bun"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:slack-solid" {...props}></Icon>
