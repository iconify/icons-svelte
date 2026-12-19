<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vhn8ukb7c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vhn8ukb7c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-right-left" {...props}></Icon>
