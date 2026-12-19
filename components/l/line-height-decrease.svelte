<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fikc_shle.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fikc_shle"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:line-height-decrease" {...props}></Icon>
