<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/iaxpi7ctx.css';
import '../../css/r/r63eyfh3e.css';
import '../../css/h/hn573acsp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="iaxpi7ctx"/><path class="r63eyfh3e"/><path class="hn573acsp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-big-down-dash-filled" {...props}></Icon>
