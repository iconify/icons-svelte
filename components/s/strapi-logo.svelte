<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e9pc3w1oq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e9pc3w1oq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:strapi-logo" {...props}></Icon>
