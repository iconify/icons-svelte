<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkt20p7ex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dkt20p7ex"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-down-left-l" {...props}></Icon>
