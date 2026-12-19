<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nssky7bnf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nssky7bnf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-square-bold" {...props}></Icon>
