<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/buh4jb4pu.css';
import '../../css/t/tyo29_b1u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="buh4jb4pu"/><path class="tyo29_b1u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-rain-duo-stroke" {...props}></Icon>
