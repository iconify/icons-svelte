<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/odt_-nbtd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="odt_-nbtd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:list-unordered" {...props}></Icon>
