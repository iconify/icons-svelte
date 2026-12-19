<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z3beghblh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z3beghblh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:volume-down-2" {...props}></Icon>
