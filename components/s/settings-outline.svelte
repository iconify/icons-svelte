<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/k65mb5b4c.css';
import '../../css/m/mqqs0ub8e.css';
import '../../css/d/dq06218le.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="k65mb5b4c"/><path class="mqqs0ub8e"/><path class="dq06218le"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:settings-outline" {...props}></Icon>
