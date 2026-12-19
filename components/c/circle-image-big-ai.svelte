<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jlk_tab6n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jlk_tab6n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-big-ai" {...props}></Icon>
