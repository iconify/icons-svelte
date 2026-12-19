<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jr-to6hyf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jr-to6hyf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lock-round-dot" {...props}></Icon>
