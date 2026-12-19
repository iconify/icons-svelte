<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mu8hmcbgw.css';
import '../../css/l/lr2r-y2zt.css';
import '../../css/b/bo9u0zvxo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mu8hmcbgw"/><path class="lr2r-y2zt"/><path class="bo9u0zvxo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:location-slash-bulk" {...props}></Icon>
