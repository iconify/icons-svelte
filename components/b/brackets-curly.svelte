<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vhyz6pb_e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vhyz6pb_e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-curly" {...props}></Icon>
