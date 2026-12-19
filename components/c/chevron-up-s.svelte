<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i0u9gobjj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i0u9gobjj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-up-s" {...props}></Icon>
