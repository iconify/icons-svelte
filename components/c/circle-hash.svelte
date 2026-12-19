<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fqr_9pbcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fqr_9pbcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-hash" {...props}></Icon>
