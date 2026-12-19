<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y4-m-8_rg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y4-m-8_rg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-nested" {...props}></Icon>
