<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wz2_wbbgo.css';
import '../../css/b/bg2tygroc.css';
import '../../css/y/y6e3kecwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wz2_wbbgo"/><path class="bg2tygroc"/><path class="y6e3kecwn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bluetooth-searching" {...props}></Icon>
