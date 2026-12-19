<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tzdx_o20r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tzdx_o20r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-number-3" {...props}></Icon>
