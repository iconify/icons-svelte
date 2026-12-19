<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r113t086c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r113t086c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:briefcase-2" {...props}></Icon>
