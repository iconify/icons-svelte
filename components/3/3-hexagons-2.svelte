<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/au89rbb1b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="au89rbb1b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:3-hexagons-2" {...props}></Icon>
