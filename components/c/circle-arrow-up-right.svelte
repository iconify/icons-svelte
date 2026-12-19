<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/id0_ohrcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="id0_ohrcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-up-right" {...props}></Icon>
