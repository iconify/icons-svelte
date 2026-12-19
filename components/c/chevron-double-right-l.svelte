<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bk-w8zbxq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bk-w8zbxq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-right-l" {...props}></Icon>
