<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ien58-5fd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ien58-5fd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-right-line" {...props}></Icon>
