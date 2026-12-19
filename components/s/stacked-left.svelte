<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m9ocxlc5v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m9ocxlc5v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-left" {...props}></Icon>
