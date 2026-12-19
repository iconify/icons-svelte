<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/z5g93jtlw.css';
import '../../css/u/u4wjd0biy.css';
import '../../css/x/x-0m0sb5s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="z5g93jtlw"/><path class="u4wjd0biy"/><path class="x-0m0sb5s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:computer-use-scan" {...props}></Icon>
