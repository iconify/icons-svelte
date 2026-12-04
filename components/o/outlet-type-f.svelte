<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x8n-yrb_i.css';
import '../../css/x/xeohr_bxq.css';
import '../../css/b/bo1-jj6up.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="x8n-yrb_i"/><path class="xeohr_bxq"/><path class="bo1-jj6up"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:outlet-type-f" {...props}></Icon>
