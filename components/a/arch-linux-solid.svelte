<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jc68_5vxo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jc68_5vxo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:arch-linux-solid" {...props}></Icon>
