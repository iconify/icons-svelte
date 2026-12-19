<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wphur-10f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wphur-10f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:justify-content-space-between" {...props}></Icon>
