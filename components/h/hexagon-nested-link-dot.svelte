<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mw3t2tbzh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mw3t2tbzh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-nested-link-dot" {...props}></Icon>
