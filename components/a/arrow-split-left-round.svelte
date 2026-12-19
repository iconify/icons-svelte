<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lj61xob9k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lj61xob9k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-split-left-round" {...props}></Icon>
