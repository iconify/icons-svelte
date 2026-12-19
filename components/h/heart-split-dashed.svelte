<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cpbbxccup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cpbbxccup"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:heart-split-dashed" {...props}></Icon>
