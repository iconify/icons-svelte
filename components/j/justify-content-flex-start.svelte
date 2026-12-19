<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/llu_57bar.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="llu_57bar"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:justify-content-flex-start" {...props}></Icon>
