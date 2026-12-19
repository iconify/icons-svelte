<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xp1tmlx7z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xp1tmlx7z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flower-3" {...props}></Icon>
