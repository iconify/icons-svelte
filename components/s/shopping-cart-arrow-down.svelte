<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v0m_9qbvd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v0m_9qbvd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shopping-cart-arrow-down" {...props}></Icon>
