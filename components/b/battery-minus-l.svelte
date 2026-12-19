<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/slr7rzbdb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="slr7rzbdb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-minus-l" {...props}></Icon>
