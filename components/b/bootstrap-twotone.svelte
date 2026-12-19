<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n_cyjh5hd.css';
import '../../css/x/xjk4qmf1x.css';
import '../../css/t/ttgoxkbcm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="n_cyjh5hd"><path class="xjk4qmf1x"/><path class="ttgoxkbcm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bootstrap-twotone" {...props}></Icon>
