<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bh5wc66gn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bh5wc66gn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-circle-down-bold" {...props}></Icon>
