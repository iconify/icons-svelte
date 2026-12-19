<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rv7cmfb6f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rv7cmfb6f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:volume-low" {...props}></Icon>
