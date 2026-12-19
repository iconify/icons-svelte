<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/km6_86b3k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="km6_86b3k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-triangle-left-flip" {...props}></Icon>
