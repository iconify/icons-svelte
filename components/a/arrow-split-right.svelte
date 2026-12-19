<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ni2x4kdqh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ni2x4kdqh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-split-right" {...props}></Icon>
