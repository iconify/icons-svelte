<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e-fdkwuuy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e-fdkwuuy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-down-left" {...props}></Icon>
