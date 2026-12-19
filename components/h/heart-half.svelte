<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/apeqj3wcu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="apeqj3wcu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:heart-half" {...props}></Icon>
