<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/ryksrnvda.css';
import '../../css/w/wopo3qbpi.css';
import '../../css/w/wpxdo-l-u.css';
import '../../css/m/mbiyqdbhw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ryksrnvda"/><path class="wopo3qbpi"/><path class="wpxdo-l-u"/><path class="mbiyqdbhw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:filter-plus-duotone" {...props}></Icon>
