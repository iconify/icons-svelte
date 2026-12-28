<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u0n5lvdsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u0n5lvdsh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:stroke-line-join-bevel" {...props}></Icon>
