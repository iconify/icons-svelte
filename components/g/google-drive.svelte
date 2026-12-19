<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/x/xr8j3bbdj.css';
import '../../css/v/vcha1xu_d.css';
import '../../css/v/vshw7tabq.css';
import '../../css/v/vmfg2vuuz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="xr8j3bbdj"/><path class="vcha1xu_d"/><path class="vshw7tabq"/><path class="vmfg2vuuz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:google-drive" {...props}></Icon>
