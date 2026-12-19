<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ftujs-b4b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ftujs-b4b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:simulation-computing" {...props}></Icon>
