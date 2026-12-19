<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qn2qam6pi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qn2qam6pi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-down-l" {...props}></Icon>
