<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rucofl5sl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rucofl5sl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:burp-suite-logo" {...props}></Icon>
