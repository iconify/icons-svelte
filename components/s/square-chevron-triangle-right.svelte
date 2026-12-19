<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uh60i0byu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uh60i0byu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-triangle-right" {...props}></Icon>
