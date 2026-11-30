<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zzi45ubjj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zzi45ubjj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:medusa-logo" {...props}></Icon>
