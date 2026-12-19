<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lc75f9epf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lc75f9epf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:select-ai" {...props}></Icon>
