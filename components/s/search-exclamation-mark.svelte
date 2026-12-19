<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lq_yj9whk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lq_yj9whk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-exclamation-mark" {...props}></Icon>
