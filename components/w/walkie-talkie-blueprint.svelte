<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/c/ckujerk8b.css';
import '../../css/x/x62ugxbjx.css';
import '../../css/f/f22o3bcfn.css';
import '../../css/k/k0_nxpidl.css';
import '../../css/e/edrhn5b6n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="ckujerk8b wm-deco"/><path class="wm-deco x62ugxbjx"/><path class="f22o3bcfn wm-deco"/><path class="k0_nxpidl wm-k"/><path class="edrhn5b6n wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:walkie-talkie-blueprint" {...props}></Icon>
