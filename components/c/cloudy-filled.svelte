<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/piu9icbqz.css';
import '../../css/d/da77zbbjf.css';
import '../../css/d/d6dk5tv4j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="piu9icbqz"/><path class="da77zbbjf"/><path class="d6dk5tv4j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cloudy-filled" {...props}></Icon>
