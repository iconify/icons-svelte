<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m36mkzc3a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m36mkzc3a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:collapse-arrows-line-horiz" {...props}></Icon>
