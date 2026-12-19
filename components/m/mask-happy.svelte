<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cc2wu4b-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cc2wu4b-l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mask-happy" {...props}></Icon>
