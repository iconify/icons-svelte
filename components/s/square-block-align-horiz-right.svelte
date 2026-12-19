<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ova42kyfz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ova42kyfz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-block-align-horiz-right" {...props}></Icon>
