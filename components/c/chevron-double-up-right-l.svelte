<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xiyp-kb6s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xiyp-kb6s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-up-right-l" {...props}></Icon>
