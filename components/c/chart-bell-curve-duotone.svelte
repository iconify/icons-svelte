<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w7ev3oimy.css';
import '../../css/x/xnxnc3u2a.css';
import '../../css/v/vajax-0mf.css';
import '../../css/b/br6ycmsgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w7ev3oimy"/><path class="xnxnc3u2a"/><path class="vajax-0mf"/><path class="br6ycmsgj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chart-bell-curve-duotone" {...props}></Icon>
