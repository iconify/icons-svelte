<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vshu5c8zt.css';
import '../../css/u/upvrx8bxt.css';
import '../../css/a/a6hzp0bxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vshu5c8zt"/><path class="upvrx8bxt"/><path class="a6hzp0bxn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:playstation" {...props}></Icon>
