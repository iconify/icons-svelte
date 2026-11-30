<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/psb2aitkf.css';
import '../../css/q/q6qksvdut.css';
import '../../css/k/koby4eb5q.css';
import '../../css/c/cumwmg8it.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="psb2aitkf"/><path class="q6qksvdut"/><path class="koby4eb5q"/><path class="cumwmg8it"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-share-duotone" {...props}></Icon>
