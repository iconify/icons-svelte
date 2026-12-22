<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n9t3h8itl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n9t3h8itl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:inbox-close" {...props}></Icon>
