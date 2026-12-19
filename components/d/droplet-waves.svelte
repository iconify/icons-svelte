<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/suo_fvizp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="suo_fvizp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:droplet-waves" {...props}></Icon>
