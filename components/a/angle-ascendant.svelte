<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tmmz4hv7j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tmmz4hv7j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:angle-ascendant" {...props}></Icon>
