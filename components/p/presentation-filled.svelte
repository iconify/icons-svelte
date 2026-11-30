<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fty-6obch.css';
import '../../css/y/yv0l18bcs.css';
import '../../css/l/lxv4hb_ve.css';
import '../../css/x/xhdllw1aw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fty-6obch"/><path class="yv0l18bcs"/><path class="lxv4hb_ve"/><path class="xhdllw1aw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:presentation-filled" {...props}></Icon>
