<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/aet12xdtu.css';
import '../../css/m/mmj4wwbbw.css';
import '../../css/v/v2m-5cbfm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="aet12xdtu"/><path class="mmj4wwbbw"/><path class="v2m-5cbfm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:solana-sol-outline" {...props}></Icon>
