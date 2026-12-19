<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d9t89jbhl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d9t89jbhl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:computer-arrow-right" {...props}></Icon>
