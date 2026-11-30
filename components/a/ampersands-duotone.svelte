<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/eeroap8jh.css';
import '../../css/m/mcckjpb3u.css';
import '../../css/s/s-khgbbey.css';
import '../../css/n/npzcc4rkz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="eeroap8jh"/><path class="mcckjpb3u"/><path class="s-khgbbey"/><path class="npzcc4rkz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ampersands-duotone" {...props}></Icon>
