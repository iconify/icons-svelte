<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vku6uw8xj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vku6uw8xj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-up-l" {...props}></Icon>
