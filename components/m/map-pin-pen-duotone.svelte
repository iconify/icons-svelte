<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/ds772mhug.css';
import '../../css/y/yu1df4bku.css';
import '../../css/j/j-htu1e7b.css';
import '../../css/o/o1zcxry3e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ds772mhug"/><path class="yu1df4bku"/><path class="j-htu1e7b"/><path class="o1zcxry3e"/><path class="yu1df4bku"/><path class="j-htu1e7b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:map-pin-pen-duotone" {...props}></Icon>
