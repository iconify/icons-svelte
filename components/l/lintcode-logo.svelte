<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nhg3twvld.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nhg3twvld"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lintcode-logo" {...props}></Icon>
