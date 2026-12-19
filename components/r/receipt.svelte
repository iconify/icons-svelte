<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k9-o6p7cv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k9-o6p7cv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:receipt" {...props}></Icon>
