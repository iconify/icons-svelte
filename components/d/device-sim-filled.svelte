<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wdzkgwcnp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wdzkgwcnp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:device-sim-filled" {...props}></Icon>
