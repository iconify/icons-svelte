<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pai-r3bka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pai-r3bka"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:illustration-ai" {...props}></Icon>
