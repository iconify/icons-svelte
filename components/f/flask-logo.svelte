<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k5xh3bm2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k5xh3bm2r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flask-logo" {...props}></Icon>
