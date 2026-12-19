<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w3_gw7b_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w3_gw7b_r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:decimal-decrease-solid" {...props}></Icon>
