<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kpc9v3b_s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kpc9v3b_s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-block-align-horiz-left" {...props}></Icon>
