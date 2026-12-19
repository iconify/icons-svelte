<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ka_5bhg9b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ka_5bhg9b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bookmark-off" {...props}></Icon>
