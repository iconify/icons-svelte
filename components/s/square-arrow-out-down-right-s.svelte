<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c99l1jf0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c99l1jf0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-out-down-right-s" {...props}></Icon>
