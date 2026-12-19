<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eqfv16q9o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eqfv16q9o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:money-4-bold" {...props}></Icon>
