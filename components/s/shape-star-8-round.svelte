<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cukp5lbch.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cukp5lbch"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-star-8-round" {...props}></Icon>
