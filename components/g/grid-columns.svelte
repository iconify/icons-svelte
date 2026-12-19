<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vb-043boz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vb-043boz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:grid-columns" {...props}></Icon>
