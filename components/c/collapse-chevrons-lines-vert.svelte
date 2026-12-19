<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gwlnbf8ev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gwlnbf8ev"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:collapse-chevrons-lines-vert" {...props}></Icon>
