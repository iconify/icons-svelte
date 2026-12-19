<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rzbiiy5cf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rzbiiy5cf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:apps-square-dot" {...props}></Icon>
