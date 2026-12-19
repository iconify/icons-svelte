<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dmyah5bfm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dmyah5bfm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:refresh-lock" {...props}></Icon>
