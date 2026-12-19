<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dutrvokgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dutrvokgj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-wide-down-xs" {...props}></Icon>
