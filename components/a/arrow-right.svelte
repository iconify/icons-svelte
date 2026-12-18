<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yz44nobpx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yz44nobpx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-right" {...props}></Icon>
