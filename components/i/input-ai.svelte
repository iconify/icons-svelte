<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fu25_wjie.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fu25_wjie"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:input-ai" {...props}></Icon>
