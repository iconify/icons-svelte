<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gank-m6sw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gank-m6sw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:eyeglasses-simple" {...props}></Icon>
