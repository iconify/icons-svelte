<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kzrlt3rgc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kzrlt3rgc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-arrow-down" {...props}></Icon>
