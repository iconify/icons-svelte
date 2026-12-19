<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a7lzsks5f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a7lzsks5f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-dot-recycle-split" {...props}></Icon>
