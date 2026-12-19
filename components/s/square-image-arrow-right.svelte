<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l_sah7tow.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l_sah7tow"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image-arrow-right" {...props}></Icon>
