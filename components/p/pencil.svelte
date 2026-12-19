<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j6sf4n49p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j6sf4n49p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pencil" {...props}></Icon>
