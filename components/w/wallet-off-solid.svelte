<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hhyu036_i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hhyu036_i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:wallet-off-solid" {...props}></Icon>
