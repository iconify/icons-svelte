<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x3ne1x7-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x3ne1x7-f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bold" {...props}></Icon>
