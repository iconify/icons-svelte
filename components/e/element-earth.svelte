<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fhepc_bah.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fhepc_bah"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:element-earth" {...props}></Icon>
