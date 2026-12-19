<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_pi3-big.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_pi3-big"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:global-search" {...props}></Icon>
