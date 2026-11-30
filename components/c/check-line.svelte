<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jnea9viis.css';
import '../../css/s/smhoswbwd.css';
import '../../css/o/o_9bg2b9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jnea9viis"/><path class="smhoswbwd"/><path class="o_9bg2b9u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:check-line" {...props}></Icon>
