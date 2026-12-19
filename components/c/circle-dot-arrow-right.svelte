<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uf2ff6bwg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uf2ff6bwg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dot-arrow-right" {...props}></Icon>
