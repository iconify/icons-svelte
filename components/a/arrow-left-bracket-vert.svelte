<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r6n98dbxe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r6n98dbxe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-left-bracket-vert" {...props}></Icon>
