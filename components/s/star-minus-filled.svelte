<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/u_xrrsq8l.css';
import '../../css/o/okp7pp4nk.css';
import '../../css/v/v3pi8klin.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="u_xrrsq8l"/><path class="okp7pp4nk"/><path class="v3pi8klin"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:star-minus-filled" {...props}></Icon>
