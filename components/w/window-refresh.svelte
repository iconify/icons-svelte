<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dwhk17bml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dwhk17bml"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-refresh" {...props}></Icon>
