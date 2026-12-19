<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pdqf88b_p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pdqf88b_p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-plus-l" {...props}></Icon>
