<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/su-3s5b8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="su-3s5b8t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-align-horiz-cl" {...props}></Icon>
