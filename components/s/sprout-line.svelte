<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dnco7ubyl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dnco7ubyl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sprout-line" {...props}></Icon>
