<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sg54kobrr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sg54kobrr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-element-vert-bottom" {...props}></Icon>
