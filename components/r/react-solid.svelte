<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qkjp_vbts.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qkjp_vbts"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:react-solid" {...props}></Icon>
