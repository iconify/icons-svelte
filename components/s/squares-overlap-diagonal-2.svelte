<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jjfniz50e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jjfniz50e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:squares-overlap-diagonal-2" {...props}></Icon>
