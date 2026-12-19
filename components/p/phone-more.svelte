<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rfo27w2ai.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rfo27w2ai"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:phone-more" {...props}></Icon>
