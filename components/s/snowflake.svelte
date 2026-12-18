<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vxj_d7bmg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vxj_d7bmg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:snowflake" {...props}></Icon>
