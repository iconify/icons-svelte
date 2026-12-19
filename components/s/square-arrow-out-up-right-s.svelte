<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g52r--bfm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g52r--bfm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-out-up-right-s" {...props}></Icon>
