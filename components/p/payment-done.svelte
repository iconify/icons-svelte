<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yfp938qeq.css';
import '../../css/n/n9baun0jc.css';
import '../../css/o/ogms7d75c.css';
import '../../css/a/a6qpeflvy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yfp938qeq"/><path class="n9baun0jc"/><path class="ogms7d75c"/><path class="a6qpeflvy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:payment-done" {...props}></Icon>
