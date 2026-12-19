<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h9qal-03c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h9qal-03c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-swap-corner" {...props}></Icon>
