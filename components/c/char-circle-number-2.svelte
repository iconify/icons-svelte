<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t10_cr89y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t10_cr89y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-2" {...props}></Icon>
