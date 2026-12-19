<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bf0v2hblm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bf0v2hblm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-left-simple" {...props}></Icon>
