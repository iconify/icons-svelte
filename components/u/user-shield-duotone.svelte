<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uz1s81knx.css';
import '../../css/x/xu5ev5e_g.css';
import '../../css/n/nyeqy1xus.css';
import '../../css/v/vftmbtb4a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uz1s81knx"/><path class="xu5ev5e_g"/><path class="nyeqy1xus"/><path class="vftmbtb4a"/><path class="xu5ev5e_g"/><path class="nyeqy1xus"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:user-shield-duotone" {...props}></Icon>
