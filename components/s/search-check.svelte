<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ymps5-bbx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ymps5-bbx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-check" {...props}></Icon>
