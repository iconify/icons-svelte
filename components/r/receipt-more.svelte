<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nwvuazprr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nwvuazprr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:receipt-more" {...props}></Icon>
