<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dn6y07byt.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tleg9t2qn.css';
import '../../css/w/w1lipvddg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dn6y07byt secondary"/><g class="dt0cm9dhy primary"><path class="tleg9t2qn"/><path class="w1lipvddg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:gitlab-duo" {...props}></Icon>
