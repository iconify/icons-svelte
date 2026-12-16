<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r3mj8-f3y.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t0jx3jbag.css';
import '../../css/l/lpty3mbxs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r3mj8-f3y secondary"/><g class="dt0cm9dhy primary"><path class="t0jx3jbag"/><path class="lpty3mbxs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:nginx-duo" {...props}></Icon>
