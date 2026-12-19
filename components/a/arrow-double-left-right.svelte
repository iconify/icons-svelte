<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qrq4sxbss.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qrq4sxbss"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-double-left-right" {...props}></Icon>
