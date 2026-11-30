<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gakjz0bue.css';
import '../../css/w/wraebz6aq.css';
import '../../css/v/vktdhdc-c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gakjz0bue"/><path class="wraebz6aq"/><path class="vktdhdc-c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:headset-filled" {...props}></Icon>
