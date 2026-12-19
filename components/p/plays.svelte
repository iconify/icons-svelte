<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t2dve2ycb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t2dve2ycb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:plays" {...props}></Icon>
