<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g7z3o_lus.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g7z3o_lus"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bell" {...props}></Icon>
