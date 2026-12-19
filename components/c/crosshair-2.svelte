<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/huqwm_9-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="huqwm_9-t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:crosshair-2" {...props}></Icon>
