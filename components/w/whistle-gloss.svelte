<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zls_c9mqq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zls_c9mqq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:whistle-gloss" {...props}></Icon>
