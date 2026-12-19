<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lzho7sb_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lzho7sb_u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-merge-across-rows" {...props}></Icon>
