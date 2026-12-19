<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f169y7rxi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f169y7rxi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:peace" {...props}></Icon>
