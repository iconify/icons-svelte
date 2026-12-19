<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mq6o3j02e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mq6o3j02e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:neural-network" {...props}></Icon>
