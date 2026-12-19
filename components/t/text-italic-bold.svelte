<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l02dafbup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l02dafbup"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:text-italic-bold" {...props}></Icon>
