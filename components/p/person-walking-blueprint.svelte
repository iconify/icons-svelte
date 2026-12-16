<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/k/k1s83clyc.css';
import '../../css/f/f22o3bcfn.css';
import '../../css/a/aqz-zgbtu.css';
import '../../css/o/of8s9zbnk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="k1s83clyc wm-deco"/><path class="f22o3bcfn wm-deco"/><circle class="aqz-zgbtu wm-k"/><path class="of8s9zbnk wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:person-walking-blueprint" {...props}></Icon>
